# UX-00 最小修订：GPT 四项修正 + 补测（复审清单逐项闭合）

- 日期：2026-12-02 · 提交：`5abaa7c`（基于 `b2b0cde`）· 范围严格限定四项+两测试+连带备案，未扩测试面（遵「不需要重新设计 Store，也不需要扩大测试范围」）
- 验证：`bun test` **808 pass / 0 fail**（84 文件，wiring 15/15）；根 tsc 零错；desktop tsc 非 bootstrap 基线错零

## 1. 修正清单（对照 GPT 复审表）

| GPT 复审项 | 修正 |
|---|---|
| `Number.isSafeInteger(seq)` 未修正 | ✅ `!Number.isSafeInteger(seq) ‖ seq < 1` 替换 isInteger（2^53 实证拒收，⑩ 边界断言） |
| `type` 无条件 String 强转 | ✅ 严格 `typeof type !== 'string' ‖ length===0 → undefined`，原始 type 直用（数字/对象拒收，⑩ 断言） |
| 快照校验不完整（空 sid/epoch、负/小数/NaN/超精度 lastSeq） | ✅ 共享 `isValidWatermark`（裁决原文逐字）：`Number.isSafeInteger(lastSeq) && lastSeq >= 0`，lastSeq=0 合法；applySessionSnapshot/applyTaskSnapshot 双入口统一走它 |
| legacy 回调真实执行断言缺失 | ✅ 新增 `dispatchRuntimeEvent(event, legacy)` 生产分发函数（useZubol 改走它）：影子消费+legacy 回调单函数可测；⑬ 集成断言：注入 store 抛错 → legacy 恰一次收到**原始事件对象**（toBe 同引用） |
| authority 异常测试未补 | ✅ ⑭：setRuntimeAuthority 抛错 → applyRuntimeAuthority 不外泄、恢复后照常 |

## 2. 修正后代码（现场提取）

```ts
/** 线上载荷（信封字段已由 envelopeTransport 并入事件对象）→ RuntimeEventEnvelope 适配。
 *  旧运行时/畸形帧（缺字段、类型错、seq 非安全正整数、空 epoch/sid/type）返回 undefined：跳过 store 消费，
 *  legacy 完整接管，行为同旧版（向后兼容）。 */
export function toEnvelope(e: Record<string, unknown>): RuntimeEventEnvelope | undefined {
  const eventId = e['eventId'];
  const seq = e['seq'];
  const epoch = e['runtimeEpoch'];
  const sid = e['sessionId'];
  const type = e['type'];
  if (typeof eventId !== 'string' || eventId === '') return undefined;
  if (typeof seq !== 'number' || !Number.isSafeInteger(seq) || seq < 1) return undefined; // seq 从 1 起安全整数：NaN/小数/0/负数/超精度拒（cursor 权威依据）
  if (typeof epoch !== 'string' || epoch === '') return undefined;
  if (typeof sid !== 'string' || sid === '') return undefined;
  if (typeof type !== 'string' || type.length === 0) return undefined; // 严格字符串，不做 String() 强转（数字/对象不得混入）
  return {
    eventId, sessionId: sid, seq, runtimeEpoch: epoch, type, payload: e,
    ...(typeof e['runId'] === 'string' ? { runId: e['runId'] as string } : {}),
  };
}

/** 快照水位完整校验（GPT UX-00 复审：lastSeq=0 合法、事件 seq 仍从 1 起）。 */
function isValidWatermark(sid: unknown, epoch: unknown, lastSeq: unknown): boolean {
  return (
    typeof sid === 'string' && sid.length > 0 &&
    typeof epoch === 'string' && epoch.length > 0 &&
    typeof lastSeq === 'number' && Number.isSafeInteger(lastSeq) && lastSeq >= 0
  );
}

```

生产分发路径（useZubol 'ev' 分支现走）：

```ts
      else if (kind === 'ev') {
        const event = (data as { event: Record<string, unknown> }).event;
        dispatchRuntimeEvent(event, onEvent); // 影子消费+legacy 回调：store 抛错也不影响 legacy 收到原始事件（GPT UX-00 P1）
      }
```

## 3. 新增测试全文

### ⑬ legacy 回调真实执行

```ts
  test('⑬legacy 回调真实执行（GPT UX-00 复审）：store 抛错时 dispatchRuntimeEvent 仍把原始事件交给 onEvent 恰一次', () => {
    const storeAny = rendererStore as unknown as Record<string, unknown>;
    const origApply = rendererStore.applyEnvelope.bind(rendererStore);
    storeAny['applyEnvelope'] = (): never => { throw new Error('影子炸了'); };
    const event = wire('provider.text_delta', 1, { delta: 'w' }, 's30', 'rL', 'epoch-other');
    const received: Array<Record<string, unknown>> = [];
    expect(() => dispatchRuntimeEvent(event, (e) => { received.push(e); })).not.toThrow();
    storeAny['applyEnvelope'] = origApply;
    delete storeAny['applyEnvelope'];
    expect(received).toHaveLength(1); // legacy 恰一次
    expect(received[0]).toBe(event); // 原始事件对象（不替换不复制）
    // 正常态：影子与 legacy 各得其所
    expect(applySessionSnapshot({ sessionId: 's30', messages: [], runtimeEpoch: 'epoch-other', lastSeq: 0 })).toBe('aligned');
    const received2: Array<Record<string, unknown>> = [];
    dispatchRuntimeEvent(wire('provider.text_delta', 1, { delta: 'w' }, 's30', 'rL', 'epoch-other'), (e) => { received2.push(e); });
    expect(received2).toHaveLength(1);
    expect(rendererStore.getState().sessionStates.s30!.runs.rL!.tail).toBe('w');
  });

```

### ⑭ applyRuntimeAuthority 异常隔离

```ts
  test('⑭applyRuntimeAuthority 异常隔离（GPT UX-00 复审）：setRuntimeAuthority 抛错不外泄', () => {
    const storeAny = rendererStore as unknown as Record<string, unknown>;
    const orig = rendererStore.setRuntimeAuthority.bind(rendererStore);
    storeAny['setRuntimeAuthority'] = (): never => { throw new Error('换绑炸了'); };
    expect(() => applyRuntimeAuthority('epoch-x')).not.toThrow();
    storeAny['setRuntimeAuthority'] = orig;
    delete storeAny['setRuntimeAuthority'];
    applyRuntimeAuthority('epoch-other'); // 恢复后照常
  });

```

### ⑮ watermark 校验矩阵

```ts
  test('⑮watermark 校验矩阵（GPT UX-00 复审）：lastSeq=0 合法；负数/小数/NaN/空 sid·epoch 拒', () => {
    const ok = { sessionId: 'sw', runtimeEpoch: 'epoch-other', lastSeq: 0 };
    expect(applySessionSnapshot({ ...ok, messages: [] })).toBe('aligned'); // lastSeq=0 合法（事件 seq 仍从 1 起）
    expect(applySessionSnapshot({ ...ok, lastSeq: -1 })).toBe('skipped');
    expect(applySessionSnapshot({ ...ok, lastSeq: 1.5 })).toBe('skipped');
    expect(applySessionSnapshot({ ...ok, lastSeq: Number.NaN })).toBe('skipped');
    expect(applySessionSnapshot({ ...ok, lastSeq: 9007199254740992 })).toBe('skipped'); // 超安全整数
    expect(applySessionSnapshot({ ...ok, sessionId: '' })).toBe('skipped');
    expect(applySessionSnapshot({ ...ok, runtimeEpoch: '' })).toBe('skipped');
    expect(applyTaskSnapshot({ sessionId: 'sw', runtimeEpoch: 'epoch-other', lastSeq: 2 })).toBe('aligned');
  });

```

## 4. 连带备案（同提交）：「✓ 已授权」连续同文去重

用户实测 allow-forever 连环自动授权刷屏（✓ 已授权 ×N）。修法=连续同文 sys 行折叠（非连续的授权/拒绝照常显示）：

```ts
    else if (t === 'todo.updated') setTodos((e['todos'] as Array<{ content: string; status: string }>) ?? []); else if (t === 'permission.result') {
      // 连续同文去重（12-02 实测：allow-forever 连环自动授权刷屏「✓ 已授权」×N）
      const line = String(e['decision'] ?? '') === 'allow' ? '✓ 已授权' : '🚫 已拒绝';
      setMsgs((m) => (m.length > 0 && m[m.length - 1]!.role === 'sys' && m[m.length - 1]!.text === line) ? m : [...m, { role: 'sys', text: line }]);
    
    } else if…
```

（完整行随仓 `App.tsx @ 5abaa7c`；非阻塞 UI 备案，随 T-432 热修批复核。）

## 5. 验证

- `bun test` 808/0（wiring 12→15 例：⑬⑭⑮+⑩ 扩 3 断言）；双 tsc 零错
- 迭代如实记录：⑬ 初版恢复态漏给 s30 建快照（未对齐会话事件入缓冲，tail 断言落空）——测试脚本修正，实现无改
- 静态断言（生成器内置）：isSafeInteger 在位且 isInteger(seq) 不在、type 严格校验在位且 String 强转不在、watermark 双入口、dispatch 函数与 useZubol 接线