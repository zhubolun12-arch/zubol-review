# pCalcDataCache 内存生命周期专项核验（ver-3.4.3.9 纯源码分析）

> 2026-12-22 11:30。零变更约束遵守。语料：dataSinkMgr.c/dataSinkCache.c/dataSinkFile.c（全文）、streamTriggerTask.c（winBuf+缓存调用点）、tqueue.c/h、snode/mgmt_snode、vnodeStream.c。行号出自该 tag。

## 一、数据结构（源码确认）

**pCalcDataCache = `SSlidingTaskDSMgr`（SLIDING/INTERVAL 流）或 `SAlignTaskDSMgr`（即时清理流），经 `createDetachedStreamDataCache` / `initStreamDataCache` 创建**（dataSinkMgr.c:618/648）：

- `SStreamDataCacheBase`（dsm.c:90-99）：`cleanMode / pScopedStore / leaseCount / refCount / retired / detached / streamId / taskId / sessionId / tsSlotId`
- 我们 8 条流全是 INTERVAL+SLIDING → `cleanMode=DATA_CLEAN_EXPIRED` → **`SSlidingTaskDSMgr`**：`pScopedStore`（按 scope 的数据块哈希桶）+ `pFileMgr`（落盘文件管理）
- `SScopedCacheEntry`：按 scope（含 gid）挂 `SScopedCacheBlock` 链（payload 数据块，`payloadMemSize` 记账）
- 每个触发任务一个缓存实例（key = `streamId_taskId_sessionId`，getCacheKey dsm.c:361）；8 条流 = 8 个实例

## 二、与 streamBufferSize 的关系（本轮核心答案）

**共用记账、共用预算、共用闸门与搬移机制——源码行号：**

- **计入 usedMemSize**：插入/合并 `dsm.c:1557/1578/1602/1604`（块+元数据原子累加）；释放 `dsm.c:297/301/313/1136`、`dataSinkCache.c:142/340/348/357/367`
- sink 结果缓存同样计入（dataSinkCache.c:273 `slidingGrpMgrUsedMemAdd`）
- 闸门：`hasEnoughMemSize`（dsm.c:2226，预算-DS_MEM_SIZE_RESERVED）与写路径门（:2369）→ **覆盖两类缓存之和**
- 搬移：`moveMemCacheAllList → spillScopedCacheStore + moveSlidingTaskMemCache`（GPT 上轮引用属实）→ 计算数据块可落盘（`$tempDir/tdengine_stream_data/`）

**推论（实锤级）**：观测期闸门从未触发 → **sink 结果缓存 + pCalcDataCache 计算数据块之和全程 < 19.07GB**。两者都不是「不受预算控制的独立增长路径」。

## 三、分配/扩容/清理/释放调用链

1. 创建：`initStreamDataCache`（已注册则复用；否则 createDetached+注册，`detached=false`）——首次引用 refCount=1
2. 数据块写入：scope entry 追加 block（:1574-1578），相邻块合并（:1549-1557）
3. Group 清理：组销毁/临时态清理时 `cleanStreamDataCacheGroup(pCalcDataCache, gid)`（streamTriggerTask.c:12170/26743/30903）——**按 gid 精确清理并扣减记账**
4. 搬移：`checkAndMoveMemCache` → spill 落盘（内存释放、文件持有）
5. 任务级销毁：`retireStreamDataCache`（retired 标记 + refCount-1→0 时 `destroyStreamDataCacheStorage`→`destroySlidingTaskDSMgr` 整链释放：scopedCacheStore+fileMgr，dsm.c:428-431）
6. **引用计数注意点（推断为设计如此，未发现泄漏路径）**：`retired` 置位后若 `leaseCount/refCount` 未归零，物理释放在最后一个引用归还时才发生——「延迟释放」存在机制空间，但没有发现计数不归还的路径（需运行时观测才能实证实测）

## 四、生命周期对照（回灌取消场景）

| 对象 | 取消后何时释放 |
|---|---|
| 每组数据块（预算内） | 组销毁时 cleanStreamDataCacheGroup 即时清理+扣减；或达预算水位时 spill 落盘 |
| sink 结果缓存（预算内） | 组销毁/任务销毁时释放 |
| winBuf（预算外） | **组存活期间容量永不缩**，组销毁才释放 |
| 组结构+tableMetas 等（预算外） | 组销毁释放 |
| 重算查询内存（预算外） | 查询结束释放 |

**10:1x 的批量释放与「迁移取消→任务周期结束→逐级释放」吻合；~4G 常驻残差=各预算外组件的容量保留+未销毁分组的小额峰值容量**（推断）。

## 五、五问直答

1. **完整结构**：见第一节（字段、大小、所有权=引用计数+retired）
2. **调用链**：见第三节 1~5
3. **与 streamBufferSize 关系**：**共用记账（同一 usedMemSize），共用预算 19171MB 与闸门/搬移**——streamBufferSize 实际是「sink 结果缓存+计算数据块」两类的合并预算
4. **独立增长路径**：预算内无；预算外=winBuf（32B/窗口）+组结构+重算查询内存（`singleQueryMaxMemorySize=0`，无单查询上限——此前配置核过）
5. **能否解释 ~4G 残差**：预算内已被 19.07G 闸门证伪为主因；残差应主要在预算外组件（winBuf 容量保留+组结构+查询内存残余）——占比无只读出口，无法切分
6. **证实 vs 推断**：证实=结构/记账共用/调用链/组清理接口；推断=残差构成比例、延迟释放在现场的量级
7. **容量统计出口**：不存在（usedMemSize 无 SQL/日志暴露；唯一水位日志是闸门跨越时的 enable/move 行，debugFlag 抑制）

## 六、现场状态附注

- **10:1x java 侧 ~3.2G 交换释放的归因已由现场确认**：用户在 10:1x 前后**重启过几次 ops-admin 以测试自动重试逻辑**（10:07 提交代码后部署）。机制=进程退出→匿名页与其交换槽位**直接释放不读回**（pswpin 全窗仅 +250MB，与「无需换入」精确自洽）；运维进程 RSS 18.2G→10.1G（新实例冷启动）+ 自身换出清零。⚠ 实测附带收获：**重启后任务保持 RUNNING（挂起态），自动重试定时任务在真实停机场景下完成了续跑**——自动重试机制的停机分支已过现场验证
- 衰减终态：taosd 总占 16.3G（基线 12.2G，**RSS 口径残差 +4.1G**，VmSwap 1.9G 分列——采纳你方口径修正）；09:29 的 17.9G 小峰与多次重启测试在时间上部分重叠，重启扰动未完全剔除，衰减曲线读数按方向性结论采信
- 页大小：215 为 x86_64 标准页，`getconf PAGE_SIZE` 可现场一键复核（未执行，预留）
