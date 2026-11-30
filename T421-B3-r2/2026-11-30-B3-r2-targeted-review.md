# T421 Commit B · B3 定点复审材料（r2：3 项 P1 整改 + P2 关停测试）

生成：2026-11-30 19:56，`temporary file/gen-b3-r2.py` 现场提取并断言。基线仍是 `28787df`；B3 的全部改动仍在工作区、未提交；生产装配 `autoResume` 仍为 false（下有断言）。

## 0. 对照你的验收清单

| 项 | 状态 | 证据 |
|---|---|---|
| P1 修复 Boot Pending 建立过晚（覆盖扫描+动作两阶段） | ✅ | §1（`beginBootGate` 在 bundle 创建时同步调用；闸门寿命=扫描+动作面；失败也落定）+ §4 用例 |
| P1 移除 task.* 1500ms 超时伪受理 | ✅ | §2（超时分支已删，受理判据只剩首个占用通知；静态断言 `#launchTask` 内无 setTimeout/1500）+ §4 用例 |
| P1 桌面端 Task 终态复位 running + Renderer 测试 | ✅ | §3（抽共享纯函数 `desktop/shared/taskEvents.ts`）+ §4（评审点名的四条序列） |
| P2 超过 2 秒的关停测试 | ✅ | §4（挂在不认中断的工具里：兜底收敛→放行→单终态、不伪造完成、档未损坏） |
| P2 REPL TTY 人工验证 | 待用户 | 真机冒烟清单已列（§6）；自动化已覆盖非 TTY 端到端 |

验证：全量 **754 过 / 0 挂**（78 文件）；根 tsc 与 typeguard tsc 零错；渲染层 main/preload/renderer 打包到临时目录成功；变异核验 **41/41**（§5，含三个新变异 B16/B17/P4 分别对应三项 P1 的修前语义）。

## 1. P1-1 整改：boot 闸门覆盖扫描阶段

整改方式采纳你的建议：**Boot 生命周期统一成一个完整流程**——宿主在 bundle 创建时、启动 `recoverOnBoot()` **之前**同步 `beginBootGate()`；`recoverOnBoot → applyBootRecovery → 续接 Run 登记（或确定不续接）→ `endBootGate()`（`.finally`，扫描/动作面失败也放行）。落定前 `#settleBoot`（brain 的 run/task.* 入口）与 Orchestrator 的执行前屏障（`#bootPending` 同步判定）都不放行。

**失败语义**（你要求的「明确区分」）：扫描或动作面抛错 → `.finally` 落定放行 + `error` 事件广播。放行的含义=「本次没有 boot 恢复」（等同未接 B3 的旧行为），不是「恢复安全」：遗留授权不靠本流程兜底，外部 Run 的执行前屏障仍会失效它们（fail-safe 独立存在）。不做会话内重试（boot 单飞未消耗，下次物化再试是既有口径）——已写进 docs\01 报备。

**实现要点**：`applyBootRecovery` 在已开闸时**沿用第一次的 Promise**（重建会让先到的等待者永远挂起）；直接调用（如 Orchestrator 用例）时才自行开闸。

### Orchestrator（函数全文）

```ts
  /** boot 动作面落定（续接的 Run 已登记，或已判定本次不续接）。没在做 boot 恢复时立即落定 */
  get bootCommitted(): Promise<void> {
    return this.#bootCommit;
  }

  /** boot 流程闸门开（宿主在 bundle 创建时、启动 recoverOnBoot 扫描**之前**同步调用）：
   *  覆盖扫描与动作面全程，落定前 task.* 入口与执行前屏障都不放行新的启动。
   *  已在 boot 流程中则幂等（沿用第一次的 Promise，不重建——重建会让先到的等待者永远挂起） */
  beginBootGate(): void {
    if (this.#bootPending) return;
    this.#bootPending = true;
    this.#bootCommit = new Promise<void>((resolve) => { this.#bootCommitResolve = resolve; });
  }

  /** boot 流程结束（成功、失败或不做恢复）：放行新的启动。不在 boot 流程中则幂等 */
  endBootGate(): void {
    this.#commitBoot();
  }

  #commitBoot(): void {
    if (!this.#bootPending) return;
    this.#bootPending = false;
    const resolve = this.#bootCommitResolve;
    this.#bootCommitResolve = undefined;
    resolve?.();
  }

  async #applyBootRecovery(reports: TaskRecoveryReport[], opts: { execute?: boolean }): Promise<void> {
    // 宿主流程已在扫描阶段开闸（beginBootGate）则沿用那次的 Promise；直接调用（如用例）时在此自行开闸。
    // 任何出口都落定——不续接的出口在此处 finally，续接的出口在它的 Run 登记时先行落定（见 #executeLeasedRun）
    this.beginBootGate();
    try {
      await this.#runBootActions(reports, opts);
    } finally {
      this.#commitBoot();
    }
  }
```

### brain（boot 链 + settleBoot）

```ts
    // T421：会话物化即 boot 扫描——恢复判定只出报告；动作面（孤儿清剿 / 回填 / 失效降级 / 续接）在 applyBootRecovery。
    // P1-1（B3 评审整改）：闸门在扫描开始前同步建立，覆盖 recoverOnBoot 扫描 + applyBootRecovery 动作面全程——
    // 扫描期间 task.* 入口与外部 Run 都被闸住，不靠 applyBootRecovery 进门那一刻才合闸。
    // 扫描或动作面失败也放行（endBootGate）：本次没有 boot 恢复，外部 Run 的执行前屏障仍会失效遗留授权（fail-safe 不依赖本流程）。
    // 动作面可能包含一次续接（要等续接的 Run 与其后的循环结束才结束）；失败只记日志 + 发 error 事件，不阻断会话
    orch.beginBootGate();
    void orch.recoverOnBoot()
      .then(async (reports) => {
        b.bootReports = reports;
        for (const r of reports) {
          this.#note2(`[task.recovery] ${r.taskId} → ${r.action}：${r.detail}`);
          this.#tx.broadcastEvent({ type: 'task.recovery', taskId: r.taskId, action: r.action, detail: r.detail }, sid);
        }
        await orch.applyBootRecovery(reports, { execute: opts?.forRun !== true });
      })
      .catch((e) => {
        const msg = `任务恢复失败：${e instanceof Error ? e.message : String(e)}`;
        this.#note2(msg);
        this.#tx.broadcastEvent({ type: 'error', text: msg }, sid);
      })
      .finally(() => orch.endBootGate()); // 扫描/动作面失败也落定放行（幂等：动作面出口可能已 commit）

  /** 新 Run / 新任务启动前等 boot 动作面落定（续接的 Run 已登记，或已判定不续接），落定后按占用判定。
   *  落定前的窗口里续接的 Run 还没登记：此刻放行的新启动会与它撞车。Orchestrator 的入口同样等着这个落定（屏障 + task.* 入口），
   *  这里等是为了给用户「先 interrupt」的明确回执 */
  async #settleBoot(b: Bundle): Promise<void> {
    await b.assembly.taskOrchestrator.bootCommitted;
  }
```

### 用例（T50g / T50h / T-host-10 全文）

```ts
  /** 人为拖慢 recoverOnBoot 的扫描阶段（类级补丁，restore 还原）：闸门必须在扫描开始前就合上（P1-1） */
  const delayRecoverOnBoot = (ms: number): (() => void) => {
    const orig = TaskOrchestrator.prototype.recoverOnBoot;
    TaskOrchestrator.prototype.recoverOnBoot = async function (): Promise<TaskRecoveryReport[]> {
      await Bun.sleep(ms);
      return orig.call(this);
    };
    return () => { TaskOrchestrator.prototype.recoverOnBoot = orig; };
  };

  test('T50g：boot 扫描窗口闸门已合上——run / task.create 不早于落定返回；落定后按 execute:true 续接', async () => {
    const sid = 's-t50g';
    const taskId = await plantCrashAfterS3(sid, 'rs-t50g');
    const r = await rig({});
    const restore = delayRecoverOnBoot(700);
    try {
      script = [{ content: '续上' }, { content: '不该被请求' }];
      expect(await send(r, { type: 'open_session', sessionId: sid }, () => status(r, sid).loaded)).toBe('');
      // 扫描窗口内：run 命令在等落定——没有回执、没有任何执行痕迹
      const runRep = replyOf();
      r.brain.onCommand({ type: 'run', prompt: '插话', requestId: 't50g-run', sessionId: sid } as never, runRep.reply);
      await Bun.sleep(300);
      expect(runRep.error()).toBe('');
      expect(eventsOf(r, sid, 'run.started')).toEqual([]);
      expect(script.length).toBe(2); // 一条留给续跑、一条是「不该被请求」：插话没消费模型
      // 扫描窗口内：task.create 也没有被受理（不能提前 accepted）
      let created: { accepted?: boolean; taskId?: string } | undefined;
      let createErr: unknown;
      const pending = r.brain.taskCreate({ prompt: '新任务', requestId: 't50g-create', sessionId: sid }).then(
        (v) => { created = v as { accepted?: boolean; taskId?: string }; },
        (e) => { createErr = e; },
      );
      await Bun.sleep(250);
      expect(created).toBeUndefined();
      expect(createErr).toBeUndefined();
      // 落定：续接的 Run 登记占用（emitActivity 先于落定，占用登记是同步的）——等待中的两条启动
      // 在继续执行的第一个微任务里就被拒「先 interrupt」，不产生第二个 Run；随后等续接收尾
      await until(() => idle(r, sid, 1) && lastIsIdle(r, sid));
      expect(runRep.error()).toContain('先 interrupt');
      await pending;
      expect(created).toBeUndefined();
      expect(String(createErr)).toContain('先 interrupt');
      expect(eventsOf(r, sid, 'task.resumed')).toHaveLength(1);
      expect(eventsOf(r, sid, 'run.completed')).toHaveLength(1); // 只有续接的 Run 真的执行
      expect(status(r, sid).tasks[0]!.taskId).toBe(taskId);
    } finally {
      restore();
      await r.brain.shutdown();
    }
  }, 20_000);

  test('T50h：因 Run 物化的扫描窗口——run 等落定后照常执行，boot 恢复只降级不续接', async () => {
    const sid = 's-t50h';
    await plantCrashAfterS3(sid, 'rs-t50h');
    const r = await rig({});
    const restore = delayRecoverOnBoot(600);
    try {
      script = [{ content: '插话的回答' }, { content: '不该被请求' }];
      // send 会一直等到谓词成立：run 命令在扫描窗口内挂起、落定后执行并收尾
      expect(await send(r, { type: 'run', prompt: '插话', requestId: 't50h-run', sessionId: sid }, () => eventsOf(r, sid, 'run.completed').length === 1 && lastIsIdle(r, sid))).toBe('');
      const st = status(r, sid);
      expect(st.bootReports.map((x) => x.action)).toEqual(['may-start']); // 报告是可续接的
      expect(st.tasks[0]!.lastCheckpoint?.resume.status).toBe('finished'); // 但因 Run 物化只降级
      expect(eventsOf(r, sid, 'task.resumed')).toEqual([]);
      expect(eventsOf(r, sid, 'run.completed')).toHaveLength(1);
    } finally {
      restore();
      await r.brain.shutdown();
    }
  }, 20_000);
});

  test('T-host-10：boot 闸门在扫描阶段就合上（beginBootGate）——task.* 入口等待受理，外部直入被屏障拒绝且不留痕迹', async () => {
    const r = rig(join(ROOT, 'h10'), () => text('ok'), { maxTurns: 1, autoResume: true });
    r.orch.beginBootGate(); // 宿主在 recoverOnBoot 开始前同步建立（brain 的做法）
    const created = r.orch.startTask('新任务', { requestId: 'h10-new' });
    let settled: unknown;
    void created.then((v) => { settled = v; }, (e) => { settled = e; });
    await Bun.sleep(80);
    expect(settled).toBeUndefined(); // 闸门未落定：task.* 不受理（也不能伪造受理）
    await expect(r.agent.run('插话', { requestId: 'h10-run' })).rejects.toThrow('任务恢复尚未落定，暂不启动 Run');
    expect(r.runsStarted()).toBe(0);
    expect(r.session.messages.filter((m) => m.role === 'user' && m.content === '插话')).toEqual([]);
    r.orch.endBootGate(); // 落定（宿主流程不续接/失败的出口）
    await created;
    expect(r.runsStarted()).toBe(1);
    expect(r.session.messages.filter((m) => m.role === 'user' && m.content === '新任务')).toHaveLength(1);
    expect(r.orch.activity).toBeUndefined();
  });
```

## 2. P1-2 整改：受理只认首个占用通知

1500ms 超时分支已删除（下面是 `#launchTask` 全文；静态断言函数体内无 `setTimeout` / `1500`）。受理判据：Orchestrator 的首个占用通知；`start()` 直接给出结果（requestId 幂等命中的 duplicate / inFlight 路径）也按受理返回；受理前失败原样 reject。受理后的成败走事件——与你的四条要求一一对应。

```ts
  async #launchTask(sid: string, start: (orch: TaskOrchestrator) => Promise<TaskResult>): Promise<Record<string, unknown>> {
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

### 用例（T-launch-1 / T-launch-2 全文）

```ts
describe('task.* 受理契约（P1-2）', () => {
  test('T-launch-1：受理慢于 1500ms 也不伪造——accepted 只在真实受理后返回且带 taskId', () => withRig({}, async (r) => {
    const sid = 's-launch1';
    const origSave = TaskStore.prototype.save;
    let slow = true;
    TaskStore.prototype.save = function (t: Parameters<typeof origSave>[0]): ReturnType<typeof origSave> {
      const d: Promise<void> = slow ? Bun.sleep(1600) : Promise.resolve();
      return d.then(() => origSave.call(this, t));
    };
    try {
      script = [{ content: '慢受理' }, { content: '不该被请求' }];
      const t0 = Date.now();
      const res = await r.brain.taskCreate({ prompt: '长任务', requestId: 'launch1', sessionId: sid }) as { accepted: boolean; taskId: string };
      expect(Date.now() - t0).toBeGreaterThan(1500); // 旧的 1500ms 超时伪造会在这里提前返回
      expect(res.accepted).toBe(true);
      expect(res.taskId).toBeTruthy();
      await until(() => idle(r, sid, 1) && lastIsIdle(r, sid));
    } finally {
      slow = false;
      TaskStore.prototype.save = origSave;
      await r.brain.shutdown();
    }
  }), 20_000);

  test('T-launch-2：受理前失败（哪怕晚于 1500ms）原样回传错误，绝不返回 accepted', () => withRig({}, async (r) => {
    const sid = 's-launch2';
    const origSave = TaskStore.prototype.save;
    let armed = true;
    TaskStore.prototype.save = function (): ReturnType<typeof origSave> {
      if (!armed) return Promise.resolve();
      armed = false;
      return Bun.sleep(1600).then(() => { throw new Error('disk full (delayed)'); });
    };
    try {
      await expect(r.brain.taskCreate({ prompt: '长任务', requestId: 'launch2', sessionId: sid })).rejects.toThrow('disk full (delayed)');
      expect(status(r, sid).tasks).toEqual([]); // 没有留下 Task，也没有任何 accepted 回执
    } finally {
      TaskStore.prototype.save = origSave;
      await r.brain.shutdown();
    }
  }), 20_000);
```

## 3. P1-3 整改：桌面终态复位 running（共享纯函数）

任务事件 → UI 的处理抽成 `desktop/shared/taskEvents.ts`（不依赖 React，bun test 直测）：`task.paused` / `task.completed` 返回 `running:false`，App.tsx 只消费 patch。下面分别是新文件全文、App.tsx 的事件分支现文、测试全文。

```ts
// desktop/shared/taskEvents.ts — T421：任务事件 → UI 状态/提示行的纯函数。
// App.tsx 的 runEvent 使用；不依赖 React，bun test 直测（B3 评审 P1-3 整改）。
export interface TaskUiPatch {
  /** running 的新值；undefined = 不动 */
  running?: boolean;
  /** 要追加的系统提示行；undefined = 不加 */
  sysLine?: string;
}

/** task.paused.reason → 文案（未知原因原样显示） */
const TASK_PAUSE_TEXT: Record<string, string> = {
  'run-completed-without-complete-intent': '这一轮执行完成，任务尚未声明完成',
  'auto-resume-exhausted': '自动续跑额度已用尽，需要手动续跑',
  'auto-resume-cancelled': '已取消自动续跑',
  'auto-resume-failed': '自动续跑失败，不会自动重试',
  'runtime-shutdown': '运行时关停',
};

export function applyTaskEvent(t: string, e: Record<string, unknown>): TaskUiPatch | null {
  if (t === 'task.checkpoint' || t === 'task.resumed') {
    // 任务自动续跑中（含轮间空隙）保持「运行中」——■ 停止经 session.interrupt 落到会话上停循环
    return { running: true };
  }
  if (t === 'task.paused') {
    const reason = String(e['reason'] ?? '');
    return { running: false, sysLine: `· 任务暂停：${TASK_PAUSE_TEXT[reason] ?? reason}` };
  }
  if (t === 'task.completed') {
    return { running: false, sysLine: '✓ 任务完成' };
  }
  if (t === 'task.recovery') {
    const tid = String(e['taskId'] ?? '');
    return { sysLine: `· 任务恢复 ${tid === '' ? '会话' : tid} → ${String(e['action'] ?? '')}：${String(e['detail'] ?? '')}` };
  }
  return null;
}

```

```tsx
    } else if (t === 'run.started') setRunning(true);
    else if (t === 'run.completed') {
      setRunning(false);
      // 执行完成 ≠ 记录可靠保存：终态没落盘时任务不会被标记完成，必须让人看见
      if (e['terminalPersisted'] === false) setMsgs((m) => [...m, { role: 'sys', text: '⚠ 执行已结束，但终态记录未能可靠保存：本次结果不会计入任务完成，请勿只依赖本次会话记录' }]);
    } else if (t.startsWith('task.')) {
      // T421：任务事件 → UI 状态/提示行（纯函数在 desktop/shared/taskEvents；P1-3 整改：终态复位 running）
      const patch = applyTaskEvent(t, e);
      if (patch?.running !== undefined) setRunning(patch.running);
      if (patch?.sysLine !== undefined) setMsgs((m) => [...m, { role: 'sys', text: patch.sysLine! }]);
    } else if (t === 'run.failed' || t === 'error') {
      setRunning(false);
      let text = String(e[t === 'error' ? 'text' : 'reason'] ?? '运行失败');
      if (/apiKey|401/.test(text)) text += '（该档位 key 失效：⚙ 设置里更新 key，或换底部模型下拉档位）';
      setMsgs((m) => {
        const last = m[m.length - 1];
        if (last !== undefined && last.role === 'sys' && last.text === `✗ ${text}`) return m; // error+run.failed 同因去重
        return [...m, { role: 'sys', text: `✗ ${text}` }];
      });
    }
```

```ts
// tests/desktopTaskEvents.test.ts — T421 B3 评审 P1-3 整改：桌面端任务事件 → UI 状态的纯函数。
// 覆盖评审点名的四条序列：Run→checkpoint→resumed→completed、Run→checkpoint→paused、
// Run→checkpoint→interrupt→paused、Run 失败后的复位（run.failed 不在本函数管辖，App 分支负责）。
import { describe, expect, test } from 'bun:test';
import { applyTaskEvent } from '../desktop/shared/taskEvents';

/** 依次折叠事件序列，返回最终 running（起点 = Run 在跑） */
const fold = (events: Array<[string, Record<string, unknown>]>): boolean =>
  events.reduce<boolean>((running, [t, e]) => {
    const p = applyTaskEvent(t, e);
    return p?.running !== undefined ? p.running : running;
  }, true);

describe('桌面端任务事件 → UI 状态（P1-3）', () => {
  test('Run → checkpoint → resumed → completed：结束时 running 复位 false', () => {
    expect(fold([['task.checkpoint', {}], ['task.resumed', { runId: 'r2' }], ['task.completed', {}]])).toBe(false);
  });

  test('Run → checkpoint → paused（额度用尽）：复位 false，提示行说明需要手动续跑', () => {
    const p = applyTaskEvent('task.paused', { reason: 'auto-resume-exhausted' });
    expect(p).toEqual({ running: false, sysLine: '· 任务暂停：自动续跑额度已用尽，需要手动续跑' });
    expect(fold([['task.checkpoint', {}], ['task.paused', { reason: 'auto-resume-exhausted' }]])).toBe(false);
  });

  test('Run → checkpoint → interrupt → paused（已取消自动续跑）：复位 false', () => {
    const p = applyTaskEvent('task.paused', { reason: 'auto-resume-cancelled' });
    expect(p?.running).toBe(false);
    expect(p?.sysLine).toContain('已取消自动续跑');
    expect(fold([['task.checkpoint', {}], ['task.paused', { reason: 'auto-resume-cancelled' }]])).toBe(false);
  });

  test('Run 失败后复位：run.failed 不是任务事件（返回 null，App 的 run.failed 分支负责 setRunning(false)）', () => {
    expect(applyTaskEvent('run.failed', { reason: 'x' })).toBeNull();
    expect(applyTaskEvent('error', { text: 'y' })).toBeNull();
    // 任务恢复通知不带 running：不改运行状态，只加提示行
    expect(applyTaskEvent('task.recovery', { taskId: '', action: 'lapsed', detail: 'user-run' }))
      .toEqual({ sysLine: '· 任务恢复 会话 → lapsed：user-run' });
  });

  test('checkpoint / resumed 保持运行中；未知暂停原因原样显示', () => {
    expect(applyTaskEvent('task.checkpoint', { termination: 'turns-exhausted' })).toEqual({ running: true });
    expect(applyTaskEvent('task.resumed', { runId: 'r2' })).toEqual({ running: true });
    expect(applyTaskEvent('task.paused', { reason: 'some-new-reason' }))
      .toEqual({ running: false, sysLine: '· 任务暂停：some-new-reason' });
    expect(applyTaskEvent('task.completed', {})).toEqual({ running: false, sysLine: '✓ 任务完成' });
  });
});

```

## 4. P2：关停与不退出的 Run 并发（用例全文）

Run 挂在**不认中断信号**的工具里；`beginShutdown`（收敛预算 600ms）先兜底收敛（task.json 转待核验、不伪造终态）；随后放行工具，Run 事后回卷——断言恰好一条终态、不伪造完成、task.json 仍是可解析的好档。

```ts
  test('P2（B3 评审）：关停与不退出的 Run 并发——endSession 先兜底收敛，Run 事后回卷不产生双重终态、不伪造完成', async () => {
    const hang = makeHang(() => {});
    let turn = 0;
    // 第 1 轮调挂起工具；放行后的下一轮直接收尾（不再挂）
    const r = rig(join(ROOT, 'p2-hang'), () => (turn++ === 0 ? { text: '', toolCalls: [{ id: 'c1', name: 'hang', arguments: '{}' }] } : text('收尾')), { maxTurns: 3, autoResume: false, shutdownGraceMs: 600, tools: [hang.tool] });
    const done = r.orch.startTask('挂着的任务', { requestId: 'p2-run' });
    await waitFor(() => r.events.some((e) => e.type === 'tool.started' && e.toolName === 'hang')); // Run 挂在不认中断的工具里
    await r.orch.beginShutdown(); // 收敛预算 600ms：Run 回不了 → 兜底收敛 + 遗留授权失效
    const t1 = r.task()!;
    assertShutdownInvariants(r, t1);
    expect(t1.recoveryState).toBe('verify-required'); // 有工具活动证据：转待核验
    expect(ofRun(r.session, 'p2-run').terminals).toEqual([]); // 兜底只写 task.json，不伪造终态
    // 事后放行：挂着的 Run 回卷——收尾与已完成的关停收敛并发，不得产生双重终态或覆盖
    hang.release();
    await done;
    expect(ofRun(r.session, 'p2-run').terminals.length).toBe(1); // 恰好一条终态
    const t2 = r.task()!;
    expect(t2.status).not.toBe('completed'); // 不伪造完成（无完成意图，且已待核验）
    expect(t2.recoveryState).toBe('verify-required');
    assertShutdownInvariants(r, t2);
    // task.json 仍是可解析的好档（并发写没有损坏文件）
    const l = r.store.load(t2.taskId, r.session.id);
    expect(l !== null && l.kind === 'ok').toBe(true);
  });
```

## 5. 变异核验

共 41 个变异点全部命中（改回修前语义 → 对应用例变红 → 按字节还原）。与本次整改直接相关的三个：

- **B16**（把 1500ms 超时伪造受理加回来（P1-2 的修前语义））：2 条变红——T-launch-1：受理慢于 1500ms 也不伪造——accepted 只在真实受理后返回且带 taskId; T-launch-2：受理前失败（哪怕晚于 1500ms）原样回传错误，绝不返回 accepted
- **B17**（boot 闸门不在扫描前合上（P1-1 的修前语义：闸门只在 applyBootRecovery 进门时建立））：2 条变红——T50g：boot 扫描窗口闸门已合上——run / task.create 不早于落定返回；落定后按 execute:; T50h：因 Run 物化的扫描窗口——run 等落定后照常执行，boot 恢复只降级不续接
- **P4**（任务终态不复位 running（P1-3 的修前语义））：4 条变红——Run → checkpoint → resumed → completed：结束时 running 复位 false; Run → checkpoint → paused（额度用尽）：复位 false，提示行说明需要手动续跑; Run → checkpoint → interrupt → paused（已取消自动续跑）：复位 false; checkpoint / resumed 保持运行中；未知暂停原因原样显示

其余 38 个是 B3 首轮材料的变异集，本轮全量重跑仍全部命中（完整表见上轮材料 §6，JSON 在 `temporary file/mutate-b3.json`）。

## 6. 待你确认 / 待用户

- **`autoResume` 开启**：按你的裁决执行——`createAssembly` 缺省保持 false（静态断言在）；过审后**显式**在桌面（serve/ws + rpcApp 的 brain 构造）与 REPL 传 `true`；`-p` 暂不默认开启；测试显式控制。这一步等你在复审里放行后再一次落码。
- **REPL TTY 人工冒烟清单（评审 P2，留给用户）**：①空闲 Ctrl+C 提示 → 二次退出；②任务 Run 中 Ctrl+C 中断；③续跑轮间空隙 Ctrl+C 停循环（`已取消自动续跑` 提示）；④循环占用期间输入排队（`(已排队…)`）与落点；⑤启动恢复的提示符状态（boot 报告/续跑行之后提示符不丢不重）。
- boot 失败语义（§1）与 `session.run` 受理窗口 1.5s（P2，归 UX）保持报备。

## 7. 静态断言清单（现场核对）

- `src/bootstrap.ts`：`autoResume: opts.autoResume === true` 恰好一处；无 `autoResume: true` 字面量。
- `#launchTask` 函数体内无 `setTimeout`、无 `1500`。
- brain：扫描前 `beginBootGate()`、链尾 `.finally(() => orch.endBootGate())` 都在。
- `desktop/shared/taskEvents.ts`：paused/completed 返回 `running:false`；App.tsx 无本地 `TASK_PAUSE_TEXT`。
- 变异 JSON：41 点全 KILLED、全部还原。

