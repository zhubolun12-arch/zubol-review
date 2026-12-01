# T421 Commit B · B3-r3 补充材料（r2 复审的两个边界闭合）

生成：2026-12-01，`temporary file/gen-b3-r3.py` 现场提取并断言。基线仍 `28787df`，改动仍在工作区未提交；`autoResume` 缺省仍 false（下有断言）。范围严格限定在你 r2 复审列出的两项：①`onActivity` 同步回放确认 + 并发 `#launchTask` 认领；②续接 Run 占用登记先于闸门放行的源码核验。另附一处措辞澄清。

验证：全量 **756 过 / 0 挂**（78 文件）；双 tsc 零错；变异核验 **42/42**（本轮新增 **B18**=去掉串行队列，恰为 T-launch-3 击杀）。

## 1. 边界①a：`onActivity` 是纯订阅（你的「同步回放」担忧不成立）

实现全文（`src/task/orchestrator.ts`）：注册只 `add`，退订只 `delete`——**注册时不同步回放当前 activity**，所以「回调在 off 赋值之前执行」的情形不存在。

```ts
  /** 订阅占用变化，返回退订函数 */
  onActivity(cb: (a: TaskLoopActivity | undefined) => void): () => void {
    this.#activityListeners.add(cb);
    return () => { this.#activityListeners.delete(cb); };
  }
```

除源码外补了行为用例 **T-host-11**：在轮间空隙（占用在册）注册监听器——注册即断言 `fired === 0`（不回放）；立即退订后，随后续跑 Run 的占用通知也不再到达（退订真实）。全文见 §4。

## 2. 边界①b：并发 `#launchTask` 的错误认领——**担忧成立，已修**

推演确认了你指出的竞态：后到者的 busy 检查在先到者立租约/发占用之前也能通过（占用登记要到占用通知才发生），此后它挂上的监听器会收到**先到者**的首个占用通知并错误认领 `accepted:{taskId: 先到者}`；随后它自己的 `start()` 因 `#assertNoLease` 抛错，但 done 已结算、reject 被忽略。

**修法：任务启动串行队列**（brain）。受理的 busy 检查 + 监听器注册 + `start()` 整体串行——后到者在先到者受理落定**之后**才判占用，拿到的是明确的「先 interrupt」拒绝。队列永不断链（受理 settle 即放下一个；受理后的长跑不阻塞他人，他人本就该被占用拒绝）。`#launchTask` 现为薄壳，全文：

```ts
  /** 任务启动串行队列（评审 r2 边界①）：两个 #launchTask 并发时，后到者的 busy 检查在先到者立租约/发占用之前
   *  也能通过，它的监听器会收到先到者的首个占用通知而**错误认领**受理结果。串行化后，后到者在先到者受理落定
   *  之后才判占用——拿到的是明确的「先 interrupt」拒绝，而不是认领来的 accepted。 */
  #launchQueue: Promise<unknown> = Promise.resolve();

  async #launchTask(sid: string, start: (orch: TaskOrchestrator) => Promise<TaskResult>): Promise<Record<string, unknown>> {
    const mine = this.#launchQueue.then(() => this.#launchTaskNow(sid, start));
    this.#launchQueue = mine.then(() => undefined, () => undefined); // 队列永不断链
    return mine;
  }

  async #launchTaskNow(sid: string, start: (orch: TaskOrchestrator) => Promise<TaskResult>): Promise<Record<string, unknown>> {
    const b = await this.#ensureBundle(sid, { forRun: true });
    await this.#settleBoot(b);
    const busy = this.#busyText(b, sid);
    if (busy !== null) throw new Error(busy);
    const orch = b.assembly.taskOrchestrator;
    return new Promise<Record<string, unknown>>((resolve, reject) => {
      let settled = false;
      let off = (): void => {};
      const done = (fn: () => void): void => {
        if (settled) return;
        settled = true;
        off();
        fn();
      };
      off = orch.onActivity((a) => {
        if (a !== undefined) done(() => resolve({ accepted: true, sessionId: sid, taskId: a.taskId }));
      });
      start(orch).then(
        (r) => done(() => resolve({
          accepted: true, sessionId: sid, taskId: r.taskId, outcome: r.outcome,
          ...(r.duplicate === true ? { duplicate: true } : {}),
        })),
        (e) => done(() => reject(e instanceof Error ? e : new Error(String(e)))),
      );
    });
  }
```

### 用例 T-launch-3（全文）

用 `TaskStore.save` 首次调用拖慢 300ms 制造确定性窗口：B 必然在 A 受理前完成 busy 检查并挂上监听器。断言：A 受理自己的 taskId；**B 必须 reject**（`先 interrupt` / `拒绝并发启动`）；会话里只有 A 的 Task 与 A 的 Run。

```ts
  test('T-launch-3：同会话并发 task.create——先到者受理自己的 Task，后到者明确被拒，不错误认领（评审 r2 边界①）', () => withRig({}, async (r) => {
    const sid = 's-launch3';
    const origSave = TaskStore.prototype.save;
    let slow = true;
    TaskStore.prototype.save = function (t: Parameters<typeof origSave>[0]): ReturnType<typeof origSave> {
      const d: Promise<void> = slow ? Bun.sleep(300) : Promise.resolve();
      return d.then(() => origSave.call(this, t));
    };
    try {
      script = [{ content: 'A' }, { content: '不该被请求' }];
      // A 的受理被 save 拖慢 300ms：窗口内 B 通过 busy 检查、挂上监听器——若无串行化，B 会收到 A 的占用通知而认领
      const pa = r.brain.taskCreate({ prompt: 'A', requestId: 'l3-a', sessionId: sid }) as Promise<{ taskId: string }>;
      const pb = r.brain.taskCreate({ prompt: 'B', requestId: 'l3-b', sessionId: sid });
      const ra = await pa;
      await expect(pb).rejects.toThrow(/先 interrupt|拒绝并发启动/);
      await until(() => idle(r, sid, 1) && lastIsIdle(r, sid));
      const tasks = status(r, sid).tasks;
      expect(tasks).toHaveLength(1);
      expect(tasks[0]!.taskId).toBe(ra.taskId);
      expect(tasks[0]!.runs.map((x) => x.runId)).toEqual(['l3-a']); // 只有 A 的 Run 被启动
    } finally {
      slow = false;
      TaskStore.prototype.save = origSave;
      await r.brain.shutdown();
    }
  }), 20_000);
```

**变异核验 B18**：把串行队列去掉（修前语义）时，恰为 T-launch-3 变红（B 的 `rejects` 断言失败——它错误认领后正常 resolve）；还原后全绿。

## 3. 边界②：续接 Run 的占用登记先于闸门放行（源码）

`#executeLeasedRun` 中三行的实际顺序——占用通知（同步：监听器当场执行，brain 由此登记 `busyRunId`）**之后**才 `#commitBoot()`，然后才把执行权交给 `#runAgent`：

```ts
      this.#emitActivity({ taskId, active: true, runId, attempt: budget?.autoResumeCount ?? 0, max: budget?.maxAutoResumes ?? 0 });
      if (opts.resumeOnBoot !== undefined) this.#commitBoot(); // 续接的 Run 已登记：boot 动作面落定
```

即：闸门放行的那个微任务时刻，续接 Run 已在宿主侧登记占用；等待中的新启动继续执行时拿到的是「先 interrupt」（行为证据=T50g，源码证据=上段）。

## 4. 新增用例全文（T-host-11）

```ts
  test('T-host-11：onActivity 是纯订阅——占用窗口内注册不回放当前 activity，退订后不再收到（评审 r2 边界①）', async () => {
    let i = 0;
    const r = rig(join(ROOT, 'h11'), () => bashCall(++i), { maxTurns: 1, resumeDelayMs: 500, autoResume: true });
    const done = r.orch.startTask('长任务', { requestId: 'h11-1' });
    await waitFor(() => r.orch.activity?.active === true && r.orch.activity.runId === undefined); // 轮间空隙：占用在册
    let fired = 0;
    const off = r.orch.onActivity(() => { fired += 1; });
    expect(fired).toBe(0); // 注册不同步回放当前的空隙占用（若回放，回调会在 off 赋值前执行——监听器泄漏的根源）
    off(); // 真实退订：续跑 Run 的登记不再到达
    await done;
    expect(fired).toBe(0);
    expect(r.task()!.status).toBe('paused-exhausted');
    expect(r.orch.activity).toBeUndefined();
  });
```

## 5. 措辞澄清（P2 测试）

你指出得对：该测试调用的是 **`beginShutdown()`**（`endSession` 的第一步），不是完整 `endSession`。补充说明：`endSession = beginShutdown → SessionEnd hooks → MCP 杀树`；后两步不触碰 transcript / task.json，与 Run 收尾没有并发写面——并发风险集中在 `beginShutdown` 段，测试覆盖的正是它。材料标题已按此口径改称「关停收敛」。其余四点（强杀后的磁盘恢复、多 Run 同挂、deadline 边界的同步写入、关停后乱序事件）同意不扩入 B3。

## 6. 事件乱序的注意点（P1-3 非阻断项）

Runtime 对同一会话的事件经同一 `onEvent` 同步链发射（同一调用栈内顺序保序，无重排路径），`task.resumed` 迟到覆盖终态的情形不存在；桌面端跨重连的历史回放走快照（`useZubol` 的 sessions/ready 快照），不走增量事件重放。按你给的判据（「若 Runtime 保证同一会话有序，当前实现足够」）当前实现足够；按 runId 过滤过期事件留在 UX 线的事件身份设计里一并做（r2 材料已记）。

## 7. `autoResume` 开启方案（确认执行口径）

按你 r2 的意见执行：**不改全局默认值**（`createAssembly` 缺省 false，静态断言维持）；定点复审正式通过后，仅在桌面（`serve`/`ws` 入口与 `rpcApp` 的 brain 构造）与 REPL 三处**显式传 `true`**；`-p` 不默认开启；测试显式控制。落码时一并重跑全量与变异。

## 8. 静态断言清单（现场核对）

- `#launchQueue` 字段、串行包装、断链防护三行都在 brain 源码；`onActivity` 实现仍是纯 add/delete。
- 续接 commit 顺序段：`#emitActivity(…runId…)` → `#commitBoot()` → `#runAgent`。
- `src/bootstrap.ts`：`autoResume: opts.autoResume === true` 恰好一处，无 `autoResume: true` 字面量。
- 变异 JSON：42 点全 KILLED、全部还原；B18 期望=T-launch-3。

