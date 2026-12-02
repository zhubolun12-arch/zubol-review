# UX-00 收口修订：P1 异常隔离 + 竞态测试补齐（GPT UX-00 复审响应）

- 日期：2026-12-02 · 提交：`b2b0cde`（基于 `b1161c9`）
- 响应：GPT UX-00 收口复审「有条件通过」——P1=影子 Store 异常隔离；三项补充测试（旧快照晚到/task.status 轮询乱序/影子异常）；三处接线代码贴出核对；toEnvelope 硬化（不能只处理缺字段）
- 验证：`bun test` **803 pass / 0 fail**（84 文件，+6 竞态用例，wiring 12/12）；根 tsc 零错；desktop tsc 非 bootstrap 基线错零；`bun run build` 通过

## 1. P1：影子层异常隔离（永不阻断 legacy + 可观测）

**落点=模块边界**（比 GPT 示意的调用点 try/catch 更彻底：四个入口函数全兜，useZubol 与 App.tsx 全部调用点天然受保护，未来新增调用点同样受保护）：

```ts
const SHADOW_TAG = '[runtime-store] 影子消费异常（已隔离，legacy 继续）:';

export function feedRuntimeEvent(e: Record<string, unknown>): void {
  try {
    const env = toEnvelope(e);
    if (env !== undefined) rendererStore.applyEnvelope(env);
  } catch (err) {
    console.error(SHADOW_TAG, err);
  }
}
```

`applySessionSnapshot` / `applyTaskSnapshot` 同型（异常按 `'skipped'` 隔离+日志）、`applyRuntimeAuthority` 同型。**可观测性**：console.error 经既有 Main 侧 `console-message` 中继落主进程日志（渲染层现役日志机制，非静默吞掉；日志自身在 catch 外无再抛路径）。**legacy 保证**：useZubol 的 `onEvent(event)` 在 feed 之后无条件调用——feed 永不抛出（模块契约），legacy 输入零改变。

## 2. toEnvelope 硬化（逐项裁决）

| 输入形态 | 裁决 | 依据 |
|---|---|---|
| 缺任意信封字段 | undefined，跳过 | 旧运行时向后兼容（既有） |
| `seq` 非整数/0/负数/NaN/字符串 | undefined，跳过 | seq 协议=从 1 起整数；畸形帧交 legacy，不污染 store |
| `eventId`/`runtimeEpoch`/`sessionId` 空串或非字符串 | undefined，跳过 | 身份维度不完整不得入去重/对齐键（GPT「去重键必须包含足够身份维度」—— eventId 全局唯一前提由发射端 uuid 保证，store 侧 #seen 只收完整身份） |

测试 ⑩ 全矩阵断言（9 例）。

## 3. 补充竞态测试（现场提取全文，全走模块真实路径=生产 useZubol/App 同路径）

### ⑦ session.open 乱序：新快照先落、旧快照晚到 → 游标守卫 no-op、状态引用不变

```ts
  test('⑦session.open 乱序（GPT UX-00 复审）：新快照先落、旧快照晚到——游标守卫 no-op 状态引用不变', () => {
    const before = rendererStore.getState();
    expect(applySessionSnapshot({ sessionId: 's10', messages: [], runtimeEpoch: 'epoch-other', lastSeq: 9 })).toBe('aligned'); // 新快照（epoch 切换重建）
    const after = rendererStore.getState();
    expect(rendererStore.getState().sessionStates.s10!.cursor!.lastAppliedSeq).toBe(9);
    expect(applySessionSnapshot({ sessionId: 's10', messages: [], runtimeEpoch: 'epoch-other', lastSeq: 5 })).toBe('stale'); // 旧快照晚到
    expect(rendererStore.getState()).toBe(after); // 状态引用不变（旧快照零效果）
    expect(before).not.toBe(after);
  });

```

### ⑧ task.status 轮询乱序：新响应先落、旧响应晚到 → no-op 不回退；后继实时照常；更旧响应再拒

```ts
  test('⑧task.status 轮询乱序（GPT UX-00 复审）：新快照先落、旧轮询响应晚到——no-op 不回退；后继事件照常', () => {
    expect(applyTaskSnapshot({ sessionId: 's10', runtimeEpoch: 'epoch-other', lastSeq: 12 })).toBe('aligned'); // 新轮询响应
    expect(rendererStore.getState().sessionStates.s10!.cursor!.lastAppliedSeq).toBe(12);
    expect(applyTaskSnapshot({ sessionId: 's10', runtimeEpoch: 'epoch-other', lastSeq: 8 })).toBe('stale'); // 旧轮询响应晚到
    expect(rendererStore.getState().sessionStates.s10!.cursor!.lastAppliedSeq).toBe(12); // 不回退
    feedRuntimeEvent(wire('provider.text_delta', 13, { delta: '实时' }, 's10', 'rT', 'epoch-other'));
    expect(rendererStore.getState().sessionStates.s10!.cursor!.lastAppliedSeq).toBe(13); // 实时照常
    expect(applyTaskSnapshot({ sessionId: 's10', runtimeEpoch: 'epoch-other', lastSeq: 10 })).toBe('stale'); // 再来一条更旧的
    expect(rendererStore.getState().sessionStates.s10!.cursor!.lastAppliedSeq).toBe(13);
  });

```

### ⑨ 影子异常隔离（GPT P1）：Reducer/快照应用抛错 → 三入口永不抛出、零状态污染、恢复后照常

```ts
  test('⑨影子异常隔离（GPT P1）：store 抛错→feedRuntimeEvent/applySessionSnapshot/applyTaskSnapshot 永不抛出、legacy 语义不受扰', () => {
    const storeAny = rendererStore as unknown as Record<string, unknown>;
    const origApply = rendererStore.applyEnvelope.bind(rendererStore);
    const origSnap = rendererStore.applySnapshot.bind(rendererStore);
    const stateBefore = rendererStore.getState();
    storeAny['applyEnvelope'] = (): never => { throw new Error('影子 Reducer 炸了'); };
    expect(() => feedRuntimeEvent(wire('provider.text_delta', 1, { delta: 'z' }, 's20', 'rZ', 'epoch-other'))).not.toThrow(); // 隔离：不阻断 legacy
    storeAny['applySnapshot'] = (): never => { throw new Error('快照应用炸了'); };
    expect(applySessionSnapshot({ sessionId: 's20', messages: [], runtimeEpoch: 'epoch-other', lastSeq: 1 })).toBe('skipped');
    expect(applyTaskSnapshot({ sessionId: 's20', runtimeEpoch: 'epoch-other', lastSeq: 1 })).toBe('skipped');
    storeAny['applyEnvelope'] = origApply;
    storeAny['applySnapshot'] = origSnap;
    delete storeAny['applyEnvelope'];
    delete storeAny['applySnapshot'];
    expect(rendererStore.getState()).toBe(stateBefore); // 异常期间零状态污染
    expect(applySessionSnapshot({ sessionId: 's20', messages: [], runtimeEpoch: 'epoch-other', lastSeq: 0 })).toBe('aligned'); // 恢复后先对齐
    feedRuntimeEvent(wire('provider.text_delta', 1, { delta: '恢复' }, 's20', 'rZ', 'epoch-other')); // 照常消费
    expect(rendererStore.getState().sessionStates.s20!.runs.rZ!.tail).toBe('恢复');
  });

```

### ⑩ toEnvelope 加固矩阵

```ts
  test('⑩toEnvelope 加固矩阵（GPT：不能只处理缺字段）——类型错/非法 seq/空 epoch·sid 全拒', () => {
    const base = { eventId: 'x', seq: 3, runtimeEpoch: 'e', sessionId: 's', type: 't' };
    expect(toEnvelope({ ...base })).toBeDefined();
    expect(toEnvelope({ ...base, seq: 0 })).toBeUndefined(); // seq 从 1 起
    expect(toEnvelope({ ...base, seq: -2 })).toBeUndefined();
    expect(toEnvelope({ ...base, seq: 1.5 })).toBeUndefined(); // 非整数
    expect(toEnvelope({ ...base, seq: Number.NaN })).toBeUndefined();
    expect(toEnvelope({ ...base, seq: '3' })).toBeUndefined(); // 类型错
    expect(toEnvelope({ ...base, eventId: '' })).toBeUndefined();
    expect(toEnvelope({ ...base, runtimeEpoch: '' })).toBeUndefined();
    expect(toEnvelope({ ...base, sessionId: '' })).toBeUndefined();
    expect(toEnvelope({ ...base, eventId: 42 })).toBeUndefined(); // 类型错
  });

```

### ⑪ session.open 与事件交错（五步全程）：快照请求期间事件确实进对应 Session 缓冲；返回后按 epoch+lastSeq 衔接排水；后继事件转实时

```ts
  test('⑪session.open 与事件交错（五步全程）：快照前事件入缓冲、返回后衔接排水、后继事件转实时', () => {
    feedRuntimeEvent(wire('provider.text_delta', 6, { delta: '六' }, 's11', 'rW', 'epoch-other')); // 快照在途：入会话缓冲
    feedRuntimeEvent(wire('provider.text_delta', 7, { delta: '七' }, 's11', 'rW', 'epoch-other'));
    const stMid = rendererStore.getState().sessionStates.s11!;
    expect(stMid.alignment.buffered.map((e) => e.seq)).toEqual([6, 7]); // 快照请求期间事件确实进对应 Session 缓冲
    expect(applySessionSnapshot({ sessionId: 's11', messages: [], runtimeEpoch: 'epoch-other', lastSeq: 5 })).toBe('aligned'); // 水位 5：6,7 衔接
    const st = rendererStore.getState().sessionStates.s11!;
    expect(st.alignment.aligned).toBe(true);
    expect(st.runs.rW!.tail).toBe('六七');
    expect(st.cursor!.lastAppliedSeq).toBe(7);
    feedRuntimeEvent(wire('provider.text_delta', 8, { delta: '八' }, 's11', 'rW', 'epoch-other')); // 返回后事件：实时直用
    expect(rendererStore.getState().sessionStates.s11!.runs.rW!.tail).toBe('六七八');
  });

```

### ⑫ authority A→B 切换落到 Renderer：B 定谳后 A 迟到事件门口拒绝（零状态变化）；B 快照真切换全弃旧 epoch

```ts
  test('⑫authority A→B 切换（Renderer 镜像落地）：B 定谳后 A 的迟到事件被门口拒绝', () => {
    applyRuntimeAuthority('auth-1');
    expect(applySessionSnapshot({ sessionId: 's12', messages: [], runtimeEpoch: 'auth-1', lastSeq: 0 })).toBe('aligned');
    feedRuntimeEvent(wire('run.started', 1, {}, 's12', 'rA', 'auth-1'));
    expect(rendererStore.getState().sessionStates.s12!.activeRunId).toBe('rA');
    applyRuntimeAuthority('auth-2'); // 连接代次切换镜像
    const before = rendererStore.getState();
    feedRuntimeEvent(wire('provider.text_delta', 2, { delta: 'A迟到' }, 's12', 'rA', 'auth-1')); // A 的迟到事件
    expect(rendererStore.getState()).toBe(before); // 门口拒绝：零状态变化
    expect(applySessionSnapshot({ sessionId: 's12', messages: [], runtimeEpoch: 'auth-2', lastSeq: 0 })).toBe('aligned'); // B 权威快照：真切换
    feedRuntimeEvent(wire('run.started', 1, {}, 's12', 'rB', 'auth-2'));
    const s12 = rendererStore.getState().sessionStates.s12!;
    expect(s12.activeRunId).toBe('rB'); // 旧 epoch 状态已随切换全弃
    expect(s12.runs.rA).toBeUndefined();
  });

```

## 4. 三处实际接线代码（与 `b1161c9` 一致性核对；`b2b0cde` 仅改 useRuntimeStore.ts）

### 4.1 hooks/useZubol.ts（ev 分支：先影子后 legacy，legacy 无条件调用）

```ts
      else if (kind === 'ev') {
        const event = (data as { event: Record<string, unknown> }).event;
        feedRuntimeEvent(event); // UX-00 影子消费：先入 store（对齐/去重/缺口防护），后走 legacy onEvent（行为零变化）
        onEvent(event);
      }
```

### 4.2 App.tsx 两处快照落点

```tsx
    void w.call('session.open', { sessionId: id }).then((r) => {
      applySessionSnapshot(r as Record<string, unknown>); // UX-00：快照水位对齐（store 影子层；UI 路径不变）

    void w.call('task.status', { sessionId: target }).then((r) => {
      applyTaskSnapshot(r as Record<string, unknown>); // UX-00：task 水位对齐（6s 轮询重复快照经游标守卫 no-op）

```

### 4.3 hooks/useRuntimeStore.ts 全文（修订后）

```ts
// hooks/useRuntimeStore.ts — UX-00 收口：渲染层 RuntimeStore 接线（影子消费+权威镜像+快照水位对齐）。
// 阶段口径（T-430 设计稿 §6/§8.3）：本阶段行为零变化——store 同步消费全部事件与快照（对齐/去重/缺口防护生效），
// UI 渲染仍走既有路径；Store 驱动 UI 的逐域切换归 UX-01A（迁移基线=一致性报告 T430-UX00/）。
// 异常隔离（GPT UX-00 复审 P1）：全部入口 try/catch 兜底——影子层任何异常不得阻断 legacy 路径（行为零变化），
// console.error 可观测（Main 的 console-message 中继落主进程日志，非静默吞掉）。
import { RuntimeStore } from '../../../shared/runtimeStore';
import type { RuntimeEventEnvelope, SnapshotResult } from '../../../shared/runtimeEvents';

/** 渲染层单例（与 Main 侧 store 各自独立；权威经 IPC 中继镜像，连接绑定纪律归 Main——r4.5 架构） */
export const rendererStore = new RuntimeStore();

const SHADOW_TAG = '[runtime-store] 影子消费异常（已隔离，legacy 继续）:';

/** 线上载荷（信封字段已由 envelopeTransport 并入事件对象）→ RuntimeEventEnvelope 适配。
 *  旧运行时/畸形帧（缺字段、类型错、seq 非正整数、空 epoch/sid）返回 undefined：跳过 store 消费，
 *  legacy 完整接管，行为同旧版（向后兼容）。 */
export function toEnvelope(e: Record<string, unknown>): RuntimeEventEnvelope | undefined {
  const eventId = e['eventId'];
  const seq = e['seq'];
  const epoch = e['runtimeEpoch'];
  const sid = e['sessionId'];
  if (typeof eventId !== 'string' || eventId === '') return undefined;
  if (typeof seq !== 'number' || !Number.isInteger(seq) || seq < 1) return undefined; // seq 从 1 起整数：NaN/小数/0/负数拒
  if (typeof epoch !== 'string' || epoch === '') return undefined;
  if (typeof sid !== 'string' || sid === '') return undefined;
  return {
    eventId, sessionId: sid, seq, runtimeEpoch: epoch, type: String(e['type'] ?? ''), payload: e,
    ...(typeof e['runId'] === 'string' ? { runId: e['runId'] as string } : {}),
  };
}

/** 事件影子消费（useZubol 'ev' 分支先于 legacy onEvent 调用）。永不抛出。 */
export function feedRuntimeEvent(e: Record<string, unknown>): void {
  try {
    const env = toEnvelope(e);
    if (env !== undefined) rendererStore.applyEnvelope(env);
  } catch (err) {
    console.error(SHADOW_TAG, err);
  }
}

/** 快照对齐（基线 v1.2 §4.3 五步的渲染侧落点）。回包形状=brain callBrain history：
 *  { sessionId, messages, runtimeEpoch?, lastSeq? }（字段缺=旧运行时，skipped）。
 *  订阅先于快照：useZubol 挂载帧同步注册 on()，session.open RPC 在其后才发起——
 *  注册前发射的事件必在快照水位内，注册后的必经订阅送达。永不抛出（异常按 skipped 隔离+日志）。 */
export function applySessionSnapshot(r: Record<string, unknown>): SnapshotResult | 'skipped' {
  try {
    const sid = r['sessionId'];
    const epoch = r['runtimeEpoch'];
    const lastSeq = r['lastSeq'];
    if (typeof sid !== 'string' || typeof epoch !== 'string' || typeof lastSeq !== 'number') return 'skipped';
    return rendererStore.applySnapshot({ sessionId: sid, runtimeEpoch: epoch, lastSeq, snapshot: r['messages'] ?? [] });
  } catch (err) {
    console.error(SHADOW_TAG, err);
    return 'skipped';
  }
}

/** task.status 回包同理（brain taskStatus 附 runtimeEpoch/lastSeq；6s 轮询重复/乱序快照经游标守卫 no-op）。永不抛出。 */
export function applyTaskSnapshot(r: Record<string, unknown>): SnapshotResult | 'skipped' {
  try {
    const sid = r['sessionId'];
    const epoch = r['runtimeEpoch'];
    const lastSeq = r['lastSeq'];
    if (typeof sid !== 'string' || typeof epoch !== 'string' || typeof lastSeq !== 'number') return 'skipped';
    return rendererStore.applySnapshot({ sessionId: sid, runtimeEpoch: epoch, lastSeq, snapshot: {} });
  } catch (err) {
    console.error(SHADOW_TAG, err);
    return 'skipped';
  }
}

/** Main 中继的连接权威 epoch（zubol:runtime-authority）→ 渲染层 store 镜像换绑。永不抛出。 */
export function applyRuntimeAuthority(epoch: unknown): void {
  try {
    if (typeof epoch === 'string' && epoch !== '') rendererStore.setRuntimeAuthority(epoch);
  } catch (err) {
    console.error(SHADOW_TAG, err);
  }
}

```

## 5. 复审问询逐项回应

| GPT 复审项 | 回应 |
|---|---|
| 手动切换 Session 是否订阅先于快照 | 成立：`w.on()` 在 useZubol 挂载帧注册一次、终身有效；手动切换只发 `session.open` RPC（订阅早已在位）——「订阅先于快照」对任意次切换均成立，非仅首载 |
| 同 Session 连续两个 openSession 旧快照晚到 | ⑦ 实证：游标守卫 no-op、引用不变 |
| 快照请求期间事件进对应 Session 缓冲 | ⑪ 实证：buffered=[6,7] 断言 |
| 返回后按 epoch+lastSeq 衔接 | ⑪ 实证：aligned 消费 6,7 → cursor=7 → seq8 实时 |
| task.status 重复 no-op ≠ 乱序安全 | ⑧ 实证：新先旧后/更旧再拒/后继实时三段 |
| authority A→B 切换 A 迟到事件拒绝 | ⑫ 实证（Renderer 镜像路径） |
| 缺 envelope 字段旧事件仍完整走 legacy | ①（适配器 undefined）+ §4.1（`onEvent(event)` 无条件在 feed 之后，feed 永不抛出=⑨ 模块契约）——legacy 输入与执行均不受影子层影响 |
| error/todo/permission.result 建模 | 同意「进入 UX-01A 明确设计决策」——已列一致性报告 §2 差异行 + §4 迁移清单第 6 项 |
| 重复 eventId 身份维度 / 旧 Run runId 缺失策略 | eventId=发射端 uuid 全局唯一（#seen 只收完整身份四元组缺一不收=⑩ 硬化）；runId 缺失事件（Session 级如 user.prompt/task.*）本就不进 runs 域，进 runs 域的事件 runId 由 Runtime 发射点保证——两项均列入 UX-01A 设计时复核项（报告 §4 迁移清单已含） |

## 6. 验证结果

- `bun test`：**803 pass / 0 fail**（84 文件；runtimeStoreWiring 12/12）
- 根 tsc 零错；desktop tsc 非 bootstrap 基线错零；`bun run build` 通过
- 迭代如实记录：⑨ 首版漏给恢复段会话先建快照（未对齐会话事件入缓冲，tail 断言落空）——测试脚本修正，实现无改

## 7. 状态声明

按 GPT 复审口径：本轮补齐后 UX-00 定义为 **「RuntimeStore Renderer 影子接线完成」**——store 影子消费/权威镜像/水位对齐/异常隔离全链在位且竞态受测；UI 读数切换（UX-01A）按一致性报告 §4 清单逐域执行。'''
