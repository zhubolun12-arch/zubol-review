# ZUBOL Desktop 2.2.0 · 产品交互与页面设计基线（v1）

日期：2026-12-01 · 状态：初稿，待用户过目后冻结
依据：GPT 两份规范（《ZUBOL Desktop UX 2.0 Interaction Specification》27 节 + 《产品外壳与多模态》12 节，原文在 `D:\doc\zubol\2.1.0\新需求\2026-11-30-桌面UX2.0规范输入\`）+ 用户 12-01 实测反馈 + B3 报备归 UX 项 + 现有代码逐文件审计（本文件 §1）。
开发模式（用户定）：先基线 → UX-01/02 详细设计先行 → UX-01~06 分阶段实施、每阶段独立审查 → **不先零散改 CSS**。

---

## 0. 一页总览

| 区块 | 现状 | 目标 | 阶段 |
|---|---|---|---|
| 事件→UI | App.tsx 内联 else-if 链（258 行单体） | 单一 RuntimeStore + Reducer + Selector（事件身份/去重/乱序过滤） | UX-01 前置 |
| 导航 | Sidebar（按工作区分组的会话） | 顶部产品导航 + 左侧工作导航（新建任务/搜索/工作台/图片/定时任务/插件）+ 会话列表 + 底部状态 | UX-01 |
| 会话 | 选中/重命名/删除/搜索（已通 RPC） | +固定/归档/移动工作区/运行态/右键菜单/分时段（今天/昨天…） | UX-01 |
| 聊天区 | Markdown 渲染已落（UX-MD-01） | 编辑消息/Steer/Queue/Retry/输入历史/复制整条 | UX-02 |
| 执行可视化 | ActivityTimeline v1（T-413 批2/3） | 任务级进度（当前步骤/额度/最近动作）+工具分组+折叠+按 runId 过滤 | UX-03 |
| 权限 | 独立确认小窗（假死已修） | 权限卡体系 + 会话授权状态 + 任务控制面板（task.resume/cancel/abandon 按钮） | UX-04 |
| 结果 | 纯文本气泡 | Diff 视图/文件链接/task 卡任务名/错误详情/持久化降级态 | UX-05 |
| 壳 | 无托盘、X=关闭 | 托盘 + 关 X 最小化到托盘 + 右键菜单（打开主页面/未读悬停/关闭程序）+窗口状态持久化 | UX-01 |
| 可靠性 | 单实例 + 单实例锁 | 重连快照恢复/键盘导航/reduced-motion/虚拟化/空态 | UX-06 |

---

## 1. 现状盘点（2026-12-01 代码审计；v2.1.0 + UX-MD-01 + 快速修复之后）

### 1.1 渲染层（`desktop/renderer/src/`，共 ~1170 行）

| 文件 | 行数 | 职责 | 基线判定 |
|---|---|---|---|
| `App.tsx` | 258 | **单体**：onEvent 全量 else-if 分支、sessions/workspace/输入/composer/设置入口/权限模式循环全部内联 | 主要改造对象：拆为 RuntimeStore + 页面组件 |
| `components/Sidebar.tsx` | 114 | 会话列表按工作区分组 + 重命名/删除/搜索（RPC 已通） | UX-01 扩展为双段导航 |
| `components/ChatView.tsx` | 96 | memo 气泡 + stick-to-bottom 三态；assistant 走 MarkdownMessage | UX-02 扩展 |
| `components/chat/markdown/` | 68+44+11 | UX-MD-01（react-markdown+remark-gfm，无 raw HTML，URL 白名单，代码块复制，50ms 流式节流） | **已落**，作为安全与功能基座 |
| `components/ActivityTimeline.tsx` + `activity/react.ts` | 79+13 | T-413 批2/3 的活动时间线（ActivityStore 在 `desktop/shared/activity.ts`，零依赖可测） | UX-03 的地基 |
| `components/Dock.tsx` | 59 | 底部输入区 + 模型选择器 + 停止 + 权限模式循环 | UX-02 扩展（Steer/Queue/附件） |
| `components/SettingsModal.tsx` + `tabs/{Look,Models,Plugins,About}Tab` | 43+146+56+46+21 | 设置弹窗四页 | UX-01 归入统一设置页 |
| `theme.ts` / `presets.ts` | 33+17 | 主题 token（th）与预设 | 保留，design tokens 扩展点 |
| `types.ts` / `hooks/useZubol.ts` | 14+29 | preload 桥类型 / RPC+事件订阅 hook | UX-01 前置改造为 Store |

### 1.2 壳层（`desktop/main/index.ts` ~430 行 + preload）

已有：单实例锁、zubol:// 协议、ask 独立小窗（三重保险修复）、系统通知、`zubol:open-external`（协议白名单）、rpc 中继（ev/sessions/profiles/workspace/ready 快照）。
缺：托盘、关 X 到托盘、窗口状态持久化、未读计数、`zubol:` 之外无路由级页面（SPA 单页状态切换）。

### 1.3 已通到渲染层的 RPC 能力（设计时直接可用，无需新增 Runtime 工作）

`session.run/open/rename/delete/recap/search`、`project.open/close/list`、`profile.*`、`permission.set/decide`、`model.switch`、`mcp.set`、`app.status/shutdown`、`goal.set`、`task.create/resume/continue/cancel/abandon/status`（B3 全通，**桌面上还没有任何任务控制入口**）。

### 1.4 已确认的坑（基线必须吸收）

- 事件无身份（无 runId 过滤/去重/乱序防护）→ §4.3 统一解决。
- `session.run` 受理回执等 1.5s 受理窗口（Runtime 既有行为）→ Composer 按「已发出」乐观态处理，不等回执。
- ask 小窗竞态（已修三重保险）→ 权限卡体系沿用「拉取+补推+等待态」三件套范式。
- 渲染层无 react 测试环境 → 可测逻辑一律下沉 `desktop/shared/`（纯函数，bun 直测——activity.ts 与 markdownUrl.ts 的既有先例）。

---

## 2. 目标信息架构（外壳规范合并稿）

```
┌────────────────────────────────────────────────────────────────┐
│ 顶栏：ZUBOL ▾ · Workspace：当前项目 ▾ · 模型 ▾ · ⚙ 设置        │
├──────────┬──────────────────────────────────────┬──────────────┤
│ 左导航    │  中央工作区（按左侧入口路由切换）      │ 右侧上下文    │
│ ＋新建任务 │  · 工作台（会话聊天，默认）           │ （按需显示）  │
│ 🔍搜索    │  · 图片（P1·排期待裁决）             │ · Todo       │
│ 工作台    │  · 定时任务（P1·排期待裁决）         │ · 当前活动    │
│ 图片      │  · 插件（P1·排期待裁决）             │ · 执行历史    │
│ 定时任务  │                                     │ · 文件上下文  │
│ 插件      │                                     │ （可收起）    │
│ ──────   │                                     │              │
│ 会话      │                                     │              │
│ 固定/今天 │                                     │              │
│ /昨天/更早│                                     │              │
│ ──────   │                                     │              │
│ Workspace│                                     │              │
│ 设置      │                                     │              │
├──────────┴──────────────────────────────────────┴──────────────┤
│ Dock（保留）：模型 ▾ · 权限模式 ▾ · 输入框 · [发送/停止 ■]        │
└────────────────────────────────────────────────────────────────┘
```

判定（待用户裁决，见 §13）：**图片/定时任务/插件三个一级入口进导航但排 UX-01 之后**（v2.2.0 先落工作台+会话+托盘+设置的信息架构骨架，三个新工作区按 T-424 之后的顺序排期）——避免骨架期摊大饼。

---

## 3. 页面与交互规范要点（逐区块）

### 3.1 会话管理（UX-01）
- 分时段分组：固定 → 今天 → 昨天 → 近 7 天 → 更早；每组内按更新时间倒序。
- 右键菜单：重命名（已有）/ 固定 / 移动到 Workspace / 导出 / 删除（已有）。
- 列表项显示：标题 + 运行中态（`running` 已在 sessions 快照）+ 消息数；**运行失败态**需 Runtime 侧补会话级失败标志（归 UX-03 一起做协议增量）。
- 搜索（已有 `search.sessions`）从侧栏顶部入口进，面板式展示命中与摘录。

### 3.2 Composer 状态机（UX-02）
- 状态：`idle → streaming → (tool pending) → done`；输入区永远可输入。
- **Steer**：运行中输入 → 直发（Runtime 已支持并发拒绝时给明确报错；V1 先做「排队注入」=现有 queue 语义 + 明示「将在本轮结束后执行」）。
- **Queue**：运行中排队消息列表可视化（现有队列不可见——补一个排队条）。
- Retry：失败 sys 行上挂「重试」按钮（重发同 requestId 新 run）。
- 输入历史：↑ 键回溯本会话已发输入（本地存）。
- 不丢输入：切会话/运行中/异常时 Draft 保留（按 sessionId 存 localStorage）。

### 3.3 Activity Timeline（UX-03——「长任务干的啥也不知道」的正解）
- 三层：**任务层**（goal / 当前步骤 / 续跑额度 n/N / 状态：active·轮间空隙·paused·待核验）→ **Run 层**（每轮一条：开始/终止原因/turns/终态是否落盘）→ **工具层**（现有 ActivityTimeline 分组折叠升级）。
- 数据源：`task.status`（B3 已通）轮询或事件聚合 + 现有 ActivityStore。
- 事件按 runId 过滤过期（§4.3）。
- 右侧上下文面板默认显示：当前任务卡（有任务时）+ Todo + 最近工具活动。

### 3.4 权限与控制（UX-04）
- 权限卡沿用独立小窗（已修竞态），增：会话内「待授权」状态行（主窗口可见，即使小窗被遮）。
- **任务控制面板**（首个版本最小集）：右侧面板任务卡上三按钮——续跑（task.resume）/ 停止（interrupt）/ 放弃（task.abandon，带确认）；待核验态显式提示并带「确认风险并续跑」（acknowledgeRisk）。
- Stop/Cancel 状态机：点击 → 「中断请求已发出…」→ 到 run.failed/task.paused/任务行更新为止按钮转「停止中」；UI 不得在任何时刻显示「已停止」而 Runtime 仍在跑（对齐 GPT 验收）。

### 3.5 结果与文件（UX-05）
- task 工具卡显示任务名（goal，12-01 反馈）：`task.begin/complete` 卡片标题=goal 前 40 字（Runtime 侧 tool.started argsPreview 已含 goal，渲染层解析展示）。
- Diff 视图：write/edit 工具结果展示统一 Diff（shared/diff 纯函数已有 `diffPreview` 测试底子）。
- 错误分类卡：Provider 错误（key 失效指引已有）/Tool 错误/Runtime 错误/Persistence 错误（`terminalPersisted=false` 提示已有）四类样式统一。

### 3.6 托盘与窗口（UX-01 壳层）
- 托盘图标 + tooltip（含未读数）；**点 X → 隐藏到托盘**（首次隐藏弹一次「已最小化到托盘，右键托盘退出」提示）；托盘右键菜单：打开主页面 / 未读消息（悬停显示 N 条未读）/ 关闭程序。
- 未读计数：窗口隐藏期间到达的 assistant 完成/error/权限请求事件计数，focus/显示时清零。
- 窗口位置尺寸持久化（已有 snapshot-store 基建，补窗口状态键）。
- 关闭程序 = 真退出（走既有 EOF→优雅关停链）。

### 3.7 快捷键（ShortcutRegistry，UX-01 落注册表 + 冲突检测）
| 键 | 动作 |
|---|---|
| Ctrl+N | 新建会话 |
| Ctrl+K | Command Palette / 搜索 |
| Ctrl+B | 侧栏开合 |
| Enter / Shift+Enter | 发送 / 换行（已有） |
| Esc | 停止流式（=中断） |
| Ctrl+Shift+A | 全自动模式切换（对齐 CLI Shift+Tab 语义） |
| Ctrl+, | 设置 |

### 3.8 通知与状态反馈（UX-06 + 贯穿）
- 状态五态在主窗口常驻可见：运行中 / 等待授权 / 已完成 / 失败 / **结果未可靠保存**（terminalPersisted=false，已有提示行，升级为持久徽标）。
- Toast（系统通知）沿用 Notification：权限请求/任务完成/长任务续跑。

---

## 4. 核心架构改造（UX-01 前置，全线的地基）

### 4.1 RuntimeStore + Reducer（替换 App.tsx else-if 链）
- `desktop/shared/runtimeStore.ts`：**零依赖纯 TS**（activity.ts 先例）：`applyEvent(state, ev, meta) → state'`；渲染层 `useSyncExternalStore` 订阅 + selector。
- 事件处理从组件里全部迁出；App.tsx 只剩布局与 selector 消费。

### 4.2 事件身份与去重（§15）
- 每事件带 `{sessionId, runId?, seq}`（ev 信封已有 sessionId；runId 在 run.*/tool.* 里；seq 用既有 WS resume 的 seq——RPC 模式需 Runtime 侧补事件 seq，协议增量最小项）。
- 规则：同 (sessionId, runId) 的终态事件只认第一条；乱序的旧 Run 事件不覆盖新状态；重复事件按 (type,runId,内容 hash) 去重。

### 4.3 统一状态机（§23）
```
RunPresentation { executionStatus: idle|connecting|streaming|awaiting_tool|awaiting_permission|done|failed|cancelled
                  persistenceStatus: saved | unsaved | unknown }   // ← terminalPersisted 直连
TaskPresentation { goal | status: active|gap|paused|paused-exhausted|verify-required|completed|abandoned
                   | attempt/max | lastAction }
Connection { connected | reconnecting | offline }
```
UI 一律读 Presentation，不读原始事件。

### 4.4 IPC 增量（协议增量最小集，随阶段走）
| 增量 | 阶段 | 说明 |
|---|---|---|
| ev 帧补 seq | UX-01 前置 | 事件身份 |
| sessions 快照补「失败态/固定/归档」字段 | UX-01 | 会话列表 |
| task.* 已通；补 `task.resume` 的桌面按钮 | UX-04 | 零 Runtime 改动 |
| 托盘/窗口状态 | UX-01 | Main 本地，无 Runtime 改动 |

---

## 5. 目标组件树（新增/改造标注）

```
renderer/src/
├── app/                     # 路由与页面骨架（UX-01）
│   ├── AppShell.tsx         # 四区布局
│   ├── WorkbenchPage.tsx    # 工作台=现聊天区
│   └── pages/               # 图片/定时任务/插件（P1 排期）
├── components/
│   ├── TopBar.tsx           # 新
│   ├── SideNav.tsx          # 改造 Sidebar→双段（工作导航+会话）
│   ├── ContextPanel.tsx     # 新（右侧）
│   ├── TaskCard.tsx         # 新（UX-04 任务控制面板）
│   ├── chat/
│   │   ├── ChatView.tsx     # 保留
│   │   ├── Composer(Dock)   # 扩展 Steer/Queue/Retry
│   │   └── markdown/        # 已落（UX-MD-01）
│   ├── activity/            # ActivityTimeline 升级（UX-03）
│   └── settings/            # tabs 统一（UX-01）
├── shared 等价物 = desktop/shared/   # runtimeStore / events / diff / activity（零依赖可测区）
└── hooks/
    └── useStreamBuffer.ts   # 已落（UX-MD-01）
```

---

## 6. UX-01~06 实施切分（每阶段独立审查物=设计补充 + 代码 + 验收对表）

| 阶段 | 内容（含用户反馈归位） | 验收要点 |
|---|---|---|
| **UX-01 前置** | RuntimeStore/Reducer + 事件身份/去重/乱序 + seq 协议增量（现有行为零变化的结构重构） | 现有功能全绿；事件乱序注入测试 |
| **UX-01** | 四区骨架 + 顶栏 + 双段侧栏（会话分组/固定/右键菜单）+ 设置归位 + **托盘体系** + 快捷键注册表 + 窗口状态持久化 | 你 12-01 的托盘三条全过；快捷键无冲突 |
| **UX-02** | Composer 状态机 + Steer/Queue 可视化 + Retry + 输入历史 + Draft 不丢 + 编辑消息 | 连续对话/排队/中断不破坏会话数据 |
| **UX-03** | 任务进度可视化（任务卡/Run 层/工具层三层时间线）+ runId 过滤 + 工具并行 ID（T-413 尾账并入） | 「长任务干的啥也不知道」反例闭环：任意时刻能答「它正在干嘛/做完没有/还剩几次续跑」 |
| **UX-04** | 权限卡体系 + 会话授权态 + **任务控制面板**（续跑/停止/放弃/确认风险）+ 权限小窗竞态回归 | UI 状态与 Runtime 实际状态恒一致 |
| **UX-05** | Diff 视图 + task 卡任务名 + 文件链接 + 错误四分类卡 + 复制/导出 | 改了什么/结果如何/异常原因一眼可读 |
| **UX-06** | 重连快照恢复（T-413 尾账并入）+ 虚拟化 + 空态/加载态 + 键盘导航 + reduced-motion | 长会话/断线重连/窗口切换不破坏交互 |

---

## 7. 实现约束（铁律级）

1. **克制清单**（用户 11-30）：不为视觉引组件库；不为动画加状态管理；不重设计 Runtime；不把 Runtime 事件直接搬上屏——UI 把事件翻译成「用户能懂的执行过程」。
2. **依赖裁决先例**：功能性渲染基座可引（react-markdown+remark-gfm 已落）；视觉/高亮类第一版不引。
3. **安全边界**（md 渲染先例）：模型输出不可信——不解析原始 HTML；外链协议白名单双端校验；Renderer 不得直达系统能力（shell.openExternal 走 ipc 白名单）。
4. **可测逻辑下沉** `desktop/shared/` 纯 TS（bun 直测先例：activity.ts / markdownUrl.ts / taskEvents.ts）。
5. **状态真实 / 不虚假成功 / 不丢输入 / 操作一致**（规范 §26 原则表）。
6. **每阶段独立审查**：设计补充 → 码 → 验收对表，不过不进下一阶段。

---

## 8. 用户反馈与 B3 报备归位总表

| 项 | 归位 |
|---|---|
| 权限小窗按钮失效 | ✅ 已修（12-01，竞态三重保险）；权限卡体系归 UX-04 |
| 托盘缺失 / 关 X 最小化 / 托盘菜单含未读 | §3.6 → UX-01 |
| task 卡无任务名 | §3.5 → UX-05 |
| 长任务干的啥也不知道 | §3.3 → UX-03 |
| 聊天区 md 未渲染 | ✅ 已落（UX-MD-01） |
| 隐藏入口→开发者模式（点十几次弹；除极危删除全放权） | **待排候选**（用户令放后面）——设计上建议并入「设置里的开发者页 + 快捷彩蛋」，V2 评估 |
| session.run 受理回执 1.5s 延迟 | §3.2 Composer 乐观态 → UX-02 |
| 按 runId 过滤过期事件 | §4.2 → UX-01 前置 |
| 任务控制面板缺失 | §3.4 → UX-04 |
| boot 失败语义展示 / 启动队列等待期限 | §3.3 / §3.2 → UX-03 / UX-02 |

---

## 9. 验收总标准（用户 11-30 口谕）

新用户不看文档知道怎么开始；看得懂 Agent 在做什么；能准确控制执行；任务完成后清楚看到结果；失败/中断/恢复能被正确理解；长时间使用不因信息堆积而混乱。

---

## 10. 待用户裁决

1. **图片 / 定时任务 / 插件三个新工作区**：v2.2.0 先落骨架占位（导航可见、页面「即将到来」），还是直接排进实施（工作量大，建议 v2.3.0 起）？
2. **版本号**：本基线按 v2.2.0 编写，确认？
3. **UX-01 前置（RuntimeStore 重构）**：属结构重构、行为零变化，但触碰全部事件路径——按老规矩送 GPT 评审，还是作为内部重构随 UX-01 一起审？
4. **隐藏开发者入口**：确认放后面（V2 评估）即可。
