# TDengine 流计算在历史数据回灌期间内存上涨、读线程吃满 — 问题与数据（2026-12-21）

> 收全检查：全文共 1772 行。如果你读到的行数不够，或者第 9 节的任务表不是 962 行（最后一行以 `stream_monitor_energy_diff_hour | 190bc` 开头），说明文档没有收全，请先说明缺了什么，再回答。

这份文档是一次问题咨询的材料。第 1 节是要讨论的问题，第 2~7 节是背景和已经测到的事实，第 8 节是想请你回答的问题，第 9 节是两条只读查询的完整结果，附录是任务数统计。

标了「推断」的是我们的判断；其余数字要么是在这台机器上量出来的，要么是从程序代码或 TDengine 自己的系统表里读出来的。文中不含地址、账号和公司信息，表名、列名、流名保持原样。时间都是北京时间。

## 1. 要讨论的问题

一台单机 TDengine 3.4.3.9 上有 8 条流在跑。一个迁移程序在往这些流的触发表里回灌 4~14 天前的历史数据。回灌期间，有的时段会出现下面四种现象（不是一回灌就出现，见 5.5 节）；回灌一停就消失：

1. taosd 常驻内存在 20~50 分钟里涨 5~20G；涨过 19~22G 以后开始大量换页，最后整盘 100% 忙、写入超时。内存只在两种时候回落：流任务被撤掉重新部署的那几分钟，或者回灌停下来。
2. 6 个 `vnode-st-reader` 线程长期 90% 以上，taosd 的次缺页几乎全在这几个线程上。
3. taosd 日志里一多半是 `cache expired since new commit occurs, remove the cache and load from disk`。
4. 流任务反复被重建，流的输出有延迟。

我们想做到的是：历史回灌期间，流计算只处理实时数据，不为回灌的历史数据做计算；同时不影响正常实时链路的计算结果。具体想问的问题在第 8 节。

## 2. 环境

```text
=== 机器 ===
kernel = 3.10.0-1160.el7.x86_64
cpu_logical = 24
MemTotal = 63905 MB
MemAvailable = 9620 MB
SwapTotal = 32063 MB
SwapFree = 24765 MB
data_fs = xfs total = 7.2 TB used = 295 GB
data_disk = sda rotational=1 size=7.3T
=== 版本 ===
TDengine TSDB-OSS
taos version: 3.4.3.9.community compatible_version: 3.0.0.0
git: bde4c6ca1110417fdd3196a94776940ec71582f8
=== taosd 进程 ===
started = Thu Dec 17 15:24:55 2026
threads = 488
=== taos.cfg 里显式写出的项(不含主机名相关) ===
timezone Asia/Shanghai;queryUseMemoryPool 0;numOfThreadsPerCore 2.0;numOfCores 32;ratioOfQueryCores 2.0;numOfCommitThreads 8;vnodes 48;maxVgroupsPerDb 48;minTablesPerVnode 1000;tableIncStepPerVnode 1000;cache 32;buffer 256;pages 256;pagesize 4;keepColumnName 1;maxShellConns 1000;logKeepDays 3;debugFlag 131;walLevel 1;walFsyncPeriod 3000;monitor 1;monitorPort 6043;monitorInterval 30;
=== 生效配置(local.json)里与流、内存、CPU 有关的项 ===
disableStream = false;minReservedMemorySize = 0;numOfCommitThreads = 8;numOfCores = "24.000000";numOfMnodeStreamMgmtThreads = 5;numOfStreamMgmtThreads = 3;numOfStreamRunnerDeploys = 3;numOfStreamRunnerReplicas = 5;numOfStreamRunnerThreads = 24;numOfStreamTriggerThreads = 24;numOfVnodeStreamReaderThreads = 6;queryUseMemoryPool = false;singleQueryMaxMemorySize = 0;streamBatchRequestWaitMs = 5000;streamBufferSize = 19171;streamNotifyFrameSize = 256;streamNotifyMessageSize = 8192;streamNotifyWorkerNum = 8;streamTriggerMaxPendingParams = 1048576;supportVnodes = 85;
```

库参数（`SHOW CREATE DATABASE ops_monitor`，去掉库名上的反引号）：

```sql
CREATE DATABASE ops_monitor BUFFER 96 CACHESIZE 64 CACHEMODEL 'both' CACHESHARDBITS -1 COMP 2 DURATION 1d WAL_FSYNC_PERIOD 3000 MAXROWS 4096 MINROWS 100 STT_TRIGGER 1 KEEP 36500d,36500d,36500d PAGES 128 PAGESIZE 4 PRECISION 'ms' REPLICA 1 WAL_LEVEL 1 VGROUPS 30 SINGLE_STABLE 0 TABLE_PREFIX 0 TABLE_SUFFIX 0 TSDB_PAGESIZE 4 WAL_RETENTION_PERIOD 3600 WAL_RETENTION_SIZE 0 KEEP_TIME_OFFSET 0 ENCRYPT_ALGORITHM 'none' SS_CHUNKPAGES 131072 SS_KEEPLOCAL 525600m SS_COMPACT 1 COMPACT_INTERVAL 0d COMPACT_TIME_RANGE 0d,0d COMPACT_TIME_OFFSET 0h IS_AUDIT 0 SECURE_DELETE 0 ALLOW_DROP 1 SECURITY_LEVEL 0;
```

同一台机器上还跑着迁移程序所在的服务（常驻 18.2G，另被换出 1.9G）、上游的解析服务（常驻 12.1G，另被换出 1.7G）、MongoDB（常驻 6.6G）和 taosadapter。查询时交换分区已用 7.3G，可用内存约 9G。所以 taosd 涨过 19~22G 以后整机内存就不够了。

库里各超级表（`ins_stables` 加 `ins_tables` 按超级表数子表）：

| 超级表 | 普通列数 | 标签数 | 子表数 |
|---|---|---|---|
| st_monitor_data_realtime | 3 | 18 | 979,273 |
| st_monitor_stat_hour | 7 | 9 | 55,481 |
| st_monitor_stat_day | 7 | 9 | 42,252 |
| st_device_energy_stat_hour | 3 | 4 | 16,606 |
| st_monitor_energy_diff_hour | 2 | 13 | 8,267 |
| st_monitor_load_all_stat_min | 2 | 5 | 8,267 |
| st_energy_type_energy_stat_hour | 3 | 3 | 488 |
| st_station_energy_stat_hour | 3 | 2 | 37 |
| st_dept_energy_stat_hour | 3 | 2 | 2 |
| st_monitor_load_stat_96point | 5 | 4 | 0 |

## 3. 流定义（10 条，建流语句原样）

8 条 Running，2 条 Stopped（`stream_monitor_stat_hour`、`stream_monitor_stat_day`）。全部是 2026-12-12 建的。

- 3 条直接盯实时采集表 `st_monitor_data_realtime`，都是 `from %tbname` 按子表分组计算：`stream_monitor_energy_diff_hour`、`stream_monitor_load_all_stat_min`、`stream_monitor_load_stat_96point`。
- 5 条盯上游的输出表 `st_monitor_energy_diff_hour`，按标签分组汇总：dept、device（两条）、energy_type、station 各一条 `*_energy_stat_hour`。
- 8 条都带 `fill_history_first(...)`，起点是 2026-08-01 或 2026-08-05。

```sql
-- stream_monitor_stat_day  [Stopped]
create stream ops_monitor.stream_monitor_stat_day
interval(1d) sliding(1d)
from ops_monitor.st_monitor_data_realtime
partition by monitor_common_code, station_id, line_id, dept_id, device_id, energy_type, energy_cal_config_flag, monitor_type, monitor_type_code
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(2m) | max_delay(2m) | fill_history_first('2026-08-01 00:00:00'))
into ops_monitor.st_monitor_stat_day
output_subtable(concat('day_', %1))
tags(
  monitor_common_code binary(128) as %1,
  station_id bigint as %2,
  line_id bigint as %3,
  dept_id bigint as %4,
  device_id bigint as %5,
  energy_type int as %6,
  energy_cal_config_flag int as %7,
  monitor_type int as %8,
  monitor_type_code binary(32) as %9
)
as select
              _twstart as ts,
              cast(avg(current_value) as decimal(16,4)) as avg_value,
              max(current_value) as max_value,
              min(current_value) as min_value,
              cast(sum(current_value) as decimal(16,4)) as sum_value,
              cols(max(current_value), ts) as max_time,
              cols(min(current_value), ts) as min_time
   from ops_monitor.st_monitor_data_realtime
   where monitor_common_code = %1 and ts >= _twstart and ts < _twend;

-- stream_monitor_stat_hour  [Stopped]
create stream ops_monitor.stream_monitor_stat_hour
interval(1h) sliding(1h)
from ops_monitor.st_monitor_data_realtime
partition by monitor_common_code, station_id, line_id, dept_id, device_id, energy_type, energy_cal_config_flag, monitor_type, monitor_type_code
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(2m) | max_delay(2m) | fill_history_first('2026-08-01 00:00:00'))
into ops_monitor.st_monitor_stat_hour
output_subtable(concat('hour_', %1))
tags(
  monitor_common_code binary(128) as %1,
  station_id bigint as %2,
  line_id bigint as %3,
  dept_id bigint as %4,
  device_id bigint as %5,
  energy_type int as %6,
  energy_cal_config_flag int as %7,
  monitor_type int as %8,
  monitor_type_code binary(32) as %9
)
as select
              _twstart as ts,
              cast(avg(current_value) as decimal(16,4)) as avg_value,
              max(current_value) as max_value,
              min(current_value) as min_value,
              cast(sum(current_value) as decimal(16,4)) as sum_value,
              cols(max(current_value), ts) as max_time,
              cols(min(current_value), ts) as min_time
   from ops_monitor.st_monitor_data_realtime
   where monitor_common_code = %1 and ts >= _twstart and ts < _twend;

-- stream_device_energy_stat_hour_other  [Running]
create stream ops_monitor.stream_device_energy_stat_hour_other
interval(1h) sliding(1h)
from ops_monitor.st_monitor_energy_diff_hour
partition by monitor_device_id, station_id, energy_type
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
into ops_monitor.st_device_energy_stat_hour
output_subtable(concat('hour_other_dves_', cast(%2 as varchar), '_', cast(%1 as varchar)))
tags(
  device_id bigint as %1,
  station_id bigint as %2,
  energy_type int as %3,
  monitor_flag bool as true
)
as select
              _twstart as ts,
              cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
              cast(null as decimal(16,4)) as price
   from ops_monitor.st_monitor_energy_diff_hour
   where 1=1
     and monitor_device_id = %1
     and station_id = %2
     and energy_type = %3
     and energy_cal_config_flag = 1
     and ts >= _twstart and ts < _twend;

-- stream_dept_energy_stat_hour  [Running]
create stream ops_monitor.stream_dept_energy_stat_hour
interval(1h) sliding(1h)
from ops_monitor.st_monitor_energy_diff_hour
partition by dept_id, energy_type
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
into ops_monitor.st_dept_energy_stat_hour
output_subtable(concat('hour_dpes_', cast(%2 as varchar), '_', cast(%1 as varchar)))
tags(
  dept_id bigint as %1,
  energy_type int as %2
)
as select
              _twstart as ts,
              cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
              cast(null as decimal(16,4)) as price
   from ops_monitor.st_monitor_energy_diff_hour
   where 1=1
     and dept_id = %1
     and energy_type = %2
     and energy_cal_config_flag = 1
     and ts >= _twstart and ts < _twend;

-- stream_monitor_load_all_stat_min  [Running]
create stream ops_monitor.stream_monitor_load_all_stat_min
interval(15m) sliding(1m)
from ops_monitor.st_monitor_data_realtime
partition by tbname, monitor_common_code, station_id, line_id, device_id, device_type_code
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(1m) | max_delay(2m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
into ops_monitor.st_monitor_load_all_stat_min
output_subtable(concat('min_load_', %1))
tags(
  monitor_common_code binary(128) as %2,
  station_id bigint as %3,
  line_id    bigint as %4,
  device_id  bigint as %5,
  device_type_code binary(32) as %6
)
as select
              _twend as ts,
              cast(sum(last_chg) * 4 as decimal(16,4)) as avg_load
   from %tbname
   where 1=1
     and energy_cal_config_flag = 1
     and ts >= _twstart and ts < _twend;

-- stream_device_energy_stat_hour_cm  [Running]
create stream ops_monitor.stream_device_energy_stat_hour_cm
interval(1h) sliding(1h)
from ops_monitor.st_monitor_energy_diff_hour
partition by device_id, station_id, energy_type
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
into ops_monitor.st_device_energy_stat_hour
output_subtable(concat('hour_dves_', cast(%2 as varchar), '_', cast(%1 as varchar)))
tags(
  device_id bigint as %1,
  station_id bigint as %2,
  energy_type int as %3,
  monitor_flag bool as false
)
as select
              _twstart as ts,
              cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
              cast(null as decimal(16,4)) as price
   from ops_monitor.st_monitor_energy_diff_hour
   where 1=1
     and device_id = %1
     and station_id = %2
     and energy_type = %3
     and energy_cal_config_flag = 1
     and ts >= _twstart and ts < _twend;

-- stream_station_energy_stat_hour  [Running]
create stream ops_monitor.stream_station_energy_stat_hour
interval(1h) sliding(1h)
from ops_monitor.st_monitor_energy_diff_hour
partition by station_id, energy_type
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-01 00:00:00') | pre_filter(energy_cal_config_flag = 1 and station_cal_config_flag = 0 ))
into ops_monitor.st_station_energy_stat_hour
output_subtable(concat('hour_ses_', cast(%2 as varchar), '_', cast(%1 as varchar)))
tags(
  station_id bigint as %1,
  energy_type int as %2
)
as select
              _twstart as ts,
              cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
              cast(null as decimal(16,4)) as price
   from ops_monitor.st_monitor_energy_diff_hour
   where 1=1
     and station_id = %1
     and energy_type = %2
     and energy_cal_config_flag = 1
     and station_cal_config_flag = 0
     and ts >= _twstart and ts < _twend;

-- stream_monitor_load_stat_96point  [Running]
create stream ops_monitor.stream_monitor_load_stat_96point
interval(15m) sliding(15m)
from ops_monitor.st_monitor_data_realtime
partition by tbname, monitor_common_code, station_id, line_id, device_id
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(2m) | max_delay(2m) | fill_history_first('2026-08-01 00:00:00') | pre_filter(energy_cal_config_flag = 1 and device_type_code in ('1005', '1052', '1053', '1054')))
into ops_monitor.st_monitor_load_stat_96point
output_subtable(concat('point96_load_', %1))
tags(
  monitor_common_code binary(128) as %2,
  station_id bigint as %3,
  line_id bigint as %4,
  device_id bigint as %5
)
as select
              _twstart as ts,
              cast(last(m.current_value) - first(m.current_value) as decimal(16,4)) as energy_consumption,
              cast((last(m.current_value) - first(m.current_value)) * 4 as decimal(16,4)) as avg_load,
              cast(first(m.current_value) as decimal(16,4)) as start_val,
              cast(last(m.current_value) as decimal(16,4)) as end_val
   from %tbname m
   where 1=1
     and m.energy_cal_config_flag = 1
     and m.device_type_code in ('1005', '1052', '1053', '1054')
     and m.ts >= _twstart and m.ts < _twend;

-- stream_energy_type_energy_stat_hour  [Running]
create stream ops_monitor.stream_energy_type_energy_stat_hour
interval(1h) sliding(1h)
from ops_monitor.st_monitor_energy_diff_hour
partition by energy_type, station_id, line_id
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
into ops_monitor.st_energy_type_energy_stat_hour
output_subtable(concat('hour_energy_type_dves_', cast(%1 as varchar), '_', cast(%2 as varchar), '_', cast(%3 as varchar)))
tags(
  energy_type int as %1,
  station_id bigint as %2,
  line_id bigint as %3
)
as select
              _twstart as ts,
              cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
              cast(null as decimal(16,4)) as price
   from ops_monitor.st_monitor_energy_diff_hour
   where 1=1
     and energy_type = %1
     and station_id = %2
     and line_id = %3
     and energy_cal_config_flag = 1
     and ts >= _twstart and ts < _twend;

-- stream_monitor_energy_diff_hour  [Running]
create stream ops_monitor.stream_monitor_energy_diff_hour
interval(1h) sliding(1h)
from ops_monitor.st_monitor_data_realtime
partition by tbname, monitor_common_code, station_id, remote_type, device_id, monitor_device_id, line_id, dept_id, energy_type, energy_cal_config_flag, station_cal_config_flag, device_type_code, monitor_type, monitor_type_code
STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(1m) | max_delay(1m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1 ))
into ops_monitor.st_monitor_energy_diff_hour
output_subtable(concat('hour_energy_diff_', %1))
tags(
  monitor_common_code binary(128) as %2,
  station_id bigint as %3,
  remote_type int as %4,
  device_id bigint as %5,
  monitor_device_id bigint as %6,
  line_id bigint as %7,
  dept_id bigint as %8,
  energy_type int as %9,
  energy_cal_config_flag int as %10,
  station_cal_config_flag int as %11,
  device_type_code binary(32) as %12,
  monitor_type int as %13,
  monitor_type_code binary(32) as %14
)
as select
              _twstart as ts,
              cast((sum(last_chg)) as decimal(16,4)) as energy_diff
   from %tbname
   where 1=1
     and energy_cal_config_flag = 1
     and ts >= _twstart and ts < _twend;
```

## 4. 触发表与两种写入

### 4.1 实时采集表 `st_monitor_data_realtime` 的结构

普通列 3 个：`ts TIMESTAMP`、`current_value DECIMAL(16, 4)`、`last_chg DECIMAL(16, 4)`。

标签 18 个：`monitor_common_code VARCHAR`、`station_id BIGINT`、`remote_type INT`、`device_id BIGINT`、`monitor_device_id BIGINT`、`line_id BIGINT`、`dept_id BIGINT`、`energy_type INT`、`energy_cal_config_flag INT`、`station_cal_config_flag INT`、`device_type_code VARCHAR`、`monitor_device_type_code VARCHAR`、`monitor_type INT`、`monitor_type_code VARCHAR`、`monitor_description VARCHAR`、`dept_ancestors VARCHAR`、`register_number VARCHAR`、`unit VARCHAR`。

子表数量：979,273（`information_schema.ins_tables` 里按超级表数的）。其中标签 `energy_cal_config_flag = 1`、也就是参与用能计算的子表有 8,267 张。

### 4.2 实时链路怎么写

- 服务从消息队列收到点位数据后写实时超级表，语句是 `ASYNC_INSERT INTO ? USING st_monitor_data_realtime TAGS(18 个占位符) VALUES(?,?,?)`，没有列名列表。子表名是 `rt_` 加 32 位十六进制串。
- 每行三个值：`ts` 是采集时间；`current_value` 是处理这条消息时该点位缓存里的最新值；`last_chg` 是 `current_value` 减上一次写入的值，负数按 0。
- 采集时间比当前时间早 35 分钟以上的消息在入口丢弃。比缓存里最新时间旧、但不到 35 分钟的消息不丢弃，照样写一行：`ts` 是旧的采集时间，值取缓存里的最新值，`last_chg` 是 0。
- 服务重启或缓存重建后「上一次写入的值」为空，会到 TDengine 里查这个点位的最新值做基线；查不到就把这一条当基线；查询失败则这一行 `last_chg` 按 0，下一条再查。
- 所以按序到达的行带着全部增量，迟到行不带增量。

### 4.3 迁移程序怎么写

- 从 MongoDB 分页读历史数据，每批 1 万条，写进同一张实时超级表的同名子表，`ts` 是历史的采集时间。同一子表同一时间戳再写一次就是整行替换。
- 写入的时间范围固定是 2026-12-06 09:00 ~ 2026-12-12 08:55。每批约 0.6 秒，其中 TDengine 写入约 0.45~0.5 秒，折合每秒约 1.6 万行。
- 每个站所回灌完，迁移程序自己用 SQL 把这个站所的流产出重算一遍并写入各输出表，其中包括 `st_monitor_energy_diff_hour`，而它是下游 5 条流的触发表。也就是说，流在回灌期间做的这些计算和迁移程序是重复的。
- 迁移程序不建流、不删流、不停流。

### 4.4 实时数据的现状

- 用能点位的实时数据最后一次写入是 2026-12-20 10:15:33，之后没有新的实时用能数据。实时链路本身在跑，别的点位一直在写。所以查询时写进触发表、`energy_cal_config_flag = 1` 的行全部是回灌行。
- 最近 7 天用能点位的实时数据共 56,259,176 行，时间范围 2026-12-16 14:16:25 ~ 2026-12-20 10:15:33。

## 5. 实测现象

### 5.1 内存与换页

- 12-20 那一次（系统 sar，10 分钟粒度）：taosd 常驻 08:30 是 14.6G，09:10 是 19.1G，10:00 是 26G，12:20 是 34.7G；页缓存从 6.2G 掉到 0.5G；交换已用在 09:20 之前平在 7.52G，10:00 是 14.0G，11:20 是 20.6G；换出从每秒 2~4 页涨到 09:20 的 203、10:00 的 2210；交换分区从每秒 5~10 次读涨到 10:00 的 4598 次（99% 忙）；整盘从 59~67% 到 10:00 的 100%（等待 65~133 毫秒）；iowait 从 2~3% 到 45.8%；迁移写入从每 10 分钟 1300 万行掉到 11:00 的约 100 行。换页比内存晚 50 分钟，磁盘打满比内存晚 90 分钟。
- 12-19（涨 21G）、12-17（涨 8G）是同样的过程。没有「磁盘先忙、内存后涨」的例子。taosd 过 19~22G 就一定换页。
- 回灌停下来、流任务在 12-20 14:12 重新部署之后，taosd 回到 10G 多一点并一直平着（见 5.5 节）。

### 5.2 回灌期间的平静基线（今天 14:44~16:10，每 10 秒采样）

- taosd 常驻 12.3~13.7G，另被换出 1.8G。
- 6 个 `vnode-st-reader` 线程每个一直 90~97%；`snode-stream-ru` 约 60~68 个线程合计 2~15%；`vnode-query` 89 个线程平时 0%。
- taosd 次缺页每秒 23~40 万次，其中 97%~98% 在 `vnode-st-reader` 线程上。
- `snode-stream-ru` 线程不断新建，每 10 秒 2~26 个，寿命多在 0.05 秒左右。

### 5.3 taosd 日志（取最近 40 万行，共 88 分钟）

- `cache expired since new commit occurs, remove the cache and load from disk, vgId:N, fid:N, suid:N, commitTs:N, new commitTs:N`：215,153 行，占 54%，每分钟 533~4742 条，一直有，分布在各个 vgroup 上。
- `[KEYOP] op=stream-trigger-fire phase=START` 和 `phase=STEP`：各 14,012 行，约每分钟 159 次。
- 没有带 recalc、disorder、expired、undeploy 字样的日志行。

### 5.4 流的指标

- 14:30：`stream_monitor_load_all_stat_min` 输出 424 行/秒、结果延迟 271 秒；`stream_monitor_energy_diff_hour` 输出 17 行/秒、结果延迟 1548 秒。
- 2026-12-21 16:36：`realtime_lag_ms` 是 9210~38786；`history_progress_pct` 8 条都是 100；`runner_result_latency_avg_1m_ms` 是 101071.14098231828~128249.4847651255（见第 9 节）。
- 三条直连流各有 1 个 Runner 在 12-21 08:22:17、08:29:54、08:46:00 被重建；回灌是 08:20 重新开始的。
- `stream_monitor_load_stat_96point` 整条是 Idle：它的 `pre_filter` 限定了 4 种设备类型，现在没有符合条件的实时数据。

### 5.5 内存时间线

取自 TDengine 自己的监控库，30 秒一点，这里按 30 分钟取平均；写入行数是全库每 30 分钟的写入行数（含实时写入和回灌）。范围 12-17 00:00 ~ 12-21 12:30，共 218 个半小时。

这 218 个半小时里 taosd 常驻的最低均值是 5.1G，单点最高是 35.2G。

从这张表里能直接看到四件事：

- 半小时均值超过 19G 的时段一共 4 段：12-17 06:00 ~ 12-17 06:30（最高 22.3G）、12-19 05:00 ~ 12-19 08:30（最高 28.6G）、12-20 02:00 ~ 12-20 03:00（最高 19.3G）、12-20 09:00 ~ 12-20 13:30（最高 33.7G）。
- 12-20 那一次：半小时均值从 12-20 08:30 的 16.2G 一路涨到 12-20 11:30 的 33.7G，12-20 12:30 回到 21.5G。
- 今天回灌是 08:20 重新开始的。12-21 08:30 ~ 12-21 12:30 这 9 个半小时里，写入量是每半小时 1933~2786 万行，taosd 的半小时均值一直在 10.2~10.6G。
- 回灌停着的 12-20 14:30 ~ 12-21 08:00（36 个半小时），半小时均值一直在 10.3~10.5G。

| 时间（半小时） | taosd 常驻均值(G) | 最低(G) | 最高(G) | 页缓存均值(G) | 空闲均值(G) | 写入行数(万行) |
|---|---|---|---|---|---|---|
| 12-17 00:00 | 15.6 | 15.3 | 16.0 | 4.7 | 32.2 | 146 |
| 12-17 00:30 | 15.4 | 15.1 | 15.7 | 4.8 | 32.2 | 145 |
| 12-17 01:00 | 15.2 | 14.8 | 15.7 | 4.8 | 32.4 | 153 |
| 12-17 01:30 | 15.1 | 14.7 | 15.5 | 4.9 | 32.4 | 150 |
| 12-17 02:00 | 15.3 | 14.9 | 15.7 | 4.9 | 32.2 | 146 |
| 12-17 02:30 | 15.1 | 14.6 | 15.6 | 4.9 | 32.3 | 143 |
| 12-17 03:00 | 15.1 | 14.4 | 15.6 | 4.9 | 32.5 | 147 |
| 12-17 03:30 | 15.1 | 14.7 | 15.5 | 4.9 | 32.4 | 146 |
| 12-17 04:00 | 15.2 | 14.7 | 15.7 | 4.9 | 32.3 | 143 |
| 12-17 04:30 | 15.4 | 15.0 | 15.9 | 5.0 | 32.0 | 155 |
| 12-17 05:00 | 15.2 | 14.8 | 15.7 | 5.0 | 32.2 | 134 |
| 12-17 05:30 | 15.1 | 14.7 | 15.7 | 5.0 | 32.3 | 157 |
| 12-17 06:00 | 20.3 | 15.6 | 22.7 | 4.4 | 27.7 | 78 |
| 12-17 06:30 | 22.3 | 15.0 | 24.9 | 4.4 | 25.6 | 103 |
| 12-17 07:00 | 14.7 | 14.0 | 15.4 | 4.4 | 33.3 | 152 |
| 12-17 07:30 | 14.6 | 13.8 | 15.5 | 4.4 | 33.4 | 137 |
| 12-17 08:00 | 14.7 | 14.2 | 15.5 | 4.4 | 33.3 | 153 |
| 12-17 08:30 | 14.8 | 14.0 | 15.6 | 4.8 | 16.4 | 837 |
| 12-17 09:00 | 14.3 | 13.9 | 15.0 | 6.1 | 2.4 | 2414 |
| 12-17 09:30 | 14.8 | 13.8 | 16.8 | 5.7 | 0.9 | 2354 |
| 12-17 10:00 | 16.1 | 11.1 | 19.4 | 4.3 | 2.7 | 1798 |
| 12-17 10:30 | 15.7 | 13.2 | 19.7 | 5.5 | 0.8 | 3005 |
| 12-17 11:00 | 7.0 | 0.7 | 15.5 | 7.7 | 6.8 | 750 |
| 12-17 11:30 | 6.6 | 3.3 | 10.2 | 9.2 | 21.0 | 195 |
| 12-17 12:00 | 12.4 | 10.3 | 14.0 | 9.5 | 31.0 | 49 |
| 12-17 12:30 | 14.6 | 13.9 | 15.3 | 9.6 | 28.9 | 53 |
| 12-17 13:00 | 15.2 | 14.9 | 15.5 | 9.7 | 28.2 | 58 |
| 12-17 13:30 | 15.1 | 4.2 | 15.9 | 9.7 | 14.1 | 358 |
| 12-17 14:00 | 10.4 | 5.3 | 12.0 | 8.4 | 3.4 | 2836 |
| 12-17 14:30 | 12.4 | 11.6 | 12.9 | 8.5 | 0.5 | 2802 |
| 12-17 15:00 | 11.0 | 0.6 | 13.2 | 7.9 | 2.4 | 2449 |
| 12-17 15:30 | 5.1 | 2.0 | 8.5 | 9.3 | 6.4 | 1372 |
| 12-17 16:00 | 10.6 | 5.7 | 12.7 | 8.5 | 1.4 | 1604 |
| 12-17 16:30 | 8.6 | 6.8 | 9.3 | 8.9 | 3.0 | 727 |
| 12-17 17:00 | 9.3 | 9.0 | 9.9 | 10.0 | 1.1 | 1743 |
| 12-17 17:30 | 9.0 | 4.9 | 9.8 | 10.1 | 1.4 | 1741 |
| 12-17 18:00 | 11.1 | 8.4 | 12.2 | 8.8 | 0.6 | 1698 |
| 12-17 18:30 | 12.3 | 11.3 | 13.3 | 7.6 | 0.4 | 1691 |
| 12-17 19:00 | 12.9 | 12.8 | 13.3 | 7.0 | 0.4 | 1645 |
| 12-17 19:30 | 13.1 | 12.7 | 13.6 | 6.9 | 0.4 | 1652 |
| 12-17 20:00 | 13.5 | 13.4 | 13.7 | 6.4 | 0.4 | 1614 |
| 12-17 20:30 | 13.6 | 13.4 | 13.8 | 6.4 | 0.4 | 1699 |
| 12-17 21:00 | 13.9 | 13.7 | 14.4 | 6.0 | 0.4 | 1634 |
| 12-17 21:30 | 14.3 | 13.9 | 14.9 | 5.7 | 0.4 | 1630 |
| 12-17 22:00 | 14.7 | 14.5 | 15.2 | 5.4 | 0.4 | 1672 |
| 12-17 22:30 | 14.9 | 14.7 | 15.3 | 5.1 | 0.4 | 1547 |
| 12-17 23:00 | 15.0 | 14.9 | 15.3 | 5.0 | 0.4 | 1570 |
| 12-17 23:30 | 15.2 | 14.9 | 15.7 | 4.8 | 0.4 | 1539 |
| 12-18 00:00 | 15.2 | 15.0 | 15.7 | 4.7 | 0.4 | 1502 |
| 12-18 00:30 | 15.5 | 15.2 | 15.9 | 4.6 | 0.4 | 1556 |
| 12-18 01:00 | 15.4 | 15.2 | 15.8 | 4.6 | 0.4 | 1487 |
| 12-18 01:30 | 15.6 | 15.3 | 16.2 | 4.5 | 0.4 | 1520 |
| 12-18 02:00 | 15.6 | 15.4 | 16.1 | 4.5 | 0.4 | 1502 |
| 12-18 02:30 | 15.4 | 15.1 | 15.6 | 4.7 | 0.4 | 1595 |
| 12-18 03:00 | 15.3 | 14.9 | 15.9 | 4.7 | 0.4 | 1619 |
| 12-18 03:30 | 15.6 | 15.1 | 16.0 | 4.5 | 0.4 | 1425 |
| 12-18 04:00 | 15.7 | 15.4 | 16.3 | 4.4 | 0.4 | 1473 |
| 12-18 04:30 | 15.8 | 15.7 | 16.3 | 4.2 | 0.4 | 1462 |
| 12-18 05:00 | 15.7 | 15.3 | 15.9 | 4.3 | 0.4 | 1661 |
| 12-18 05:30 | 15.5 | 15.4 | 16.0 | 4.6 | 0.4 | 1571 |
| 12-18 06:00 | 15.6 | 15.4 | 16.3 | 4.4 | 0.4 | 1553 |
| 12-18 06:30 | 15.8 | 15.6 | 16.3 | 4.3 | 0.4 | 1567 |
| 12-18 07:00 | 10.6 | 6.1 | 16.1 | 6.3 | 3.6 | 1843 |
| 12-18 07:30 | 6.4 | 6.2 | 7.1 | 10.3 | 3.8 | 1993 |
| 12-18 08:00 | 7.0 | 6.7 | 7.4 | 12.6 | 0.8 | 1981 |
| 12-18 08:30 | 7.4 | 6.9 | 7.9 | 12.3 | 0.6 | 2004 |
| 12-18 09:00 | 8.1 | 7.7 | 8.8 | 11.5 | 0.5 | 1955 |
| 12-18 09:30 | 8.7 | 8.2 | 9.0 | 11.0 | 0.5 | 1953 |
| 12-18 10:00 | 8.7 | 8.6 | 9.3 | 11.0 | 0.5 | 1948 |
| 12-18 10:30 | 8.9 | 8.5 | 9.4 | 10.8 | 0.5 | 1305 |
| 12-18 11:00 | 9.7 | 9.4 | 9.9 | 10.1 | 0.4 | 670 |
| 12-18 11:30 | 9.6 | 9.5 | 10.0 | 10.1 | 0.5 | 1617 |
| 12-18 12:00 | 9.2 | 8.9 | 9.6 | 10.3 | 0.6 | 1805 |
| 12-18 12:30 | 9.5 | 9.2 | 10.0 | 10.2 | 0.4 | 1944 |
| 12-18 13:00 | 9.7 | 9.5 | 10.4 | 9.9 | 0.5 | 1969 |
| 12-18 13:30 | 9.7 | 9.3 | 10.1 | 10.0 | 0.5 | 1483 |
| 12-18 14:00 | 9.5 | 9.4 | 9.8 | 9.7 | 1.1 | 64 |
| 12-18 14:30 | 10.0 | 9.5 | 10.6 | 9.0 | 1.2 | 1053 |
| 12-18 15:00 | 10.4 | 10.2 | 10.8 | 9.3 | 0.4 | 1877 |
| 12-18 15:30 | 10.0 | 9.6 | 10.5 | 9.6 | 0.4 | 1864 |
| 12-18 16:00 | 10.1 | 9.9 | 10.6 | 9.5 | 0.4 | 1896 |
| 12-18 16:30 | 10.3 | 10.0 | 10.7 | 9.3 | 0.4 | 1933 |
| 12-18 17:00 | 10.4 | 10.3 | 10.9 | 9.3 | 0.4 | 1904 |
| 12-18 17:30 | 11.5 | 10.3 | 13.0 | 9.0 | 4.5 | 1212 |
| 12-18 18:00 | 12.4 | 12.3 | 12.8 | 7.3 | 0.4 | 5601 |
| 12-18 18:30 | 9.7 | 7.4 | 10.5 | 9.4 | 0.9 | 4224 |
| 12-18 19:00 | 10.7 | 10.0 | 11.4 | 8.9 | 0.4 | 4112 |
| 12-18 19:30 | 11.9 | 11.0 | 12.7 | 7.6 | 0.4 | 4303 |
| 12-18 20:00 | 12.8 | 12.5 | 13.3 | 6.8 | 0.4 | 4214 |
| 12-18 20:30 | 12.6 | 12.4 | 13.1 | 7.0 | 0.4 | 4193 |
| 12-18 21:00 | 12.4 | 12.2 | 12.8 | 7.1 | 0.4 | 4269 |
| 12-18 21:30 | 12.4 | 12.3 | 12.9 | 7.1 | 0.4 | 4272 |
| 12-18 22:00 | 12.3 | 12.2 | 12.7 | 7.3 | 0.4 | 4222 |
| 12-18 22:30 | 12.2 | 11.8 | 12.5 | 7.4 | 0.4 | 4255 |
| 12-18 23:00 | 12.8 | 12.5 | 13.3 | 6.7 | 0.4 | 4083 |
| 12-18 23:30 | 12.5 | 12.0 | 13.1 | 7.1 | 0.4 | 4179 |
| 12-19 00:00 | 12.2 | 12.0 | 12.6 | 7.4 | 0.4 | 4212 |
| 12-19 00:30 | 12.3 | 12.1 | 12.8 | 7.2 | 0.4 | 4292 |
| 12-19 01:00 | 12.5 | 12.3 | 12.9 | 7.1 | 0.4 | 4202 |
| 12-19 01:30 | 12.5 | 12.2 | 12.8 | 7.1 | 0.4 | 4147 |
| 12-19 02:00 | 12.7 | 12.4 | 13.0 | 6.9 | 0.4 | 4237 |
| 12-19 02:30 | 12.6 | 12.3 | 13.2 | 6.9 | 0.4 | 4225 |
| 12-19 03:00 | 11.8 | 7.8 | 13.5 | 7.3 | 0.7 | 1911 |
| 12-19 03:30 | 14.8 | 13.1 | 16.4 | 4.7 | 0.4 | 1866 |
| 12-19 04:00 | 10.3 | 9.1 | 16.2 | 8.3 | 1.4 | 2174 |
| 12-19 04:30 | 11.7 | 9.1 | 14.7 | 7.7 | 0.6 | 1976 |
| 12-19 05:00 | 19.3 | 15.3 | 22.7 | 1.7 | 0.6 | 1159 |
| 12-19 05:30 | 24.0 | 22.0 | 26.6 | 1.2 | 0.6 | 652 |
| 12-19 06:00 | 27.3 | 25.1 | 29.4 | 1.2 | 0.8 | 410 |
| 12-19 06:30 | 26.9 | 24.9 | 29.2 | 1.3 | 1.3 | 333 |
| 12-19 07:00 | 28.6 | 27.4 | 29.7 | 1.4 | 0.7 | 712 |
| 12-19 07:30 | 28.3 | 26.9 | 29.5 | 1.4 | 0.7 | 851 |
| 12-19 08:00 | 28.4 | 26.8 | 30.0 | 1.2 | 0.6 | 542 |
| 12-19 08:30 | 26.1 | 21.6 | 30.6 | 1.9 | 1.5 | 1298 |
| 12-19 09:00 | 15.9 | 9.8 | 22.6 | 6.7 | 1.8 | 4630 |
| 12-19 09:30 | 10.9 | 9.9 | 12.2 | 11.7 | 0.8 | 4289 |
| 12-19 10:00 | 11.7 | 10.8 | 12.9 | 10.9 | 0.4 | 4133 |
| 12-19 10:30 | 12.6 | 12.0 | 13.2 | 9.9 | 0.4 | 4144 |
| 12-19 11:00 | 12.8 | 12.4 | 13.7 | 9.6 | 0.5 | 4240 |
| 12-19 11:30 | 13.3 | 12.7 | 13.9 | 9.0 | 0.5 | 4128 |
| 12-19 12:00 | 13.4 | 12.8 | 14.1 | 8.9 | 0.5 | 3957 |
| 12-19 12:30 | 13.3 | 12.8 | 14.0 | 8.9 | 0.6 | 4137 |
| 12-19 13:00 | 13.5 | 12.9 | 14.3 | 8.7 | 0.5 | 4018 |
| 12-19 13:30 | 13.6 | 12.9 | 14.8 | 8.6 | 0.6 | 4054 |
| 12-19 14:00 | 14.2 | 13.6 | 15.3 | 8.0 | 0.6 | 3978 |
| 12-19 14:30 | 14.7 | 13.9 | 15.7 | 7.6 | 0.5 | 4012 |
| 12-19 15:00 | 14.1 | 8.8 | 15.2 | 7.9 | 0.8 | 3876 |
| 12-19 15:30 | 13.8 | 9.3 | 16.6 | 8.0 | 1.0 | 3769 |
| 12-19 16:00 | 10.7 | 9.8 | 11.9 | 11.3 | 0.8 | 4150 |
| 12-19 16:30 | 11.5 | 10.9 | 13.0 | 10.9 | 0.4 | 3951 |
| 12-19 17:00 | 13.4 | 9.1 | 17.7 | 8.2 | 1.1 | 3819 |
| 12-19 17:30 | 10.7 | 9.9 | 11.7 | 10.9 | 1.1 | 4011 |
| 12-19 18:00 | 11.3 | 10.7 | 13.3 | 11.0 | 0.5 | 4015 |
| 12-19 18:30 | 12.9 | 12.1 | 14.6 | 9.2 | 0.5 | 3863 |
| 12-19 19:00 | 13.7 | 12.9 | 14.6 | 8.6 | 0.4 | 3968 |
| 12-19 19:30 | 15.0 | 14.1 | 16.0 | 7.2 | 0.5 | 3791 |
| 12-19 20:00 | 15.0 | 14.2 | 15.9 | 7.2 | 0.5 | 3935 |
| 12-19 20:30 | 14.6 | 13.6 | 15.7 | 7.6 | 0.5 | 3875 |
| 12-19 21:00 | 14.5 | 10.0 | 15.3 | 7.6 | 0.6 | 3983 |
| 12-19 21:30 | 14.6 | 9.0 | 17.3 | 7.3 | 0.7 | 3866 |
| 12-19 22:00 | 17.3 | 16.7 | 18.0 | 4.9 | 0.4 | 3805 |
| 12-19 22:30 | 17.9 | 17.5 | 18.8 | 4.4 | 0.4 | 3776 |
| 12-19 23:00 | 12.6 | 10.0 | 18.4 | 8.8 | 1.3 | 3900 |
| 12-19 23:30 | 11.7 | 11.1 | 12.7 | 10.6 | 0.4 | 4153 |
| 12-20 00:00 | 12.3 | 11.3 | 13.0 | 10.0 | 0.4 | 4051 |
| 12-20 00:30 | 13.2 | 12.3 | 14.1 | 9.1 | 0.4 | 4165 |
| 12-20 01:00 | 13.1 | 9.2 | 15.1 | 8.7 | 0.9 | 3999 |
| 12-20 01:30 | 18.2 | 15.3 | 20.4 | 4.1 | 0.4 | 3872 |
| 12-20 02:00 | 19.2 | 18.8 | 20.5 | 3.2 | 0.4 | 3755 |
| 12-20 02:30 | 19.3 | 19.0 | 19.7 | 3.1 | 0.4 | 3672 |
| 12-20 03:00 | 19.2 | 9.3 | 20.2 | 2.8 | 0.9 | 3687 |
| 12-20 03:30 | 11.4 | 10.0 | 13.3 | 10.2 | 1.1 | 4019 |
| 12-20 04:00 | 12.0 | 11.4 | 12.9 | 10.3 | 0.5 | 4035 |
| 12-20 04:30 | 13.0 | 12.0 | 15.1 | 9.2 | 0.5 | 4075 |
| 12-20 05:00 | 14.3 | 12.6 | 15.8 | 8.0 | 0.5 | 4080 |
| 12-20 05:30 | 14.9 | 14.2 | 15.4 | 7.4 | 0.4 | 4108 |
| 12-20 06:00 | 15.1 | 14.3 | 16.3 | 7.3 | 0.4 | 3978 |
| 12-20 06:30 | 15.4 | 14.5 | 16.1 | 6.9 | 0.4 | 4062 |
| 12-20 07:00 | 15.7 | 15.1 | 16.2 | 6.6 | 0.4 | 4091 |
| 12-20 07:30 | 16.5 | 15.6 | 17.7 | 5.9 | 0.4 | 3984 |
| 12-20 08:00 | 16.3 | 14.3 | 17.8 | 6.0 | 0.4 | 3968 |
| 12-20 08:30 | 16.2 | 14.7 | 18.0 | 6.1 | 0.4 | 3860 |
| 12-20 09:00 | 20.5 | 18.2 | 22.3 | 2.2 | 0.4 | 3376 |
| 12-20 09:30 | 24.7 | 22.0 | 26.7 | 1.2 | 0.4 | 1768 |
| 12-20 10:00 | 29.4 | 26.7 | 32.2 | 1.1 | 0.7 | 554 |
| 12-20 10:30 | 31.5 | 30.1 | 34.1 | 1.1 | 0.7 | 59 |
| 12-20 11:00 | 33.6 | 32.5 | 35.2 | 1.2 | 1.1 | 19 |
| 12-20 11:30 | 33.7 | 32.6 | 34.3 | 0.9 | 0.6 | 179 |
| 12-20 12:00 | 32.2 | 22.3 | 35.2 | 1.6 | 2.0 | 88 |
| 12-20 12:30 | 21.5 | 20.6 | 23.5 | 5.8 | 3.7 | 571 |
| 12-20 13:00 | 21.1 | 20.6 | 22.0 | 7.0 | 0.7 | 776 |
| 12-20 13:30 | 21.7 | 21.0 | 22.6 | 6.4 | 0.7 | 777 |
| 12-20 14:00 | 15.0 | 10.3 | 23.1 | 5.7 | 8.2 | 761 |
| 12-20 14:30 | 10.5 | 10.3 | 10.7 | 8.5 | 10.0 | 729 |
| 12-20 15:00 | 10.5 | 10.3 | 10.8 | 9.5 | 8.9 | 730 |
| 12-20 15:30 | 10.5 | 10.3 | 10.8 | 9.9 | 8.5 | 738 |
| 12-20 16:00 | 10.4 | 10.3 | 10.7 | 10.2 | 8.2 | 733 |
| 12-20 16:30 | 10.4 | 10.4 | 10.8 | 10.6 | 7.8 | 738 |
| 12-20 17:00 | 10.5 | 10.3 | 10.9 | 10.9 | 7.4 | 732 |
| 12-20 17:30 | 10.5 | 10.3 | 10.9 | 11.2 | 7.1 | 739 |
| 12-20 18:00 | 10.4 | 10.3 | 10.8 | 11.4 | 6.8 | 715 |
| 12-20 18:30 | 10.4 | 10.3 | 10.8 | 11.7 | 6.5 | 742 |
| 12-20 19:00 | 10.4 | 10.3 | 10.7 | 12.0 | 6.3 | 750 |
| 12-20 19:30 | 10.4 | 10.3 | 10.9 | 12.2 | 6.1 | 742 |
| 12-20 20:00 | 10.4 | 10.3 | 10.8 | 12.5 | 5.8 | 735 |
| 12-20 20:30 | 10.4 | 10.3 | 10.7 | 12.8 | 5.5 | 740 |
| 12-20 21:00 | 10.4 | 10.3 | 10.7 | 13.0 | 5.2 | 734 |
| 12-20 21:30 | 10.4 | 10.3 | 10.8 | 13.3 | 4.9 | 726 |
| 12-20 22:00 | 10.4 | 10.3 | 10.8 | 13.5 | 4.7 | 735 |
| 12-20 22:30 | 10.4 | 10.3 | 10.7 | 13.8 | 4.4 | 740 |
| 12-20 23:00 | 10.3 | 10.3 | 10.6 | 14.1 | 4.1 | 737 |
| 12-20 23:30 | 10.4 | 10.3 | 10.8 | 14.4 | 3.9 | 725 |
| 12-21 00:00 | 10.4 | 10.3 | 10.7 | 14.7 | 3.5 | 738 |
| 12-21 00:30 | 10.4 | 10.3 | 10.7 | 14.9 | 3.2 | 738 |
| 12-21 01:00 | 10.4 | 10.3 | 10.7 | 15.2 | 3.0 | 734 |
| 12-21 01:30 | 10.4 | 10.3 | 10.7 | 15.5 | 2.7 | 717 |
| 12-21 02:00 | 10.4 | 10.3 | 10.7 | 15.7 | 2.5 | 738 |
| 12-21 02:30 | 10.3 | 10.3 | 10.6 | 16.0 | 2.3 | 737 |
| 12-21 03:00 | 10.3 | 10.3 | 10.4 | 16.3 | 2.0 | 734 |
| 12-21 03:30 | 10.3 | 10.2 | 10.8 | 16.5 | 1.7 | 717 |
| 12-21 04:00 | 10.3 | 10.2 | 10.7 | 16.8 | 1.4 | 738 |
| 12-21 04:30 | 10.4 | 10.3 | 10.6 | 17.1 | 1.0 | 713 |
| 12-21 05:00 | 10.4 | 10.3 | 10.7 | 17.3 | 0.8 | 737 |
| 12-21 05:30 | 10.4 | 10.3 | 10.8 | 17.4 | 0.7 | 737 |
| 12-21 06:00 | 10.4 | 10.3 | 10.7 | 17.4 | 0.7 | 727 |
| 12-21 06:30 | 10.4 | 10.3 | 10.7 | 17.5 | 0.7 | 724 |
| 12-21 07:00 | 10.4 | 10.3 | 10.7 | 17.5 | 0.6 | 737 |
| 12-21 07:30 | 10.3 | 10.2 | 10.6 | 17.5 | 0.7 | 737 |
| 12-21 08:00 | 10.3 | 10.2 | 10.6 | 17.1 | 0.8 | 810 |
| 12-21 08:30 | 10.4 | 10.3 | 10.7 | 13.1 | 0.6 | 1933 |
| 12-21 09:00 | 10.5 | 10.3 | 10.8 | 11.4 | 0.7 | 2736 |
| 12-21 09:30 | 10.5 | 10.4 | 10.9 | 11.3 | 0.5 | 2770 |
| 12-21 10:00 | 10.6 | 10.4 | 11.0 | 11.0 | 0.8 | 2744 |
| 12-21 10:30 | 10.6 | 10.5 | 11.1 | 11.1 | 0.7 | 2751 |
| 12-21 11:00 | 10.5 | 10.2 | 10.9 | 10.7 | 1.3 | 2786 |
| 12-21 11:30 | 10.4 | 10.2 | 10.9 | 11.5 | 0.6 | 2775 |
| 12-21 12:00 | 10.2 | 9.7 | 10.7 | 11.2 | 1.0 | 2732 |
| 12-21 12:30 | 10.2 | 9.8 | 10.8 | 11.4 | 0.9 | 2767 |

## 6. 已经排除的

- 写入速度、每批单独提交：12-18 写入和读池排队都最重的时候（每小时写入 8000 多万行），taosd 一直在 13.5G 以下；12-20 09:00~12:10 写入掉到接近 0 的时候，内存反而涨得最凶。
- 文件合并（4 天里 3 次）、查询线程池被打满（20 次流任务被撤掉之前的 3 分钟里，查询池排队都是 0）、站所有没有实时数据。
- 一次对照：今天 15:00 前后因为几条大范围的只读查询，磁盘被打满约 3 分钟（等盘线程 32 个、盘 100%），期间 taosd 内存没有上涨。所以磁盘打满是内存上涨的结果，不是原因。

## 7. 官方文档的说法和我们查到的数据

### 7.1 官方文档（3.4 版）

- 超出 WATERMARK 的乱序数据、同时间戳的更新、删除，靠重算来保证结果正确。
- 乱序数据对普通窗口触发：默认重算，可选忽略（`IGNORE_DISORDER`）。`IGNORE_DISORDER` 忽略的乱序，也包括对已写入数据的更新。
- `EXPIRED_TIME`：比「分组内最新事件时间减 exp_time」还早的数据算过期。过期数据不自动触发计算或重算，但不影响计算范围。按事件时间顺序写入的数据不会过期。
- `STOP STREAM` 持久有效，重启不恢复；`START STREAM` 不带 `IGNORE UNTREATED` 会把停止期间写入的数据按历史补算一遍。
- 3.4.4.2 的版本说明里，没有针对「流计算内存持续上涨」或「读线程吃满」的修复条目。

### 7.2 数据

- 回灌的时间范围固定是 2026-12-06 09:00 ~ 2026-12-12 08:55。
- 参与用能计算的 8,267 张子表，按最后一行的时间分：8,211 张的最后一行在 2026-12-20 10:00 之后，16 张在 12-12 09:00 ~ 12-20 10:00 之间，40 张只有回灌范围内的数据。所以 99.5% 的子表上，回灌行都比分组内最新数据早 4~14 天，属于超出 WATERMARK 的乱序数据。
- 正常链路：12-19 20:00~20:10 和 12-20 07:00~07:10 两个窗口共 465,777 行，其中带增量的 152,177 行，和按时间顺序算出来的差分逐行一致；没有发现旧消息后到、排在增量行前面的情况。
- `EXPIRED_TIME` 和 `IGNORE_DISORDER` 都挡不住那 40 张只有回灌数据的子表：对它们来说，回灌是按时间顺序写入的。

### 7.3 我们的初步判断（推断）

- 回灌期间真正吃资源的在流「读数据」这一段：6 个读线程吃满，缓存失效重读的日志刷屏，而触发计算只有每分钟 159 次。乱序判断发生在读之后，所以关掉乱序重算，未必能压住读线程和内存。
- 没有直接证据说明涨出来的内存具体是哪一块持有的，TDengine 没有按组件拆开的内存指标。间接证据是：内存只在流任务被撤掉时回落，不回灌不涨，一回灌就涨。

## 8. 想请你回答的问题

1. 按第 5 节的现象，最可能持有这些内存的是哪一块（Reader 的缓存、重算的状态、检查点，或者别的）？可以用什么指标、日志或配置去证实？
2. 给流加 `EXPIRED_TIME` 或 `IGNORE_DISORDER` 并重建，对「读线程吃满」「缓存失效重读」「内存上涨」分别会有什么效果？如果瓶颈在触发判断之前，除了停流，还有什么办法能让回灌的历史数据不进流？
3. 下面几种做法对我们正常实时链路的计算结果各有什么影响：`IGNORE_DISORDER`、`EXPIRED_TIME`、用 `PRE_FILTER` 配一列来源标记、单独建一张只放实时数据的触发表？请结合 4.2 节的写入语义，以及下游 5 条流（上游同一小时的结果会反复更新）来看。
4. 第 9 节和附录里的任务结构（每个 vgroup 两个 Reader、3 个部署组、下游 93 个 Runner、直连 3 个）是这个版本的正常形态吗？Runner 反复重建、`realtime_lag_ms` 10~20 秒、`runner_result_latency_avg_1m_ms` 约 10 万，有没有已知问题？升到 3.4.4.2 值得吗？
5. `realtime_lag_ms`、`runner_result_latency_avg_1m_ms`、`history_progress_pct` 这三列的准确定义是什么？
6. 针对「流在跑，同时要回灌大量历史数据」这种场景，你建议的做法和参数（读线程数、`streamBufferSize`、`cachemodel`、WAL 相关等）是什么？回灌结束以后怎么恢复流，才不会触发大规模的历史补算？

## 9. 现查结果（两条只读 SQL，查询时间 2026-12-21 16:36:20）

### 9.1 `information_schema.ins_streams`（10 行）

```sql
SELECT
    stream_name,
    status,
    realtime_lag_ms,
    input_rows_per_sec_1m,
    output_rows_per_sec_1m,
    runner_result_latency_avg_1m_ms,
    history_progress_pct,
    message
FROM information_schema.ins_streams;
```

| stream_name | status | realtime_lag_ms | input_rows_per_sec_1m | output_rows_per_sec_1m | runner_result_latency_avg_1m_ms | history_progress_pct | message |
|---|---|---|---|---|---|---|---|
| stream_monitor_stat_day | Stopped | NULL | NULL | NULL | NULL | NULL |  |
| stream_monitor_stat_hour | Stopped | NULL | NULL | NULL | NULL | NULL |  |
| stream_device_energy_stat_hour_other | Running | 14548 | 0 | 7.133333333333334 | 106773.4190186916 | 100 | Running start from: 2026-12-17 15:25:20.984 |
| stream_dept_energy_stat_hour | Running | 14804 | 0 | 0 | NULL | 100 | Running start from: 2026-12-17 15:25:19.774 |
| stream_monitor_load_all_stat_min | Running | 38786 | 0 | 126.16666666666667 | 128249.4847651255 | 100 | Running start from: 2026-12-20 14:12:43.995 |
| stream_device_energy_stat_hour_cm | Running | 9210 | 0 | 16.966666666666665 | 101071.14098231828 | 100 | Running start from: 2026-12-19 08:46:43.076 |
| stream_station_energy_stat_hour | Running | 9662 | 0 | 0 | NULL | 100 | Running start from: 2026-12-17 15:25:20.380 |
| stream_monitor_load_stat_96point | Running | 15112 | 0 | 0 | NULL | 100 | Running start from: 2026-12-17 15:25:17.960 |
| stream_energy_type_energy_stat_hour | Running | 11058 | 0 | 7.233333333333333 | 105664.63803211009 | 100 | Running start from: 2026-12-17 15:25:19.169 |
| stream_monitor_energy_diff_hour | Running | 11193 | 0 | 0 | NULL | 100 | Running start from: 2026-12-20 14:12:44.600 |

### 9.2 `information_schema.ins_stream_tasks`（962 行）

```sql
SELECT
    stream_name,
    task_id,
    type,
    node_type,
    node_id,
    status,
    start_time,
    last_update,
    input_rows_per_sec_1m,
    output_rows_per_sec_1m,
    runner_result_latency_avg_1m_ms,
    message
FROM information_schema.ins_stream_tasks;
```

这张表一共 17 列，查询取了 12 列。没取的 5 列是 `stream_id`、`serious_id`、`deploy_id`、`task_idx`、`extra_info`，后三列的分组统计在附录里。

每行 12 列，用 ` | ` 分隔，顺序同上面的 SELECT。`last_update` 共 4 个不同取值，范围 2026-12-21 16:36:18.469 ~ 2026-12-21 16:36:20.890。

```
stream_name | task_id | type | node_type | node_id | status | start_time | last_update | input_rows_per_sec_1m | output_rows_per_sec_1m | runner_result_latency_avg_1m_ms | message
stream_device_energy_stat_hour_other | 186a2 | Reader | vnode | 3 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a3 | Reader | vnode | 4 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a4 | Reader | vnode | 5 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a5 | Reader | vnode | 6 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a6 | Reader | vnode | 7 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a7 | Reader | vnode | 8 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a8 | Reader | vnode | 9 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a9 | Reader | vnode | 10 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186aa | Reader | vnode | 11 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ab | Reader | vnode | 12 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ac | Reader | vnode | 13 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ad | Reader | vnode | 14 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ae | Reader | vnode | 15 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186af | Reader | vnode | 16 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b0 | Reader | vnode | 17 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b1 | Reader | vnode | 18 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b2 | Reader | vnode | 19 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b3 | Reader | vnode | 20 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b4 | Reader | vnode | 21 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b5 | Reader | vnode | 22 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b6 | Reader | vnode | 23 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b7 | Reader | vnode | 24 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b8 | Reader | vnode | 25 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186b9 | Reader | vnode | 26 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ba | Reader | vnode | 27 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186bb | Reader | vnode | 28 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186bc | Reader | vnode | 29 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186bd | Reader | vnode | 30 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186be | Reader | vnode | 31 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186bf | Reader | vnode | 32 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c0 | Reader | vnode | 3 | Running | 2026-12-17 15:43:08.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c1 | Reader | vnode | 4 | Running | 2026-12-17 15:43:05.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c2 | Reader | vnode | 5 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c3 | Reader | vnode | 6 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c4 | Reader | vnode | 7 | Running | 2026-12-17 15:42:56.710 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c5 | Reader | vnode | 8 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c6 | Reader | vnode | 9 | Running | 2026-12-17 15:42:35.534 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c7 | Reader | vnode | 10 | Running | 2026-12-17 15:42:32.511 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c8 | Reader | vnode | 11 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186c9 | Reader | vnode | 12 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ca | Reader | vnode | 13 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186cb | Reader | vnode | 14 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186cc | Reader | vnode | 15 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186cd | Reader | vnode | 16 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ce | Reader | vnode | 17 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186cf | Reader | vnode | 18 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d0 | Reader | vnode | 19 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d1 | Reader | vnode | 20 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d2 | Reader | vnode | 21 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d3 | Reader | vnode | 22 | Running | 2026-12-17 15:42:08.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d4 | Reader | vnode | 23 | Running | 2026-12-17 15:42:05.285 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d5 | Reader | vnode | 24 | Running | 2026-12-17 15:41:50.160 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d6 | Reader | vnode | 25 | Running | 2026-12-17 15:41:47.134 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d7 | Reader | vnode | 26 | Running | 2026-12-17 15:41:38.060 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d8 | Reader | vnode | 27 | Running | 2026-12-17 15:41:32.010 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186d9 | Reader | vnode | 28 | Running | 2026-12-17 15:41:22.934 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186da | Reader | vnode | 29 | Running | 2026-12-17 15:41:07.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186db | Reader | vnode | 30 | Running | 2026-12-17 15:41:01.760 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186dc | Reader | vnode | 31 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186dd | Reader | vnode | 32 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186a1 | Trigger | snode | 1 | Running | 2026-12-17 15:25:20.984 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186de | Runner | snode | 1 | Running | 2026-12-17 15:43:45.104 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186df | Runner | snode | 1 | Running | 2026-12-17 15:43:26.955 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e0 | Runner | snode | 1 | Running | 2026-12-17 15:43:23.931 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e1 | Runner | snode | 1 | Running | 2026-12-17 15:43:23.931 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e2 | Runner | snode | 1 | Running | 2026-12-17 15:43:20.905 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e3 | Runner | snode | 1 | Running | 2026-12-17 15:43:17.885 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e4 | Runner | snode | 1 | Running | 2026-12-17 15:43:11.834 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e5 | Runner | snode | 1 | Running | 2026-12-17 15:43:08.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e6 | Runner | snode | 1 | Running | 2026-12-17 15:43:08.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e7 | Runner | snode | 1 | Running | 2026-12-17 15:43:02.760 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e8 | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186e9 | Runner | snode | 1 | Running | 2026-12-17 15:42:56.710 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ea | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186eb | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ec | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ed | Runner | snode | 1 | Running | 2026-12-17 15:42:41.585 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ee | Runner | snode | 1 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ef | Runner | snode | 1 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f0 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f1 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f2 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f3 | Runner | snode | 1 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f4 | Runner | snode | 1 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f5 | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f6 | Runner | snode | 1 | Running | 2026-12-17 15:42:08.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f7 | Runner | snode | 1 | Running | 2026-12-17 15:41:59.235 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f8 | Runner | snode | 1 | Running | 2026-12-17 15:41:50.160 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186f9 | Runner | snode | 1 | Running | 2026-12-17 15:41:44.110 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186fa | Runner | snode | 1 | Running | 2026-12-17 15:41:04.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186fb | Runner | snode | 1 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186fc | Runner | snode | 1 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
stream_device_energy_stat_hour_other | 186fd | Runner | snode | 1 | Running | 2026-12-17 15:43:05.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186fe | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 186ff | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18700 | Runner | snode | 1 | Running | 2026-12-17 15:42:56.710 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18701 | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18702 | Runner | snode | 1 | Running | 2026-12-17 15:42:35.534 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18703 | Runner | snode | 1 | Running | 2026-12-17 15:42:32.511 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18704 | Runner | snode | 1 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18705 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18706 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18707 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18708 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18709 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1870a | Runner | snode | 1 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1870b | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1870c | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1870d | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1870e | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1870f | Runner | snode | 1 | Running | 2026-12-17 15:42:08.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18710 | Runner | snode | 1 | Running | 2026-12-17 15:42:05.285 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18711 | Runner | snode | 1 | Running | 2026-12-17 15:41:50.160 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18712 | Runner | snode | 1 | Running | 2026-12-17 15:41:47.134 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18713 | Runner | snode | 1 | Running | 2026-12-17 15:41:38.060 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18714 | Runner | snode | 1 | Running | 2026-12-17 15:41:32.010 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18715 | Runner | snode | 1 | Running | 2026-12-17 15:41:22.934 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18716 | Runner | snode | 1 | Running | 2026-12-17 15:41:07.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18717 | Runner | snode | 1 | Running | 2026-12-17 15:41:01.760 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18718 | Runner | snode | 1 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18719 | Runner | snode | 1 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1871a | Runner | snode | 1 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1871b | Runner | snode | 1 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | 0.16666666666666666 | 103246.5047 | 
stream_device_energy_stat_hour_other | 1871c | Runner | snode | 1 | Running | 2026-12-17 15:44:54.685 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1871d | Runner | snode | 1 | Running | 2026-12-17 15:44:51.660 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1871e | Runner | snode | 1 | Running | 2026-12-17 15:44:51.660 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1871f | Runner | snode | 1 | Running | 2026-12-17 15:44:48.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18720 | Runner | snode | 1 | Running | 2026-12-17 15:44:48.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18721 | Runner | snode | 1 | Running | 2026-12-17 15:44:42.585 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18722 | Runner | snode | 1 | Running | 2026-12-17 15:44:39.560 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18723 | Runner | snode | 1 | Running | 2026-12-17 15:44:24.434 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18724 | Runner | snode | 1 | Running | 2026-12-17 15:44:21.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18725 | Runner | snode | 1 | Running | 2026-12-17 15:44:18.384 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18726 | Runner | snode | 1 | Running | 2026-12-17 15:44:18.384 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18727 | Runner | snode | 1 | Running | 2026-12-17 15:44:12.334 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18728 | Runner | snode | 1 | Running | 2026-12-17 15:44:12.334 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18729 | Runner | snode | 1 | Running | 2026-12-17 15:44:09.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1872a | Runner | snode | 1 | Running | 2026-12-17 15:44:09.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1872b | Runner | snode | 1 | Running | 2026-12-17 15:44:03.260 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1872c | Runner | snode | 1 | Running | 2026-12-17 15:44:00.230 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1872d | Runner | snode | 1 | Running | 2026-12-17 15:44:00.230 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1872e | Runner | snode | 1 | Running | 2026-12-17 15:44:00.230 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1872f | Runner | snode | 1 | Running | 2026-12-17 15:43:57.205 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18730 | Runner | snode | 1 | Running | 2026-12-17 15:43:57.205 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18731 | Runner | snode | 1 | Running | 2026-12-17 15:43:54.180 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18732 | Runner | snode | 1 | Running | 2026-12-17 15:43:54.180 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18733 | Runner | snode | 1 | Running | 2026-12-17 15:43:54.180 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18734 | Runner | snode | 1 | Running | 2026-12-17 15:43:48.130 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18735 | Runner | snode | 1 | Running | 2026-12-17 15:43:45.104 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18736 | Runner | snode | 1 | Running | 2026-12-17 15:43:36.033 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18737 | Runner | snode | 1 | Running | 2026-12-17 15:43:29.980 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18738 | Runner | snode | 1 | Running | 2026-12-17 15:43:05.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 18739 | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_other | 1873a | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | 6.966666666666667 | 106857.79495933015 | 
stream_dept_energy_stat_hour | 1873c | Reader | vnode | 3 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1873d | Reader | vnode | 4 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1873e | Reader | vnode | 5 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1873f | Reader | vnode | 6 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18740 | Reader | vnode | 7 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18741 | Reader | vnode | 8 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18742 | Reader | vnode | 9 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18743 | Reader | vnode | 10 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18744 | Reader | vnode | 11 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18745 | Reader | vnode | 12 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18746 | Reader | vnode | 13 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18747 | Reader | vnode | 14 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18748 | Reader | vnode | 15 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18749 | Reader | vnode | 16 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1874a | Reader | vnode | 17 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1874b | Reader | vnode | 18 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1874c | Reader | vnode | 19 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1874d | Reader | vnode | 20 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1874e | Reader | vnode | 21 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0.06666666666666667 | NULL | NULL | 
stream_dept_energy_stat_hour | 1874f | Reader | vnode | 22 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18750 | Reader | vnode | 23 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18751 | Reader | vnode | 24 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18752 | Reader | vnode | 25 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18753 | Reader | vnode | 26 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18754 | Reader | vnode | 27 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 1.5833333333333333 | NULL | NULL | 
stream_dept_energy_stat_hour | 18755 | Reader | vnode | 28 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18756 | Reader | vnode | 29 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18757 | Reader | vnode | 30 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 2.45 | NULL | NULL | 
stream_dept_energy_stat_hour | 18758 | Reader | vnode | 31 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 18759 | Reader | vnode | 32 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_dept_energy_stat_hour | 1875a | Reader | vnode | 3 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1875b | Reader | vnode | 4 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1875c | Reader | vnode | 5 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1875d | Reader | vnode | 6 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1875e | Reader | vnode | 7 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1875f | Reader | vnode | 8 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18760 | Reader | vnode | 9 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18761 | Reader | vnode | 10 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18762 | Reader | vnode | 11 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18763 | Reader | vnode | 12 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18764 | Reader | vnode | 13 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18765 | Reader | vnode | 14 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18766 | Reader | vnode | 15 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18767 | Reader | vnode | 16 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18768 | Reader | vnode | 17 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18769 | Reader | vnode | 18 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1876a | Reader | vnode | 19 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1876b | Reader | vnode | 20 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1876c | Reader | vnode | 21 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1876d | Reader | vnode | 22 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1876e | Reader | vnode | 23 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1876f | Reader | vnode | 24 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18770 | Reader | vnode | 25 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18771 | Reader | vnode | 26 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18772 | Reader | vnode | 27 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18773 | Reader | vnode | 28 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18774 | Reader | vnode | 29 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18775 | Reader | vnode | 30 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18776 | Reader | vnode | 31 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18777 | Reader | vnode | 32 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1873b | Trigger | snode | 1 | Running | 2026-12-17 15:25:19.774 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18778 | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18779 | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1877a | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1877b | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1877c | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1877d | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1877e | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1877f | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18780 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18781 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18782 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18783 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18784 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18785 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18786 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18787 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18788 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18789 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1878a | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1878b | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1878c | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1878d | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1878e | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1878f | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18790 | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18791 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18792 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18793 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18794 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18795 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18796 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
stream_dept_energy_stat_hour | 18797 | Runner | snode | 1 | Running | 2026-12-17 16:04:39.306 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18798 | Runner | snode | 1 | Running | 2026-12-17 16:04:39.306 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 18799 | Runner | snode | 1 | Running | 2026-12-17 16:04:18.130 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1879a | Runner | snode | 1 | Running | 2026-12-17 16:04:15.105 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1879b | Runner | snode | 1 | Running | 2026-12-17 16:04:09.055 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1879c | Runner | snode | 1 | Running | 2026-12-17 16:04:03.005 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1879d | Runner | snode | 1 | Running | 2026-12-17 16:03:50.905 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1879e | Runner | snode | 1 | Running | 2026-12-17 16:03:47.880 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 1879f | Runner | snode | 1 | Running | 2026-12-17 16:03:44.855 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a0 | Runner | snode | 1 | Running | 2026-12-17 16:03:41.830 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a1 | Runner | snode | 1 | Running | 2026-12-17 16:03:20.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a2 | Runner | snode | 1 | Running | 2026-12-17 16:03:17.630 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a3 | Runner | snode | 1 | Running | 2026-12-17 16:03:05.531 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a4 | Runner | snode | 1 | Running | 2026-12-17 16:03:02.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a5 | Runner | snode | 1 | Running | 2026-12-17 16:02:59.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a6 | Runner | snode | 1 | Running | 2026-12-17 16:02:59.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a7 | Runner | snode | 1 | Running | 2026-12-17 16:02:35.280 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a8 | Runner | snode | 1 | Running | 2026-12-17 16:02:29.230 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187a9 | Runner | snode | 1 | Running | 2026-12-17 16:02:23.180 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187aa | Runner | snode | 1 | Running | 2026-12-17 16:02:14.105 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187ab | Runner | snode | 1 | Running | 2026-12-17 16:02:08.055 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187ac | Runner | snode | 1 | Running | 2026-12-17 16:02:05.030 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187ad | Runner | snode | 1 | Running | 2026-12-17 16:02:02.005 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187ae | Runner | snode | 1 | Running | 2026-12-17 16:01:49.906 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187af | Runner | snode | 1 | Running | 2026-12-17 16:01:22.680 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b0 | Runner | snode | 1 | Running | 2026-12-17 16:01:10.580 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b1 | Runner | snode | 1 | Running | 2026-12-17 16:00:10.080 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b2 | Runner | snode | 1 | Running | 2026-12-17 16:00:04.030 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b3 | Runner | snode | 1 | Running | 2026-12-17 15:59:45.880 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b4 | Runner | snode | 1 | Running | 2026-12-17 15:59:30.756 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b5 | Runner | snode | 1 | Running | 2026-12-17 15:59:30.756 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
stream_dept_energy_stat_hour | 187b6 | Runner | snode | 1 | Running | 2026-12-19 03:48:33.016 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b7 | Runner | snode | 1 | Running | 2026-12-19 03:48:33.016 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b8 | Runner | snode | 1 | Running | 2026-12-19 03:48:08.815 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187b9 | Runner | snode | 1 | Running | 2026-12-19 03:47:53.690 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187ba | Runner | snode | 1 | Running | 2026-12-19 03:47:50.665 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187bb | Runner | snode | 1 | Running | 2026-12-19 03:47:41.590 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187bc | Runner | snode | 1 | Running | 2026-12-19 03:46:50.150 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187bd | Runner | snode | 1 | Running | 2026-12-19 03:46:41.075 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187be | Runner | snode | 1 | Running | 2026-12-19 03:46:38.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187bf | Runner | snode | 1 | Running | 2026-12-19 03:46:22.900 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c0 | Runner | snode | 1 | Running | 2026-12-19 03:46:19.875 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c1 | Runner | snode | 1 | Running | 2026-12-19 03:46:01.725 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c2 | Runner | snode | 1 | Running | 2026-12-19 03:41:29.476 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c3 | Runner | snode | 1 | Running | 2026-12-19 03:39:43.600 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c4 | Runner | snode | 1 | Running | 2026-12-19 03:39:34.525 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c5 | Runner | snode | 1 | Running | 2026-12-19 03:39:28.476 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c6 | Runner | snode | 1 | Running | 2026-12-19 03:39:22.426 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c7 | Runner | snode | 1 | Running | 2026-12-19 03:39:07.301 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c8 | Runner | snode | 1 | Running | 2026-12-19 03:38:31.000 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187c9 | Runner | snode | 1 | Running | 2026-12-19 03:38:27.975 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187ca | Runner | snode | 1 | Running | 2026-12-19 03:38:24.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187cb | Runner | snode | 1 | Running | 2026-12-19 03:38:24.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187cc | Runner | snode | 1 | Running | 2026-12-19 03:38:06.800 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187cd | Runner | snode | 1 | Running | 2026-12-19 03:37:48.650 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187ce | Runner | snode | 1 | Running | 2026-12-19 03:36:33.026 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187cf | Runner | snode | 1 | Running | 2026-12-19 03:36:30.000 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187d0 | Runner | snode | 1 | Running | 2026-12-19 03:35:53.700 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187d1 | Runner | snode | 1 | Running | 2026-12-19 03:35:35.550 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187d2 | Runner | snode | 1 | Running | 2026-12-19 03:35:29.500 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187d3 | Runner | snode | 1 | Running | 2026-12-19 03:35:26.475 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_dept_energy_stat_hour | 187d4 | Runner | snode | 1 | Running | 2026-12-19 03:35:26.475 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
stream_monitor_load_all_stat_min | 190be | Reader | vnode | 3 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190bf | Reader | vnode | 4 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c0 | Reader | vnode | 5 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c1 | Reader | vnode | 6 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c2 | Reader | vnode | 7 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c3 | Reader | vnode | 8 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c4 | Reader | vnode | 9 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c5 | Reader | vnode | 10 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c6 | Reader | vnode | 11 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c7 | Reader | vnode | 12 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c8 | Reader | vnode | 13 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190c9 | Reader | vnode | 14 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190ca | Reader | vnode | 15 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190cb | Reader | vnode | 16 | Running | 2026-12-20 14:12:56.095 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190cc | Reader | vnode | 17 | Running | 2026-12-20 14:12:56.095 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190cd | Reader | vnode | 18 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190ce | Reader | vnode | 19 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190cf | Reader | vnode | 20 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d0 | Reader | vnode | 21 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d1 | Reader | vnode | 22 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d2 | Reader | vnode | 23 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d3 | Reader | vnode | 24 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d4 | Reader | vnode | 25 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d5 | Reader | vnode | 26 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d6 | Reader | vnode | 27 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d7 | Reader | vnode | 28 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d8 | Reader | vnode | 29 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190d9 | Reader | vnode | 30 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190da | Reader | vnode | 31 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190db | Reader | vnode | 32 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_monitor_load_all_stat_min | 190dc | Reader | vnode | 3 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190dd | Reader | vnode | 4 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190de | Reader | vnode | 5 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190df | Reader | vnode | 6 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e0 | Reader | vnode | 7 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e1 | Reader | vnode | 8 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e2 | Reader | vnode | 9 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e3 | Reader | vnode | 10 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e4 | Reader | vnode | 11 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e5 | Reader | vnode | 12 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e6 | Reader | vnode | 13 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e7 | Reader | vnode | 14 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e8 | Reader | vnode | 15 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190e9 | Reader | vnode | 16 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190ea | Reader | vnode | 17 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190eb | Reader | vnode | 18 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190ec | Reader | vnode | 19 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190ed | Reader | vnode | 20 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190ee | Reader | vnode | 21 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190ef | Reader | vnode | 22 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f0 | Reader | vnode | 23 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f1 | Reader | vnode | 24 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f2 | Reader | vnode | 25 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f3 | Reader | vnode | 26 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f4 | Reader | vnode | 27 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f5 | Reader | vnode | 28 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f6 | Reader | vnode | 29 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f7 | Reader | vnode | 30 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f8 | Reader | vnode | 31 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190f9 | Reader | vnode | 32 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190bd | Trigger | snode | 1 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_monitor_load_all_stat_min | 190fa | Runner | snode | 1 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | 126.16666666666667 | 128249.4847651255 | 
stream_monitor_load_all_stat_min | 190fb | Runner | snode | 1 | Running | 2026-12-21 08:22:17.706 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
stream_monitor_load_all_stat_min | 190fc | Runner | snode | 1 | Running | 2026-12-21 08:29:54.475 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
stream_device_energy_stat_hour_cm | 18ca4 | Reader | vnode | 3 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ca5 | Reader | vnode | 4 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ca6 | Reader | vnode | 5 | Running | 2026-12-19 08:47:28.450 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ca7 | Reader | vnode | 6 | Running | 2026-12-19 08:47:28.450 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ca8 | Reader | vnode | 7 | Running | 2026-12-19 08:47:19.376 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ca9 | Reader | vnode | 8 | Running | 2026-12-19 08:47:07.275 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18caa | Reader | vnode | 9 | Running | 2026-12-19 08:54:25.920 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cab | Reader | vnode | 10 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cac | Reader | vnode | 11 | Running | 2026-12-19 08:48:22.900 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cad | Reader | vnode | 12 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cae | Reader | vnode | 13 | Running | 2026-12-19 08:48:22.900 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18caf | Reader | vnode | 14 | Running | 2026-12-19 08:47:25.425 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb0 | Reader | vnode | 15 | Running | 2026-12-19 08:48:28.950 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb1 | Reader | vnode | 16 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb2 | Reader | vnode | 17 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb3 | Reader | vnode | 18 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb4 | Reader | vnode | 19 | Running | 2026-12-19 08:49:02.225 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb5 | Reader | vnode | 20 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb6 | Reader | vnode | 21 | Running | 2026-12-19 08:47:37.525 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb7 | Reader | vnode | 22 | Running | 2026-12-19 08:49:41.551 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb8 | Reader | vnode | 23 | Running | 2026-12-19 08:47:19.376 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cb9 | Reader | vnode | 24 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cba | Reader | vnode | 25 | Running | 2026-12-19 08:47:25.425 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cbb | Reader | vnode | 26 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cbc | Reader | vnode | 27 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cbd | Reader | vnode | 28 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cbe | Reader | vnode | 29 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cbf | Reader | vnode | 30 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc0 | Reader | vnode | 31 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc1 | Reader | vnode | 32 | Running | 2026-12-19 08:47:34.500 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc2 | Reader | vnode | 3 | Running | 2026-12-19 09:10:55.139 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc3 | Reader | vnode | 4 | Running | 2026-12-19 09:10:36.991 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc4 | Reader | vnode | 5 | Running | 2026-12-19 09:10:18.840 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc5 | Reader | vnode | 6 | Running | 2026-12-19 09:10:09.760 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc6 | Reader | vnode | 7 | Running | 2026-12-19 09:09:15.300 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc7 | Reader | vnode | 8 | Running | 2026-12-19 09:09:09.250 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc8 | Reader | vnode | 9 | Running | 2026-12-19 09:09:06.225 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cc9 | Reader | vnode | 10 | Running | 2026-12-19 09:09:03.201 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cca | Reader | vnode | 11 | Running | 2026-12-19 09:09:00.175 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ccb | Reader | vnode | 12 | Running | 2026-12-19 09:08:45.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ccc | Reader | vnode | 13 | Running | 2026-12-19 09:08:38.995 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ccd | Reader | vnode | 14 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cce | Reader | vnode | 15 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ccf | Reader | vnode | 16 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd0 | Reader | vnode | 17 | Running | 2026-12-19 09:08:29.920 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd1 | Reader | vnode | 18 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd2 | Reader | vnode | 19 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd3 | Reader | vnode | 20 | Running | 2026-12-19 09:07:53.620 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd4 | Reader | vnode | 21 | Running | 2026-12-19 09:07:38.496 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd5 | Reader | vnode | 22 | Running | 2026-12-19 09:07:35.470 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd6 | Reader | vnode | 23 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd7 | Reader | vnode | 24 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd8 | Reader | vnode | 25 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cd9 | Reader | vnode | 26 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cda | Reader | vnode | 27 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cdb | Reader | vnode | 28 | Running | 2026-12-19 09:07:05.220 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cdc | Reader | vnode | 29 | Running | 2026-12-19 09:07:02.195 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cdd | Reader | vnode | 30 | Running | 2026-12-19 09:06:59.170 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cde | Reader | vnode | 31 | Running | 2026-12-19 09:06:56.145 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cdf | Reader | vnode | 32 | Running | 2026-12-19 09:06:50.095 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ca3 | Trigger | snode | 1 | Running | 2026-12-19 08:46:43.076 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce0 | Runner | snode | 1 | Running | 2026-12-19 09:22:52.135 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce1 | Runner | snode | 1 | Running | 2026-12-19 09:22:52.135 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce2 | Runner | snode | 1 | Running | 2026-12-19 09:22:49.110 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce3 | Runner | snode | 1 | Running | 2026-12-19 09:22:33.980 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce4 | Runner | snode | 1 | Running | 2026-12-19 09:22:30.956 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce5 | Runner | snode | 1 | Running | 2026-12-19 09:22:18.855 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce6 | Runner | snode | 1 | Running | 2026-12-19 09:21:48.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce7 | Runner | snode | 1 | Running | 2026-12-19 09:21:39.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce8 | Runner | snode | 1 | Running | 2026-12-19 09:21:18.357 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ce9 | Runner | snode | 1 | Running | 2026-12-19 09:20:42.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cea | Runner | snode | 1 | Running | 2026-12-19 09:20:32.975 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ceb | Runner | snode | 1 | Running | 2026-12-19 09:20:29.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cec | Runner | snode | 1 | Running | 2026-12-19 09:20:29.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18ced | Runner | snode | 1 | Running | 2026-12-19 09:20:26.926 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cee | Runner | snode | 1 | Running | 2026-12-19 09:20:02.725 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cef | Runner | snode | 1 | Running | 2026-12-19 09:19:59.700 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf0 | Runner | snode | 1 | Running | 2026-12-19 09:19:56.675 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf1 | Runner | snode | 1 | Running | 2026-12-19 09:18:10.796 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf2 | Runner | snode | 1 | Running | 2026-12-19 09:17:46.596 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf3 | Runner | snode | 1 | Running | 2026-12-19 09:17:40.545 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf4 | Runner | snode | 1 | Running | 2026-12-19 09:17:28.445 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf5 | Runner | snode | 1 | Running | 2026-12-19 09:17:22.395 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf6 | Runner | snode | 1 | Running | 2026-12-19 09:17:10.295 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf7 | Runner | snode | 1 | Running | 2026-12-19 09:16:03.741 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf8 | Runner | snode | 1 | Running | 2026-12-19 09:15:54.660 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cf9 | Runner | snode | 1 | Running | 2026-12-19 09:15:39.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cfa | Runner | snode | 1 | Running | 2026-12-19 09:15:27.430 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cfb | Runner | snode | 1 | Running | 2026-12-19 09:14:42.056 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cfc | Runner | snode | 1 | Running | 2026-12-19 09:14:26.930 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cfd | Runner | snode | 1 | Running | 2026-12-19 09:14:02.735 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18cfe | Runner | snode | 1 | Running | 2026-12-19 09:14:02.735 | 2026-12-21 16:36:20.285 | NULL | 0.26666666666666666 | 95911.295625 | 
stream_device_energy_stat_hour_cm | 18cff | Runner | snode | 1 | Running | 2026-12-19 09:10:36.991 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d00 | Runner | snode | 1 | Running | 2026-12-19 09:10:18.840 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d01 | Runner | snode | 1 | Running | 2026-12-19 09:10:09.760 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d02 | Runner | snode | 1 | Running | 2026-12-19 09:09:15.300 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d03 | Runner | snode | 1 | Running | 2026-12-19 09:09:09.250 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d04 | Runner | snode | 1 | Running | 2026-12-19 09:09:06.225 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d05 | Runner | snode | 1 | Running | 2026-12-19 09:09:03.201 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d06 | Runner | snode | 1 | Running | 2026-12-19 09:09:00.175 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d07 | Runner | snode | 1 | Running | 2026-12-19 09:08:45.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d08 | Runner | snode | 1 | Running | 2026-12-19 09:08:38.995 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d09 | Runner | snode | 1 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d0a | Runner | snode | 1 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d0b | Runner | snode | 1 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d0c | Runner | snode | 1 | Running | 2026-12-19 09:08:29.920 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d0d | Runner | snode | 1 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d0e | Runner | snode | 1 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d0f | Runner | snode | 1 | Running | 2026-12-19 09:07:53.620 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d10 | Runner | snode | 1 | Running | 2026-12-19 09:07:38.496 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d11 | Runner | snode | 1 | Running | 2026-12-19 09:07:35.470 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d12 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d13 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d14 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d15 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d16 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d17 | Runner | snode | 1 | Running | 2026-12-19 09:07:05.220 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d18 | Runner | snode | 1 | Running | 2026-12-19 09:07:02.195 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d19 | Runner | snode | 1 | Running | 2026-12-19 09:06:59.170 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d1a | Runner | snode | 1 | Running | 2026-12-19 09:06:56.145 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d1b | Runner | snode | 1 | Running | 2026-12-19 09:06:50.095 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d1c | Runner | snode | 1 | Running | 2026-12-19 09:06:47.070 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d1d | Runner | snode | 1 | Running | 2026-12-19 09:06:47.070 | 2026-12-21 16:36:20.285 | NULL | 16.7 | 101153.53372255489 | 
stream_device_energy_stat_hour_cm | 18d1e | Runner | snode | 1 | Running | 2026-12-19 09:23:49.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d1f | Runner | snode | 1 | Running | 2026-12-19 09:23:49.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d20 | Runner | snode | 1 | Running | 2026-12-19 09:23:49.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d21 | Runner | snode | 1 | Running | 2026-12-19 09:23:46.630 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d22 | Runner | snode | 1 | Running | 2026-12-19 09:23:46.630 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d23 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d24 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d25 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d26 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d27 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d28 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d29 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d2a | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d2b | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d2c | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d2d | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d2e | Runner | snode | 1 | Running | 2026-12-19 09:23:37.555 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d2f | Runner | snode | 1 | Running | 2026-12-19 09:23:37.555 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d30 | Runner | snode | 1 | Running | 2026-12-19 09:23:37.555 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d31 | Runner | snode | 1 | Running | 2026-12-19 09:23:34.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d32 | Runner | snode | 1 | Running | 2026-12-19 09:23:34.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d33 | Runner | snode | 1 | Running | 2026-12-19 09:23:31.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d34 | Runner | snode | 1 | Running | 2026-12-19 09:23:31.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d35 | Runner | snode | 1 | Running | 2026-12-19 09:23:31.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d36 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d37 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d38 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d39 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d3a | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d3b | Runner | snode | 1 | Running | 2026-12-19 09:23:25.455 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
stream_device_energy_stat_hour_cm | 18d3c | Runner | snode | 1 | Running | 2026-12-19 09:23:25.455 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
stream_station_energy_stat_hour | 188b0 | Reader | vnode | 3 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b1 | Reader | vnode | 4 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b2 | Reader | vnode | 5 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b3 | Reader | vnode | 6 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b4 | Reader | vnode | 7 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b5 | Reader | vnode | 8 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b6 | Reader | vnode | 9 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b7 | Reader | vnode | 10 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b8 | Reader | vnode | 11 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188b9 | Reader | vnode | 12 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188ba | Reader | vnode | 13 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188bb | Reader | vnode | 14 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188bc | Reader | vnode | 15 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188bd | Reader | vnode | 16 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188be | Reader | vnode | 17 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188bf | Reader | vnode | 18 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c0 | Reader | vnode | 19 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c1 | Reader | vnode | 20 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c2 | Reader | vnode | 21 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c3 | Reader | vnode | 22 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c4 | Reader | vnode | 23 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c5 | Reader | vnode | 24 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c6 | Reader | vnode | 25 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c7 | Reader | vnode | 26 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c8 | Reader | vnode | 27 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188c9 | Reader | vnode | 28 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188ca | Reader | vnode | 29 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188cb | Reader | vnode | 30 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188cc | Reader | vnode | 31 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188cd | Reader | vnode | 32 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_station_energy_stat_hour | 188ce | Reader | vnode | 3 | Running | 2026-12-17 16:09:09.144 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188cf | Reader | vnode | 4 | Running | 2026-12-17 16:09:06.120 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d0 | Reader | vnode | 5 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d1 | Reader | vnode | 6 | Running | 2026-12-17 16:08:50.995 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d2 | Reader | vnode | 7 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d3 | Reader | vnode | 8 | Running | 2026-12-17 16:08:17.716 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d4 | Reader | vnode | 9 | Running | 2026-12-17 16:08:14.690 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d5 | Reader | vnode | 10 | Running | 2026-12-17 16:08:08.635 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d6 | Reader | vnode | 11 | Running | 2026-12-17 16:08:05.610 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d7 | Reader | vnode | 12 | Running | 2026-12-17 16:07:47.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d8 | Reader | vnode | 13 | Running | 2026-12-17 16:07:26.280 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188d9 | Reader | vnode | 14 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188da | Reader | vnode | 15 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188db | Reader | vnode | 16 | Running | 2026-12-17 16:07:14.180 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188dc | Reader | vnode | 17 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188dd | Reader | vnode | 18 | Running | 2026-12-17 16:07:08.130 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188de | Reader | vnode | 19 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188df | Reader | vnode | 20 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e0 | Reader | vnode | 21 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e1 | Reader | vnode | 22 | Running | 2026-12-17 16:05:49.480 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e2 | Reader | vnode | 23 | Running | 2026-12-17 16:05:43.435 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e3 | Reader | vnode | 24 | Running | 2026-12-17 16:05:31.335 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e4 | Reader | vnode | 25 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e5 | Reader | vnode | 26 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e6 | Reader | vnode | 27 | Running | 2026-12-17 16:05:07.135 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e7 | Reader | vnode | 28 | Running | 2026-12-17 16:04:52.010 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e8 | Reader | vnode | 29 | Running | 2026-12-17 16:04:39.910 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188e9 | Reader | vnode | 30 | Running | 2026-12-17 16:04:18.735 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188ea | Reader | vnode | 31 | Running | 2026-12-17 16:03:45.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188eb | Reader | vnode | 32 | Running | 2026-12-17 16:03:36.385 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188af | Trigger | snode | 1 | Running | 2026-12-17 15:25:20.380 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188ec | Runner | snode | 1 | Running | 2026-12-17 16:09:06.120 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188ed | Runner | snode | 1 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188ee | Runner | snode | 1 | Running | 2026-12-17 16:08:50.995 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188ef | Runner | snode | 1 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f0 | Runner | snode | 1 | Running | 2026-12-17 16:08:17.716 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f1 | Runner | snode | 1 | Running | 2026-12-17 16:08:14.690 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f2 | Runner | snode | 1 | Running | 2026-12-17 16:08:08.635 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f3 | Runner | snode | 1 | Running | 2026-12-17 16:08:05.610 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f4 | Runner | snode | 1 | Running | 2026-12-17 16:07:47.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f5 | Runner | snode | 1 | Running | 2026-12-17 16:07:26.280 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f6 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f7 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f8 | Runner | snode | 1 | Running | 2026-12-17 16:07:14.180 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188f9 | Runner | snode | 1 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188fa | Runner | snode | 1 | Running | 2026-12-17 16:07:08.130 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188fb | Runner | snode | 1 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188fc | Runner | snode | 1 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188fd | Runner | snode | 1 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188fe | Runner | snode | 1 | Running | 2026-12-17 16:05:49.480 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 188ff | Runner | snode | 1 | Running | 2026-12-17 16:05:43.435 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18900 | Runner | snode | 1 | Running | 2026-12-17 16:05:31.335 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18901 | Runner | snode | 1 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18902 | Runner | snode | 1 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18903 | Runner | snode | 1 | Running | 2026-12-17 16:05:07.135 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18904 | Runner | snode | 1 | Running | 2026-12-17 16:04:52.010 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18905 | Runner | snode | 1 | Running | 2026-12-17 16:04:39.910 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18906 | Runner | snode | 1 | Running | 2026-12-17 16:04:18.735 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18907 | Runner | snode | 1 | Running | 2026-12-17 16:03:45.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18908 | Runner | snode | 1 | Running | 2026-12-17 16:03:36.385 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18909 | Runner | snode | 1 | Running | 2026-12-17 16:03:21.260 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1890a | Runner | snode | 1 | Running | 2026-12-17 16:03:21.260 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
stream_station_energy_stat_hour | 1890b | Runner | snode | 1 | Running | 2026-12-17 16:12:16.710 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1890c | Runner | snode | 1 | Running | 2026-12-17 16:11:46.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1890d | Runner | snode | 1 | Running | 2026-12-17 16:11:31.330 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1890e | Runner | snode | 1 | Running | 2026-12-17 16:11:16.205 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1890f | Runner | snode | 1 | Running | 2026-12-17 16:10:52.005 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18910 | Runner | snode | 1 | Running | 2026-12-17 16:10:36.875 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18911 | Runner | snode | 1 | Running | 2026-12-17 16:10:27.795 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18912 | Runner | snode | 1 | Running | 2026-12-17 16:10:09.645 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18913 | Runner | snode | 1 | Running | 2026-12-17 16:10:09.645 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18914 | Runner | snode | 1 | Running | 2026-12-17 16:09:57.545 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18915 | Runner | snode | 1 | Running | 2026-12-17 16:09:57.545 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18916 | Runner | snode | 1 | Running | 2026-12-17 16:09:45.445 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18917 | Runner | snode | 1 | Running | 2026-12-17 16:09:39.394 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18918 | Runner | snode | 1 | Running | 2026-12-17 16:09:24.270 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18919 | Runner | snode | 1 | Running | 2026-12-17 16:09:24.270 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1891a | Runner | snode | 1 | Running | 2026-12-17 16:09:00.070 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1891b | Runner | snode | 1 | Running | 2026-12-17 16:08:29.815 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1891c | Runner | snode | 1 | Running | 2026-12-17 16:08:23.765 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1891d | Runner | snode | 1 | Running | 2026-12-17 16:08:20.740 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1891e | Runner | snode | 1 | Running | 2026-12-17 16:08:17.716 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1891f | Runner | snode | 1 | Running | 2026-12-17 16:08:11.660 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18920 | Runner | snode | 1 | Running | 2026-12-17 16:08:08.635 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18921 | Runner | snode | 1 | Running | 2026-12-17 16:08:02.585 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18922 | Runner | snode | 1 | Running | 2026-12-17 16:07:59.560 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18923 | Runner | snode | 1 | Running | 2026-12-17 16:07:59.560 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18924 | Runner | snode | 1 | Running | 2026-12-17 16:07:47.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18925 | Runner | snode | 1 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18926 | Runner | snode | 1 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18927 | Runner | snode | 1 | Running | 2026-12-17 16:07:02.080 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18928 | Runner | snode | 1 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18929 | Runner | snode | 1 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
stream_station_energy_stat_hour | 1892a | Runner | snode | 1 | Running | 2026-12-17 16:13:32.335 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1892b | Runner | snode | 1 | Running | 2026-12-17 16:13:14.185 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1892c | Runner | snode | 1 | Running | 2026-12-17 16:13:05.111 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1892d | Runner | snode | 1 | Running | 2026-12-17 16:12:31.835 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1892e | Runner | snode | 1 | Running | 2026-12-17 16:12:04.609 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1892f | Runner | snode | 1 | Running | 2026-12-17 16:11:31.330 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18930 | Runner | snode | 1 | Running | 2026-12-17 16:11:25.280 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18931 | Runner | snode | 1 | Running | 2026-12-17 16:11:16.205 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18932 | Runner | snode | 1 | Running | 2026-12-17 16:11:04.105 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18933 | Runner | snode | 1 | Running | 2026-12-17 16:10:55.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18934 | Runner | snode | 1 | Running | 2026-12-17 16:10:52.005 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18935 | Runner | snode | 1 | Running | 2026-12-17 16:10:39.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18936 | Runner | snode | 1 | Running | 2026-12-17 16:10:36.875 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18937 | Runner | snode | 1 | Running | 2026-12-17 16:10:33.850 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18938 | Runner | snode | 1 | Running | 2026-12-17 16:10:33.850 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18939 | Runner | snode | 1 | Running | 2026-12-17 16:09:57.545 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1893a | Runner | snode | 1 | Running | 2026-12-17 16:09:09.144 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1893b | Runner | snode | 1 | Running | 2026-12-17 16:09:03.095 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1893c | Runner | snode | 1 | Running | 2026-12-17 16:09:00.070 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1893d | Runner | snode | 1 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1893e | Runner | snode | 1 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 1893f | Runner | snode | 1 | Running | 2026-12-17 16:08:47.969 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18940 | Runner | snode | 1 | Running | 2026-12-17 16:08:41.915 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18941 | Runner | snode | 1 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18942 | Runner | snode | 1 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18943 | Runner | snode | 1 | Running | 2026-12-17 16:08:32.840 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18944 | Runner | snode | 1 | Running | 2026-12-17 16:07:59.560 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18945 | Runner | snode | 1 | Running | 2026-12-17 16:07:50.485 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18946 | Runner | snode | 1 | Running | 2026-12-17 16:07:32.330 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18947 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_station_energy_stat_hour | 18948 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
stream_monitor_load_stat_96point | 1894a | Reader | vnode | 3 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1894b | Reader | vnode | 4 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1894c | Reader | vnode | 5 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1894d | Reader | vnode | 6 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1894e | Reader | vnode | 7 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1894f | Reader | vnode | 8 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18950 | Reader | vnode | 9 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18951 | Reader | vnode | 10 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18952 | Reader | vnode | 11 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18953 | Reader | vnode | 12 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18954 | Reader | vnode | 13 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18955 | Reader | vnode | 14 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18956 | Reader | vnode | 15 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18957 | Reader | vnode | 16 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18958 | Reader | vnode | 17 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18959 | Reader | vnode | 18 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1895a | Reader | vnode | 19 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1895b | Reader | vnode | 20 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1895c | Reader | vnode | 21 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1895d | Reader | vnode | 22 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1895e | Reader | vnode | 23 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 1895f | Reader | vnode | 24 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18960 | Reader | vnode | 25 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18961 | Reader | vnode | 26 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18962 | Reader | vnode | 27 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18963 | Reader | vnode | 28 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18964 | Reader | vnode | 29 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18965 | Reader | vnode | 30 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18966 | Reader | vnode | 31 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18967 | Reader | vnode | 32 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
stream_monitor_load_stat_96point | 18968 | Reader | vnode | 3 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18969 | Reader | vnode | 4 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1896a | Reader | vnode | 5 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1896b | Reader | vnode | 6 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1896c | Reader | vnode | 7 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1896d | Reader | vnode | 8 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1896e | Reader | vnode | 9 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1896f | Reader | vnode | 10 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18970 | Reader | vnode | 11 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18971 | Reader | vnode | 12 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18972 | Reader | vnode | 13 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18973 | Reader | vnode | 14 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18974 | Reader | vnode | 15 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18975 | Reader | vnode | 16 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18976 | Reader | vnode | 17 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18977 | Reader | vnode | 18 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18978 | Reader | vnode | 19 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18979 | Reader | vnode | 20 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1897a | Reader | vnode | 21 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1897b | Reader | vnode | 22 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1897c | Reader | vnode | 23 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1897d | Reader | vnode | 24 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1897e | Reader | vnode | 25 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 1897f | Reader | vnode | 26 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18980 | Reader | vnode | 27 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18981 | Reader | vnode | 28 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18982 | Reader | vnode | 29 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18983 | Reader | vnode | 30 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18984 | Reader | vnode | 31 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18985 | Reader | vnode | 32 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18949 | Trigger | snode | 1 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
stream_monitor_load_stat_96point | 18986 | Runner | snode | 1 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
stream_monitor_load_stat_96point | 18987 | Runner | snode | 1 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
stream_monitor_load_stat_96point | 18988 | Runner | snode | 1 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
stream_energy_type_energy_stat_hour | 1898a | Reader | vnode | 3 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1898b | Reader | vnode | 4 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1898c | Reader | vnode | 5 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1898d | Reader | vnode | 6 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1898e | Reader | vnode | 7 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1898f | Reader | vnode | 8 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18990 | Reader | vnode | 9 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18991 | Reader | vnode | 10 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18992 | Reader | vnode | 11 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18993 | Reader | vnode | 12 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18994 | Reader | vnode | 13 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18995 | Reader | vnode | 14 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.13333333333333333 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18996 | Reader | vnode | 15 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18997 | Reader | vnode | 16 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18998 | Reader | vnode | 17 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18999 | Reader | vnode | 18 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1899a | Reader | vnode | 19 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1899b | Reader | vnode | 20 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.13333333333333333 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1899c | Reader | vnode | 21 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1899d | Reader | vnode | 22 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1899e | Reader | vnode | 23 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 1899f | Reader | vnode | 24 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a0 | Reader | vnode | 25 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a1 | Reader | vnode | 26 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a2 | Reader | vnode | 27 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a3 | Reader | vnode | 28 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a4 | Reader | vnode | 29 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a5 | Reader | vnode | 30 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a6 | Reader | vnode | 31 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a7 | Reader | vnode | 32 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a8 | Reader | vnode | 3 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189a9 | Reader | vnode | 4 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189aa | Reader | vnode | 5 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ab | Reader | vnode | 6 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ac | Reader | vnode | 7 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ad | Reader | vnode | 8 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ae | Reader | vnode | 9 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189af | Reader | vnode | 10 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b0 | Reader | vnode | 11 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b1 | Reader | vnode | 12 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b2 | Reader | vnode | 13 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b3 | Reader | vnode | 14 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b4 | Reader | vnode | 15 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b5 | Reader | vnode | 16 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b6 | Reader | vnode | 17 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b7 | Reader | vnode | 18 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b8 | Reader | vnode | 19 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189b9 | Reader | vnode | 20 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ba | Reader | vnode | 21 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189bb | Reader | vnode | 22 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189bc | Reader | vnode | 23 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189bd | Reader | vnode | 24 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189be | Reader | vnode | 25 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189bf | Reader | vnode | 26 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c0 | Reader | vnode | 27 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c1 | Reader | vnode | 28 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c2 | Reader | vnode | 29 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c3 | Reader | vnode | 30 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c4 | Reader | vnode | 31 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c5 | Reader | vnode | 32 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18989 | Trigger | snode | 1 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c6 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c7 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c8 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189c9 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ca | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189cb | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189cc | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189cd | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ce | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189cf | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d0 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d1 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d2 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d3 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d4 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d5 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d6 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d7 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d8 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189d9 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189da | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189db | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189dc | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189dd | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189de | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189df | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e0 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e1 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e2 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e3 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e4 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | 0.26666666666666666 | 109887.57483333333 | 
stream_energy_type_energy_stat_hour | 189e5 | Runner | snode | 1 | Running | 2026-12-17 15:42:12.544 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e6 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e7 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e8 | Runner | snode | 1 | Running | 2026-12-17 15:42:06.494 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189e9 | Runner | snode | 1 | Running | 2026-12-17 15:42:06.494 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ea | Runner | snode | 1 | Running | 2026-12-17 15:41:54.394 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189eb | Runner | snode | 1 | Running | 2026-12-17 15:41:51.370 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ec | Runner | snode | 1 | Running | 2026-12-17 15:41:48.344 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ed | Runner | snode | 1 | Running | 2026-12-17 15:41:45.319 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ee | Runner | snode | 1 | Running | 2026-12-17 15:41:42.294 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ef | Runner | snode | 1 | Running | 2026-12-17 15:41:39.270 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f0 | Runner | snode | 1 | Running | 2026-12-17 15:41:33.219 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f1 | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f2 | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f3 | Runner | snode | 1 | Running | 2026-12-17 15:41:12.044 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f4 | Runner | snode | 1 | Running | 2026-12-17 15:41:05.995 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f5 | Runner | snode | 1 | Running | 2026-12-17 15:41:05.995 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f6 | Runner | snode | 1 | Running | 2026-12-17 15:41:02.969 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f7 | Runner | snode | 1 | Running | 2026-12-17 15:40:35.747 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f8 | Runner | snode | 1 | Running | 2026-12-17 15:40:26.669 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189f9 | Runner | snode | 1 | Running | 2026-12-17 15:40:26.669 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189fa | Runner | snode | 1 | Running | 2026-12-17 15:40:14.569 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189fb | Runner | snode | 1 | Running | 2026-12-17 15:40:11.544 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189fc | Runner | snode | 1 | Running | 2026-12-17 15:39:56.420 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189fd | Runner | snode | 1 | Running | 2026-12-17 15:39:20.120 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189fe | Runner | snode | 1 | Running | 2026-12-17 15:39:17.094 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 189ff | Runner | snode | 1 | Running | 2026-12-17 15:39:14.070 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a00 | Runner | snode | 1 | Running | 2026-12-17 15:39:14.070 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a01 | Runner | snode | 1 | Running | 2026-12-17 15:38:04.499 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a02 | Runner | snode | 1 | Running | 2026-12-17 15:37:52.400 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a03 | Runner | snode | 1 | Running | 2026-12-17 15:37:52.400 | 2026-12-21 16:36:19.680 | NULL | 6.966666666666667 | 105482.78907894736 | 
stream_energy_type_energy_stat_hour | 18a04 | Runner | snode | 1 | Running | 2026-12-17 15:42:57.920 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a05 | Runner | snode | 1 | Running | 2026-12-17 15:42:54.895 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a06 | Runner | snode | 1 | Running | 2026-12-17 15:42:45.819 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a07 | Runner | snode | 1 | Running | 2026-12-17 15:42:33.719 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a08 | Runner | snode | 1 | Running | 2026-12-17 15:42:33.719 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a09 | Runner | snode | 1 | Running | 2026-12-17 15:42:30.694 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a0a | Runner | snode | 1 | Running | 2026-12-17 15:42:24.644 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a0b | Runner | snode | 1 | Running | 2026-12-17 15:42:24.644 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a0c | Runner | snode | 1 | Running | 2026-12-17 15:42:15.569 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a0d | Runner | snode | 1 | Running | 2026-12-17 15:42:15.569 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a0e | Runner | snode | 1 | Running | 2026-12-17 15:42:12.544 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a0f | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a10 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a11 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a12 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a13 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a14 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a15 | Runner | snode | 1 | Running | 2026-12-17 15:42:03.470 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a16 | Runner | snode | 1 | Running | 2026-12-17 15:41:51.370 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a17 | Runner | snode | 1 | Running | 2026-12-17 15:41:51.370 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a18 | Runner | snode | 1 | Running | 2026-12-17 15:41:39.270 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a19 | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a1a | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a1b | Runner | snode | 1 | Running | 2026-12-17 15:41:05.995 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a1c | Runner | snode | 1 | Running | 2026-12-17 15:40:44.820 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a1d | Runner | snode | 1 | Running | 2026-12-17 15:40:35.747 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a1e | Runner | snode | 1 | Running | 2026-12-17 15:40:29.694 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a1f | Runner | snode | 1 | Running | 2026-12-17 15:40:26.669 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a20 | Runner | snode | 1 | Running | 2026-12-17 15:39:53.395 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a21 | Runner | snode | 1 | Running | 2026-12-17 15:39:50.369 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
stream_energy_type_energy_stat_hour | 18a22 | Runner | snode | 1 | Running | 2026-12-17 15:39:50.369 | 2026-12-21 16:36:19.680 | NULL | 0 | NULL | 
stream_monitor_energy_diff_hour | 1907e | Reader | vnode | 3 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1907f | Reader | vnode | 4 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19080 | Reader | vnode | 5 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19081 | Reader | vnode | 6 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19082 | Reader | vnode | 7 | Running | 2026-12-20 14:12:47.625 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19083 | Reader | vnode | 8 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19084 | Reader | vnode | 9 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19085 | Reader | vnode | 10 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19086 | Reader | vnode | 11 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19087 | Reader | vnode | 12 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19088 | Reader | vnode | 13 | Running | 2026-12-20 14:12:50.650 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19089 | Reader | vnode | 14 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1908a | Reader | vnode | 15 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1908b | Reader | vnode | 16 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 3.6 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1908c | Reader | vnode | 17 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1908d | Reader | vnode | 18 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1908e | Reader | vnode | 19 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1908f | Reader | vnode | 20 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19090 | Reader | vnode | 21 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19091 | Reader | vnode | 22 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19092 | Reader | vnode | 23 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19093 | Reader | vnode | 24 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 7.85 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19094 | Reader | vnode | 25 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19095 | Reader | vnode | 26 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19096 | Reader | vnode | 27 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19097 | Reader | vnode | 28 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19098 | Reader | vnode | 29 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 19099 | Reader | vnode | 30 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1909a | Reader | vnode | 31 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1909b | Reader | vnode | 32 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
stream_monitor_energy_diff_hour | 1909c | Reader | vnode | 3 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 1909d | Reader | vnode | 4 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 1909e | Reader | vnode | 5 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 1909f | Reader | vnode | 6 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a0 | Reader | vnode | 7 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a1 | Reader | vnode | 8 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a2 | Reader | vnode | 9 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a3 | Reader | vnode | 10 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a4 | Reader | vnode | 11 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a5 | Reader | vnode | 12 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a6 | Reader | vnode | 13 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a7 | Reader | vnode | 14 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a8 | Reader | vnode | 15 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190a9 | Reader | vnode | 16 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190aa | Reader | vnode | 17 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190ab | Reader | vnode | 18 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190ac | Reader | vnode | 19 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190ad | Reader | vnode | 20 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190ae | Reader | vnode | 21 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190af | Reader | vnode | 22 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b0 | Reader | vnode | 23 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b1 | Reader | vnode | 24 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b2 | Reader | vnode | 25 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b3 | Reader | vnode | 26 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b4 | Reader | vnode | 27 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b5 | Reader | vnode | 28 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b6 | Reader | vnode | 29 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b7 | Reader | vnode | 30 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b8 | Reader | vnode | 31 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190b9 | Reader | vnode | 32 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 1907d | Trigger | snode | 1 | Running | 2026-12-20 14:12:44.600 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
stream_monitor_energy_diff_hour | 190ba | Runner | snode | 1 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
stream_monitor_energy_diff_hour | 190bb | Runner | snode | 1 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
stream_monitor_energy_diff_hour | 190bc | Runner | snode | 1 | Running | 2026-12-21 08:46:00.059 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
```

## 附录 任务数统计（从 9.2 的结果里数出来的）

| 流 | Trigger | Reader | Runner | 合计 |
|---|---|---|---|---|
| stream_device_energy_stat_hour_other | 1 | 60 | 93 | 154 |
| stream_dept_energy_stat_hour | 1 | 60 | 93 | 154 |
| stream_monitor_load_all_stat_min | 1 | 60 | 3 | 64 |
| stream_device_energy_stat_hour_cm | 1 | 60 | 93 | 154 |
| stream_station_energy_stat_hour | 1 | 60 | 93 | 154 |
| stream_monitor_load_stat_96point | 1 | 60 | 3 | 64 |
| stream_energy_type_energy_stat_hour | 1 | 60 | 93 | 154 |
| stream_monitor_energy_diff_hour | 1 | 60 | 3 | 64 |
| **合计** | 8 | 480 | 474 | **962** |

`extra_info` 是任务角色：Reader 分 `trigReader` 和 `calcReader`；Runner 有 `topRunner`，其余 Runner 的角色为空。`deploy_id` 是部署组编号，`task_idx` 是同一角色同一部署组里的序号。

| 流 | 类型 | 角色（extra_info） | deploy_id | 个数 | task_idx |
|---|---|---|---|---|---|
| stream_dept_energy_stat_hour | Reader | calcReader | 0 | 30 | 0~29 |
| stream_dept_energy_stat_hour | Reader | trigReader | 0 | 30 | 0~0 |
| stream_dept_energy_stat_hour | Runner | （空） | 0 | 30 | 0~0 |
| stream_dept_energy_stat_hour | Runner | （空） | 1 | 30 | 0~0 |
| stream_dept_energy_stat_hour | Runner | （空） | 2 | 30 | 0~0 |
| stream_dept_energy_stat_hour | Runner | topRunner | 0 | 1 | 0~0 |
| stream_dept_energy_stat_hour | Runner | topRunner | 1 | 1 | 0~0 |
| stream_dept_energy_stat_hour | Runner | topRunner | 2 | 1 | 0~0 |
| stream_dept_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 |
| stream_device_energy_stat_hour_cm | Reader | calcReader | 0 | 30 | 0~29 |
| stream_device_energy_stat_hour_cm | Reader | trigReader | 0 | 30 | 0~0 |
| stream_device_energy_stat_hour_cm | Runner | （空） | 0 | 30 | 0~0 |
| stream_device_energy_stat_hour_cm | Runner | （空） | 1 | 30 | 0~0 |
| stream_device_energy_stat_hour_cm | Runner | （空） | 2 | 30 | 0~0 |
| stream_device_energy_stat_hour_cm | Runner | topRunner | 0 | 1 | 0~0 |
| stream_device_energy_stat_hour_cm | Runner | topRunner | 1 | 1 | 0~0 |
| stream_device_energy_stat_hour_cm | Runner | topRunner | 2 | 1 | 0~0 |
| stream_device_energy_stat_hour_cm | Trigger | （空） | 0 | 1 | 0~0 |
| stream_device_energy_stat_hour_other | Reader | calcReader | 0 | 30 | 0~29 |
| stream_device_energy_stat_hour_other | Reader | trigReader | 0 | 30 | 0~0 |
| stream_device_energy_stat_hour_other | Runner | （空） | 0 | 30 | 0~0 |
| stream_device_energy_stat_hour_other | Runner | （空） | 1 | 30 | 0~0 |
| stream_device_energy_stat_hour_other | Runner | （空） | 2 | 30 | 0~0 |
| stream_device_energy_stat_hour_other | Runner | topRunner | 0 | 1 | 0~0 |
| stream_device_energy_stat_hour_other | Runner | topRunner | 1 | 1 | 0~0 |
| stream_device_energy_stat_hour_other | Runner | topRunner | 2 | 1 | 0~0 |
| stream_device_energy_stat_hour_other | Trigger | （空） | 0 | 1 | 0~0 |
| stream_energy_type_energy_stat_hour | Reader | calcReader | 0 | 30 | 0~29 |
| stream_energy_type_energy_stat_hour | Reader | trigReader | 0 | 30 | 0~0 |
| stream_energy_type_energy_stat_hour | Runner | （空） | 0 | 30 | 0~0 |
| stream_energy_type_energy_stat_hour | Runner | （空） | 1 | 30 | 0~0 |
| stream_energy_type_energy_stat_hour | Runner | （空） | 2 | 30 | 0~0 |
| stream_energy_type_energy_stat_hour | Runner | topRunner | 0 | 1 | 0~0 |
| stream_energy_type_energy_stat_hour | Runner | topRunner | 1 | 1 | 0~0 |
| stream_energy_type_energy_stat_hour | Runner | topRunner | 2 | 1 | 0~0 |
| stream_energy_type_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 |
| stream_monitor_energy_diff_hour | Reader | calcReader | 0 | 30 | 0~29 |
| stream_monitor_energy_diff_hour | Reader | trigReader | 0 | 30 | 0~0 |
| stream_monitor_energy_diff_hour | Runner | topRunner | 0 | 1 | 0~0 |
| stream_monitor_energy_diff_hour | Runner | topRunner | 1 | 1 | 0~0 |
| stream_monitor_energy_diff_hour | Runner | topRunner | 2 | 1 | 0~0 |
| stream_monitor_energy_diff_hour | Trigger | （空） | 0 | 1 | 0~0 |
| stream_monitor_load_all_stat_min | Reader | calcReader | 0 | 30 | 0~29 |
| stream_monitor_load_all_stat_min | Reader | trigReader | 0 | 30 | 0~0 |
| stream_monitor_load_all_stat_min | Runner | topRunner | 0 | 1 | 0~0 |
| stream_monitor_load_all_stat_min | Runner | topRunner | 1 | 1 | 0~0 |
| stream_monitor_load_all_stat_min | Runner | topRunner | 2 | 1 | 0~0 |
| stream_monitor_load_all_stat_min | Trigger | （空） | 0 | 1 | 0~0 |
| stream_monitor_load_stat_96point | Reader | calcReader | 0 | 30 | 0~29 |
| stream_monitor_load_stat_96point | Reader | trigReader | 0 | 30 | 0~0 |
| stream_monitor_load_stat_96point | Runner | topRunner | 0 | 1 | 0~0 |
| stream_monitor_load_stat_96point | Runner | topRunner | 1 | 1 | 0~0 |
| stream_monitor_load_stat_96point | Runner | topRunner | 2 | 1 | 0~0 |
| stream_monitor_load_stat_96point | Trigger | （空） | 0 | 1 | 0~0 |
| stream_station_energy_stat_hour | Reader | calcReader | 0 | 30 | 0~29 |
| stream_station_energy_stat_hour | Reader | trigReader | 0 | 30 | 0~0 |
| stream_station_energy_stat_hour | Runner | （空） | 0 | 30 | 0~0 |
| stream_station_energy_stat_hour | Runner | （空） | 1 | 30 | 0~0 |
| stream_station_energy_stat_hour | Runner | （空） | 2 | 30 | 0~0 |
| stream_station_energy_stat_hour | Runner | topRunner | 0 | 1 | 0~0 |
| stream_station_energy_stat_hour | Runner | topRunner | 1 | 1 | 0~0 |
| stream_station_energy_stat_hour | Runner | topRunner | 2 | 1 | 0~0 |
| stream_station_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 |

