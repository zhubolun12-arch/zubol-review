# T433-B · W2 Runtime 适配设计评审 rev2（P1-1/P1-2 协议矛盾修正 + P2-1..P2-4 边界闭合）

- 日期：2026-12-11 · 设计基线：W1 关闭基线 **b438c95**（本轮零代码、Store 零改动——纯设计文档修订）
- 响应：GPT W2 rev1 复审（有条件通过：P1-1 reopen≠epoch 写权矛盾、P1-2 takeover 后 ready 前生命周期未定义、P2-1 候选/正式投影、P2-2 interrupted 语义、P2-3 registered 再登记证据、P2-4 对话隔离；§5 六项裁决照录采纳）

---

## 0. 本轮两项 P1 的裁决原则（先给结论）

**P1-1 裁决原则**：`reopen()` 只恢复连接；`verifyConsistency()` 只证明数据一致；二者都不证明 epoch 写权。**epoch 写权的唯一证明=显式断言 `runtime_control.active_epoch === 本脑代际`**（Store 每个写事务内已有该断言=W1 语义；ready 门额外增加一次显式读断言）。epoch 写权已失效（active ≠ 本脑代际）的 Runtime **不允许经任何连接级操作回到 ready**——写权的恢复只有一条路：**新 Store 实例重新构造（构造器身份三方校验 + takeover），且该重建是宿主级显式决策（brain 重启语义），不是 degraded 的自动恢复动作**。

**P1-2 裁决原则**：takeover 成功 ≠ Runtime 具备运行资格。takeover 后、ready 前=「已持写权的验证期」——此窗口内 Store 仅可用于**受控恢复读取与明确授权的恢复操作**；普通 Submission 写入与 Agent 调度器一律关闭；recovering 期间普通 Runtime 写入口全部关闭；显式恢复完成后**重跑完整验证链**；恢复过程中若数据库文件被更换=重新构造 Store（不得复用旧实例）。

---

## 1. 修订清单闭合对照（GPT W2 rev1 复审逐项）

| GPT 清单 | rev2 落地 | 精确位置 |
|---|---|---|
| P1-1 reopen 与 epoch 写权矛盾 | §2.1 转换表重构：degraded/unavailable 的恢复路径**按 PersistenceFailure.kind 分派**——`busy/unknown/consistency-failed`（epoch 写权未失效）→ reopen+重验 → ready 门（含 epoch 断言）；`stale-epoch`（写权已失效）→ **halted（冻结子态），reopen/一致性通过均不放行**，唯一出路=宿主级显式 reconstruct（新 Store 实例：W1.4.3 身份三方校验+takeover）→ opening 重入管线；ready 门=显式 `verifyEpochOwnership()` 断言 | §2.1、§2.3、§5 |
| P1-2 takeover 后 ready 前生命周期 | §3 验证期规则五条全采纳：Store 仅限受控恢复读取；ready 前禁普通写入与调度器；recovering 关闭普通写入口；恢复完成重跑完整验证链；换库=重新构造 Store | §3、§6 允许操作矩阵 |
| P2-1 候选/正式投影 | §4 双投影：candidateProjection（恢复协调专用，不对业务开放）→ unknown 全裁决+二次 verifyConsistency → **原子发布 readyProjection** → ready | §4 |
| P2-2 interrupted 语义 | §5.1 定案=**Runtime 恢复派生状态**（不扩展 W1 持久化 phase）；例外=rev3 接管清算落库（W1 已有语义，非 W2 新增） | §5.1 |
| P2-3 registered 再登记证据 | §5.2 证据规则：`sequence > persisted_registered_prefix` 且事件历史无该 sequence 任何行 → 从未持久化 → 可重新登记；否则保守归 interrupted 人工确认 | §5.2 |
| P2-4 对话隔离 | §5.3 `assertTaskPersistenceReady()` 统一门 + 普通对话工具面隔离四不（不触发 Submission 写入/续跑/watermark/后台持久化副作用） | §5.3 |
| §5 六项裁决 | ①六态保留+本修订 ②对话放行+隔离 ③内存审计数组 ④registered 证据补充采纳 ⑤W2.1/2/3 拆分认可 ⑥两边界记录确认——全部照录并入文 | 全文 |

---

## 2. W2-01 修订：状态机与转换表

### 2.1 六态与恢复路径分派（P1-1 修正核心）

```ts
export type RuntimePersistenceState =
  | 'opening'      // Store 构造中：打开 + 身份三方校验（库锚/外部锚/记忆）
  | 'verifying'    // 已持写权验证期：schema/一致性/unknown 裁决进行中（takeover 已完成）
  | 'recovering'   // 显式恢复进行中（一致性失败/换库重构造/人工恢复操作）
  | 'ready'        // 四要件全过：原库确认+unknown 全裁决+一致性通过+epoch 写权有效
  | 'degraded'     // 运行期持久化故障——按 failure.kind 分派恢复路径（见 §2.3）
  | 'unavailable'; // Store 不可用：打开失败/连接废弃/文件丢失/身份不匹配

// degraded 的故障分类（GPT W1.3 §4.3 采纳：固定分类，禁止按异常字符串猜状态）
export type PersistenceFailure =
  | { kind: 'stale-epoch' }                          // epoch 写权已失效 → 唯一出路=reconstruct
  | { kind: 'busy' }                                 // 锁未取得（确定性，epoch 未失效）→ reopen 路径
  | { kind: 'unknown'; operationId: string }         // 提交不确定 → reopen+resolveUnknown 路径
  | { kind: 'consistency-failed' }                   // 对账失败 → recovering（显式恢复）
  | { kind: 'store-unavailable'; cause?: unknown };  // 文件/连接亡 → reopen 路径（原库在）或 halted
```

### 2.2 转换表（唯一合法转换）

| # | 从 | 事件/条件 | 到 | 说明 |
|---|---|---|---|---|
| T1 | (构造) | 启动管线开始 | opening | Store 打开中 |
| T2 | opening | 打开+身份三方+Schema 校验成功 → takeover | verifying | **已持写权验证期**（takeover 完成） |
| T2′ | opening | 身份不一致/锚缺失/打开失败 | recovering 或 unavailable | 不 takeover（GPT P1-3：身份校验先于 takeover） |
| T3 | verifying | verifyConsistency ok + unknown 全裁决 + readyProjection 发布 | ready | 原子发布 |
| T4 | verifying | verifyConsistency 失败 / unknown 含 recovery-required | recovering | 投影不发布，写入口关闭 |
| T5 | ready | 运行期 Store 故障（按 kind） | degraded | 新 Submission 停收 |
| T6 | ready | 文件丢失/连接亡 | unavailable | 同上 |
| T7 | degraded(kind=busy/unknown/store-unavailable 且 **active_epoch===本脑代际**) | reopen 成功 + verifyConsistency ok + **verifyEpochOwnership 断言通过** | verifying | 恢复路径 A（epoch 写权未失效） |
| T8 | degraded(kind=stale-epoch) | — | degraded(持续) | **冻结子态：reopen/一致性通过均不放行**（P1-1 修正核心）；唯一出路=T9 |
| T9 | degraded(kind=stale-epoch) | **宿主级显式 reconstruct 决策**（brain 重启语义，非自动恢复） | opening | 新 Store 实例：W1.4.3 身份三方校验+takeover 恢复写权 |
| T10 | recovering | 显式恢复完成 | verifying | 重跑完整验证链（T3 全链） |
| T11 | recovering | 恢复过程中数据库文件被更换 | unavailable + 重新构造 Store | 不得复用旧实例（GPT P1-2.5） |
| T12 | unavailable | 原库文件恢复在场 | opening | reopen 只对原库（W1.4.1 create 禁令保持） |

### 2.3 degraded 恢复路径分派表（P1-1 修正核心）

| PersistenceFailure.kind | epoch 写权 | 恢复路径 | ready 条件（附加项） |
|---|---|---|---|
| busy | 未失效 | 路径 A：reopen → verifying → 全链重验 | + verifyEpochOwnership 断言 |
| unknown（提交不确定） | 未失效 | 路径 A：reopen → verifying → resolveUnknown 逐项裁决 → 全链重验 | 同上 |
| consistency-failed | 未失效（对账失败≠写权失效） | 路径 B：recovering（显式恢复/换库重构造）→ 全链重验 | 同上 |
| **stale-epoch** | **已失效** | **路径 C：本 Runtime 冻结（halted 子态）——reopen/一致性通过均不放行；写权唯一恢复=宿主级显式 reconstruct → opening（W1.4.3 身份三方+takeover）** | reconstruct 者为「新 Runtime 实例」 |
| store-unavailable（原库在） | 未失效 | 路径 A：reopen → verifying | 同 busy |
| store-unavailable（原库丢失） | 无库可断言 | 路径 B：recovering（显式恢复：备份恢复须成对含身份文件→重构造 Store→全链重验） | 恢复库的锚=原锚（身份连续性） |

**跨进程场景对齐 W2-05**：本脑代际 ≠ active_epoch 的唯一来源=另一进程已 takeover。此时旧 Runtime 永远走路径 C（冻结），**绝不通过 reopen 抢回**——GPT「旧 Runtime 已经被新 Runtime fencing，但旧 Runtime 通过 reopen 又自认为 ready」的架构缺陷在此消除：写权断言（active===own）失败即冻结，与连接健康无关。

### 2.4 epoch 写权证明的唯一形态

```ts
// ready 门与每条恢复路径的末段都必须通过（Host 调用，事务级断言已在 Store 写路径天然存在——此处为显式读断言）
verifyEpochOwnership(): StoreResult<{ activeEpoch: string; owned: boolean }>;
// 实现语义：SELECT active_epoch FROM runtime_control WHERE id=1 → owned = (activeEpoch === 本脑代际)
// W2.1 实施申报：需为 SubmissionStore 增加只读访问器 activeEpoch()——纯读取暴露、无任何行为/协议变化，
// 属 W1 冻结的「接口扩展」而非「行为修改」，已列入 §8 裁决点 7 请 GPT 确认
```

---

## 3. W2-02 修订：统一启动管线（P1-2 生命周期规则并入）

```
[阶段 0] Host 构造（state=opening）
  ├─ 库缺失且身份文件在 → fail-closed（W1.4.3 ⑥，不得覆盖身份）…… → unavailable/recovering
  ├─ 库与身份文件均缺失 → 全新安装协议
  └─ 库在 → 打开协议
[阶段 1] Store 构造（W1 冻结：身份三方校验 → Schema 深度校验+对象集合 → epoch takeover）
  ├─ 任一失败 → unavailable/recovering（构造抛错上浮）——takeover 完成者见验证期规则
[阶段 2] verifying（已持写权）
  ├─ verifyConsistency() ── 失败 → recovering（T4）
  ├─ 读投影快照 → candidateProjection（恢复协调专用，不对业务开放）
  ├─ 逐项 unknown 裁决（resolveUnknown；台账=内存审计数组）
  │    └─ 任一 recovery-required → recovering（T4）
  ├─ accepted/started 派生 interrupted（投影层，不落库——§5.1）
  ├─ 二次 verifyConsistency()
  ├─ 构建/确认 readyProjection → 原子发布
[阶段 3] ready（Agent 调度器放行；task.* 门 assertTaskPersistenceReady 通过）
```

**验证期规则**（P1-2 五条，写死）：
1. takeover 成功 ≠ ready——verifying 期间 Store 仅限受控恢复读取（projection/resolveUnknown/verifyConsistency/只读裁决）；
2. ready 前禁止普通 Submission 写入（recordInitial/transition 全部经 Host 写门拒绝）与 Agent 调度器启动；
3. recovering 状态下普通 Runtime 写入口全部关闭（Host 写门统一拒绝，错误=PersistenceUnavailableError）；
4. 显式恢复完成 → 重跑**完整验证链**（=T3 全部步骤，非增量豁免）；
5. 恢复过程中数据库文件被更换（身份锚不匹配）→ 重新构造 Store，不得复用旧实例（T11）。

---

## 4. W2-04 修订：双投影与单向重建（P2-1）

```ts
export interface SubmissionProjection {        // 只读快照结构（两者同构）
  submissions: ReadonlyArray<SubmissionRecord>;
  cursors: ReadonlyMap<string, PersistedSubmissionCursor>;
  watermarks: ReadonlyMap<string, RuntimeSubmissionWatermark>;
  activeIndex: ReadonlySet<string>;            // 非终态行索引
}

export interface SubmissionRuntimeHost {
  readonly state: RuntimePersistenceState;
  readonly projection: SubmissionProjection;   // 仅 ready 态可读=readyProjection；
                                               // verifying/recovering 态读取=candidateProjection（仅供恢复协调，Host 标记 unpublished）
  start(): Promise<void>;
  waitUntilReady(): Promise<void>;
  handleStoreFailure(failure: PersistenceFailure): void;
  reconstruct(): Promise<void>;                // 宿主级显式重构造（仅 stale-epoch 路径 C / brain 重启语义可触达）
  close(): Promise<void>;
}
```

- **candidateProjection**：verifying/recovering 期间的恢复协调数据（Host 内部 + 恢复台账消费）；对业务/task.* 不可见（Host.getProjection 在非 ready 态抛 PersistenceUnavailableError）。
- **readyProjection**：T3 全链（含二次 verifyConsistency）通过后**原子发布**（引用替换，单写者）；业务侧此后只读。
- **单向重建律**：投影更新仅两条路径=①全量重建（启动/恢复）②ready 后 durable 增量；内存永不反写持久化（Store #tx 唯一写入口）。

---

## 5. 语义边界定案（P2-2/P2-3/P2-4）

### 5.1 interrupted = Runtime 恢复派生状态（P2-2 定案）

- **派生规则**：启动投影重建时，Store 中 accepted/started（无终态后继）行 → 投影内标记 interrupted（**不落库、不写事件、不扩展 W1 phase**——GPT 倾向第一种采纳）。
- **既定例外（非 W2 新增）**：rev3 接管清算（跨代际 takeover 事务内 accepted/started → interrupted 落库+事件）为 W1 已验收语义——两处并存关系：清算=显式业务终结（有事件），派生=恢复投影标记（无持久化痕迹）。
- 派生 interrupted 行为：只读、不自动重执行、人工确认后处置。

### 5.2 registered 自动重新登记的证据规则（P2-3 定案）

**可信来源=持久化证据，非内存**（进程重启后内存 registered 已消亡）：

```
可重新登记（sequence N）当且仅当：
  ① N > persisted_registered_prefix（该 (epoch,session,client) 组的持久化消耗前缀）
  ② submissions 无 sequence=N 的行（任何相位——accepted/started 必然落库，行存在即曾持久化）
  ③ 事件历史无 sequence=N 的行（双查）
否则（任何证据缺失/矛盾）→ 保守归 interrupted 人工确认，不自动登记、不自动重执行
```

原理：registered 是纯内存态不落库；若它曾进入 accepted/started 则必有持久化行——「持久化无行」即可证明「从未进入 accepted/started」。cursors 前缀+行存在性双查=充分证据。

### 5.3 普通对话 Run 隔离边界（P2-4 定案）

- **统一门**：`assertTaskPersistenceReady()`——所有 task.* 入口与 Submission 写路径第一行调用；非 ready → `PersistenceUnavailableError`。
- **普通对话四不**：不触发 Submission 注册/状态变更、不触发长任务续跑、不触碰 watermark、不产生需落 Store 的后台副作用。
- **隔离的实现抓手**（实施约束）：task 类工具只经 task.* 门进入；普通对话工具面不含 task 工具；Agent 运行期工具调用层对 task 工具同样过门（防对话内间接调用）。普通对话可继续=持久化门只挡 task 面。

---

## 6. 各状态允许操作矩阵（GPT 交付要求）

| 操作 \ 状态 | opening | verifying | recovering | ready | degraded(halted 子态含) | unavailable |
|---|---|---|---|---|---|---|
| 普通对话 Run | ✅（不依赖持久化） | ✅ | ✅ | ✅ | ✅ | ✅ |
| task.* 新 Submission | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| Submission 写入（recordInitial/transition） | ❌ | ❌（仅受控恢复读取） | ❌ | ✅（durable 才推进内存） | ❌ | ❌ |
| 调度器（taskLoop/续跑扫描） | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| resolveUnknown 裁决 | ❌ | ✅（验证期受控） | ✅（显式恢复） | ✅（运行期 unknown） | ❌（halted 冻结） | ❌（unavailable 门） |
| 投影读取（业务） | ❌ | ❌（candidate 内部） | ❌（candidate 内部） | ✅（readyProjection） | ⚠️ 只读旧投影（冻结标记） | ❌ |
| reopen | ❌ | ❌ | ✅（显式恢复路径 B） | n/a | ✅（路径 A，附 epoch 断言） | ✅（原库在） |
| reconstruct（宿主显式） | n/a | ❌ | ✅（换库后强制） | n/a | ✅（仅 stale-epoch/brain 重启） | ✅（原库丢失恢复后） |

---

## 7. 故障恢复时序图（GPT 交付要求；两路径对照）

**路径 A（epoch 写权未失效：busy/unknown/store-unavailable）**
```
ready --(Store 故障, kind=A 类)--> degraded
  → 停收新 Submission；在途按 T421 关停语义
  → reopen()（连接恢复）
  → verifyConsistency() ok
  → verifyEpochOwnership() 断言 active===own ✓
  → verifying（全链重验：candidate→裁决→二次一致性→发布）
  → ready
```

**路径 C（stale-epoch：写权已失效）**
```
ready --(stale-epoch)--> degraded(halted 冻结)
  → reopen ✓ / verifyConsistency ✓ 均【不放行】（epoch 断言失败即冻结）
  → 唯一出路：宿主级显式 reconstruct()
      → 新 Store 实例（W1.4.3 身份三方校验 → takeover → 写权恢复）
      → opening → verifying（全链）→ ready（成为「新 Runtime 实例」）
  → 跨进程语义：旧实例永久冻结，绝不与接管者争写权（W2-05）
```

**recovering 路径（一致性失败/换库）**
```
verifying/ready --(consistency-failed / 换库)--> recovering
  → 普通写入口全关；candidateProjection 仅供恢复协调
  → 显式恢复操作（备份成对恢复[库+WAL+identity]/一致性修复）
  → 换库场景=重新构造 Store（T11）→ opening
  → verifying 全链重验 → ready
```

---

## 8. 待 GPT 裁决（W2 rev2）

1. §2.2 转换表（T7/T8/T9 三条= P1-1 修正核心：路径分派+冻结子态+显式 reconstruct）是否认可
2. §2.4 epoch 写权证明形态（ready 门显式读断言）与 **W2.1 实施申报：Store 增加只读 `activeEpoch()` 访问器**（纯读取暴露，无协议/行为变化——是否接受为「接口扩展非行为修改」）
3. §3 验证期规则五条 + §4 双投影原子发布是否认可
4. §5.2 registered 再登记证据规则（前缀+行存在+事件历史三查）是否充分
5. §6 允许操作矩阵中 degraded 的「业务只读旧投影（冻结标记）」是否允许（或一律不可读）
6. W2.1 开工确认：本 rev2 通过后即批准 W2.1（Host 状态机+管线）实施

---

## 9. 防扩张声明（承接 GPT 边界）

不修改 W1 Store（唯一例外=§2.4 申报的只读访问器，待裁决）/不引入数据库或远程服务/不恢复 JSONL Journal/不引入新持久化恢复协议/不提前接入 loop/toolExecutor/brain RPC/不做 W1.4.4。W1.4.3 复审两项边界记录维持不扩大。
