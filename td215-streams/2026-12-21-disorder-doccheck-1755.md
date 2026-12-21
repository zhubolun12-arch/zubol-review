# 数据乱序是否会触发重算 · 3.4.3.9 官方文档逐条验证

> 2026-12-21。结论先行：**会。8 条在跑流全部是「时间窗口触发」，在乱序处理表里落在「其他窗口触发」行 = 默认通过重算进行处理**。疑惑源自「滑动触发」一词的归属：它不是指 `INTERVAL(...) SLIDING(...)`。

## 1. 问题

评审引用的官方《非典型数据写入场景》表中，「定时触发 / 滑动触发 / 计数窗口触发（滑动步长不为 1）」对乱序的处理是「忽略，不处理」。由此产生的疑问：我们的流没有用 COUNT_WINDOW，且 SQL 里有 `sliding(...)` 字样，是否属于「忽略，不处理」？此前判断的「回灌触发重算」是否成立？

## 2. 3.4.3.9 文档原文（ver-3.4.3.9 仓库标签文档，与现网当前版一致）

### 2.1 触发方式的完整分类（syntax 文档「流式计算的触发方式」节）

> 触发类型通过 trigger_type 指定，包括**定时触发、滑动触发、时间窗口触发、会话窗口触发、状态窗口触发、事件窗口触发、计数窗口触发**。

即共 **7 类**。其中两个容易混淆的类型文档有明确区分：

**滑动触发**（专指不带 INTERVAL 的裸 SLIDING）：

> 滑动触发是指对触发表的写入数据按照事件时间的固定间隔来驱动的触发。**滑动触发不属于窗口触发**，必须指定触发表。

**时间窗口触发**（= `INTERVAL(...) [SLIDING(...)]`）：

> 时间窗口触发是指对触发表的写入数据按照事件时间和固定窗口大小滑动而形成的触发，必须指定 `INTERVAL` 窗口，属于窗口触发，必须指定触发表。**与仅使用 SLIDING 的滑动触发不同，此处 INTERVAL 为构成该触发类型的必需部分**。

### 2.2 乱序处理表（instructions 文档「数据乱序」节）

| 触发方式 | 影响和处理 |
|---|---|
| 定时触发<br>滑动触发<br>计数窗口触发（滑动步长不为 1） | 忽略，不处理 |
| 计数窗口触发（滑动步长为 1，例如 COUNT_WINDOW(1) 或 COUNT_WINDOW(n, 1)） | 默认处理：通过重算进行处理<br>可选处理：通过 STREAM_OPTIONS(IGNORE_DISORDER) 忽略，不处理 |
| **其他窗口触发** | **默认处理：通过重算进行处理**<br>可选处理：忽略，不处理 |

「数据更新」表中，「其他窗口触发」一行：**当做乱序数据处理（重算）**。

「重新计算」节的总述：

> 对于超出 WATERMARK 的乱序、更新、删除场景，使用重新计算的方式来保证最终结果的正确性……重新计算可以分为自动重新计算与手动重新计算，如果用户不需要自动重新计算，可以通过选项关闭。

## 3. 归类：表中三行 → 七类的映射

- 表第 1 行「定时触发」= PERIOD；「滑动触发」= 裸 SLIDING；「计数窗口触发」= COUNT_WINDOW
- 表第 3 行「**其他窗口触发**」= 除上述之外的全部窗口触发 = **时间窗口触发（INTERVAL [SLIDING]）、会话窗口触发、状态窗口触发、事件窗口触发**

## 4. 我们 8 条在跑流的逐一归类（`SHOW CREATE STREAM` 原文）

| 流 | 触发子句 | 归类 | 乱序默认处理 |
|---|---|---|---|
| stream_monitor_energy_diff_hour | interval(1h) sliding(1h) | 时间窗口触发 →「其他窗口触发」 | 重算 |
| stream_monitor_load_all_stat_min | interval(15m) sliding(1m) | 同上 | 重算 |
| stream_monitor_load_stat_96point | interval(15m) sliding(15m) | 同上 | 重算 |
| stream_dept_energy_stat_hour | interval(1h) sliding(1h) | 同上 | 重算 |
| stream_device_energy_stat_hour_cm | interval(1h) sliding(1h) | 同上 | 重算 |
| stream_device_energy_stat_hour_other | interval(1h) sliding(1h) | 同上 | 重算 |
| stream_station_energy_stat_hour | interval(1h) sliding(1h) | 同上 | 重算 |
| stream_energy_type_energy_stat_hour | interval(1h) sliding(1h) | 同上 | 重算 |

（另有 2 条 Stopped 流 stream_monitor_stat_hour / stat_day 同为 interval(1h/1d) sliding(1h/1d)，不参与。）

8 条全部是 `INTERVAL(...) [SLIDING(...)]` = **时间窗口触发**，无一例外落进「其他窗口触发」行 → **乱序默认重算；同时间戳重复写入（数据更新）也按乱序处理（重算）**。SQL 里出现 `sliding` 字样不改变归类——文档明文「与仅使用 SLIDING 的滑动触发不同，此处 INTERVAL 为构成该触发类型的必需部分」。

## 5. 行为旁证（215 实测，与文档口径一致）

- 12-18 17:42 回灌期间：`vnode-query` 池 88 线程中 72~77 个同时运行、占 13~15 核，`worker:vnode-query,message has been queued for too long` 每分钟 1.6~1.9 万条 —— 重算走查询路径被打满的直接观测
- 回灌期间流持续产出（如 load_all_stat_min 424 行/s、energy_diff_hour 17 行/s，输出对应的是回灌数据的旧时间窗），taosd 内存波浪上涨且只在流任务被停/撤销部署时回落
- 12-21 17:29 采集（见配套核验文档）：reader 从页缓存拉 460MB/s 全量消费回灌写入；topRunner 重启与 32.6 万行大提交同秒

## 6. 对评审结论的影响

1. **「回灌数据触发重算」的前提成立**，GPT 第 2 节对 IGNORE_DISORDER / EXPIRED_TIME 的分析框架不变。
2. 细节修正：乱序表里 `STREAM_OPTIONS(IGNORE_DISORDER)` 只在计数窗口（步长=1）行被点名；「其他窗口触发」的「可选处理：忽略，不处理」未写选项名，但《重新计算》节明确「自动重新计算可以通过选项关闭」。两版口径都指向同一事实：**要改默认行为必须删流重建**。
3. EXPIRED_TIME 的既有结论不变：过期数据不自动触发计算与重算，且「按事件时间顺序写入的数据不会是过期数据」——40 张只有回灌数据的子表（顺序写入）不受其保护，仍会正常计算一遍。
4. 与 A~F 核验的衔接：reader 池在乱序判断**之前**就要全量消费写入（460MB/s 实测），所以即便把重算关掉，reader 的 CPU/缺页/页缓存开销也只能靠「数据源隔离（历史数据不进实时触发表）」来解决——GPT 第 6 节的架构建议仍是首选。
