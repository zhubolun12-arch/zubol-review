# 重大更新：taosd 内存上涨的机制候选已定位到源码级 —— streamBufferSize 是 sink 端滑动分组缓存的内存预算

> 2026-12-21 19:10。此前评审（六问 A~F）结论"上涨是匿名私有脏页、具体归属待堆剖析"不变，但本轮在 3.4.3.9 源码里找到了一个能同时解释全部观测现象的机制候选，且它的内存预算与实测涨幅量级吻合。全部为源码/配置/实测证据，推断处单独标注。

## 1. 起点：两份官方文档对 streamBufferSize 的口径冲突

- 运维文档（02-instructions 配置参数节）：「streamBufferSize：流式计算可以使用的最大缓存大小，**只适用 %%trows 的结果缓存**（单位：MB）」→ 由此我们此前把它排除（SQL 没用 %%trows）。
- 内部架构文档（15-internals 06-stream）：「agg task 在内部保存计算状态时也会消耗一定的内存空间。这一内存占用可以通过设置参数 **streamBufferSize** 进行调整，该参数用于控制**内存中窗口状态缓存**的大小，默认 128MB」。
- 实测 215：`local.json` 里 `"streamBufferSize": 19171`（≈18.7 GiB，本机 64G）。

## 2. 源码定谳（ver-3.4.3.9 tag 逐行核对）

**streamBufferSize 的真实消费方 = 流计算 sink 端的「滑动分组结果内存缓存」**，与 %%trows 无关：

- `tglobal.c:1319`：`cfgAddInt32(..., "streamBufferSize", tsStreamBufferSize, 128, INT32_MAX, ..., CFG_DYN_SERVER, ...)` —— 默认 128，**运行时可动态修改**（`tglobal.c:3638` 有运行时 set 处理路径，改完即时生效）。
- `tglobal.c:2616`：`tsStreamBufferSizeBytes = tsStreamBufferSize * 1048576L`。
- 使用点全在 `source/libs/new-stream/src/dataSinkMgr.c` 与 `dataSinkCache.c`（GitHub 代码检索确认全仓仅此两处 + 头文件/测试）：
  - `dsm.c:383`：`memAlterSize = min(100MB, 预算×10%)`
  - `dsm.c:2226`：写入闸门 `usedMemSize < 预算 - DS_MEM_SIZE_RESERVED`
  - `dsm.c:2362`：**`usedMemSize > 预算 - memAlterSize` 时启用滑动分组缓存搬移机制**
  - `dsm.c:2233/2297/2317`：搬移日志 `moveMemCache started/finished, used mem size: X, max mem size: <预算>`（stInfo 级，默认 debugFlag 不打）
  - `dsc.c:271`：每个分组的窗口结果写入时全局 `usedMemSize` 累加（无门控，一直记账）
  - `dsc.c:191`：分组缓存 >1MB 即登记待搬移
  - `dataSinkFile.c`：搬移目标 = **`$tempDir/tdengine_stream_data/`**（215 上 = `/home/tdengine/tmp/taos/tdengine_stream_data/`，tempDir 配置确认）

## 3. 与观测现象的对照

| 观测 | 机制解释 |
|---|---|
| 上涨全部是匿名私有脏页（A 组） | 缓存是进程内分配的数据块，落在 jemalloc 匿名区 ✓ |
| 一阵一阵涨 5~20G，锯齿 | 缓存随重算结果填充上涨；任务被撤/重建时整段销毁 ✓ |
| **只在流任务被停/撤销部署时回落 5~12G** | 缓存生命周期绑定任务 ✓ |
| 不回灌 19 小时横盘 10.3G | 无重算 → 几乎无新结果入缓存 ✓ |
| 涨的上限 ~20G（12-20 峰值 RSS 34.7G ≈ 基线 10.3 + ~24G） | **预算 19171MB ≈ 18.7G 封顶** + 基线与临时结构，量级吻合 ✓ |
| 8 条流全是 INTERVAL+SLIDING | sink 缓存按「sliding group」组织，正是我们的形态 ✓ |
| 暴涨段特征=查询池打满+触发翻倍 | 重算产出速度 > sink 消费速度（内部文档：sink 写 vnode 上限每秒 50 次）→ 缓存积压 ✓（推断） |

**运行时旁证（实测）**：`tdengine_stream_data/` 目录 12-12 建流当天创建、**至今空**、taosd 日志（436MB）里 moveMemCache 类行 **0 条** —— stInfo 日志被 debugFlag 131 抑制，无法据此断定从未落盘；但至少说明「缓存逼近预算→启动落盘搬移」的开关（预算-100MB=19.07GB）在已观测时段从未稳定工作过：要么缓存未到阈值就被任务重建清掉，要么到了但落盘被磁盘风暴拖死（涨→换页→盘 100%→落盘卡死→更涨的正反馈，推断）。

## 4. 这对排查路线的改变

「暴涨无法复现」不再是障碍——机制给出三个不依赖复现的验证/止血手段：

1. **决定性实验（动态、可逆、不改码、不重启）**：`streamBufferSize` 是 CFG_DYN_SERVER，可运行时改。压测窗口把预算从 19171MB 降到如 2048MB（ALTER DNODE，命令可备好），若内存锯齿的顶部随即从 +20G 变为 +2G、或 `tdengine_stream_data/` 开始出现落盘文件 → 机制实锤，且换页风暴的源头被直接掐断。风险：更早落盘会增加 tempDir 所在盘（home 盘）IO，建议停灌窗口或低负载窗口做，可随时改回。属配置变更，须现场拍板执行。
2. **水位可视化**：临时提级流模块日志后，日志将出现 `moveMemCache started/finished, used mem size: X, max mem size: 20109541376` 水位行（X 即缓存实时占用）——直接看到缓存随回灌的增长曲线。同样属配置变更，归现场拍板。
3. **蹲守组合（零变更）**：哨兵已挂（taosd 涨 ≥2.5G/10min 即触发），下次触发时立即 du 落盘目录 + 重跑 smaps 增量归因脚本，与机制预测比对。

**配置修正候选（若机制实锤）**：把 streamBufferSize 设为与机器内存预算匹配的小值（如 2~4G），本质是给流计算结果缓存一个不引发换页的上限；配合回灌窗口停流/降载，应能消除换页风暴。此为生产变更，需评估落盘 IO 副作用后在压测验证。

## 5. 全网搜结论（GitHub issues/commits、官方论坛、Google）

- GitHub issue 全库检索（stream+memory leak/growth、snode memory、fill_history、recalculate memory 等 8 组关键词）：**无与本案例匹配的未修复缺陷**；已修复的 5 个流内存泄漏提交均为 2025 年 7~11 月（3.4.3.9 构建 2026-11-02 已包含）。
- ask.taosdata.com（Discourse）：中文词检索被限流；英文 "stream memory" 仅 3 条不相关。历史帖 2074（3.3.6.0 的 vnode-st-reader 97%）同症状不同版本，官方未给结论。
- Web（Google/CSDN 等）：无同类公开案例。#24892 为 mnode 内存泄漏（非本路径）。
- 结论：**这是公开渠道未见报告的问题**，机制层面的下一步只能靠上述本地验证 + 官方工单/论坛发帖（材料已就绪）。

## 6. 配套材料

- `2026-12-21-abcdef-verify-1755.md`：GPT 六问 A~F 只读核验（内存归属/线程行为/cacheload 排除/重启排查/拓扑/版本核验）
- `2026-12-21-disorder-doccheck-1755.md`：乱序重算的 3.4.3.9 文档验证（8 条流全部「其他窗口触发」默认重算）
