# Trigger winBuf 内存生命周期专项核验（ver-3.4.3.9 纯源码分析）

> 2026-12-22 09:30。零变更约束遵守。语料：`include/util/tringbuf.h`（148 行全读）、`streamTriggerTask.h`（结构定义）、`streamTriggerTask.c`（winBuf 全部 11 处调用点逐一定位）、new-stream 其余文件、vnodeStream.c。行号均出自该 tag。

## 1. TRINGBUF 底层实现（include/util/tringbuf.h，全部事实）

- 单块连续数组：`{TYPE *data; int32_t capacity; head; tail; size}`（:25-32）
- **惰性分配**：初始 data=NULL；首次 push 时 `tringbufExtend`（:50-76）：起始容量=max(64/元素大小,1)（≈64 字节），不足则**倍增（capacity<<=1）**，`taosMemoryRealloc`
- **无缩容路径**：头文件只有 `TRINGBUF_DESTROY`（整块 free，:120-129）；无 shrink/realloc-down
- `TRINGBUF_DEQUEUE`/`MOVE_NEXT`（:40-46,:132-141）：只移动 head/size，**不释放任何内容**
- 元素为内嵌值类型：出队不涉及对象释放；容量保留至 DESTROY

## 2. winBuf 与窗口对象

- `typedef TRINGBUF(SSTriggerWindow) TriggerWindowBuf`（streamTriggerTask.h:184）；Group 内嵌 `winBuf`（:325）
- **SSTriggerWindow = {STimeWindow range(16B); int64 wrownum; int64 prevProcTime} = 32 字节纯值类型，无指针**（streamTriggerTask.h:161-165）→ winBuf 内存 = capacity×32B，窗口对象无外挂动态内存

## 3. 调用点全景（streamTriggerTask.c，11 处全部定位）

| 行号 | 操作 | 路径 | 含义 |
|---|---|---|---|
| 30839 | INIT | 组创建（stHistoryGroupInit 等） | 惰性，0 容量起步 |
| 31418 / 31654 / 31747 | APPEND | **实时**开窗 / 历史恢复(restore) | push，触发倍增扩容 |
| 31535 / 32887 / 32999 | DEQUEUE | **实时**关窗消费 | 只移 head，容量不变 |
| 25643-25644 | **DESTROY+INIT** | **历史**路径 `stHistoryContextCheck`（:25216）：遍历消费完所有窗口后**缩容归零** | 历史路径存在真释放 |
| 31646 | DESTROY | `stHistoryGroupRestoreInitWindow`（历史恢复初始化） | 条件性归零 |
| 30916 | DESTROY | **组销毁**清理（:30895-30925 一并释放 tableMetas/stateValues/activePath/winBuf 等） | 组销毁=完整释放 |

## 4. 关键答案（按你方问题序）

**① 分配与扩容**：惰性 64B 起步、倍增至需求、realloc 搬移尾段（:66-73）。**② 容量增长**：只增不减；无上限（受限于内存）；**实时组容量=该组历史峰值并发窗口数×32B，组存活期间永久保留**。**③ 窗口关闭后**：实时=仅 DEQUEUE（逻辑消费，**不缩容**）；历史=消费尽后 DESTROY+INIT 归零（25643）；组销毁=DESTROY。**④ 实时 vs 历史差异**：实时组 winBuf 无缩容路径；历史组消费完即归零——回灌走实时路径（数据写入触发表触发），因此**回灌期间膨胀的容量在回灌结束后不释放**。**⑤ Task 销毁**：组销毁完整释放 winBuf 与附属结构（:30895-30925）；任务销毁→上下文→组的遍历销毁链存在（组销毁的触发时机=任务销毁/重部署/显式清理，未逐点枚举所有 caller——标注未完成）。**⑥ 空闲组回收**：语料中未见实时组按空闲回收的机制（未发现 group eviction 类函数）。

**⑤' 另发现（未完成项，诚实标注）**：Realtime/History Context 各持一个 `pCalcDataCache`（streamTriggerTask.h:771/863，void* 外部句柄），按组清理接口存在（`cleanStreamDataCacheGroup(pCalcDataCache, gid)`，:12170）——**按组缓存计算数据块的缓存，内部实现与容量上限不在本次语料内（vnode 侧模块），未核**。这可能是回灌期另一个按分组线性增长的内存对象。

## 5. 结合现场数量的量级推演（推断，非实测）

- 分组粒度：`PARTITION BY tbname, ...`（load_all_stat_min 6 字段、energy_diff_hour 14 字段，首字段 tbname）→ **分组数≈参与流的子表数**（8 条流各自维护分组集，energy 流约 8267 组级）
- **现场无分组数/winBuf 容量/窗口数的只读出口**（ins_stream_tasks 无此类列；日志无 winBuf 水位打印）→ 真实占用无法实测，只能给上限推演：
  - load_all_stat_min：15m 窗滑 1m → 回灌 9 天理论滑点 12,960/组；峰值全开=12,960×32B≈**406KB/组**；8267 组≈**3.3GB/流**
  - 即使只保留 10% 峰值窗口也 ~0.3GB/流；8 条流合计 **GB 级候选成立**
- winBuf 的 32B/窗口是很小的单元——**它要到 GB 级需要「分组数×峰值窗口积压」同时巨大**；回灌恰好同时供给两者

## 6. 可证伪检验（正在进行）

winBuf 容量**保留到组销毁**→ 推论：**回灌取消后，若 RSS 停留在 15~16G 不回落到 10.3G 基线，与「winBuf+组结构常驻」一致；若数小时内回落基线，则 winBuf 假说弱化**（其余任务级分配亦会随之检验）。2 小时衰减观察器（60s 粒度，至 ~10:40）正在测这条曲线；05:28 与 08:19 两次冲 19~20.9G 后回落 14.7~16.4G 的形态与「峰值容量已定、组不销毁则不下穿」相符。

## 7. 结论分级

- **源码确认**：TRINGBUF 全实现（惰性 64B/倍增/无缩容/DEQUEUE 只移指针/DESTROY 整块）；窗口对象 32B 纯值；实时组无缩容、历史组消费后归零；组销毁完整释放；分组粒度≈子表级；无只读水位出口
- **推断**：回灌期 winBuf 峰值容量 GB 级可达性；pCalcDataCache 的体量与行为；「常驻不回落」解释当前高位振荡

## 8. 最小后续（不执行）

①衰减曲线出完后对照本报告第 6 节判定；②向官方确认 trigger 分组数与 winBuf 容量的观测/日志口径；③如需实测，唯一途径仍是经批准的日志提级或官方观测接口。
