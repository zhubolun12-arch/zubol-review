# T421 Commit B · B3 源码审查材料（宿主与 RPC 集成）

生成：2026-11-30 17:55，由 `temporary file/gen-b3-review.py` 现场提取并断言（数字与清单不是手写的）。仓库 HEAD = `28787df`（B0 / B1+B2 / docs 三笔已提交），B3 的全部改动在工作区、未提交。

## 0. 请先看这里

- **范围**：B3 = 宿主与 RPC 集成，冻结设计 v3 §9 / §10、v3.1 §5 / §6 的最后一片。生产装配的 `autoResume` **仍是 false**（下面有断言），评审通过后才打开。
- **验证**：全量 **738 过 / 0 挂**（75 文件，53.84s）；根 tsc 与 typeguard tsc 零错；变异核验 **38/38** 命中（§6）。
- **最需要你评审的部分**：§3。B3 落码时在 Orchestrator（B2 已审文件）上改了 4 处边界，其中第 1 条是宿主集成才暴露得出来的真缺陷，第 3 条推翻过我自己的第一版（先写成「屏障里等闸门」，用例把它证伪后撤回）。这 4 处不在冻结设计的文字里，请逐条裁决是否接受。
- **文末 §8** 列了需要你裁决的 4 个点。

## 1. 变更范围

`git diff --stat 28787df`：17 files changed, 711 insertions(+), 99 deletions(-)；另有 5 个新测试文件未跟踪。

| 类别 | 文件 |
|---|---|
| 生产（`src/`、`desktop/`） | `desktop/renderer/src/App.tsx`、`desktop/shared/rpc-schema.ts`、`src/agent/loop.ts`、`src/bootstrap.ts`、`src/domain/events.ts`、`src/index.ts`、`src/serve/brain.ts`、`src/serve/gui.ts`、`src/serve/rpcApp.ts`、`src/serve/ws.ts`、`src/task/orchestrator.ts`、`src/ui/repl.ts` |
| 新增测试（5） | `tests/brainTask.test.ts`、`tests/replBoot.test.ts`、`tests/replTask.test.ts`、`tests/rpcAppTask.test.ts`、`tests/taskHost.test.ts` |
| 补了断言的既有测试 | `tests/rpcHost.test.ts`、`tests/taskBoot.test.ts`、`tests/taskHardening.test.ts` |

## 2. 实装注记（与 `docs\01-技术方案.md` §40.6 同文）

**B3 宿主与 RPC 集成（已落码 2026-11-30；待源码评审）**——依据 v3 §9 / §10、v3.1 §5 / §6，是 Commit B 的最后一片。生产装配的 `autoResume` 仍是 false，B3 评审通过后才打开。

| 位置 | 实现 |
|---|---|
| 会话物化与 boot 恢复（D8） | `#ensureBundle(sid, { forRun })`：`run` 命令与 `task.create` / `resume` / `continue` 都是用户在这一会话发起工作，按 `forRun` 物化，boot 恢复 `execute: false` 只降级不续接；`open_session`、`switch_model`、权限模式设置是非 Run 路径，报告后执行续接。恢复动作面每个会话只跑一次 |
| 新启动前等 boot 落定 | brain 的 `run` 入口与任务启动在判占用之前等 Orchestrator 的 `bootCommitted`。落定之前续接的 Run 还没登记，此刻放行的新启动会和它撞车；等落定再判，用户拿到的是「先 interrupt」 |
| 占用模型 | `Bundle.taskLoop`（占用会话的 Task，含轮间空隙）与 `busyRunId`（真正在执行的 Run）分立。订阅 `orch.onActivity`：有 runId 时登记 `busyRunId`、`#runs` 与 `taskLoop`；回到空隙时只清 Orchestrator 登记的那个 `busyRunId`，`taskLoop` 保留；`undefined` 时清 `taskLoop`。会话清单的 `running` 与 `appStatus` 按两者取或，`run` 入口按同一条件拒绝；宿主自己发起的 Run 收尾只清 `busyRunId` |
| interrupt 路由 | 带 requestId → 该 Run 所在会话；带 sessionId → 该会话（被占用才算）；都不带 → 全部被占用的会话，多于一个时要求指明。中断 = 结清挂起的权限确认 + `agent.interrupt()` + `orch.requestCancel()`（空隙期没有 Run，靠后者）。`session.interrupt` 的 RPC 参数透传 requestId / sessionId |
| delete_session | 增加循环占用的拦截 |
| 关停 | brain 的 `shutdown()`：先停掉在途的 Run——关停收敛只管租约 Run，宿主自己发起的 Run 没有别人会停，不停就被进程退出截断、不留终态——并结清全部会话挂起的权限确认；有界等在途的 Run 退出（至多 `SHUTDOWN_RUN_WAIT_MS` = 2000）；再逐个 `endSession` |
| 任务面 | `taskCreate` / `taskResume` / `taskContinue` 共用受理口径：受理 = Orchestrator 就这次启动发出了首个占用通知，受理即返回 `{ accepted, sessionId, taskId }`；受理之前的失败（校验、归属、并发拒绝）原样回传；requestId 幂等由 Orchestrator 承担，重复请求返回 `duplicate: true`。`taskCancel` 没有活动 Task 时返回 `cancelled: false`。`taskAbandon` 要求会话已打开。`taskStatus` 返回 Task 清单、占用与最近一次 boot 报告 |
| Orchestrator 的宿主面 | `activeTaskId`、`listTasks()`（只列本会话可读的 Task）、`abandonTask(taskId)`（显式指定时校验归属）、`bootCommitted` |
| RPC | `rpc-schema` 增 `task.create` / `task.resume` / `task.continue` / `task.cancel` / `task.abandon` / `task.status` 与校验器，Electron Main 转发白名单共用；`rpcApp` 直连 brain。两处顺带修正：`session.interrupt` 是同步命令，成功当场结算（原先成功不回执，RPC 要空等到 8 秒超时）；`session.run` 被拒的原因总是经 `ev` 广播（受理窗口之外的拒绝，RPC 已回 accepted，只能靠它让 UI 看见） |
| REPL 与 `-p` | REPL：`loopBusy` 与 `busy` 分立，排队判断看两者的并集；自身 Run 收尾只清 `busy`；Ctrl+C 在循环占用时 `requestCancel`；`void handle(line)` 一律接异常出口（打印一行、复位占用、空闲才重画提示符）；启动时打印 boot 报告并执行恢复动作面；`task.*` 事件各一行。`-p` 在跑提示词之前先做只降级的 boot 恢复 |
| P2-2 | `run.completed` 增可选字段 `terminalPersisted`。为 false 时 REPL / GUI / 桌面端提示「执行已结束，但终态记录未能可靠保存：本次结果不会计入任务完成」 |

**落码时查出并修掉的边界（Orchestrator；B2 已审代码上的再改动，评审时单列）**：

| # | 问题 | 改法 | 用例 |
|---|---|---|---|
| 1 | 占用有空档：租约 Run 收尾时先通知「不占用」，调用方随后才进循环、再通知「轮间空隙」；外部 Run 的收尾触发循环时同理，窗口横跨 `finalizeRun` 的多次 await。宿主在这一瞬看到空闲会放行排队的新输入，续跑随即撞上 Agent 并发锁，授权按启动失败处置、额度不退 | 新增占用保持（active、无 runId）：租约执行流收尾时保持，由 `#afterLeasedRun` 与 `#resumeOnBoot` 在循环返回后交还；外部 Run 的结束事件被观察到时同步保持，`finalizeRun` 交还。占用没变不重复通知（否则一次接管，宿主会收到三条相同的空隙） | T-host-1 / 2 / 3；brain 的 T61 / T62 |
| 2 | boot 动作面落定之前可以插入新启动：会话物化之后、续接的 Run 登记之前有若干 await；宿主原先只靠 1500ms 定时兜底，重会话（大 transcript、多个待降级授权）会超 | `applyBootRecovery` 入口进入待落定态；落定 = 续接的 Run 已登记，或任一「不续接」的出口。`startTask` / `resumeTask` / `continueTask` 取租约之前等它 | T-host-6 |
| 3 | 执行前屏障对「租约在身」「boot 未落定」没有判定，外部 Run 可能插进一次进行中的启动 | 屏障只做同步判定：租约在身 → 拒绝；boot 未落定 → 拒绝（稍后重试）。**屏障不等任何东西**——外部 Run 进入 `agent.run()` 时已经占着 Agent 的并发锁，在屏障里等闸门，会让等着这把锁的续接启动不了（第一版是这么写的，被用例证伪后撤回）；等 boot 落定交给不持锁的地方：brain 与 `task.*` 入口 | T-host-5 / 7 / 8 / 8b |
| 4 | `startTask` 被拒时无条件清活动 Task 指针：若它在认领之前就被拒，清掉的是别的 Task 的指针，那个 Task 的 Run 收尾时 `finalizeRun` 见「无活动 Task」直接返回，task.json 不更新 | 只有本次调用已认领才清 | T-host-6 后半 |

**用例（B3 新增 5 个文件，另在 3 个既有文件里补断言）**：`tests/brainTask.test.ts`（brain 集成：T48、T61、T62、T-del、interrupt 路由、`task.cancel` / `abandon` / `status` / `continue`、幂等与受理前的失败、T50c / T50d / T50e / T50f、关停）、`tests/taskHost.test.ts`（Orchestrator 宿主面与上表四处边界：T-host-a / b / c、T-host-1 ~ 9）、`tests/replTask.test.ts`（REPL 事件打印与异常出口）、`tests/rpcAppTask.test.ts`（`zubol app` 的 stdio 端到端，真子进程）、`tests/replBoot.test.ts`（`--resume` 与 `-p` 的启动恢复端到端，真子进程、真实 hostBootId）。`rpcHost` 补 `task.*` 与 `session.interrupt` 的校验器用例；`taskHardening` 的 T-fin-1 / 2 / 3 与 T-race-3 补 `run.completed.terminalPersisted` 断言；`taskBoot` 的 T-ev 显式等收尾落定后再断言（收尾与 Run 结束解耦，原断言靠时序）。验证：全量 **738 过 / 0 挂**（75 文件），连跑三轮一致；根 tsc 与 typeguard tsc 零错；变异核验 **38 / 38**（`temporary file/mutate-b3.py`：逐个把修复点改回去，对应用例变红后按字节还原）；隔离指标不变（C 盘 Temp 下 `zubol-test-*` 267 个、真实 projects 下 38 个，本轮零新增）。

**报备未动（2026-11-30，B3 落码时登记；均不阻断）**：

- `session.run` 受理成功的 RPC 回执要等 1.5 秒受理窗口到点才返回（v2.0 既有行为：brain 的 run 成功时不回执）。界面若等这个回执才清输入，会有可感知的延迟，归桌面 UX 线。
- REPL 的占用并集、Ctrl+C 停循环、循环期间的输入排队是 TTY-only 交互；自动化覆盖到事件打印、异常出口与非 TTY 的端到端启动恢复，手感留手动验。
- Agent 的并发锁不认持有者：在 `run.completed` 事件的监听器里同步起下一个 Run 时，上一个 `run()` 的 finally 会把新 Run 的锁清掉。现有宿主都不从事件监听器里起 Run，未动。
- 被降级的已预约授权在 task.json 的 `runs` 里留一条 `prepared` 记录，transcript 里对应的 prepared 没有终态（B2 既有行为：只降级不续接）。boot 判 manual-only，它不会被执行。
- 外部 Run 在 boot 未落定或租约在身时被屏障同步拒绝，需要调用方重试。三个宿主都先等落定再判占用，正常路径拿不到这两条错误。
- 桌面端没有任务控制入口：`task.*` 已通到 RPC，界面上还没有续跑 / 取消 / 放弃 / 查看任务的面板。归桌面 UX 线。

**待裁决（B3 送审时）**：

1. 上表四处边界不在冻结设计的文字里，是否接受。第 3 条推翻过第一版做法（屏障里等闸门）。
2. 屏障对「boot 未落定」是同步拒绝、稍后重试，而不是等待。理由见第 3 条。
3. brain 的 `shutdown()` 现在会中断宿主自己发起的在途 Run，至多等 2 秒。设计 v3 §9 只写了「先结清确认再 endSession」；这一条是兑现 B2 闭合时报备的「外部 Run 在途时关停靠宿主自己中断」，不在原文里。
4. `autoResume` 的打开方式：建议把 `createAssembly` 的缺省改为 true（brain、REPL、`-p` 一次到位），测试注入保持显式传 false。另一种是只在 brain 的装配处打开。

## 3. Orchestrator 上的 4 处再改动（B2 已审代码；diff 全文见 §4.1）

### 3.1 占用无空档（Run 结束 → 循环接管之间不再出现「不占用」）

- **现象（真缺陷）**：租约 Run 收尾时先发一次「不占用」，调用方随后才进 `#driveLoop` 再发「轮间空隙」；外部 Run 的收尾触发循环时同理，而且窗口横跨 `finalizeRun` 的多次 await。D2 的立意是「循环从进入到退出占用会话」，这两个边界上它断了。宿主若在这一瞬看到空闲就会放行排队的新输入，随后续跑撞上 Agent 并发锁——授权被按启动失败处置、额度不退（B2 的 fail-safe 兜得住不坏数据，但不该靠事后处置）。
- **改法**：新增 `#holdActivity`（active、无 runId）。租约执行流成功收尾时保持占用，由调用方 `#afterLeasedRun`（startTask / continueTask / resumeTask）与 `#resumeOnBoot` 在 `#driveLoop` 返回后的 `finally` 里交还；外部 Run 的结束事件被观察到时（`observe`，仅 autoResume 开且会话有活动 Task）同步保持，`finalizeRun` 的 `finally` 交还。`#emitActivity` 对「与当前完全相同的状态」不再重复通知（否则宿主一次接管会收到三条同样的空隙）。
- **不变量**：会话从第一个任务 Run 登记起，到最后一次释放止，宿主看到的占用序列里「不占用」只出现在最后。
- **用例**：T-host-1 / T-host-2（含「结束事件被观察到的同一同步段里已保持」的断言）/ T-host-3；brain 的 T61 / T62 断言会话清单中途不回空闲。

### 3.2 boot 动作面的落定态（`#bootPending` / `bootCommitted`）

- **问题**：会话物化后 `applyBootRecovery` 在续接之前有若干 await（清剿、回填、降级）。这段里续接的 Run 还没登记，宿主按占用判定会放行新启动；重会话（大 transcript、多个待降级授权）这段能超过原先 1500ms 的定时兜底。
- **改法**：`#applyBootRecovery` 入口（与调用同一同步段）进入待落定态；落定 = 续接的 Run 已登记（`#executeLeasedRun` 发出带 runId 的占用通知时），或任一「不续接」出口（`finally`）。对外暴露 `bootCommitted`。`startTask` / `resumeTask` / `continueTask` 取租约之前 `await bootCommitted`。
- **用例**：T-host-6（boot 未落定时到的 task.create 等到落定，续接的 Run 持租约 → 拒绝）。

### 3.3 执行前屏障不等任何东西（这条推翻过我自己的第一版）

- **第一版（已撤）**：屏障里 `await` boot 落定与「上一个 Run 的收尾结束」。写用例时被证伪：外部 Run 进入 `agent.run()` 时已经占着 Agent 的并发锁，它在屏障里等，等着这把锁的续接反而启动不了（T-host-5、T-host-9 当时都这么挂），而且等到之后仍是被拒。
- **现在的做法**：屏障只做同步判定——租约在身 → `任务 Run 正在启动，拒绝并发 Run`；boot 未落定 → `任务恢复尚未落定，暂不启动 Run`；循环在空隙 → `requestCancel()`；然后失效旧授权并放行。等 boot 落定这件事交给不持锁的地方：宿主（brain 的 `#settleBoot`）和 task.* 入口。
- **代价（已知）**：不查占有的调用方在 boot 未落定时会立刻被拒、需要重试。三个宿主都先等落定再判占用，正常路径拿不到这条错误；brain 侧给用户的是「先 interrupt」。
- **用例**：T-host-5 / T-host-7 / T-host-8 / T-host-8b。

### 3.4 `startTask` 被拒时不再无条件清活动 Task 指针

- **问题（潜伏）**：`startTask` 的 catch 无条件 `#activeTaskId = undefined`。若它在认领之前就被拒（`#assertNoLease`、`#assertRunIdUnused`、保存失败），清掉的是**别的** Task 的指针——那个 Task 的 Run 收尾时 `finalizeRun` 见「无活动 Task」直接返回，task.json 不更新。B2 的用例没有覆盖「认领之前被拒且会话另有活动 Task」。
- **改法**：只有本次调用已认领（`claimed`）才清。
- **用例**：T-host-6 的后半（被拒之后 `activeTaskId` 仍是续接的那个 Task，它的收尾按它归属）。

## 4. 源码 diff（相对 28787df）

### 4.1 Orchestrator（B2 已审文件上的再改动）

#### `src/task/orchestrator.ts`

```diff
diff --git a/src/task/orchestrator.ts b/src/task/orchestrator.ts
index 460664a..bcdfd66 100644
--- a/src/task/orchestrator.ts
+++ b/src/task/orchestrator.ts
@@ -78,6 +78,20 @@ export interface TaskRecoveryReport {
   detail: string;
 }
 
+/** Task 的只读快照（宿主 task.status 用）：生命周期 + 授权现状，不含恢复上下文与证据 */
+export interface TaskSnapshot {
+  taskId: string;
+  status: TaskState['status'];
+  goal: string;
+  createdAt: number;
+  /** 是否为会话当前活动 Task */
+  active: boolean;
+  recoveryState?: TaskState['recoveryState'];
+  budget: TaskState['budget'];
+  runs: Array<Pick<RunRecord, 'runId' | 'kind' | 'entry' | 'status' | 'termination'>>;
+  lastCheckpoint?: { runId: string; termination: RunTermination; savedAt: number; resume: ResumeState };
+}
+
 const VERIFY_TEXT = '原 Run 非正常终止，可能存在尚未登记的工具副作用；现有记录不能证明哪些操作已成功——恢复前先核验相关文件/外部系统，不得仅因副作用日志为空就重放写操作。';
 
 /** 把 Promise 映射为 never：用于锁临界区的回调签名——async 回调在类型层就是编译错误 */
@@ -105,6 +119,10 @@ export class TaskOrchestrator {
   #shutdownPromise: Promise<void> | undefined;
   /** boot 恢复的动作面：每个会话生命周期只执行一次（并发或重复调用共用同一个 Promise） */
   #bootApplied: Promise<void> | undefined;
+  /** boot 动作面在途且未落定。落定 = 续接的 Run 已登记，或已判定本次不续接；落定前不受理新的启动 */
+  #bootPending = false;
+  #bootCommit: Promise<void> = Promise.resolve();
+  #bootCommitResolve: (() => void) | undefined;
   /** 在途收尾，按 runId 归档，完成即删 */
   readonly #finalizing = new Map<string, Promise<void>>();
   /** 静默等待者（租约已清 ∧ 循环未活跃 ∧ 无在途收尾） */
@@ -254,6 +272,10 @@ export class TaskOrchestrator {
     } else if (e.type === 'run.completed' || e.type === 'run.failed') {
       const oc = this.#agent?.lastOutcome;
       if (oc === undefined || oc.runId !== e.runId) return;
+      // 外部 Run 的收尾期间占用保持：收尾可能触发循环接管，占用从 Run 结束连续到接管判定落定（finalizeRun 尾部交还）
+      if (this.#activeTaskId !== undefined && this.deps.autoResume === true && (this.#lease === undefined || this.#lease.runId !== e.runId)) {
+        this.#holdActivity(this.#activeTaskId);
+      }
       const p = this.finalizeRun(oc).catch((err: unknown) => {
         this.deps.onEvent?.({ type: 'task.recovery', taskId: this.#activeTaskId ?? '', action: 'finalize-failed', detail: err instanceof Error ? err.message : String(err) });
       });
@@ -287,9 +309,20 @@ export class TaskOrchestrator {
 
   /** Run 收尾（提交门 + 状态迁移 + checkpoint）。外部 Run 新建的 checkpoint 触发自动续跑
    *  （opts.allowAuto=false 时不触发，boot 回填用）。外部 Run 的接管失效已在它的执行前屏障完成。
-   *  事件在持久化成功之后才发（第八轮 P1）：临界区内只做状态变更并收集事件，save 成功后统一发送——
-   *  save 抛错则事件不发、异常上抛（observe 转发 finalize-failed）。 */
+   *  外部 Run 收尾期间保持的占用（见 observe）在这里交还：循环已接管则是轮间空隙，否则释放。 */
   async finalizeRun(oc: RunOutcome, opts: { allowAuto?: boolean } = {}): Promise<void> {
+    const foreign = this.#lease === undefined || this.#lease.runId !== oc.runId;
+    const taskId = this.#activeTaskId;
+    try {
+      await this.#finalizeTaskRun(oc, opts);
+    } finally {
+      if (foreign && taskId !== undefined) this.#emitGapActivity(taskId);
+    }
+  }
+
+  /** 事件在持久化成功之后才发（第八轮 P1）：临界区内只做状态变更并收集事件，save 成功后统一发送——
+   *  save 抛错则事件不发、异常上抛（observe 转发 finalize-failed）。 */
+  async #finalizeTaskRun(oc: RunOutcome, opts: { allowAuto?: boolean }): Promise<void> {
     const foreign = this.#lease === undefined || this.#lease.runId !== oc.runId;
     const taskId = this.#activeTaskId;
     if (taskId === undefined) return; // 普通 Run：无 Task（T1 语义）
@@ -421,15 +454,20 @@ export class TaskOrchestrator {
     });
   }
 
-  /** 用户显式 abandon（v4.2 §4.2 两段式之门 A：无活动 Run 且无 verify-required 才直接提交） */
-  async abandonTask(): Promise<void> {
-    const taskId = this.#activeTaskId;
-    if (taskId === undefined) throw new Error('无活动 Task');
+  /** 用户显式 abandon（v4.2 §4.2 两段式之门 A：无活动 Run 且无 verify-required 才直接提交）。
+   *  taskId 缺省 = 会话当前活动 Task；给出时必须是本会话可读的 Task（宿主 task.abandon 用）。 */
+  async abandonTask(taskId?: string): Promise<void> {
+    const id = taskId ?? this.#activeTaskId;
+    if (id === undefined) throw new Error('无活动 Task');
+    if (taskId !== undefined && this.#loadOwn(taskId) === undefined) throw new Error(`Task 不属于当前会话或不可读：${taskId}`);
+    if (this.#loopActive) {
+      throw new Error('任务续跑中：先取消（task.cancel / interrupt）再 abandon（两段式核验门）');
+    }
     if (this.#lease !== undefined && this.#lease.phase !== 'reserved') {
       throw new Error('存在进行中的 Run：先取消并等 Run 终态确认后再 abandon（两段式核验门）');
     }
-    await this.#withTask(taskId, () => {
-      const r = this.#store.load(taskId, this.deps.session.id);
+    await this.#withTask(id, () => {
+      const r = this.#store.load(id, this.deps.session.id);
       if (r === null || r.kind !== 'ok') return;
       const t = r.state;
       if (t.recoveryState === 'verify-required') {
@@ -438,7 +476,7 @@ export class TaskOrchestrator {
       t.status = 'abandoned';
       t.pendingOps = t.pendingOps.map((o) => (o.status === 'pending' ? { ...o, status: 'rejected' as const } : o));
       this.#store.save(t);
-      this.#activeTaskId = undefined;
+      if (this.#activeTaskId === id) this.#activeTaskId = undefined;
     });
   }
 
@@ -447,7 +485,9 @@ export class TaskOrchestrator {
     const runId = opts.requestId ?? `run-${randomUUID().slice(0, 8)}`;
     const repeated = this.#repeatedRequest(opts.requestId, 'start');
     if (repeated !== undefined) return repeated; // requestId 幂等：重试返回既有 Task 的当前状态，不重复建 Task / Run
+    await this.#bootCommit; // task.* 入口不持 Agent 的并发锁：boot 动作面落定后再取租约（落定后若续接的 Run 持有租约，由下面的断言拒绝）
     let taskId: string;
+    let claimed = false; // 本次调用是否已把会话的活动 Task 指针认领给新 Task
     try {
       taskId = await this.#withSession(async () => {
         this.#assertNotShuttingDown();
@@ -466,6 +506,7 @@ export class TaskOrchestrator {
         t.runs.push({ runId, kind: 'initial', entry: 'start', startedAt: Date.now(), status: 'prepared' });
         await this.#withTask(id, () => this.#store.save(t));
         this.#activeTaskId = id;
+        claimed = true;
         this.#lease = { runId, resumeId: '', owner: 'startTask', phase: 'reserved', createdAt: Date.now(), taskId: id };
         // 接管失效失败 → 清租约再上抛（第八轮 P1-2：预约后异常不留死租约）
         try {
@@ -477,12 +518,13 @@ export class TaskOrchestrator {
         return id;
       });
     } catch (e) {
-      this.#activeTaskId = undefined; // 启动失败：本会话不再指向未完成的 Task
+      // 认领之后失败：本会话不再指向这个未完成的 Task。认领之前就被拒（校验未过）：指针原样不动——
+      // 它可能指向别的 Task，而那个 Task 的 Run 正等着收尾时按它归属
+      if (claimed) this.#activeTaskId = undefined;
       throw e;
     }
     await this.#executeLeasedRun(taskId, runId, prompt, '', prompt);
-    await this.#driveLoop(taskId);
-    return this.#resultOf(taskId);
+    return this.#afterLeasedRun(taskId);
   }
 
   /** 在已有 Task 上继续（新 Run；普通提示，非恢复消息） */
@@ -490,6 +532,7 @@ export class TaskOrchestrator {
     const runId = opts.requestId ?? `run-${randomUUID().slice(0, 8)}`;
     const repeated = this.#repeatedRequest(opts.requestId, 'continue');
     if (repeated !== undefined) return repeated; // requestId 幂等
+    await this.#bootCommit; // boot 动作面落定后再取租约
     await this.#withSession(() => {
       this.#assertNotShuttingDown();
       this.#assertNoLease();
@@ -517,8 +560,7 @@ export class TaskOrchestrator {
       throw e;
     }
     await this.#executeLeasedRun(taskId, runId, prompt, '', prompt);
-    await this.#driveLoop(taskId);
-    return this.#resultOf(taskId);
+    return this.#afterLeasedRun(taskId);
   }
 
   /** 手动续跑：新建 user-approved resume（不耗自动额度）。
@@ -532,6 +574,7 @@ export class TaskOrchestrator {
       return { ...this.#resultOf(taskId), duplicate: true };
     }
     let inFlight = false;
+    await this.#bootCommit; // boot 动作面落定后再取租约
     await this.#withSession(() => {
       this.#assertNotShuttingDown();
       if (opts.requestId !== undefined && this.#lease?.runId === runId) { inFlight = true; return; } // 首次请求的 Run 仍在途
@@ -594,8 +637,7 @@ export class TaskOrchestrator {
       throw e;
     }
     await this.#executeLeasedRun(taskId, runId, context, resumeId, context, { restore: prev });
-    await this.#driveLoop(taskId);
-    return this.#resultOf(taskId);
+    return this.#afterLeasedRun(taskId);
   }
 
   #assertNotShuttingDown(): void {
@@ -688,6 +730,7 @@ export class TaskOrchestrator {
         });
       }
       this.#emitActivity({ taskId, active: true, runId, attempt: budget?.autoResumeCount ?? 0, max: budget?.maxAutoResumes ?? 0 });
+      if (opts.resumeOnBoot !== undefined) this.#commitBoot(); // 续接的 Run 已登记：boot 动作面落定
       await this.#runAgent(prompt, runId, { userMessageAlreadyAppended: resumeId !== '' && opts.reappendMessage !== true });
       // 正常收尾：observe→finalizeRun 更新 task.json，下方等它落盘
     } catch (e) {
@@ -704,7 +747,17 @@ export class TaskOrchestrator {
     }
     await this.#awaitFinalized(runId);
     await this.#clearLease(lease);
-    this.#emitGapActivity(taskId);
+    this.#holdActivity(taskId); // 占用保持到调用方判定循环是否接管（#afterLeasedRun / #resumeOnBoot 交还）
+    return this.#resultOf(taskId);
+  }
+
+  /** 租约执行流收尾：占用保持到循环接管判定落定——循环接管则进入轮间空隙，否则交还 */
+  async #afterLeasedRun(taskId: string): Promise<TaskResult> {
+    try {
+      await this.#driveLoop(taskId);
+    } finally {
+      this.#emitGapActivity(taskId);
+    }
     return this.#resultOf(taskId);
   }
 
@@ -840,6 +893,50 @@ export class TaskOrchestrator {
     if (this.#lease !== undefined) this.#agent?.interrupt();
   }
 
+  /** 会话当前活动 Task 的 id（最近一次启动 / 收养 / 续接的 Task）；没有则 undefined */
+  get activeTaskId(): string | undefined {
+    return this.#activeTaskId;
+  }
+
+  /** boot 动作面落定（续接的 Run 已登记，或已判定本次不续接）。没在做 boot 恢复时立即落定 */
+  get bootCommitted(): Promise<void> {
+    return this.#bootCommit;
+  }
+
+  #commitBoot(): void {
+    if (!this.#bootPending) return;
+    this.#bootPending = false;
+    const resolve = this.#bootCommitResolve;
+    this.#bootCommitResolve = undefined;
+    resolve?.();
+  }
+
+  /** 本会话全部 Task 的只读快照（宿主 task.status 用）：只列归属本会话且可读的 Task */
+  listTasks(): TaskSnapshot[] {
+    const out: TaskSnapshot[] = [];
+    for (const id of this.#store.listTaskIds()) {
+      const t = this.#loadOwn(id);
+      if (t === undefined) continue;
+      const cp = t.lastCheckpoint;
+      out.push({
+        taskId: t.taskId,
+        status: t.status,
+        goal: t.goal,
+        createdAt: t.createdAt,
+        active: t.taskId === this.#activeTaskId,
+        ...(t.recoveryState !== undefined ? { recoveryState: t.recoveryState } : {}),
+        budget: t.budget,
+        runs: t.runs.map((x) => ({
+          runId: x.runId, kind: x.kind, status: x.status,
+          ...(x.entry !== undefined ? { entry: x.entry } : {}),
+          ...(x.termination !== undefined ? { termination: x.termination } : {}),
+        })),
+        ...(cp !== undefined ? { lastCheckpoint: { runId: cp.runId, termination: cp.termination, savedAt: cp.savedAt, resume: cp.resume } } : {}),
+      });
+    }
+    return out;
+  }
+
   /** 优雅关停收敛（幂等）：屏障 → 取消 → 中断 → 等在途 Run 回卷（到绝对截止时间）→ 兜底 → 遗留授权失效。
    *  只有一步等待；其后的写入同步取锁、不排队，超过截止时间即停止写入，交 boot 收敛。 */
   beginShutdown(): Promise<void> {
@@ -1049,7 +1146,10 @@ export class TaskOrchestrator {
   }
 
   /** Run 执行前屏障（Agent.run 在 runActive 占位之后、任何执行痕迹产生之前等待它）：
-   *  关停中拒绝启动；自己的租约 Run 放行；外部 Run 先让本会话遗留的可执行授权失效并落盘，再放行。
+   *  关停中拒绝启动；自己的租约 Run 放行；外部 Run 让本会话遗留的可执行授权失效并落盘，然后放行。
+   *  屏障不等任何东西——外部 Run 进来时已占着 Agent 的并发锁，在这里等闸门会让等着这把锁的续跑启动不了：
+   *  租约在身（有任务 Run 正在启动）或 boot 动作面未落定（续接的 Run 可能还没登记）都在入口同步拒绝，稍后重试即可。
+   *  循环在轮间空隙：请它退出（用户输入优先），循环在下一个检查点让位。
    *  屏障或它返回的复核函数抛错 = 本次 Run 不启动（失效没落盘，就不让外部 Run 开跑）。
    *  返回的复核函数由 Agent.run 在紧邻开跑之前同步调用：关停可能在等待屏障期间开始，入口那一次检查不够。 */
   async #beforeRun(runId: string | undefined): Promise<() => void> {
@@ -1058,6 +1158,8 @@ export class TaskOrchestrator {
     };
     recheck();
     if (runId !== undefined && this.#lease?.runId === runId) return recheck;
+    if (this.#lease !== undefined) throw new Error('任务 Run 正在启动，拒绝并发 Run');
+    if (this.#bootPending) throw new Error('任务恢复尚未落定，暂不启动 Run');
     if (this.#loopActive) this.requestCancel();
     await this.#lapseStaleAuthorizations('user-run');
     return recheck;
@@ -1159,20 +1261,31 @@ export class TaskOrchestrator {
   }
 
   #emitActivity(a: TaskLoopActivity | undefined): void {
+    // 占用没变就不重复通知：收尾段与循环接管段各自发一次空隙，宿主看到的是同一个状态
+    const cur = this.#activity;
+    const same = cur === undefined ? a === undefined
+      : a !== undefined && cur.taskId === a.taskId && cur.active === a.active && cur.runId === a.runId && cur.attempt === a.attempt && cur.max === a.max;
+    if (same) return;
     this.#activity = a;
     for (const cb of this.#activityListeners) {
       try { cb(a); } catch { /* 宿主回调异常不影响调度 */ }
     }
   }
 
-  /** 一次租约 Run 结束后的占用：循环仍在 = 轮间空隙（占用保持、runId 为空）；否则不占用 */
+  /** 轮间空隙的占用（active、无 runId）。用在两处：循环的轮间；以及「Run 已结束、循环是否接管尚未落定」的收尾段——
+   *  后者让会话的占用从一个 Run 结束起连续到循环接管（或释放），宿主不会在中间看到空闲而放行新输入 */
+  #holdActivity(taskId: string): void {
+    const b = this.#loadOwn(taskId)?.budget;
+    this.#emitActivity({ taskId, active: true, attempt: b?.autoResumeCount ?? 0, max: b?.maxAutoResumes ?? 0 });
+  }
+
+  /** 一次租约 Run 收尾后的占用：循环仍在 = 轮间空隙（占用保持、runId 为空）；否则不占用 */
   #emitGapActivity(taskId: string): void {
     if (!this.#loopActive) {
       this.#emitActivity(undefined);
       return;
     }
-    const b = this.#loadOwn(taskId)?.budget;
-    this.#emitActivity({ taskId, active: true, attempt: b?.autoResumeCount ?? 0, max: b?.maxAutoResumes ?? 0 });
+    this.#holdActivity(taskId);
   }
 
   /** 等某 Run 的收尾落盘（无在途收尾则立即返回） */
@@ -1268,6 +1381,18 @@ export class TaskOrchestrator {
   }
 
   async #applyBootRecovery(reports: TaskRecoveryReport[], opts: { execute?: boolean }): Promise<void> {
+    // 进入待落定态（与调用同一同步段）：此后新的启动在入口等到落定。任何出口都落定——不续接的出口在此处 finally，
+    // 续接的出口在它的 Run 登记时先行落定（见 #executeLeasedRun）
+    this.#bootPending = true;
+    this.#bootCommit = new Promise<void>((resolve) => { this.#bootCommitResolve = resolve; });
+    try {
+      await this.#runBootActions(reports, opts);
+    } finally {
+      this.#commitBoot();
+    }
+  }
+
+  async #runBootActions(reports: TaskRecoveryReport[], opts: { execute?: boolean }): Promise<void> {
     await this.#sweepOrphanPrepared();
     for (const rep of reports) {
       if (rep.action === 'backfill') await this.#backfillFromTranscript(rep.taskId);
@@ -1403,7 +1528,11 @@ export class TaskOrchestrator {
     const tail = this.deps.session.messages[this.deps.session.messages.length - 1];
     const tailIsResume = tail !== undefined && tail.role === 'user' && tail.content === message;
     await this.#executeLeasedRun(taskId, runId, message, resumeId, t.goal, { resumeOnBoot: { preparedSeq }, reappendMessage: !tailIsResume });
-    await this.#driveLoop(taskId);
+    try {
+      await this.#driveLoop(taskId);
+    } finally {
+      this.#emitGapActivity(taskId); // 循环没接管（或已跑完）：交还占用
+    }
   }
 
   /** boot 三关恢复判定（只出报告；动作面是 applyBootRecovery）。
warning: in the working copy of 'src/task/orchestrator.ts', LF will be replaced by CRLF the next time Git touches it
```

### 4.2 brain

#### `src/serve/brain.ts`

```diff
diff --git a/src/serve/brain.ts b/src/serve/brain.ts
index 6b74e8f..ff590d7 100644
--- a/src/serve/brain.ts
+++ b/src/serve/brain.ts
@@ -20,6 +20,8 @@ import { McpTaskManager, makeTasksTool } from '../mcp/background';
 import { JsonlSession, countMessages, deleteSession, normalizeTitle, renameSessionMeta } from '../session/jsonl';
 import { assertWorkspaceDir, pushRecent, readRecent, workspaceDirFor } from './workspace';
 import type { AgentEvent } from '../domain/events';
+import type { TaskLoopActivity, TaskOrchestrator, TaskRecoveryReport } from '../task/orchestrator';
+import type { TaskResult } from '../task/task';
 import { VERSION } from '../version';
 
 /** §19.4：确认挂起超时（fail-closed deny） */
@@ -48,11 +50,22 @@ export function wsTransport(hub: WsHub): BrainTransport {
 
 /** 会话 id 白名单（§34.5：直接当磁盘文件名，防路径穿越；rename/delete/ensureBundle 共用） */
 const SESSION_ID_RE = /^[A-Za-z0-9._-]{1,64}$/;
+/** 关停时等在途 Run 退出的上限（ms）：桌面壳从 EOF 起算 10 秒强杀，这里只占其中一小段 */
+const SHUTDOWN_RUN_WAIT_MS = 2000;
 
 interface Bundle {
   id: string;
   assembly: Assembly;
+  /** 真正在执行的 Run：宿主自己发起的，或 Orchestrator 经活动通知登记的续跑 Run */
   busyRunId: string | undefined;
+  /** 自动续跑循环占用的 Task（含轮间空隙）；与 busyRunId 分立——空隙期只有它 */
+  taskLoop: string | undefined;
+  /** busyRunId 当前是 Orchestrator 登记的那个 Run 时的 runId：回到空隙只清这一种，不清宿主自己的 Run */
+  loopRunId: string | undefined;
+  /** 会话物化以来的最近一次 boot 恢复报告（task.status 用）；boot 动作面是否落定问 Orchestrator 的 bootCommitted */
+  bootReports: TaskRecoveryReport[];
+  /** Orchestrator 活动通知的退订（会话删除时） */
+  offActivity: () => void;
   /** 会话目录（工作区护栏目录；切换工作区不影响既有 bundle） */
   dir: string;
   /** 会话所属工作区（分组快照用） */
@@ -90,6 +103,8 @@ export interface ServeBrainOptions {
   cwd: string;
   /** 覆盖确认超时（测试注入） */
   askTimeoutMs?: number;
+  /** T421 测试注入：开启自动续跑调度（生产装配缺省关，见 bootstrap 的 autoResume） */
+  autoResume?: boolean;
   onNotice?: (line: string) => void;
 }
 
@@ -126,10 +141,13 @@ export class DefaultServeBrain implements ServeBrainInterface {
   #log: string[] = [];
   #startedAt = Date.now();
   #testing = false;
+  /** T421 测试注入：开启自动续跑调度（生产装配缺省关） */
+  #autoResume: boolean | undefined;
 
   constructor(opts: ServeBrainOptions) {
     this.#tx = opts.transport ?? wsTransport(opts.hub!);
     this.#cwd = opts.cwd;
+    this.#autoResume = opts.autoResume;
     // 桌面壳注入 ZUBOL_ASK_TIMEOUT_MS（确认窗兜底下放宽）；CLI 态无此变量仍 120s
     const envAskMs = Number(process.env['ZUBOL_ASK_TIMEOUT_MS'] ?? '');
     this.#askTimeoutMs = opts.askTimeoutMs
@@ -341,7 +359,7 @@ ${t.tail ?? ''}`;
       workspace: this.#ws,
       channels: this.#channelRows(),
       sessions: { loaded: this.#bundles.size, known: [...this.#knownByWs.values()].reduce((n, g) => n + g.sessions.size, 0) },
-      running: [...this.#bundles.values()].filter((b) => b.busyRunId !== undefined).length,
+      running: [...this.#bundles.values()].filter((b) => this.#occupied(b)).length,
       profiles: Object.keys(this.#loaded.profiles).length,
       logTail: this.#log.slice(-30),
     };
@@ -551,6 +569,97 @@ ${t.tail ?? ''}`;
     return { ok: true };
   }
 
+  // ───────── T421 任务面（B3）：RPC task.* 的宿主实现 ─────────
+
+  /** task.create：显式发起长任务。受理即返回；requestId 幂等（重复请求返回既有 Task 的状态并标 duplicate） */
+  async taskCreate(p: { prompt: string; requestId?: string; sessionId?: string }): Promise<Record<string, unknown>> {
+    const sid = p.sessionId ?? 'default';
+    return this.#launchTask(sid, (orch) => orch.startTask(p.prompt, p.requestId !== undefined ? { requestId: p.requestId } : {}));
+  }
+
+  /** task.resume：手动续跑（不耗自动额度）。Task 处于待核验时须带 acknowledgeRisk，否则报错 */
+  async taskResume(p: { taskId: string; requestId?: string; sessionId?: string; acknowledgeRisk?: boolean }): Promise<Record<string, unknown>> {
+    const sid = p.sessionId ?? 'default';
+    return this.#launchTask(sid, (orch) => orch.resumeTask(p.taskId, {
+      ...(p.requestId !== undefined ? { requestId: p.requestId } : {}),
+      ...(p.acknowledgeRisk !== undefined ? { acknowledgeRisk: p.acknowledgeRisk } : {}),
+    }));
+  }
+
+  /** task.continue：在已有 Task 上接着做一步（新 Run） */
+  async taskContinue(p: { taskId: string; prompt: string; requestId?: string; sessionId?: string }): Promise<Record<string, unknown>> {
+    const sid = p.sessionId ?? 'default';
+    return this.#launchTask(sid, (orch) => orch.continueTask(p.taskId, p.prompt, p.requestId !== undefined ? { requestId: p.requestId } : {}));
+  }
+
+  /** task.cancel：停续跑循环 + 中断在途。没有活动任务时幂等返回 cancelled:false */
+  async taskCancel(p: { sessionId?: string }): Promise<Record<string, unknown>> {
+    const sid = p.sessionId ?? 'default';
+    const b = this.#bundles.get(sid);
+    if (b === undefined || (!this.#occupied(b) && b.assembly.taskOrchestrator.activeTaskId === undefined)) {
+      return { ok: true, cancelled: false, reason: 'no-active-task', sessionId: sid };
+    }
+    await b.assembly.taskOrchestrator.cancelTask();
+    return { ok: true, cancelled: true, sessionId: sid };
+  }
+
+  /** task.abandon：用户显式放弃。taskId 必须是本会话可读的 Task；续跑中 / Run 在途 / 待核验时拒绝 */
+  async taskAbandon(p: { taskId: string; sessionId?: string }): Promise<Record<string, unknown>> {
+    const sid = p.sessionId ?? 'default';
+    const orch = this.#bundles.get(sid)?.assembly.taskOrchestrator;
+    if (orch === undefined) throw new Error(`会话尚未打开：${sid}（先 open_session）`);
+    await orch.abandonTask(p.taskId);
+    return { ok: true, abandoned: true, taskId: p.taskId, sessionId: sid };
+  }
+
+  /** task.status：Task 清单 + 续跑循环的占用 + 本会话最近一次 boot 恢复报告（未打开的会话只回 loaded:false） */
+  taskStatus(p: { sessionId?: string }): Record<string, unknown> {
+    const sid = p.sessionId ?? 'default';
+    const b = this.#bundles.get(sid);
+    const orch = b?.assembly.taskOrchestrator;
+    return {
+      sessionId: sid,
+      loaded: b !== undefined,
+      running: b !== undefined && this.#occupied(b),
+      activity: orch?.activity,
+      tasks: orch?.listTasks() ?? [],
+      bootReports: b?.bootReports ?? [],
+    };
+  }
+
+  /** 任务启动的受理（task.create / resume / continue 共用）。受理即返回：
+   *  受理 = Orchestrator 就这次启动发出了首个占用通知；受理前的失败（校验、归属、并发拒绝）原样回传为错误；
+   *  受理之后的成败走事件。会话被占用时拒绝新的启动；等 boot 恢复落地（有界）后再判占用。 */
+  async #launchTask(sid: string, start: (orch: TaskOrchestrator) => Promise<TaskResult>): Promise<Record<string, unknown>> {
+    const b = await this.#ensureBundle(sid, { forRun: true });
+    await this.#settleBoot(b);
+    const busy = this.#busyText(b, sid);
+    if (busy !== null) throw new Error(busy);
+    const orch = b.assembly.taskOrchestrator;
+    return new Promise<Record<string, unknown>>((resolve, reject) => {
+      let settled = false;
+      let off = (): void => {};
+      const done = (fn: () => void): void => {
+        if (settled) return;
+        settled = true;
+        clearTimeout(timer);
+        off();
+        fn();
+      };
+      off = orch.onActivity((a) => {
+        if (a !== undefined) done(() => resolve({ accepted: true, sessionId: sid, taskId: a.taskId }));
+      });
+      const timer = setTimeout(() => done(() => resolve({ accepted: true, sessionId: sid })), 1500);
+      start(orch).then(
+        (r) => done(() => resolve({
+          accepted: true, sessionId: sid, taskId: r.taskId, outcome: r.outcome,
+          ...(r.duplicate === true ? { duplicate: true } : {}),
+        })),
+        (e) => done(() => reject(e instanceof Error ? e : new Error(String(e)))),
+      );
+    });
+  }
+
   #runCfg<T>(task: Promise<T>): Promise<T> {
     const next = this.#cfgQueue.then(() => task);
     this.#cfgQueue = next.catch(() => {}); // 队列永不断链
@@ -598,15 +707,24 @@ ${t.tail ?? ''}`;
           return;
         }
         const sid = cmd.sessionId ?? 'default';
-        const b = await this.#ensureBundle(sid);
+        // 因 Run 而物化：boot 恢复只做失效降级、不续接（用户在这一会话发消息就是接管）
+        const b = await this.#ensureBundle(sid, { forRun: true });
         // run.model（契约三-C）：带 model=本次目标模型并同步会话当前
         const wantedModel = (cmd as { model?: string }).model;
         if (wantedModel !== undefined && wantedModel !== b.assembly.currentName) {
           b.assembly.switchModel(wantedModel); // throw=未知档位（下方 catch 回 error）
           this.#applyCurrent(wantedModel);
         }
-        if (b.busyRunId !== undefined) {
-          reply.error(`会话 ${sid} 已有活跃 run（${b.busyRunId}），先 interrupt`);
+        // 会话被占用（Run 在途或任务续跑中）即拒绝；boot 恢复落地后再查一次——续接的 Run 可能此刻才登记
+        const busyNow = this.#busyText(b, sid);
+        if (busyNow !== null) {
+          reply.error(busyNow);
+          return;
+        }
+        await this.#settleBoot(b);
+        const busyAfter = this.#busyText(b, sid);
+        if (busyAfter !== null) {
+          reply.error(busyAfter);
           return;
         }
         b.busyRunId = cmd.requestId;
@@ -615,34 +733,23 @@ ${t.tail ?? ''}`;
         void b.assembly.agent.run(cmd.prompt, { requestId: cmd.requestId })
           .catch((e) => this.#tx.broadcastEvent({ type: 'error', text: `run 异常: ${e instanceof Error ? e.message : String(e)}` }, sid))
           .finally(() => {
-            b.busyRunId = undefined;
+            b.busyRunId = undefined; // 只清宿主自己发起的 Run，不碰 taskLoop
             this.#runs.delete(cmd.requestId);
             this.#broadcastSessions();
           });
         return; // 终态走 run.completed/failed 事件（§31.3：事件流即反馈）
       }
       case 'interrupt': {
-        if (cmd.requestId !== undefined) {
-          const sid = this.#runs.get(cmd.requestId);
-          if (sid === undefined) {
-            reply.error(`没有运行中的 run：${cmd.requestId}`);
-            return;
-          }
-          this.#cancelAsks(sid);
-          this.#bundles.get(sid)?.assembly.agent.interrupt();
-          return;
-        }
-        const running = [...this.#bundles.values()].filter((x) => x.busyRunId !== undefined);
-        if (running.length === 0) {
-          reply.error('当前没有运行中的 run');
+        const targets = this.#interruptTargets(cmd);
+        if (targets.length === 0) {
+          reply.error(cmd.requestId !== undefined ? `没有运行中的 run：${cmd.requestId}` : '当前没有运行中的 run');
           return;
         }
-        if (running.length > 1) {
-          reply.error(`有 ${running.length} 个会话在运行，interrupt 需要 requestId`);
+        if (targets.length > 1) {
+          reply.error(`有 ${targets.length} 个会话在运行，interrupt 需要 requestId 或 sessionId`);
           return;
         }
-        this.#cancelAsks(running[0]!.id);
-        running[0]!.assembly.agent.interrupt();
+        this.#interrupt(targets[0]!);
         return;
       }
       case 'clear': {
@@ -745,6 +852,10 @@ ${t.tail ?? ''}`;
           reply.error(`会话 ${sid} 正在运行（${b.busyRunId}），先 interrupt 再删除`);
           return;
         }
+        if (b !== undefined && b.taskLoop !== undefined) {
+          reply.error(`会话 ${sid} 的任务 ${b.taskLoop} 正在自动续跑，先 interrupt 再删除`);
+          return;
+        }
         this.#cancelAsks(sid);
         if (b !== undefined) {
           try {
@@ -752,6 +863,7 @@ ${t.tail ?? ''}`;
           } catch {
             // endSession 失败不阻断删除
           }
+          b.offActivity();
           this.#bundles.delete(sid);
         }
         deleteSession(this.#wsDirOf(sid), sid);
@@ -776,7 +888,10 @@ ${t.tail ?? ''}`;
     }
   }
 
-  async #ensureBundle(sid: string): Promise<Bundle> {
+  /** 会话物化。同一会话只物化一次，boot 恢复（报告 + 动作面）随之只跑一次。
+   *  opts.forRun：因 Run / 任务启动而物化——boot 恢复只做失效降级、不续接（用户在这一会话发起工作就是接管）；
+   *  其余路径（open_session 等）报告后执行续接。 */
+  async #ensureBundle(sid: string, opts?: { forRun?: boolean }): Promise<Bundle> {
     let b = this.#bundles.get(sid);
     if (b !== undefined) return b;
     // 零档位/档位不可用闸门（契约三-G/I：fail-closed 且指路配置页）
@@ -810,24 +925,101 @@ ${t.tail ?? ''}`;
       mode: this.#sessionModes.get(sid) ?? this.#mode,
       settings: this.#settings,
       session,
+      autoResume: this.#autoResume === true,
       sharedMcp: this.#mcp === undefined && this.#mcpPromise !== undefined ? await this.#mcpPromise : this.#mcp,
       onAsk: (req) => this.#ask(sid, req),
       onEvent: (e) => this.#tx.broadcastEvent(e, sid),
       onNotice: this.#notice,
     });
-    b = { id: sid, assembly, busyRunId: undefined, dir, ws };
+    const orch = assembly.taskOrchestrator;
+    b = {
+      id: sid, assembly, busyRunId: undefined, taskLoop: undefined, loopRunId: undefined,
+      bootReports: [],
+      offActivity: orch.onActivity((a) => this.#onTaskActivity(sid, a)),
+      dir, ws,
+    };
     this.#bundles.set(sid, b);
     this.#broadcastSessions();
-    // T421 Commit A：会话物化即 boot 扫描——恢复判定只出报告（may-start 的执行归 Commit B 调度）
-    void assembly.taskOrchestrator?.recoverOnBoot().then((reports) => {
-      for (const r of reports) {
-        this.#note2(`[task.recovery] ${r.taskId} → ${r.action}：${r.detail}`);
-        this.#tx.broadcastEvent({ type: 'task.recovery', taskId: r.taskId, action: r.action, detail: r.detail }, sid);
-      }
-    }).catch(() => { /* 扫描失败不阻断会话 */ });
+    // T421：会话物化即 boot 扫描——恢复判定只出报告；动作面（孤儿清剿 / 回填 / 失效降级 / 续接）在 applyBootRecovery。
+    // 动作面可能包含一次续接（要等续接的 Run 与其后的循环结束才结束）；失败只记日志 + 发 error 事件，不阻断会话
+    void orch.recoverOnBoot()
+      .then(async (reports) => {
+        b.bootReports = reports;
+        for (const r of reports) {
+          this.#note2(`[task.recovery] ${r.taskId} → ${r.action}：${r.detail}`);
+          this.#tx.broadcastEvent({ type: 'task.recovery', taskId: r.taskId, action: r.action, detail: r.detail }, sid);
+        }
+        await orch.applyBootRecovery(reports, { execute: opts?.forRun !== true });
+      })
+      .catch((e) => {
+        const msg = `任务恢复失败：${e instanceof Error ? e.message : String(e)}`;
+        this.#note2(msg);
+        this.#tx.broadcastEvent({ type: 'error', text: msg }, sid);
+      });
     return b;
   }
 
+  /** 会话是否被占用：有 Run 在途，或任务续跑循环占用（含轮间空隙） */
+  #occupied(b: Bundle): boolean {
+    return b.busyRunId !== undefined || b.taskLoop !== undefined;
+  }
+
+  /** 会话被占用的原因；空闲返回 null */
+  #busyText(b: Bundle, sid: string): string | null {
+    if (b.busyRunId !== undefined) return `会话 ${sid} 已有活跃 run（${b.busyRunId}），先 interrupt`;
+    if (b.taskLoop !== undefined) return `会话 ${sid} 的任务 ${b.taskLoop} 正在自动续跑，先 interrupt`;
+    return null;
+  }
+
+  /** 新 Run / 新任务启动前等 boot 动作面落定（续接的 Run 已登记，或已判定不续接），落定后按占用判定。
+   *  落定前的窗口里续接的 Run 还没登记：此刻放行的新启动会与它撞车。Orchestrator 的入口同样等着这个落定（屏障 + task.* 入口），
+   *  这里等是为了给用户「先 interrupt」的明确回执 */
+  async #settleBoot(b: Bundle): Promise<void> {
+    await b.assembly.taskOrchestrator.bootCommitted;
+  }
+
+  /** Orchestrator 活动通知 → 宿主占用。有 runId：登记为在执行的 Run；回到空隙（active 但无 runId）：
+   *  只清 Orchestrator 登记的那个 busyRunId，taskLoop 保留并继续广播「被占用」；不占用：全部清除。 */
+  #onTaskActivity(sid: string, a: TaskLoopActivity | undefined): void {
+    const b = this.#bundles.get(sid);
+    if (b === undefined) return;
+    if (a !== undefined && a.runId !== undefined) {
+      b.loopRunId = a.runId;
+      b.busyRunId = a.runId;
+      this.#runs.set(a.runId, sid);
+      b.taskLoop = a.taskId;
+    } else {
+      if (b.loopRunId !== undefined) {
+        if (b.busyRunId === b.loopRunId) b.busyRunId = undefined;
+        this.#runs.delete(b.loopRunId);
+        b.loopRunId = undefined;
+      }
+      b.taskLoop = a === undefined ? undefined : a.taskId;
+    }
+    this.#broadcastSessions();
+  }
+
+  /** interrupt 的目标会话：带 requestId → 该 Run 所在会话；带 sessionId → 该会话（被占用才算）；都没有 → 全部被占用的会话 */
+  #interruptTargets(cmd: { requestId?: string; sessionId?: string }): Bundle[] {
+    if (cmd.requestId !== undefined) {
+      const sid = this.#runs.get(cmd.requestId);
+      const b = sid === undefined ? undefined : this.#bundles.get(sid);
+      return b === undefined ? [] : [b];
+    }
+    if (typeof cmd.sessionId === 'string' && cmd.sessionId !== '') {
+      const b = this.#bundles.get(cmd.sessionId);
+      return b !== undefined && this.#occupied(b) ? [b] : [];
+    }
+    return [...this.#bundles.values()].filter((b) => this.#occupied(b));
+  }
+
+  /** 中断目标会话：结清挂起的权限确认 + 中断在途 Run + 停续跑循环（空隙期没有 Run，靠后者） */
+  #interrupt(b: Bundle): void {
+    this.#cancelAsks(b.id);
+    b.assembly.agent.interrupt();
+    b.assembly.taskOrchestrator.requestCancel();
+  }
+
   /** 权限 WS 往返（§19.4）：广播 permission.request 等 permission_decision；零连接/超时 deny */
   #ask(sessionId: string, req: AskRequest): Promise<'allow' | 'deny'> {
     if (this.#tx.clientCount === 0) return Promise.resolve('deny'); // 等价 -p fail-closed
@@ -863,7 +1055,8 @@ ${t.tail ?? ''}`;
       id: b.id,
       title: b.assembly.session.title,
       model: b.assembly.currentProfile.model,
-      running: b.busyRunId !== undefined,
+      running: this.#occupied(b),
+      busyRunId: b.busyRunId,
       messageCount: b.assembly.session.messages.length,
       updatedAt: b.assembly.session.updatedAt,
       loaded: true,
@@ -930,12 +1123,32 @@ ${t.tail ?? ''}`;
     return undefined;
   }
 
-  /** SIGINT：全 bundle endSession + 共享 MCP 杀树 */
+  /** SIGINT / app.shutdown：先停掉在途的 Run——宿主自己发起的 Run 没有别人会停（关停收敛只管租约 Run），
+   *  不停就被进程退出拦腰截断、不留终态；停 = 中断 + 结清挂起的权限确认（它不认中断信号，不结清则收敛等待必然超时）。
+   *  有界等在途的 Run 退出，再逐个 endSession（内含任务续跑的关停收敛）+ 共享 MCP 杀树 */
   async shutdown(): Promise<void> {
+    for (const b of this.#bundles.values()) {
+      this.#cancelAsks(b.id);
+      if (this.#occupied(b)) this.#interrupt(b);
+    }
+    await this.#awaitRunsDone(SHUTDOWN_RUN_WAIT_MS);
     for (const b of this.#bundles.values()) await b.assembly.endSession();
     this.#bundles.clear();
     for (const c of this.#mcp?.clients ?? []) c.shutdown();
   }
+
+  /** 等在途的 Run 退出（busyRunId 清空），最多 ms；退不出就不再等，交进程退出兜底 */
+  #awaitRunsDone(ms: number): Promise<void> {
+    const t0 = Date.now();
+    return new Promise<void>((resolve) => {
+      const tick = (): void => {
+        const busy = [...this.#bundles.values()].some((b) => b.busyRunId !== undefined);
+        if (!busy || Date.now() - t0 >= ms) { resolve(); return; }
+        setTimeout(tick, 10);
+      };
+      tick();
+    });
+  }
 }
 
 export async function startServeBrain(opts: ServeBrainOptions): Promise<DefaultServeBrain> {
warning: in the working copy of 'src/serve/brain.ts', LF will be replaced by CRLF the next time Git touches it
```

### 4.3 其余生产文件

#### `desktop/renderer/src/App.tsx`

```diff
diff --git a/desktop/renderer/src/App.tsx b/desktop/renderer/src/App.tsx
index 8297eec..dbb186b 100644
--- a/desktop/renderer/src/App.tsx
+++ b/desktop/renderer/src/App.tsx
@@ -13,6 +13,15 @@ import { SettingsModal } from './components/SettingsModal';
 
 let seq = 0;
 
+/** T421：任务暂停原因 → 文案（task.paused.reason；未知原因原样显示） */
+const TASK_PAUSE_TEXT: Record<string, string> = {
+  'run-completed-without-complete-intent': '这一轮执行完成，任务尚未声明完成',
+  'auto-resume-exhausted': '自动续跑额度已用尽，需要手动续跑',
+  'auto-resume-cancelled': '已取消自动续跑',
+  'auto-resume-failed': '自动续跑失败，不会自动重试',
+  'runtime-shutdown': '运行时关停',
+};
+
 export function App(): JSX.Element {
   const { th, themeKey, setThemeKey, fontSize, setFontSize, bgUrl, setBgUrl, bgDim, setBgDim } = useTheme();
   const [msgs, setMsgs] = useState<Msg[]>([]);
@@ -84,8 +93,20 @@ export function App(): JSX.Element {
     } else if (t === 'tool.completed' || t === 'tool.failed') {
       setCurTool((c) => c === null ? c : { ...c, state: t === 'tool.completed' ? 'ok' as const : 'fail' as const });
     } else if (t === 'run.started') setRunning(true);
-    else if (t === 'run.completed') setRunning(false);
-    else if (t === 'run.failed' || t === 'error') {
+    else if (t === 'run.completed') {
+      setRunning(false);
+      // 执行完成 ≠ 记录可靠保存：终态没落盘时任务不会被标记完成，必须让人看见
+      if (e['terminalPersisted'] === false) setMsgs((m) => [...m, { role: 'sys', text: '⚠ 执行已结束，但终态记录未能可靠保存：本次结果不会计入任务完成，请勿只依赖本次会话记录' }]);
+    } else if (t === 'task.checkpoint' || t === 'task.resumed') {
+      // T421：任务自动续跑中（含轮间空隙）保持「运行中」——■ 停止经 session.interrupt 落到会话上停循环
+      setRunning(true);
+    } else if (t === 'task.paused' || t === 'task.completed') {
+      const reason = String(e['reason'] ?? '');
+      setMsgs((m) => [...m, { role: 'sys', text: t === 'task.completed' ? '✓ 任务完成' : `· 任务暂停：${TASK_PAUSE_TEXT[reason] ?? reason}` }]);
+    } else if (t === 'task.recovery') {
+      const tid = String(e['taskId'] ?? '');
+      setMsgs((m) => [...m, { role: 'sys', text: `· 任务恢复 ${tid === '' ? '会话' : tid} → ${String(e['action'] ?? '')}：${String(e['detail'] ?? '')}` }]);
+    } else if (t === 'run.failed' || t === 'error') {
       setRunning(false);
       let text = String(e[t === 'error' ? 'text' : 'reason'] ?? '运行失败');
       if (/apiKey|401/.test(text)) text += '（该档位 key 失效：⚙ 设置里更新 key，或换底部模型下拉档位）';
warning: in the working copy of 'desktop/renderer/src/App.tsx', LF will be replaced by CRLF the next time Git touches it
```

#### `desktop/shared/rpc-schema.ts`

```diff
diff --git a/desktop/shared/rpc-schema.ts b/desktop/shared/rpc-schema.ts
index 4e0f98c..5c7b725 100644
--- a/desktop/shared/rpc-schema.ts
+++ b/desktop/shared/rpc-schema.ts
@@ -23,12 +23,13 @@ export type ControlFrame =
   | { type: 'ready'; protocolVersion: number; version: string; pid: number }
   | { type: 'exited'; code: number };
 
-/** 方法白名单（冻结；UI 不得自行发明） */
+/** 方法白名单（冻结；UI 不得自行发明）。T421 B3 增 task.* 六项（任务协议宿主面） */
 export const METHODS = [
   'session.run', 'session.interrupt', 'session.clear', 'session.open', 'session.rename', 'session.delete',
   'project.list', 'project.open', 'project.close', 'project.scan',
   'model.switch', 'profile.save', 'profile.delete', 'profile.test', 'profile.models',
   'permission.decide', 'permission.set', 'mcp.set', 'search.sessions', 'session.recap', 'goal.set', 'app.status', 'app.shutdown',
+  'task.create', 'task.resume', 'task.continue', 'task.cancel', 'task.abandon', 'task.status',
 ] as const;
 export type Method = typeof METHODS[number];
 export const NOTIFY_METHODS = ['ev', 'sessions', 'profiles', 'workspace', 'rpc.cancel'] as const;
@@ -73,6 +74,12 @@ const optNum = (p: RpcParams, k: string, min: number, max: number): string | nul
   return typeof v === 'number' && Number.isFinite(v) && v >= min && v <= max ? null : `${k} 必须是 ${min}..${max} 的数字`;
 };
 
+const optBool = (p: RpcParams, k: string): string | null => {
+  const v = p[k];
+  if (v === undefined || v === null) return null;
+  return typeof v === 'boolean' ? null : `${k} 必须是布尔值`;
+};
+
 const validateProfileBody = (p: RpcParams): string | null => {
   const prof = p['profile'];
   if (prof === null || typeof prof !== 'object') return 'profile 必须是对象';
@@ -129,6 +136,13 @@ export const VALIDATORS: Record<Method, Validator> = {
   'goal.set': (p) => reqStr(p, 'sessionId', CAPS.sessionId) ?? optStr(p, 'goal', 200),
   'app.status': () => null,
   'app.shutdown': () => null,
+  // T421 任务面：create / resume / continue 带 requestId（幂等），受理即返回；cancel / abandon / status 同步
+  'task.create': (p) => reqStr(p, 'prompt', CAPS.prompt) ?? optStr(p, 'requestId', CAPS.requestId) ?? optStr(p, 'sessionId', CAPS.sessionId),
+  'task.resume': (p) => reqStr(p, 'taskId', CAPS.id) ?? optStr(p, 'requestId', CAPS.requestId) ?? optStr(p, 'sessionId', CAPS.sessionId) ?? optBool(p, 'acknowledgeRisk'),
+  'task.continue': (p) => reqStr(p, 'taskId', CAPS.id) ?? reqStr(p, 'prompt', CAPS.prompt) ?? optStr(p, 'requestId', CAPS.requestId) ?? optStr(p, 'sessionId', CAPS.sessionId),
+  'task.cancel': (p) => optStr(p, 'sessionId', CAPS.sessionId),
+  'task.abandon': (p) => reqStr(p, 'taskId', CAPS.id) ?? optStr(p, 'sessionId', CAPS.sessionId),
+  'task.status': (p) => optStr(p, 'sessionId', CAPS.sessionId),
 };
 
 export const isMethod = (m: string): m is Method => (METHODS as readonly string[]).includes(m);
warning: in the working copy of 'desktop/shared/rpc-schema.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/agent/loop.ts`

```diff
diff --git a/src/agent/loop.ts b/src/agent/loop.ts
index fc86d1f..4ceb6ed 100644
--- a/src/agent/loop.ts
+++ b/src/agent/loop.ts
@@ -219,7 +219,7 @@ export class Agent {
     if (run.status === 'failed' && failedReason !== undefined) {
       this.emit({ type: 'run.failed', runId: run.id, reason: failedReason });
     } else if (run.status === 'completed') {
-      this.emit({ type: 'run.completed', runId: run.id, turns: run.turns });
+      this.emit({ type: 'run.completed', runId: run.id, turns: run.turns, terminalPersisted: persistence.terminalRecordPersisted });
     }
   }
 
warning: in the working copy of 'src/agent/loop.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/bootstrap.ts`

```diff
diff --git a/src/bootstrap.ts b/src/bootstrap.ts
index f4ae6b3..4dd57f8 100644
--- a/src/bootstrap.ts
+++ b/src/bootstrap.ts
@@ -63,6 +63,8 @@ export interface AssemblyOptions {
   withBgTasks?: boolean;
   /** 诊断行出口（MCP notes / SessionStart 提示）；缺省 console.log */
   onNotice?: (line: string) => void;
+  /** T421：自动续跑调度开关（缺省关）。宿主接入占用与中断路由后由装配开启；测试装配显式传 true */
+  autoResume?: boolean;
 }
 
 export interface Assembly {
@@ -79,7 +81,7 @@ export interface Assembly {
   checkpoints: CheckpointManager;
   readTracker: ReadTracker;
   bgManager: BgTaskManager | undefined;
-  /** T421：任务协议（recoverOnBoot/手动续跑/事件观察；Commit B 接自动调度） */
+  /** T421：任务协议（recoverOnBoot/applyBootRecovery/手动续跑/自动续跑调度/事件观察） */
   taskOrchestrator: TaskOrchestrator;
   /** 档位切换（校验+重建 provider+注入；REPL registry 与 serve switch_model 帧共用）。未知档位 throw */
   switchModel(name: string): string;
@@ -197,8 +199,8 @@ export async function createAssembly(opts: AssemblyOptions): Promise<Assembly> {
   const engine = new DefaultContextEngine(cwd, skills, agentDefs);
 
   // T421：任务协议——Orchestrator 晚绑定 Agent（onEvent 环）。
-  // autoResume：宿主（brain / REPL）接入占用与中断路由之前保持关闭
-  const taskOrch = new TaskOrchestrator({ session, taskSettings: settings.task, onEvent: (e) => onEvent(e), autoResume: false });
+  // autoResume：宿主（brain / REPL）接入占用与中断路由之前保持关闭（B3 验收通过后才在装配处开启）
+  const taskOrch = new TaskOrchestrator({ session, taskSettings: settings.task, onEvent: (e) => onEvent(e), autoResume: opts.autoResume === true });
   const taskPort = createTaskControlPort(taskOrch);
   tools.push(taskTool);
 
warning: in the working copy of 'src/bootstrap.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/domain/events.ts`

```diff
diff --git a/src/domain/events.ts b/src/domain/events.ts
index 4ef08b1..48f0cd1 100644
--- a/src/domain/events.ts
+++ b/src/domain/events.ts
@@ -6,7 +6,8 @@ import type { RunTermination, ToolResultMetadata } from './types';
 
 export type AgentEvent =
   | { type: 'run.started'; runId: string }
-  | { type: 'run.completed'; runId: string; turns: number }
+  /** terminalPersisted：终态记录是否可靠落盘（缺省=未知，按已落盘处理）。为 false 时宿主应提示「执行结束但记录未可靠保存」 */
+  | { type: 'run.completed'; runId: string; turns: number; terminalPersisted?: boolean }
   | { type: 'run.failed'; runId: string; reason: string }
   /** T421 任务协议事件族（v4 §6：本批只发事件+CLI 打印，UI 呈现归界面打磨阶段） */
   | { type: 'task.checkpoint'; taskId: string; termination?: RunTermination }
warning: in the working copy of 'src/domain/events.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/index.ts`

```diff
diff --git a/src/index.ts b/src/index.ts
index 328146e..1e9ddb2 100644
--- a/src/index.ts
+++ b/src/index.ts
@@ -377,6 +377,12 @@ async function main(): Promise<void> {
   };
 
   if (isPrint) {
+    // T421（B3）：-p 的提示词就是这一会话的接管——boot 恢复只做孤儿清剿 / 回填 / 失效降级，不续接（同 brain 的 run 路径）
+    try {
+      await assembly.taskOrchestrator.applyBootRecovery(await assembly.taskOrchestrator.recoverOnBoot(), { execute: false });
+    } catch (e) {
+      console.error(`[zubol] 任务恢复失败（不阻断本次运行）：${e instanceof Error ? e.message : String(e)}`);
+    }
     await runPrintMode(agent, session, printFormat, printValue ?? '', (fn) => { sink.fn = fn; });
     await endSession();
     return;
@@ -556,7 +562,11 @@ async function main(): Promise<void> {
       pendingWechatParams = null;
       wechatInbox(p);
     }
-  } : undefined);
+  } : undefined,
+  // T421（B3）：提示符就绪后做任务恢复（boot 报告打印在横幅之后；续接的 Run 经事件流呈现）
+  () => { void bootRecover(); },
+  // T421（B3）：续跑循环占用会话时输入排队，Ctrl+C 停循环
+  assembly.taskOrchestrator);
 
   // stdin EOF 正常关闭的兜底（/exit 与双 Ctrl+C 已在 repl 内先跑 endSession，幂等）
   await endSession();
@@ -580,6 +590,18 @@ async function main(): Promise<void> {
     session.append('compact', { reason: 'rewind', keepCount: entry.messageCount });
     return `会话已回退到 #${cpSeq}（保留 ${session.messages.length} 条消息，作废 ${before - session.checkpoints.length} 个 checkpoint）`;
   }
+
+  /** T421（B3）：REPL 启动是「非 Run 路径」的会话物化——打印 boot 恢复报告，随后完成已授权的启动。
+   *  续接的 Run 与之后的续跑循环经事件流呈现；循环占用期间输入排队。失败只打印，不阻断 REPL。 */
+  async function bootRecover(): Promise<void> {
+    try {
+      const reports = await assembly.taskOrchestrator.recoverOnBoot();
+      for (const r of reports) console.log(dim(`↻ 任务恢复 ${r.taskId} → ${r.action}：${r.detail}`));
+      await assembly.taskOrchestrator.applyBootRecovery(reports);
+    } catch (e) {
+      console.log(dim(`↻ 任务恢复失败：${e instanceof Error ? e.message : String(e)}`));
+    }
+  }
 }
 
 /** -p 无 UI 确认处理器：确认类一律拒绝（fail-closed，§21），拒绝原因会回喂模型 */
warning: in the working copy of 'src/index.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/serve/gui.ts`

```diff
diff --git a/src/serve/gui.ts b/src/serve/gui.ts
index b6eaa46..5b8d624 100644
--- a/src/serve/gui.ts
+++ b/src/serve/gui.ts
@@ -128,7 +128,7 @@ function onEvent (e) {
     case 'provider.text': closeBubble(); var b = aBubble(); b.textContent = e.text; scroll(); break;
     case 'provider.text_delta': aBubble().textContent += e.delta; scroll(); break;
     case 'run.started': runningRunId = e.runId; $('stop').disabled = false; evline('▶ run ' + e.runId); break;
-    case 'run.completed': runningRunId = null; $('stop').disabled = true; closeBubble(); evline('✓ 完成（' + e.turns + ' 轮）'); break;
+    case 'run.completed': runningRunId = null; $('stop').disabled = true; closeBubble(); evline('✓ 完成（' + e.turns + ' 轮）' + (e.terminalPersisted === false ? ' ⚠ 终态记录未可靠保存，不计入任务完成' : '')); break;
     case 'run.failed': runningRunId = null; $('stop').disabled = true; closeBubble(); evline('✗ ' + e.reason); break;
     case 'tool.started': evline('⟐ ' + e.toolName + (e.argsPreview ? ' ' + e.argsPreview : '')); break;
     case 'tool.completed': evline('  ✓ ' + (e.preview || '').slice(0, 120)); break;
@@ -136,6 +136,12 @@ function onEvent (e) {
     case 'usage': if (e.usage) evline('· tokens ' + e.usage.inputTokens + ' 进 / ' + e.usage.outputTokens + ' 出'); break;
     case 'provider.retry': evline('↻ 重试 ' + e.attempt + '/' + e.maxRetries + '（' + e.reason + '）'); break;
     case 'context.warning': evline('⚠ 上下文 ' + e.usedTokens + '/' + e.maxTokens + '，自动压缩'); break;
+    // T421：任务续跑期间（含轮间空隙）■ 保持可用；空隙期没有 Run，interrupt 落到会话上停循环
+    case 'task.checkpoint': $('stop').disabled = false; evline('· 已保存任务检查点，等待自动续跑（■ 可停止）'); break;
+    case 'task.resumed': evline('↻ 任务续跑 ' + (e.source === 'boot' ? '启动续接' : '第 ' + (e.attempt || 0) + '/' + (e.max || 0) + ' 次')); break;
+    case 'task.paused': if (runningRunId === null) $('stop').disabled = true; evline('· 任务暂停：' + e.reason); break;
+    case 'task.completed': if (runningRunId === null) $('stop').disabled = true; evline('✓ 任务完成'); break;
+    case 'task.recovery': evline('· 任务恢复 ' + (e.taskId || '会话') + ' → ' + e.action + '：' + e.detail); break;
     case 'error': evline('✗ ' + e.text); break;
     case 'permission.request':
       perm.style.display = 'block';
warning: in the working copy of 'src/serve/gui.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/serve/rpcApp.ts`

```diff
diff --git a/src/serve/rpcApp.ts b/src/serve/rpcApp.ts
index 7dd2549..3188c0a 100644
--- a/src/serve/rpcApp.ts
+++ b/src/serve/rpcApp.ts
@@ -29,7 +29,7 @@ function toCommand(method: Method, p: RpcParams): BrainCommand {
       if (s('model') !== undefined) (c as { model?: string }).model = s('model');
       return c;
     }
-    case 'session.interrupt': return { type: 'interrupt', ...(s('requestId') !== undefined ? { requestId: s('requestId')! } : {}) };
+    case 'session.interrupt': return { type: 'interrupt', ...(s('requestId') !== undefined ? { requestId: s('requestId')! } : {}), ...(s('sessionId') !== undefined ? { sessionId: s('sessionId')! } : {}) };
     case 'session.clear': return { type: 'clear', sessionId: s('sessionId')! };
     case 'session.open': return { type: 'open_session', sessionId: s('sessionId')! };
     case 'session.rename': return { type: 'rename_session', sessionId: s('sessionId')!, title: s('title') ?? '' };
@@ -90,6 +90,16 @@ export async function runApp(opts: { cwd: string; onExit?: (code: number) => voi
         case 'goal.set': return b.setGoal(s('sessionId')!, String(params['goal'] ?? ''));
         case 'app.status': return b.appStatus();
         case 'app.shutdown': return await b.shutdownNow().then((r) => { setTimeout(() => process.exit(0), 120); return r; });
+        // T421 B3：任务面（受理即返回；result 结构由 brain 定义）
+        case 'task.create': return await b.taskCreate({ prompt: s('prompt')!, requestId: s('requestId'), sessionId: s('sessionId') });
+        case 'task.resume': return await b.taskResume({
+          taskId: s('taskId')!, requestId: s('requestId'), sessionId: s('sessionId'),
+          acknowledgeRisk: typeof params['acknowledgeRisk'] === 'boolean' ? params['acknowledgeRisk'] : undefined,
+        });
+        case 'task.continue': return await b.taskContinue({ taskId: s('taskId')!, prompt: s('prompt')!, requestId: s('requestId'), sessionId: s('sessionId') });
+        case 'task.cancel': return await b.taskCancel({ sessionId: s('sessionId') });
+        case 'task.abandon': return await b.taskAbandon({ taskId: s('taskId')!, sessionId: s('sessionId') });
+        case 'task.status': return b.taskStatus({ sessionId: s('sessionId') });
         default: break;
       }
       const cmd = toCommand(method, params);
@@ -102,15 +112,24 @@ export async function runApp(opts: { cwd: string; onExit?: (code: number) => voi
           const finish = (fn: () => void): void => { if (!settled) { settled = true; clearTimeout(t); fn(); } };
           const t = setTimeout(() => finish(() => resolve({ accepted: true, sessionId: sid })), 1500);
           b.onCommand(cmd, {
-            error: (m) => finish(() => {
+            error: (m) => {
+              // 拒绝原因同时经 ev 广播：受理窗口之外才到的拒绝，RPC 已回 accepted，只能靠这条事件让 UI 看见原因
               host.notify('ev', { event: { type: 'error', text: m }, sessionId: sid });
-              reject(new Error(m));
-            }),
+              finish(() => reject(new Error(m)));
+            },
             ok: () => finish(() => resolve({ accepted: true, sessionId: sid })),
             history: () => {},
           });
         });
       }
+      if (cmd.type === 'interrupt') {
+        // interrupt 是同步命令：拒绝（没有运行中的 run / 多个会话在运行）在 onCommand 返回之前就回了 error，
+        // 成功时 brain 不回执——所以没有 error 即成功，当场结算（走 callBrain 会空等到超时）
+        return await new Promise<unknown>((resolve, reject) => {
+          b.onCommand(cmd, { error: (m) => reject(new Error(m)), ok: (m) => resolve({ ok: true, message: m }), history: () => resolve({ ok: true }) });
+          resolve({ ok: true, interrupted: true });
+        });
+      }
       return await callBrain(b, cmd);
     },
     onNotify: () => {}, // rpc.cancel：best-effort，目标操作均即时完成，暂无取消面
warning: in the working copy of 'src/serve/rpcApp.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/serve/ws.ts`

```diff
diff --git a/src/serve/ws.ts b/src/serve/ws.ts
index bb4632e..e3e353b 100644
--- a/src/serve/ws.ts
+++ b/src/serve/ws.ts
@@ -21,7 +21,7 @@ export type InboundFrame =
   | { type: 'ping' }
   | { type: 'resume'; lastSeq: number }
   | { type: 'run'; prompt: string; requestId: string; sessionId?: string }
-  | { type: 'interrupt'; requestId?: string }
+  | { type: 'interrupt'; requestId?: string; sessionId?: string }
   | { type: 'clear'; sessionId?: string }
   | { type: 'switch_model'; name: string; sessionId?: string }
   | { type: 'scan' }
warning: in the working copy of 'src/serve/ws.ts', LF will be replaced by CRLF the next time Git touches it
```

#### `src/ui/repl.ts`

```diff
diff --git a/src/ui/repl.ts b/src/ui/repl.ts
index 59e6b07..5ff0ed0 100644
--- a/src/ui/repl.ts
+++ b/src/ui/repl.ts
@@ -80,6 +80,42 @@ export interface BgTasksController {
   killAll(): number;
 }
 
+/** 任务续跑循环对会话的占用视图（T421 B3；TaskOrchestrator 结构性满足——UI 层不 import task/*） */
+export interface TaskLoopView {
+  taskId: string;
+  /** 循环是否占用会话（含轮间空隙） */
+  active: boolean;
+  /** 当前真正在执行的 Run；轮间空隙为空 */
+  runId?: string;
+  /** 已启动的续跑序号与额度上限 */
+  attempt: number;
+  max: number;
+}
+
+/** 任务续跑循环的后端（装配层注入）：占用订阅 + 取消（空隙期没有 Run，靠它停循环） */
+export interface TaskLoopHost {
+  readonly activity: TaskLoopView | undefined;
+  onActivity(cb: (a: TaskLoopView | undefined) => void): () => void;
+  requestCancel(): void;
+}
+
+/** 一行输入处理（handle）的异步异常出口（T421 B3）：打印一行、复位占用、会话空闲时重画提示符。
+ *  依赖经参数注入以便单测；返回的函数直接接在 Promise 的 catch 上。 */
+export function makeHandleFailure(deps: {
+  setBusy(busy: boolean): void;
+  isOccupied(): boolean;
+  closeStreamText(): void;
+  drawPrompt(): void;
+  log(line: string): void;
+}): (e: unknown) => void {
+  return (e: unknown): void => {
+    deps.setBusy(false);
+    deps.closeStreamText();
+    deps.log(red(`✗ ${e instanceof Error ? e.message : String(e)}`));
+    if (!deps.isOccupied()) deps.drawPrompt();
+  };
+}
+
 /** 状态栏后台任务短名（v1.2.0-dev2，用户点名「就显示个 galileo_watch_loop.py，不用描述」）：
  *  优先取常见脚本/可执行扩展名的文件名（引号/盘符路径自动剥），否则取首个空白分隔词。 */
 export function bgTaskLabel(command: string): string {
@@ -234,6 +270,15 @@ export function closeStreamText(): void {
   }
 }
 
+/** 任务暂停原因 → 终端文案（task.paused.reason；未知原因原样显示） */
+const TASK_PAUSE_TEXT: Record<string, string> = {
+  'run-completed-without-complete-intent': '这一轮执行完成，任务尚未声明完成',
+  'auto-resume-exhausted': '自动续跑额度已用尽，需要手动续跑',
+  'auto-resume-cancelled': '已取消自动续跑',
+  'auto-resume-failed': '自动续跑失败，不会自动重试',
+  'runtime-shutdown': '运行时关停',
+};
+
 /** 事件渲染（由装配层注入 Agent.onEvent）；事件模型见 domain/events.ts（§7.4） */
 export function printEvent(e: AgentEvent): void {
   if (e.type !== 'provider.text_delta' && e.type !== 'provider.thinking_delta') closeStreamText();
@@ -332,6 +377,29 @@ export function printEvent(e: AgentEvent): void {
     case 'usage':
       console.log(dim(`  · tokens ${e.usage?.inputTokens ?? '?'} 进 / ${e.usage?.outputTokens ?? '?'} 出`));
       break;
+    case 'run.completed':
+      // 执行完成 ≠ 记录可靠保存：终态没落盘时任务不会被标记完成，必须让人看见
+      if (e.terminalPersisted === false) {
+        console.log(yellow('⚠ 执行已结束，但终态记录未能可靠保存：本次结果不会计入任务完成，请勿只依赖本次会话记录'));
+      }
+      break;
+    case 'task.resumed': {
+      const source = e.source === 'boot' ? '启动续接' : e.authorization === 'user-approved' ? '手动续跑' : '自动续跑';
+      console.log(dim(`↻ 任务续跑${e.attempt !== undefined && e.max !== undefined ? ` 第 ${e.attempt}/${e.max} 次` : ''}（${source}）`));
+      break;
+    }
+    case 'task.checkpoint':
+      console.log(dim(`· 已保存任务检查点（上一轮：${e.termination ?? '未知'}）`));
+      break;
+    case 'task.paused':
+      console.log(dim(`· 任务暂停：${TASK_PAUSE_TEXT[e.reason] ?? e.reason}`));
+      break;
+    case 'task.completed':
+      console.log(green('✓ 任务完成'));
+      break;
+    case 'task.recovery':
+      console.log(dim(`· 任务恢复 ${e.taskId === '' ? '会话' : e.taskId} → ${e.action}：${e.detail}`));
+      break;
     default:
       break; // run.* / user.prompt 等生命周期事件不渲染
   }
@@ -381,6 +449,10 @@ export async function startRepl(
     submit(prompt: string, meta: ChannelMeta): Promise<string>;
     onReply(cb: (text: string, meta: ChannelMeta) => Promise<void> | void): void;
   }) => void,
+  /** T421（B3）：提示符与横幅就绪后回调一次——装配层在此触发任务恢复（boot 报告打印 + 续接经事件流呈现） */
+  onReady?: () => void,
+  /** T421（B3）：任务续跑循环后端（装配层注入 TaskOrchestrator）；缺省 = 本会话没有自动续跑 */
+  taskLoop?: TaskLoopHost,
 ): Promise<void> {
   // v1.2.0-dev2：终端窗口标题（OSC 0；此前标题一直是 cmd 的打开路径，用户点名对齐 Claude）。
   // 标题=品牌 · 工作区目录名；非 TTY 不写（管道输出保持干净）。
@@ -600,7 +672,7 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
         const now = Date.now();
         if (lastEscAt !== 0 && now - lastEscAt <= 650) {
           lastEscAt = 0;
-          void handle('/rewind');
+          void handle('/rewind').catch(onHandleError);
           return;
         }
         lastEscAt = now;
@@ -638,7 +710,7 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
           rlAny.line = ''; // 绕过 rl line 事件须自清缓冲，下个 drawPrompt 才是净框
           rlAny.cursor = 0;
           resetSlashMenu();
-          void handle(`/${chosen.name}`);
+          void handle(`/${chosen.name}`).catch(onHandleError);
         }
         return;
       }
@@ -833,6 +905,45 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
   const queue: Array<{ text: string; meta?: ChannelMeta }> = [];
   let interruptArmed = false; // 空闲态第一次 Ctrl+C 只提示，第二次才退出
 
+  // T421（B3）：任务续跑循环对会话的占用，与 busy 分立。循环在跑（含轮间空隙）时输入同样排队；
+  // 自身 Run 的收尾只清 busy，不动它。会话被占用 = busy || loopBusy
+  let loopBusy = false;
+  const occupied = (): boolean => busy || loopBusy;
+  const onHandleError = makeHandleFailure({
+    setBusy: (v) => { busy = v; },
+    isOccupied: occupied,
+    closeStreamText,
+    drawPrompt,
+    log: (l) => console.log(l),
+  });
+  taskLoop?.onActivity((a) => {
+    const was = loopBusy;
+    loopBusy = a !== undefined;
+    if (loopBusy === was) return;
+    if (loopBusy) {
+      // 循环接管会话：收掉提示符单元（同 handle 起手）；续跑的 Run 经事件流呈现
+      if (!busy) { closeStreamText(); eraseUnit(); }
+    } else if (!busy) {
+      // 循环退出：排队的输入接力；没有则重画提示符
+      closeStreamText();
+      if (queue.length > 0) void drainOne().catch(onHandleError);
+      else drawPrompt();
+    }
+  });
+
+  /** 队列排水一条（后续条目由该次 handle 的尾部接力）；T-304：排水的聊天条目在它自己的 turn 结束后走回信出口 */
+  async function drainOne(): Promise<void> {
+    const next = queue.shift();
+    if (next === undefined) {
+      if (!occupied()) drawPrompt();
+      return;
+    }
+    const drained = await handle(next.text, next.meta !== undefined ? channelRunOpts(next.meta) : undefined);
+    if (next.meta?.chat === true && drained.trim() !== '' && drained.trim() !== CHAT_SKIP_MARK) {
+      await replySink?.(drained, next.meta);
+    }
+  }
+
   // T-305 完成唤醒（§26.2）：三态投递——空闲立即跑、任务中排队、菜单挂起静默入队。
   // 唤醒提示词经 handle() 走正常 run（进 transcript 可追溯）；「立即跑」先 eraseUnit 再打印，
   // 与 SIGINT 空闲分支同一打印纪律（handle 的 eraseUnit 是 no-op，末尾自会 drawPrompt）。
@@ -852,7 +963,7 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
       '',
       '这是后台任务结束的自动唤醒，不是用户输入。请根据以上输出继续处理：有需要跟进的事项直接做，不必先向用户确认。',
     ].join('\n');
-    if (busy) {
+    if (occupied()) {
       closeStreamText();
       console.log(dim(`${notice}，当前任务结束后自动处理`));
       queue.push({ text: prompt });
@@ -862,7 +973,7 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
       closeStreamText();
       eraseUnit();
       console.log(dim(`${notice}，自动唤醒处理`));
-      void handle(prompt);
+      void handle(prompt).catch(onHandleError);
     }
   });
 
@@ -1125,17 +1236,10 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
         busy = false;
       }
     }
-    if (!busy && queue.length > 0) {
+    if (!occupied() && queue.length > 0) {
       // T-305：队列排水（用户排队输入+后台任务唤醒+渠道消息，先到先处理）；递归尾部自会再查队列/重画。
-      // T-304：排水的聊天条目在它自己的 turn 结束后走回信出口
-      const next = queue.shift();
-      if (next !== undefined) {
-        const drained = await handle(next.text, next.meta !== undefined ? channelRunOpts(next.meta) : undefined);
-        if (next.meta?.chat === true && drained.trim() !== '' && drained.trim() !== CHAT_SKIP_MARK) {
-          await replySink?.(drained, next.meta);
-        }
-      }
-    } else if (!busy) {
+      await drainOne();
+    } else if (!occupied()) {
       drawPrompt();
     }
     return turnText;
@@ -1145,7 +1249,7 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
   // 菜单重绘期静默入队。聊天 turn 的回信由 replySink 出口代发（index 装配 wechat_reply）。——
   let replySink: ((text: string, meta: ChannelMeta) => Promise<void> | void) | null = null;
   async function channelSubmit(prompt: string, meta: ChannelMeta): Promise<string> {
-    if (busy || (askGate !== undefined && askGate.isActive())) {
+    if (occupied() || (askGate !== undefined && askGate.isActive())) {
       queue.push({ text: prompt, meta });
       console.log(dim(`✉ 微信（${meta.senderId}）已排队，当前任务结束后处理`));
       return '(已排队)';
@@ -1173,23 +1277,24 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
     // 权限确认挂起时，输入只用于回答确认（模态）；其余照常（排队/命令）
     if (askGate !== undefined && askGate.handleLine(line)) return;
     if (line === '') return; // 空输入提交=无操作：不擦单元不重画（v1.4.0-dev5 防空框残影累积）
-    if (busy) {
+    if (occupied()) {
       if (line !== '') {
         queue.push({ text: line }); // T-305：数组队列（原单槽 pending 会被后到的唤醒/输入顶掉）
         console.log('(已排队，当前任务结束后执行)');
       }
       return;
     }
-    void handle(line);
+    void handle(line).catch(onHandleError);
   });
 
   rl.on('SIGINT', async () => {
-    if (busy) {
-      if (askGate !== undefined && askGate.isActive()) {
+    if (busy || loopBusy) {
+      if (busy && askGate !== undefined && askGate.isActive()) {
         askGate.forceDeny();
         console.log('\n(挂起的权限确认已按拒绝处理)');
       }
-      agent.interrupt();
+      if (busy) agent.interrupt();
+      if (loopBusy) taskLoop?.requestCancel(); // 空隙期没有 Run，靠它停循环
       console.log('(中断请求已发出，任务即将终止…)');
     } else if (interruptArmed) {
       await exitRepl();
@@ -1203,6 +1308,7 @@ let lastEscAt = 0; // Esc Esc 双击窗口（§13 尾账）：0=未蓄势
 
   printBanner(registry, skills, version, modeLabel, sessionLabel);
   drawPrompt();
+  onReady?.(); // T421（B3）：提示符已就绪——装配层在此触发任务恢复（续接的 Run 经事件流呈现，占用经 taskLoop 通知）
 
   // v1.4.0-dev7（T-304 冒烟暴露的存量 bug）：本函数此前装配完即返回，主流程「stdin EOF
   // 兜底」的 endSession 在启动瞬间就跑，把刚起好的 MCP server 全部杀掉（交互模式下 MCP
```

## 5. 用例

B3 相关 8 个测试文件共 120 条用例（名称由脚本提取）。

### `tests/brainTask.test.ts`（18 条）

- T48：task.create 受理 → 清单 running=true → 循环期间 run 被拒 → interrupt 停循环 → running=false
- T61：Run → 空隙 → 下一个 Run：busyRunId 随 Run 登记与清空，taskLoop 全程保留，会话清单一直 running
- T62：宿主自己的 Run（模型 task.begin 收养任务、轮次耗尽）→ 自动续跑：宿主的 Run 登记与循环登记互不干扰，会话清单中间不回空闲
- T61b：空隙期的 interrupt 路由——旧 Run 的 requestId 已不在册，按 sessionId 或不带 id 才能停循环
- T-del：续跑中（含空隙）拒绝 delete_session；停掉之后可删
- 两个会话各有在途 Run：占用拦新输入与新任务；不带 id 报数量；requestId 只停那一个；sessionId 停指定的
- task.cancel：没有活动任务时幂等；续跑空隙里取消会停循环
- task.abandon：续跑中拒绝；Task 不属于本会话拒绝；未打开的会话拒绝；空闲时放弃成功
- task.status：未打开的会话只回 loaded:false；打开后有清单、占用与 boot 报告
- task.continue：已有 Task 上接着做一步（新 Run，entry=continue）
- 同一 requestId 重复提交：在途时被拒（不建第二个 Task）；结束后返回 duplicate
- 受理前的失败原样回传：Task 不存在、待核验未带确认、会话被占用
- T50c：因 Run 而物化 → boot 恢复只降级不续接；之后同一实例 open_session 也不再续接（单飞）
- T50d：经 open_session 物化 → boot 恢复完成已授权的启动（续接那个 runId 一次，不重复预约）
- T50e：open_session 之后续接的 Run 还在途时发新输入 → 按「已有活跃 run」拒绝，不与续接撞车
- T50f：续接的 Run 在途时 interrupt → 停掉它，Task 落在待核验（手动续跑须确认风险），不会自动再续
- shutdown 先结清挂起的权限确认：等授权的任务 Run 不会把关停拖到收敛截止时间
- shutdown 会先停掉在途的宿主 Run：以 run.failed 收尾、终态入册；有界等待，不等模型那几秒

### `tests/replBoot.test.ts`（2 条）

- REPL --resume：打印 boot 报告 → 续接的 Run 逐行呈现 → 收尾 → /exit 退出 0；盘上状态闭环
- -p --resume：提示词就是接管——boot 恢复只降级不续接，且先于本次 Run 落定

### `tests/replTask.test.ts`（6 条）

- run.completed：终态可靠保存（或未带该字段——旧事件）不出声；未可靠保存必须有警告
- task.resumed：自动续跑带次数与额度；手动续跑不带；启动续接标明来源
- task.checkpoint / task.completed / task.recovery
- task.paused：已知原因译成人话，未知原因原样显示
- 异常：打印一行、复位占用、收掉流式段；会话空闲才重画提示符
- 非 Error 的异常值按字符串打印

### `tests/rpcAppTask.test.ts`（2 条）

- task.* 经 stdio 往返：校验器 → handler → brain → result / error
- 两个会话都在运行：run 被拒的回执同时经 ev 广播；session.interrupt 不带 id 报数量、按 sessionId / requestId 只停指定会话、成功当场回执

### `tests/rpcHost.test.ts`（13 条）

- isMethod 白名单
- session.run：prompt 必填、requestId 必填、model 可选
- profile.save：provider 枚举、baseUrl http(s)、草稿 key 允许空
- permission.decide：decision 枚举
- T421 B3 task.* 白名单与必填项（Electron Main 转发白名单共用这一份 schema）
- T421 B3 session.interrupt：requestId / sessionId 都可选（都不带 = 全部被占用的会话）
- ready/exited 控制帧与通知信封
- 请求往返：result / handler 异常 → error / 未知方法
- 参数校验在传输层生效（双端复验的 Runtime 端）
- UI→Runtime 通知（rpc.cancel best-effort）
- 非法 JSON 行跳过，后续请求正常（协议在垃圾后存活）
- 超长帧 discard 态：丢整行不断连、缓冲恒定、计数
- 异步 handler：await 后响应顺序不串

### `tests/taskBoot.test.ts`（47 条）

- T8a / T18 / T17a：Runtime 重启、OS 未重启（启动标识相同），无工具活动 → 续接同一个 runId 一次（不重复 prepared、不重复计额度）
- T8d：预约时的额度快照缺失 → 无法证明授权有效，不续接（fail-closed）
- T8e：预约之前额度就已用完 → 不允许恢复
- T8f：快照与当前额度对不上（预约之后额度另有变动）→ 无法证明，不续接
- T8a-末额度：这次续接用掉的是最后一个额度，崩溃后仍须能续接
- T8b：有工具活动、无终态 → verify-required；不执行、不伪造终态
- T17：OS 重启过（hostBootId 不一致）的已预约授权 → 不续接，降级
- T17b：当前的 OS 启动标识读不到 → fail-closed，不续接
- T17c：预约当时就读不到启动标识（prepared 里是空串）→ 比不上，不续接
- 有 complete 意图 → 经提交门 completed；回填重放不产生第二条记录
- 无 complete 意图 → Run completed 不等于 Task completed
- 终态是轮次耗尽 → 回填出新 checkpoint，但跨进程不自动续跑
- T52：三个已预约授权 → 只续接最新的一个，另两个降级且各发一条事件
- T52b：降级部分写失败 → 本次不续接；下次 boot 重试：不重复降级、不丢授权、只续接一次
- T52c：最新的候选三关没过、较旧的合格 → 回退续接最新的那个合格者；不合格的与更旧的一律降级
- T52d：降级时重新读取发现授权已被失效 → 不改状态，也不发 lapsed 事件
- T58：已预约（较旧）与未预约（较新）并存 → 续接已预约的，未预约的降级
- T50：因 Run 物化的会话（execute=false）→ 只降级不续接
- T50b：首次因 Run 物化已把授权降级，之后同一实例即便允许执行也没有可续接的
- T46b：boot 执行面不碰他会话的 Task
- T56：未预约 checkpoint 报 manual-only；同时存在的孤儿 prepared 被闭合
- T63：孤儿清剿时终态写不成 → 不算已清剿；下次 boot 幂等完成，且只完成一次
- 并发两次调用共用同一个 Promise，只续接一次
- T63b：孤儿候选的 Task 档已损坏（quarantine）且 F3 在册 → 不伪造 aborted 终态，转待核验
- T52e：失效写入前 checkpoint 被替换（A→B）→ 不改新授权、不发 lapsed，winner 照常续接
- T14b：恢复消息被 60 条记录推出尾部后，同 resumeId 仍不重复入列（幂等不依赖窗口）
- T-ev：finalizeRun 持久化失败 → 不发成功类事件，只发 finalize-failed；恢复后重收尾正常提交
- T-lease-1：手动续跑 S2 写失败 → 回滚登记 + 清租约，会话可继续启动
- T-lease-2：自动续跑 S2 写失败 → 清租约 + auto-resume-failed，会话可继续启动
- T-lease-3：boot 续接 S2 写失败 → resume-failed + 清租约，同一 Orchestrator 可继续接受任务
- T52f：空隙期授权已被替换 → 取消不误发 task.paused、不改新授权
- T-p21：checkpoint 缺 transcriptCursor → 档被隔离；后续正常 Task 仍得到报告
- T-lease-1b：手动续跑 S2 写失败且回滚保存也失败 → 原始错误可追踪、租约释放、盘上不伪装已回滚（fail-closed）
- T-lease-4：Run 启动即失败且失败处置的 task.json 写入失败 → 原始错误、租约释放；盘上保持处置前事实，boot 回填收敛
- T-lease-5：Run 执行过工具后失败且失败处置写入失败 → 盘上不声称已核验；boot 按 F3 判待核验，租约释放
- T-lease-6：失败处置两步都抛错（终态追加异常 + task.json 写入失败）→ 原始错误、租约释放、盘上保持处置前事实；boot 按既有续接规则收敛
- T-lease-6b：终态追加抛错但 task.json 可写 → 仍落到 fail-closed 落点（待核验），不因抛错跳过 task.json 处置
- T-lease-7：prepared 追加抛错 → 按「未确认」处理：撤销登记、释放租约、错误可追踪
- T-lease-7b：prepared 未落盘且撤销登记也写不进 → 不声称已撤销、租约释放、意图记录留在盘上（真值）
- T-lease-8：prepared 未落盘、且 Task 档此刻不可读 → 无从撤销：如实返回「未落盘」，不声称已撤销
- T-lease-9（真实文件系统故障）：prepared 行已写入、state.json 刷新失败 → S3a 按 persisted 放行，Run 正常启动，不留孤儿
- T-lease-10：prepared 行其实已写入、但 S3a 报 unknown → 撤销登记后留下孤儿 prepared；下次 boot 清剿补 aborted 终态、不执行
- T-lease-11：手动续跑的 prepared 没落盘 → 撤销后与续跑之前逐字段相同（原授权换回、runs 条目移除），不留指向已撤销登记的 startedRunId
- T-lease-11b：手动续跑的 prepared 行已写入但报 unknown → 原授权照样换回；那条 prepared 成孤儿，由 boot 清剿闭合
- T-lease-12：待核验的 Task 手动续跑、prepared 没落盘 → 撤销后与续跑之前逐字段相同：待核验标记还在、不留这次的确认，不会重新变成可自动续跑
- T-lease-12b：S2 写失败的撤销走同一条路：同样与续跑之前逐字段相同
- T-lease-13：额度已用尽的 Task（manual-only）手动续跑、prepared 没落盘 → 撤销后仍是 manual-only

### `tests/taskHardening.test.ts`（20 条）

- T57a：同 runId 同内容幂等，矛盾内容不覆盖
- T57b：重新装载（新进程）后索引仍在，不会重复追加
- T57c：finishRun 的终态走同一入口——盘上已有时再次追加不产生第二条
- T57d：终态冲突时 RunOutcome 报告未持久化（提交门不放行），既有 terminal 不被覆盖
- T57e：产品代码里只有 session/jsonl.ts 写 terminal run_record
- T57f：入口是同步方法——查索引与追加之间没有 await，并发调用不会交错
- T59a：外部 Run 做任何实际工作之前失效已落盘；之后 boot 不再续接旧授权
- T59b：失效写盘失败 → 外部 Run 不启动（不带「以为已失效」的状态开跑）
- T59c：屏障失败 → Run 不继续：无 run.started、无消息入列、并发锁已释放
- T59d：Orchestrator 自己的租约 Run 被屏障识别为自己人，不会被当作外部 Run 取消
- 超过绝对截止时间即停止写入并返回，留待 boot 收敛；迟到的真实终态照常落盘
- 同一 requestId 重复提交不创建第二个 Run；首次请求在途时重复提交返回当前状态
- T-race-1：关停落在屏障等待期间（外部 Run 正在等授权失效落盘）→ 开跑前复核拦住，Run 不启动
- T-race-2：interrupt 落在屏障等待期间 → 取消不被开跑时的复位抹掉，Run 不启动；也不影响之后的 Run
- T-race-3：空闲时的 interrupt 只是上一轮的残留，不影响下一次 Run 正常执行
- T-race-4：屏障返回的复核函数在紧邻开跑之前被调用——等待屏障期间（含等待结束后的微任务间隙）失效的条件能拦住启动
- T-fin-1：终态追加返回 unknown → 执行结果照常上报、终态事件照发、并发锁已释放
- T-fin-2：终态追加直接抛错 → 捕获为「未落盘」并带原因，Run 不以异常收场
- T-fin-3（真实文件系统故障）：transcript 行已写入、state.json 刷新失败 → 终态按已持久化上报，收尾链不断
- T-fin-4：终态没落上时提交门不放行（complete 意图不提交、Task 不 completed），收尾链照常走完

### `tests/taskHost.test.ts`（12 条）

- T-host-a：activeTaskId 与 listTasks 快照只认本会话可读的 Task；cancel / abandon 之后释放
- T-host-b：归属校验——同目录的另一个会话看不到、也放弃不了本会话的 Task
- T-host-c：abandonTask 的两段式核验门照旧——续跑中拒绝、待核验拒绝、停掉之后可放弃
- T-host-1：租约 Run 收尾 → 循环接管 → 续跑 Run → 结束：占用序列里「不占用」只出现在最后
- T-host-2：外部 Run 收尾触发循环接管：Run 结束的同一同步段里会话已被占用保持，循环接管后进入续跑 Run，中间没有「不占用」
- T-host-3：autoResume 关着、或会话里没有 Task：外部 Run 收尾不产生占用
- T-host-5：boot 动作面落定之前到的外部 Run 在屏障入口即被拒（不留痕迹），续接照常完成；落定之后重试即可执行
- T-host-6：boot 动作面落定之前到的 task.create 在入口等到落定；续接的 Run 持有租约 → 拒绝，且不碰在途 Task 的归属
- T-host-7：run 路径（execute:false）：boot 动作面只降级不续接；落定前到的外部 Run 同样入口即拒，落定后照常执行
- T-host-8：租约还在身（任务 Run 刚结束、租约尚未清）时来的外部 Run 在屏障入口即被拒，不留任何执行痕迹
- T-host-8b：任务 Run 在途时来的外部 Run：Agent 的并发锁在屏障之前就拒了，同样不留痕迹
- T-host-9：外部 Run 收尾后循环进入空隙，此时又来一条外部输入：循环让位（不预约、不写恢复消息），这条输入正常执行

### 5.x 新增测试文件全文

#### `tests/brainTask.test.ts`（519 行）

```ts
// tests/brainTask.test.ts — T421 Commit B B3：任务面的宿主集成（brain）。
// 直连注入 BrainTransport（无 WS）；假 OpenAI 服务器；数据根与工作区都在 D 盘沙盒。
// 覆盖：T48（task.create 受理 → 占用 → run 被拒 → interrupt 停循环）、T61（Run → 空隙 → Run 的占用迁移）、
//       interrupt 路由、delete_session 拦截、task.cancel / abandon / status、requestId 幂等、受理前的失败、
//       会话物化时的 boot 恢复（T50c 因 Run 物化 / T50d 经 open_session 物化 / T50e 恢复途中的新输入）、
//       shutdown 先结清权限确认。
import { afterAll, beforeAll, describe, expect, test } from 'bun:test';
import { appendFileSync, mkdirSync, readFileSync, readdirSync, rmSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { DefaultServeBrain, type BrainTransport } from '../src/serve/brain';
import { workspaceDirFor } from '../src/serve/workspace';
import type { TaskRecoveryReport, TaskSnapshot } from '../src/task/orchestrator';
import { setHostBootIdForTest } from '../src/runtime/hostBootId';
import type { AgentEvent } from '../src/domain/events';

// 进入本文件之前的数据根（通常是全局测试沙盒）
const PREV_ZUBOL_HOME = process.env['ZUBOL_HOME'];

const TMP = join(import.meta.dir, '..', 'temporary file', 'zubol-test-braintask');
const HOME = join(TMP, 'home');
const WS = join(TMP, 'ws');
const CFG = join(HOME, '.zubol', 'config.json');
const PREV_CWD = process.cwd();

let fakePort = 0;
interface Step { content?: string; toolCall?: { name: string; args: string }; delayMs?: number }
let script: Step[] = [];

/** 一轮「模型要调 todo 工具」的应答；连续 maxTurns（30）轮 → Run 以 turns-exhausted 收尾（不落任何文件副作用） */
const todoTurn = (): Step => ({ toolCall: { name: 'todo', args: JSON.stringify({ todos: [{ content: '推进任务', status: 'in_progress' }] }) } });
const todoTurns = (n = 30): Step[] => Array.from({ length: n }, todoTurn);

beforeAll(() => {
  mkdirSync(join(HOME, '.zubol'), { recursive: true });
  mkdirSync(WS, { recursive: true });
  process.env['ZUBOL_HOME'] = HOME;
  process.env['ZUBOL_CONFIG'] = CFG;
  setHostBootIdForTest('boot-b-1'); // 轮次耗尽后的自动续跑只认「同一 OS 启动周期」；测试里固定成同一个
  const srv = Bun.serve({
    port: 0, hostname: '127.0.0.1',
    fetch: async () => {
      const s = script.shift() ?? { content: '(脚本耗尽)' };
      if (s.delayMs !== undefined) await Bun.sleep(s.delayMs);
      const message = s.toolCall !== undefined
        ? { role: 'assistant', content: null, tool_calls: [{ id: 'c1', type: 'function', function: { name: s.toolCall.name, arguments: s.toolCall.args } }] }
        : { role: 'assistant', content: s.content ?? '' };
      return Response.json({ choices: [{ message }], usage: { prompt_tokens: 1, completion_tokens: 1 } });
    },
  });
  fakePort = srv.port;
  writeFileSync(CFG, JSON.stringify({
    models: { fake: { provider: 'openai', baseUrl: `http://127.0.0.1:${srv.port}`, apiKey: 'k', model: 'fake-model' } },
    current: 'fake',
  }), 'utf8');
  process.chdir(WS);
});

afterAll(() => {
  process.chdir(PREV_CWD);
  // 还原数据根，不泄漏给后续用例文件（删除会让后面的文件回落到真实目录）
  if (PREV_ZUBOL_HOME === undefined) delete process.env['ZUBOL_HOME'];
  else process.env['ZUBOL_HOME'] = PREV_ZUBOL_HOME;
  delete process.env['ZUBOL_CONFIG'];
  setHostBootIdForTest(undefined);
  try { rmSync(TMP, { recursive: true, force: true }); } catch { /* 残留不阻塞 */ }
});

interface Rig {
  brain: DefaultServeBrain;
  frames: Array<{ m: string; p: any }>;
}
interface RigOpts { resumeDelayMs?: number; autoResume?: boolean; /** 模拟客户端对权限确认一律点「允许」 */ autoAllow?: boolean }

/** autoResume 缺省开（生产装配缺省关，宿主接线验证需要循环真的跑起来）；续跑延迟经工作区设置文件注入 */
async function rig(opts: RigOpts = {}): Promise<Rig> {
  mkdirSync(join(WS, '.zubol'), { recursive: true });
  writeFileSync(join(WS, '.zubol', 'settings.json'), JSON.stringify({ task: { resumeDelayMs: opts.resumeDelayMs ?? 0 } }), 'utf8');
  const frames: Rig['frames'] = [];
  let brain: DefaultServeBrain;
  const tx: BrainTransport = {
    broadcastEvent: (e: AgentEvent, sessionId?: string) => {
      frames.push({ m: 'ev', p: { event: e, sessionId } });
      if (opts.autoAllow === true && e.type === 'permission.request') {
        brain.onCommand({ type: 'permission_decision', requestId: e.requestId, decision: 'allow' } as never, { error: () => {}, ok: () => {}, history: () => {} });
      }
    },
    broadcastSessions: (rows) => frames.push({ m: 'sessions', p: rows }),
    clientCount: 1,
  };
  brain = new DefaultServeBrain({ cwd: WS, transport: tx, onNotice: () => {}, autoResume: opts.autoResume ?? true });
  await brain.start();
  return { brain, frames };
}

/** 用例体结束后一定关停 brain：失败的用例不把打开的会话留给下一个用例 */
async function withRig<T>(opts: RigOpts, body: (r: Rig) => Promise<T>): Promise<T> {
  const r = await rig(opts);
  try {
    return await body(r);
  } finally {
    await r.brain.shutdown();
  }
}

const until = async (pred: () => boolean, ms = 8000): Promise<void> => {
  const t0 = Date.now();
  for (;;) {
    if (pred()) return;
    if (Date.now() - t0 > ms) throw new Error('等待超时');
    await Bun.sleep(15);
  }
};
const eventsOf = (r: Rig, sid: string, type: string): AgentEvent[] => r.frames.filter((f) => f.m === 'ev' && f.p.sessionId === sid && f.p.event?.type === type).map((f) => f.p.event as AgentEvent);
/** 某会话在会话清单广播里的 (running, busyRunId) 变化序列（连续相同的合并） */
const sessionStates = (r: Rig, sid: string): Array<[boolean, string | undefined]> => {
  const out: Array<[boolean, string | undefined]> = [];
  for (const f of r.frames) {
    if (f.m !== 'sessions') continue;
    const row = (f.p as Array<{ id: string; running: boolean; busyRunId?: string }>).find((x) => x.id === sid);
    if (row === undefined) continue;
    const st: [boolean, string | undefined] = [row.running, row.busyRunId];
    const last = out[out.length - 1];
    if (last === undefined || last[0] !== st[0] || last[1] !== st[1]) out.push(st);
  }
  return out;
};
const inGap = (r: Rig, sid: string): boolean => sessionStates(r, sid).some(([running, id]) => running && id === undefined);
interface Status { running: boolean; loaded: boolean; activity?: { taskId: string; active: boolean; runId?: string; attempt: number; max: number }; tasks: TaskSnapshot[]; bootReports: TaskRecoveryReport[] }
const status = (r: Rig, sid: string): Status => r.brain.taskStatus({ sessionId: sid }) as Status;
/** 把 brain 的回调式应答变成可读的错误串 */
const replyOf = (): { reply: { error(m: string): void; ok(m: string): void; history(): void }; error(): string } => {
  let err = '';
  return {
    reply: { error: (m) => { err = err === '' ? m : `${err}\n${m}`; }, ok: () => {}, history: () => {} },
    error: () => err,
  };
};
/** 发一条命令，等到谓词成立或回执报错为止，返回错误串（空串 = 没有报错）。brain.onCommand 不返回 Promise */
const never = (): boolean => false;
const send = async (r: Rig, cmd: Record<string, unknown>, done: () => boolean): Promise<string> => {
  const rep = replyOf();
  r.brain.onCommand(cmd as never, rep.reply);
  for (let i = 0; i < 400 && !done() && rep.error() === ''; i++) await Bun.sleep(15);
  return rep.error();
};
const idle = (r: Rig, sid: string, taskCount: number): boolean => {
  const st = status(r, sid);
  return !st.running && st.tasks.length === taskCount && st.tasks.every((t) => t.runs.every((x) => x.status !== 'prepared'));
};
const lastIsIdle = (r: Rig, sid: string): boolean => {
  const seq = sessionStates(r, sid);
  return seq.length > 0 && seq[seq.length - 1]![0] === false;
};

describe('T48：任务面宿主集成主链', () => {
  test('T48：task.create 受理 → 清单 running=true → 循环期间 run 被拒 → interrupt 停循环 → running=false', () => withRig({ resumeDelayMs: 900 }, async (r) => {
    const sid = 's-t48';
    script = [...todoTurns(), { content: '不该被请求：循环已被 interrupt 停掉' }];
    const res = await r.brain.taskCreate({ prompt: '长任务', requestId: 't48-create', sessionId: sid }) as { accepted: boolean; taskId: string; sessionId: string };
    expect(res).toEqual({ accepted: true, sessionId: sid, taskId: res.taskId }); // 受理即返回，带 taskId
    // 「受理即返回」：回执到手时第一个 Run 还在跑（不是等它结束才回）
    expect(status(r, sid).activity).toMatchObject({ taskId: res.taskId, active: true, runId: 't48-create' });
    expect(eventsOf(r, sid, 'task.checkpoint')).toEqual([]);
    // 第一轮耗尽、循环进入空隙：会话被占用，但没有 Run 在执行
    await until(() => inGap(r, sid));
    const st = status(r, sid);
    expect(st.running).toBe(true);
    expect(st.activity).toEqual({ taskId: res.taskId, active: true, attempt: 0, max: 3 }); // 空隙期 active、无 runId、不借用任何 ID
    // 循环期间新输入被拒
    const runErr = await send(r, { type: 'run', prompt: '插话', requestId: 't48-run', sessionId: sid }, never);
    expect(runErr).toContain('正在自动续跑');
    expect(script.length).toBe(1); // 被拒的输入没有请求模型
    // 第二个任务也进不来（同会话被占用）
    await expect(r.brain.taskCreate({ prompt: '另一个任务', requestId: 't48-create-2', sessionId: sid })).rejects.toThrow('先 interrupt');
    // interrupt（不带 id：唯一被占用的会话）→ 停循环 → 清单回到 running=false
    const intErr = await send(r, { type: 'interrupt' }, () => idle(r, sid, 1));
    expect(intErr).toBe('');
    expect(status(r, sid).activity).toBeUndefined();
    const task = status(r, sid).tasks[0]!;
    expect(task.status).toBe('paused');
    expect(task.lastCheckpoint?.resume.status).toBe('finished'); // 空隙期取消：未预约的授权被失效
    expect(task.budget.autoResumeCount).toBe(0); // 没有预约过：额度不动
    expect(r.frames.some((f) => f.m === 'ev' && f.p.event?.type === 'task.paused' && f.p.event.reason === 'auto-resume-cancelled')).toBe(true);
    expect(script.length).toBe(1); // 模型只收到第一轮的 30 次请求：续跑 Run 没有启动
  }), 20_000);
});

describe('T61：续跑 Run 与轮间空隙的占用迁移', () => {
  test('T61：Run → 空隙 → 下一个 Run：busyRunId 随 Run 登记与清空，taskLoop 全程保留，会话清单一直 running', () => withRig({ resumeDelayMs: 500 }, async (r) => {
    const sid = 's-t61';
    script = [...todoTurns(), { content: '续跑完成' }];
    await r.brain.taskCreate({ prompt: '长任务', requestId: 't61-create', sessionId: sid });
    await until(() => idle(r, sid, 1) && eventsOf(r, sid, 'task.resumed').length === 1 && lastIsIdle(r, sid));
    const task = status(r, sid).tasks[0]!;
    expect(task.runs.map((x) => [x.kind, x.status, x.termination])).toEqual([['initial', 'completed', 'turns-exhausted'], ['resume', 'completed', 'completed']]);
    const resumeRun = task.runs[1]!.runId;
    expect(resumeRun).not.toBe('t61-create');
    const seq = sessionStates(r, sid);
    expect(seq[seq.length - 1]).toEqual([false, undefined]); // 结束：空闲
    // 有 Run 在执行的区间恰好两段，按序：第一轮、续跑 Run（Run 的 id 是各自的，不借用）
    expect(seq.filter(([, id]) => id !== undefined)).toEqual([[true, 't61-create'], [true, resumeRun]]);
    // 轮间空隙：被占用但没有 Run
    expect(seq.some(([running, id]) => running && id === undefined)).toBe(true);
    // 从第一次被占用到最后一次释放之间，会话清单从未回到「空闲」
    let last = -1;
    seq.forEach(([running], i) => { if (running) last = i; });
    expect(seq.slice(seq.findIndex(([running]) => running), last + 1).every(([running]) => running)).toBe(true);
    const resumed = eventsOf(r, sid, 'task.resumed')[0] as { attempt?: number; max?: number; source?: string; runId: string };
    expect(resumed).toMatchObject({ attempt: 1, max: 3, source: 'loop', runId: resumeRun });
    expect(status(r, sid).activity).toBeUndefined();
  }), 20_000);

  test('T62：宿主自己的 Run（模型 task.begin 收养任务、轮次耗尽）→ 自动续跑：宿主的 Run 登记与循环登记互不干扰，会话清单中间不回空闲', () => withRig({ resumeDelayMs: 200, autoAllow: true }, async (r) => {
    const sid = 's-t62';
    // 第 1 轮声明长任务，其后 29 轮调 todo → 30 轮耗尽；续跑 Run 一句话完成
    script = [
      { toolCall: { name: 'task', args: JSON.stringify({ action: 'begin', goal: '模型自己声明的长任务' }) } },
      ...todoTurns(29),
      { content: '续跑完成' },
    ];
    expect(await send(r, { type: 'run', prompt: '开工', requestId: 't62-run', sessionId: sid }, () => status(r, sid).tasks[0]?.runs.length === 2 && lastIsIdle(r, sid))).toBe('');
    const task = status(r, sid).tasks[0]!;
    expect(task.goal).toBe('模型自己声明的长任务');
    expect(task.runs.map((x) => [x.runId, x.kind, x.termination])).toEqual([['t62-run', 'initial', 'turns-exhausted'], [expect.any(String), 'resume', 'completed']]);
    expect(task.runs[1]!.runId).not.toBe('t62-run');
    const seq = sessionStates(r, sid);
    expect(seq[seq.length - 1]).toEqual([false, undefined]);
    // 有 Run 在执行的区间恰好两段：宿主自己的 Run、续跑 Run；其间是轮间空隙，从未回到「空闲」
    expect(seq.filter(([, id]) => id !== undefined)).toEqual([[true, 't62-run'], [true, task.runs[1]!.runId]]);
    let last = -1;
    seq.forEach(([running], i) => { if (running) last = i; });
    expect(seq.slice(seq.findIndex(([running]) => running), last + 1).some(([running]) => !running)).toBe(false);
    expect(eventsOf(r, sid, 'task.resumed')[0]).toMatchObject({ attempt: 1, max: 3, source: 'loop' });
    expect(script.length).toBe(0);
  }), 20_000);

  test('T61b：空隙期的 interrupt 路由——旧 Run 的 requestId 已不在册，按 sessionId 或不带 id 才能停循环', () => withRig({ resumeDelayMs: 900 }, async (r) => {
    const sid = 's-t61b';
    script = [...todoTurns(), { content: '不该被请求' }];
    await r.brain.taskCreate({ prompt: '长任务', requestId: 't61b-create', sessionId: sid });
    await until(() => inGap(r, sid));
    expect(await send(r, { type: 'interrupt', requestId: 't61b-create' }, never)).toBe('没有运行中的 run：t61b-create'); // 空隙期没有 Run：不冒充有
    expect(await send(r, { type: 'interrupt', sessionId: 'not-a-session' }, never)).toBe('当前没有运行中的 run');
    expect(status(r, sid).running).toBe(true); // 前两次都没停掉循环
    expect(await send(r, { type: 'interrupt', sessionId: sid }, () => idle(r, sid, 1))).toBe('');
    expect(script.length).toBe(1);
  }), 20_000);

  test('T-del：续跑中（含空隙）拒绝 delete_session；停掉之后可删', () => withRig({ resumeDelayMs: 900 }, async (r) => {
    const sid = 's-del';
    script = [...todoTurns(), { content: '不该被请求' }];
    await r.brain.taskCreate({ prompt: '长任务', requestId: 'del-create', sessionId: sid });
    await until(() => inGap(r, sid));
    expect(await send(r, { type: 'delete_session', sessionId: sid }, never)).toContain('正在自动续跑');
    expect(r.brain.sessionCount).toBe(1);
    expect(await send(r, { type: 'interrupt', sessionId: sid }, () => idle(r, sid, 1))).toBe('');
    expect(await send(r, { type: 'delete_session', sessionId: sid }, () => r.brain.sessionCount === 0)).toBe('');
    expect(readdirSync(workspaceDirFor(WS)).some((f) => f.startsWith(`${sid}.`))).toBe(false); // 文件一并清掉
  }), 20_000);
});

describe('interrupt 路由：多个会话在运行', () => {
  test('两个会话各有在途 Run：占用拦新输入与新任务；不带 id 报数量；requestId 只停那一个；sessionId 停指定的', () => withRig({}, async (r) => {
    script = [{ content: '慢一', delayMs: 1500 }, { content: '慢二', delayMs: 1500 }, { content: '不该被请求' }];
    void send(r, { type: 'run', prompt: '一', requestId: 'multi-a', sessionId: 's-ma' }, () => status(r, 's-ma').running);
    await until(() => status(r, 's-ma').running);
    void send(r, { type: 'run', prompt: '二', requestId: 'multi-b', sessionId: 's-mb' }, () => status(r, 's-mb').running);
    await until(() => status(r, 's-mb').running);
    // 宿主自己的 Run 在途（会话里没有任务登记）：会话照样被占用，新输入与新任务都进不来
    expect(await send(r, { type: 'run', prompt: '再插一句', requestId: 'multi-a-2', sessionId: 's-ma' }, never)).toBe('会话 s-ma 已有活跃 run（multi-a），先 interrupt');
    await expect(r.brain.taskCreate({ prompt: '新任务', requestId: 'multi-task', sessionId: 's-mb' })).rejects.toThrow('会话 s-mb 已有活跃 run（multi-b），先 interrupt');
    expect(await send(r, { type: 'interrupt' }, never)).toBe('有 2 个会话在运行，interrupt 需要 requestId 或 sessionId');
    expect(await send(r, { type: 'interrupt', requestId: 'multi-a' }, () => lastIsIdle(r, 's-ma'))).toBe('');
    expect(status(r, 's-mb').running).toBe(true); // 另一个会话不受影响
    expect(await send(r, { type: 'interrupt', sessionId: 's-mb' }, () => lastIsIdle(r, 's-mb'))).toBe('');
    expect(script.length).toBe(1); // 被拒的输入没有请求模型
  }), 20_000);
});

describe('task.cancel / task.abandon / task.status / task.continue', () => {
  test('task.cancel：没有活动任务时幂等；续跑空隙里取消会停循环', () => withRig({ resumeDelayMs: 900 }, async (r) => {
    expect(await r.brain.taskCancel({ sessionId: 'not-open' })).toEqual({ ok: true, cancelled: false, reason: 'no-active-task', sessionId: 'not-open' });
    script = [{ content: '你好' }];
    void send(r, { type: 'run', prompt: 'hi', requestId: 'cancel-hi', sessionId: 's-cancel' }, () => eventsOf(r, 's-cancel', 'run.completed').length === 1);
    await until(() => eventsOf(r, 's-cancel', 'run.completed').length === 1 && lastIsIdle(r, 's-cancel'));
    expect(await r.brain.taskCancel({ sessionId: 's-cancel' })).toEqual({ ok: true, cancelled: false, reason: 'no-active-task', sessionId: 's-cancel' });
    const sid = 's-cancel2';
    script = [...todoTurns(), { content: '不该被请求' }];
    await r.brain.taskCreate({ prompt: '可取消的任务', requestId: 'cancel-create', sessionId: sid });
    await until(() => inGap(r, sid));
    expect(await r.brain.taskCancel({ sessionId: sid })).toEqual({ ok: true, cancelled: true, sessionId: sid });
    await until(() => idle(r, sid, 1));
    expect(status(r, sid).tasks[0]!.lastCheckpoint?.resume.status).toBe('finished');
    expect(script.length).toBe(1);
  }), 20_000);

  test('task.abandon：续跑中拒绝；Task 不属于本会话拒绝；未打开的会话拒绝；空闲时放弃成功', () => withRig({ resumeDelayMs: 900 }, async (r) => {
    const sid = 's-abandon';
    script = [...todoTurns(), { content: '不该被请求' }, { content: '另一个会话的话' }];
    const res = await r.brain.taskCreate({ prompt: '待放弃的任务', requestId: 'abandon-create', sessionId: sid }) as { taskId: string };
    await until(() => inGap(r, sid));
    await expect(r.brain.taskAbandon({ taskId: res.taskId, sessionId: sid })).rejects.toThrow('任务续跑中');
    await r.brain.taskCancel({ sessionId: sid });
    await until(() => idle(r, sid, 1));
    // 另开一个会话：从它那里放弃本会话的 Task → 归属校验拒绝
    void send(r, { type: 'run', prompt: '别的事', requestId: 'abandon-other', sessionId: 's-abandon-other' }, () => eventsOf(r, 's-abandon-other', 'run.completed').length === 1);
    await until(() => eventsOf(r, 's-abandon-other', 'run.completed').length === 1 && lastIsIdle(r, 's-abandon-other'));
    await expect(r.brain.taskAbandon({ taskId: res.taskId, sessionId: 's-abandon-other' })).rejects.toThrow('不属于当前会话或不可读');
    await expect(r.brain.taskAbandon({ taskId: res.taskId, sessionId: 'not-open' })).rejects.toThrow('先 open_session');
    expect(await r.brain.taskAbandon({ taskId: res.taskId, sessionId: sid })).toEqual({ ok: true, abandoned: true, taskId: res.taskId, sessionId: sid });
    expect(status(r, sid).tasks[0]).toMatchObject({ taskId: res.taskId, status: 'abandoned', active: false });
    expect(status(r, sid).tasks[0]!.runs[0]!.status).toBe('completed'); // abandon 不改写 Run 的执行事实
  }), 20_000);

  test('task.status：未打开的会话只回 loaded:false；打开后有清单、占用与 boot 报告', () => withRig({}, async (r) => {
    expect(r.brain.taskStatus({ sessionId: 'never-open' })).toMatchObject({ sessionId: 'never-open', loaded: false, running: false, tasks: [], bootReports: [] });
    expect(r.brain.taskStatus({})).toMatchObject({ sessionId: 'default', loaded: false });
    const sid = 's-status';
    script = [{ content: '好了' }];
    void send(r, { type: 'run', prompt: '在吗', requestId: 'status-run', sessionId: sid }, () => eventsOf(r, sid, 'run.completed').length === 1);
    await until(() => eventsOf(r, sid, 'run.completed').length === 1 && lastIsIdle(r, sid));
    expect(status(r, sid)).toMatchObject({ loaded: true, running: false, tasks: [], bootReports: [] });
    expect(status(r, sid).activity).toBeUndefined();
    // open_session 对磁盘上已有的会话：同一实例只物化一次，boot 报告保持原样
    expect(await send(r, { type: 'open_session', sessionId: sid }, () => status(r, sid).loaded)).toBe('');
    expect(status(r, sid).bootReports).toEqual([]);
  }), 20_000);

  test('task.continue：已有 Task 上接着做一步（新 Run，entry=continue）', () => withRig({}, async (r) => {
    const sid = 's-continue';
    script = [{ content: '第一步' }, { content: '第二步' }, { content: '不该被请求' }];
    const first = await r.brain.taskCreate({ prompt: '分两步的事', requestId: 'continue-create', sessionId: sid }) as { taskId: string };
    await until(() => idle(r, sid, 1) && lastIsIdle(r, sid));
    const second = await r.brain.taskContinue({ taskId: first.taskId, prompt: '做第二步', requestId: 'continue-2', sessionId: sid }) as { accepted: boolean; taskId: string };
    expect(second).toMatchObject({ accepted: true, taskId: first.taskId });
    await until(() => idle(r, sid, 1) && status(r, sid).tasks[0]!.runs.length === 2 && lastIsIdle(r, sid));
    expect(status(r, sid).tasks[0]!.runs.map((x) => [x.kind, x.entry, x.status])).toEqual([['initial', 'start', 'completed'], ['initial', 'continue', 'completed']]);
    expect(script.length).toBe(1);
  }), 20_000);
});

describe('requestId 幂等与受理前的失败', () => {
  test('同一 requestId 重复提交：在途时被拒（不建第二个 Task）；结束后返回 duplicate', () => withRig({}, async (r) => {
    const sid = 's-dup';
    script = [{ content: '第一次就做完了', delayMs: 400 }, { content: '不该被请求' }];
    const first = await r.brain.taskCreate({ prompt: '只做一次', requestId: 'dup-1', sessionId: sid }) as { taskId: string };
    // 在途时同 id 再来：会话被占用，不建第二个 Task
    await expect(r.brain.taskCreate({ prompt: '只做一次', requestId: 'dup-1', sessionId: sid })).rejects.toThrow('先 interrupt');
    await until(() => idle(r, sid, 1) && lastIsIdle(r, sid));
    // 结束后同 id 再来：幂等命中，返回既有 Task 并标 duplicate，不再消耗模型
    const again = await r.brain.taskCreate({ prompt: '只做一次', requestId: 'dup-1', sessionId: sid });
    expect(again).toMatchObject({ accepted: true, duplicate: true, taskId: first.taskId });
    expect(status(r, sid).tasks.length).toBe(1);
    expect(script.length).toBe(1);
  }), 20_000);

  test('受理前的失败原样回传：Task 不存在、待核验未带确认、会话被占用', () => withRig({ autoResume: false }, async (r) => {
    const sid = 's-ack';
    // 第一轮连续 30 轮调 todo → turns-exhausted 收尾并留下 checkpoint（自动续跑关着，循环不接管）
    script = [{ ...todoTurn(), delayMs: 300 }, ...todoTurns(29), { content: '确认风险后继续' }, { content: '不该被请求' }];
    const first = await r.brain.taskCreate({ prompt: '会待核验的任务', requestId: 'ack-create', sessionId: sid }) as { taskId: string };
    // 第一个 Run 在途：本会话的其它任务启动一律被拒
    await expect(r.brain.taskContinue({ taskId: 'no-such-task', prompt: '继续', sessionId: sid })).rejects.toThrow('先 interrupt');
    await expect(r.brain.taskResume({ taskId: first.taskId, sessionId: sid })).rejects.toThrow('先 interrupt');
    await until(() => idle(r, sid, 1) && lastIsIdle(r, sid));
    await expect(r.brain.taskResume({ taskId: 'no-such-task', sessionId: sid })).rejects.toThrow('Task 档不可用');
    await expect(r.brain.taskContinue({ taskId: 'no-such-task', prompt: '继续', sessionId: sid })).rejects.toThrow('Task 档不可用');
    // 把 Task 标成待核验：不带 acknowledgeRisk 的续跑被拒，带了就受理
    const path = join(workspaceDirFor(WS), `${first.taskId}.task.json`);
    const t = JSON.parse(readFileSync(path, 'utf8')) as { recoveryState?: string };
    t.recoveryState = 'verify-required';
    writeFileSync(path, JSON.stringify(t, null, 2), 'utf8');
    await expect(r.brain.taskResume({ taskId: first.taskId, sessionId: sid })).rejects.toThrow('acknowledgeRisk');
    const acked = await r.brain.taskResume({ taskId: first.taskId, sessionId: sid, acknowledgeRisk: true, requestId: 'ack-resume' }) as { accepted: boolean; taskId: string };
    expect(acked).toMatchObject({ accepted: true, taskId: first.taskId });
    await until(() => idle(r, sid, 1) && status(r, sid).tasks[0]!.runs.length === 2 && lastIsIdle(r, sid));
    expect(status(r, sid).tasks[0]!.runs[1]).toMatchObject({ runId: 'ack-resume', kind: 'resume', status: 'completed' });
    expect(status(r, sid).tasks[0]!.recoveryState).toBeUndefined(); // 确认后待核验解除
  }), 20_000);
});

describe('会话物化时的 boot 恢复（T50c 因 Run 物化 / T50d 经 open_session 物化 / T50e 恢复途中的新输入）', () => {
  /** 在会话 sid 的磁盘状态上造「S3 之后崩溃」：该会话有一个 Task，授权已预约、transcript 有 prepared、无终态。
   *  调用前该会话必须没有在跑的实例（上一个 brain 已 shutdown）。 */
  const plantCrashAfterS3 = async (sid: string, runId: string): Promise<string> => {
    let taskId = '';
    await withRig({ autoResume: false }, async (r) => {
      script = [...todoTurns(), { content: '不该被请求' }];
      const res = await r.brain.taskCreate({ prompt: '会崩溃在续跑途中的任务', requestId: `plant-${sid}`, sessionId: sid }) as { taskId: string };
      await until(() => idle(r, sid, 1));
      taskId = res.taskId;
    });
    // 上面的关停会把未预约的授权失效——下面把盘上状态改回「已预约、prepared 在册、尚未开跑」
    const dir = workspaceDirFor(WS);
    const path = join(dir, `${taskId}.task.json`);
    const t = JSON.parse(readFileSync(path, 'utf8')) as { budget: { autoResumeCount: number }; runs: unknown[]; lastCheckpoint: { resume: { resumeId: string; status: string } } };
    t.lastCheckpoint.resume.status = 'starting';
    (t.lastCheckpoint.resume as { startedRunId?: string; quotaBefore?: number }).startedRunId = runId;
    (t.lastCheckpoint.resume as { quotaBefore?: number }).quotaBefore = t.budget.autoResumeCount;
    t.budget.autoResumeCount += 1;
    t.runs.push({ runId, kind: 'resume', entry: 'resume', startedAt: Date.now(), status: 'prepared' });
    writeFileSync(path, JSON.stringify(t, null, 2) + '\n', 'utf8');
    const trPath = join(dir, `${sid}.jsonl`);
    const lastSeq = Math.max(...readFileSync(trPath, 'utf8').split('\n').filter((l) => l.trim() !== '').map((l) => (JSON.parse(l) as { seq: number }).seq));
    appendFileSync(trPath, `${JSON.stringify({
      seq: lastSeq + 1, ts: Date.now(), kind: 'run_record',
      payload: { phase: 'prepared', runId, resumeId: t.lastCheckpoint.resume.resumeId, hostBootId: 'boot-b-1', createdAt: Date.now() },
    })}\n`, 'utf8');
    return taskId;
  };

  test('T50c：因 Run 而物化 → boot 恢复只降级不续接；之后同一实例 open_session 也不再续接（单飞）', async () => {
    const sid = 's-t50c';
    const taskId = await plantCrashAfterS3(sid, 'rs-t50c');
    await withRig({}, async (r) => { // autoResume 开着：证明不是开关挡的，是物化路径决定的
      script = [{ content: '用户插话' }, { content: '不该被请求' }];
      expect(await send(r, { type: 'run', prompt: '插话', requestId: 't50c-run', sessionId: sid }, () => eventsOf(r, sid, 'run.completed').length === 1 && lastIsIdle(r, sid))).toBe('');
      const st = status(r, sid);
      expect(st.bootReports.map((x) => [x.taskId, x.action])).toEqual([[taskId, 'may-start']]); // 报告确实是可续接的
      expect(st.tasks[0]!.lastCheckpoint?.resume.status).toBe('finished'); // 但因 Run 物化：授权被降级，没有续接
      expect(eventsOf(r, sid, 'task.resumed')).toEqual([]);
      // 同一实例再 open_session：恢复动作面只执行一次，不会此刻才续接
      expect(await send(r, { type: 'open_session', sessionId: sid }, () => status(r, sid).loaded)).toBe('');
      await Bun.sleep(200);
      expect(eventsOf(r, sid, 'task.resumed')).toEqual([]);
      expect(script.length).toBe(1);
      expect(status(r, sid).bootReports.length).toBe(1);
    });
  }, 20_000);

  test('T50d：经 open_session 物化 → boot 恢复完成已授权的启动（续接那个 runId 一次，不重复预约）', async () => {
    const sid = 's-t50d';
    const taskId = await plantCrashAfterS3(sid, 'rs-t50d');
    await withRig({}, async (r) => {
      script = [{ content: '续上并完成' }, { content: '不该被请求' }];
      expect(await send(r, { type: 'open_session', sessionId: sid }, () => status(r, sid).loaded)).toBe('');
      await until(() => idle(r, sid, 1) && status(r, sid).tasks[0]?.runs.length === 2 && lastIsIdle(r, sid));
      const task = status(r, sid).tasks[0]!;
      expect(task.taskId).toBe(taskId);
      expect(task.runs.find((x) => x.runId === 'rs-t50d')).toMatchObject({ kind: 'resume', status: 'completed' });
      expect(task.budget.autoResumeCount).toBe(1); // 预约时已计入，续接不再 +1
      const resumed = eventsOf(r, sid, 'task.resumed')[0] as { source?: string; runId: string; attempt?: number; max?: number };
      expect(resumed).toMatchObject({ source: 'boot', runId: 'rs-t50d', attempt: 1, max: 3 });
      expect(eventsOf(r, sid, 'run.completed')).toHaveLength(1);
    });
  }, 20_000);

  test('T50e：open_session 之后续接的 Run 还在途时发新输入 → 按「已有活跃 run」拒绝，不与续接撞车', async () => {
    const sid = 's-t50e';
    await plantCrashAfterS3(sid, 'rs-t50e');
    await withRig({}, async (r) => {
      script = [{ content: '续上，慢慢说', delayMs: 600 }, { content: '不该被请求' }];
      expect(await send(r, { type: 'open_session', sessionId: sid }, () => status(r, sid).loaded)).toBe('');
      const t0 = Date.now();
      const err = await send(r, { type: 'run', prompt: '插话', requestId: 't50e-run', sessionId: sid }, never);
      expect(err).toContain('已有活跃 run（rs-t50e');
      expect(err).toContain('先 interrupt');
      expect(Date.now() - t0).toBeLessThan(450); // 等 boot 动作面落定即回（毫秒级），不是等一个定时兜底
      await until(() => idle(r, sid, 1) && lastIsIdle(r, sid));
      expect(eventsOf(r, sid, 'task.resumed')).toHaveLength(1);
      expect(eventsOf(r, sid, 'run.completed')).toHaveLength(1); // 只有续接的这一个 Run
      expect(status(r, sid).tasks[0]!.runs.map((x) => x.runId)).toEqual([expect.any(String), 'rs-t50e']);
      expect(script.length).toBe(1); // 被拒的输入没有请求模型
    });
  }, 20_000);

  test('T50f：续接的 Run 在途时 interrupt → 停掉它，Task 落在待核验（手动续跑须确认风险），不会自动再续', async () => {
    const sid = 's-t50f';
    await plantCrashAfterS3(sid, 'rs-t50f');
    await withRig({}, async (r) => {
      script = [{ content: '续上，更慢', delayMs: 1500 }, { content: '不该被请求' }];
      expect(await send(r, { type: 'open_session', sessionId: sid }, () => status(r, sid).loaded)).toBe('');
      await until(() => status(r, sid).running && status(r, sid).activity?.runId === 'rs-t50f');
      expect(await send(r, { type: 'interrupt', sessionId: sid }, () => lastIsIdle(r, sid))).toBe('');
      await Bun.sleep(150); // 给「循环是否接管」的判定留出时间：被打断的 Run 不会触发自动续跑
      const task = status(r, sid).tasks[0]!;
      expect(task.status).toBe('paused');
      expect(task.recoveryState).toBe('verify-required'); // 被打断的 Run 副作用可能做到一半：待核验
      expect(task.lastCheckpoint).toMatchObject({ runId: 'rs-t50f', termination: 'user-cancel', resume: { status: 'prepared' } });
      expect(task.lastCheckpoint?.resume.startedRunId).toBeUndefined(); // 新授权未预约：不会被自动执行
      expect(task.budget.autoResumeCount).toBe(1);
      expect(status(r, sid).running).toBe(false);
      expect(script.length).toBe(1);
    });
  }, 20_000);
});

describe('关停', () => {
  test('shutdown 先结清挂起的权限确认：等授权的任务 Run 不会把关停拖到收敛截止时间', () => withRig({}, async (r) => {
    const sid = 's-ask';
    script = [{ toolCall: { name: 'bash', args: JSON.stringify({ command: 'del probe-ask.txt' }) } }, { content: '被拒后收尾' }, { content: '不该被请求' }];
    // 任务 Run 持有租约：beginShutdown 会中断它并等它回卷，而它卡在权限确认上——确认不结清就回不了
    await r.brain.taskCreate({ prompt: '删个文件', requestId: 'ask-1', sessionId: sid });
    await until(() => eventsOf(r, sid, 'permission.request').length === 1);
    const t0 = Date.now();
    await r.brain.shutdown();
    const elapsed = Date.now() - t0;
    expect(elapsed).toBeLessThan(2000); // 缺省收敛预算 3000ms：不先结清确认，beginShutdown 会等到截止时间
    expect(r.frames.some((f) => f.m === 'ev' && f.p.sessionId === sid && f.p.event?.type === 'permission.result' && f.p.event.decision === 'deny')).toBe(true);
  }), 15_000);

  test('shutdown 会先停掉在途的宿主 Run：以 run.failed 收尾、终态入册；有界等待，不等模型那几秒', () => withRig({}, async (r) => {
    const sid = 's-shutdown-run';
    script = [{ content: '慢', delayMs: 4000 }, { content: '不该被请求' }];
    void send(r, { type: 'run', prompt: '慢一点', requestId: 'shutdown-run', sessionId: sid }, () => status(r, sid).running);
    await until(() => status(r, sid).running);
    const t0 = Date.now();
    await r.brain.shutdown();
    expect(Date.now() - t0).toBeLessThan(3000); // 不等模型那 4 秒
    expect(eventsOf(r, sid, 'run.failed')).toHaveLength(1);
    expect(eventsOf(r, sid, 'run.completed')).toEqual([]);
    expect(r.brain.sessionCount).toBe(0);
    // 终态入册：不是被进程退出截断的那种「没有终态」
    const records = readFileSync(join(workspaceDirFor(WS), `${sid}.jsonl`), 'utf8').split('\n')
      .filter((l) => l.includes('"run_record"'))
      .map((l) => (JSON.parse(l) as { payload: { phase: string; runId: string; termination?: string } }).payload);
    expect(records.filter((x) => x.runId === 'shutdown-run' && x.phase === 'terminal').map((x) => x.termination)).toEqual(['user-cancel']);
  }), 15_000);
});
```

#### `tests/replBoot.test.ts`（205 行）

```ts
// tests/replBoot.test.ts — T421 Commit B B3：REPL 与 -p 的启动恢复端到端（真子进程，数据根与配置都在 D 盘沙盒）。
// 两个入口对「上一进程在 S3c 之后终止」的同一份盘上状态各走各的物化路径（设计 v3 D8）：
//   · REPL --resume 是非 Run 路径：打印 boot 报告 → 续接已授权的启动 → 经事件流逐行呈现 → 收尾 → /exit 退出 0。
//   · -p 的提示词是接管：boot 恢复只降级不续接，且恢复动作面先于本次 Run 落定。
// hostBootId 必须用真实值：子进程现算，测试注入口对另一个进程无效——本文件不调用 setHostBootIdForTest。
import { afterAll, beforeAll, describe, expect, test } from 'bun:test';
import { mkdirSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { Agent } from '../src/agent/loop';
import { DefaultToolExecutor } from '../src/runtime/toolExecutor';
import { hostBootId } from '../src/runtime/hostBootId';
import { JsonlSession } from '../src/session/jsonl';
import { TaskOrchestrator } from '../src/task/orchestrator';
import { TaskStore } from '../src/task/store';
import type { TaskState } from '../src/task/task';
import type { Provider, ChatRequest, ChatResponse } from '../src/providers/types';
import { bashTool } from '../src/tools/bash';

// 进入本文件之前的数据根（通常是全局测试沙盒）
const PREV_ZUBOL_HOME = process.env['ZUBOL_HOME'];

const TMP = join(import.meta.dir, '..', 'temporary file', 'zubol-test-replboot');
const HOME = join(TMP, 'home');
const WS = join(TMP, 'ws');
const CFG = join(HOME, '.zubol', 'config.json');
const INDEX = join(import.meta.dir, '..', 'src', 'index.ts');
const MODEL_TEXT = '续上了，这一步做完';

class Scripted implements Provider {
  name = 'scripted';
  constructor(private steps: (req: ChatRequest) => ChatResponse | Promise<ChatResponse>) {}
  async chat(req: ChatRequest): Promise<ChatResponse> { return this.steps(req); }
}

/** 真实的 OS 启动标识（模块装载时读一次：test.skipIf 在声明那一刻就要它的值）。Windows 经 CIM 读取，读不到是空串 */
const boot = hostBootId();
let server: ReturnType<typeof Bun.serve> | undefined;
let modelCalls = 0;

beforeAll(() => {
  mkdirSync(join(HOME, '.zubol'), { recursive: true });
  mkdirSync(WS, { recursive: true });
  process.env['ZUBOL_HOME'] = HOME;
  server = Bun.serve({
    port: 0, hostname: '127.0.0.1',
    fetch: async () => {
      modelCalls += 1;
      return Response.json({ choices: [{ message: { role: 'assistant', content: MODEL_TEXT } }], usage: { prompt_tokens: 1, completion_tokens: 1 } });
    },
  });
  writeFileSync(CFG, JSON.stringify({
    models: { fake: { provider: 'openai', baseUrl: `http://127.0.0.1:${server.port}`, apiKey: 'k', model: 'fake-model' } },
    current: 'fake',
  }), 'utf8');
});

afterAll(() => {
  server?.stop(true);
  if (PREV_ZUBOL_HOME === undefined) delete process.env['ZUBOL_HOME'];
  else process.env['ZUBOL_HOME'] = PREV_ZUBOL_HOME;
  try { rmSync(TMP, { recursive: true, force: true }); } catch { /* 残留不阻塞 */ }
});

/** 在会话 sid 的盘上状态里留一份「已预约、prepared 在册、尚未开跑」的授权（runId） */
const plantReservedLaunch = async (sid: string, runId: string): Promise<{ taskId: string; dir: string }> => {
  const session = JsonlSession.create(WS, undefined, sid);
  const orch = new TaskOrchestrator({ session, autoResume: false, onEvent: () => {} });
  const agent = new Agent({
    provider: new Scripted(() => ({ text: '', toolCalls: [{ id: 'c1', name: 'bash', arguments: JSON.stringify({ command: 'echo ok' }) }] })),
    executor: new DefaultToolExecutor({ tools: [bashTool] }),
    session, system: 'sys', maxTurns: 1,
    onEvent: (e) => orch.observe(e),
  });
  orch.bindAgent(agent);
  const taskId = (await orch.startTask('会崩溃在续跑途中的任务', { requestId: `${sid}-seed` })).taskId;
  const store = new TaskStore(session.sessionDir);
  const loaded = store.load(taskId, session.id);
  if (loaded === null || loaded.kind !== 'ok') throw new Error('Task 档不可用');
  const t = loaded.state;
  const cp = t.lastCheckpoint!;
  // 模拟「S2 恢复消息已写、S3 预约已落盘、S4 还没开始时进程终止」
  const message = `${cp.resumeContext}\n续跑额度：第 ${t.budget.autoResumeCount + 1} / ${t.budget.maxAutoResumes} 次（用尽后需用户手动续跑）`;
  session.append('message', { role: 'user', content: message, origin: 'task-resume', resumeId: cp.resume.resumeId }); // S2
  session.appendChecked('run_record', { phase: 'prepared', runId, resumeId: cp.resume.resumeId, hostBootId: boot, createdAt: Date.now() }); // S3a
  cp.resume.status = 'starting'; // S3c
  cp.resume.startedRunId = runId;
  t.budget.autoResumeCount += 1;
  cp.resume.quotaBefore = t.budget.autoResumeCount - 1;
  t.runs.push({ runId, kind: 'resume', startedAt: Date.now(), status: 'prepared' });
  store.save(t);
  return { taskId, dir: session.sessionDir };
};

const childEnv = (): Record<string, string | undefined> => ({ ...process.env, ZUBOL_HOME: HOME, ZUBOL_CONFIG: CFG });

const loadTask = (dir: string, taskId: string, sid: string): TaskState => {
  const l = new TaskStore(dir).load(taskId, sid);
  if (l === null || l.kind !== 'ok') throw new Error('Task 档不可读');
  return l.state;
};

/** transcript 里某 runId 的生命周期记录 */
const ofRun = (dir: string, sid: string, runId: string): { prepared: number; terminals: string[] } => {
  const recs: Array<{ phase: string; runId: string; termination?: string }> = [];
  for (const l of readFileSync(join(dir, `${sid}.jsonl`), 'utf8').split('\n')) {
    if (!l.includes('"run_record"')) continue;
    try {
      recs.push((JSON.parse(l) as { payload: { phase: string; runId: string; termination?: string } }).payload);
    } catch { /* 坏行 */ }
  }
  const mine = recs.filter((x) => x.runId === runId);
  return { prepared: mine.filter((x) => x.phase === 'prepared').length, terminals: mine.filter((x) => x.phase === 'terminal').map((x) => x.termination ?? '') };
};

describe('启动恢复端到端（真子进程）', () => {
  test.skipIf(boot === '')('REPL --resume：打印 boot 报告 → 续接的 Run 逐行呈现 → 收尾 → /exit 退出 0；盘上状态闭环', async () => {
    const sid = 'replboot';
    const runId = 'rs-replboot';
    const { taskId, dir } = await plantReservedLaunch(sid, runId);
    modelCalls = 0;
    const proc = Bun.spawn({
      cmd: [process.execPath, INDEX, '--resume', sid],
      cwd: WS,
      env: childEnv(),
      stdin: 'pipe', stdout: 'pipe', stderr: 'pipe',
      windowsHide: true,
    });
    const lines: string[] = [];
    let err = '';
    const dec = new TextDecoder();
    let out = '';
    void (async () => {
      for await (const chunk of proc.stdout) {
        out += dec.decode(chunk);
        let i: number;
        while ((i = out.indexOf('\n')) >= 0) {
          lines.push(out.slice(0, i));
          out = out.slice(i + 1);
        }
      }
    })();
    void (async () => {
      for await (const chunk of proc.stderr) err = (err + dec.decode(chunk)).slice(-3000);
    })();
    const waitLine = async (pred: (l: string) => boolean, ms: number): Promise<string> => {
      const t0 = Date.now();
      for (;;) {
        const hit = lines.find(pred);
        if (hit !== undefined) return hit;
        if (Date.now() - t0 > ms || proc.exitCode !== null) {
          throw new Error(`等待输出超时（exitCode=${proc.exitCode}）；已输出：\n${lines.join('\n').slice(-1500)}\nstderr：${err.slice(-800)}`);
        }
        await Bun.sleep(25);
      }
    };
    try {
      // 启动：boot 恢复报告打印在横幅之后
      const report = await waitLine((l) => l.includes(`↻ 任务恢复 ${taskId} → may-start`), 40_000);
      // 续接的 Run 经事件流呈现：续跑行 → 模型正文 → 收尾（Run 自然完成但任务未声明完成 → 暂停）
      const resumed = await waitLine((l) => l.includes('↻ 任务续跑 第 1/3 次（启动续接）'), 20_000);
      const text = await waitLine((l) => l.includes(MODEL_TEXT), 20_000);
      const paused = await waitLine((l) => l.includes('· 任务暂停：这一轮执行完成，任务尚未声明完成'), 20_000);
      expect(lines.indexOf(report)).toBeLessThan(lines.indexOf(resumed));
      expect(lines.indexOf(resumed)).toBeLessThan(lines.indexOf(text));
      expect(lines.indexOf(text)).toBeLessThan(lines.indexOf(paused));
      expect(modelCalls).toBe(1); // 只有续接的这一个 Run 请求了模型
      proc.stdin.write('/exit\n');
    } finally {
      const killer = setTimeout(() => { try { proc.kill(); } catch { /* 已退出 */ } }, 12_000);
      const code = await proc.exited;
      clearTimeout(killer);
      expect(code).toBe(0);
    }
    // 盘上闭环：续接的 Run 已完成、授权已结束、额度没有被重复计
    const t = loadTask(dir, taskId, sid);
    expect(t.runs.find((x) => x.runId === runId)).toMatchObject({ status: 'completed' });
    expect(t.lastCheckpoint!.resume.status).toBe('finished');
    expect(t.budget.autoResumeCount).toBe(1);
    expect(ofRun(dir, sid, runId)).toEqual({ prepared: 1, terminals: ['completed'] }); // 续接同一个 runId：没有第二条 prepared
  }, 120_000);

  test.skipIf(boot === '')('-p --resume：提示词就是接管——boot 恢复只降级不续接，且先于本次 Run 落定', async () => {
    const sid = 'replprint';
    const runId = 'rs-replprint';
    const { taskId, dir } = await plantReservedLaunch(sid, runId);
    modelCalls = 0;
    const proc = Bun.spawn({
      cmd: [process.execPath, INDEX, '--resume', sid, '-p', '问一句'],
      cwd: WS,
      env: childEnv(),
      stdin: 'ignore', stdout: 'pipe', stderr: 'pipe',
      windowsHide: true,
    });
    const [out, errText] = await Promise.all([proc.stdout.text(), proc.stderr.text()]);
    const code = await proc.exited;
    expect(code).toBe(0);
    expect(out.trim()).toBe(MODEL_TEXT); // stdout 只留本次 Run 的结果
    expect(modelCalls).toBe(1); // 只有提示词这一个 Run 请求了模型：盘上那份授权没有被执行
    const t = loadTask(dir, taskId, sid);
    expect(t.lastCheckpoint!.resume.status).toBe('finished'); // 授权降级：之后任何一次 boot 都不会再执行它
    expect(ofRun(dir, sid, runId)).toEqual({ prepared: 1, terminals: [] }); // 没有执行，也就没有终态
    expect(t.budget.autoResumeCount).toBe(1);
    expect(errText).not.toContain('任务恢复失败');
  }, 120_000);
});
```

#### `tests/replTask.test.ts`（93 行）

```ts
// tests/replTask.test.ts — T421 Commit B B3：REPL 的任务事件打印、终态未保存提示、handle 的异步异常出口。
// 非 TTY 下配色函数原样返回文本，断言不依赖 ANSI 码。
import { describe, expect, test } from 'bun:test';
import { makeHandleFailure, printEvent } from '../src/ui/repl';
import type { AgentEvent } from '../src/domain/events';

/** 捕获 fn 期间的 console.log 行 */
const capture = (fn: () => void): string[] => {
  const lines: string[] = [];
  const orig = console.log;
  console.log = (...a: unknown[]) => { lines.push(a.map((x) => String(x)).join(' ')); };
  try {
    fn();
  } finally {
    console.log = orig;
  }
  return lines;
};
const printed = (e: AgentEvent): string[] => capture(() => printEvent(e));

describe('REPL：Run 完成提示带持久化状态（P2-2）', () => {
  test('run.completed：终态可靠保存（或未带该字段——旧事件）不出声；未可靠保存必须有警告', () => {
    expect(printed({ type: 'run.completed', runId: 'r1', turns: 2 })).toEqual([]);
    expect(printed({ type: 'run.completed', runId: 'r1', turns: 2, terminalPersisted: true })).toEqual([]);
    const warn = printed({ type: 'run.completed', runId: 'r1', turns: 2, terminalPersisted: false });
    expect(warn).toHaveLength(1);
    expect(warn[0]).toContain('终态记录未能可靠保存');
    expect(warn[0]).toContain('不会计入任务完成');
  });
});

describe('REPL：任务事件各一行', () => {
  test('task.resumed：自动续跑带次数与额度；手动续跑不带；启动续接标明来源', () => {
    expect(printed({ type: 'task.resumed', taskId: 't1', runId: 'r2', authorization: 'automatic', attempt: 1, max: 3, source: 'loop' }))
      .toEqual(['↻ 任务续跑 第 1/3 次（自动续跑）']);
    expect(printed({ type: 'task.resumed', taskId: 't1', runId: 'r3', authorization: 'user-approved' }))
      .toEqual(['↻ 任务续跑（手动续跑）']);
    expect(printed({ type: 'task.resumed', taskId: 't1', runId: 'rs1', authorization: 'automatic', attempt: 1, max: 3, source: 'boot' }))
      .toEqual(['↻ 任务续跑 第 1/3 次（启动续接）']);
  });

  test('task.checkpoint / task.completed / task.recovery', () => {
    expect(printed({ type: 'task.checkpoint', taskId: 't1', termination: 'turns-exhausted' }))
      .toEqual(['· 已保存任务检查点（上一轮：turns-exhausted）']);
    expect(printed({ type: 'task.completed', taskId: 't1' })).toEqual(['✓ 任务完成']);
    expect(printed({ type: 'task.recovery', taskId: 't1', action: 'lapsed', detail: 'user-run' }))
      .toEqual(['· 任务恢复 t1 → lapsed：user-run']);
    expect(printed({ type: 'task.recovery', taskId: '', action: 'orphan-cleared', detail: 'x' }))
      .toEqual(['· 任务恢复 会话 → orphan-cleared：x']);
  });

  test('task.paused：已知原因译成人话，未知原因原样显示', () => {
    const line = (reason: string): string => printed({ type: 'task.paused', taskId: 't1', reason })[0] ?? '';
    expect(line('run-completed-without-complete-intent')).toContain('任务尚未声明完成');
    expect(line('auto-resume-exhausted')).toContain('需要手动续跑');
    expect(line('auto-resume-cancelled')).toContain('已取消自动续跑');
    expect(line('auto-resume-failed')).toContain('不会自动重试');
    expect(line('runtime-shutdown')).toContain('运行时关停');
    expect(line('some-new-reason')).toBe('· 任务暂停：some-new-reason');
  });
});

describe('REPL：handle 的异步异常出口', () => {
  const deps = (occupied: boolean) => {
    const calls: string[] = [];
    return {
      calls,
      d: {
        setBusy: (b: boolean) => { calls.push(`busy=${b}`); },
        isOccupied: () => occupied,
        closeStreamText: () => { calls.push('close'); },
        drawPrompt: () => { calls.push('prompt'); },
        log: (l: string) => { calls.push(`log:${l}`); },
      },
    };
  };

  test('异常：打印一行、复位占用、收掉流式段；会话空闲才重画提示符', () => {
    const a = deps(false);
    makeHandleFailure(a.d)(new Error('磁盘已满'));
    expect(a.calls).toEqual(['busy=false', 'close', 'log:✗ 磁盘已满', 'prompt']);
    // 任务续跑循环还占着会话：不重画提示符（输入继续排队）
    const b = deps(true);
    makeHandleFailure(b.d)(new Error('x'));
    expect(b.calls).toEqual(['busy=false', 'close', 'log:✗ x']);
  });

  test('非 Error 的异常值按字符串打印', () => {
    const a = deps(false);
    makeHandleFailure(a.d)('plain');
    expect(a.calls).toContain('log:✗ plain');
  });
});
```

#### `tests/rpcAppTask.test.ts`（193 行）

```ts
// tests/rpcAppTask.test.ts — T421 Commit B B3：`zubol app` stdio JSON-RPC 的任务面端到端。
// 真子进程跑 src/index.ts app（数据根与配置都在 D 盘沙盒）：校验器（传输层）→ rpcApp handler → brain → result / error 形状；ev 信封。
import { afterAll, beforeAll, describe, expect, test } from 'bun:test';
import { mkdirSync, rmSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';

// 进入本文件之前的数据根（通常是全局测试沙盒）
const PREV_ZUBOL_HOME = process.env['ZUBOL_HOME'];

const TMP = join(import.meta.dir, '..', 'temporary file', 'zubol-test-rpcapptask');
const HOME = join(TMP, 'home');
const WS = join(TMP, 'ws');
const CFG = join(HOME, '.zubol', 'config.json');
const INDEX = join(import.meta.dir, '..', 'src', 'index.ts');

interface Step { content: string; delayMs?: number }
let script: Step[] = [];
let server: ReturnType<typeof Bun.serve> | undefined;

beforeAll(() => {
  mkdirSync(join(HOME, '.zubol'), { recursive: true });
  mkdirSync(WS, { recursive: true });
  server = Bun.serve({
    port: 0, hostname: '127.0.0.1',
    fetch: async () => {
      const s = script.shift() ?? { content: '(脚本耗尽)' };
      if (s.delayMs !== undefined) await Bun.sleep(s.delayMs);
      return Response.json({ choices: [{ message: { role: 'assistant', content: s.content } }], usage: { prompt_tokens: 1, completion_tokens: 1 } });
    },
  });
  writeFileSync(CFG, JSON.stringify({
    models: { fake: { provider: 'openai', baseUrl: `http://127.0.0.1:${server.port}`, apiKey: 'k', model: 'fake-model' } },
    current: 'fake',
  }), 'utf8');
});

afterAll(() => {
  server?.stop(true);
  if (PREV_ZUBOL_HOME === undefined) delete process.env['ZUBOL_HOME'];
  else process.env['ZUBOL_HOME'] = PREV_ZUBOL_HOME;
  try { rmSync(TMP, { recursive: true, force: true }); } catch { /* 残留不阻塞 */ }
});

interface Frame { [k: string]: any; type?: string; id?: number; method?: string; result?: any; error?: { code?: number; message?: string }; params?: any }
interface App {
  frames: Frame[];
  send(o: unknown): void;
  wait(pred: (f: Frame) => boolean, ms?: number): Promise<Frame>;
  /** 发请求并等同 id 的应答帧 */
  call(id: number, method: string, params?: unknown): Promise<Frame>;
  stderr(): string;
  close(): Promise<void>;
}

const launch = (): App => {
  const proc = Bun.spawn({
    cmd: [process.execPath, INDEX, 'app'],
    cwd: WS,
    env: { ...process.env, ZUBOL_HOME: HOME, ZUBOL_CONFIG: CFG },
    stdin: 'pipe', stdout: 'pipe', stderr: 'pipe',
    windowsHide: true,
  });
  const frames: Frame[] = [];
  let out = '';
  let err = '';
  const dec = new TextDecoder();
  void (async () => {
    for await (const chunk of proc.stdout) {
      out += dec.decode(chunk);
      let i: number;
      while ((i = out.indexOf('\n')) >= 0) {
        const line = out.slice(0, i);
        out = out.slice(i + 1);
        if (line.trim() === '') continue;
        try { frames.push(JSON.parse(line)); } catch { /* stdout 上出现非协议行：忽略（断言靠帧） */ }
      }
    }
  })();
  void (async () => {
    for await (const chunk of proc.stderr) err = (err + dec.decode(chunk)).slice(-4000);
  })();
  const wait = async (pred: (f: Frame) => boolean, ms = 8000): Promise<Frame> => {
    const t0 = Date.now();
    for (;;) {
      const hit = frames.find(pred);
      if (hit !== undefined) return hit;
      if (Date.now() - t0 > ms) throw new Error(`等待协议帧超时；已收到：${frames.map((f) => f.type ?? f.method ?? `id:${f.id}`).join(',').slice(0, 400)}\nstderr：${err.slice(-600)}`);
      await Bun.sleep(20);
    }
  };
  return {
    frames,
    send: (o) => { proc.stdin.write(`${JSON.stringify(o)}\n`); },
    wait,
    call: async (id, method, params) => {
      proc.stdin.write(`${JSON.stringify({ jsonrpc: '2.0', id, method, params: params ?? {} })}\n`);
      return wait((f) => f.id === id, 15_000);
    },
    stderr: () => err,
    close: async () => {
      if (proc.exitCode !== null) return;
      const timer = setTimeout(() => { try { proc.kill(); } catch { /* 已退出 */ } }, 8000);
      try {
        proc.stdin.end(); // EOF = 优雅关停
        await wait((f) => f.type === 'exited', 8000);
        await proc.exited;
      } finally {
        clearTimeout(timer);
      }
    },
  };
};

const isEvent = (sid: string, type: string) => (f: Frame): boolean => f.method === 'ev' && f.params?.sessionId === sid && f.params?.event?.type === type;

describe('zubol app：任务面 RPC 端到端', () => {
  test('task.* 经 stdio 往返：校验器 → handler → brain → result / error', async () => {
    const app = launch();
    try {
      const ready = await app.wait((f) => f.type === 'ready', 30_000);
      expect(ready.protocolVersion).toBe(1);
      // 参数校验在传输层生效（Runtime 端复验）
      const bad = await app.call(1, 'task.create', { requestId: 'no-prompt' });
      expect(bad.error?.code).toBe(-32602);
      expect(bad.error?.message).toContain('prompt');
      const sid = 'rpc-task';
      expect((await app.call(2, 'task.status', { sessionId: sid })).result)
        .toEqual({ sessionId: sid, loaded: false, running: false, tasks: [], bootReports: [] });
      // create：受理即返回（带 taskId）；执行与终态走 ev
      script = [{ content: '做完了' }, { content: '继续完成' }];
      const created = await app.call(3, 'task.create', { prompt: '长任务', requestId: 'rpc-create', sessionId: sid });
      expect(created.result).toMatchObject({ accepted: true, sessionId: sid });
      const taskId = created.result.taskId as string;
      await app.wait(isEvent(sid, 'task.paused'), 8000);
      const st1 = (await app.call(4, 'task.status', { sessionId: sid })).result;
      expect(st1.loaded).toBe(true);
      expect(st1.tasks).toHaveLength(1);
      expect(st1.tasks[0]).toMatchObject({ taskId, status: 'paused', runs: [{ runId: 'rpc-create', status: 'completed' }] });
      // 受理前的失败 → RPC error（原样带原因）
      const missing = await app.call(5, 'task.resume', { taskId: 'no-such-task', sessionId: sid });
      expect(missing.error?.message).toContain('Task 档不可用');
      // continue：在同一个 Task 上再走一步
      const cont = await app.call(6, 'task.continue', { taskId, prompt: '继续', requestId: 'rpc-continue', sessionId: sid });
      expect(cont.result).toMatchObject({ accepted: true, taskId });
      await app.wait((f) => app.frames.filter(isEvent(sid, 'task.paused')).length >= 2, 8000);
      // cancel：这个 Task 还是会话的活动 Task → 取消它并释放；之后再 cancel 才是「没有活动任务」的幂等回执
      expect((await app.call(7, 'task.cancel', { sessionId: sid })).result)
        .toEqual({ ok: true, cancelled: true, sessionId: sid });
      expect((await app.call(8, 'task.cancel', { sessionId: sid })).result)
        .toEqual({ ok: true, cancelled: false, reason: 'no-active-task', sessionId: sid });
      // abandon：成功回执；缺 taskId 被校验器拦
      expect((await app.call(9, 'task.abandon', { taskId, sessionId: sid })).result)
        .toEqual({ ok: true, abandoned: true, taskId, sessionId: sid });
      expect((await app.call(10, 'task.abandon', { sessionId: sid })).error?.code).toBe(-32602);
      expect((await app.call(11, 'task.status', { sessionId: sid })).result.tasks[0]).toMatchObject({ status: 'abandoned', active: false });
    } finally {
      await app.close();
    }
    expect(app.frames.some((f) => f.type === 'exited')).toBe(true); // EOF → 优雅关停
  }, 90_000);

  test('两个会话都在运行：run 被拒的回执同时经 ev 广播；session.interrupt 不带 id 报数量、按 sessionId / requestId 只停指定会话、成功当场回执', async () => {
    const app = launch();
    try {
      await app.wait((f) => f.type === 'ready', 30_000);
      const s1 = 'rpc-busy';
      const s2 = 'rpc-busy-2';
      // 受理成功的 session.run 要到受理窗口（1.5s）到点才回执（既有行为）：两个 Run 得比「两个窗口 + 后续几步」活得久
      script = [{ content: '慢一', delayMs: 6000 }, { content: '慢二', delayMs: 6000 }, { content: '不该被请求' }];
      expect((await app.call(1, 'session.run', { prompt: '慢一', requestId: 'rpc-slow-1', sessionId: s1 })).result).toMatchObject({ accepted: true, sessionId: s1 });
      expect((await app.call(2, 'session.run', { prompt: '慢二', requestId: 'rpc-slow-2', sessionId: s2 })).result).toMatchObject({ accepted: true, sessionId: s2 });
      // 会话忙：同会话再来一条 → 受理窗口内回 RPC error，原因同时经 ev 让 UI 看得见
      const rejected = await app.call(3, 'session.run', { prompt: '插话', requestId: 'rpc-intrude', sessionId: s1 });
      expect(rejected.error?.message).toContain('先 interrupt');
      await app.wait((f) => isEvent(s1, 'error')(f) && String(f.params.event.text).includes('先 interrupt'), 4000);
      // 两个会话都在运行：不带 id 不猜目标
      expect((await app.call(4, 'session.interrupt', {})).error?.message).toBe('有 2 个会话在运行，interrupt 需要 requestId 或 sessionId');
      // 按 sessionId 只停这一个；成功当场回执（不等到超时）
      const stopped = await app.call(5, 'session.interrupt', { sessionId: s1 });
      expect(stopped.result).toMatchObject({ ok: true });
      await app.wait(isEvent(s1, 'run.failed'), 4000); // 被中断的 Run 以 run.failed 收尾
      expect(app.frames.some(isEvent(s2, 'run.failed'))).toBe(false); // 另一个会话不受影响
      // 按 requestId 停剩下的那个
      expect((await app.call(6, 'session.interrupt', { requestId: 'rpc-slow-2' })).result).toMatchObject({ ok: true });
      await app.wait(isEvent(s2, 'run.failed'), 4000);
      // 都停了：明确回执
      const again = await app.call(7, 'session.interrupt', {});
      expect(again.error?.message).toBe('当前没有运行中的 run');
    } finally {
      await app.close();
    }
  }, 90_000);
});
```

#### `tests/taskHost.test.ts`（351 行）

```ts
// tests/taskHost.test.ts — T421 Commit B B3：Orchestrator 面向宿主的三处，以及落码时查出的两处边界缺陷的定点用例。
// 1. 宿主面：activeTaskId / listTasks / abandonTask(taskId)（归属校验、两段式核验门）
// 2. 占用无空档：Run 结束 → 循环接管之间宿主看到的仍是「被占用」（租约路径与外部 Run 收尾路径）
// 3. 启动闸门：boot 动作面、上一个 Run 的收尾落定之前不受理新启动；租约在身时外部 Run 入口即拒
import { afterAll, beforeAll, describe, expect, test } from 'bun:test';
import { readFileSync, rmSync } from 'node:fs';
import { join } from 'node:path';
import { Agent } from '../src/agent/loop';
import { DefaultToolExecutor } from '../src/runtime/toolExecutor';
import { JsonlSession } from '../src/session/jsonl';
import { TaskOrchestrator, type TaskLoopActivity } from '../src/task/orchestrator';
import { TaskStore } from '../src/task/store';
import type { TaskState } from '../src/task/task';
import { setHostBootIdForTest } from '../src/runtime/hostBootId';
import type { Provider, ChatRequest, ChatResponse } from '../src/providers/types';
import { bashTool } from '../src/tools/bash';

// 沙盒落仓库的 temporary file/（已 gitignore）；每个用例独占一个工作区目录
const ROOT = join(import.meta.dir, '..', 'temporary file', 'zubol-test-taskhost');
// 数据根重定向到沙盒：会话目录=ZUBOL_HOME/projects/<工作区slug>，不落真实的 ~/.zubol
// 进进程前记下原值、收尾时还原：这是进程级变量，不还原会泄漏给后面不设它的用例文件
const PREV_ZUBOL_HOME = process.env['ZUBOL_HOME'];
process.env['ZUBOL_HOME'] = ROOT;

class Scripted implements Provider {
  name = 'scripted';
  constructor(private steps: (req: ChatRequest) => ChatResponse | Promise<ChatResponse>) {}
  async chat(req: ChatRequest): Promise<ChatResponse> { return this.steps(req); }
}
const bashCall = (n: number): ChatResponse => ({
  text: '', toolCalls: [{ id: `c${n}`, name: 'bash', arguments: JSON.stringify({ command: 'echo ok' }) }],
});
const text = (t: string): ChatResponse => ({ text: t, toolCalls: [] });

interface RigOpts {
  session?: JsonlSession; maxTurns?: number; autoResume?: boolean; maxAutoResumes?: number; resumeDelayMs?: number;
  /** 每个 Agent 事件的同步钩子：onEvent 在 Orchestrator 观察之前、afterObserve 在之后（同一条调用栈上） */
  onEvent?: (e: { type: string }) => void;
  afterObserve?: (e: { type: string }) => void;
}
interface Rig {
  ws: string; agent: Agent; orch: TaskOrchestrator; session: JsonlSession; store: TaskStore;
  events: Array<{ type: string; [k: string]: unknown }>;
  /** 占用通知序列（undefined = 不占用） */
  activities: Array<TaskLoopActivity | undefined>;
  task(taskId?: string): TaskState | undefined;
  runsStarted(): number;
}
let seq = 0;
const rig = (ws: string, steps: (req: ChatRequest) => ChatResponse | Promise<ChatResponse>, opts: RigOpts = {}): Rig => {
  seq += 1;
  const session = opts.session ?? JsonlSession.create(ws, undefined, `host-${process.pid}-${seq}`);
  const events: Array<{ type: string; [k: string]: unknown }> = [];
  const activities: Array<TaskLoopActivity | undefined> = [];
  const orch = new TaskOrchestrator({
    session,
    autoResume: opts.autoResume ?? true,
    taskSettings: { maxAutoResumes: opts.maxAutoResumes, resumeDelayMs: opts.resumeDelayMs },
    onEvent: (e) => { events.push(e as unknown as { type: string; [k: string]: unknown }); },
  });
  const agent = new Agent({
    provider: new Scripted(steps),
    executor: new DefaultToolExecutor({ tools: [bashTool] }),
    session, system: 'sys',
    onEvent: (e) => {
      events.push(e as unknown as { type: string; [k: string]: unknown });
      opts.onEvent?.(e as unknown as { type: string });
      orch.observe(e);
      opts.afterObserve?.(e as unknown as { type: string });
    },
    ...(opts.maxTurns !== undefined ? { maxTurns: opts.maxTurns } : {}),
  });
  orch.bindAgent(agent);
  orch.onActivity((a) => { activities.push(a); });
  const store = new TaskStore(session.sessionDir);
  const r: Rig = {
    ws, agent, orch, session, store, events, activities,
    task: (taskId) => {
      if (taskId !== undefined) {
        const l = store.load(taskId, session.id);
        return l !== null && l.kind === 'ok' && l.state.sessionId === session.id ? l.state : undefined;
      }
      for (const tid of store.listTaskIds()) {
        const t = r.task(tid);
        if (t !== undefined) return t;
      }
      return undefined;
    },
    runsStarted: () => events.filter((e) => e.type === 'run.started').length,
  };
  return r;
};
/** 等价于「新进程」：从磁盘重新装载同一会话，换一个 Orchestrator 与模型脚本 */
const reboot = (r: Rig, steps: (req: ChatRequest) => ChatResponse | Promise<ChatResponse>, opts: Omit<RigOpts, 'session'> = {}): Rig =>
  rig(r.ws, steps, { ...opts, session: JsonlSession.load(r.session.id, r.ws, { dir: r.session.sessionDir })! });

const ofRun = (session: JsonlSession, runId: string): { prepared: number; terminals: string[] } => {
  const recs: Array<{ phase: string; runId: string; termination?: string }> = [];
  for (const l of readFileSync(join(session.sessionDir, `${session.id}.jsonl`), 'utf8').split('\n')) {
    if (!l.includes('"run_record"')) continue;
    try {
      recs.push((JSON.parse(l) as { payload: { phase: string; runId: string; termination?: string } }).payload);
    } catch { /* 坏行 */ }
  }
  const mine = recs.filter((x) => x.runId === runId);
  return { prepared: mine.filter((x) => x.phase === 'prepared').length, terminals: mine.filter((x) => x.phase === 'terminal').map((x) => x.termination ?? '') };
};
const edit = (r: Rig, taskId: string, mutate: (t: TaskState) => void): void => {
  const l = r.store.load(taskId, r.session.id);
  if (l === null || l.kind !== 'ok') throw new Error(`Task 档不可用：${taskId}`);
  mutate(l.state);
  r.store.save(l.state);
};
/** 建一个「轮次耗尽 → paused + 未预约 checkpoint」的 Task（恒发工具调用、1 轮即耗尽；自动续跑关着） */
const seedReserved = async (ws: string): Promise<{ r: Rig; taskId: string }> => {
  let i = 0;
  const r = rig(ws, () => bashCall(++i), { maxTurns: 1, autoResume: false });
  const taskId = (await r.orch.startTask('长任务', { requestId: 'seed' })).taskId;
  // 模拟「S2 恢复消息已写、S3 预约已落盘、S4 还没开始时进程终止」
  const t = r.task(taskId)!;
  const cp = t.lastCheckpoint!;
  const message = `${cp.resumeContext}\n续跑额度：第 ${t.budget.autoResumeCount + 1} / ${t.budget.maxAutoResumes} 次（用尽后需用户手动续跑）`;
  r.session.append('message', { role: 'user', content: message, origin: 'task-resume', resumeId: cp.resume.resumeId }); // S2
  r.session.appendChecked('run_record', { phase: 'prepared', runId: 'rs-gate', resumeId: cp.resume.resumeId, hostBootId: 'boot-host-1', createdAt: Date.now() }); // S3a
  edit(r, taskId, (s) => { // S3c
    s.lastCheckpoint!.resume.status = 'starting';
    s.lastCheckpoint!.resume.startedRunId = 'rs-gate';
    s.budget.autoResumeCount += 1;
    s.lastCheckpoint!.resume.quotaBefore = s.budget.autoResumeCount - 1;
    s.runs.push({ runId: 'rs-gate', kind: 'resume', startedAt: Date.now(), status: 'prepared' });
  });
  return { r, taskId };
};
const waitFor = async (cond: () => boolean, ms = 3000): Promise<void> => {
  const t0 = Date.now();
  while (!cond()) {
    if (Date.now() - t0 > ms) throw new Error('waitFor 超时');
    await new Promise((r) => setTimeout(r, 5));
  }
};
/** 占用序列的形状：idle = 不占用；gap = 被占用但没有 Run；其余是 Run 的 id */
const shape = (r: Rig): string[] => r.activities.map((a) => (a === undefined ? 'idle' : a.runId ?? 'gap'));

beforeAll(() => { setHostBootIdForTest('boot-host-1'); });
afterAll(() => { setHostBootIdForTest(undefined); rmSync(ROOT, { recursive: true, force: true }); // 还原数据根，不泄漏给后续用例文件
  if (PREV_ZUBOL_HOME === undefined) delete process.env['ZUBOL_HOME'];
  else process.env['ZUBOL_HOME'] = PREV_ZUBOL_HOME; });

describe('宿主面：activeTaskId / listTasks / abandonTask(taskId)', () => {
  test('T-host-a：activeTaskId 与 listTasks 快照只认本会话可读的 Task；cancel / abandon 之后释放', async () => {
    const r = rig(join(ROOT, 'ha'), () => text('完成'), { maxTurns: 1, autoResume: false });
    expect(r.orch.activeTaskId).toBeUndefined();
    expect(r.orch.listTasks()).toEqual([]);
    const res = await r.orch.startTask('长任务', { requestId: 'ha-1' });
    expect(r.orch.activeTaskId).toBe(res.taskId);
    expect(r.orch.listTasks()).toEqual([{
      taskId: res.taskId, status: 'paused', goal: '长任务', createdAt: expect.any(Number), active: true,
      budget: { autoResumeCount: 0, maxAutoResumes: 3 },
      runs: [{ runId: 'ha-1', kind: 'initial', entry: 'start', status: 'completed', termination: 'completed' }],
    }]);
    await r.orch.cancelTask();
    expect(r.orch.activeTaskId).toBeUndefined();
    expect(r.orch.listTasks()[0]).toMatchObject({ taskId: res.taskId, status: 'paused', active: false });
    await expect(r.orch.abandonTask()).rejects.toThrow('无活动 Task');
    await r.orch.abandonTask(res.taskId);
    expect(r.orch.listTasks()[0]).toMatchObject({ status: 'abandoned', active: false, runs: [{ runId: 'ha-1', status: 'completed' }] }); // abandon 不改写 Run 的执行事实
    expect(r.orch.activeTaskId).toBeUndefined();
  });

  test('T-host-b：归属校验——同目录的另一个会话看不到、也放弃不了本会话的 Task', async () => {
    const ws = join(ROOT, 'hb');
    const a = rig(ws, () => text('完成'), { maxTurns: 1, autoResume: false });
    const { taskId } = await a.orch.startTask('A 会话的任务', { requestId: 'hb-1' });
    const b = rig(ws, () => text('完成'), { maxTurns: 1, autoResume: false, session: JsonlSession.create(ws, undefined, 'hb-other') });
    expect(b.orch.activeTaskId).toBeUndefined();
    expect(b.orch.listTasks()).toEqual([]);
    await expect(b.orch.abandonTask(taskId)).rejects.toThrow('Task 不属于当前会话或不可读');
    expect(a.task(taskId)!.status).toBe('paused'); // 没有被另一个会话动
    await a.orch.abandonTask(taskId);
    expect(a.task(taskId)!.status).toBe('abandoned');
    expect(a.orch.activeTaskId).toBeUndefined();
    await expect(a.orch.abandonTask('no-such-task')).rejects.toThrow('Task 不属于当前会话或不可读');
  });

  test('T-host-c：abandonTask 的两段式核验门照旧——续跑中拒绝、待核验拒绝、停掉之后可放弃', async () => {
    let i = 0;
    const r = rig(join(ROOT, 'hc'), () => bashCall(++i), { maxTurns: 1, resumeDelayMs: 800, autoResume: true });
    const done = r.orch.startTask('长任务', { requestId: 'hc-1' });
    await waitFor(() => r.orch.activity?.active === true && r.orch.activity.runId === undefined); // 轮间空隙
    const taskId = r.orch.activeTaskId!;
    await expect(r.orch.abandonTask(taskId)).rejects.toThrow('任务续跑中');
    expect(r.task(taskId)!.status).toBe('paused');
    r.orch.requestCancel();
    await done;
    expect(r.orch.activity).toBeUndefined();
    expect(r.task(taskId)!.lastCheckpoint!.resume.status).toBe('finished');
    edit(r, taskId, (t) => { t.recoveryState = 'verify-required'; });
    await expect(r.orch.abandonTask(taskId)).rejects.toThrow('Task 处于待核验状态');
    edit(r, taskId, (t) => { t.recoveryState = undefined; });
    await r.orch.abandonTask(taskId);
    expect(r.task(taskId)!.status).toBe('abandoned');
  });
});

describe('占用无空档：Run 结束到循环接管之间宿主看到的仍是「被占用」', () => {
  test('T-host-1：租约 Run 收尾 → 循环接管 → 续跑 Run → 结束：占用序列里「不占用」只出现在最后', async () => {
    let i = 0;
    const r = rig(join(ROOT, 'h1'), () => bashCall(++i), { maxTurns: 1, maxAutoResumes: 1, resumeDelayMs: 30, autoResume: true });
    await r.orch.startTask('长任务', { requestId: 'h1-initial' });
    expect(shape(r)).toEqual(['h1-initial', 'gap', expect.any(String), 'gap', 'idle']);
    const resumed = r.activities[2]!;
    expect(resumed).toMatchObject({ taskId: r.orch.activeTaskId, active: true, attempt: 1, max: 1 });
    expect(resumed.runId).not.toBe('h1-initial');
    expect(r.task()!.status).toBe('paused-exhausted');
    expect(r.orch.activity).toBeUndefined();
  });

  test('T-host-2：外部 Run 收尾触发循环接管：Run 结束的同一同步段里会话已被占用保持，循环接管后进入续跑 Run，中间没有「不占用」', async () => {
    let i = 0;
    let heldAtCompletion: boolean | undefined;
    const r = rig(join(ROOT, 'h2'), () => bashCall(++i), {
      maxTurns: 1, maxAutoResumes: 1, autoResume: true,
      // 外部 Run 的结束事件（轮次耗尽走 run.failed）刚被观察到（收尾还没开始等任何东西）：此刻会话必须已经是「被占用」
      afterObserve: (e) => { if ((e.type === 'run.completed' || e.type === 'run.failed') && heldAtCompletion === undefined) heldAtCompletion = r.orch.activity?.active === true; },
    });
    await r.orch.adoptFromRun('任务', 'h2-a');
    await r.agent.runWithOutcome('干活', { requestId: 'h2-a' });
    await r.orch.whenIdle();
    expect(heldAtCompletion).toBe(true);
    expect(shape(r)).toEqual(['gap', expect.any(String), 'gap', 'idle']);
    expect(r.activities[1]).toMatchObject({ active: true, attempt: 1, max: 1 });
    expect(r.activities[1]!.runId).not.toBe('h2-a');
    expect(r.task()!.status).toBe('paused-exhausted');
    expect(r.orch.activity).toBeUndefined();
  });

  test('T-host-3：autoResume 关着、或会话里没有 Task：外部 Run 收尾不产生占用', async () => {
    let i = 0;
    const off = rig(join(ROOT, 'h3-off'), () => bashCall(++i), { maxTurns: 1, autoResume: false });
    await off.orch.adoptFromRun('任务', 'h3-a');
    await off.agent.runWithOutcome('干活', { requestId: 'h3-a' });
    await off.orch.whenIdle();
    expect(off.task()!.lastCheckpoint).toBeDefined(); // 留下了 checkpoint，只是不调度
    expect(off.activities).toEqual([]);
    const none = rig(join(ROOT, 'h3-none'), () => text('完成'), { maxTurns: 1, autoResume: true });
    await none.agent.runWithOutcome('普通对话', { requestId: 'h3-b' });
    await none.orch.whenIdle();
    expect(none.activities).toEqual([]);
  });
});

describe('启动闸门：boot 动作面落定之前不受理新启动', () => {
  test('T-host-5：boot 动作面落定之前到的外部 Run 在屏障入口即被拒（不留痕迹），续接照常完成；落定之后重试即可执行', async () => {
    const { r, taskId } = await seedReserved(join(ROOT, 'h5'));
    const b = reboot(r, () => text('外部输入的回答'), { maxTurns: 1, autoResume: true });
    const reports = await b.orch.recoverOnBoot();
    expect(reports.find((x) => x.taskId === taskId)?.action).toBe('may-start');
    const boot = b.orch.applyBootRecovery(reports);
    // 同一同步段就到：此刻续接的 Run 还没登记、租约还没立。屏障不等（外部 Run 占着 Agent 的并发锁，
    // 等的话续接反而启动不了），直接拒绝
    await expect(b.agent.run('插话', { requestId: 'h5-run' })).rejects.toThrow('任务恢复尚未落定，暂不启动 Run');
    await boot;
    expect(b.session.messages.filter((m) => m.role === 'user' && m.content === '插话')).toEqual([]);
    expect(ofRun(b.session, 'h5-run')).toEqual({ prepared: 0, terminals: [] });
    expect(b.runsStarted()).toBe(1);
    expect(ofRun(b.session, 'rs-gate')).toEqual({ prepared: 1, terminals: ['completed'] }); // 续接一次，照常完成
    expect(b.events.some((e) => e.type === 'task.recovery' && e.action === 'resume-failed')).toBe(false);
    expect(b.orch.activeTaskId).toBe(taskId);
    // 落定之后重试：会话空闲，正常执行
    expect(await b.agent.run('插话', { requestId: 'h5-run' })).toBe('外部输入的回答');
    expect(b.runsStarted()).toBe(2);
  });

  test('T-host-6：boot 动作面落定之前到的 task.create 在入口等到落定；续接的 Run 持有租约 → 拒绝，且不碰在途 Task 的归属', async () => {
    const { r, taskId } = await seedReserved(join(ROOT, 'h6'));
    const b = reboot(r, () => text('续跑完成'), { maxTurns: 1, autoResume: true });
    const boot = b.orch.applyBootRecovery(await b.orch.recoverOnBoot());
    await expect(b.orch.startTask('新任务', { requestId: 'h6-new' })).rejects.toThrow('会话有进行中的启动流程（rs-gate），拒绝并发启动');
    await boot;
    expect(b.orch.listTasks().map((t) => t.taskId)).toEqual([taskId]); // 被拒的启动没有留下 Task
    expect(ofRun(b.session, 'h6-new')).toEqual({ prepared: 0, terminals: [] });
    // 被拒的启动发生在认领活动 Task 之前：会话的活动 Task 仍是续接的那个，它的收尾按它归属
    expect(b.orch.activeTaskId).toBe(taskId);
    expect(b.runsStarted()).toBe(1);
    expect(b.task(taskId)!.runs.find((x) => x.runId === 'rs-gate')).toMatchObject({ status: 'completed', termination: 'completed' });
    expect(b.task(taskId)!.lastCheckpoint!.resume.status).toBe('finished');
  });

  test('T-host-7：run 路径（execute:false）：boot 动作面只降级不续接；落定前到的外部 Run 同样入口即拒，落定后照常执行', async () => {
    const { r, taskId } = await seedReserved(join(ROOT, 'h7'));
    const b = reboot(r, () => text('插话的回答'), { maxTurns: 1, autoResume: true });
    const boot = b.orch.applyBootRecovery(await b.orch.recoverOnBoot(), { execute: false });
    await expect(b.agent.run('插话', { requestId: 'h7-run' })).rejects.toThrow('任务恢复尚未落定，暂不启动 Run');
    await boot;
    expect(await b.agent.run('插话', { requestId: 'h7-run' })).toBe('插话的回答');
    expect(b.runsStarted()).toBe(1);
    expect(b.events.filter((e) => e.type === 'task.resumed')).toEqual([]);
    expect(b.task(taskId)!.lastCheckpoint!.resume.status).toBe('finished'); // 授权降级：之后任何一次 boot 都不会再执行它
    expect(ofRun(b.session, 'rs-gate')).toEqual({ prepared: 1, terminals: [] }); // 没有执行，也就没有终态
  });

  test('T-host-8：租约还在身（任务 Run 刚结束、租约尚未清）时来的外部 Run 在屏障入口即被拒，不留任何执行痕迹', async () => {
    let hook: ((e: { type: string }) => void) | undefined;
    const r = rig(join(ROOT, 'h8'), () => text('完成'), { maxTurns: 1, autoResume: false, onEvent: (e) => hook?.(e) });
    const task = r.orch.startTask('长任务', { requestId: 'h8-task' });
    let intruder: Promise<string> | undefined;
    let intruderError: unknown;
    // 租约 Run 刚结束（Agent 的并发锁已释放、租约还没清）这一刻来外部输入：拦住它的只能是屏障对租约的检查
    hook = (e) => {
      if (e.type === 'run.completed' && intruder === undefined) {
        intruder = r.agent.run('插话', { requestId: 'h8-run' }).catch((err: unknown) => { intruderError = err; return ''; });
      }
    };
    await task;
    expect(intruder).toBeDefined();
    await intruder;
    expect((intruderError as Error | undefined)?.message).toBe('任务 Run 正在启动，拒绝并发 Run');
    expect(r.runsStarted()).toBe(1);
    expect(r.session.messages.filter((m) => m.role === 'user' && m.content === '插话')).toEqual([]);
    expect(ofRun(r.session, 'h8-run')).toEqual({ prepared: 0, terminals: [] });
    expect(r.task()!.status).toBe('paused');
    expect(r.orch.activity).toBeUndefined();
  });

  test('T-host-8b：任务 Run 在途时来的外部 Run：Agent 的并发锁在屏障之前就拒了，同样不留痕迹', async () => {
    const r = rig(join(ROOT, 'h8b'), async () => { await Bun.sleep(300); return text('完成'); }, { maxTurns: 1, autoResume: false });
    const task = r.orch.startTask('长任务', { requestId: 'h8b-task' });
    await waitFor(() => r.orch.activity?.runId === 'h8b-task');
    await expect(r.agent.run('插话', { requestId: 'h8b-run' })).rejects.toThrow('当前 Agent 已有 Run 正在执行，拒绝并发运行');
    await task;
    expect(r.runsStarted()).toBe(1);
    expect(r.session.messages.filter((m) => m.role === 'user' && m.content === '插话')).toEqual([]);
    expect(ofRun(r.session, 'h8b-run')).toEqual({ prepared: 0, terminals: [] });
  });

  test('T-host-9：外部 Run 收尾后循环进入空隙，此时又来一条外部输入：循环让位（不预约、不写恢复消息），这条输入正常执行', async () => {
    let turn = 0;
    const r = rig(join(ROOT, 'h9'), () => (turn++ === 0 ? bashCall(1) : text('第二条的回答')), { maxTurns: 1, maxAutoResumes: 1, resumeDelayMs: 400, autoResume: true });
    await r.orch.adoptFromRun('任务', 'h9-a');
    await r.agent.runWithOutcome('第一条', { requestId: 'h9-a' });
    await waitFor(() => r.orch.activity?.active === true && r.orch.activity.runId === undefined); // 循环已接管、在轮间延迟里
    expect(await r.agent.run('第二条', { requestId: 'h9-b' })).toBe('第二条的回答');
    await r.orch.whenIdle();
    expect(r.events.filter((e) => e.type === 'task.resumed')).toEqual([]);
    expect(r.task()!.lastCheckpoint!.resume.status).toBe('finished');
    expect(r.session.messages.filter((m) => m.origin === 'task-resume')).toEqual([]);
    expect(r.runsStarted()).toBe(2);
    expect(shape(r)).toEqual(['gap', 'idle', 'gap', 'idle']); // 第一条的收尾段 → 循环让位 → 第二条的收尾段 → 空闲
    expect(r.orch.activity).toBeUndefined();
  });
});
```

## 6. 变异核验

把 B3 的 38 个修复点逐个改回「修前 / 去掉」的语义，只跑相关用例文件，记录变红的用例，然后按字节原样还原（SHA 核对）。**38/38 命中**：每个修复点至少有一条期望的用例变红，且全部还原成功。脚本 `temporary file/mutate-b3.py`。

| 编号 | 文件 | 改回的语义 | 期望变红 | 实际变红（条） | 还原 |
|---|---|---|---|---|---|
| B1 | `brain.ts` | 因 Run 物化也续接（D8 被绕过） | T50c | 1：T50c：因 Run 而物化 → boot 恢复只降级不续接；之后同一实例 open_ses… | 是 |
| B2 | `brain.ts` | 新启动不等 boot 落定（宿主 Run 作为会话首个启动时被屏障拒绝，拿不到受理） | T62、T50c | 7：T62：宿主自己的 Run（模型 task.begin 收养任务、轮次耗尽）→ 自动续跑：宿…; 两个会话各有在途 Run：占用拦新输入与新任务；不带 id 报数量；requestId 只停…; task.cancel：没有活动任务时幂等；续跑空隙里取消会停循环; task.abandon：续跑中拒绝；Task 不属于本会话拒绝；未打开的会话拒绝；空闲时放弃成功; task.status：未打开的会话只回 loaded:false；打开后有清单、占用与 b…; T50c：因 Run 而物化 → boot 恢复只降级不续接；之后同一实例 open_ses…; shutdown 会先停掉在途的宿主 Run：以 run.failed 收尾、终态入册；有界… | 是 |
| B3 | `brain.ts` | 空隙期不再保持循环占用 | T48、T61： | 7：T48：task.create 受理 → 清单 running=true → 循环期间 ru…; T61：Run → 空隙 → 下一个 Run：busyRunId 随 Run 登记与清空，t…; T62：宿主自己的 Run（模型 task.begin 收养任务、轮次耗尽）→ 自动续跑：宿…; T61b：空隙期的 interrupt 路由——旧 Run 的 requestId 已不在册…; T-del：续跑中（含空隙）拒绝 delete_session；停掉之后可删; task.cancel：没有活动任务时幂等；续跑空隙里取消会停循环; task.abandon：续跑中拒绝；Task 不属于本会话拒绝；未打开的会话拒绝；空闲时放弃成功 | 是 |
| B4 | `brain.ts` | interrupt 不停循环 | T48、T61b | 2：T48：task.create 受理 → 清单 running=true → 循环期间 ru…; T61b：空隙期的 interrupt 路由——旧 Run 的 requestId 已不在册… | 是 |
| B5 | `brain.ts` | delete_session 不拦循环占用 | T-del | 1：T-del：续跑中（含空隙）拒绝 delete_session；停掉之后可删 | 是 |
| B6 | `brain.ts` | 挂起的权限确认拖到 endSession 之后才结清 | shutdown 先结清挂起的权限确认 | 1：shutdown 先结清挂起的权限确认：等授权的任务 Run 不会把关停拖到收敛截止时间 | 是 |
| B7 | `brain.ts` | 占用判定漏掉循环 | T48 | 1：T48：task.create 受理 → 清单 running=true → 循环期间 ru… | 是 |
| B8 | `brain.ts` | interrupt 不认 sessionId | T61b、interrupt 路由 | 4：T61b：空隙期的 interrupt 路由——旧 Run 的 requestId 已不在册…; T-del：续跑中（含空隙）拒绝 delete_session；停掉之后可删; 两个会话各有在途 Run：占用拦新输入与新任务；不带 id 报数量；requestId 只停…; T50f：续接的 Run 在途时 interrupt → 停掉它，Task 落在待核验（手动… | 是 |
| B9 | `brain.ts` | 多会话在运行时不要求指明目标 | interrupt 路由：多个会话在运行 | 1：两个会话各有在途 Run：占用拦新输入与新任务；不带 id 报数量；requestId 只停… | 是 |
| B10 | `brain.ts` | task.cancel 不再有 no-active-task 幂等分支 | task.cancel | 1：task.cancel：没有活动任务时幂等；续跑空隙里取消会停循环 | 是 |
| B11 | `brain.ts` | abandon 的未打开提示 | task.abandon | 1：task.abandon：续跑中拒绝；Task 不属于本会话拒绝；未打开的会话拒绝；空闲时放弃成功 | 是 |
| B12 | `brain.ts` | task.* 不在首个占用通知时受理 | T48 | 7：T48：task.create 受理 → 清单 running=true → 循环期间 ru…; T61b：空隙期的 interrupt 路由——旧 Run 的 requestId 已不在册…; T-del：续跑中（含空隙）拒绝 delete_session；停掉之后可删; task.cancel：没有活动任务时幂等；续跑空隙里取消会停循环; task.abandon：续跑中拒绝；Task 不属于本会话拒绝；未打开的会话拒绝；空闲时放弃成功; 同一 requestId 重复提交：在途时被拒（不建第二个 Task）；结束后返回 dupl…; 受理前的失败原样回传：Task 不存在、待核验未带确认、会话被占用 | 是 |
| B13 | `brain.ts` | 宿主 Run 收尾时把循环占用一起清了 | T62 | 1：T62：宿主自己的 Run（模型 task.begin 收养任务、轮次耗尽）→ 自动续跑：宿… | 是 |
| B14 | `brain.ts` | 占用判定漏掉在途 Run（任务 Run 另有 taskLoop 兜住，这里由宿主自己的 Run 测出） | T50e、interrupt 路由 | 2：两个会话各有在途 Run：占用拦新输入与新任务；不带 id 报数量；requestId 只停…; T50e：open_session 之后续接的 Run 还在途时发新输入 → 按「已有活跃 … | 是 |
| B15 | `brain.ts` | 关停不中断在途的宿主 Run、也不等它退出 | shutdown 会先停掉在途的宿主 Run | 1：shutdown 会先停掉在途的宿主 Run：以 run.failed 收尾、终态入册；有界… | 是 |
| IDX1 | `index.ts` | REPL 启动只打印报告、不执行恢复动作面 | REPL --resume | 1：REPL --resume：打印 boot 报告 → 续接的 Run 逐行呈现 → 收尾 →… | 是 |
| IDX2 | `index.ts` | -p 的提示词不按接管处理（boot 续接了盘上的授权） | -p --resume | 1：-p --resume：提示词就是接管——boot 恢复只降级不续接，且先于本次 Run 落定 | 是 |
| L1 | `loop.ts` | run.completed 不带持久化状态（P2-2） | T-fin-1、T-fin-2、T-fin-3、T-race-3 | 4：T-race-3：空闲时的 interrupt 只是上一轮的残留，不影响下一次 Run 正常执行; T-fin-1：终态追加返回 unknown → 执行结果照常上报、终态事件照发、并发锁已释放; T-fin-2：终态追加直接抛错 → 捕获为「未落盘」并带原因，Run 不以异常收场; T-fin-3（真实文件系统故障）：transcript 行已写入、state.json 刷… | 是 |
| O1 | `orchestrator.ts` | task.create 不等 boot 落定 | T-host-6 | 1：T-host-6：boot 动作面落定之前到的 task.create 在入口等到落定；续接… | 是 |
| O2 | `orchestrator.ts` | 外部 Run 的屏障不拦 boot 未落定 | T-host-5、T-host-7 | 2：T-host-5：boot 动作面落定之前到的外部 Run 在屏障入口即被拒（不留痕迹），续…; T-host-7：run 路径（execute:false）：boot 动作面只降级不续接；… | 是 |
| O3 | `orchestrator.ts` | 屏障入口不查租约 | T-host-8 | 1：T-host-8：租约还在身（任务 Run 刚结束、租约尚未清）时来的外部 Run 在屏障入… | 是 |
| O4 | `orchestrator.ts` | boot 落定推迟到续接的 Run 与循环全部结束（task.create 在此之前取不到租约） | T-host-6 | 1：T-host-6：boot 动作面落定之前到的 task.create 在入口等到落定；续接… | 是 |
| O5 | `orchestrator.ts` | 外部 Run 收尾段不保持占用 | T-host-2、T-host-9 | 2：T-host-2：外部 Run 收尾触发循环接管：Run 结束的同一同步段里会话已被占用保持…; T-host-9：外部 Run 收尾后循环进入空隙，此时又来一条外部输入：循环让位（不预约、… | 是 |
| O6 | `orchestrator.ts` | 租约 Run 收尾先释放、循环再接管（瞬时空闲） | T-host-1 | 1：T-host-1：租约 Run 收尾 → 循环接管 → 续跑 Run → 结束：占用序列里「… | 是 |
| O7 | `orchestrator.ts` | 循环不接管时占用不交还 | 受理前的失败 | 5：受理前的失败原样回传：Task 不存在、待核验未带确认、会话被占用; T50c：因 Run 而物化 → boot 恢复只降级不续接；之后同一实例 open_ses…; T50d：经 open_session 物化 → boot 恢复完成已授权的启动（续接那个 …; T50e：open_session 之后续接的 Run 还在途时发新输入 → 按「已有活跃 …; T50f：续接的 Run 在途时 interrupt → 停掉它，Task 落在待核验（手动… | 是 |
| O8 | `orchestrator.ts` | 占用通知不去重 | T47/T53、T-host-1 | 4：T47/T53：收养路径（普通 Run 内 task.begin）也能续跑；空隙期不借用任何 ID; T-host-1：租约 Run 收尾 → 循环接管 → 续跑 Run → 结束：占用序列里「…; T-host-2：外部 Run 收尾触发循环接管：Run 结束的同一同步段里会话已被占用保持…; T-host-9：外部 Run 收尾后循环进入空隙，此时又来一条外部输入：循环让位（不预约、… | 是 |
| O9 | `orchestrator.ts` | startTask 被拒时无条件清活动 Task 指针 | T-host-6 | 1：T-host-6：boot 动作面落定之前到的 task.create 在入口等到落定；续接… | 是 |
| O10 | `orchestrator.ts` | abandonTask(taskId) 不校验归属 | T-host-b | 1：T-host-b：归属校验——同目录的另一个会话看不到、也放弃不了本会话的 Task | 是 |
| O11 | `orchestrator.ts` | 外部 Run 收尾后占用不交还 | T-host-9 | 1：T-host-9：外部 Run 收尾后循环进入空隙，此时又来一条外部输入：循环让位（不预约、… | 是 |
| P1 | `repl.ts` | 终态未保存不出警告 | run.completed：终态可靠保存 | 1：run.completed：终态可靠保存（或未带该字段——旧事件）不出声；未可靠保存必须有警告 | 是 |
| P2 | `repl.ts` | handle 异常后不复位占用 | 异常：打印一行 | 1：异常：打印一行、复位占用、收掉流式段；会话空闲才重画提示符 | 是 |
| P3 | `repl.ts` | 循环占用时也重画提示符 | 异常：打印一行 | 1：异常：打印一行、复位占用、收掉流式段；会话空闲才重画提示符 | 是 |
| R1 | `rpcApp.ts` | session.interrupt 成功不结算（等 8s 超时） | 两个会话都在运行 | 1：两个会话都在运行：run 被拒的回执同时经 ev 广播；session.interrupt … | 是 |
| R2 | `rpcApp.ts` | run 被拒的原因不经 ev 广播 | 两个会话都在运行 | 1：两个会话都在运行：run 被拒的回执同时经 ev 广播；session.interrupt … | 是 |
| R3 | `rpcApp.ts` | session.interrupt 不透传 sessionId（两个会话在运行时无法只停指定的那个） | 两个会话都在运行 | 1：两个会话都在运行：run 被拒的回执同时经 ev 广播；session.interrupt … | 是 |
| R4 | `rpcApp.ts` | task.cancel 不透传 sessionId | task.* 经 stdio 往返 | 1：task.* 经 stdio 往返：校验器 → handler → brain → resu… | 是 |
| S1 | `rpc-schema.ts` | task.resume 不校验 taskId | T421 B3 task.* | 1：T421 B3 task.* 白名单与必填项（Electron Main 转发白名单共用这一… | 是 |
| S2 | `rpc-schema.ts` | session.interrupt 不校验 sessionId | T421 B3 session.interrupt | 1：T421 B3 session.interrupt：requestId / sessionI… | 是 |

## 7. 静态断言（生成材料时现场核对）

- `src/bootstrap.ts` 里 `autoResume: opts.autoResume === true` 恰好一处；全部改动过的生产文件里没有 `autoResume: true` 字面量——生产启用门槛没被动。
- REPL：`handle()` 的调用点共 6 处——2 处 await，4 处 `void handle(…)` 且全部接了 `.catch(onHandleError)`（4）；没有裸调用。
- `terminalPersisted` 在 events.ts（定义）、loop.ts（发出）、repl.ts / gui.ts / App.tsx（三处提示）都出现。
- rpc-schema：6 个 task.* 方法与校验器齐全；rpcApp 的 6 个分支齐全；`session.interrupt` 透传 sessionId。
- Orchestrator 的落定态、占用保持、认领标记、两条屏障拒绝文案都在源码里。

## 8. 需要你裁决的点

**待裁决（B3 送审时）**：

1. 上表四处边界不在冻结设计的文字里，是否接受。第 3 条推翻过第一版做法（屏障里等闸门）。
2. 屏障对「boot 未落定」是同步拒绝、稍后重试，而不是等待。理由见第 3 条。
3. brain 的 `shutdown()` 现在会中断宿主自己发起的在途 Run，至多等 2 秒。设计 v3 §9 只写了「先结清确认再 endSession」；这一条是兑现 B2 闭合时报备的「外部 Run 在途时关停靠宿主自己中断」，不在原文里。
4. `autoResume` 的打开方式：建议把 `createAssembly` 的缺省改为 true（brain、REPL、`-p` 一次到位），测试注入保持显式传 false。另一种是只在 brain 的装配处打开。

