# T-432 · 设计稿 v3：FIFO 协议与 Runtime 状态转移（§7 单独修订 v3）

- 日期：2026-12-02 · 响应：GPT §7-v2 复审三 P1（队列不可见/幂等永久化/接受后失败语义）+ P2（快捷键矛盾）+ 任务归属约束 + T1-T13 验收集
- 采纳 GPT 方案 A：**Runtime 持有待处理消息登记（唯一事实源），Renderer 队列只负责展示与编辑**；不采用 handshake（超时/断连/崩溃态复杂度高）

## 7.3.1 核心结构：Runtime 侧 pending 登记（唯一事实源）

Runtime 每 Session 维护：

```ts
interface QueuedSubmission {
  requestId: string;        // 渲染层生成（ui-<seq>），全局唯一
  sessionId: string;
  text: string;
  state: 'pending' | 'accepted' | 'starting' | 'running' | 'completed' | 'failed';
  registeredAt: number;
  failReason?: string;      // state=failed 时可查询
}
// 作用域键：runtimeEpoch + sessionId + requestId（Runtime 重启=epoch 更替=登记自然清空）
```

**登记时机=入队时刻**（修正 v2 的闭环缺口）：用户在 busy 会话发送 → 渲染层调用 `session.submitQueued` → Runtime **立即登记 pending**（Run 在途允许登记、不允许启动 Run）→ 返回 `{ accepted: false, registered: true, reason: 'run-active' }`。自此 **Run 结束时 Runtime 看得见这条消息**——轮间仲裁可真正兑现「用户消息优先」。

### RPC 面（两个，替代 v2 的 boolean admit）

| RPC | 语义 |
|---|---|
| `session.submitQueued { sessionId, requestId, text }` | 原子仲裁：会话空闲 → **接受并启动 Run**（accepted=true, state=starting）；会话忙 → **登记 pending**（accepted=false, registered=true, reason）；已登记 pending 的同键重提交 → 重新仲裁（可能转 accepted） |
| `session.queueRevoke { sessionId, requestId }` | 撤销登记：仅 state=pending 可撤销（accepted/starting/running 不可撤，返回当前 state）；渲染层清空队列/删除消息/删除会话时逐条调用 |

幂等查询不设独立 RPC：同键 submitQueued 重放按状态机返回当前态（无副作用）。

## 7.3.2 幂等状态机（修正 P1-2：临时拒绝不得永久化 requestId）

作用域键 `runtimeEpoch + sessionId + requestId`；**同键绑定同 text**：

| 提交时已有记录状态 | 同 requestId + 同 text 重提交 | 同 requestId + 不同 text |
|---|---|---|
| 无记录 | 新登记/新仲裁 | —（视作新提交） |
| pending（含曾被 run-active 临时拒绝） | **重新仲裁**（空闲则接受）——临时拒绝不占用 requestId | 拒绝：`request-id-conflict` |
| accepted / starting / running | 返回已记录结果与状态，**不启动第二个 Run** | 拒绝：`request-id-conflict` |
| completed / failed | 返回终态记录 | 拒绝：`request-id-conflict` |

**IPC 异常 ≠ 提交失败**：响应丢失时渲染层必须**以相同 requestId 重试**（状态机只读返回，不会双启动）；禁止换新 ID（会绕过幂等造成重复启动）。

## 7.3.3 接受语义与失败责任（修正 P1-3：accepted=true = Runtime 承担执行责任）

`accepted=true` 的确切含义：**Runtime 已把该 requestId 纳入自己的执行责任——要么启动执行，要么产生可查询的失败终态；渲染层从此不再负责该消息的重发**（收到 accepted 即可离队）。

状态转移：

```
                    submitQueued(空闲)                       启动失败(异步初始化异常等)
  [渲染层入队] ──────────────────> pending ──────────────────────> accepted(starting) ──> running ──> completed
                                      ^  |                              |                              └──> failed(+failReason)
                       (会话忙: registered=true)                          └─ queueRevoke: 不可撤
  Runtime 重启 → epoch 更替 → 登记清空；渲染层重连（authority 镜像）后对未消费队列逐条重提交（新登记，诚实重开始）
```

- `accepted → starting` 若异步启动失败（Run 上下文创建异常/Runtime 关停中）：state=failed + failReason，占用释放**但记录保留**；经既有事件通道广播 `{ type: 'error', text: '排队消息启动失败：<reason>' }` 让用户可见；消息已离队不自动重发——用户可手动重发（新 requestId）。
- `accepted/starting/running` 的同键重试只读返回，不创建第二个 Run。
- 占用释放只发生在 completed/failed（或用户 ■ 停止该 Run——failed 路径同理留记录）。

## 7.3.4 Run 结束仲裁（Runtime 内部串行，兑现「用户消息优先」）

Run 结束（任何来源）→ Orchestrator 仲裁（同步段）：

```
若该 Session 存在 state=pending 的登记：
    取 FIFO 首条 → accepted(starting) → 启动用户 Run；自动续跑【挂起：不启动、不消耗 maxAutoResumes】
否则：
    按既有规则自动续跑
```

用户 Run 终态 → Orchestrator **重新仲裁**（Runtime 内部，不依赖渲染层轮询——修正 v2 §7.2）：按任务当前状态决定恢复续跑/维持暂停；插队不消耗额度、不覆盖 checkpoint（见 7.3.6）。

## 7.3.5 快捷键（修正 P2：不再宣称「运行中直接提交插队」）

- **Ctrl+X → Ctrl+S = 「排队并优先执行」**：Composer 非空时触发 → `submitQueued`：忙 → 登记 pending（**优先地位在 Runtime 登记层成立**，下一轮间即被仲裁执行）；空闲 → 直接开始。文案与实际协议行为一致。
- 运行中 steering（向在途 Run 注入指令）= 独立的 interrupt/steer 协议（涉及与工具执行的竞态），**不在 T-432 范围**——登记后续 UX 线卡（快捷键章预留键位，随独立设计送审）。

## 7.3.6 任务归属约束（runOrigin 可区分）

- 新增 OriginTag：`user-intervention`（用户插队/排队 Run）——与 `task-resume` 并列；runId/事件/终态归属可区分，不新增持久化模型。
- 五条约束落实：
  1. 用户 Run 走 `agent.runWithOutcome` 直发路径，**不经 Orchestrator 任务执行管线**——天然不写原 Task checkpoint；
  2. 用户 Run 的 runId/终态不进入原 Task 的 runs 记录；
  3. 用户 Run 失败/取消不改变原 Task 的 status/recoveryState（Orchestrator 恢复判定只读任务自身状态）；
  4. 用户 Run 终态后仅 Orchestrator 决定是否恢复（7.3.4）；
  5. verify-required 期间用户消息照常执行，但**不隐式 acknowledgeRisk**——任务恢复仍须显式确认（独立两步流程）。

## 7.3.7 恢复与清理策略表

| 事件 | 行为 |
|---|---|
| Renderer 重启 | 渲染层内存队列丢失 → 无登记可撤（诚实：无未执行消息残留）；Runtime 侧 pending 登记在收到 `queueRevoke` 前保留，Run 结束仲裁仍会执行它并广播结果（用户重启后可在聊天流看到排队消息被执行的结果——策略明示） |
| Runtime 重启 | epoch 更替 → 登记清空；渲染层 authority 镜像重连后，对未消费队列逐条重提交 submitQueued（新登记=诚实重开始，不伪装已执行） |
| Session 删除 | 逐条 queueRevoke（pending 可撤；已接受者随会话清理终止并留 failed 记录）；渲染层清空对应队列 |
| ■ 停止 | 停当前 Run + 渲染层清空队列 + 逐条 queueRevoke（现状+新增撤销） |

## 7.3.8 验收集（GPT T1-T13 逐条；T2 用确定性屏障非循环计数）

| 编号 | 场景与核心断言 |
|---|---|
| T1 | Run 在途 submitQueued → 登记 pending、不启动第二 Run（registry 断言） |
| T2 | **确定性屏障**：Run A 卡在受控 gate → 入队登记 M → 放行 Run A 终态 → 断言仲裁选中 M（用户 Run）、autoResume 未启动；反向：autoResume 已持执行权（gate 在仲裁前抢先放行）→ M 保持 pending 不丢失、待用户 Run 后仲裁 |
| T3 | 无 pending 时 Run 终态 → autoResume 正常启动（现有行为回归） |
| T4 | 用户 Run 执行期间 → 原 Task 零续跑活动（事件流断言） |
| T5 | 用户 Run 结束 → 任务恢复、checkpoint 完整、autoResumeCount 不变 |
| T6 | 同 requestId 重试：pending → 重新仲裁可转 accepted；accepted → 只读返回不双启动 |
| T7 | 同 requestId 不同 text → `request-id-conflict` 拒绝、不执行 |
| T8 | 接受后启动失败（注入 Run 上下文异常）→ state=failed + failReason 可查询 + error 事件广播，不丢消息不静默 |
| T9 | IPC 响应丢失模拟（accepted 后渲染层未收到）→ 同 requestId 重试 → 只读返回，不重复启动 |
| T10 | 撤销/清空/删会话 → pending 登记同步撤销；已接受者按 7.3.7 处理留痕 |
| T11 | Runtime 重启 → 登记清空（epoch 更替）；渲染层重提交为**新登记**——不伪装已接受/已完成 |
| T12 | 重复 Run 终态事件 → 同一提交至多启动一次（幂等状态机） |
| T13 | 用户 Run 失败/取消 → 原 Task status/recoveryState/checkpoint 零污染（runOrigin=user-intervention 归属断言） |

## 7.3.9 与已实装部分的衔接

- 渲染层现有 FIFO（`9647183`）保留为**展示与编辑层**；入队/出队/清空动作改为调用 submitQueued/queueRevoke（对接随 §7-v3 批准后实装）。
- E/L145/C/A/B 策略实装（`d00f534`）不受本轮影响——源码随 §7-v3 批准后的实装一并送审。
