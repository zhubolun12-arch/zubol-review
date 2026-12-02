# T-432 · 运行时实装设计稿 v1（GPT 裁决落地方案，先审后码）

- 日期：2026-12-02 · 依据：GPT T-432 裁决（E+C 立即采纳/E 定稿文本、A 批准任务模式 60、B 批准 75% 一次、D 暂缓保留上限、FIFO 出队竞态须 Runtime 权威准入）
- 范围：`src/agent/prompt.ts`、`src/agent/loop.ts`、`src/task/orchestrator.ts`、`src/settings.ts`、brain 装配、（新增）`session.admit` RPC、渲染层队列准入对接
- 本稿只设计不落码；通过后按「实装+源码送审」执行

## 1. E 批量脚本策略（prompt.ts 行为准则区，GPT 定稿文本逐字采纳）

六条款按裁决原文写入；无措辞改动。

## 2. L145 替换（三条款，裁决原文逐字）

```
- 当底层访问路径被明确拒绝、不可用或受权限限制时，不得通过包装脚本、解析器、替换命令形式或其他间接方式绕过限制。
- 允许在访问路径合法且权限已获准的前提下，使用脚本进行批量请求、数据解析、结果汇总和有限重试。
- 不得将脚本执行成功误判为底层数据源访问成功；必须保留真实请求结果、错误和来源信息。
```

注：原 L145 只此一处删除替换；该条款所在的行为准则区无其他引用点。

## 3. C 续跑提示（orchestrator.ts resumeContext，裁决原文逐字）

追加到 `#buildCheckpoint` 的 resumeContext 末尾（`[任务续跑]` 块内、副作用线索之后、verify 警告之前）；**自动续跑与人工 task.resume 同语义**（两路径共用 checkpoint resumeContext，无需双份）。

**长度预算**：resumeContext 经 `cap(resumeContext, TASK_CAPS.resumeContext)` 截断——新增约 300 字。实装时把 C 文本**放在截断优先位**（join 后置于副作用线索前、verify 警告后不动），并核对 TASK_CAPS.resumeContext 现值：若不足则上调 cap 而非挤掉既有上下文（步骤状态/上轮结论是不可裁剪项）。实装时报告现值与调整值。

## 4. A 任务模式 maxTurns=60（settings → 装配 → 任务 Run）

- `settings.task.maxTurns`：新增解析（正整数，随 maxAutoResumes 同块三层合并），缺省 60；普通对话 Run 维持 `loop.ts` 现状 `maxTurns ?? 30` 不动。
- 装配链路：`settings.task` 已随 `taskSettings`（maxAutoResumes/resumeDelayMs）进 orchestrator deps——任务 Run 的 agent 构造点（taskLoop 发起 run 的 opts）读取 `taskSettings.maxTurns` 传入 `maxTurns`。实装时核对任务 Run 的 agent opts 组装位置（brain/taskLoop），确保**只影响任务 Run**、boot 恢复续接 Run 同享 60。
- 明示边界（裁决原文）：60 是单次 Run 预算，不是完成承诺、不是任务总预算。

## 5. B 75% 预算 nudge（loop.ts）

- 触发：`nudgeAt = Math.ceil(maxTurns * 0.75)`；某轮开始前已消耗轮数 `=== nudgeAt` 时注入**一次**（Run 内布尔标记防重复）。
- 注入形态：**临时 system/developer 级提示**，仅作用于该轮的模型调用——不写入 `session.messages`（不污染持久化历史）、不修改原 system prompt。实现点：loop 组装本轮消息列表处追加一条 ephemeral 消息（角色与实现细节实装时定，原则=模型可见、持久化不可见）。
- 注入文本（裁决示意逐字）：

```
当前 Run 工具轮次预算已消耗约 75%，剩余约 N 轮。

请停止开启非必要的新工作线：
1. 汇总已取得的结果。
2. 优先完成未完成的核心步骤。
3. 对无法取得的数据明确标注失败或未核实。
4. 开始整理并交付阶段性或最终产出。
```

（N=maxTurns-nudgeAt，实装计算。）
- 三约束：每 Run 一次 / 不改原 system prompt 不落历史 / 不覆盖安全规则与用户明确要求（注入不改变权限与工具边界）。

## 6. D 暂缓

不实现任务级总轮数池。保留：`maxAutoResumes ?? 3`、用户可关自动续跑、任务级停止/取消、续跑状态可追溯、预算耗尽明示剩余未完成工作。观察 A+B+C+E 后的真实任务统计再议。

## 7. FIFO 出队准入重设计（GPT 竞态裁决的落地）

**裁决要点**：发送资格由 Runtime 权威决定，不由 Renderer 从 Run 事件推断；拒绝→队首保留不丢失不重复；自动续跑中的任务不被普通消息抢占；已接受的消息不因重复终态再发。

### 7.1 新增 RPC：`session.admit`

```
请求：{ sessionId }
响应：{ admit: boolean, reason: string }
```

Runtime 权威判定（brain，占用判据复用既有 `#isSessionBusy`/任务活动状态）：

| 会话/任务状态 | admit | reason |
|---|---|---|
| 无在途 Run 且无活动任务 | true | idle |
| 有在途 Run | false | run-active |
| 任务活动链等待自动续跑（checkpoint prepared/轮间空隙） | false | task-auto-resume-pending |
| 任务 paused-exhausted（等人工，无自动续跑待发） | true | task-await-manual |
| 任务 verify-required（等人工确认） | true | task-await-verify |
| 任务 completed/abandoned（终态） | true | task-terminal |

判定实现为**同步读现有状态**（无 await——与 r4.5 同锁纪律一致，保证判定与响应间无竞态窗口）。

### 7.2 渲染层出队流程（改造现 tryDequeue）

```
run 级终态 / task 终态事件到达
  → tryDequeue：队列空→返回
  → call('session.admit') 
      admit=true  → 出队 + dispatch(fromQueue)（现有：先出队再发送=已接受不会重复发送）
      admit=false → 保留队首（现有重排队首逻辑）+ reason 落 sys 行（一次性，防刷屏：同 reason 连续去重）
  → 重试时机：下一次 task 终态事件 / taskStatus 轮询观测到 admit 条件成立（6s 轮询已有，admit 查询廉价）
```

### 7.3 插队语义（用户新诉求「别死板等任务跑完」）——开放问题请 GPT 裁决

用户诉求：排队消息应在**轮间空隙**（autoResume 链的 run 边界）就被处理，而非等整个任务终态。两个语义选项：

- **S1 严格模式（7.1 表现状）**：自动续跑链期间 admit=false，消息等任务终态。任务长跑时消息滞留数十分钟。
- **S2 轮间插队模式**：空隙期 admit=true——用户 Run 占用会话，**该次自动续跑顺延**（orchestrator 占用判定拒绝续跑→重试调度），用户 Run 结束后任务再续。体验=消息在下一轮边界被任务上下文感知（模型可见任务历史+新指令，天然 steering）；代价=占用/续跑调度交错需 orchestrator 明确语义（续跑在占用释放后重试，额度不因此消耗）。

倾向：**S2**（对齐用户诉求与 Claude 式 steering 体验），但涉及 orchestrator 续跑调度语义，请 GPT 裁决；S1 作为保守回退。

### 7.4 已接受不重复发送

现实现=先出队再发送：消息离队后才 dispatch——重复终态事件不可能再触发同一消息。admit=false 保留队首。已满足裁决，测试补并发用例。

## 8. 附带备案（已落码）

- 「✓ 已授权」连续同文去重（renderer，`5abaa7c`）：allow-forever 连环自动授权不再刷屏；非连续的授权/拒绝照常显示。

## 9. 验收清单（实装后送审随附）

1. prompt 生效：10 任务金样本跑批（既有 regression/ 集）对比轮数与脚本批量率
2. nudge：恰一次、不落历史（消息条数断言）、60 轮任务在 45 轮触发
3. maxTurns 三层配置与缺省 60；普通模式仍 30
4. C 文本在续跑上下文中可见（长 goal 场景 cap 不裁掉新句）
5. admit 竞态：dequeue×autoResume 并发压力（100 次交替）零重复发送零丢失
6. S2（若批准）：插队 Run 后任务续跑恢复、额度不消耗
