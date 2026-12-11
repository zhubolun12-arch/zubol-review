# T433-B · W2 Runtime 适配设计评审（GPT 六部分 + 两条边界记录）

- 日期：2026-12-11 · 设计基线：W1 关闭基线 **b438c95**（Store 34/34，全量 876/0）· 本轮性质：**纯设计评审，不写实现代码**——通过后进入 W2 实施（Store 零改动，仅新增 Runtime 适配层）
- 响应：GPT W1.4.3 终验（W1 正式关闭+W2 开工批准+六部分 W2 首轮要求+两项非阻断边界）

---

## 1. W2 范围声明（边界先行）

**W2 做什么**：把 SubmissionStore（W1 冻结产物）接入 Runtime 生命周期——启动恢复状态机、启动顺序管线、unknown 裁决消费、投影单向重建、epoch 失效处置、启动/运行期失败分离。

**W2 不做什么**（承接 GPT 红线）：
- Store 零改动（W1 冻结：DDL/触发器/三态分类/身份锚/对象集合校验全部不动）；
- 不把 JSONL Journal 的恢复协议搬进来；
- 不进入 loop/toolExecutor/brain RPC 的功能集成轮（W2 只建 Runtime↔Store 的持久化边界，Agent 调度器接线是 W3+）；
- 不为 Store 增加任何新的防御层。

**新增代码面**：唯一新增模块 `desktop/shared/submissionRuntimeHost.ts`（Runtime 持久化宿主：状态机+启动管线+恢复协调，预估 ~300 行）+ 对 `desktop/shared/submission.ts` 的 SubmissionRuntime 构造注入适配（接口化，Store 实现该接口——不修改 W1 冻结的 Store）+ 对应测试 `tests/submissionRuntimeHost.test.ts`。

---

## 2. W2-01：启动恢复状态机（RuntimePersistenceState）

采用 GPT 给定的六态联合，逐态定义进入/退出条件与允许动作：

```ts
export type RuntimePersistenceState =
  | 'opening'      // Store 构造中：Database 打开 + 身份三方校验（库锚/外部锚/记忆）
  | 'verifying'    // Schema 校验（构造器内完成）+ epoch takeover + verifyConsistency
  | 'recovering'   // 需要/正在显式恢复：身份不匹配、一致性失败、unknown 未裁决
  | 'ready'        // 四要件全部通过：原库确认+unknown 已裁决+一致性通过+epoch 写权有效
  | 'degraded'     // 运行期持久化故障：已 ready 后 Store 返回 unknown/busy/rejected(一致性)
  | 'unavailable'; // Store 不可用：打开失败/连接废弃/文件丢失
```

**转换表**（唯一合法转换；任何表外转换=实现 bug）：

| 从 | 事件 | 到 | 副作用 |
|---|---|---|---|
| (构造) | 进入 opening | opening | Store 构造启动 |
| opening | 打开成功（库文件在） | verifying | — |
| opening | 打开失败（CANTOPEN/权限） | unavailable | 关闭连接，抛错上浮 |
| opening | 身份三方不一致/缺失 | recovering | **不 takeover**；构造失败 |
| verifying | takeover 成功 + verifyConsistency ok + unknown 全裁决 | ready | 恢复投影 |
| verifying | verifyConsistency 失败 | recovering | 恢复投影不建立 |
| recovering | 显式恢复完成（备份恢复/一致性修复+裁决完成） | ready（经重验） | 重跑 verifying 校验链 |
| ready | 运行期 Store unknown/busy/一致性失败 | degraded | 停止接受新 Submission；在途 Run 待定 |
| ready | Store 不可用（文件丢失/连接亡） | unavailable | 同上 |
| degraded/unavailable | reopen 成功 + verifyConsistency ok | ready（经重验） | — |
| degraded/unavailable | 恢复失败 | recovering | — |

**不变式**：`ready` 的充要条件=四要件（GPT W2 红线原样）：①确认使用原持久化数据库（身份三方一致）②unknown 已可靠裁决（resolveUnknown 全覆盖）③verifyConsistency 通过 ④epoch 写权有效（takeover 后无 stale）。任何一要件破坏即离开 ready，且**只能经重验回到 ready**。

---

## 3. W2-02：统一启动顺序（管线与 Agent 调度器门）

```
Runtime 创建
    ↓
打开 SQLite Store（构造器：身份三方校验先于 takeover —— W1.4.3 语义）
    ↓                                    ├─ 失败 → unavailable（构造抛错）
验证 DB UUID = 外部 identity UUID          │
    ↓（构造器内已完成，Host 校验读取确认）  │
执行 Schema 校验（Store 构造器内：列/FK/UNIQUE/STRICT/指纹/对象集合）
    ↓
执行 epoch takeover（Store 构造器内：CAS+清算）
    ↓
verifyConsistency()（Store 方法，Host 调用）
    ↓                                    ├─ 失败 → recovering（恢复投影不建立）
恢复 Submission 投影（projection() → SubmissionRuntime 内存态）
    ↓
处理 interrupted / unknown（对每个 accepted/started 派生行 + 孤儿裁决）
    ↓
Runtime ready（beginPersistenceGate.end()——Agent 调度器在此前不得启动）
```

**与既有 brain 启动闸门的接线**（T421 beginBootGate 语义复用）：持久化门（`persistenceGate`）与既有 bootGate 串联——Agent 调度器（taskLoop 首轮/续跑扫描）在 `persistenceGate.wait()` 完成前不启动；持久化失败=gate 永不放行（unavailable/recovering 终态），brain 降级为拒绝 Submission 类 RPC（`task.*` 返回 persistence-unavailable），**非持久化能力（普通对话 Run）按产品语义决定是否放行——设计裁决点 §8-3**。

---

## 4. W2-03：unknown 操作恢复（裁决消费行为表）

Store 裁决（W1.4.2 三证据链）→ Runtime 消费行为：

| Store 返回 | Runtime 行为 | 任务状态机效果 |
|---|---|---|
| committed（record-initial） | 恢复已提交状态：该 Submission 按 committed 相位进入投影 | 不重复写入；若相位=accepted/started → 进入 interrupted 处置流程（不自动重执行） |
| committed（transition） | 同上，按 to_phase 进入投影 | 不重复写入 |
| not-committed | 该操作无持久化证据 → **按任务状态机决定是否允许重新提交**：registered（纯内存态）→ 自动重新登记合法；曾 accepted/started 且证据缺失 → 保守归 interrupted 人工确认，**不自动重放** | 见左 |
| recovery-required | 停止相关任务；submission 冻结；进入 recovering | **绝不自动降级为 not-committed**（GPT 红线） |
| store-unavailable | 禁止执行与持久化相关的任务（task.* 全拒）；Runtime=unavailable | 同左 |

**启动期 unknown 全量裁决**：ready 前，Host 对投影中每个非终态行（accepted/started 派生 interrupted）+ 每个运行期 unknown 冻结行执行 `resolveUnknown`，结果计入恢复台账（审计）；任何 recovery-required → 不进 ready。

---

## 5. W2-04：Runtime 投影单向重建（SQLite 唯一持久化真相）

- **投影内容**（全部由 `store.projection()` + 事件历史单向重建）：Submission 相位表、双水位（persisted 前缀推导 RuntimeSubmissionWatermark）、活跃任务索引（非终态行）。
- **单向律**：内存投影只允许两条更新路径——①启动/恢复时从 Store 全量重建；②ready 态下 Store 事务 durable 返回后的增量推进（候选记录模式：durable 才推进内存）。**不存在**从内存反写持久化的第二条真相路径（Store 是唯一写入口——#tx 唯一事务入口已在 W1 验收）。
- **重算校验**：每次全量重建后执行 `verifyConsistency`（cursor 对账+事件链+FK 检查）——失败不建立投影。

---

## 6. W2-05：epoch 失效立即停止旧 Runtime

- Store 层（W1 已有）：旧 epoch 写事务=stale-epoch 拒绝（事务内 fencing，无副作用）。
- Runtime Host 层（W2 新增）：任一写返回 stale-epoch → Host 立即：①停止接收新 Submission（三入口拒）②停止相关调度（taskLoop 本轮扫过该 Submission）③在途 Run 按 T421 关停语义处理 ④**禁止用重连绕过 fencing**（reopen 只恢复连接，epoch 写权必须经显式 takeover——构造器语义，reopen 无 takeover）。状态→degraded。
- 跨进程接管（新 Store 实例构造=新 brain）由 W1.4.3 构造协议保证（新进程要么身份一致地接管，要么 fail-closed）。

---

## 7. W2-06：启动失败与运行期失败分离

| | 启动阶段（ready 前） | 运行阶段（ready 后） |
|---|---|---|
| 失败面 | 打开失败/身份不一致/Schema 校验/一致性失败/takeover 失败/unknown 含 recovery-required | Store unknown/busy/一致性漂移/文件丢失 |
| 结果 | **不进入 ready**（Agent 调度器不启动）；state ∈ {unavailable, recovering} | **离开 ready** → degraded 或 unavailable；在途任务处置表（§6 W2-05） |
| 恢复 | 显式恢复→重验→ready | reopen 成功+重验→ready；失败→recovering |

---

## 8. 待 GPT 裁决（W2 设计评审点）

1. 六部分状态机/管线/行为表是否认可（W2-01 转换表中「recovering→ready 须经重验」是否足够，或要求显式两阶段）
2. §3 持久化门与 Agent 调度器的关系：**持久化失败时普通对话 Run（无 Submission 依赖）是否放行**——建议=放行对话、拒绝 task.* 类（Submission 是长任务持久化边界，对话不需要它）；请裁决
3. 启动期 unknown 全量裁决的「恢复台账」形态（内存审计数组 vs 落库事件）——建议=内存审计数组（事件表只记持久化事实，台账是恢复过程记录），请裁决
4. not-committed 的再提交边界（§4 表）：registered 自动重新登记 + accepted/started 证据缺失归 interrupted 人工确认——是否符合 T432 既定语义
5. W2 实施拆分确认：W2.1 Host 状态机+管线 → W2.2 投影重建+unknown 消费 → W2.3 epoch 失效处置+degraded → 每段独立验收（对齐 GPT「W2 第一轮设计评审」节奏）
6. 两项非阻断边界（备份同时点快照约束/外部锚非防恶意）记录在案即可，不进入本轮实现——确认

## 9. 两项非阻断边界记录（GPT W1.4.3 复审要求记录在案）

1. **备份=同时点一致快照**：正式产品备份规则=暂停写入/关闭 Store 完成备份再恢复运行；在线备份未来用 SQLite 官方备份机制（backup API）；运行期散拷 db+wal+identity 不宣称完整备份（测试中的成对拷贝仅验证关闭态恢复语义）。
2. **外部身份锚非防恶意凭证**：`<db>.identity` 与库同目录，能识别单独替换/单独丢失/不匹配/初始化残缺；库+身份文件联合替换不可防——单用户本地优先桌面定位下可接受，不引入密钥服务/远程身份服务器/额外数据库。

---

## 10. 两条边界之外（防扩张声明）

不引入密钥服务、远程身份服务器、额外数据库、多文件事务协议、JSONL Journal 替代协议、Store 新防御层——W1.4.3 复审边界原样承接。W2 通过后进 W3+（Agent 调度器接线/loop/toolExecutor 集成）另行设计评审。
