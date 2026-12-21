<!-- 拆分说明开始（这一段是拆分时加的，不属于原文） -->

# 原文拆分 · 第 1 份 / 共 3 份

- 原始文件：`2026-12-21-stream-problem-v2-1636.md`，实际共 1771 行，sha256 前 16 位是 `a2f38928e9de07e1`。
- 本份是原文**第 1 ~ 661 行**，共 **661 行**。
- 每行开头的「NNNN | 」是原文行号，竖线后面一个空格之后就是原文。原文逐字没有改动，空行也保留。原文第 n 行，就是本份里以「n | 」开头的那一行。
- 本份原文部分（去掉行号前缀以后）的 sha256 前 16 位是 `f8bb778dbd8d8bcd`。
- **更正一处我们自己的错**：原文第 3 行写的是「全文共 1772 行」，多数了一行，文末换行符后面没有内容，实际是 **1771 行**。这是生成原文时算错的；原文没有为此改动，请以 1771 行为准。
- 本份最后一行（原文第 661 行）是空行。最后一行有内容的行是原文第 660 行：

```text
- 没有直接证据说明涨出来的内存具体是哪一块持有的，TDengine 没有按组件拆开的内存指标。间接证据是：内存只在流任务被撤掉时回落，不回灌不涨，一回灌就涨。
```

收全要求：三份都收到，并且每一份的行数、起止行号、最后一行都和下表对上以后，再开始回答第 8 节的问题；缺份或对不上，请报告是哪一份、差在哪。

| 份 | 原文行号 | 行数 | 最后一行有内容的行（行号：内容开头） |
|---|---|---|---|
| 1 | 第 1 ~ 661 行 | 661 | 第 660 行：- 没有直接证据说明涨出来的内存具体是哪一块持有的，TDengine 没有按组件拆开的内存指标。间接证据是：内存只在流任务被撤掉时回落，不回灌不涨，一回灌就涨。 |
| 2 | 第 662 ~ 670 行 | 9 | 第 669 行：6. 针对「流在跑，同时要回灌大量历史数据」这种场景，你建议的做法和参数（读线程数、`streamBufferSize`、`cachemodel`、WAL 相关… |
| 3 | 第 671 ~ 1771 行 | 1101 | 第 1770 行：| stream_station_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 | |

<!-- 原文开始：第 1 ~ 661 行 -->

0001 | # TDengine 流计算在历史数据回灌期间内存上涨、读线程吃满 — 问题与数据（2026-12-21）
0002 | 
0003 | > 收全检查：全文共 1772 行。如果你读到的行数不够，或者第 9 节的任务表不是 962 行（最后一行以 `stream_monitor_energy_diff_hour | 190bc` 开头），说明文档没有收全，请先说明缺了什么，再回答。
0004 | 
0005 | 这份文档是一次问题咨询的材料。第 1 节是要讨论的问题，第 2~7 节是背景和已经测到的事实，第 8 节是想请你回答的问题，第 9 节是两条只读查询的完整结果，附录是任务数统计。
0006 | 
0007 | 标了「推断」的是我们的判断；其余数字要么是在这台机器上量出来的，要么是从程序代码或 TDengine 自己的系统表里读出来的。文中不含地址、账号和公司信息，表名、列名、流名保持原样。时间都是北京时间。
0008 | 
0009 | ## 1. 要讨论的问题
0010 | 
0011 | 一台单机 TDengine 3.4.3.9 上有 8 条流在跑。一个迁移程序在往这些流的触发表里回灌 4~14 天前的历史数据。回灌期间，有的时段会出现下面四种现象（不是一回灌就出现，见 5.5 节）；回灌一停就消失：
0012 | 
0013 | 1. taosd 常驻内存在 20~50 分钟里涨 5~20G；涨过 19~22G 以后开始大量换页，最后整盘 100% 忙、写入超时。内存只在两种时候回落：流任务被撤掉重新部署的那几分钟，或者回灌停下来。
0014 | 2. 6 个 `vnode-st-reader` 线程长期 90% 以上，taosd 的次缺页几乎全在这几个线程上。
0015 | 3. taosd 日志里一多半是 `cache expired since new commit occurs, remove the cache and load from disk`。
0016 | 4. 流任务反复被重建，流的输出有延迟。
0017 | 
0018 | 我们想做到的是：历史回灌期间，流计算只处理实时数据，不为回灌的历史数据做计算；同时不影响正常实时链路的计算结果。具体想问的问题在第 8 节。
0019 | 
0020 | ## 2. 环境
0021 | 
0022 | ```text
0023 | === 机器 ===
0024 | kernel = 3.10.0-1160.el7.x86_64
0025 | cpu_logical = 24
0026 | MemTotal = 63905 MB
0027 | MemAvailable = 9620 MB
0028 | SwapTotal = 32063 MB
0029 | SwapFree = 24765 MB
0030 | data_fs = xfs total = 7.2 TB used = 295 GB
0031 | data_disk = sda rotational=1 size=7.3T
0032 | === 版本 ===
0033 | TDengine TSDB-OSS
0034 | taos version: 3.4.3.9.community compatible_version: 3.0.0.0
0035 | git: bde4c6ca1110417fdd3196a94776940ec71582f8
0036 | === taosd 进程 ===
0037 | started = Thu Dec 17 15:24:55 2026
0038 | threads = 488
0039 | === taos.cfg 里显式写出的项(不含主机名相关) ===
0040 | timezone Asia/Shanghai;queryUseMemoryPool 0;numOfThreadsPerCore 2.0;numOfCores 32;ratioOfQueryCores 2.0;numOfCommitThreads 8;vnodes 48;maxVgroupsPerDb 48;minTablesPerVnode 1000;tableIncStepPerVnode 1000;cache 32;buffer 256;pages 256;pagesize 4;keepColumnName 1;maxShellConns 1000;logKeepDays 3;debugFlag 131;walLevel 1;walFsyncPeriod 3000;monitor 1;monitorPort 6043;monitorInterval 30;
0041 | === 生效配置(local.json)里与流、内存、CPU 有关的项 ===
0042 | disableStream = false;minReservedMemorySize = 0;numOfCommitThreads = 8;numOfCores = "24.000000";numOfMnodeStreamMgmtThreads = 5;numOfStreamMgmtThreads = 3;numOfStreamRunnerDeploys = 3;numOfStreamRunnerReplicas = 5;numOfStreamRunnerThreads = 24;numOfStreamTriggerThreads = 24;numOfVnodeStreamReaderThreads = 6;queryUseMemoryPool = false;singleQueryMaxMemorySize = 0;streamBatchRequestWaitMs = 5000;streamBufferSize = 19171;streamNotifyFrameSize = 256;streamNotifyMessageSize = 8192;streamNotifyWorkerNum = 8;streamTriggerMaxPendingParams = 1048576;supportVnodes = 85;
0043 | ```
0044 | 
0045 | 库参数（`SHOW CREATE DATABASE ops_monitor`，去掉库名上的反引号）：
0046 | 
0047 | ```sql
0048 | CREATE DATABASE ops_monitor BUFFER 96 CACHESIZE 64 CACHEMODEL 'both' CACHESHARDBITS -1 COMP 2 DURATION 1d WAL_FSYNC_PERIOD 3000 MAXROWS 4096 MINROWS 100 STT_TRIGGER 1 KEEP 36500d,36500d,36500d PAGES 128 PAGESIZE 4 PRECISION 'ms' REPLICA 1 WAL_LEVEL 1 VGROUPS 30 SINGLE_STABLE 0 TABLE_PREFIX 0 TABLE_SUFFIX 0 TSDB_PAGESIZE 4 WAL_RETENTION_PERIOD 3600 WAL_RETENTION_SIZE 0 KEEP_TIME_OFFSET 0 ENCRYPT_ALGORITHM 'none' SS_CHUNKPAGES 131072 SS_KEEPLOCAL 525600m SS_COMPACT 1 COMPACT_INTERVAL 0d COMPACT_TIME_RANGE 0d,0d COMPACT_TIME_OFFSET 0h IS_AUDIT 0 SECURE_DELETE 0 ALLOW_DROP 1 SECURITY_LEVEL 0;
0049 | ```
0050 | 
0051 | 同一台机器上还跑着迁移程序所在的服务（常驻 18.2G，另被换出 1.9G）、上游的解析服务（常驻 12.1G，另被换出 1.7G）、MongoDB（常驻 6.6G）和 taosadapter。查询时交换分区已用 7.3G，可用内存约 9G。所以 taosd 涨过 19~22G 以后整机内存就不够了。
0052 | 
0053 | 库里各超级表（`ins_stables` 加 `ins_tables` 按超级表数子表）：
0054 | 
0055 | | 超级表 | 普通列数 | 标签数 | 子表数 |
0056 | |---|---|---|---|
0057 | | st_monitor_data_realtime | 3 | 18 | 979,273 |
0058 | | st_monitor_stat_hour | 7 | 9 | 55,481 |
0059 | | st_monitor_stat_day | 7 | 9 | 42,252 |
0060 | | st_device_energy_stat_hour | 3 | 4 | 16,606 |
0061 | | st_monitor_energy_diff_hour | 2 | 13 | 8,267 |
0062 | | st_monitor_load_all_stat_min | 2 | 5 | 8,267 |
0063 | | st_energy_type_energy_stat_hour | 3 | 3 | 488 |
0064 | | st_station_energy_stat_hour | 3 | 2 | 37 |
0065 | | st_dept_energy_stat_hour | 3 | 2 | 2 |
0066 | | st_monitor_load_stat_96point | 5 | 4 | 0 |
0067 | 
0068 | ## 3. 流定义（10 条，建流语句原样）
0069 | 
0070 | 8 条 Running，2 条 Stopped（`stream_monitor_stat_hour`、`stream_monitor_stat_day`）。全部是 2026-12-12 建的。
0071 | 
0072 | - 3 条直接盯实时采集表 `st_monitor_data_realtime`，都是 `from %tbname` 按子表分组计算：`stream_monitor_energy_diff_hour`、`stream_monitor_load_all_stat_min`、`stream_monitor_load_stat_96point`。
0073 | - 5 条盯上游的输出表 `st_monitor_energy_diff_hour`，按标签分组汇总：dept、device（两条）、energy_type、station 各一条 `*_energy_stat_hour`。
0074 | - 8 条都带 `fill_history_first(...)`，起点是 2026-08-01 或 2026-08-05。
0075 | 
0076 | ```sql
0077 | -- stream_monitor_stat_day  [Stopped]
0078 | create stream ops_monitor.stream_monitor_stat_day
0079 | interval(1d) sliding(1d)
0080 | from ops_monitor.st_monitor_data_realtime
0081 | partition by monitor_common_code, station_id, line_id, dept_id, device_id, energy_type, energy_cal_config_flag, monitor_type, monitor_type_code
0082 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(2m) | max_delay(2m) | fill_history_first('2026-08-01 00:00:00'))
0083 | into ops_monitor.st_monitor_stat_day
0084 | output_subtable(concat('day_', %1))
0085 | tags(
0086 |   monitor_common_code binary(128) as %1,
0087 |   station_id bigint as %2,
0088 |   line_id bigint as %3,
0089 |   dept_id bigint as %4,
0090 |   device_id bigint as %5,
0091 |   energy_type int as %6,
0092 |   energy_cal_config_flag int as %7,
0093 |   monitor_type int as %8,
0094 |   monitor_type_code binary(32) as %9
0095 | )
0096 | as select
0097 |               _twstart as ts,
0098 |               cast(avg(current_value) as decimal(16,4)) as avg_value,
0099 |               max(current_value) as max_value,
0100 |               min(current_value) as min_value,
0101 |               cast(sum(current_value) as decimal(16,4)) as sum_value,
0102 |               cols(max(current_value), ts) as max_time,
0103 |               cols(min(current_value), ts) as min_time
0104 |    from ops_monitor.st_monitor_data_realtime
0105 |    where monitor_common_code = %1 and ts >= _twstart and ts < _twend;
0106 | 
0107 | -- stream_monitor_stat_hour  [Stopped]
0108 | create stream ops_monitor.stream_monitor_stat_hour
0109 | interval(1h) sliding(1h)
0110 | from ops_monitor.st_monitor_data_realtime
0111 | partition by monitor_common_code, station_id, line_id, dept_id, device_id, energy_type, energy_cal_config_flag, monitor_type, monitor_type_code
0112 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(2m) | max_delay(2m) | fill_history_first('2026-08-01 00:00:00'))
0113 | into ops_monitor.st_monitor_stat_hour
0114 | output_subtable(concat('hour_', %1))
0115 | tags(
0116 |   monitor_common_code binary(128) as %1,
0117 |   station_id bigint as %2,
0118 |   line_id bigint as %3,
0119 |   dept_id bigint as %4,
0120 |   device_id bigint as %5,
0121 |   energy_type int as %6,
0122 |   energy_cal_config_flag int as %7,
0123 |   monitor_type int as %8,
0124 |   monitor_type_code binary(32) as %9
0125 | )
0126 | as select
0127 |               _twstart as ts,
0128 |               cast(avg(current_value) as decimal(16,4)) as avg_value,
0129 |               max(current_value) as max_value,
0130 |               min(current_value) as min_value,
0131 |               cast(sum(current_value) as decimal(16,4)) as sum_value,
0132 |               cols(max(current_value), ts) as max_time,
0133 |               cols(min(current_value), ts) as min_time
0134 |    from ops_monitor.st_monitor_data_realtime
0135 |    where monitor_common_code = %1 and ts >= _twstart and ts < _twend;
0136 | 
0137 | -- stream_device_energy_stat_hour_other  [Running]
0138 | create stream ops_monitor.stream_device_energy_stat_hour_other
0139 | interval(1h) sliding(1h)
0140 | from ops_monitor.st_monitor_energy_diff_hour
0141 | partition by monitor_device_id, station_id, energy_type
0142 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
0143 | into ops_monitor.st_device_energy_stat_hour
0144 | output_subtable(concat('hour_other_dves_', cast(%2 as varchar), '_', cast(%1 as varchar)))
0145 | tags(
0146 |   device_id bigint as %1,
0147 |   station_id bigint as %2,
0148 |   energy_type int as %3,
0149 |   monitor_flag bool as true
0150 | )
0151 | as select
0152 |               _twstart as ts,
0153 |               cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
0154 |               cast(null as decimal(16,4)) as price
0155 |    from ops_monitor.st_monitor_energy_diff_hour
0156 |    where 1=1
0157 |      and monitor_device_id = %1
0158 |      and station_id = %2
0159 |      and energy_type = %3
0160 |      and energy_cal_config_flag = 1
0161 |      and ts >= _twstart and ts < _twend;
0162 | 
0163 | -- stream_dept_energy_stat_hour  [Running]
0164 | create stream ops_monitor.stream_dept_energy_stat_hour
0165 | interval(1h) sliding(1h)
0166 | from ops_monitor.st_monitor_energy_diff_hour
0167 | partition by dept_id, energy_type
0168 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
0169 | into ops_monitor.st_dept_energy_stat_hour
0170 | output_subtable(concat('hour_dpes_', cast(%2 as varchar), '_', cast(%1 as varchar)))
0171 | tags(
0172 |   dept_id bigint as %1,
0173 |   energy_type int as %2
0174 | )
0175 | as select
0176 |               _twstart as ts,
0177 |               cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
0178 |               cast(null as decimal(16,4)) as price
0179 |    from ops_monitor.st_monitor_energy_diff_hour
0180 |    where 1=1
0181 |      and dept_id = %1
0182 |      and energy_type = %2
0183 |      and energy_cal_config_flag = 1
0184 |      and ts >= _twstart and ts < _twend;
0185 | 
0186 | -- stream_monitor_load_all_stat_min  [Running]
0187 | create stream ops_monitor.stream_monitor_load_all_stat_min
0188 | interval(15m) sliding(1m)
0189 | from ops_monitor.st_monitor_data_realtime
0190 | partition by tbname, monitor_common_code, station_id, line_id, device_id, device_type_code
0191 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(1m) | max_delay(2m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
0192 | into ops_monitor.st_monitor_load_all_stat_min
0193 | output_subtable(concat('min_load_', %1))
0194 | tags(
0195 |   monitor_common_code binary(128) as %2,
0196 |   station_id bigint as %3,
0197 |   line_id    bigint as %4,
0198 |   device_id  bigint as %5,
0199 |   device_type_code binary(32) as %6
0200 | )
0201 | as select
0202 |               _twend as ts,
0203 |               cast(sum(last_chg) * 4 as decimal(16,4)) as avg_load
0204 |    from %tbname
0205 |    where 1=1
0206 |      and energy_cal_config_flag = 1
0207 |      and ts >= _twstart and ts < _twend;
0208 | 
0209 | -- stream_device_energy_stat_hour_cm  [Running]
0210 | create stream ops_monitor.stream_device_energy_stat_hour_cm
0211 | interval(1h) sliding(1h)
0212 | from ops_monitor.st_monitor_energy_diff_hour
0213 | partition by device_id, station_id, energy_type
0214 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
0215 | into ops_monitor.st_device_energy_stat_hour
0216 | output_subtable(concat('hour_dves_', cast(%2 as varchar), '_', cast(%1 as varchar)))
0217 | tags(
0218 |   device_id bigint as %1,
0219 |   station_id bigint as %2,
0220 |   energy_type int as %3,
0221 |   monitor_flag bool as false
0222 | )
0223 | as select
0224 |               _twstart as ts,
0225 |               cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
0226 |               cast(null as decimal(16,4)) as price
0227 |    from ops_monitor.st_monitor_energy_diff_hour
0228 |    where 1=1
0229 |      and device_id = %1
0230 |      and station_id = %2
0231 |      and energy_type = %3
0232 |      and energy_cal_config_flag = 1
0233 |      and ts >= _twstart and ts < _twend;
0234 | 
0235 | -- stream_station_energy_stat_hour  [Running]
0236 | create stream ops_monitor.stream_station_energy_stat_hour
0237 | interval(1h) sliding(1h)
0238 | from ops_monitor.st_monitor_energy_diff_hour
0239 | partition by station_id, energy_type
0240 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-01 00:00:00') | pre_filter(energy_cal_config_flag = 1 and station_cal_config_flag = 0 ))
0241 | into ops_monitor.st_station_energy_stat_hour
0242 | output_subtable(concat('hour_ses_', cast(%2 as varchar), '_', cast(%1 as varchar)))
0243 | tags(
0244 |   station_id bigint as %1,
0245 |   energy_type int as %2
0246 | )
0247 | as select
0248 |               _twstart as ts,
0249 |               cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
0250 |               cast(null as decimal(16,4)) as price
0251 |    from ops_monitor.st_monitor_energy_diff_hour
0252 |    where 1=1
0253 |      and station_id = %1
0254 |      and energy_type = %2
0255 |      and energy_cal_config_flag = 1
0256 |      and station_cal_config_flag = 0
0257 |      and ts >= _twstart and ts < _twend;
0258 | 
0259 | -- stream_monitor_load_stat_96point  [Running]
0260 | create stream ops_monitor.stream_monitor_load_stat_96point
0261 | interval(15m) sliding(15m)
0262 | from ops_monitor.st_monitor_data_realtime
0263 | partition by tbname, monitor_common_code, station_id, line_id, device_id
0264 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(2m) | max_delay(2m) | fill_history_first('2026-08-01 00:00:00') | pre_filter(energy_cal_config_flag = 1 and device_type_code in ('1005', '1052', '1053', '1054')))
0265 | into ops_monitor.st_monitor_load_stat_96point
0266 | output_subtable(concat('point96_load_', %1))
0267 | tags(
0268 |   monitor_common_code binary(128) as %2,
0269 |   station_id bigint as %3,
0270 |   line_id bigint as %4,
0271 |   device_id bigint as %5
0272 | )
0273 | as select
0274 |               _twstart as ts,
0275 |               cast(last(m.current_value) - first(m.current_value) as decimal(16,4)) as energy_consumption,
0276 |               cast((last(m.current_value) - first(m.current_value)) * 4 as decimal(16,4)) as avg_load,
0277 |               cast(first(m.current_value) as decimal(16,4)) as start_val,
0278 |               cast(last(m.current_value) as decimal(16,4)) as end_val
0279 |    from %tbname m
0280 |    where 1=1
0281 |      and m.energy_cal_config_flag = 1
0282 |      and m.device_type_code in ('1005', '1052', '1053', '1054')
0283 |      and m.ts >= _twstart and m.ts < _twend;
0284 | 
0285 | -- stream_energy_type_energy_stat_hour  [Running]
0286 | create stream ops_monitor.stream_energy_type_energy_stat_hour
0287 | interval(1h) sliding(1h)
0288 | from ops_monitor.st_monitor_energy_diff_hour
0289 | partition by energy_type, station_id, line_id
0290 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(5m) | max_delay(5m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1))
0291 | into ops_monitor.st_energy_type_energy_stat_hour
0292 | output_subtable(concat('hour_energy_type_dves_', cast(%1 as varchar), '_', cast(%2 as varchar), '_', cast(%3 as varchar)))
0293 | tags(
0294 |   energy_type int as %1,
0295 |   station_id bigint as %2,
0296 |   line_id bigint as %3
0297 | )
0298 | as select
0299 |               _twstart as ts,
0300 |               cast(sum(energy_diff) as decimal(16,4)) as energy_chg_value,
0301 |               cast(null as decimal(16,4)) as price
0302 |    from ops_monitor.st_monitor_energy_diff_hour
0303 |    where 1=1
0304 |      and energy_type = %1
0305 |      and station_id = %2
0306 |      and line_id = %3
0307 |      and energy_cal_config_flag = 1
0308 |      and ts >= _twstart and ts < _twend;
0309 | 
0310 | -- stream_monitor_energy_diff_hour  [Running]
0311 | create stream ops_monitor.stream_monitor_energy_diff_hour
0312 | interval(1h) sliding(1h)
0313 | from ops_monitor.st_monitor_data_realtime
0314 | partition by tbname, monitor_common_code, station_id, remote_type, device_id, monitor_device_id, line_id, dept_id, energy_type, energy_cal_config_flag, station_cal_config_flag, device_type_code, monitor_type, monitor_type_code
0315 | STREAM_OPTIONS(CONFIG(timezone = 'Asia/Shanghai', firstDayOfWeek = 0) | watermark(1m) | max_delay(1m) | fill_history_first('2026-08-05 00:00:00') | pre_filter(energy_cal_config_flag = 1 ))
0316 | into ops_monitor.st_monitor_energy_diff_hour
0317 | output_subtable(concat('hour_energy_diff_', %1))
0318 | tags(
0319 |   monitor_common_code binary(128) as %2,
0320 |   station_id bigint as %3,
0321 |   remote_type int as %4,
0322 |   device_id bigint as %5,
0323 |   monitor_device_id bigint as %6,
0324 |   line_id bigint as %7,
0325 |   dept_id bigint as %8,
0326 |   energy_type int as %9,
0327 |   energy_cal_config_flag int as %10,
0328 |   station_cal_config_flag int as %11,
0329 |   device_type_code binary(32) as %12,
0330 |   monitor_type int as %13,
0331 |   monitor_type_code binary(32) as %14
0332 | )
0333 | as select
0334 |               _twstart as ts,
0335 |               cast((sum(last_chg)) as decimal(16,4)) as energy_diff
0336 |    from %tbname
0337 |    where 1=1
0338 |      and energy_cal_config_flag = 1
0339 |      and ts >= _twstart and ts < _twend;
0340 | ```
0341 | 
0342 | ## 4. 触发表与两种写入
0343 | 
0344 | ### 4.1 实时采集表 `st_monitor_data_realtime` 的结构
0345 | 
0346 | 普通列 3 个：`ts TIMESTAMP`、`current_value DECIMAL(16, 4)`、`last_chg DECIMAL(16, 4)`。
0347 | 
0348 | 标签 18 个：`monitor_common_code VARCHAR`、`station_id BIGINT`、`remote_type INT`、`device_id BIGINT`、`monitor_device_id BIGINT`、`line_id BIGINT`、`dept_id BIGINT`、`energy_type INT`、`energy_cal_config_flag INT`、`station_cal_config_flag INT`、`device_type_code VARCHAR`、`monitor_device_type_code VARCHAR`、`monitor_type INT`、`monitor_type_code VARCHAR`、`monitor_description VARCHAR`、`dept_ancestors VARCHAR`、`register_number VARCHAR`、`unit VARCHAR`。
0349 | 
0350 | 子表数量：979,273（`information_schema.ins_tables` 里按超级表数的）。其中标签 `energy_cal_config_flag = 1`、也就是参与用能计算的子表有 8,267 张。
0351 | 
0352 | ### 4.2 实时链路怎么写
0353 | 
0354 | - 服务从消息队列收到点位数据后写实时超级表，语句是 `ASYNC_INSERT INTO ? USING st_monitor_data_realtime TAGS(18 个占位符) VALUES(?,?,?)`，没有列名列表。子表名是 `rt_` 加 32 位十六进制串。
0355 | - 每行三个值：`ts` 是采集时间；`current_value` 是处理这条消息时该点位缓存里的最新值；`last_chg` 是 `current_value` 减上一次写入的值，负数按 0。
0356 | - 采集时间比当前时间早 35 分钟以上的消息在入口丢弃。比缓存里最新时间旧、但不到 35 分钟的消息不丢弃，照样写一行：`ts` 是旧的采集时间，值取缓存里的最新值，`last_chg` 是 0。
0357 | - 服务重启或缓存重建后「上一次写入的值」为空，会到 TDengine 里查这个点位的最新值做基线；查不到就把这一条当基线；查询失败则这一行 `last_chg` 按 0，下一条再查。
0358 | - 所以按序到达的行带着全部增量，迟到行不带增量。
0359 | 
0360 | ### 4.3 迁移程序怎么写
0361 | 
0362 | - 从 MongoDB 分页读历史数据，每批 1 万条，写进同一张实时超级表的同名子表，`ts` 是历史的采集时间。同一子表同一时间戳再写一次就是整行替换。
0363 | - 写入的时间范围固定是 2026-12-06 09:00 ~ 2026-12-12 08:55。每批约 0.6 秒，其中 TDengine 写入约 0.45~0.5 秒，折合每秒约 1.6 万行。
0364 | - 每个站所回灌完，迁移程序自己用 SQL 把这个站所的流产出重算一遍并写入各输出表，其中包括 `st_monitor_energy_diff_hour`，而它是下游 5 条流的触发表。也就是说，流在回灌期间做的这些计算和迁移程序是重复的。
0365 | - 迁移程序不建流、不删流、不停流。
0366 | 
0367 | ### 4.4 实时数据的现状
0368 | 
0369 | - 用能点位的实时数据最后一次写入是 2026-12-20 10:15:33，之后没有新的实时用能数据。实时链路本身在跑，别的点位一直在写。所以查询时写进触发表、`energy_cal_config_flag = 1` 的行全部是回灌行。
0370 | - 最近 7 天用能点位的实时数据共 56,259,176 行，时间范围 2026-12-16 14:16:25 ~ 2026-12-20 10:15:33。
0371 | 
0372 | ## 5. 实测现象
0373 | 
0374 | ### 5.1 内存与换页
0375 | 
0376 | - 12-20 那一次（系统 sar，10 分钟粒度）：taosd 常驻 08:30 是 14.6G，09:10 是 19.1G，10:00 是 26G，12:20 是 34.7G；页缓存从 6.2G 掉到 0.5G；交换已用在 09:20 之前平在 7.52G，10:00 是 14.0G，11:20 是 20.6G；换出从每秒 2~4 页涨到 09:20 的 203、10:00 的 2210；交换分区从每秒 5~10 次读涨到 10:00 的 4598 次（99% 忙）；整盘从 59~67% 到 10:00 的 100%（等待 65~133 毫秒）；iowait 从 2~3% 到 45.8%；迁移写入从每 10 分钟 1300 万行掉到 11:00 的约 100 行。换页比内存晚 50 分钟，磁盘打满比内存晚 90 分钟。
0377 | - 12-19（涨 21G）、12-17（涨 8G）是同样的过程。没有「磁盘先忙、内存后涨」的例子。taosd 过 19~22G 就一定换页。
0378 | - 回灌停下来、流任务在 12-20 14:12 重新部署之后，taosd 回到 10G 多一点并一直平着（见 5.5 节）。
0379 | 
0380 | ### 5.2 回灌期间的平静基线（今天 14:44~16:10，每 10 秒采样）
0381 | 
0382 | - taosd 常驻 12.3~13.7G，另被换出 1.8G。
0383 | - 6 个 `vnode-st-reader` 线程每个一直 90~97%；`snode-stream-ru` 约 60~68 个线程合计 2~15%；`vnode-query` 89 个线程平时 0%。
0384 | - taosd 次缺页每秒 23~40 万次，其中 97%~98% 在 `vnode-st-reader` 线程上。
0385 | - `snode-stream-ru` 线程不断新建，每 10 秒 2~26 个，寿命多在 0.05 秒左右。
0386 | 
0387 | ### 5.3 taosd 日志（取最近 40 万行，共 88 分钟）
0388 | 
0389 | - `cache expired since new commit occurs, remove the cache and load from disk, vgId:N, fid:N, suid:N, commitTs:N, new commitTs:N`：215,153 行，占 54%，每分钟 533~4742 条，一直有，分布在各个 vgroup 上。
0390 | - `[KEYOP] op=stream-trigger-fire phase=START` 和 `phase=STEP`：各 14,012 行，约每分钟 159 次。
0391 | - 没有带 recalc、disorder、expired、undeploy 字样的日志行。
0392 | 
0393 | ### 5.4 流的指标
0394 | 
0395 | - 14:30：`stream_monitor_load_all_stat_min` 输出 424 行/秒、结果延迟 271 秒；`stream_monitor_energy_diff_hour` 输出 17 行/秒、结果延迟 1548 秒。
0396 | - 2026-12-21 16:36：`realtime_lag_ms` 是 9210~38786；`history_progress_pct` 8 条都是 100；`runner_result_latency_avg_1m_ms` 是 101071.14098231828~128249.4847651255（见第 9 节）。
0397 | - 三条直连流各有 1 个 Runner 在 12-21 08:22:17、08:29:54、08:46:00 被重建；回灌是 08:20 重新开始的。
0398 | - `stream_monitor_load_stat_96point` 整条是 Idle：它的 `pre_filter` 限定了 4 种设备类型，现在没有符合条件的实时数据。
0399 | 
0400 | ### 5.5 内存时间线
0401 | 
0402 | 取自 TDengine 自己的监控库，30 秒一点，这里按 30 分钟取平均；写入行数是全库每 30 分钟的写入行数（含实时写入和回灌）。范围 12-17 00:00 ~ 12-21 12:30，共 218 个半小时。
0403 | 
0404 | 这 218 个半小时里 taosd 常驻的最低均值是 5.1G，单点最高是 35.2G。
0405 | 
0406 | 从这张表里能直接看到四件事：
0407 | 
0408 | - 半小时均值超过 19G 的时段一共 4 段：12-17 06:00 ~ 12-17 06:30（最高 22.3G）、12-19 05:00 ~ 12-19 08:30（最高 28.6G）、12-20 02:00 ~ 12-20 03:00（最高 19.3G）、12-20 09:00 ~ 12-20 13:30（最高 33.7G）。
0409 | - 12-20 那一次：半小时均值从 12-20 08:30 的 16.2G 一路涨到 12-20 11:30 的 33.7G，12-20 12:30 回到 21.5G。
0410 | - 今天回灌是 08:20 重新开始的。12-21 08:30 ~ 12-21 12:30 这 9 个半小时里，写入量是每半小时 1933~2786 万行，taosd 的半小时均值一直在 10.2~10.6G。
0411 | - 回灌停着的 12-20 14:30 ~ 12-21 08:00（36 个半小时），半小时均值一直在 10.3~10.5G。
0412 | 
0413 | | 时间（半小时） | taosd 常驻均值(G) | 最低(G) | 最高(G) | 页缓存均值(G) | 空闲均值(G) | 写入行数(万行) |
0414 | |---|---|---|---|---|---|---|
0415 | | 12-17 00:00 | 15.6 | 15.3 | 16.0 | 4.7 | 32.2 | 146 |
0416 | | 12-17 00:30 | 15.4 | 15.1 | 15.7 | 4.8 | 32.2 | 145 |
0417 | | 12-17 01:00 | 15.2 | 14.8 | 15.7 | 4.8 | 32.4 | 153 |
0418 | | 12-17 01:30 | 15.1 | 14.7 | 15.5 | 4.9 | 32.4 | 150 |
0419 | | 12-17 02:00 | 15.3 | 14.9 | 15.7 | 4.9 | 32.2 | 146 |
0420 | | 12-17 02:30 | 15.1 | 14.6 | 15.6 | 4.9 | 32.3 | 143 |
0421 | | 12-17 03:00 | 15.1 | 14.4 | 15.6 | 4.9 | 32.5 | 147 |
0422 | | 12-17 03:30 | 15.1 | 14.7 | 15.5 | 4.9 | 32.4 | 146 |
0423 | | 12-17 04:00 | 15.2 | 14.7 | 15.7 | 4.9 | 32.3 | 143 |
0424 | | 12-17 04:30 | 15.4 | 15.0 | 15.9 | 5.0 | 32.0 | 155 |
0425 | | 12-17 05:00 | 15.2 | 14.8 | 15.7 | 5.0 | 32.2 | 134 |
0426 | | 12-17 05:30 | 15.1 | 14.7 | 15.7 | 5.0 | 32.3 | 157 |
0427 | | 12-17 06:00 | 20.3 | 15.6 | 22.7 | 4.4 | 27.7 | 78 |
0428 | | 12-17 06:30 | 22.3 | 15.0 | 24.9 | 4.4 | 25.6 | 103 |
0429 | | 12-17 07:00 | 14.7 | 14.0 | 15.4 | 4.4 | 33.3 | 152 |
0430 | | 12-17 07:30 | 14.6 | 13.8 | 15.5 | 4.4 | 33.4 | 137 |
0431 | | 12-17 08:00 | 14.7 | 14.2 | 15.5 | 4.4 | 33.3 | 153 |
0432 | | 12-17 08:30 | 14.8 | 14.0 | 15.6 | 4.8 | 16.4 | 837 |
0433 | | 12-17 09:00 | 14.3 | 13.9 | 15.0 | 6.1 | 2.4 | 2414 |
0434 | | 12-17 09:30 | 14.8 | 13.8 | 16.8 | 5.7 | 0.9 | 2354 |
0435 | | 12-17 10:00 | 16.1 | 11.1 | 19.4 | 4.3 | 2.7 | 1798 |
0436 | | 12-17 10:30 | 15.7 | 13.2 | 19.7 | 5.5 | 0.8 | 3005 |
0437 | | 12-17 11:00 | 7.0 | 0.7 | 15.5 | 7.7 | 6.8 | 750 |
0438 | | 12-17 11:30 | 6.6 | 3.3 | 10.2 | 9.2 | 21.0 | 195 |
0439 | | 12-17 12:00 | 12.4 | 10.3 | 14.0 | 9.5 | 31.0 | 49 |
0440 | | 12-17 12:30 | 14.6 | 13.9 | 15.3 | 9.6 | 28.9 | 53 |
0441 | | 12-17 13:00 | 15.2 | 14.9 | 15.5 | 9.7 | 28.2 | 58 |
0442 | | 12-17 13:30 | 15.1 | 4.2 | 15.9 | 9.7 | 14.1 | 358 |
0443 | | 12-17 14:00 | 10.4 | 5.3 | 12.0 | 8.4 | 3.4 | 2836 |
0444 | | 12-17 14:30 | 12.4 | 11.6 | 12.9 | 8.5 | 0.5 | 2802 |
0445 | | 12-17 15:00 | 11.0 | 0.6 | 13.2 | 7.9 | 2.4 | 2449 |
0446 | | 12-17 15:30 | 5.1 | 2.0 | 8.5 | 9.3 | 6.4 | 1372 |
0447 | | 12-17 16:00 | 10.6 | 5.7 | 12.7 | 8.5 | 1.4 | 1604 |
0448 | | 12-17 16:30 | 8.6 | 6.8 | 9.3 | 8.9 | 3.0 | 727 |
0449 | | 12-17 17:00 | 9.3 | 9.0 | 9.9 | 10.0 | 1.1 | 1743 |
0450 | | 12-17 17:30 | 9.0 | 4.9 | 9.8 | 10.1 | 1.4 | 1741 |
0451 | | 12-17 18:00 | 11.1 | 8.4 | 12.2 | 8.8 | 0.6 | 1698 |
0452 | | 12-17 18:30 | 12.3 | 11.3 | 13.3 | 7.6 | 0.4 | 1691 |
0453 | | 12-17 19:00 | 12.9 | 12.8 | 13.3 | 7.0 | 0.4 | 1645 |
0454 | | 12-17 19:30 | 13.1 | 12.7 | 13.6 | 6.9 | 0.4 | 1652 |
0455 | | 12-17 20:00 | 13.5 | 13.4 | 13.7 | 6.4 | 0.4 | 1614 |
0456 | | 12-17 20:30 | 13.6 | 13.4 | 13.8 | 6.4 | 0.4 | 1699 |
0457 | | 12-17 21:00 | 13.9 | 13.7 | 14.4 | 6.0 | 0.4 | 1634 |
0458 | | 12-17 21:30 | 14.3 | 13.9 | 14.9 | 5.7 | 0.4 | 1630 |
0459 | | 12-17 22:00 | 14.7 | 14.5 | 15.2 | 5.4 | 0.4 | 1672 |
0460 | | 12-17 22:30 | 14.9 | 14.7 | 15.3 | 5.1 | 0.4 | 1547 |
0461 | | 12-17 23:00 | 15.0 | 14.9 | 15.3 | 5.0 | 0.4 | 1570 |
0462 | | 12-17 23:30 | 15.2 | 14.9 | 15.7 | 4.8 | 0.4 | 1539 |
0463 | | 12-18 00:00 | 15.2 | 15.0 | 15.7 | 4.7 | 0.4 | 1502 |
0464 | | 12-18 00:30 | 15.5 | 15.2 | 15.9 | 4.6 | 0.4 | 1556 |
0465 | | 12-18 01:00 | 15.4 | 15.2 | 15.8 | 4.6 | 0.4 | 1487 |
0466 | | 12-18 01:30 | 15.6 | 15.3 | 16.2 | 4.5 | 0.4 | 1520 |
0467 | | 12-18 02:00 | 15.6 | 15.4 | 16.1 | 4.5 | 0.4 | 1502 |
0468 | | 12-18 02:30 | 15.4 | 15.1 | 15.6 | 4.7 | 0.4 | 1595 |
0469 | | 12-18 03:00 | 15.3 | 14.9 | 15.9 | 4.7 | 0.4 | 1619 |
0470 | | 12-18 03:30 | 15.6 | 15.1 | 16.0 | 4.5 | 0.4 | 1425 |
0471 | | 12-18 04:00 | 15.7 | 15.4 | 16.3 | 4.4 | 0.4 | 1473 |
0472 | | 12-18 04:30 | 15.8 | 15.7 | 16.3 | 4.2 | 0.4 | 1462 |
0473 | | 12-18 05:00 | 15.7 | 15.3 | 15.9 | 4.3 | 0.4 | 1661 |
0474 | | 12-18 05:30 | 15.5 | 15.4 | 16.0 | 4.6 | 0.4 | 1571 |
0475 | | 12-18 06:00 | 15.6 | 15.4 | 16.3 | 4.4 | 0.4 | 1553 |
0476 | | 12-18 06:30 | 15.8 | 15.6 | 16.3 | 4.3 | 0.4 | 1567 |
0477 | | 12-18 07:00 | 10.6 | 6.1 | 16.1 | 6.3 | 3.6 | 1843 |
0478 | | 12-18 07:30 | 6.4 | 6.2 | 7.1 | 10.3 | 3.8 | 1993 |
0479 | | 12-18 08:00 | 7.0 | 6.7 | 7.4 | 12.6 | 0.8 | 1981 |
0480 | | 12-18 08:30 | 7.4 | 6.9 | 7.9 | 12.3 | 0.6 | 2004 |
0481 | | 12-18 09:00 | 8.1 | 7.7 | 8.8 | 11.5 | 0.5 | 1955 |
0482 | | 12-18 09:30 | 8.7 | 8.2 | 9.0 | 11.0 | 0.5 | 1953 |
0483 | | 12-18 10:00 | 8.7 | 8.6 | 9.3 | 11.0 | 0.5 | 1948 |
0484 | | 12-18 10:30 | 8.9 | 8.5 | 9.4 | 10.8 | 0.5 | 1305 |
0485 | | 12-18 11:00 | 9.7 | 9.4 | 9.9 | 10.1 | 0.4 | 670 |
0486 | | 12-18 11:30 | 9.6 | 9.5 | 10.0 | 10.1 | 0.5 | 1617 |
0487 | | 12-18 12:00 | 9.2 | 8.9 | 9.6 | 10.3 | 0.6 | 1805 |
0488 | | 12-18 12:30 | 9.5 | 9.2 | 10.0 | 10.2 | 0.4 | 1944 |
0489 | | 12-18 13:00 | 9.7 | 9.5 | 10.4 | 9.9 | 0.5 | 1969 |
0490 | | 12-18 13:30 | 9.7 | 9.3 | 10.1 | 10.0 | 0.5 | 1483 |
0491 | | 12-18 14:00 | 9.5 | 9.4 | 9.8 | 9.7 | 1.1 | 64 |
0492 | | 12-18 14:30 | 10.0 | 9.5 | 10.6 | 9.0 | 1.2 | 1053 |
0493 | | 12-18 15:00 | 10.4 | 10.2 | 10.8 | 9.3 | 0.4 | 1877 |
0494 | | 12-18 15:30 | 10.0 | 9.6 | 10.5 | 9.6 | 0.4 | 1864 |
0495 | | 12-18 16:00 | 10.1 | 9.9 | 10.6 | 9.5 | 0.4 | 1896 |
0496 | | 12-18 16:30 | 10.3 | 10.0 | 10.7 | 9.3 | 0.4 | 1933 |
0497 | | 12-18 17:00 | 10.4 | 10.3 | 10.9 | 9.3 | 0.4 | 1904 |
0498 | | 12-18 17:30 | 11.5 | 10.3 | 13.0 | 9.0 | 4.5 | 1212 |
0499 | | 12-18 18:00 | 12.4 | 12.3 | 12.8 | 7.3 | 0.4 | 5601 |
0500 | | 12-18 18:30 | 9.7 | 7.4 | 10.5 | 9.4 | 0.9 | 4224 |
0501 | | 12-18 19:00 | 10.7 | 10.0 | 11.4 | 8.9 | 0.4 | 4112 |
0502 | | 12-18 19:30 | 11.9 | 11.0 | 12.7 | 7.6 | 0.4 | 4303 |
0503 | | 12-18 20:00 | 12.8 | 12.5 | 13.3 | 6.8 | 0.4 | 4214 |
0504 | | 12-18 20:30 | 12.6 | 12.4 | 13.1 | 7.0 | 0.4 | 4193 |
0505 | | 12-18 21:00 | 12.4 | 12.2 | 12.8 | 7.1 | 0.4 | 4269 |
0506 | | 12-18 21:30 | 12.4 | 12.3 | 12.9 | 7.1 | 0.4 | 4272 |
0507 | | 12-18 22:00 | 12.3 | 12.2 | 12.7 | 7.3 | 0.4 | 4222 |
0508 | | 12-18 22:30 | 12.2 | 11.8 | 12.5 | 7.4 | 0.4 | 4255 |
0509 | | 12-18 23:00 | 12.8 | 12.5 | 13.3 | 6.7 | 0.4 | 4083 |
0510 | | 12-18 23:30 | 12.5 | 12.0 | 13.1 | 7.1 | 0.4 | 4179 |
0511 | | 12-19 00:00 | 12.2 | 12.0 | 12.6 | 7.4 | 0.4 | 4212 |
0512 | | 12-19 00:30 | 12.3 | 12.1 | 12.8 | 7.2 | 0.4 | 4292 |
0513 | | 12-19 01:00 | 12.5 | 12.3 | 12.9 | 7.1 | 0.4 | 4202 |
0514 | | 12-19 01:30 | 12.5 | 12.2 | 12.8 | 7.1 | 0.4 | 4147 |
0515 | | 12-19 02:00 | 12.7 | 12.4 | 13.0 | 6.9 | 0.4 | 4237 |
0516 | | 12-19 02:30 | 12.6 | 12.3 | 13.2 | 6.9 | 0.4 | 4225 |
0517 | | 12-19 03:00 | 11.8 | 7.8 | 13.5 | 7.3 | 0.7 | 1911 |
0518 | | 12-19 03:30 | 14.8 | 13.1 | 16.4 | 4.7 | 0.4 | 1866 |
0519 | | 12-19 04:00 | 10.3 | 9.1 | 16.2 | 8.3 | 1.4 | 2174 |
0520 | | 12-19 04:30 | 11.7 | 9.1 | 14.7 | 7.7 | 0.6 | 1976 |
0521 | | 12-19 05:00 | 19.3 | 15.3 | 22.7 | 1.7 | 0.6 | 1159 |
0522 | | 12-19 05:30 | 24.0 | 22.0 | 26.6 | 1.2 | 0.6 | 652 |
0523 | | 12-19 06:00 | 27.3 | 25.1 | 29.4 | 1.2 | 0.8 | 410 |
0524 | | 12-19 06:30 | 26.9 | 24.9 | 29.2 | 1.3 | 1.3 | 333 |
0525 | | 12-19 07:00 | 28.6 | 27.4 | 29.7 | 1.4 | 0.7 | 712 |
0526 | | 12-19 07:30 | 28.3 | 26.9 | 29.5 | 1.4 | 0.7 | 851 |
0527 | | 12-19 08:00 | 28.4 | 26.8 | 30.0 | 1.2 | 0.6 | 542 |
0528 | | 12-19 08:30 | 26.1 | 21.6 | 30.6 | 1.9 | 1.5 | 1298 |
0529 | | 12-19 09:00 | 15.9 | 9.8 | 22.6 | 6.7 | 1.8 | 4630 |
0530 | | 12-19 09:30 | 10.9 | 9.9 | 12.2 | 11.7 | 0.8 | 4289 |
0531 | | 12-19 10:00 | 11.7 | 10.8 | 12.9 | 10.9 | 0.4 | 4133 |
0532 | | 12-19 10:30 | 12.6 | 12.0 | 13.2 | 9.9 | 0.4 | 4144 |
0533 | | 12-19 11:00 | 12.8 | 12.4 | 13.7 | 9.6 | 0.5 | 4240 |
0534 | | 12-19 11:30 | 13.3 | 12.7 | 13.9 | 9.0 | 0.5 | 4128 |
0535 | | 12-19 12:00 | 13.4 | 12.8 | 14.1 | 8.9 | 0.5 | 3957 |
0536 | | 12-19 12:30 | 13.3 | 12.8 | 14.0 | 8.9 | 0.6 | 4137 |
0537 | | 12-19 13:00 | 13.5 | 12.9 | 14.3 | 8.7 | 0.5 | 4018 |
0538 | | 12-19 13:30 | 13.6 | 12.9 | 14.8 | 8.6 | 0.6 | 4054 |
0539 | | 12-19 14:00 | 14.2 | 13.6 | 15.3 | 8.0 | 0.6 | 3978 |
0540 | | 12-19 14:30 | 14.7 | 13.9 | 15.7 | 7.6 | 0.5 | 4012 |
0541 | | 12-19 15:00 | 14.1 | 8.8 | 15.2 | 7.9 | 0.8 | 3876 |
0542 | | 12-19 15:30 | 13.8 | 9.3 | 16.6 | 8.0 | 1.0 | 3769 |
0543 | | 12-19 16:00 | 10.7 | 9.8 | 11.9 | 11.3 | 0.8 | 4150 |
0544 | | 12-19 16:30 | 11.5 | 10.9 | 13.0 | 10.9 | 0.4 | 3951 |
0545 | | 12-19 17:00 | 13.4 | 9.1 | 17.7 | 8.2 | 1.1 | 3819 |
0546 | | 12-19 17:30 | 10.7 | 9.9 | 11.7 | 10.9 | 1.1 | 4011 |
0547 | | 12-19 18:00 | 11.3 | 10.7 | 13.3 | 11.0 | 0.5 | 4015 |
0548 | | 12-19 18:30 | 12.9 | 12.1 | 14.6 | 9.2 | 0.5 | 3863 |
0549 | | 12-19 19:00 | 13.7 | 12.9 | 14.6 | 8.6 | 0.4 | 3968 |
0550 | | 12-19 19:30 | 15.0 | 14.1 | 16.0 | 7.2 | 0.5 | 3791 |
0551 | | 12-19 20:00 | 15.0 | 14.2 | 15.9 | 7.2 | 0.5 | 3935 |
0552 | | 12-19 20:30 | 14.6 | 13.6 | 15.7 | 7.6 | 0.5 | 3875 |
0553 | | 12-19 21:00 | 14.5 | 10.0 | 15.3 | 7.6 | 0.6 | 3983 |
0554 | | 12-19 21:30 | 14.6 | 9.0 | 17.3 | 7.3 | 0.7 | 3866 |
0555 | | 12-19 22:00 | 17.3 | 16.7 | 18.0 | 4.9 | 0.4 | 3805 |
0556 | | 12-19 22:30 | 17.9 | 17.5 | 18.8 | 4.4 | 0.4 | 3776 |
0557 | | 12-19 23:00 | 12.6 | 10.0 | 18.4 | 8.8 | 1.3 | 3900 |
0558 | | 12-19 23:30 | 11.7 | 11.1 | 12.7 | 10.6 | 0.4 | 4153 |
0559 | | 12-20 00:00 | 12.3 | 11.3 | 13.0 | 10.0 | 0.4 | 4051 |
0560 | | 12-20 00:30 | 13.2 | 12.3 | 14.1 | 9.1 | 0.4 | 4165 |
0561 | | 12-20 01:00 | 13.1 | 9.2 | 15.1 | 8.7 | 0.9 | 3999 |
0562 | | 12-20 01:30 | 18.2 | 15.3 | 20.4 | 4.1 | 0.4 | 3872 |
0563 | | 12-20 02:00 | 19.2 | 18.8 | 20.5 | 3.2 | 0.4 | 3755 |
0564 | | 12-20 02:30 | 19.3 | 19.0 | 19.7 | 3.1 | 0.4 | 3672 |
0565 | | 12-20 03:00 | 19.2 | 9.3 | 20.2 | 2.8 | 0.9 | 3687 |
0566 | | 12-20 03:30 | 11.4 | 10.0 | 13.3 | 10.2 | 1.1 | 4019 |
0567 | | 12-20 04:00 | 12.0 | 11.4 | 12.9 | 10.3 | 0.5 | 4035 |
0568 | | 12-20 04:30 | 13.0 | 12.0 | 15.1 | 9.2 | 0.5 | 4075 |
0569 | | 12-20 05:00 | 14.3 | 12.6 | 15.8 | 8.0 | 0.5 | 4080 |
0570 | | 12-20 05:30 | 14.9 | 14.2 | 15.4 | 7.4 | 0.4 | 4108 |
0571 | | 12-20 06:00 | 15.1 | 14.3 | 16.3 | 7.3 | 0.4 | 3978 |
0572 | | 12-20 06:30 | 15.4 | 14.5 | 16.1 | 6.9 | 0.4 | 4062 |
0573 | | 12-20 07:00 | 15.7 | 15.1 | 16.2 | 6.6 | 0.4 | 4091 |
0574 | | 12-20 07:30 | 16.5 | 15.6 | 17.7 | 5.9 | 0.4 | 3984 |
0575 | | 12-20 08:00 | 16.3 | 14.3 | 17.8 | 6.0 | 0.4 | 3968 |
0576 | | 12-20 08:30 | 16.2 | 14.7 | 18.0 | 6.1 | 0.4 | 3860 |
0577 | | 12-20 09:00 | 20.5 | 18.2 | 22.3 | 2.2 | 0.4 | 3376 |
0578 | | 12-20 09:30 | 24.7 | 22.0 | 26.7 | 1.2 | 0.4 | 1768 |
0579 | | 12-20 10:00 | 29.4 | 26.7 | 32.2 | 1.1 | 0.7 | 554 |
0580 | | 12-20 10:30 | 31.5 | 30.1 | 34.1 | 1.1 | 0.7 | 59 |
0581 | | 12-20 11:00 | 33.6 | 32.5 | 35.2 | 1.2 | 1.1 | 19 |
0582 | | 12-20 11:30 | 33.7 | 32.6 | 34.3 | 0.9 | 0.6 | 179 |
0583 | | 12-20 12:00 | 32.2 | 22.3 | 35.2 | 1.6 | 2.0 | 88 |
0584 | | 12-20 12:30 | 21.5 | 20.6 | 23.5 | 5.8 | 3.7 | 571 |
0585 | | 12-20 13:00 | 21.1 | 20.6 | 22.0 | 7.0 | 0.7 | 776 |
0586 | | 12-20 13:30 | 21.7 | 21.0 | 22.6 | 6.4 | 0.7 | 777 |
0587 | | 12-20 14:00 | 15.0 | 10.3 | 23.1 | 5.7 | 8.2 | 761 |
0588 | | 12-20 14:30 | 10.5 | 10.3 | 10.7 | 8.5 | 10.0 | 729 |
0589 | | 12-20 15:00 | 10.5 | 10.3 | 10.8 | 9.5 | 8.9 | 730 |
0590 | | 12-20 15:30 | 10.5 | 10.3 | 10.8 | 9.9 | 8.5 | 738 |
0591 | | 12-20 16:00 | 10.4 | 10.3 | 10.7 | 10.2 | 8.2 | 733 |
0592 | | 12-20 16:30 | 10.4 | 10.4 | 10.8 | 10.6 | 7.8 | 738 |
0593 | | 12-20 17:00 | 10.5 | 10.3 | 10.9 | 10.9 | 7.4 | 732 |
0594 | | 12-20 17:30 | 10.5 | 10.3 | 10.9 | 11.2 | 7.1 | 739 |
0595 | | 12-20 18:00 | 10.4 | 10.3 | 10.8 | 11.4 | 6.8 | 715 |
0596 | | 12-20 18:30 | 10.4 | 10.3 | 10.8 | 11.7 | 6.5 | 742 |
0597 | | 12-20 19:00 | 10.4 | 10.3 | 10.7 | 12.0 | 6.3 | 750 |
0598 | | 12-20 19:30 | 10.4 | 10.3 | 10.9 | 12.2 | 6.1 | 742 |
0599 | | 12-20 20:00 | 10.4 | 10.3 | 10.8 | 12.5 | 5.8 | 735 |
0600 | | 12-20 20:30 | 10.4 | 10.3 | 10.7 | 12.8 | 5.5 | 740 |
0601 | | 12-20 21:00 | 10.4 | 10.3 | 10.7 | 13.0 | 5.2 | 734 |
0602 | | 12-20 21:30 | 10.4 | 10.3 | 10.8 | 13.3 | 4.9 | 726 |
0603 | | 12-20 22:00 | 10.4 | 10.3 | 10.8 | 13.5 | 4.7 | 735 |
0604 | | 12-20 22:30 | 10.4 | 10.3 | 10.7 | 13.8 | 4.4 | 740 |
0605 | | 12-20 23:00 | 10.3 | 10.3 | 10.6 | 14.1 | 4.1 | 737 |
0606 | | 12-20 23:30 | 10.4 | 10.3 | 10.8 | 14.4 | 3.9 | 725 |
0607 | | 12-21 00:00 | 10.4 | 10.3 | 10.7 | 14.7 | 3.5 | 738 |
0608 | | 12-21 00:30 | 10.4 | 10.3 | 10.7 | 14.9 | 3.2 | 738 |
0609 | | 12-21 01:00 | 10.4 | 10.3 | 10.7 | 15.2 | 3.0 | 734 |
0610 | | 12-21 01:30 | 10.4 | 10.3 | 10.7 | 15.5 | 2.7 | 717 |
0611 | | 12-21 02:00 | 10.4 | 10.3 | 10.7 | 15.7 | 2.5 | 738 |
0612 | | 12-21 02:30 | 10.3 | 10.3 | 10.6 | 16.0 | 2.3 | 737 |
0613 | | 12-21 03:00 | 10.3 | 10.3 | 10.4 | 16.3 | 2.0 | 734 |
0614 | | 12-21 03:30 | 10.3 | 10.2 | 10.8 | 16.5 | 1.7 | 717 |
0615 | | 12-21 04:00 | 10.3 | 10.2 | 10.7 | 16.8 | 1.4 | 738 |
0616 | | 12-21 04:30 | 10.4 | 10.3 | 10.6 | 17.1 | 1.0 | 713 |
0617 | | 12-21 05:00 | 10.4 | 10.3 | 10.7 | 17.3 | 0.8 | 737 |
0618 | | 12-21 05:30 | 10.4 | 10.3 | 10.8 | 17.4 | 0.7 | 737 |
0619 | | 12-21 06:00 | 10.4 | 10.3 | 10.7 | 17.4 | 0.7 | 727 |
0620 | | 12-21 06:30 | 10.4 | 10.3 | 10.7 | 17.5 | 0.7 | 724 |
0621 | | 12-21 07:00 | 10.4 | 10.3 | 10.7 | 17.5 | 0.6 | 737 |
0622 | | 12-21 07:30 | 10.3 | 10.2 | 10.6 | 17.5 | 0.7 | 737 |
0623 | | 12-21 08:00 | 10.3 | 10.2 | 10.6 | 17.1 | 0.8 | 810 |
0624 | | 12-21 08:30 | 10.4 | 10.3 | 10.7 | 13.1 | 0.6 | 1933 |
0625 | | 12-21 09:00 | 10.5 | 10.3 | 10.8 | 11.4 | 0.7 | 2736 |
0626 | | 12-21 09:30 | 10.5 | 10.4 | 10.9 | 11.3 | 0.5 | 2770 |
0627 | | 12-21 10:00 | 10.6 | 10.4 | 11.0 | 11.0 | 0.8 | 2744 |
0628 | | 12-21 10:30 | 10.6 | 10.5 | 11.1 | 11.1 | 0.7 | 2751 |
0629 | | 12-21 11:00 | 10.5 | 10.2 | 10.9 | 10.7 | 1.3 | 2786 |
0630 | | 12-21 11:30 | 10.4 | 10.2 | 10.9 | 11.5 | 0.6 | 2775 |
0631 | | 12-21 12:00 | 10.2 | 9.7 | 10.7 | 11.2 | 1.0 | 2732 |
0632 | | 12-21 12:30 | 10.2 | 9.8 | 10.8 | 11.4 | 0.9 | 2767 |
0633 | 
0634 | ## 6. 已经排除的
0635 | 
0636 | - 写入速度、每批单独提交：12-18 写入和读池排队都最重的时候（每小时写入 8000 多万行），taosd 一直在 13.5G 以下；12-20 09:00~12:10 写入掉到接近 0 的时候，内存反而涨得最凶。
0637 | - 文件合并（4 天里 3 次）、查询线程池被打满（20 次流任务被撤掉之前的 3 分钟里，查询池排队都是 0）、站所有没有实时数据。
0638 | - 一次对照：今天 15:00 前后因为几条大范围的只读查询，磁盘被打满约 3 分钟（等盘线程 32 个、盘 100%），期间 taosd 内存没有上涨。所以磁盘打满是内存上涨的结果，不是原因。
0639 | 
0640 | ## 7. 官方文档的说法和我们查到的数据
0641 | 
0642 | ### 7.1 官方文档（3.4 版）
0643 | 
0644 | - 超出 WATERMARK 的乱序数据、同时间戳的更新、删除，靠重算来保证结果正确。
0645 | - 乱序数据对普通窗口触发：默认重算，可选忽略（`IGNORE_DISORDER`）。`IGNORE_DISORDER` 忽略的乱序，也包括对已写入数据的更新。
0646 | - `EXPIRED_TIME`：比「分组内最新事件时间减 exp_time」还早的数据算过期。过期数据不自动触发计算或重算，但不影响计算范围。按事件时间顺序写入的数据不会过期。
0647 | - `STOP STREAM` 持久有效，重启不恢复；`START STREAM` 不带 `IGNORE UNTREATED` 会把停止期间写入的数据按历史补算一遍。
0648 | - 3.4.4.2 的版本说明里，没有针对「流计算内存持续上涨」或「读线程吃满」的修复条目。
0649 | 
0650 | ### 7.2 数据
0651 | 
0652 | - 回灌的时间范围固定是 2026-12-06 09:00 ~ 2026-12-12 08:55。
0653 | - 参与用能计算的 8,267 张子表，按最后一行的时间分：8,211 张的最后一行在 2026-12-20 10:00 之后，16 张在 12-12 09:00 ~ 12-20 10:00 之间，40 张只有回灌范围内的数据。所以 99.5% 的子表上，回灌行都比分组内最新数据早 4~14 天，属于超出 WATERMARK 的乱序数据。
0654 | - 正常链路：12-19 20:00~20:10 和 12-20 07:00~07:10 两个窗口共 465,777 行，其中带增量的 152,177 行，和按时间顺序算出来的差分逐行一致；没有发现旧消息后到、排在增量行前面的情况。
0655 | - `EXPIRED_TIME` 和 `IGNORE_DISORDER` 都挡不住那 40 张只有回灌数据的子表：对它们来说，回灌是按时间顺序写入的。
0656 | 
0657 | ### 7.3 我们的初步判断（推断）
0658 | 
0659 | - 回灌期间真正吃资源的在流「读数据」这一段：6 个读线程吃满，缓存失效重读的日志刷屏，而触发计算只有每分钟 159 次。乱序判断发生在读之后，所以关掉乱序重算，未必能压住读线程和内存。
0660 | - 没有直接证据说明涨出来的内存具体是哪一块持有的，TDengine 没有按组件拆开的内存指标。间接证据是：内存只在流任务被撤掉时回落，不回灌不涨，一回灌就涨。
0661 | 

<!-- 原文结束：第 661 行 -->
