# T-431-r2 · 定点修复材料（六项 P1 + clientCount 回归测试）

生成：由 `temporary file/gen-t431-r2.py` 现场提取（git diff 与文件全文），提交区间 `e5f7049..4c95d65`（B3 签核基线之后的热修+UX-00 全部源码；本材料聚焦你指定的六个 P1 与回归测试的落点）。版本 v2.1.1（版本常量+构建产物在仓库 `5c1c38a`，不在本材料范围）。状态：已部署实测（v2.1.1 替换包 + 后续 r2 部署），**源码审查未通过前标「已部署待审」**。

验证：全量 **770 过 / 0 挂**（81 文件）+ 双 tsc 零错 + vite/main 构建过 + deploy.sh 部署完成。

## 0. 六项 P1 修复对照

| # | 上轮要求 | 落点 |
|---|---|---|
| P1-1 | 快照缺口闭环：结果可观察、gap 保持缓冲、不丢缓冲、调用方重对齐 | §2（applySnapshot 返回 `aligned\|gap`，gap 不清缓冲不转实时；水位记忆+单点补齐连续排水）+ §5 测试⑦ |
| P1-2 | 实时 seq 连续性：会话游标 lastAppliedSeq，重复/回退丢弃、缺口缓冲触发重对齐 | §2（applyEnvelope 五分支）+ §5 测试② |
| P1-7 | 不可变更新：next!==state 才通知；子树引用稳定 | §1（RuntimeStore 全量重写为纯 Reducer）+ §5 测试①⑧ |
| P1-4 | ask 决策业务失败处理 | §3（result.ok 检查+失效明示+重查当前项；current 带 catch） |
| P1-5 | TaskCard 跨 Session 竞态 | §4（请求代际+sessionId 双校验+切会话清空+渲染守卫） |
| P1-6 | 风险确认两步走 | §4（先展示任务目标与风险说明，确认才发 acknowledgeRisk；RPC 失败保持待核验） |
| 额外 | clientCount 动态回归测试 | §6（0→1→0 断言） |

## 1. RuntimeStore（全量重写后全文）

要点：全量不可变更新（`next !== state` 才 commit+notify——修复实时事件原地改 draft 导致订阅者不通知）；会话级 `SessionCursor{runtimeEpoch, lastAppliedSeq}`；applyEnvelope 五分支（dedup / 对齐窗口缓冲 / stale-epoch / stale-seq 丢弃 / gap 缓冲）；applied 后单点补齐自动连续排水；追平水位恢复实时态。

```ts
// desktop/shared/runtimeStore.ts — T-430 UX-00：RuntimeStore（零依赖纯 TS；不可变更新+会话级 seq 水位游标）。
// T-431-r2 整改：①applySnapshot 返回对齐结果（gap 保持缓冲态、不丢缓冲、不假回实时）②实时态维护会话游标
// lastAppliedSeq（重复/回退丢弃、缺口缓冲+触发重对齐）③全量不可变更新（next!==state 必发通知）。
// eventId=身份去重；seq=顺序与缺口——两者不可互相替代。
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
export interface SessionRuntimeState {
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
  #seen = new Map<string, boolean>(); // eventId 身份去重（有界）
  #buffered: RuntimeEventEnvelope[] = []; // 对齐窗口/会话未对齐/gap 重对齐期间的缓冲
  #aligned = true; // 默认实时态；beginAlignment() 进入快照对齐窗口
  #watermarks = new Map<string, SessionSnapshotEnvelope>(); // gap 态记住各会话水位，单点补齐时作为排水起点

  subscribe(cb: () => void): () => void {
    this.#listeners.add(cb);
    return () => this.#listeners.delete(cb);
  }
  getState(): RuntimeState { return this.#state; }
  #commit(next: RuntimeState): void {
    if (next === this.#state) return; // 不可变更新：引用不变=不通知
    this.#state = next;
    this.#emit();
  }
  #emit(): void { for (const cb of this.#listeners) cb(); }

  beginAlignment(): void { this.#aligned = false; }

  /** 快照对齐。返回 'gap' 时：保持缓冲模式与缓冲内容（不丢不假回实时），调用方必须重新获取快照再次调用。 */
  applySnapshot(env: SessionSnapshotEnvelope, extra?: (state: RuntimeState, env: SessionSnapshotEnvelope) => RuntimeState): SnapshotResult {
    if (this.#state.runtimeEpoch !== env.runtimeEpoch) {
      // epoch 变化：旧 epoch 状态全弃；旧 epoch 缓冲事件一律丢弃（不得污染新状态）
      this.#buffered = this.#buffered.filter((e) => e.runtimeEpoch === env.runtimeEpoch);
      this.#state = { runtimeEpoch: env.runtimeEpoch, sessionIndex: [], sessionStates: {}, unread: this.#state.unread };
      this.#emit();
    }
    this.#watermarks.set(env.sessionId, env); // gap 态排水起点也由此可得
    const aligned = alignBuffered(this.#buffered, env);
    if (aligned === undefined) return 'gap'; // 缺口：保持缓冲模式（不清缓冲、不转实时），调用方重取快照
    let next = extra !== undefined ? extra(this.#state, env) : this.#state;
    if (next === this.#state) next = { ...next };
    for (const e of aligned) next = this.#reduce(next, e);
    // 对齐完成后落会话游标：= 最后应用的事件 seq（无应用事件则为水位本身）
    const sid = env.sessionId;
    const base = next.sessionStates[sid] ?? { runs: {} };
    const lastApplied = aligned.length > 0 ? aligned[aligned.length - 1]!.seq : env.lastSeq;
    next = { ...next, sessionStates: { ...next.sessionStates, [sid]: { ...base, cursor: { runtimeEpoch: env.runtimeEpoch, lastAppliedSeq: lastApplied } } } };
    this.#commit(next);
    this.#buffered = [];
    this.#aligned = true;
    return 'aligned';
  }

  /** 实时事件入口（含对齐窗口缓冲）。会话无游标（未对齐）或 seq 缺口时缓冲；seq≤游标丢弃（过期/重复）。 */
  applyEnvelope(env: RuntimeEventEnvelope): ApplyResult {
    if (this.#seen.has(env.eventId)) return 'dedup';
    this.#seen.set(env.eventId, true);
    if (this.#seen.size > 512) { const first = this.#seen.keys().next().value; if (first !== undefined) this.#seen.delete(first); } // P2：长期过期判定结合 seq 水位，见下
    if (!this.#aligned) {
      this.#buffered.push(env);
      // gap 态单点补齐：若恰好衔接已知水位，连续排水（2,3 相继到达即恢复）
      const wm = this.#watermarks.get(env.sessionId);
      if (wm !== undefined && wm.runtimeEpoch === env.runtimeEpoch) {
        this.#drainContiguous(env.sessionId, env.runtimeEpoch, wm.lastSeq + 1);
        // 排水后追平水位 → 该会话状态已一致（≤游标全应用、缓冲无该会话事件），恢复实时态
        const caughtUp = this.#state.sessionStates[env.sessionId]?.cursor;
        if (caughtUp !== undefined && caughtUp.runtimeEpoch === wm.runtimeEpoch && caughtUp.lastAppliedSeq >= wm.lastSeq) this.#aligned = true;
      }
      return 'buffered';
    }
    if (this.#state.runtimeEpoch !== undefined && env.runtimeEpoch !== this.#state.runtimeEpoch) return 'stale-epoch';
    const st = this.#state.sessionStates[env.sessionId];
    const cur = st?.cursor;
    if (cur === undefined) {
      this.#buffered.push(env);
      // gap 态的单点补齐：若该事件恰好衔接已知水位，连续排水（2,3 相继到达即恢复）
      const wm = this.#watermarks.get(env.sessionId);
      if (wm !== undefined && wm.runtimeEpoch === env.runtimeEpoch && env.seq === wm.lastSeq + 1) this.#drainContiguous(env.sessionId, env.runtimeEpoch, env.seq);
      return 'buffered';
    }
    if (env.seq <= cur.lastAppliedSeq) return 'stale-seq'; // 重复/过期：丢弃
    if (env.seq > cur.lastAppliedSeq + 1) { this.#buffered.push(env); return 'gap'; } // 缺口：缓冲+调用方须重对齐
    const next = this.#withCursor(this.#reduce(this.#state, env), env);
    this.#commit(next);
    this.#drainContiguous(env.sessionId, env.runtimeEpoch, env.seq + 1); // 单点补齐后，缓冲中随即连续的事件自动出队
    return 'applied';
  }

  /** 排水：缓冲中恰好衔接游标的连续事件按序出队应用（不连续即停，不猜测中间缺失） */
  #drainContiguous(sid: string, epoch: string, fromSeq: number): void {
    let expected = fromSeq;
    for (;;) {
      const idx = this.#buffered.findIndex((e) => e.sessionId === sid && e.runtimeEpoch === epoch && e.seq === expected);
      if (idx === -1) break;
      const e = this.#buffered.splice(idx, 1)[0]!;
      this.#commit(this.#withCursor(this.#reduce(this.#state, e), e));
      expected = e.seq + 1;
    }
  }

  #withCursor(state: RuntimeState, env: RuntimeEventEnvelope): RuntimeState {
    const prev = state.sessionStates[env.sessionId];
    if (prev === undefined) return state;
    const sessionStates = { ...state.sessionStates, [env.sessionId]: { ...prev, cursor: { runtimeEpoch: env.runtimeEpoch, lastAppliedSeq: env.seq } } };
    return { ...state, sessionStates };
  }

  /** 纯 Reducer：不可变更新（任意子树引用不变除非受影响）。 */
  #reduce(state: RuntimeState, env: RuntimeEventEnvelope): RuntimeState {
    const sid = env.sessionId;
    const prev = state.sessionStates[sid] ?? { runs: {} };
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
    const late = run?.terminated === true; // 旧 Run 迟到：终态已锁，正文/工具结果只补历史，不改执行状态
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

## 2. Runtime 侧信封注入与快照水位（`src/serve/brain.ts` 增量 + `src/shared/envelopeTransport.ts` 全文）

```diff
diff --git a/src/serve/brain.ts b/src/serve/brain.ts
index eaaea6e..c3a3207 100644
--- a/src/serve/brain.ts
+++ b/src/serve/brain.ts
@@ -18,6 +18,7 @@ import { ruleFor, type AskRequest } from '../ui/ask';
 import { startMcpTools, type McpStartResult } from '../mcp/registry';
 import { McpTaskManager, makeTasksTool } from '../mcp/background';
 import { JsonlSession, countMessages, deleteSession, normalizeTitle, renameSessionMeta } from '../session/jsonl';
+import { createEnvelopeTransport } from '../shared/envelopeTransport';
 import { recapSession } from '../session/recap';
 import { assertWorkspaceDir, pushRecent, readRecent, workspaceDirFor } from './workspace';
 import type { AgentEvent } from '../domain/events';
@@ -152,20 +153,8 @@ export class DefaultServeBrain implements ServeBrainInterface {
     const raw = opts.transport ?? wsTransport(opts.hub!);
     // UX-00：事件发射点统一注入信封（eventId/seq/runtimeEpoch/sessionId 附加字段，向后兼容）。
     // seq 分配为同步段——与快照水位捕获互斥（Node 单线程），lastSeq 因此可信。
-    // 逐方法委托：不能用展开——clientCount 是 getter，展开会把构造时刻的值（0）冻成静态属性，
-    // #ask 的零连接判定就永远为真（确认请求静默拒绝），serve 模式权限往返全废（v2.1.0 回归教训）。
-    this.#tx = {
-      broadcastEvent: (e, sid) => {
-        const target = sid ?? 'default';
-        const seq = (this.#eventSeq.get(target) ?? 0) + 1;
-        this.#eventSeq.set(target, seq);
-        raw.broadcastEvent({ ...(e as object), eventId: randomUUID(), seq, runtimeEpoch: this.#runtimeEpoch, sessionId: target } as unknown as AgentEvent, sid);
-      },
-      broadcastSessions: (rows) => raw.broadcastSessions(rows),
-      broadcastProfiles: (rows) => raw.broadcastProfiles?.(rows),
-      broadcastWorkspace: (snap) => raw.broadcastWorkspace?.(snap),
-      get clientCount() { return raw.clientCount; },
-    };
+    // 逐方法委托 + clientCount getter 透传（不能用展开：会把 getter 冻结为构造值 0，#ask 零连接判定恒真）
+    this.#tx = createEnvelopeTransport(raw, this.#runtimeEpoch, this.#eventSeq);
     this.#cwd = opts.cwd;
     this.#autoResume = opts.autoResume;
     // 桌面壳注入 ZUBOL_ASK_TIMEOUT_MS（确认窗兜底下放宽）；CLI 态无此变量仍 120s
```

`src/shared/envelopeTransport.ts`（包装器工厂，clientCount getter 透传可单测）：

```ts
// desktop/shared/envelopeTransport.ts — T-430 UX-00：事件信封包装器工厂（从 RuntimeClient/Brain 中抽出以便单测）。
// clientCount 必须逐方法/getter 透传——对象展开会把 getter 冻结为构造时刻的值（v2.1.1 回归教训）。
import { randomUUID } from 'node:crypto';

export interface EnvelopeTransportRaw {
  broadcastEvent(e: unknown, sessionId?: string): void;
  broadcastSessions?(rows: unknown[]): void;
  broadcastProfiles?(rows: unknown[]): void;
  broadcastWorkspace?(snapshot: unknown): void;
  readonly clientCount: number;
}
export interface EnvelopeTransportOut {
  broadcastEvent(e: unknown, sessionId?: string): void;
  broadcastSessions(rows: unknown[]): void;
  broadcastProfiles?(rows: unknown[]): void;
  broadcastWorkspace?(snapshot: unknown): void;
  readonly clientCount: number;
}

/** 包装原始传输：broadcastEvent 注入 eventId/seq/runtimeEpoch/sessionId；clientCount 动态透传。 */
export function createEnvelopeTransport(raw: EnvelopeTransportRaw, epoch: string, seq: Map<string, number>): EnvelopeTransportOut {
  const out: EnvelopeTransportOut = {
    broadcastEvent: (e, sid) => {
      const target = sid ?? 'default';
      const next = (seq.get(target) ?? 0) + 1;
      seq.set(target, next);
      raw.broadcastEvent({ ...(e as object), eventId: randomUUID(), seq: next, runtimeEpoch: epoch, sessionId: target } as unknown, sid);
    },
    broadcastSessions: (rows) => raw.broadcastSessions?.(rows),
    get clientCount() { return raw.clientCount; },
  };
  if (raw.broadcastProfiles !== undefined) out.broadcastProfiles = (rows) => raw.broadcastProfiles?.(rows);
  if (raw.broadcastWorkspace !== undefined) out.broadcastWorkspace = (snap) => raw.broadcastWorkspace?.(snap);
  return out;
}
```

## 3. P1-4：ask 决策业务失败处理（ask 入口增量全文）

```ts
// 确认窗渲染入口：收数据展示 + 三键决策（Enter=允许 Esc=拒绝 A=总是）；窗口生命周期归 main 管
// 12-01 修复：加载后主动拉一次当前项（zubol:ask-current）——此前只靠 main 在页面加载前 push，事件被丢 → 按钮静默假死
interface AskData { requestId: string; toolName: string; detail: string; queued: number; expiresAt: number }
interface AskBridge {
  current(): Promise<AskData | null>;
  onData(cb: (d: AskData) => void): () => void;
  decide(requestId: string, decision: 'allow' | 'deny' | 'always'): Promise<{ ok: boolean; error?: string }>;
}
const bridge = (window as unknown as { zubolAsk: AskBridge }).zubolAsk;

let cur: AskData | null = null;
let busy = false;
const $ = (id: string): HTMLElement => document.getElementById(id)!;
const BTN_IDS = ['deny', 'always', 'allow'] as const;

function fmt(ms: number): string {
  const s = Math.max(0, Math.ceil(ms / 1000));
  return `${Math.floor(s / 60)}:${String(s % 60).padStart(2, '0')}`;
}

function setBusy(b: boolean): void {
  busy = b;
  for (const id of BTN_IDS) ($(id) as HTMLButtonElement).disabled = b;
}

function tick(): void {
  if (cur === null) return;
  const left = cur.expiresAt - Date.now();
  const el = $('count');
  if (left > 0) {
    el.className = 'count';
    el.textContent = `超时自动拒绝 · 剩余 ${fmt(left)}`;
  } else {
    el.className = 'count timeout';
    el.textContent = '已超时，自动拒绝中…';
    setBusy(true);
  }
}

function render(): void {
  if (cur === null) return;
  $('tool').textContent = cur.toolName;
  $('detail').textContent = cur.detail;
  $('queue').textContent = cur.queued > 0 ? `还有 ${cur.queued} 项排队` : '';
  setBusy(false);
  tick();
}

async function decide(d: 'allow' | 'deny' | 'always'): Promise<void> {
  if (cur === null || busy) return;
  setBusy(true);
  try {
    const r = await bridge.decide(cur.requestId, d);
    if (r === null || r === undefined || r.ok !== true) {
      // 业务失败（过期/他端结清/非当前项）：明确展示失效，并重查当前项——不得停在 busy 假死
      $('queue').textContent = '该确认项已失效或已被处理';
      setBusy(true); // 保持禁用直至重查给出新状态
      const fresh = await bridge.current();
      if (fresh !== null && fresh !== undefined) { cur = fresh; render(); }
    }
  } catch { /* 已被超时结清：result 事件会关窗 */ }
}

for (const [id, d] of [['deny', 'deny'], ['always', 'always'], ['allow', 'allow']] as const) {
  $(id).addEventListener('click', () => { void decide(d); });
}
window.addEventListener('keydown', (e) => {
  if (e.key === 'Enter') { e.preventDefault(); void decide('allow'); }
  else if (e.key === 'Escape') { e.preventDefault(); void decide('deny'); }
  else if (e.key.toLowerCase() === 'a') { e.preventDefault(); void decide('always'); }
});

bridge.onData((d) => { cur = d; render(); });
// 启动拉取兜底：异常不产生未处理 rejection
void bridge.current().then((d) => { if (cur === null && d !== null && d !== undefined) { cur = d; render(); } }).catch(() => {});
setInterval(tick, 1000);
// 启动即置等待态（按钮禁用 + 明示「正在获取」）：数据未到前点了也不该是静默假死
setBusy(true);
$('queue').textContent = '正在获取确认数据…';
void bridge.current().then((d) => {
  if (d !== null && cur === null) { cur = d; render(); }
  else if (cur === null) $('queue').textContent = '暂无待确认项（本窗口即将关闭）';
});
```

## 4. TaskCard + App 接线（P1-5 / P1-6）

TaskCard 全文（两步风险确认 + 操作失败反馈）：

```tsx
// components/task/TaskCard.tsx — UX-04 任务控制面板（V1）：任务名/状态/续跑额度 + 续跑/停止/放弃按钮。
// 数据源=task.status 权威快照（事件增量+轮询）；按钮点击→发 Runtime 请求→刷新快照，本地不改状态（基线 §5.4）。
import { useState } from 'react';
import type { Theme } from '../../theme';

interface TaskRow { taskId: string; status: string; goal: string; active: boolean; recoveryState?: string; budget?: { autoResumeCount: number; maxAutoResumes: number }; runs?: Array<{ runId: string; status: string; termination?: string }> }
export interface TaskSnap { sessionId: string; loaded: boolean; running: boolean; activity?: { taskId: string; active: boolean; runId?: string; attempt?: number; max?: number }; tasks: TaskRow[] }

const STATUS_TEXT: Record<string, string> = {
  active: '进行中', paused: '已暂停（可续跑）', 'paused-exhausted': '续跑额度已用尽',
  completed: '已完成', abandoned: '已放弃',
};

export function TaskCard({ snap, th, fontSize, sessionId, refresh }: { snap: TaskSnap; th: Theme; fontSize: number; sessionId: string; refresh(): void }): JSX.Element {
  const [riskConfirming, setRiskConfirming] = useState(false);
  const [actErr, setActErr] = useState('');
  const tasks = snap.tasks ?? [];
  const cur = tasks.find((t) => t.active) ?? tasks[tasks.length - 1];
  const stText = (t: TaskRow): string => STATUS_TEXT[t.status] ?? t.status;
  const act = (method: string, params: Record<string, unknown>): void => {
    void (window as unknown as { zubol?: { call(m: string, p: Record<string, unknown>): Promise<unknown> } }).zubol?.call(method, params)
      .then(() => { setActErr(''); refresh(); }, () => { setActErr('操作失败：请重试'); refresh(); });
  };
  const lastRun = cur?.runs?.[cur.runs.length - 1];
  return (
    <div>
      <div style={{ display: 'flex', alignItems: 'center', gap: 6, marginBottom: 6 }}>
        <span style={{ color: th.acc, fontSize: fontSize - 2, fontWeight: 700 }}>当前任务</span>
        {snap.running && <span style={{ color: '#5fb87a', fontSize: fontSize - 3 }}>● 执行中</span>}
      </div>
      {cur === undefined && <div style={{ color: th.dim, fontSize: fontSize - 2 }}>（本会话暂无任务；模型用 task 工具可开启长任务）</div>}
      {cur !== undefined && (
        <div style={{ border: `1px solid ${th.line}`, borderRadius: 8, padding: 10, background: th.key === 'paper' ? '#efece2' : '#171c26' }}>
          <div style={{ fontWeight: 700, marginBottom: 4, wordBreak: 'break-word' }}>{cur.goal}</div>
          <div style={{ color: th.dim, fontSize: fontSize - 2, lineHeight: 1.6 }}>
            状态：{cur.recoveryState === 'verify-required' ? '⚠ 待人工核验（副作用未知）' : stText(cur)}
            {cur.budget !== undefined && ` · 续跑额度 ${cur.budget.autoResumeCount}/${cur.budget.maxAutoResumes}`}
            {lastRun?.termination !== undefined && ` · 最近一轮：${lastRun.termination}`}
          </div>
          {actErr !== '' && <div style={{ color: '#e0a34e', fontSize: fontSize - 2, marginTop: 2 }}>⚠ {actErr}</div>}
          {snap.activity !== undefined && snap.activity.active && (
            <div style={{ color: th.dim, fontSize: fontSize - 2, marginTop: 2 }}>
              {snap.activity.runId === undefined ? '· 轮间空隙（自动续跑待发）' : `· 正在执行：${snap.activity.runId}`}
            </div>
          )}
          <div style={{ display: 'flex', gap: 6, marginTop: 8, flexWrap: 'wrap' }}>
            {cur.status !== 'completed' && cur.status !== 'abandoned' && (
              <button onClick={() => act('session.interrupt', { sessionId })} disabled={!snap.running}
                style={{ background: th.panel, border: `1px solid ${th.line}`, borderRadius: 6, color: th.fg, padding: '4px 10px', cursor: snap.running ? 'pointer' : 'default', fontSize: fontSize - 2, opacity: snap.running ? 1 : 0.5 }}>■ 停止</button>
            )}
            {(cur.status === 'paused' || cur.status === 'paused-exhausted' || cur.recoveryState === 'verify-required') && !cur.active && (
              cur.recoveryState === 'verify-required' && !riskConfirming ? (
                <button onClick={() => setRiskConfirming(true)}
                  style={{ background: 'transparent', border: `1px solid ${th.acc}`, borderRadius: 6, color: th.acc, padding: '4px 10px', cursor: 'pointer', fontSize: fontSize - 2 }}>
                  ⚠ 确认风险并续跑
                </button>
              ) : cur.recoveryState === 'verify-required' && riskConfirming ? (
                <div style={{ border: `1px solid ${th.acc}`, borderRadius: 8, padding: 8, marginTop: 4 }}>
                  <div style={{ fontSize: fontSize - 2, marginBottom: 6, wordBreak: 'break-word' }}>
                    任务「{cur.goal.slice(0, 40)}」上轮被中断，可能存在未登记的副作用（文件/外部系统）。确认已核验现场后才会续跑。
                  </div>
                  <div style={{ display: 'flex', gap: 6 }}>
                    <button onClick={() => { setRiskConfirming(false); act('task.resume', { taskId: cur.taskId, sessionId, acknowledgeRisk: true }); }}
                      style={{ background: 'transparent', border: `1px solid ${th.acc}`, borderRadius: 6, color: th.acc, padding: '4px 10px', cursor: 'pointer', fontSize: fontSize - 2 }}>确认，续跑</button>
                    <button onClick={() => setRiskConfirming(false)}
                      style={{ background: 'transparent', border: `1px solid ${th.line}`, borderRadius: 6, color: th.dim, padding: '4px 10px', cursor: 'pointer', fontSize: fontSize - 2 }}>取消</button>
                  </div>
                </div>
              ) : (
                <button onClick={() => act('task.resume', { taskId: cur.taskId, sessionId })}
                  style={{ background: 'transparent', border: `1px solid ${th.acc}`, borderRadius: 6, color: th.acc, padding: '4px 10px', cursor: 'pointer', fontSize: fontSize - 2 }}>▶ 续跑</button>
              )
            )}
            {cur.status !== 'abandoned' && cur.status !== 'completed' && (
              <button onClick={() => { if (window.confirm(`确认放弃任务「${cur.goal.slice(0, 30)}」？`)) act('task.abandon', { taskId: cur.taskId, sessionId }); }}
                style={{ background: 'transparent', border: `1px solid ${th.line}`, borderRadius: 6, color: th.dim, padding: '4px 10px', cursor: 'pointer', fontSize: fontSize - 2 }}>放弃</button>
            )}
          </div>
        </div>
      )}
      {tasks.length > 1 && (
        <div style={{ marginTop: 8 }}>
          <div style={{ color: th.dim, fontSize: fontSize - 3, marginBottom: 2 }}>历史任务（{tasks.length - 1}）</div>
          {tasks.filter((t) => t !== cur).slice(-4).map((t) => (
            <div key={t.taskId} style={{ color: th.dim, fontSize: fontSize - 3, overflow: 'hidden', textOverflow: 'ellipsis', whiteSpace: 'nowrap', padding: '2px 0' }}>
              {t.goal} · {stText(t)}
            </div>
          ))}
        </div>
      )}
    </div>
  );
}
```

App.tsx 增量 diff（请求代际+sessionId 校验+切会话清空+渲染守卫；含 origin 任务行/未读计数/Markdown 接线）：

```diff
diff --git a/desktop/renderer/src/App.tsx b/desktop/renderer/src/App.tsx
index da1b101..4bae546 100644
--- a/desktop/renderer/src/App.tsx
+++ b/desktop/renderer/src/App.tsx
@@ -75,7 +75,7 @@ export function App(): JSX.Element {
       return [...m, { role: 'assistant' as const, text: d }];
     });
     else if (t === 'todo.updated') setTodos((e['todos'] as Array<{ content: string; status: string }>) ?? []); else if (t === 'permission.result') {
-      setMsgs((m) => [...m, { role: 'sys', text: `· 权限确认：${String(e['decision'] ?? '') === 'allow' ? '已允许' : '已拒绝'}` }]);
+      setMsgs((m) => [...m, { role: 'sys', text: String(e['decision'] ?? '') === 'allow' ? '✓ 已授权' : '🚫 已拒绝' }]);
     } else if (t === 'run.started') { setRunning(true); setCurTool(null); setTodos([]); setCommentaries([]); }
     else if (t === 'tool.started') {
       // 批B ModelTurn：正文尾部=本轮旁白（后跟工具=非终稿）→ 降级出正文折进活动区
@@ -157,11 +157,18 @@ export function App(): JSX.Element {
   }, [taskSnap]);
   // UX-04 任务卡：task.status 权威快照（切会话拉取 + 定时 + task.* 事件时刷新）
   const refreshTasks = useCallback((): void => {
-    void w.call('task.status', { sessionId: target }).then((r) => setTaskSnap(r as TaskSnap)).catch(() => {});
+    const gen = ++taskReqGen.current;
+    void w.call('task.status', { sessionId: target }).then((r) => {
+      const snap = r as TaskSnap;
+      // P1-5：旧请求逆序返回不得覆盖（响应 sessionId 必须等于当前请求的会话）
+      if (gen === taskReqGen.current && snap.sessionId === target) setTaskSnap(snap);
+    }).catch(() => {});
   }, [target]);
+  const taskReqGen = useRef(0);
   const refreshTasksRef = useRef<() => void>(() => {});
   refreshTasksRef.current = refreshTasks;
   useEffect(() => {
+    setTaskSnap(null); // P1-5：切会话清空，避免残留上一会话任务卡
     refreshTasksRef.current();
     const timer = window.setInterval(() => refreshTasksRef.current(), 6000);
     return () => window.clearInterval(timer);
@@ -192,6 +199,10 @@ export function App(): JSX.Element {
             <span style={{ overflow: 'hidden', textOverflow: 'ellipsis', whiteSpace: 'nowrap' }}>{workspace.path !== '' ? workspace.path.split(/[\\/]/).filter(Boolean).pop() : '选择工作区…'}</span>
           </button>
           <span style={{ flex: 1 }} />
+          <button onClick={() => setPanelClosed((v) => !v)} title={panelClosed ? '打开任务面板' : '收起任务面板'}
+            style={{ background: th.panel, border: `1px solid ${th.line}`, borderRadius: 6, color: panelClosed ? th.dim : th.acc, padding: '4px 10px', cursor: 'pointer', fontSize: fontSize - 2 }}>
+            任务面板
+          </button>
           <button onClick={() => setTab('models')} style={{ background: th.panel, border: `1px solid ${th.line}`, borderRadius: 6, color: th.acc, padding: '4px 10px', cursor: 'pointer', display: 'flex', alignItems: 'center', gap: 6 }}>
             <Icon name="gear" size={14} />设置
           </button>
@@ -257,7 +268,7 @@ export function App(): JSX.Element {
           mode={modes[target] ?? 'default'} setMode={setMode}
           onSend={send} onInterrupt={() => { void w.call('session.interrupt', {}).catch(() => {}); }} />
       </div>
-      {taskSnap !== null && taskSnap.tasks.length > 0 && !panelClosed && (
+      {taskSnap !== null && taskSnap.sessionId === target && taskSnap.tasks.length > 0 && !panelClosed && (
         <div style={{ width: 290, borderLeft: `1px solid ${th.line}`, padding: 10, overflowY: 'auto', background: th.panel }}>
           <div style={{ display: 'flex', alignItems: 'center', gap: 6, marginBottom: 6 }}>
             <span style={{ color: th.acc, fontSize: fontSize - 2, fontWeight: 700, flex: 1 }}>任务</span>
@@ -267,11 +278,18 @@ export function App(): JSX.Element {
           {todos.length > 0 && (
             <div style={{ marginTop: 12 }}>
               <div style={{ color: th.acc, fontSize: fontSize - 2, fontWeight: 700, marginBottom: 4 }}>Todo</div>
-              {todos.map((td, i) => (
-                <div key={i} style={{ fontSize: fontSize - 2, padding: '2px 0', color: td.status === 'completed' ? th.dim : th.fg }}>
-                  {td.status === 'completed' ? '☑' : td.status === 'in_progress' ? '◐' : '○'} {td.content}
-                </div>
-              ))}
+              {(() => {
+                const done = todos.filter((td) => td.status === 'completed');
+                const open = todos.filter((td) => td.status !== 'completed');
+                return (<>
+                  {open.map((td, i) => (
+                    <div key={i} style={{ fontSize: fontSize - 2, padding: '2px 0', color: td.status === 'in_progress' ? th.acc : th.fg }}>
+                      {td.status === 'in_progress' ? '◐' : '○'} {td.content}
+                    </div>
+                  ))}
+                  {done.length > 0 && <div style={{ color: th.dim, fontSize: fontSize - 3, padding: '2px 0' }}>☑ 已完成 {done.length} 项（已折叠）</div>}
+                </>);
+              })()}
             </div>
           )}
         </div>
```

## 5. 测试全文

### runtimeStore.test.ts（九类 + r2 新增断言：通知次数/引用稳定/seq 回退丢弃/gap 不应用不通知/游标落位）

```ts
// tests/runtimeStore.test.ts — T-430 UX-00 / T-431-r2：RuntimeStore 回放验收（不可变更新+订阅通知+seq 水位）。
import { describe, expect, test } from 'bun:test';
import { RuntimeStore } from '../desktop/shared/runtimeStore';
import { alignBuffered, type RuntimeEventEnvelope, type SessionSnapshotEnvelope } from '../desktop/shared/runtimeEvents';

const EPOCH = 'epoch-1';
let idn = 0;
/** seq 必须显式传入（测试对 seq 完全 determinstic） */
const env = (type: string, seq: number, extra: Record<string, unknown> = {}, sid = 's1', runId?: string): RuntimeEventEnvelope => ({
  eventId: `e${++idn}`, sessionId: sid, seq, runtimeEpoch: EPOCH, type, payload: { type, runId, ...extra }, ...(runId !== undefined ? { runId } : {}),
});
const snap = (lastSeq: number, sid = 's1', epoch = EPOCH): SessionSnapshotEnvelope => ({ sessionId: sid, runtimeEpoch: epoch, lastSeq, snapshot: {} });

describe('UX-00 RuntimeStore 回放验收（r2）', () => {
  test('①实时事件触发订阅通知且状态引用变化；连续相同 delta 不丢', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applySnapshot(snap(0));
    const before = store.getState();
    let notified = 0;
    store.subscribe(() => { notified += 1; });
    store.applyEnvelope(env('run.started', 1, {}, 's1', 'r1'));
    store.applyEnvelope(env('provider.text_delta', 2, { delta: 'ha' }, 's1', 'r1'));
    store.applyEnvelope(env('provider.text_delta', 3, { delta: 'ha' }, 's1', 'r1'));
    expect(notified).toBe(3);
    expect(store.getState()).not.toBe(before);
    expect(store.getState().sessionStates.s1!.runs.r1!.tail).toBe('haha');
  });

  test('②seq 回退/重复丢弃（不通知不变化）；seq 跳跃 → gap 缓冲不应用；补齐后按序应用', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applySnapshot(snap(0));
    store.applyEnvelope(env('run.started', 1, {}, 's1', 'r1'));
    store.applyEnvelope(env('provider.text_delta', 2, { delta: 'a' }, 's1', 'r1'));
    const before = store.getState();
    let notified = 0;
    store.subscribe(() => { notified += 1; });
    expect(store.applyEnvelope({ ...env('provider.text_delta', 1, { delta: '旧' }, 's1', 'r1'), seq: 1 })).toBe('stale-seq'); // 回退（=已应用）
    expect(store.applyEnvelope({ ...env('run.started', 2, {}, 's1', 'r9'), seq: 2 })).toBe('stale-seq'); // 重复 seq
    expect(store.getState()).toBe(before);
    expect(notified).toBe(0);
    expect(store.applyEnvelope({ ...env('provider.text_delta', 9, { delta: '缺口' }, 's1', 'r1'), seq: 9 })).toBe('gap');
    expect(store.getState()).toBe(before); // gap 不应用不通知
    expect(notified).toBe(0);
    expect(store.applyEnvelope({ ...env('provider.text_delta', 3, { delta: 'b' }, 's1', 'r1'), seq: 3 })).toBe('applied');
    expect(store.applyEnvelope({ ...env('provider.text_delta', 4, { delta: 'c' }, 's1', 'r1'), seq: 4 })).toBe('applied');
    expect(notified).toBe(2);
    expect(store.getState().sessionStates.s1!.runs.r1!.tail).toBe('abc'); // 缓冲的 seq9 缺口事件未被抢先应用
  });

  test('③旧 Run 迟到事件只补自身历史，不触碰新 Run 活动状态', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applySnapshot(snap(0));
    store.applyEnvelope(env('run.started', 1, {}, 's1', 'rA'));
    store.applyEnvelope(env('run.completed', 2, { terminalPersisted: true }, 's1', 'rA'));
    store.applyEnvelope(env('run.started', 3, {}, 's1', 'rB'));
    store.applyEnvelope(env('provider.text_delta', 4, { delta: 'B 的输出' }, 's1', 'rB'));
    store.applyEnvelope(env('provider.text_delta', 5, { delta: 'A 的迟到输出' }, 's1', 'rA'));
    const s1 = store.getState().sessionStates.s1!;
    expect(s1.activeRunId).toBe('rB');
    expect(s1.runs.rB!.tail).toBe('B 的输出');
    expect(s1.runs.rA!.tail).toBe('A 的迟到输出');
    expect(s1.runs.rA!.terminated).toBe(true);
  });

  test('④终态 latch：第一条终态即锁；终态后非终态不回退、重复终态不覆盖', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applySnapshot(snap(0));
    store.applyEnvelope(env('run.started', 1, {}, 's1', 'r1'));
    store.applyEnvelope(env('run.completed', 2, { terminalPersisted: true }, 's1', 'r1'));
    store.applyEnvelope(env('tool.started', 3, { toolName: 'bash' }, 's1', 'r1'));
    store.applyEnvelope(env('run.failed', 4, { reason: '迟到失败' }, 's1', 'r1'));
    const run = store.getState().sessionStates.s1!.runs.r1!;
    expect(run.executionStatus).toBe('done');
    expect(run.persistenceStatus).toBe('saved');
    expect(run.terminated).toBe(true);
  });

  test('⑤terminalPersisted=false → persistenceStatus=unsaved', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applySnapshot(snap(0));
    store.applyEnvelope(env('run.started', 1, {}, 's1', 'r1'));
    store.applyEnvelope(env('run.completed', 2, { terminalPersisted: false }, 's1', 'r1'));
    expect(store.getState().sessionStates.s1!.runs.r1!.persistenceStatus).toBe('unsaved');
  });

  test('⑥epoch 变化（Runtime 重启）：旧状态全弃、旧 epoch 缓冲丢弃、不污染新状态', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applyEnvelope(env('run.started', 1, {}, 's1', 'rOld'));
    const res = store.applySnapshot(snap(0, 's1', 'epoch-2'));
    expect(res).toBe('aligned');
    store.applyEnvelope({ ...env('run.started', 1, {}, 's1', 'rNew'), runtimeEpoch: 'epoch-2', seq: 1 });
    const s1 = store.getState().sessionStates.s1!;
    expect(s1.runs.rOld).toBeUndefined();
    expect(s1.runs.rNew).toBeDefined();
  });

  test('⑦快照水位对齐：≤水位丢弃；缺口 → 返回 gap 保持缓冲不假回实时；单点补齐自动排水；新快照重对齐', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applyEnvelope({ ...env('user.prompt', 1, { text: '水位内' }, 's1'), seq: 1 });
    store.applyEnvelope({ ...env('provider.text_delta', 3, { delta: '补' }, 's1', 'r1'), seq: 3 }); // 缺 2
    expect(store.applySnapshot(snap(1))).toBe('gap'); // 缺口：保持缓冲（不清缓冲、不转实时）
    const before = store.getState();
    let notifiedBefore = 0;
    store.subscribe(() => { notifiedBefore += 1; });
    expect(store.applyEnvelope({ ...env('provider.text_delta', 4, { delta: '仍缺口' }, 's1', 'r1'), seq: 4 })).toBe('buffered');
    expect(store.getState()).toBe(before); // gap 态不应用不通知
    expect(notifiedBefore).toBe(0);
    store.applyEnvelope({ ...env('run.started', 2, {}, 's1', 'r1'), seq: 2 }); // 单点补齐：自动排水 2→3→4（seq4 在 gap 期已缓冲、现已连续）
    expect(store.getState().sessionStates.s1!.runs.r1!.tail).toBe('补仍缺口');
    expect(store.getState().sessionStates.s1!.cursor!.lastAppliedSeq).toBe(4);
    store.applyEnvelope({ ...env('provider.text_delta', 5, { delta: '…继续' }, 's1', 'r1'), seq: 5 });
    expect(store.getState().sessionStates.s1!.runs.r1!.tail).toBe('补仍缺口…继续');
    expect(store.getState().sessionStates.s1!.cursor!.lastAppliedSeq).toBe(5);
    const res = store.applySnapshot(snap(5, 's1')); // 新快照重对齐：正常
    expect(res).toBe('aligned');
  });

  test('⑧双 Session 并发：A 更新不触碰 B 子树引用', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applySnapshot(snap(0));
    store.applyEnvelope(env('run.started', 1, {}, 's1', 'ra'));
    store.applyEnvelope(env('run.started', 1, {}, 's2', 'rb'));
    const s1Before = store.getState().sessionStates.s1;
    store.applyEnvelope(env('provider.text_delta', 2, { delta: 'B' }, 's2', 'rb'));
    expect(store.getState().sessionStates.s1).toBe(s1Before);
  });

  test('⑨对齐后游标落位：快照无后继事件时游标=水位；seq=5 重复丢弃、seq=6 正常应用', () => {
    const store = new RuntimeStore();
    store.beginAlignment();
    store.applyEnvelope({ ...env('user.prompt', 5, { text: 'x' }, 's1'), seq: 5 });
    store.applySnapshot(snap(5));
    expect(store.getState().sessionStates.s1!.cursor).toEqual({ runtimeEpoch: EPOCH, lastAppliedSeq: 5 });
    const before = store.getState();
    store.applyEnvelope({ ...env('user.prompt', 5, { text: '重复' }, 's1'), seq: 5 });
    expect(store.getState()).toBe(before);
    store.applyEnvelope({ ...env('run.started', 6, {}, 's1', 'r6'), seq: 6 });
    expect(store.getState().sessionStates.s1!.cursor!.lastAppliedSeq).toBe(6);
  });
});
```

### envelopeTransport.test.ts（clientCount 动态透传 0→1→0 + 信封字段注入）

```ts
// tests/envelopeTransport.test.ts — T-431 复审：clientCount getter 必须动态透传（对象展开冻结=回归）。
import { describe, expect, test } from 'bun:test';
import { createEnvelopeTransport } from '../src/shared/envelopeTransport';

describe('createEnvelopeTransport（clientCount 动态透传）', () => {
  test('底层连接数变化时包装层同步返回（0→1→0），不得冻结为构造值', () => {
    const raw = { clientCount: 0, broadcastEvent: () => {}, broadcastSessions: () => {} };
    const wrapped = createEnvelopeTransport(raw, 'epoch-1', new Map());
    expect(wrapped.clientCount).toBe(0);
    raw.clientCount = 1;
    expect(wrapped.clientCount).toBe(1); // 冻结实现在这里就会失败
    raw.clientCount = 0;
    expect(wrapped.clientCount).toBe(0);
  });

  test('事件注入信封字段：eventId/seq 单调递增/runtimeEpoch/sessionId 附加（原字段保留）', () => {
    const seq = new Map<string, number>();
    const sent: unknown[] = [];
    const raw = { clientCount: 1, broadcastEvent: (e: unknown) => sent.push(e) };
    const wrapped = createEnvelopeTransport(raw, 'ep-9', seq);
    wrapped.broadcastEvent({ type: 'run.started', runId: 'r1' }, 's1');
    wrapped.broadcastEvent({ type: 'provider.text_delta', runId: 'r1' }, 's1');
    expect(seq.get('s1')).toBe(2);
    const first = sent[0] as { eventId: string; seq: number; runtimeEpoch: string; sessionId: string; type: string };
    expect(first.type).toBe('run.started');
    expect(first.seq).toBe(1);
    expect(first.runtimeEpoch).toBe('ep-9');
    expect(first.sessionId).toBe('s1');
    expect(typeof first.eventId).toBe('string');
    expect(sent[1] && (sent[1] as { seq: number }).seq).toBe(2);
  });
});
```

### 其余触达测试的增量（rpcAppTask 期望更新 / taskBoot T-ev 等收尾对齐）

```diff

```

## 6. 集成证据（P1-3 部分回应）

如实声明：**RuntimeStore 尚未接管 Renderer 主事件链**（App.tsx 换线=UX-00 收口独立交付，未谎称完成）。本材料证明的是核心数据结构与纯函数正确；主链接入需要的真实调用链（Main relay → preload → adapter → store → selector → UI）在 UX-00 收口交付，其验收含 GPT 要求的「事件进入 Store 后 UI 正确更新」集成测试。

clientCount 动态透传已补独立回归测试（§5 envelopeTransport.test.ts 第一条）。

