# UX-00 收口：渲染层 RuntimeStore 接线与一致性报告

- 日期：2026-12-02 · 提交：`b1161c9`（接线）+ 本报告 · 依据：T-430 设计稿 v1 §6/§8.3（已送审稿）
- 阶段口径：**行为零变化**——store 影子消费全部事件 + 权威镜像 + 快照水位对齐；UI 渲染读数仍走既有路径；Store 驱动 UI 的逐域切换归 UX-01A（本报告=迁移基线）
- 验证：`bun test` **797 pass / 0 fail**（84 文件，+6 一致性回放）；根 tsc 零错；desktop tsc 非 bootstrap 基线错零；`bun run build`（vite renderer + main/preload bundle）通过

## 1. 接线清单（文件 × 改动）

| 文件 | 改动 |
|---|---|
| `desktop/renderer/src/hooks/useRuntimeStore.ts`（新） | 渲染层 store 单例 + `toEnvelope` 线上载荷适配（信封字段并入事件对象→RuntimeEventEnvelope；旧运行时缺字段→undefined 跳过=向后兼容）+ `feedRuntimeEvent` 影子消费 + `applySessionSnapshot`/`applyTaskSnapshot`（session.open/task.status 回包的水位对齐，缺字段 skipped）+ `applyRuntimeAuthority`（Main 中继权威镜像换绑） |
| `desktop/renderer/src/hooks/useZubol.ts` | `ev` 分支先 `feedRuntimeEvent` 后 legacy `onEvent`；新增 `runtime-authority` 分支镜像权威 |
| `desktop/preload/index.ts` | 白名单通道 + `zubol:runtime-authority`（Notif kind 同步扩展） |
| `desktop/renderer/src/types.ts` | Notif kind 联合类型同步 |
| `desktop/renderer/src/App.tsx` | `openSession` 的 session.open 回包→`applySessionSnapshot`；`refreshTasks` 的 task.status 回包→`applyTaskSnapshot`（6s 轮询重复快照经游标守卫 no-op）——各一行，legacy 逻辑零改动 |
| `tests/runtimeStoreWiring.test.ts`（新） | 适配器 + 一致性回放 + 快照/权威六例（bun 直测零 React） |

**五步纪律落点验证**（基线 v1.2 §4.3）：useZubol 的 `useEffect` 在挂载帧同步 `w.on()` 注册（preload `ipcRenderer.on` 同步）→ App 的 session.open 首发于 `autoLoaded` effect 与用户点击，声明序晚于 useZubol 的 effect → **订阅先于快照成立**：注册前发射的事件必在快照水位内，注册后的必经订阅送达。

**数据链路**：brain `#tx.broadcastEvent`（envelopeTransport 合并 eventId/seq/runtimeEpoch/sessionId 入事件对象）→ rpcTransport `notify('ev',{event})` → Main RuntimeClient 转发 `zubol:ev` → preload 解包 `data.event` → useZubol `feedRuntimeEvent`（store 影子）+`onEvent`（legacy）。authority：Main bindRuntime 成功→`zubol:runtime-authority` 中继→渲染层 `setRuntimeAuthority` 镜像（连接绑定纪律在 Main=r4.5 架构）。

## 2. 回归基线表（App.tsx else-if 链逐行为枚举 → 影子行为对表）

| # | 事件 | 现状行为（逐行，本报告迁移基线） | store 影子行为 | 差异/裁决 | UI 切换归属 |
|---|---|---|---|---|---|
| 1 | run.started | activity dispatch；setRunning(true)+清 curTool/todos/commentaries | activeRunId=runId；runs[runId]={streaming}（清空） | 一致（running 映射=活动且未终态，测试②逐事件对表） | UX-01A |
| 2 | run.completed | setRunning(false)；terminalPersisted===false→⚠ 警示行 | latch done；persistenceStatus=saved/unsaved | 一致（警示行=UI 呈现，store 已建模该域） | UX-01A |
| 3 | run.failed / error | sys 行（同因去重）+running false | failed→latch；**error 事件不建模**（Reducer default 忽略） | 差异：错误历史建模缺位——影子层无影响；是否入 store 归 UX-01A 设计裁决 | UX-01A |
| 4 | user.prompt | origin=task-resume→任务行；else→用户气泡 | 不建模聊天流 | 差异：消息流不在 r2 签核 store 范围（签名 store 只含 Run/Task 状态）——消息建模需另立设计，本阶段 UI 不变 | UX-01A（需设计） |
| 5 | provider.text / text_delta | msgs 追加/末 assistant 合并 | runs[].tail 累积/替换 | 正常流逐事件一致（测试②）；已知差异见 #12/#13 | UX-01A |
| 6 | todo.updated | setTodos + activity dispatch | 不建模 | 差异记录 | UX-01A |
| 7 | permission.result | sys 回执行 | permission.request→awaiting_permission；result 不建模 | 差异记录（回执呈现=UI 域） | UX-01A |
| 8 | tool.started | 旁白降级 + curTool{label,state:'run'} | tools[] 追加 {name,state} | 一致（label 组装=UI 呈现，store 存原始） | UX-01A |
| 9 | tool.completed / failed | curTool state 更新 | tools 末项 state 更新 | 一致 | UX-01A |
| 10 | task.* | applyTaskEvent patch（running/sysLine）+ 任务卡刷新 | task Presentation 迁移 | 一致（taskEvents 已有独立测试 P1-3）；sysLine=UI 呈现 | UX-01A |
| 11 | （隐藏窗口期事件） | unreadRef 计数→setUnread | store.unread 存在未消费 | 保持 legacy（一致性） | UX-01A |
| 12 | 重复 eventId（重连场景） | **无防护：legacy 双写**（测试③实证 tail='aa'） | eventId 去重 | **已知差异 A=store 修复项**；现网单连接低频，影子期 UI 维持旧行为，切换即根治 | UX-01A |
| 13 | 旧 Run 迟到 delta | **无 runId 分域：并入当前气泡**（测试④实证混合两 Run 正文） | 只补 runs[runId] 自身 | **已知差异 B=store 修复项**；同上 | UX-01A |
| 14 | seq 回退/缺口 | 无防护 | stale-seq 丢弃/缓冲重对齐 | store 更严；UI 不变 | UX-01A |

新增接线行为（本卡新增，无旧行为对照）：`runtime-authority` 镜像换绑（异权威事件门口拒绝，测试⑥实证）；session.open/task.status 水位对齐与缺口自愈（测试⑤⑥）；旧运行时无信封字段→整层跳过（向后兼容，测试①）。

## 3. 一致性测试（可执行核，tests/runtimeStoreWiring.test.ts）

①适配器往返+旧运行时跳过 ②正常流 shadow vs legacy 逐事件对表（tail/running）③已知差异 A 断言（重复 eventId）④已知差异 B 断言（旧 Run 迟到）⑤快照回包形状落位+缺字段 skipped ⑥单例生产路径（feed+权威镜像+gap 自愈+轮询 no-op+异权威拒绝）

已知差异 A/B 为 **store 正确、legacy 有瑕**的方向——即切 UI 读数到 store 的动机本身；影子期两者并存（UI 输出=legacy），零行为变化成立。

## 4. UX-01A 迁移清单（本报告即基线，逐项切换逐项对表）

1. running/curTool → `useSessionRun` selector（#1/#8/#9）
2. 任务卡 taskSnap 轮询 → store task + 快照（#10；轮询可降频）
3. 终态/持久化警示行 → persistenceStatus 驱动（#2）
4. unread → store.unread（#11）
5. 消息流建模（#4/#5）——需先立设计（信封+消息 Reducer），不在现 store 范围
6. error/todo/permission.result 建模决策（#3/#6/#7）
7. 每项切换后跑 tests/runtimeStoreWiring 对应行断言（legacy 侧断言随切换移除）

## 5. 边界声明

- 本卡不动 brain/RPC 协议（信封与水位字段 r2 已落）；不动 RuntimeStore/RuntimeConnection 语义（r4~r4.6 签核态）。
- 渲染层 store 为独立实例，与 Main 侧 store 无共享状态——权威经 IPC 单向镜像；若未来收敛为单一事实源（基线记录的 Main snapshot-store 方向），归 UX-01A+ 架构决策。
- 真机人工验（TTY 之外）：切换会话/长任务/断连重启的目测回归留用户，与 v2.1.1 逐项一致为验收口径。
