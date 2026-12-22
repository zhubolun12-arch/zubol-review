# Stream Task 队列假说核验结果：3.4.3.9 代码中不存在「每任务 60MB 输入/输出队列」

> 2026-12-22 09:00。纯源码分析（ver-3.4.3.9 tag），未改任何配置/未重启/未 attach。
> 检索语料：`source/libs/new-stream/` 全部 25 文件（2.89MB）+ `source/dnode/snode/{src,inc}` + `source/dnode/mgmt/mgmt_snode/{src,inc}` + `source/dnode/vnode/src/vnd/vnodeStream.c`（264KB）+ `include/util/tqueue.c/h` + `include/libs/new-stream/stream.h`。

## 1. 结论先行

**内部架构文档《流式计算引擎》中「每个非 Sink Task 配备输入/输出队列、各上限 60MB」的描述，在 3.4.3.9 代码中没有对应实现。** 依据（全部为穷举式检索，非抽样）：

- 全语料 `taosSetQueueMemoryCapacity` 调用点仅 1 处：`streamUtil.c:1785`，作用于**事件通知队列**（全局唯一），容量常量 `STREAM_NOTICE_QUEUE_MEMORY_BYTES = 64MB`（streamUtil.c:1175）——一个全局队列，与「每任务」无关
- 全语料无任何 60MB/60×1024² 形式的任务级容量常量；无 `memLimit/maxMem/budget` 类字段除 dataSink（`setDataSinkMaxMemSize`，即 sink 缓存预算）外
- 任务结构 `SStreamTriggerTask`（streamTriggerTask.h:961）内嵌 `SStreamTask task` 基类，无队列成员；reader/runner 代码中无 inputQ/outputQ 结构
- snode mgmt 层的 `runnerWorker/trigger` 队列（smWorker.c:333/353）是 **RPC 消息派发队列**（`SQueueInfo`+`STaosQueue`，条目数上限、无内存上限），不承载任务数据
- `tqueue.c:233`：memLimit 拦截仅通知队列用到（超限报错丢弃）

**含义**：内部文档该章节与代码不符（该文档同时准确描述了 dataSink 落盘机制——已在代码核实——说明文档存在新旧内容混杂，队列章节疑似 v3.3 旧引擎遗留描述；该文档自己也注明「相比于 v3.3.6.0 版本，流式计算进行了全新设计」）。

## 2. 对此前定量估计的撤回

此前「962 任务 × 120MB ≈ 115GB 理论队列容量、充 10~30% 即 11~34G」的估算**建立在不存在的结构上，正式撤回**。GPT 对该估算的三点保留（是否全为双队列任务/60MB 是上限非预分配/空闲不占）现在有了更根本的答案：结构本身不存在。

## 3. 3.4.3.9 流引擎的真实构成（源码确认）

任务角色与代码实体（与 ins_stream_tasks 的 extra_info 对应）：

| 角色 | 代码实体 | 位置 | 数据缓冲 |
|---|---|---|---|
| Trigger | `SStreamTriggerTask`（vnode） | streamTriggerTask.h:961 | **每分组窗口缓冲 winBuf（环形缓冲 TRINGBUF）**、事件树、merger 等，均任务内动态分配 |
| Reader（trigReader/calcReader） | vnode 侧 reader | vnodeStream.c / streamReader.c | 扫描/读取期临时缓冲 |
| Runner（普通+topRunner） | snode 侧 runner | streamRunner.c | 计算期状态 + 结果写入 dataSink |
| 结果缓存 | dataSink 滑动分组缓存 | dataSinkMgr/Cache | 预算=streamBufferSize（19171MB，已确认；闸门从未触发） |

**队列水位观测出口：不存在。** 唯一相关的只读数据是 `ins_stream_tasks` 的 `input_rows_per_sec_1m / output_rows_per_sec_1m`（吞吐速率，非水位字节数）。

## 4. 模型更新

队列假说撤销后，回灌期 RSS 涨落的活跃分配候选收敛为（全部任务生命周期绑定）：

1. **sink 滑动分组结果缓存**（预算内、<19.07G 实测未触闸门）
2. **Trigger 任务每分组窗口缓冲与触发状态**（按分组动态增长——我们 8267 子表×分组，回灌时每分组窗口缓冲批量填充）
3. **重算的查询执行内存**（走 vnode-query 池的经典查询算子内存，interval timing 日志即其活动痕迹）

三者共享「回灌→充、任务销毁→清、decay 归还」的行为模式，共同解释锯齿/涨落；**精确切分仍无只读出口**。12-17 零换出秒降 11.3G 事件按 GPT 修正口径表述为「流任务生命周期结束后大量驻留内存能够归还系统（purge/munmap 路径之一），不可唯一归因 dirty decay」。

## 5. 结论分级

- **源码确认**：无每任务 60MB 队列；通知队列 64MB 全局唯一 memLimit；dataSink 预算=streamBufferSize；trigger 任务每分组 winBuf 环形缓冲存在；队列水位无出口
- **推断**：RSS 涨落=上述三类流引擎内部分配的合成；各占比无法用零变更手段获得

## 6. 最小可审批的后续验证（不执行，仅方案）

1. **向 TDengine 官方提交两个文档/口径确认**：① streamBufferSize 的真实语义（%%trows vs sink 缓存预算，代码已证后者）；② 内部文档 60MB 任务队列章节是否描述旧引擎——顺带索取「流内存按组件观测」手段
2. 经批准的临时日志提级（debugFlag 动态改，可逆）：打开 stream 模块 INFO/DEBUG，观察 trigger 任务分组缓冲填充与释放的日志（若 3.4.3.9 有对应打印点——需先源码确认存在才值得提级）
3. 维持现有零变更蹲守（哨兵+衰减观察器），积累「回灌取消后」的 RSS 收敛曲线

## 7. 现场状态附注（2026-12-22 上午）

回灌已于 02:53 完成后**被人工取消**（用户确认）。消化期 taosd 三次冲 19~20.9G 门槛又自行回落（05:28 换页风暴脉冲 1090 页/s、08:19 冲 20.94G 后回落 14.7G），当前 ~15-16G 振荡带，可用 8.8G。停流释放命令已备于现场交接文档 §8，待用户拍板。
