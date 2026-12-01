# T-431-r4 送审材料：插桩取证与 Session 级对齐修复

- 日期：2026-12-01
- 取证基线：`4c95d65`（r2 签核态）+ r3 WIP 存档源码 `r3-WIP-runtimeStore-session-alignment.ts`（逐行原样+纯日志插桩）
- 修复提交：`7f5daca`（本仓 `desktop/shared/runtimeStore.ts`、`desktop/shared/runtimeEvents.ts`、`tests/runtimeStore.test.ts`）
- 验证：`bun test` 774 pass / 0 fail（81 文件）；根 `bunx tsc --noEmit` 零错；desktop tsc 仅剩 `src/bootstrap.ts` 基线遗留错（干净 HEAD 上原样存在，与本次无关，已核实）
- 服从纪律：先插桩取证、拿确定性 trace，后一次性落修复；预期结果变更全部附语义论证（§6），无一处迁就实现改断言

---

## 1. 插桩方案（对应 GPT 点位表）

插桩副本 `temporary file/store-trace.ts`：逻辑体 = r3 WIP 存档逐行原样，仅插入 `console.error` 日志（不改任何分支）。六类必录信息落位：

| 必录项 | 落位 |
|---|---|
| traceId | `setTraceId()` 按场景设置（S1/S2） |
| step | 自增步号 `[trace S1#07]` |
| git commit | 驱动脚本头部打印 `4c95d65` + 被插桩源码路径 |
| 用例名 | 场景标题（S1=⑦ 快照水位对齐序列；S2=实时缺口排水起点） |
| 点位 | applyEnvelope 入口/出口、未对齐分支进/出、实时缺口分支、realtime apply、applySnapshot 入口/epoch 切换/应用集/出口、alignBuffered 入口（含 input 集合）/逐元素比较/出口、drainContiguous 入口/逐命中/停止点 |
| 状态快照 | 每步打印 `aligned/cursor/buffer/tail`（驱动层）+ 分支行内 buffer 前后值 |

说明：r3 当轮 `runtimeEvents.ts` 未单独存档，插桩副本内联重建 `alignBuffered`（语义=GPT §2.4 纯函数排序校验）。该重建对结论无影响——trace 证明其输入为空数组（§2 根因一），任何正确实现对空输入都返回 vacuous aligned，与当轮实测行为一致。

驱动：`temporary file/dbg-r4-trace.ts`（修复前取证）→ 输出 `temporary file/trace-r4.log`；`temporary file/dbg-r4-fixed.ts`（修复后同序列对照）。

## 2. 修复前 trace 全文（节选关键步，全文见 trace-r4.log）

```
[trace S1#01] applyEnvelope ENTER sid=s1 seq=1 type=user.prompt epoch=epoch-1 | session=∅
[trace S1#02] unaligned branch: seq=1 buffer(before)=[]
[trace S1#03] no matching watermark → 无排水尝试
[trace S1#04] unaligned branch EXIT return='buffered' buffer(after)=[] | aligned=false cursor=∅ buffer=[]
  [state] after seq1: aligned=false cursor=∅ buffer=[] tail=""
[trace S1#06] unaligned branch: seq=3 buffer(before)=[]            ← seq3 同样没入缓冲
[trace S1#08] unaligned branch EXIT return='buffered' buffer(after)=[]
[trace S1#09] applySnapshot ENTER sid=s1 epoch=epoch-1 lastSeq=1 | aligned=false cursor=∅ buffer=[]
[trace S1#11] alignBuffered: input=[] filtered(live)=[] ...        ← ★align 根本没见过 seq1/seq3
[trace S1#12] alignBuffered exit: ALIGNED events=[] lastSeq=1      ← 空输入虚真对齐
[trace S1#13] applySnapshot applying 0 buffered event(s): []
[trace S1#14] applySnapshot EXIT aligned lastApplied=1             ← snap(1) 假回实时
S1 step3: applySnapshot(snap(1)) → aligned   ←★ 与语义（必 gap）矛盾的现象，完整解释链如上
[trace S1#16] realtime gap branch: seq=4 > cursor+1=2 → 入缓冲+转未对齐
[trace S1#21] drainContiguous ENTER sid=s1 from=2 buffer=[4]
[trace S1#22] drainContiguous STOP at expected=2（缓冲无此 seq）   ← seq2 自己也没入缓冲（同一缺陷）
  [state] after seq2: aligned=false cursor=1 buffer=[4] tail=""    ← 会话永久卡死未对齐态

[trace S2#10] applyEnvelope ENTER sid=s1 seq=5 ... | aligned=true cursor=1 buffer=[]
[trace S2#11] realtime gap branch: seq=5 > cursor+1=2 → 入缓冲+转未对齐
[trace S2#13] applyEnvelope ENTER sid=s1 seq=2 ... | aligned=false cursor=1 buffer=[5]
[trace S2#15] drain attempt from watermark: start=1                ← ★游标=1 比水位=0 新，起点却用 wm+1=1
[trace S2#17] drainContiguous STOP at expected=1（缓冲无此 seq）   ← seq1 早已应用、不在缓冲
  [state] after seq2: aligned=false cursor=1 buffer=[5] tail=""    ← seq2 该立即应用却滞留
```

## 3. 根因定谳（GPT 问「seq1/seq3 在哪一步被消费」）

**答：从未被消费。** 两个根因，均有 trace 铁证：

| # | 根因 | 铁证 | 后果链 |
|---|---|---|---|
| 1 | r3 未对齐分支**缺 push**（GPT 指认属实） | S1#02/06/08：seq1、seq3 进未对齐分支，buffer before/after 均为 `[]`；S1#11：alignBuffered `input=[]` | 事件在分支入口静默蒸发 → snap(1) 对空缓冲虚真对齐（S1#12）→ 假回实时（`aligned` 假象）→ r3 存档测试 ⑦ 实测 aligned 与语义矛盾的全部解释 |
| 2 | 排水起点**错用快照水位** `wm.lastSeq+1`（本次插桩新发现） | S2#15：cursor=1 > wm=0 时起点仍算 1；S2#17：找早已应用的 seq1 → 停 | 实时缺口后（游标保留且比水位新），补齐事件永远不排水；S1 step5 展示复合效果：seq2 事件因根因一也没入缓冲，双重卡死 |

## 4. 修复内容（一次性落齐，commit `7f5daca`）

对应 GPT r3 复审结论逐条闭合：

1. **未对齐分支补 push**：事件先入会话专属缓冲（`[...st.alignment.buffered, env]` 不可变替换 + `#commit` 通知），再尝试排水——顺序=先入缓冲后排水（GPT 指定结构）。
2. **缓冲 seq 去重**（`#bufferHasSeq`）：同 epoch 同 seq 首到为准，重发返回 `'stale-seq'`；`#seen` 语义=已接收身份去重（eventId），与 seq 顺序/缺口正交，文件头注释明示。
3. **排水起点改游标优先**（`#coveredSeq`）：`cursor+1`（epoch 匹配）> 快照水位 `wm.lastSeq+1`（epoch 匹配）> 无基线不排水；排水统一走 `#commit`；缓冲清空且游标在位 → 恢复实时态（aligned=true）。
4. **alignBuffered 定稿 kind 语义**（GPT §2.4）：`{kind:'aligned', events, lastSeq} | {kind:'gap', missingSeq, buffered}`，排序后从 `lastSeq+1` 校验连续性；`[1,3]+snap(1)` 必返回 gap（单测 ⑬ 断言）。
5. **迟到旧快照 no-op**（r4 新增防御）：同 epoch 且 `lastSeq ≤ cursor.lastAppliedSeq` 的快照直接返回 `'aligned'`——不回退游标、不回退水位、零状态变化（单测 ⑫ 断言引用不变+零通知）。
6. **gap 态快照剪枝缓冲**：≤水位（快照内容已覆盖）与跨 epoch 滞留事件剔除，滞留集保留；他会话缓冲不受影响（单测 ⑧/⑨）。
7. **epoch 切换清水位表**：真切换（state.epoch 已定谳且不同）才全弃重建；首个快照走 adopt 分支保留等快照缓冲（否则 ⑦ 序列的缓冲会被首个快照误吞——实现期自查发现并修）。

## 5. 修复后同序列对照（dbg-r4-fixed 实跑输出）

| 步骤 | 修复前（trace） | 修复后 |
|---|---|---|
| S1: seq1 / seq3 入缓冲 | `buffer=[]` 蒸发 | `buffer=[1]` → `[1,3]` |
| S1: snap(1) | **假 aligned** | **gap**（buffer 剪为 [3]） |
| S1: seq4 | buffered | buffered（`[3,4]`） |
| S1: seq2 补齐 | 双重卡死 | **applied**：排水 2,3,4 → tail=`补仍缺口`、cursor=4、恢复实时 |
| S2: seq2 到达 | 滞留缓冲 | **applied 立即排水**（cursor=2、tail=`二`） |

## 6. 验收测试（13 类全绿）与预期变更论证

`tests/runtimeStore.test.ts` 全量重写，`bun test` 774/0。对照 r3 存档测试，**三处预期变更均有语义论证**（非迁就实现）：

| 用例 | 变更 | 论证 |
|---|---|---|
| ② | 删除 r3 存档的「重发 seq9 新 eventId」与 `.slice(2)` 断言 hack，改为 seq8 排水连带缓冲 seq9 出队，tail=`ax3x4x5x6x7x8缺口` | r3 存档 ② 期望 seq3..8 返回 'applied'，但 r3 存档实现（未对齐分支一律 return 'buffered' + 排水起点 wm+1）不可能产出该结果——存档测试内部自相矛盾；r4 排水语义修好后该序列自然全 'applied' |
| ⑧ | B 会话首事件（从未对齐过）返回 'buffered'，非存档的 'gap' | `'gap'` 契约收窄为两种确定语义：快照对齐失败、实时缺口（游标在位）。从未对齐会话的入缓冲事件不构成「缺口」——它没有被期待连续的基线；调用方无需重取快照，等本会话快照即可 |
| ⑩ | 衔接游标的事件（seq2/seq3）返回 'applied'，非存档的 'buffered' | ApplyResult 契约明确化（文件头注释）：'applied'=调用结束时该 seq 已进入状态（含经排水）。若返回 'buffered'，调用方会误判需要重取快照——状态明明已追平。tail/cursor/aligned 断言与存档一致（二三四五/cursor=5/恢复实时） |

13 类清单：①通知+引用变化（缓冲事件也通知）②回退/重复丢弃+实时缺口转重对齐+逐点排水+缓冲清空恢复实时 ③旧 Run 迟到补历史 ④终态 latch ⑤unsaved ⑥epoch 重启全弃 ⑦GPT 点名序列（buffer [1,3]+snap(1)→gap；gap 态缓冲；seq 去重；单点补齐排水 2,3,4；重复快照 no-op）⑧双会话互不触碰+快照游标=水位 ⑨双会话各自快照只消费自己缓冲 ⑩乱序交错（5 gap/4 buffered/2 applied/3 applied）⑪epoch 切换旧缓冲不混入 ⑫迟到旧快照 no-op（引用不变+零通知+游标不回退）⑬alignBuffered 纯函数五断言（含 GPT 点名 [1,3]+snap(1)→gap missingSeq=2）

## 7. 全量源码

### 7.1 desktop/shared/runtimeEvents.ts

```ts
// desktop/shared/runtimeEvents.ts — T-430 UX-00：事件信封类型与快照水位对齐纯函数（零依赖，bun 直测）。
// T-431-r4：alignBuffered 定稿为纯函数排序校验——返回 kind 判别联合，断档给出 missingSeq（GPT §2.4）。
export interface RuntimeEventEnvelope {
  eventId: string;      // 发射点 uuid：重复投递去重唯一依据
  sessionId: string;
  runId?: string;
  seq: number;          // Runtime 实例内、该 Session 事件流内单调递增（1 起）
  runtimeEpoch: string; // Runtime 实例标识：重启即新值，旧 epoch 事件全弃
  type: string;
  payload: unknown;     // 原事件整体（AgentEvent）
}

export interface SessionSnapshotEnvelope {
  sessionId: string;
  runtimeEpoch: string;
  lastSeq: number;      // 快照内容已包含的最后一条事件 seq（水位）
  snapshot: unknown;
}

export type AlignOutcome =
  | { kind: 'aligned'; events: RuntimeEventEnvelope[]; lastSeq: number } // lastSeq=应用集末尾 seq（空集=水位本身）
  | { kind: 'gap'; missingSeq: number; buffered: RuntimeEventEnvelope[] }; // buffered=剪枝后（>水位、本会话本 epoch）仍滞留的事件

/** 水位对齐（基线 v1.2 §4.3 五步的纯函数核）：
 *  输入订阅缓冲 + 快照水位 → 排序后从 lastSeq+1 起校验连续性：
 *  aligned=应用集连续；gap=断档，missingSeq 指出第一个缺失位。
 *  ≤水位与跨会话/跨 epoch 事件不进应用集（快照内容已覆盖 ≤ 水位部分）。 */
export function alignBuffered(buffered: RuntimeEventEnvelope[], snapshot: SessionSnapshotEnvelope): AlignOutcome {
  const live = buffered
    .filter((e) => e.runtimeEpoch === snapshot.runtimeEpoch && e.sessionId === snapshot.sessionId && e.seq > snapshot.lastSeq)
    .sort((a, b) => a.seq - b.seq);
  let expected = snapshot.lastSeq + 1;
  for (const e of live) {
    if (e.seq !== expected) return { kind: 'gap', missingSeq: expected, buffered: live };
    expected = e.seq + 1;
  }
  return { kind: 'aligned', events: live, lastSeq: expected - 1 };
}
```

### 7.2 desktop/shared/runtimeStore.ts

```ts
// desktop/shared/runtimeStore.ts — T-430 UX-00：RuntimeStore（零依赖纯 TS；不可变更新+订阅通知）。
// T-431-r4：对齐状态/缓冲/水位全部 Session 级——单会话快照只消费本会话缓冲；实时缺口使该会话进入重对齐态。
// r4 根因修复（插桩 trace 定谳）：
// ①未对齐分支事件先入会话缓冲（原码缺 push，事件静默丢失——trace S1#02/06/11 实证）；
// ②排水起点优先 cursor+1（原码错用水位 wm+1，实时缺口后排水起点落后于游标——trace S2#15 实证）；
// ③同 epoch 且 lastSeq≤游标的迟到旧快照 no-op，不得回退游标；
// ④gap 态快照推进水位并剪枝缓冲（≤水位事件已被快照内容覆盖）；
// ⑤排水统一走 #commit（不可变更新+通知）。
// ApplyResult 契约：'applied'=本次调用结束时该 seq 已进入状态（含经排水）；'buffered'=已入缓冲未应用；
// 'gap'=暴露缺口（会话已转重对齐态，调用方须重取快照）；eventId=身份去重（#seen 记录"已接收"），
// seq=顺序与缺口，缓冲内按 seq 去重（首到为准）。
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
  aligned: boolean;                 // 已建立水位且缓冲清空=实时消费
  runtimeEpoch: string;
  buffered: RuntimeEventEnvelope[]; // 等快照/缺口重对齐期间的会话专属缓冲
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

const EMPTY_RUN = (): RunPresentation => ({ executionStatus: 'streaming', persistenceStatus: 'unknown', tail: '', tools: [] });
const NO_BASE = Number.NEGATIVE_INFINITY; // 无快照无游标：没有任何"已覆盖"基线

export class RuntimeStore {
  #state: RuntimeState = { sessionIndex: [], sessionStates: {}, unread: 0 };
  #listeners = new Set<() => void>();
  #seen = new Map<string, boolean>(); // eventId 已接收去重（有界）
  #watermarks = new Map<string, SessionSnapshotEnvelope>(); // 各会话最近快照水位（gap 态排水兜底起点）

  subscribe(cb: () => void): () => void {
    this.#listeners.add(cb);
    return () => { this.#listeners.delete(cb); };
  }
  getState(): RuntimeState { return this.#state; }
  #commit(next: RuntimeState): void {
    if (next === this.#state) return; // 不可变更新：引用不变=不通知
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

  /** 已覆盖基线：游标优先（实时推进比快照水位新），其次水位；均无=无基线。 */
  #coveredSeq(sid: string, epoch: string): number {
    let covered = NO_BASE;
    const cur = this.#state.sessionStates[sid]?.cursor;
    if (cur !== undefined && cur.runtimeEpoch === epoch) covered = cur.lastAppliedSeq;
    const wm = this.#watermarks.get(sid);
    if (wm !== undefined && wm.runtimeEpoch === epoch) covered = Math.max(covered, wm.lastSeq);
    return covered;
  }

  /** 会话缓冲是否已有同 epoch 同 seq 事件（seq 去重：首到为准）。 */
  #bufferHasSeq(st: SessionRuntimeState, env: RuntimeEventEnvelope): boolean {
    return st.alignment.buffered.some((e) => e.runtimeEpoch === env.runtimeEpoch && e.seq === env.seq);
  }

  /** 快照对齐（Session 级）：只消费本会话缓冲；他会话缓冲与对齐状态不受影响。gap=本会话保持未对齐，调用方重取快照。 */
  applySnapshot(env: SessionSnapshotEnvelope, extra?: (state: RuntimeState, env: SessionSnapshotEnvelope) => RuntimeState): SnapshotResult {
    if (this.#state.runtimeEpoch !== env.runtimeEpoch) {
      if (this.#state.runtimeEpoch !== undefined) {
        // 真 epoch 切换：旧 epoch 状态与水位全弃（旧缓冲随会话重建一并消失），不得污染新状态
        this.#watermarks.clear();
        this.#state = { runtimeEpoch: env.runtimeEpoch, sessionIndex: [], sessionStates: {}, unread: this.#state.unread };
      } else {
        // 首个快照定谳 epoch：保留等快照的会话缓冲（对齐按本会话本 epoch 过滤，异源事件随之剪除）
        this.#state = { ...this.#state, runtimeEpoch: env.runtimeEpoch };
      }
      this.#emit();
    }
    const st0 = this.#state.sessionStates[env.sessionId];
    // 迟到旧快照（同 epoch 且水位 ≤ 游标）：内容已覆盖，no-op——不得回退游标、不得回退水位
    if (st0 !== undefined && st0.alignment.aligned && st0.cursor !== undefined
      && st0.cursor.runtimeEpoch === env.runtimeEpoch && st0.cursor.lastAppliedSeq >= env.lastSeq) return 'aligned';
    this.#watermarks.set(env.sessionId, env);
    this.#state = this.#ensureSession(this.#state, env.sessionId, env.runtimeEpoch);
    const st = this.#state.sessionStates[env.sessionId]!;
    const res = alignBuffered(st.alignment.buffered, env);
    if (res.kind === 'gap') {
      // 剪枝：≤水位（快照内容已覆盖）与跨 epoch 的滞留事件剔除；他会话不受影响
      const pruned = res.buffered;
      if (pruned.length !== st.alignment.buffered.length || pruned.some((e, i) => e !== st.alignment.buffered[i])) {
        const sessionStates = { ...this.#state.sessionStates, [env.sessionId]: { ...st, alignment: { ...st.alignment, buffered: pruned } } };
        this.#commit({ ...this.#state, sessionStates });
      }
      return 'gap'; // 本会话仍缺口：保持未对齐+缓冲（不丢不清）
    }
    let next = extra !== undefined ? extra(this.#state, env) : this.#state;
    if (next === this.#state) next = { ...next };
    for (const e of res.events) next = this.#reduce(next, e);
    const base = next.sessionStates[env.sessionId] ?? { runs: {} };
    const lastApplied = res.events.length > 0 ? res.events[res.events.length - 1]!.seq : env.lastSeq;
    next = { ...next, sessionStates: { ...next.sessionStates, [env.sessionId]: { ...base, alignment: { aligned: true, runtimeEpoch: env.runtimeEpoch, buffered: [] }, cursor: { runtimeEpoch: env.runtimeEpoch, lastAppliedSeq: lastApplied } } } };
    this.#commit(next);
    return 'aligned';
  }

  /** 实时事件入口（Session 级水位/游标/缓冲）。未对齐→入缓冲+衔接即排水；实时缺口→本会话转重对齐态，调用方须重取快照。 */
  applyEnvelope(env: RuntimeEventEnvelope): ApplyResult {
    if (this.#seen.has(env.eventId)) return 'dedup';
    this.#seen.set(env.eventId, true);
    if (this.#seen.size > 512) { const first = this.#seen.keys().next().value; if (first !== undefined) this.#seen.delete(first); }
    if (this.#state.runtimeEpoch !== undefined && env.runtimeEpoch !== this.#state.runtimeEpoch) return 'stale-epoch';
    this.#state = this.#ensureSession(this.#state, env.sessionId, env.runtimeEpoch);
    const st = this.#state.sessionStates[env.sessionId]!;
    const sid = env.sessionId;
    if (!st.alignment.aligned) {
      // 未对齐（等快照或缺口重对齐）：≤基线丢弃（内容已被快照/游标覆盖）→ seq 去重入会话缓冲 → 衔接即排水
      const covered = this.#coveredSeq(sid, env.runtimeEpoch);
      if (covered !== NO_BASE && env.seq <= covered) return 'stale-seq';
      if (this.#bufferHasSeq(st, env)) return 'stale-seq'; // 缓冲已有同 seq：首到为准
      const buffered = [...st.alignment.buffered, env];
      this.#commit({ ...this.#state, sessionStates: { ...this.#state.sessionStates, [sid]: { ...st, alignment: { ...st.alignment, buffered } } } });
      if (covered !== NO_BASE) this.#drainContiguous(sid, env.runtimeEpoch, covered + 1);
      const cur = this.#state.sessionStates[sid]?.cursor;
      if (cur !== undefined && cur.runtimeEpoch === env.runtimeEpoch && cur.lastAppliedSeq >= env.seq) return 'applied';
      return 'buffered';
    }
    const cur = st.cursor!;
    if (cur.runtimeEpoch !== env.runtimeEpoch) return 'stale-epoch';
    if (env.seq <= cur.lastAppliedSeq) return 'stale-seq';
    if (env.seq > cur.lastAppliedSeq + 1) {
      // 实时缺口：本会话进入重对齐态（缓冲+未对齐，游标保留），调用方须重取快照
      const buffered = [...st.alignment.buffered, env];
      this.#commit({ ...this.#state, sessionStates: { ...this.#state.sessionStates, [sid]: { ...st, alignment: { aligned: false, runtimeEpoch: env.runtimeEpoch, buffered } } } });
      return 'gap';
    }
    this.#commit(this.#withCursor(this.#reduce(this.#state, env), env));
    return 'applied';
  }

  /** 排水：该会话缓冲中恰好衔接 fromSeq 的连续事件按序出队应用（不连续即停，不猜测中间缺失）；缓冲清空且游标在位→恢复实时。 */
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
      this.#commit(next);
      expected = e.seq + 1;
    }
    const st = this.#state.sessionStates[sid];
    if (st !== undefined && !st.alignment.aligned && st.alignment.buffered.length === 0 && st.cursor !== undefined && st.cursor.runtimeEpoch === epoch) {
      this.#commit({ ...this.#state, sessionStates: { ...this.#state.sessionStates, [sid]: { ...st, alignment: { ...st.alignment, aligned: true } } } });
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

### 7.3 tests/runtimeStore.test.ts

（13 类回放验收，全文随仓 `tests/runtimeStore.test.ts` @ `7f5daca`，断言清单见 §6；篇幅所限不重复贴全文，关键断言已在上表。）

**勘误**：⑬ 内「≤水位全剪」用例水位用 `snap(2)`（初稿误写 `snap(1)`——seq2 不在其覆盖范围，属测试笔误非实现缺陷，实现行为正确）。

## 8. 诚实边界

- desktop tsconfig 的 `bunx tsc --noEmit` 在 `src/bootstrap.ts` 有 6 处基线遗留错（干净 HEAD 复核实证与本次无关）；本次三文件在两侧 tsc 均零错。
- UX-00 收口（App.tsx 换线接 RuntimeStore）未做——本卡只交付 store 层；`beginAlignment()` 全局窗口 API 已随 Session 级语义移除（消费方仅测试，已全量改写）。
- pre-alignment 跨 epoch 混杂缓冲属退化场景（真实调用方先快照后消费）：首个快照定谳 epoch 后，异 epoch 后续事件被 stale-epoch 拒收，其滞留缓冲在该会话下次快照对齐时剪除——已在代码注释与 ⑥/⑪ 测试覆盖范围内。
