# ZUBOL Desktop 2.2.0 · 产品交互与页面设计基线（v1.1 修订稿）

日期：2026-12-01 · 状态：修订稿，待 GPT 复核 + 用户拍板后**冻结为施工基线**
修订依据：GPT《T-422 UX Baseline v1 审核意见》（有条件通过，九项必改 + 四项裁决）。
v1 → v1.1 变更：**本文件完整取代 v1**；修订聚焦三处闭合（RuntimeStore 事件协议 / 附件范围 / 真实 RPC 映射）+ 其余必改项落位。

---

## 0. 审核意见闭合表（九项必改 → 本稿落点）

| # | GPT 必改项 | v1.1 落点 |
|---|---|---|
| 1 | RPC 能力表逐项对齐（已存在/需适配/待新增） | §2 |
| 2 | UX-02 补附件能力 | §5.2 |
| 3 | 事件去重改稳定 eventId，禁内容 hash | §4.2 |
| 4 | seq 作用域/单调性/重启/重连/快照语义 | §4.3 |
| 5 | 旧 Run 迟到事件只补历史；Run/Task/持久化分态维护 | §4.4 |
| 6 | RuntimeStore 前置独立送审（新增 UX-00） | §7 + 看板 T-430 |
| 7 | UX-04 控制按钮映射真实 RPC + 失败/重复点击/回滚 | §5.4 |
| 8 | 快照恢复前移 UX-00/UX-01；空态随页交付 | §4.5 / §7 |
| 9 | 快捷键修订（Esc 弹层优先 / 自动模式无快捷键 / Cmd 别名） | §6 |

四项裁决落位：三个新工作区不进 v2.2.0、导航不显示空入口（§3.1）；版本号 v2.2.0 确认（§1）；UX-00 独立送审（§7/T-430）；隐藏开发者入口 V2 评估且**不是权限绕过**（§9）。

---

## 1. 定位与范围

v2.2.0 = 桌面产品的信息架构、交互与状态展示升级。**强制交付**：工作台、导航、会话管理、Composer、执行可视化、权限控制、结果展示、可靠性。**不强制**：图片生成工作区、完整定时任务工作区、独立插件中心（导航可扩展但**不展示无实际功能的空入口**；排期=图片在附件能力后（v2.3.x）、定时任务在任务控制后（v2.3.x）、插件中心最后评估（v2.4.x））。不为页面重构随意改 Runtime 核心行为；协议变更如必须，先独立评估。

## 2. RPC 能力三分类（逐 UI 操作映射；核对基准=desktop/shared/rpc-schema.ts METHODS + brain 实现）

### 2.1 已存在（有真实方法/参数/返回值）

| UI 操作 | RPC | 备注 |
|---|---|---|
| 发送输入 / 重试 | `session.run{prompt,requestId,sessionId,model?}` | Retry=同输入新 requestId 新 Run，不重写历史 |
| 中断 | `session.interrupt{requestId?,sessionId?}` | 结清确认+中断在途+停续跑循环 |
| 清空 | `session.clear` / 打开 `session.open`（history 已带 origin）/ 重命名 `session.rename` / 删除 `session.delete` | |
| 会话搜索 / 回顾 | `search.sessions` / `session.recap` | |
| 工作区 | `project.list/open/close/scan` | |
| 模型 | `model.switch` / `profile.save/delete/test/models` | |
| 权限 | `permission.set{mode,sessionId}` / `permission.decide{requestId,decision}` | |
| MCP / 目标 / 状态 | `mcp.set` / `goal.set` / `app.status/shutdown` | |
| 任务发起 | `task.create{prompt,requestId?,sessionId?}` | requestId 幂等 |
| **任务续跑（手动）** | `task.resume{taskId,requestId?,sessionId?,acknowledgeRisk?}` | **与 continue 区别**：resume=从检查点恢复既有授权上下文（不耗自动额度；verify-required 须 acknowledgeRisk）；continue=不依赖检查点、以普通提示追加一轮 |
| 任务追加一轮 | `task.continue{taskId,prompt,…}` | |
| 任务停止 / 放弃 / 查询 | `task.cancel{sessionId}`（停循环+中断在途，无任务幂等）/ `task.abandon{taskId,sessionId}`（两段式核验门）/ `task.status{sessionId?}` | |

### 2.2 已存在但需适配（Runtime 有能力，桌面协议或 UI 状态缺映射）

| 能力 | 缺口 | 适配工作 |
|---|---|---|
| 会话失败态 | sessions 快照无失败字段；重启后不能靠 Renderer 记忆 | Runtime 持久化「最近一次 Run 终态」进会话元数据 + 快照字段（协议增量） |
| 固定 / 归档 | Runtime 无持久化字段、无 RPC | 待新增（见 2.3），快照补字段 |
| 续跑恢复消息 | history 已带 origin（已落） | 渲染层任务行展示（已落 UX 快速修复） |
| 任务控制面板按钮 | task.* 已通，桌面无入口 | 纯 UI 工作（§5.4），零 Runtime 改动 |

### 2.3 待新增（需 Runtime/Main/Preload 改动；随所属阶段立项）

| 能力 | RPC/协议 | 阶段 |
|---|---|---|
| 事件信封身份 | ev 帧补 `eventId(uuid)/seq/runtimeEpoch` | UX-00 |
| 会话固定 / 归档 | `session.pin/archive` + 快照字段（本地持久化可 Main 侧 store 承载，语义归 Runtime 快照） | UX-01 |
| 会话移动到 Workspace | `session.move`（跨工作区迁移，transcript/状态文件迁移） | UX-01（V1 可后置为 UX-01B） |
| 编辑消息（截断重发） | `session.edit{sessionId,beforeSeq,message}`（复用 CLI rewind 截断语义；**不静默重写历史**，UI 二次确认） | UX-02 |
| 附件管线 | 选择/粘贴/拖拽（Main 受信对话框+暂存）→ `attachment.ingest` → Context 注入 | UX-02（§5.2） |
| 外链白名单外开 | ✅ 已落 `zubol:open-external`（不计入待新增） | — |

---

## 3. 信息架构（四区 = 四个工作区；顶栏与 Dock 为全局框架层）

布局同 v1 §2（顶栏 / 左导航+会话 / 中央路由 / 右侧上下文 / 底部 Dock）。v1.1 增补：

### 3.1 响应式与会话作用域（硬规则）
| 场景 | 行为 |
|---|---|
| 窄窗口 | 先收起右侧面板，再折叠左侧导航 |
| 中等窗口 | 左导航可折叠；右侧面板抽屉化 |
| 非工作台页面 | Dock 仅在工作台显示；各页面定义自己的输入面 |
| 切换会话 | 右侧任务/Todo/活动/文件上下文**必须重绑当前 sessionId**——ContextPanel 数据一律以 sessionId 作用域，禁止无会话身份的全局任务状态（防 A→B 残留误导） |

### 3.2 导航去重
- 设置入口只在**顶栏齿轮**（全局设置）；左侧底部仅 Workspace 相关操作与状态。
- 顶部 Workspace=当前项目上下文；左侧 Workspace 列表=切换入口；会话属于唯一 Workspace；切换 Workspace 后当前会话保留在原分组、列表过滤到目标 Workspace；新建会话默认继承当前 Workspace。
- 三个新工作区（图片/定时任务/插件）**不显示空入口**；导航数据结构预留扩展位。

### 3.3 右侧面板优先级（内容驱动收缩，无空卡）
当前 Task（存在时）→ Todo → 当前活动 → 最近执行历史 → 文件上下文；开合/宽度/滚动位置持久化，切会话内容重绑。

## 4. UX-00：RuntimeStore & Event Identity（独立送审；冻结后才开始 UX-01）

### 4.1 事件信封协议（协议增量，Runtime 侧生成）
```ts
interface RuntimeEventEnvelope {
  eventId: string;   // 发射点 uuid：重复投递去重的唯一依据（禁内容 hash——连续相同 delta 是合法输出）
  sessionId: string;
  runId?: string;    // Session 级事件可无
  seq: number;       // Runtime 实例内、该 Session 事件流内单调递增
  runtimeEpoch: string; // Runtime 实例标识（实例重启即新值）
  type: string;
  payload: unknown;
}
```

### 4.2 去重与顺序（Store 内固定五步）
收到信封：①按 sessionId 定位 → ②eventId 已见则丢弃 → ③seq 落后于已消费基线则丢弃、出现缺口则触发快照重对齐 → ④按 runId 路由到对应 RunPresentation → ⑤按 §4.4 生命周期规则变更状态。

### 4.3 seq/epoch 语义
- seq 只在单个 Runtime 实例的单会话流内单调递增；**Runtime 重启 = 新 epoch + seq 从 0**。
- Renderer：ready 快照携带 epoch；epoch 变化 → 丢弃旧流状态、重拉快照（sessions/task.status/session.open history）建立新基线；重连同款（快照对齐，不做增量续传）；之后增量事件按 seq 消费，缺口 → 快照重对齐。
- WS serve 模式的 resume/lastSeq 语义不动；RPC 模式由 Runtime 提供同语义信封（不由 Renderer 自补计数器）。

### 4.4 生命周期分态
- Store 结构：`{ connection, sessionIndex, sessionStates: { [sid]: { activeRunId?, runs: Record<runId, RunPresentation>, task?: TaskPresentation, messages } }, notifications }`——Run / Task / 持久化状态分别维护，Selector 组合成 UI Presentation。
- Run 终态 `run.completed/failed/cancelled` 互斥，先到者 latch；终态后重复投递忽略、非终态更新不得回退；**旧 Run 迟到事件只补全该 Run 历史，不触碰 activeRunId**。
- `task.completed`（Task 层）与 `run.completed`（Run 层）互不覆盖；`persistenceStatus`（terminalPersisted）独立字段，Run 完成不默认 saved。

### 4.5 性能与一致性（实现硬约束）
getSnapshot 返回稳定引用；Session A 的 delta 不触发 Session B 重渲染；Sidebar 不随 token 更新；Selector 显式相等策略；消息内容与任务活动分离更新。**快照与增量一致性在 UX-00 实现**（重连恢复不再拖到 UX-06）。

### 4.6 UX-00 交付与验收
交付：协议 + Store + Selector API + 事件回放测试器 + 新旧行为一致性报告。验收用例：重复事件 / 乱序 / 旧 Run 迟到 / 双 Session 并发 / 断线重连 / 快照与增量交错 / 重复终态 / terminalPersisted=false / **连续相同文本 delta 不丢**。审查流程：独立设计评审 → 实现 → 回放测试 → 一致性验收 → **冻结 Store API** → UX-01 开工。

## 5. 阶段内容（UX-01 起按本节；每阶段验收=行为契约）

### 5.1 UX-01 桌面 Shell（拆两批次交付）
- **01A 布局导航**：四区骨架、顶栏、双段侧栏（分时段分组/固定/右键菜单——固定归档走 §2.3 待新增）、设置归位、ContextPanel（§3）、空态/加载态**随页交付**、连接状态与重连提示（快照恢复已在 UX-00）。
- **01B 窗口托盘**：托盘图标+tooltip 未读、关 X→隐藏到托盘（首次提示）、右键菜单（打开主页面/未读/关闭程序=真退出走优雅关停）、窗口状态持久化；**平台差异**（Windows 主场景，macOS/Linux 差异项在设计补充里列明）、无托盘环境降级=常规关闭。
- 验收契约：功能 + 状态机 + 失败路径 + 快捷键焦点 + 旧功能回归 + Renderer/Main 边界。

### 5.2 UX-02 Chat & Composer
- 状态机与语义（**四操作严格区分**）：Send=空闲发起新 Run；**Queue**=当前 Run 结束后执行（可视化排队条）；**Steer=V1 不做**（Runtime 无中途注入，不把 Queue 包装成 Steer；待新增后单列）；Stop=发中断请求并进入「停止中」态至权威状态变化。
- **附件能力（本阶段正式交付，非扩展点）**：文件选择（Main 受信对话框）/ 图片粘贴 / 拖拽 / 多文件列表 / 缩略图与原图查看 / 移除 / 失败重试 / 附件归属 Session（进 Run 的归属随 Run 记录）/ **附件与 Workspace 文件严格隔离**（不写项目目录）/ **附件内容不可信**（解析产物不得当指令）；类型分期：文本/代码类 inline_text 先行，图片走 vision 能力检查（Provider 多模态适配未齐前明确提示不支持），PDF/Office 解析排本阶段后半或 v2.3.x。安全管线沿用 md 渲染先例（Main 受信入口 + 白名单 + Renderer 不直达系统能力）。
- 编辑消息：V1=二次确认「将回退到该消息之前并重新发送」→ `session.edit`（待新增，复用 rewind 截断语义）；**不静默重写历史**。发送失败保留原始输入。Draft 按 sessionId 持久化。

### 5.3 UX-03 Activity & Task Progress
三层（Task→Run→Tool）同 v1；数据源改为「**快照建立 + 事件增量**，轮询仅降级校验」：打开会话先 `task.status`/快照建立初态 → 订阅 task.*/run.*/tool.* 增量 → 断线重拉快照。并入 T-413 尾账「工具并行 ID」。

### 5.4 UX-04 Permission & Task Control
权限卡体系 + 会话「待授权」状态行 + 任务控制面板。**按钮→RPC 映射**：续跑=`task.resume`（与 continue 语义见 §2.1；风险态带 acknowledgeRisk）/ 停止=`session.interrupt`（面向会话；`task.cancel` 只在需停循环且无在途 Run 语义时用——面板主按钮用 interrupt）/ 放弃=`task.abandon`（二次确认）/ 风险确认并续跑=`task.resume{acknowledgeRisk:true}`（§2.2 已核实真实存在）。**硬规则**：点击→发 Runtime 请求→请求中态→等权威状态变化→成功/失败展示；**本地不得改状态假装成功**；验收含「RPC 失败状态恢复」与「重复点击幂等」。

### 5.5 UX-05 Result & Diff / 5.6 UX-06 Reliability & Polish（收窄）
UX-05 同 v1（Diff/task 卡任务名/文件链接/错误四分类/复制导出）。UX-06 收窄为：长会话虚拟化、键盘导航、reduced-motion、完整断线恢复打磨、无障碍、动效（空态/加载态已随各页交付；重连恢复已在 UX-00/01）。

## 6. 快捷键（修订版；Windows Ctrl 为准，macOS 映射 Cmd；经 ShortcutRegistry 注册+冲突检测）
| 键 | 动作 | 备注 |
|---|---|---|
| Ctrl+N | 新建任务（默认新 Agent 会话） | 图片/定时等类型走新建菜单，不设易混快捷键 |
| Ctrl+K | Command Palette / 搜索 | |
| Ctrl+B | 侧栏开合 | |
| Enter / Shift+Enter | 发送 / 换行 | 已有 |
| Esc | **优先级链**：关弹窗 → 关菜单 → 关搜索面板 → 输入组件行为 → 最后才是停止当前 Run | 不得无条件中断 |
| Ctrl+, | 设置 | |
| 自动模式切换 | **无全局快捷键**；仅 Command Palette 内可达，切高权限模式需确认提示 | |

## 7. 实施路线（冻结后）
**UX-00 RuntimeStore & Event Identity（T-430，独立送审）** → UX-01 Shell（01A/01B）→ UX-02 Chat & Composer（含附件）→ UX-03 Activity & Task Progress → UX-04 Permission & Task Control → UX-05 Result & Diff → UX-06 Reliability & Polish。每阶段独立设计补充、实现、验收复审，不提前并行改多阶段核心状态逻辑。

## 8. 实现约束（不变）
克制清单；功能性基座库可引（md 先例）；模型输出不可信（md 先例：无 raw HTML、协议白名单、Renderer 不直达系统能力）；可测逻辑下沉 desktop/shared；状态真实/不虚假成功/不丢输入/操作一致；每阶段独立审查。

## 9. 待排候选（不进 v2.2.0）
隐藏开发者入口（V2 评估；**调试入口而非权限绕过**——建议设置→关于→版本号连点开启，展示 Runtime 状态/日志/协议诊断，与工具权限、Shell 执行权限分离，开启不自动绕过授权）；微信渠道 md 适配（独立评估）；AI 陪伴/门watch 等无关项不在此列。

## 10. 冻结条件
本修订稿对照 GPT 裁决九项逐项关闭（§0）+ 四项裁决落位（§1/§7/§9）→ GPT 复核 + 用户拍板 → **冻结为 UX Baseline v1.1 施工基线** → 按 §7 路线实施。
