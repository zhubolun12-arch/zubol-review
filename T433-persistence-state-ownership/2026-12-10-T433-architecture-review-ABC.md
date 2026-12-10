# T433 · 持久化与状态所有权架构评审：三方案对比（A 保守重构 / B SQLite+状态表+事件历史 / C 完整事件溯源）

## 0. 版本指纹与材料说明（防缓存旧版——先核对再读）

- 本文为**独立设计文档**（非源码送审），对应代码基线：`c5f98b6`（v3.6.7 journal-recovery-integrity，submission.ts=887 行，bun test 842/0）
- 探针证据：`temporary file/probe-t433-sqlite.ts`（bun:sqlite 实测脚本）+ 内联 typeof-CHECK 探针，**全部输出为真实运行结果逐字摘录**，非推演
- 本文件走**新路径** `T433-persistence-state-ownership/2026-12-10-T433-architecture-review-ABC.md`（首次使用，无 CDN 缓存历史——T432 连续 clobber 同路径曾致 GPT 读到旧版）
- 触发：用户与 GPT 讨论后拍板「做一轮架构审核，我认为方案 B 更合适」（2026-12-10 口谕）+ GPT v3.6.7 复审建议（T49-T57 与三项恢复完整性 P1 确认闭合，新发现启动边界 P1，建议 T433 三方案对比、暂缓 v3.6.8）

---

## 1. 背景与触发

### 1.1 三轮缺陷的层次分类（v3.6.5→v3.6.7，GPT 复审事实清单）

| 层次 | 实例 | 轮次 |
|---|---|---|
| 局部实现缺陷 | recover 未检查 loaded.ok；updatedAt 校验遗漏 | v3.6.5、v3.6.6(P1-3) |
| 框架边界缺陷（状态所有权/双权威） | Journal healthy + Runtime recovery-required 分裂（append unknown 未同步）；Journal healthy + 文件已损坏分裂（load 只置标志位）；**启动边界再犯**（markRecoveryRequired 后文件干净 → 新 Runtime 构造 ready 而 Journal=rr——GPT v3.6.7 复审新 P1） | v3.6.5(P1-3)、v3.6.6(P1-2)、v3.6.7(新 P1) |
| 自研持久化协议本身 | torn-tail 物理截断、双解析路径、fsync 三态、损坏分级——全部属于自研 Journal 的「数据库职责」 | v3.6.6(P1-1)、v3.6.7(P1-1/P1-3) |

**症状模式**：同一个业务状态（提交相位）在 Journal、Runtime records、Watermarks、Frozen 四处各有一份，靠 append/load/recover/restore/rebuild 多个过程维持一致——每加一个入口就要回答「Journal 落盘了吗/Runtime 更新了吗/水位动了吗/冻结了吗/崩溃留什么/谁来恢复」。三轮修复反复出现「修一个入口、另一个入口漏掉」，符合多重状态所有权的设计级根因特征。

### 1.2 T432 当前挂账（本评审的决策输入）

GPT v3.6.7 复审确认：P1-1/P1-2/P1-3（物理截断/统一隔离/共享校验）**全部闭合**。遗留两项（建议 v3.6.8，现按本评审暂缓）：

1. **P1（启动边界）**：`load()` 的 recoveryRequired 只由本次扫描决定，不看 Journal 既有 health；`#restoreFromJournalLocked()` 也不查 `journal.health()` → `markRecoveryRequired` 后文件干净时，新 Runtime 构造可得 ready 而 Journal=rr。
2. **P2（createdAt 协议）**：`encodeJournalLine` 持久化 createdAt（注释声明「恢复不得用 updatedAt 覆盖」），但 `isValidJournalRecord` 不校验 createdAt，恢复侧回退 updatedAt——协议未定死。

### 1.3 决策输入

- 用户口谕（2026-12-10）：「我认为他说的方案 B 更合适」——本文按 B 为推荐方向展开论证，但对比仍按证据走，不预设结论。
- GPT 边界约束：允许大改 Submission 持久化/状态所有权/恢复机制；不推倒 Agent 执行引擎/ToolExecutor/Session 模型/FIFO 业务要求/UI 事件协议。

---

## 2. 结论先行

**推荐方案 B**（SQLite 状态表 + 事件历史同事务 + Runtime 降级为投影），宿主=brain 单写入进程（Bun `bun:sqlite` 内置驱动，零原生依赖）。理由按证据强度排序：

1. **换型成本≈零**：submission.ts 生产侧引用面 = **0**（实测：仅 tests/ 与探针导入——子系统未集成，无生产数据，无迁移负担，可干净切换）。
2. **驱动成本≈零**：Bun 1.4.3 内置 `bun:sqlite`（探针实测 WAL/事务原子性/约束/重开持久化全绿），Electron 侧不接触 SQLite（经既有 RPC 信封消费）——无 better-sqlite3 的 electron-rebuild/asarUnpack 成本。
3. **三轮缺陷类的结构性消解**：torn-tail 物理修复、双解析路径、双 health 同步、损坏分级——全部是自研持久化层自造的职责。SQLite 的 WAL 恢复把这些转给上游成熟实现；「unknown 提交」在下次打开时可证收敛（行在=已提交/行不在=未提交），**不再存在需要我们物理修复的损坏文件**。
4. 用户方向 B + GPT 倾向 B 一致。

**否决 C**（完整事件溯源）：当前聚合只有单一实体（Submission）×7 相位，B 的「状态表+不可变事件历史」已覆盖审计与恢复需要；C 引入事件版本/快照/重放幂等，复杂度无对应收益（GPT 引 AWS 指南同判断）。

**A（保留 JSONL 重构所有权）为保守备选**：本轮三个 P1 修完后，JSONL 层自身的数据库职责（校验和/截断/损坏分级/三态 fsync）仍是长期维护面；若 B 被否决，回补丁路线 v3.6.8（见 §11）。

**前提条件（B 的边界）**：持久化必须保持**单写入进程=brain（Bun）**。若未来要求 Electron 主进程直写 DB，需重新评估 better-sqlite3 路线（electron-rebuild + asarUnpack，见 §3.3）。

---

## 3. 前置可行性验证（真实探针，非推演）

### 3.1 运行环境与依赖面（实测）

- Bun 版本：**1.4.3**（package.json engines `>=1.1.0`）；`bun:sqlite` 为运行时内置模块，零 npm 依赖
- 现有 sqlite 相关依赖：**无**（package.json 无 better-sqlite3/sqlite3/sql.js）
- submission.ts 生产引用面：`grep -rln "shared/submission"` → 仅 `desktop/shared/submission.ts` 自身 + `tests/submission.test.ts` + 探针脚本。**零生产调用方**——未集成（loop/toolExecutor/brain/RPC 接线是 GPT 明令的下一集成轮内容，尚未开始）

### 3.2 bun:sqlite 探针结果（`probe-t433-sqlite.ts` 真实输出逐字摘录）

```
unique-violation: UNIQUE constraint failed: submissions.runtime_epoch, submissions.session_id, sub
CREATEDAT-GUARD: NOT ENFORCED (BUG)
phase-violation: CHECK constraint failed: phase IN ('registered','accepted','started','completed'
contiguous-prefix projection: {"registered":3,"accepted":3}
rollback-atomicity (orphan events must be 0): 0
journal_mode = {"journal_mode":"wal"}
synchronous = {"synchronous":2}
rows = [r1/seq1/accepted/111, r2/seq2/accepted/222, r4-badts/seq3/accepted/"not-a-number"]
reopen rows = {"n":3}
PROBE-OK
```

解读：
- **事务原子性**：事务内第二条语句失败 → 第一条（事件插入）不残留（orphan=0）——「状态表+事件表同事务」边界成立
- **UNIQUE(epoch,session,client,sequence)**：重复 sequence 数据库层兜底（协议层检测之外的第二道闸）
- **CHECK phase 枚举**：非法相位无法落库
- **连续责任前缀投影可用一条 SQL 计算**（ROW_NUMBER 窗口函数）——`rebuildWatermarks` 语义（registered/revoked 中断前缀、空洞即止）在 SQL 形态成立
- **真发现（抓到我在内的想当然）**：`created_at INTEGER` 列收下了文本 `'not-a-number'`——SQLite 类型亲和性不拒非数值文本。**P2 不能只靠列类型，必须显式 `CHECK(typeof(created_at)='integer' AND created_at>0)`**

### 3.3 typeof-CHECK 补充探针（内联，真实输出）

```
rejected-text: CHECK constraint failed: typeof(created_at)='integ
rejected-null: NOT NULL constraint failed: t.created_at
rejected-float: CHECK constraint failed: typeof(created_at)='integ
valid rows: [{"a":"ok","created_at":111,"updated_at":222}]
```

→ 文本/NULL/浮点全拒、整数通过。**P2（createdAt 协议）在 schema 层闭环，探针已证**。

### 3.4 宿主归属与 Electron 侧

- 单写入者=brain 进程（Bun）：T421 已确立 brain 持有 taskLoop/busyRunId/`task.*` 租约，桌面经 rpcApp stdio 消费——SubmissionService 天然落位 brain 进程，SQLite 只需在 Bun 下可用（§3.2 已证）
- Electron/Renderer：零 SQLite 依赖（经既有 RPC 事件信封消费投影；T431 RuntimeStore 已是「消费侧事件回放」形态，不受影响）
- 备选成本记录：若未来要求 Electron 主进程直写 → better-sqlite3 + electron-rebuild（ABI 对齐）+ asarUnpack——**明确不做，除非单写入进程架构被推翻**

---

## 4. 三方案机制概述

| | A：JSONL 保留+所有权重构 | B：SQLite+状态表+事件历史（推荐） | C：SQLite+完整事件溯源 |
|---|---|---|---|
| 持久化真相 | 自研 JSONL（校验和/fsync/截断/损坏分级自持） | SQLite（WAL+synchronous=FULL）：`submissions` 当前态 + `submission_events` 不可变历史，**同事务提交** | 同 B，但状态完全由事件重放派生（+快照/版本机制） |
| Runtime 地位 | 内存权威之一（与 Journal 双权威，靠同步纪律维持） | **可重建投影**（open 时单读事务重建 records/水位/interrupted 派生） | 投影=事件重放产物 |
| 恢复机制 | 自研恢复事务（#scanJournal+物理截断+重校验，v3.6.7 已实现） | SQLite 打开即恢复（WAL）；投影重建=SQL 读；`Runtime.recover`≈reopen+rebuild | 重放+快照对齐+版本迁移 |
| health 模型 | Journal health + Runtime restoreState 双状态，需同步纪律（三轮缺陷之源） | store 打开结果 + 事务结果——无第二份持久化 health；事务失败≠状态分裂（原子回滚） | 同 B |
| 三态语义 | durable/not-written/unknown 自判（write/fsync 结果推断） | COMMIT 成功=durable；约束/语句失败=确定性拒绝（无歧义）；COMMIT 报 IOERR=unknown→**下次打开由 WAL 裁决收敛** | 同 B |
| 本轮工作量 | 小（v3.6.8 两点补丁，GPT 已给方案） | 中（存储层替换+测试分层重写，业务协议层保留，§8 量化） | 大（+重放框架/快照/版本） |
| 长期维护面 | 自研持久化协议持续为业务开发与测试负担（GPT 判断） | schema 迁移与备份策略（标准工具链，风险外部化） | 事件版本管理负担 |

---

## 5. 九问矩阵（GPT 复审问题 × 三方案）

| # | 问题 | A：JSONL 重构 | B：SQLite（推荐） | C：完整 ES |
|---|---|---|---|---|
| 1 | 崩溃发生在任意状态转换位置，如何恢复？ | 自研恢复事务：重启扫描→torn 截断→重放收敛 accepted/started→interrupted（v3.6.7 已实现，v3.6.8 再补启动边界 health 检查） | SQLite WAL 打开即恢复任意中途写入；打开后投影重建：`accepted/started` 无终态→interrupted（保守不重放，既定策略）；不确定 COMMIT 在打开时可证收敛（行在/不在） | 重放+快照；崩溃点后事件的有效性判定需要版本机制 |
| 2 | 业务状态已变但执行未被正确调度？ | 与现状同：started 落盘成功但进程崩溃→interrupted 派生，人工确认后处置（既定保守策略） | 同左（策略不变）：start 事务已提交但进程亡→重启投影=started 无终态→interrupted，不自动重执行 | 同左，但重放侧需防「事件重放误触发调度」 |
| 3 | 可能重复执行？ | 防重放=accepted fsync 先于 executeRun（既定）+phase 分派终态只读 | 同左，策略不变；**start 事务原子**（phase 推进与事件同事务）消除了「状态改了、历史没记」的窗口 | 重放幂等是必要条件（额外负担） |
| 4 | 可能丢失 FIFO 顺序？ | 严格连续序列校验（registeredWatermark+1）在内存层 | `UNIQUE(epoch,session,client,sequence)` 数据库层兜底（探针实证）+内存层校验保留 | 事件序号管理自持 |
| 5 | 两个 Runtime 实例同时写入？ | **无保护**（JSONL 并发追加会交错成损坏行——真实风险） | SQLite 文件锁+BUSY 序列化（数据库层保证）；架构上单写入进程使两实例不存在，DB 锁是额外保险 | 同 B |
| 6 | Session 关闭/应用退出/系统崩溃？ | JSONL 已 fsync 行存活；torn 尾走恢复事务 | WAL 跨进程死亡存活，下次打开 checkpoint；投影重建策略同既定 | 同 B |
| 7 | 迁移失败怎么办？ | 不适用（原地演进） | **不适用**：子系统未集成、无生产数据（实测引用面=0）；若未来需要，一次性导入脚本（读 JSONL→事务写入）为独立工具，失败可重跑 | 不适用同左；事件版本迁移是长期义务 |
| 8 | 通知/副作用因事务重放而重复？ | 副作用仅在 startSubmission durable 后由进程内流程触发；投影重建不触发执行（interrupted 派生=不自动重放，既定） | 同左（事件表仅审计与投影源，不驱动副作用）；历史可追溯是新能力（三轮争议的「证据保留」获得结构支撑） | 重放触发副作用需额外门控（负担） |
| 9 | 自动化故障注入？ | fs DI（FaultFs）字节级注入——粒度最细 | **诚实地带**：丢失 FaultFs 字节级注入；替代=Store 接口 mock（返回 unknown/拒绝）+约束注入（探针式）+SQLite 自身恢复信任上游（§7.6） | 同 B + 重放故障面更大 |

---

## 6. 状态所有权表（GPT §3 落地版）

| 状态 | 现状归属 | B 目标归属 |
|---|---|---|
| Submission 业务 phase | JSONL + Runtime 双份（append 后内存推进/候选记录模式） | `submissions.phase`（事务内唯一变更点）；Runtime 内存值=投影 |
| requestId 幂等 | identityKey 内存 Map + journal 边界校验 | PRIMARY KEY(epoch,session,client,request_id) 数据库约束 |
| sequence/FIFO | 内存水位 + append 边界校验 | UNIQUE(epoch,session,client,sequence) + 内存水位投影 |
| 双水位（registered/accepted） | rebuildWatermarks 纯函数（连续前缀） | 同语义 SQL 投影（探针已验）+内存缓存 |
| 持久化健康 | Journal `#health` + Runtime `#restoreState` 双份同步（缺陷温床） | store 打开状态（open-ok/unavailable）单一事实；事务失败=操作失败，不产生分裂态 |
| 冻结（frozen） | 防执行隔离（同时承担持久化不确定隔离） | **语义收窄**：仅业务级隔离（终态不确定的提交在 reopen 裁决前禁副作用）；不再承担持久化隔离职责 |
| runtimeEpoch fencing | Runtime 内存权威 | 保留（业务协议，与存储无关） |
| UI 活动状态 | Renderer（T431 RuntimeStore） | 不变（消费投影，经 RPC 信封） |
| Agent 是否执行中 | Agent 执行生命周期 | 不变 |
| 存储不可用 | 散落在三态返回+health 同步链 | Persistence Service（store.open 失败→recovery-required，单一入口） |

**「不要让 Runtime.ready 代表数据库健康」的落地**：ready 的定义收窄为「投影已重建且 store 可写」；store 打开失败或致命 IO → recovery-required（唯一入口 reopen/recover）。

---

## 7. 方案 B 具体设计

### 7.1 Schema（DDL 全文，探针已验关键约束）

```sql
CREATE TABLE submissions (
  runtime_epoch TEXT    NOT NULL,
  session_id    TEXT    NOT NULL,
  client_id     TEXT    NOT NULL,
  request_id    TEXT    NOT NULL,
  sequence      INTEGER NOT NULL CHECK (typeof(sequence)='integer' AND sequence >= 1),
  text_sha256   TEXT    NOT NULL CHECK (length(text_sha256) = 64),
  phase TEXT NOT NULL CHECK (phase IN ('registered','accepted','started','completed','failed','revoked','interrupted')),
  run_id TEXT,
  fail_reason TEXT,
  created_at INTEGER NOT NULL CHECK (typeof(created_at)='integer' AND created_at > 0),  -- P2 闭环：必填+整数（探针已证 text/null/float 全拒）
  updated_at INTEGER NOT NULL CHECK (typeof(updated_at)='integer' AND updated_at > 0),
  PRIMARY KEY (runtime_epoch, session_id, client_id, request_id),
  UNIQUE (runtime_epoch, session_id, client_id, sequence)
) STRICT;
CREATE TABLE submission_events (
  event_id INTEGER PRIMARY KEY AUTOINCREMENT,
  runtime_epoch TEXT NOT NULL, session_id TEXT NOT NULL, client_id TEXT NOT NULL, request_id TEXT NOT NULL,
  sequence INTEGER NOT NULL,
  from_phase TEXT, to_phase TEXT NOT NULL,
  payload TEXT,            -- JSON：runId/failReason
  created_at INTEGER NOT NULL CHECK (typeof(created_at)='integer')
) STRICT;
CREATE TABLE runtime_metadata (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL      -- 当前 epoch / 快照元数据
) STRICT;
```

（`STRICT` 表=严格类型模式，与 typeof CHECK 双保险；identity 六字段结构校验保留在协议层 `isValidIdentity`，数据库层只兜关键字段。）

### 7.2 事务边界规范（每状态转换=一个事务）

```
BEGIN IMMEDIATE
  → 协议层校验（isLegalJournalPhase 等共享函数保留——事务前校验，违例=确定性拒绝，不等落盘才失败）
  → UPDATE/INSERT submissions（当前态）
  → INSERT submission_events（历史）
COMMIT  → 成功：durable（synchronous=FULL 下 WAL 已 fsync）→ 内存投影推进
```

- **事件与状态同事务**（GPT 核心要求）：不存在「事件写了状态没更/状态更了事件没写」
- `BEGIN IMMEDIATE`：写事务开始即取写锁，串行写入者语义由 DB 保证
- registered（仅内存 pending）**不写库**——持久化起点=accepted|revoked 语义原样保留（isLegalPersistenceStart 继续作为事务前校验）

### 7.3 三态语义映射（与 JSONL 版对齐）

| JSONL 三态 | B 下形态 | 恢复收敛 |
|---|---|---|
| durable | COMMIT 无错返回 | 无需恢复 |
| not-written（可证零变更） | 约束违例/语句失败（确定性拒绝——比 JSONL 的推断更干净：无歧义） | 无需恢复 |
| unknown（写/fsync 结果不确定） | COMMIT 报错（IOERR/FULL）或进程亡于提交窗口 | **下次打开由 WAL 裁决**：行在=已提交、行不在=未提交——不需要我们修复任何文件；运行中处理=该提交冻结（业务隔离）直至 reopen 重投影 |

→ **P1-1 bug 类（torn 写物理修复）整体消失**；P1-2 类（双 health 分裂）由「无双 health」消失；P1-3 类（双解析）由「schema 单点校验+共享事务前校验函数」消失。

### 7.4 投影重建（Runtime 构造/recover）

```
store.open() 失败 → recovery-required（唯一恢复入口=reopen+重建）
打开成功 → 单读事务：
  SELECT * FROM submissions（当前态全量）
  → accepted/started 无终态 → interrupted（派生，不自动重放——既定保守策略不变）
  → 连续责任前缀水位（§3.2 窗口函数 SQL，或内存 rebuildWatermarks 语义等价实现）
  → Runtime ready（投影可用）
```

- `Runtime.recover()` 变形为：reopen store + 重投影（recovery-required 态专用，业务入口拒绝逻辑不变）
- v3.6.7 新 P1（启动边界 health）**结构性消解**：无第二份持久化 health 可分裂；store.open 结果即健康

### 7.5 保留清单（GPT 边界：不推倒的部分）

- 相位状态机：LEGAL_TRANSITIONS / isLegalTransition / isLegalPersistenceStart / isLegalJournalPhase（改名 isLegalTransitionTo 之类即可）——事务前校验共用
- startSubmission phase 分派（registered 完整启动/accepted 补写/终态只读不可复活）
- runtimeEpoch fencing、严格连续序列（内存层）、冻结门三入口、ALS Session 串行执行器
- interrupted 派生不自动重放、ExecutionProgress/judgeExecutionOutcome 三链路判定器（GPT 已审闭合部分原样保留）
- FinalizeResult 三态出口 + onFinalize 异常隔离（#emitFinalize）

### 7.6 测试策略与诚实地带（如实声明）

- **丢失**：JournalFsOps/FaultFs 字节级故障注入（open EIO/零进度/fsync EIO/truncate 失败）——JSONL 特有
- **替代**：①Store 接口 mock（可控返回确定性拒绝/unknown——三态业务语义仍可测）；②约束注入=探针式真断言（UNIQUE/CHECK/STRICT 拒绝路径，部分已验）；③SQLite 自身崩溃恢复**信任上游**，不重测（信任边界转移，如实声明）；④可选：真崩溃测试（杀进程后重开验证收敛）在本机可手测，不进自动套件（Windows CI 限制）
- Runtime 业务协议测试（串行仲裁/分派/fencing/冻结/终态候选模式）随 Store 适配层保留，预计重写面见 §8

---

## 8. 影响半径量化（真实计数）

**代码（submission.ts=887 行，行区间实测）**：

| 区块 | 行区间 | 规模 | 处置 |
|---|---|---|---|
| JournalFsOps/defaultFsOps/encodeJournalLine/lineSum | ~173-252 | ≈80 行 | 删除（Store 适配层替代） |
| SubmissionJournal 类（含 #scanJournal/恢复事务） | 253-547 | ≈295 行 | 删除（≈150 行 SubmissionStore 替代：open/事务/投影查询） |
| rebuildWatermarks | 548-603 | ≈56 行 | 语义等价保留（内存投影计算；SQL 版备选） |
| SubmissionRuntime | 604-887 | ≈283 行 | 保留+适配（append 调用改 store 事务；#enterRecoveryRequired 简化为 store 致命错专用） |
| ExecutionProgress/judge 三链路 | 115-172 | ≈58 行 | 原样保留 |
| 共享校验函数/类型 | 其余 | — | 保留 |

→ 净变化估算：**删除 ≈375 行自研持久化层，新增 ≈250 行（Store 适配层+DDL+投影）**；文件总体瘦身 ~150 行且不再含任何「物理损坏修复」代码。

**测试（28 块，分层计数实测）**：

| 层 | 块数 | 处置 |
|---|---|---|
| Journal/存储层（journal load/持久化起点/T37/T39/T47/T58/T58-b/T59/T60/T36/T35） | ≈11 | 重写为 Store 层等价（多数变简单：损坏修复类整段删除，换成约束断言） |
| Runtime 业务协议（链路一二三/冻结原子性/严格序列/T33/T34/T38/T41/T42/T44/T45/T46） | ≈14 | 保留+Store 适配（断言语义不变） |
| 纯函数/类型（isValidIdentity/键编码×2/T43 前缀表/T40） | ≈4 | 原样保留 |

---

## 9. 迁移路径

- **零迁移**（决定性条件）：Submission 子系统未集成进产品（§3.1 实测引用面=0），无生产 JSONL 数据；测试夹具可弃
- 备选（未来若已有数据）：一次性导入工具（读 JSONL → 逐记录事务写入 `submissions`+`submission_events`；校验和行跳过留痕）——独立脚本，失败可重跑，不阻塞主线
- JSONL 代码删除不留兼容层（修 bug 严禁自行兼容原则：单一口径）

---

## 10. 工作量与风险

| 项 | 估算 | 说明 |
|---|---|---|
| SubmissionStore + DDL + 投影 | 1 个工作单元（~1 天） | 探针已覆盖最难部分（窗口函数投影/typeof CHECK/事务原子性） |
| Runtime 适配 | 0.5 单元 | append 调用改事务；health 模型简化 |
| 测试分层重写 | 1 单元 | §8 分层；业务协议断言语义不变 |
| 全量回归+材料+GPT 评审 | 0.5 单元 | 集成轮前完成 |
| 主要风险 | — | ①bun:sqlite 同步 API 与既有 async 调用链的衔接（appendAndSync 链式队列改为同步事务调用，调用面收窄）②Windows 下 WAL 文件句柄占用（-wal/-shm 与备份策略）③故障注入粒度下降（§7.6 如实声明，GPT 验收） |

---

## 11. T432 挂账处置（两条路线的条件分支）

| 若采纳 B（推荐） | 若否决 B（回 A 补丁路线） |
|---|---|
| v3.6.8-P1（启动边界 health 分裂）**结构性消解**——无双 health | 按 GPT 方案：load() 返回 `recoveryRequired = this.#health.status !== 'healthy'`；#restoreFromJournalLocked 增加 `journal.health().status !== 'healthy'` 防御检查；补 GPT 指定两测试（隔离+干净文件→Runtime 构造 rr；真实 unknown 后第二 Runtime 不 ready） |
| v3.6.8-P2（createdAt 协议）= schema `CHECK(typeof='integer' AND >0)`，探针已验 | `isValidJournalRecord` 增加 createdAt 有限数值校验（未集成无历史数据，可直接收紧，无兼容负担） |
| SubmissionJournal 测试矩阵（损坏修复类）整体退役 | 继续维护 |

---

## 12. 待 GPT 裁决清单

1. **路线拍板**：B 是否通过（本文推荐 B；用户口谕倾向 B）；C 是否随本评审一并否决
2. **宿主边界确认**：持久化单写入进程=brain（Bun/bun:sqlite）、Electron 零直写——是否符合其对「Serialized Writer」层的定义
3. **freeze 语义收窄**接受度：冻结仅保留「终态不确定的业务级隔离」，持久化隔离职责移交 store（现三态+全局隔离语义随之简化，是否视为语义回退）
4. **测试策略**：失去字节级故障注入、换 Store mock+约束断言+信任 SQLite 上游恢复——该诚实代价是否可接受
5. **若拍板 B**：T432 §7 补丁线正式冻结于 v3.6.7（c5f98b6，842/0，三项恢复完整性 P1 已闭合）挂账移交 T433 实施线；v3.6.8 不再出稿
