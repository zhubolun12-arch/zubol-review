# T-432 · 设计稿 v2：FIFO Runtime 原子仲裁（§7 单独修订，GPT 裁决「S2 方向通过、boolean admit 不通过」的响应）

- 日期：2026-12-02 · 依据：GPT 复审 §5（P1=admit 接口语义不足；方案 A 原子提交获倾向；5.4 状态语义表必须落实）
- 其余章节（E/L145/C/A/B/D）按裁决**可并行实装**——E/L145/C/A/B 已落码（随本轮源码送审），C 的稿件矛盾已修正：策略文本置于低优先级线索（副作用）之前、verify 警告保持最后不可挤掉；TASK_CAPS.resumeContext=4000，C 文本约 320 字全量可容（实测断言 length ≤ 4000），cap 无需调整。

## 7-v2. `session.submitQueued`（方案 A：原子提交）

### 协议

```
请求：{ sessionId, text, requestId }   // requestId=渲染层生成（ui-<seq>），幂等键
响应：{ accepted: boolean, reason: string }
```

**一次 Runtime 仲裁内完成**：准入判定 → 消息接受（作为该 Session 的新 Run 启动）→ Run 占用登记。同步段执行（同 r4.5 锁纪律：判定与占用登记之间无 await）。渲染层**不再先查准入再单独发送**——旧 `session.admit` 设计作废。

**幂等**：同一 requestId 重复提交 → 返回首次结果（accepted 不重发）；渲染层据此在 IPC 传输失败后安全重试。

### 仲裁时机（Runtime 内部串行，无跨 IPC 窗口）

1. Run 结束 → Orchestrator 进入该 Session 的轮间仲裁：队列/插队消息 **优先于自动续跑**。
2. 渲染层任意时刻可调 submitQueued——Runtime 按当前状态即时仲裁（Run 在途→拒绝并给 reason）。
3. **用户 Run 终态 → Orchestrator 重新检查任务状态并恢复自动续跑**（Runtime 内部完成，不依赖渲染层轮询——修正 v1 §7.2 的轮询碰运气）。

### 状态语义表（GPT 5.4 九场景逐行）

| 场景 | 行为 |
|---|---|
| Run 正在执行 | submitQueued 拒绝（accepted=false, reason=run-active）；渲染层队首保留 |
| Run 结束、自动续跑未启动、队列非空 | 用户消息优先：accept → 用户 Run 启动；自动续跑挂起 |
| Run 结束、自动续跑未启动、队列为空 | 自动续跑正常启动 |
| 用户插队 Run 执行中 | 自动续跑等待（占用在用户 Run） |
| 用户插队 Run 结束 | Orchestrator 重查任务状态→恢复自动续跑 |
| 用户插队 Run 失败/取消 | 按既定任务策略恢复，checkpoint 不丢 |
| 任务 paused-exhausted | 允许用户发送（无自动续跑待发） |
| 任务 verify-required | 允许用户发送，但不绕过风险确认（任务恢复仍须 acknowledgeRisk） |
| 用户停止任务 | 不再自动续跑；渲染层队列照常可发（■ 清空为显式动作） |

**额度与检查点**：插队不消耗 `maxAutoResumes`；不覆盖原任务 checkpoint（用户 Run 是独立 Run，任务状态冻结待续）。

### 渲染层流程（改造现 tryDequeue）

```
出队触发（run 终态 / task 终态 / 队列入队后空闲检测）
  → 队首出队前先调 submitQueued(text, requestId)
      accepted=true  → 消息离队（已接受永不重发；requestId 幂等兜底）
      accepted=false → 保留队首 + reason 落 sys 行（同 reason 连续去重）
      IPC 异常      → 保留队首 + 同 requestId 重试（幂等保证不重复启动）
```

现实现的「先出队再发送」保留——被 submitQueued 的原子性替代为「先提交后离队」。

### 插队快捷键（用户口谕登记：UX 快捷键章）

- 绑定：**Ctrl+X → Ctrl+S**（Claude 可观察行为对齐；与 Claude Code 原键位语义一致=运行中直接提交插队消息）。
- 行为：Composer 输入非空 + Run 在途 → 不入队，直接走 `submitQueued`（Runtime 仲裁即时反馈）；拒绝时 toast/sys 行给 reason。
- 归属：键位注册进 UX 基线快捷键章（UX-01/02 快捷键表），实现随本卡 §7-v2 落地后接入。

### 验收测试（GPT 七项逐条，实装随附）

1. submitQueued 与 autoResume 同 Session 竞争 → 恰一方取得执行权（100 次交替压测，零双占用）
2. 准入成功后渲染层延迟 dispatch（模拟 IPC 延迟）→ 自动续跑已被挂起（幂等 requestId 重放不双发）
3. 插队 Run 执行期间 Orchestrator 零自动续跑启动（事件流断言）
4. 插队 Run 结束 → 原任务恢复、checkpoint 完整、autoResumeCount 不变
5. dispatch 失败 → 队首保留不丢失不重复（现有逻辑+幂等重试）
6. 重复 Run 终态事件 → 同一队列消息至多接受一次（requestId 幂等）
7. Session 切换/删除/Runtime 重启 → 队列与准入状态不串会话（重启丢失明示维持）

## 实装顺序（GPT 建议）

E/L145/C/A/B **已实装**（本轮源码送审）→ §7-v2 设计复审通过 → submitQueued + 渲染层对接实装 → 七项测试 → 下一轮源码送审（重点：prompt.ts/loop.ts/orchestrator.ts/submitQueued 真实代码 + 竞争确定性测试）。
