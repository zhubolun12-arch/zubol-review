# T-431-r3 · WIP 如实汇报：缺口排水未触发，求设计建议

日期：2026-12-01 · 状态：WIP（未完成、测试 8/9，问题卡在 gap 态排水的触发条件；按用户指示「实在不会写就说明问题」如实提交求助）

## 1. 本轮已实现（r3 要求①：对齐状态 Session 级化）

按 r2 复审要求，把对齐状态、缓冲、水位全部改为 Session 级：

- `SessionRuntimeState.alignment: { aligned, runtimeEpoch, buffered }`——每个会话独立的对齐状态与会话专属缓冲；
- 实时缺口（`seq > cursor+1`）→ 该会话 `aligned=false` + 事件入会话专属缓冲 + 返回 `'gap'`（调用方重取快照）；
- `applySnapshot`：只消费该会话的 `alignment.buffered` 参与水位对齐；`gap` 时该会话保持未对齐+缓冲（不丢不清）；`aligned` 时清该会话缓冲、设游标、恢复该会话实时态；**他会话的缓冲与对齐状态不受影响**；
- 水位记忆 `#watermarks: Map<sid, snapshot envelope>`（gap 态也记录，供单点补齐排水用）。

完整代码见文末 §4（或审核仓同目录）。

## 2. 卡住的点：gap 态单点补齐的排水没有触发

### 2.1 复现序列（最小步）

```
seq1（user.prompt）到达 → 会话 s1 未对齐 → 入缓冲 [seq1]
seq3（delta 补，r1）到达 → 未对齐 → 入缓冲 [seq1, seq3]
applySnapshot(snap(1))   → 返回 'gap'（正确：缺 2；缓冲保留 [seq1, seq3]，aligned=false）
seq4（delta 仍缺口，r1）到达 → 未对齐 → 入缓冲 [seq1, seq3, seq4]（无状态变化 ✓）
seq2（run.started，r1）到达 → 未对齐 → 入缓冲 [seq1, seq3, seq4, seq2] → 此时 wm.lastSeq+1 = 2 恰好衔接 → 应触发连续排水 2,3,4
```

### 2.2 实测结果（独立 debug 脚本，逐行打印）

```
seq1: buffered
seq3: buffered
snap1: （返回 'gap'）
seq4: gap
seq2: buffered                          ← 预期：触发排水后 'applied'（或排水后 'buffered'）
after: aligned: false | buffered: [ 4 ] | cursor: { runtimeEpoch: E1, lastAppliedSeq: 1 } | tail: undefined
```

实际：排水未发生——buffer 里 seq2/seq3/seq4 都没被应用，cursor 停在 1，tail undefined。

### 2.3 我的排查（未找到根因）

- 触发条件代码：`applyEnvelope` 未对齐分支 push 后，`wm = #watermarks.get(sid)`；`wm.runtimeEpoch === env.runtimeEpoch && env.seq === wm.lastSeq + 1` 才 `#drainContiguous(sid, epoch, wm.lastSeq + 1)`。
- `#watermarks` 在 `applySnapshot` 入口处 `#watermarks.set(sid, env)` 已设置（gap 态也记录）✓；
- `#drainContiguous(sid, epoch, fromSeq)` 从 fromSeq 起在本会话 `alignment.buffered` 里找连续 seq 逐条应用——按推演应依次命中 seq2 → seq3 → seq4；
- 但实测排水未触发。我怀疑问题出在：**snap(1) 对齐判定那一步**——`alignBuffered([seq1, seq3], lastSeq=1)` 按 `after=[seq3]、期望从 2 起、3≠2` 应返回 undefined（gap），但实测该会话在 snap 后 cursor 已经是 `lastAppliedSeq:1`、buffer 里只剩 seq4——说明 snap 把 seq1、seq3 **当作已对齐消费掉了**（cursor=1、清了缓冲），也就是对齐判定没有按我预期的「2≠3 → gap」走。这与 `alignBuffered` 的实现（expected=lastSeq+1 逐条比对，断档返回 undefined）矛盾，我没能定位到原因。

### 2.4 请 GPT 给出

1. 这个序列下正确的行为应该是什么？（我预期：snap(1) 判 gap → seq2 补齐 → 连续排水 2,3,4 → 会话恢复实时。也可能正确语义本就不是这样，请指出。）
2. 如果我的预期正确，请帮定位：`alignBuffered([seq1, seq3], lastSeq=1)` 为什么会返回 aligned（代码见 §4，`alignBuffered` 在 `runtimeEvents.ts`，逐条 expected=lastSeq+1 比对、断档返回 undefined）；如果我的预期有误，请给出正确的语义与实现要点。
3. gap 态单点补齐的排水，正确的设计应该挂在哪一层（Store 自动 / 调用方显式重对齐）？

---

## 3. 其余 r2 遗留（已知，不在本轮 WIP 内）

- ask 小窗 catch 分支通信失败区分、current() null 清理、双重启动 current 合并（P1-2 遗留）；
- TaskCard riskConfirming 绑定 (sessionId, taskId)（P1-3 遗留）；
- clientCount 动态回归测试已补并通过（上轮已签核项，保持）。

## 4. 完整代码（`desktop/shared/runtimeStore.ts`，Session 级对齐版本全文）

```ts
// desktop/shared/runtimeStore.ts — T-430 UX-00：RuntimeStore（零依赖纯 TS）。
// T-431-r3：对齐状态/缓冲/水位全部 Session 级——单会话快照不得清理他会话在途缓冲；实时缺口使该会话进入重对齐态。
// 不可变更新：next !== state 才通知（P1-7 已签核项，保持）。
import type { RuntimeEventEnvelope, SessionSnapshotEnvelope } from './runtimeEvents';
import { alignBuffered } from './runtimeEvents';

export interface RunPresentation {
  executionStatus: 'streaming' | 'awaiting_tool' | 'awaiting_permission' | 'done' | 'failed' | 'cancelled';
  persistenceStatus: 'saved' | 'unsaved' | 'unknown';
  terminated?: boolean;
  tail: string;
  tools: Array<{ name: string; state: 'run' | 'ok' | 'fail' }>;
}
export interface TaskPresentation { taskId: string; status: string; attempt?: number; max?: number; runId?: string }
export interface SessionCursor { runtimeEpoch: string; lastAppliedSeq: number }
export interface SessionAlignment {
  aligned: boolean;          // 已建立水位且缓冲清空=实时消费
  runtimeEpoch: string;
  buffered: RuntimeEventEnvelope[]; // 未对齐/gap 重对齐期间的会话专属缓冲
}
export interface SessionRuntimeState {
  alignment: SessionAlignment;
  cursor?: SessionCursor;
  activeRunId?: string;
  runs: Record<string, RunPresentation>;
  task?: TaskPresentation;
}
export interface RuntimeState {
  runtimeEpoch?: string;
  sessionIndex: string[];
  sessionStates: Record<string, SessionRuntimeState>;
  unread: number;
}
export type ApplyResult = 'applied' | 'dedup' | 'stale-epoch' | 'buffered' | 'gap' | 'stale-seq';
export type SnapshotResult = 'aligned' | 'gap';

const TERMINAL: ReadonlySet<string> = new Set(['run.completed', 'run.failed']);
const EMPTY_RUN = (): RunPresentation => ({ executionStatus: 'streaming', persistenceStatus: 'unknown', tail: '', tools: [] });

export class RuntimeStore {
  #state: RuntimeState = { sessionIndex: [], sessionStates: {}, unread: 0 };
  #listeners = new Set<() => void>();
  #seen = new Map<string, boolean>();
  #watermarks = new Map<string, SessionSnapshotEnvelope>(); // 各会话最近快照水位（含 gap 态）

  subscribe(cb: () => void): () => void {
    this.#listeners.add(cb);
    return () => this.#listeners.delete(cb);
  }
  getState(): RuntimeState { return this.#state; }
  #commit(next: RuntimeState): void {
    if (next === this.#state) return;
    this.#state = next;
    this.#emit();
  }
  #emit(): void { for (const cb of this.#listeners) cb(); }

  #ensureSession(state: RuntimeState, sid: string, epoch: string): RuntimeState {
    if (state.sessionStates[sid] !== undefined) return state;
    const sessionStates = { ...state.sessionStates, [sid]: { alignment: { aligned: false, runtimeEpoch: epoch, buffered: [] }, runs: {} } };
    const sessionIndex = state.sessionIndex.includes(sid) ? state.sessionIndex : [...state.sessionIndex, sid];
    return { ...state, sessionStates, sessionIndex };
  }

  /** 快照对齐（Session 级）：只消费本会话专属缓冲；他会话缓冲与对齐状态不受影响。gap=本会话保持未对齐，调用方重取快照。 */
  applySnapshot(env: SessionSnapshotEnvelope, extra?: (state: RuntimeState, env: SessionSnapshotEnvelope) => RuntimeState): SnapshotResult {
    if (this.#state.runtimeEpoch !== env.runtimeEpoch) {
      this.#state = { runtimeEpoch: env.runtimeEpoch, sessionIndex: [], sessionStates: {}, unread: this.#state.unread };
      this.#emit();
    }
    this.#watermarks.set(env.sessionId, env);
    this.#state = this.#ensureSession(this.#state, env.sessionId, env.runtimeEpoch);
    const st = this.#state.sessionStates[env.sessionId]!;
    const aligned = alignBuffered(st.alignment.buffered, env);
    if (aligned === undefined) return 'gap'; // 本会话仍缺口：保持未对齐+缓冲（不丢不清）
    let next = extra !== undefined ? extra(this.#state, env) : this.#state;
    if (next === this.#state) next = { ...next };
    for (const e of aligned) next = this.#reduce(next, e);
    const base = next.sessionStates[env.sessionId] ?? { runs: {} };
    const lastApplied = aligned.length > 0 ? aligned[aligned.length - 1]!.seq : env.lastSeq;
    next = { ...next, sessionStates: { ...next.sessionStates, [env.sessionId]: { ...base, alignment: { aligned: true, runtimeEpoch: env.runtimeEpoch, buffered: [] }, cursor: { runtimeEpoch: env.runtimeEpoch, lastAppliedSeq: lastApplied } } } };
    this.#commit(next);
    return 'aligned';
  }

  /** 实时事件入口（Session 级水位/游标/缓冲）。缺口=本会话进入重对齐态，调用方须重取快照。 */
  applyEnvelope(env: RuntimeEventEnvelope): ApplyResult {
    if (this.#seen.has(env.eventId)) return 'dedup';
    this.#seen.set(env.eventId, true);
    if (this.#seen.size > 512) { const first = this.#seen.keys().next().value; if (first !== undefined) this.#seen.delete(first); }
    if (this.#state.runtimeEpoch !== undefined && env.runtimeEpoch !== this.#state.runtimeEpoch) return 'stale-epoch';
    this.#state = this.#ensureSession(this.#state, env.sessionId, env.runtimeEpoch);
    const st = this.#state.sessionStates[env.sessionId]!;
    if (!st.alignment.aligned) {
      // 本会话未对齐（等快照或缺口重对齐）：入会话专属缓冲，水位衔接则连续排水
      const wm = this.#watermarks.get(env.sessionId);
      if (wm !== undefined && wm.runtimeEpoch === env.runtimeEpoch) this.#drainContiguous(env.sessionId, env.runtimeEpoch, wm.lastSeq + 1);
      return 'buffered';
    }
    const cur = st.cursor!;
    if (cur.runtimeEpoch !== env.runtimeEpoch) return 'stale-epoch';
    if (env.seq <= cur.lastAppliedSeq) return 'stale-seq';
    if (env.seq > cur.lastAppliedSeq + 1) {
      // 实时缺口：本会话进入重对齐态（缓冲+未对齐），调用方须重取快照
      const buffered = [...st.alignment.buffered, env];
      const sessionStates = { ...this.#state.sessionStates, [env.sessionId]: { ...st, alignment: { aligned: false, runtimeEpoch: env.runtimeEpoch, buffered } } };
      this.#state = { ...this.#state, sessionStates };
      this.#emit();
      return 'gap';
    }
    this.#commit(this.#withCursor(this.#reduce(this.#state, env), env));
    return 'applied';
  }

  /** 该会话从 fromSeq 起连续排水（只动本会话专属缓冲）。 */
  #drainContiguous(sid: string, epoch: string, fromSeq: number): void {
    let expected = fromSeq;
    for (;;) {
      const st = this.#state.sessionStates[sid];
      if (st === undefined) break;
      const idx = st.alignment.buffered.findIndex((e) => e.runtimeEpoch === epoch && e.seq === expected);
      if (idx === -1) break;
      const e = st.alignment.buffered[idx]!;
      const buffered = st.alignment.buffered.slice(0, idx).concat(st.alignment.buffered.slice(idx + 1));
      let next: RuntimeState = { ...this.#state, sessionStates: { ...this.#state.sessionStates, [sid]: { ...st, alignment: { ...st.alignment, buffered } } } };
      next = this.#withCursor(this.#reduce(next, e), e);
      this.#state = next;
      this.#emit();
      expected = e.seq + 1;
    }
  }

  #withCursor(state: RuntimeState, env: RuntimeEventEnvelope): RuntimeState {
    const prev = state.sessionStates[env.sessionId];
    if (prev === undefined) return state;
    const sessionStates = { ...state.sessionStates, [env.sessionId]: { ...prev, cursor: { runtimeEpoch: env.runtimeEpoch, lastAppliedSeq: env.seq } } };
    return { ...state, sessionStates };
  }

  /** 纯 Reducer：不可变更新。 */
  #reduce(state: RuntimeState, env: RuntimeEventEnvelope): RuntimeState {
    const sid = env.sessionId;
    const prev = state.sessionStates[sid] ?? { alignment: { aligned: false, runtimeEpoch: env.runtimeEpoch, buffered: [] }, runs: {} };
    const e = env.payload as { runId?: string; text?: string; delta?: string; toolName?: string; terminalPersisted?: boolean; taskId?: string; attempt?: number; max?: number };
    const type = env.type;
    const runId = env.runId ?? e.runId;
    let session: SessionRuntimeState = { ...prev, runs: prev.runs };
    if (runId !== undefined && session.runs[runId] === undefined) session = { ...session, runs: { ...session.runs, [runId]: EMPTY_RUN() } };
    const run = runId !== undefined ? session.runs[runId] : undefined;
    const setRun = (mutate: (r: RunPresentation) => RunPresentation): void => {
      if (run === undefined) return;
      session = { ...session, runs: { ...session.runs, [runId!]: mutate(run) } };
    };
    const late = run?.terminated === true;
    switch (type) {
      case 'run.started':
        if (!late) {
          session.activeRunId = runId;
          setRun((r) => ({ ...r, executionStatus: 'streaming', terminated: false, tail: '', tools: [] }));
        }
        break;
      case 'provider.text_delta':
        setRun((r) => ({ ...r, tail: r.tail + String(e.delta ?? '') }));
        break;
      case 'provider.text':
        setRun((r) => ({ ...r, tail: String(e.text ?? '') }));
        break;
      case 'tool.started':
        if (!late) setRun((r) => ({ ...r, executionStatus: 'awaiting_tool', tools: [...r.tools, { name: String(e.toolName ?? ''), state: 'run' }] }));
        break;
      case 'tool.completed':
        setRun((r) => ({ ...r, tools: [...r.tools.slice(0, -1), { ...(r.tools[r.tools.length - 1] ?? { name: '', state: 'run' }), state: 'ok' as const }] }));
        break;
      case 'tool.failed':
        setRun((r) => ({ ...r, tools: [...r.tools.slice(0, -1), { ...(r.tools[r.tools.length - 1] ?? { name: '', state: 'run' }), state: 'fail' as const }] }));
        break;
      case 'permission.request':
        if (!late) setRun((r) => ({ ...r, executionStatus: 'awaiting_permission' }));
        break;
      case 'run.completed':
        if (late) break;
        setRun((r) => ({ ...r, terminated: true, executionStatus: 'done', persistenceStatus: e.terminalPersisted === false ? 'unsaved' : 'saved' }));
        session = { ...session, activeRunId: session.activeRunId === runId ? undefined : session.activeRunId };
        break;
      case 'run.failed':
        if (late) break;
        setRun((r) => ({ ...r, terminated: true, executionStatus: 'failed' }));
        session = { ...session, activeRunId: session.activeRunId === runId ? undefined : session.activeRunId };
        break;
      case 'task.resumed':
      case 'task.checkpoint':
      case 'task.paused':
      case 'task.completed':
        session = { ...session, task: { taskId: String(e.taskId ?? ''), status: type === 'task.completed' ? 'completed' : type === 'task.paused' ? 'paused' : 'active', attempt: typeof e.attempt === 'number' ? e.attempt : session.task?.attempt, max: typeof e.max === 'number' ? e.max : session.task?.max, runId: typeof e.runId === 'string' ? e.runId : session.task?.runId } };
        break;
      default:
        break;
    }
    if (session === prev) return state;
    const sessionStates = { ...state.sessionStates, [sid]: session };
    const sessionIndex = state.sessionIndex.includes(sid) ? state.sessionIndex : [...state.sessionIndex, sid];
    return { ...state, sessionStates, sessionIndex };
  }
}
```
