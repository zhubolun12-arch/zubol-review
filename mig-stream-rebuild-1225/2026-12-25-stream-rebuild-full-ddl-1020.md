# 重建能耗流关闭乱序重算：EXPIRED_TIME(1h) vs IGNORE_DISORDER 决策咨询（v2 全量 DDL 对照版）

> §0 材料指纹：2026-12-25 10:35 · **v3（作废 v2）**：新增 §9 MongoDB 字段清单 / §10 TDengine 实时表结构 / §11 映射与阻碍点 / §12 DataX 可行性评估请求（Q9~Q13）· 环境=192.168.161.161 TDengine（当前承载）+192.168.110.215（Mongo 源/前 TD 承载）· 范围=ops_monitor 库 8 条流 DROP+重建 + DataX 可行性评估 · 目标读者=GPT 对抗审查 · 作者=Claude Code · 含内网拓扑与完整 DDL，不含任何凭据
>
> 一句话问题（一）流改造：历史能耗回灌是乱序写入，会触发 8 条流对受影响窗口全量重算（已实锤为 215 内存换页风暴与 161 写入 60s 超时的共同根因）。两个官方开关都能关掉它：`EXPIRED_TIME(1h)` vs `IGNORE_DISORDER`，需删流重建、二选一。**§3 是改前定义全文（=161 当前在跑/现行 init），§4 是改后定义全文（重建目标）**，请逐条审查并在两开关间裁决、指出语义陷阱、评估第三条路。
>
> 一句话问题（二）写入工具：请基于 §9~§11 的实测字段清单与映射缺口，评估 **DataX（mongodbreader + TDengine writer）迁移 rt 表的可行性**（Q9~Q13）。

## 1. 环境与数据形态（全部实测）

- **TDengine TSDB-OSS 3.4.3.9.community**（服务端 git bde4c6c / 2026-11-02 构建；libtaos 3.4.3.9；taos-jdbcdriver 3.8.3；new-stream 引擎）。
- **迁移链**：MongoDB `cmMonitorDataLog` → TD 实时超表 `st_monitor_data_realtime`（每点位一子表，表名=TAG 拼接 MD5）。六步链中 RT_BACKFILL 占 99% 工作量（压测单站 ~348.7 万行 ×490 站）。
- **回灌必乱序（实测）**：12-21 分组统计 8,267 张用能子表 LAST_ROW(ts)，8,211 张（99.3%）最新行在回灌窗口之后。161 存量子表 **1,027,471 张**（老压测遗留），回灌窗口（12-06~12-12）相对存量与实时新数据全是乱序。
- **实测症状（12-25，161，回灌进行中）**：taosd 日志最近 20 万行 = 114,756 条 `trigger-fire` + 45,853 条 `vnode-query` 排队超时（写池仅 107 条）；32 个 `vnode-st-reader`（64 物理核÷2 自动配置）79~87% CPU；迁移 `stmt2_bind` 60s 超时 34 笔，单批最大 49.25s。
- **内存画像（215，12-19~22 定谳）**：不触发重算时 taosd 平稳 10.3~10.8G（19h 实测）；回灌重算期一波 +5~20G 后换页风暴。机制=sink 端结果缓存（全局预算 `streamBufferSize` 215=19171MB）+ 每分组 winBuf（无缩容）+ 重算查询内存。12-13 taosd 曾 49.4G 被 OOM 杀。
- **迁移自带直写兜底**：六步链 RECOMP_DIFF/RECOMP_LOAD/DERIVE_DIM/AGG×2 用 INSERT..SELECT 把流会算的算一遍（与流同源恒等，实验实证）。**「流不算历史」不产生缺口，反而消除迁移期双重计算**。残余缺口：设备层历史在 215 只有 AGG 会写而 215 旧表近空（现场有数据无此问题）——另案处理。
- **迁移上界纪律**：上界 = floorHour(任务创建 − 2h) ⇒ 回灌距最新实时 ≥2h ⇒ **EXPIRED_TIME 值必须 <2h**，取 1h。

## 2. 机制定谳（3.4.3.9 本地文档逐字核对 + 源码 + 两轮迁移实验）

- 乱序默认重算：超 WATERMARK 的乱序写入/更新，INTERVAL/SLIDING 窗默认重算受影响窗口；「数据更新（同时间戳重复写）当做乱序数据处理（重算）」。
- `EXPIRED_TIME(exp_time)`：「指定过期数据间隔并忽略过期数据」。按**分组**最新事件时间 − exp_time 判过期；**顺序写入永不过期，只有乱序数据可能过期**；过期数据不计算、不重算、不影响计算范围。
- `IGNORE_DISORDER`：「忽略触发表的乱序数据……既包括新的乱序写入，也包括对已写入数据的更新操作」。无参数一刀切。
- 两者均为**建流时选项，改动=删流重建**。
- **`FILL_HISTORY_FIRST` 处置口径：init 保持原样不动，移除只以本次增量脚本存在**（现场空库建流时 fhf 本就无历史可算、无害；它只在「库里已有数据时建流」才生效——两轮迁移实验实证「改 fhf 拦不住运行期重算」，而带着它对 16.9 亿行/103 万子表重建 = 自造全量补算风暴，故增量脚本中必须删除）。
- 调 WATERMARK/MAX_DELAY 拦不住回灌重算（水位线只管窗口关闭时刻）——已否决。

## 3. 改前：8 条流完整定义（现行 init / 161 在跑，2026-12-25 之前）

> 注：161 实际在跑的 7 条与下文逐字一致；**唯独 `stream_monitor_load_all_stat_min` 161 跑的是 2026-11-04 旧实现**（见 §3.9），本次重建将把其对齐到下文 init 版本（与 215 12-21 运行态快照一致）。

### 3.1 stream_monitor_load_stat_96point

```sql
CREATE STREAM ops_monitor.stream_monitor_load_stat_96point
INTERVAL(15m) SLIDING(15m)
FROM ops_monitor.st_monitor_data_realtime
PARTITION BY tbname, monitor_common_code, station_id, line_id, device_id
STREAM_OPTIONS(
  WATERMARK(2m) |
  MAX_DELAY(2m) |
  FILL_HISTORY_FIRST('2026-08-01 00:00:00') |
  PRE_FILTER(energy_cal_config_flag = 1 AND device_type_code in ('1005', '1052', '1053', '1054'))
)
INTO ops_monitor.st_monitor_load_stat_96point
OUTPUT_SUBTABLE(concat('point96_load_', %%1))
TAGS(
  monitor_common_code BINARY(128) AS %%2,
  station_id BIGINT AS %%3,
  line_id BIGINT AS %%4,
  device_id BIGINT AS %%5
)
AS SELECT
              _twstart AS ts,
              CAST(LAST(m.current_value) - FIRST(m.current_value) AS DECIMAL(16,4)) AS energy_consumption,
              CAST((LAST(m.current_value) - FIRST(m.current_value)) * 4 AS DECIMAL(16,4)) AS avg_load,
              CAST(FIRST(m.current_value) AS DECIMAL(16,4)) AS start_val,
              CAST(LAST(m.current_value) AS DECIMAL(16,4)) AS end_val
   FROM %%tbname m
   WHERE 1=1
     AND m.energy_cal_config_flag = 1
     AND m.device_type_code in ('1005', '1052', '1053', '1054')
     AND m.ts >= _twstart AND m.ts < _twend;
```

### 3.2 stream_monitor_load_all_stat_min（init 版；161 在跑旧实现见 §3.9）

```sql
CREATE STREAM ops_monitor.stream_monitor_load_all_stat_min
INTERVAL(15m) SLIDING(1m)
FROM ops_monitor.st_monitor_data_realtime
PARTITION BY tbname, monitor_common_code, station_id, line_id, device_id, device_type_code
STREAM_OPTIONS(
  WATERMARK(1m) |
  MAX_DELAY(2m) |
  FILL_HISTORY_FIRST('2026-08-05 00:00:00') |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_monitor_load_all_stat_min
OUTPUT_SUBTABLE(concat('min_load_', %%1))
TAGS(
  monitor_common_code BINARY(128) AS %%2,
  station_id BIGINT AS %%3,
  line_id    BIGINT AS %%4,
  device_id  BIGINT AS %%5,
  device_type_code BINARY(32) AS %%6
)
AS SELECT
              _twend AS ts,
              CAST(SUM(last_chg) * 4 AS DECIMAL(16,4)) AS avg_load
   FROM %%tbname
   WHERE 1=1
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 3.3 stream_monitor_energy_diff_hour

```sql
CREATE STREAM ops_monitor.stream_monitor_energy_diff_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_data_realtime
PARTITION BY tbname, monitor_common_code, station_id, remote_type, device_id, monitor_device_id, line_id, dept_id, energy_type, energy_cal_config_flag, station_cal_config_flag, device_type_code, monitor_type, monitor_type_code
STREAM_OPTIONS(
  WATERMARK(1m) |
  MAX_DELAY(1m) |
  FILL_HISTORY_FIRST('2026-08-05 00:00:00') |
  PRE_FILTER(energy_cal_config_flag = 1 )
)
INTO ops_monitor.st_monitor_energy_diff_hour
OUTPUT_SUBTABLE(concat('hour_energy_diff_', %%1))
TAGS(
  monitor_common_code BINARY(128) AS %%2,
  station_id BIGINT AS %%3,
  remote_type INT AS %%4,
  device_id BIGINT AS %%5,
  monitor_device_id BIGINT AS %%6,
  line_id BIGINT AS %%7,
  dept_id BIGINT AS %%8,
  energy_type INT AS %%9,
  energy_cal_config_flag INT AS %%10,
  station_cal_config_flag INT AS %%11,
  device_type_code BINARY(32) AS %%12,
  monitor_type INT AS %%13,
  monitor_type_code BINARY(32) AS %%14
)
AS SELECT
              _twstart AS ts,
              CAST((SUM(last_chg)) AS DECIMAL(16,4)) AS energy_diff
   FROM %%tbname
   WHERE 1=1
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 3.4 stream_dept_energy_stat_hour

```sql
CREATE STREAM ops_monitor.stream_dept_energy_stat_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY dept_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  MAX_DELAY(5m) |
  FILL_HISTORY_FIRST('2026-08-05 00:00:00') |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_dept_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_dpes_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  dept_id BIGINT AS %%1,
  energy_type INT AS %%2
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND dept_id = %%1
     AND energy_type = %%2
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 3.5 stream_device_energy_stat_hour_cm

```sql
CREATE STREAM ops_monitor.stream_device_energy_stat_hour_cm
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY device_id, station_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  MAX_DELAY(5m) |
  FILL_HISTORY_FIRST('2026-08-05 00:00:00') |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_device_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_dves_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  device_id BIGINT AS %%1,
  station_id BIGINT AS %%2,
  energy_type INT AS %%3,
  monitor_flag BOOL AS FALSE
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND device_id = %%1
     AND station_id = %%2
     AND energy_type = %%3
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 3.6 stream_device_energy_stat_hour_other

```sql
CREATE STREAM ops_monitor.stream_device_energy_stat_hour_other
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY monitor_device_id, station_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  MAX_DELAY(5m) |
  FILL_HISTORY_FIRST('2026-08-05 00:00:00') |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_device_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_other_dves_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  device_id BIGINT AS %%1,
  station_id BIGINT AS %%2,
  energy_type INT AS %%3,
  monitor_flag BOOL AS TRUE
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND monitor_device_id = %%1
     AND station_id = %%2
     AND energy_type = %%3
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 3.7 stream_energy_type_energy_stat_hour

```sql
CREATE STREAM ops_monitor.stream_energy_type_energy_stat_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY energy_type, station_id, line_id
STREAM_OPTIONS(
  WATERMARK(5m) |
  MAX_DELAY(5m) |
  FILL_HISTORY_FIRST('2026-08-05 00:00:00')|
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_energy_type_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_energy_type_dves_', CAST(%%1 AS VARCHAR), '_', CAST(%%2 AS VARCHAR), '_', CAST(%%3 AS VARCHAR)))
TAGS(
  energy_type INT AS %%1,
  station_id BIGINT AS %%2,
  line_id BIGINT AS %%3
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND energy_type = %%1
     AND station_id = %%2
     AND line_id = %%3
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 3.8 stream_station_energy_stat_hour

```sql
CREATE STREAM ops_monitor.stream_station_energy_stat_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY station_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  MAX_DELAY(5m) |
  FILL_HISTORY_FIRST('2026-08-01 00:00:00') |
  PRE_FILTER(energy_cal_config_flag = 1 and station_cal_config_flag = 0 )
)
INTO ops_monitor.st_station_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_ses_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  station_id BIGINT AS %%1,
  energy_type INT AS %%2
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND station_id = %%1
     AND energy_type = %%2
     AND energy_cal_config_flag = 1
     AND station_cal_config_flag = 0
     AND ts >= _twstart AND ts < _twend;
```

### 3.9 附：161 在跑的 load_all_stat_min 旧实现（将被对齐为 §3.2/§5.2）

```sql
create stream ops_monitor.stream_monitor_load_all_stat_min
interval(1m) sliding(1m)
from ops_monitor.st_monitor_data_realtime
partition by tbname, monitor_common_code, station_id, line_id, device_id, device_type_code
stream_options(
  watermark(1m) |
  event_type(window_close) |
  max_delay(2m) |
  fill_history_first('2026-08-05 00:00:00') |
  pre_filter(energy_cal_config_flag = 1)
)
into ops_monitor.st_monitor_load_all_stat_min
output_subtable(concat('min_load_', %%1))
tags(
  monitor_common_code binary(128) as %%2,
  station_id bigint as %%3,
  line_id    bigint as %%4,
  device_id  bigint as %%5,
  device_type_code binary(32) as %%6
)
as select
      _twstart as ts,
      cast(sum(last_chg) * 4 as decimal(16, 4)) as avg_load
   from %%tbname
   where 1=1
     and energy_cal_config_flag = 1
     and ts >= _twstart - 15m
     and ts < _twstart
```

## 4. 改后：8 条流完整定义（重建目标，DROP 后按序 CREATE）

> 与 §3 的差异仅两处：①删 `FILL_HISTORY_FIRST(...)`；②加 `EXPIRED_TIME(1h)`。另 §3.9 旧实现 → §4.2 init 版。执行序：DROP 8 条 → 依 §4.1~4.8 顺序 CREATE。

### 4.1 stream_monitor_load_stat_96point

```sql
CREATE STREAM ops_monitor.stream_monitor_load_stat_96point
INTERVAL(15m) SLIDING(15m)
FROM ops_monitor.st_monitor_data_realtime
PARTITION BY tbname, monitor_common_code, station_id, line_id, device_id
STREAM_OPTIONS(
  WATERMARK(2m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(2m) |
  PRE_FILTER(energy_cal_config_flag = 1 AND device_type_code in ('1005', '1052', '1053', '1054'))
)
INTO ops_monitor.st_monitor_load_stat_96point
OUTPUT_SUBTABLE(concat('point96_load_', %%1))
TAGS(
  monitor_common_code BINARY(128) AS %%2,
  station_id BIGINT AS %%3,
  line_id BIGINT AS %%4,
  device_id BIGINT AS %%5
)
AS SELECT
              _twstart AS ts,
              CAST(LAST(m.current_value) - FIRST(m.current_value) AS DECIMAL(16,4)) AS energy_consumption,
              CAST((LAST(m.current_value) - FIRST(m.current_value)) * 4 AS DECIMAL(16,4)) AS avg_load,
              CAST(FIRST(m.current_value) AS DECIMAL(16,4)) AS start_val,
              CAST(LAST(m.current_value) AS DECIMAL(16,4)) AS end_val
   FROM %%tbname m
   WHERE 1=1
     AND m.energy_cal_config_flag = 1
     AND m.device_type_code in ('1005', '1052', '1053', '1054')
     AND m.ts >= _twstart AND m.ts < _twend;
```

### 4.2 stream_monitor_load_all_stat_min

```sql
CREATE STREAM ops_monitor.stream_monitor_load_all_stat_min
INTERVAL(15m) SLIDING(1m)
FROM ops_monitor.st_monitor_data_realtime
PARTITION BY tbname, monitor_common_code, station_id, line_id, device_id, device_type_code
STREAM_OPTIONS(
  WATERMARK(1m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(2m) |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_monitor_load_all_stat_min
OUTPUT_SUBTABLE(concat('min_load_', %%1))
TAGS(
  monitor_common_code BINARY(128) AS %%2,
  station_id BIGINT AS %%3,
  line_id    BIGINT AS %%4,
  device_id  BIGINT AS %%5,
  device_type_code BINARY(32) AS %%6
)
AS SELECT
              _twend AS ts,
              CAST(SUM(last_chg) * 4 AS DECIMAL(16,4)) AS avg_load
   FROM %%tbname
   WHERE 1=1
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 4.3 stream_monitor_energy_diff_hour

```sql
CREATE STREAM ops_monitor.stream_monitor_energy_diff_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_data_realtime
PARTITION BY tbname, monitor_common_code, station_id, remote_type, device_id, monitor_device_id, line_id, dept_id, energy_type, energy_cal_config_flag, station_cal_config_flag, device_type_code, monitor_type, monitor_type_code
STREAM_OPTIONS(
  WATERMARK(1m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(1m) |
  PRE_FILTER(energy_cal_config_flag = 1 )
)
INTO ops_monitor.st_monitor_energy_diff_hour
OUTPUT_SUBTABLE(concat('hour_energy_diff_', %%1))
TAGS(
  monitor_common_code BINARY(128) AS %%2,
  station_id BIGINT AS %%3,
  remote_type INT AS %%4,
  device_id BIGINT AS %%5,
  monitor_device_id BIGINT AS %%6,
  line_id BIGINT AS %%7,
  dept_id BIGINT AS %%8,
  energy_type INT AS %%9,
  energy_cal_config_flag INT AS %%10,
  station_cal_config_flag INT AS %%11,
  device_type_code BINARY(32) AS %%12,
  monitor_type INT AS %%13,
  monitor_type_code BINARY(32) AS %%14
)
AS SELECT
              _twstart AS ts,
              CAST((SUM(last_chg)) AS DECIMAL(16,4)) AS energy_diff
   FROM %%tbname
   WHERE 1=1
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 4.4 stream_dept_energy_stat_hour

```sql
CREATE STREAM ops_monitor.stream_dept_energy_stat_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY dept_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(5m) |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_dept_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_dpes_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  dept_id BIGINT AS %%1,
  energy_type INT AS %%2
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND dept_id = %%1
     AND energy_type = %%2
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 4.5 stream_device_energy_stat_hour_cm

```sql
CREATE STREAM ops_monitor.stream_device_energy_stat_hour_cm
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY device_id, station_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(5m) |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_device_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_dves_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  device_id BIGINT AS %%1,
  station_id BIGINT AS %%2,
  energy_type INT AS %%3,
  monitor_flag BOOL AS FALSE
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND device_id = %%1
     AND station_id = %%2
     AND energy_type = %%3
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 4.6 stream_device_energy_stat_hour_other

```sql
CREATE STREAM ops_monitor.stream_device_energy_stat_hour_other
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY monitor_device_id, station_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(5m) |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_device_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_other_dves_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  device_id BIGINT AS %%1,
  station_id BIGINT AS %%2,
  energy_type INT AS %%3,
  monitor_flag BOOL AS TRUE
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND monitor_device_id = %%1
     AND station_id = %%2
     AND energy_type = %%3
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 4.7 stream_energy_type_energy_stat_hour

```sql
CREATE STREAM ops_monitor.stream_energy_type_energy_stat_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY energy_type, station_id, line_id
STREAM_OPTIONS(
  WATERMARK(5m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(5m) |
  PRE_FILTER(energy_cal_config_flag = 1)
)
INTO ops_monitor.st_energy_type_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_energy_type_dves_', CAST(%%1 AS VARCHAR), '_', CAST(%%2 AS VARCHAR), '_', CAST(%%3 AS VARCHAR)))
TAGS(
  energy_type INT AS %%1,
  station_id BIGINT AS %%2,
  line_id BIGINT AS %%3
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND energy_type = %%1
     AND station_id = %%2
     AND line_id = %%3
     AND energy_cal_config_flag = 1
     AND ts >= _twstart AND ts < _twend;
```

### 4.8 stream_station_energy_stat_hour

```sql
CREATE STREAM ops_monitor.stream_station_energy_stat_hour
INTERVAL(1h) SLIDING(1h)
FROM ops_monitor.st_monitor_energy_diff_hour
PARTITION BY station_id, energy_type
STREAM_OPTIONS(
  WATERMARK(5m) |
  EXPIRED_TIME(1h) |
  MAX_DELAY(5m) |
  PRE_FILTER(energy_cal_config_flag = 1 and station_cal_config_flag = 0 )
)
INTO ops_monitor.st_station_energy_stat_hour
OUTPUT_SUBTABLE(concat('hour_ses_', CAST(%%2 AS VARCHAR), '_', CAST(%%1 AS VARCHAR)))
TAGS(
  station_id BIGINT AS %%1,
  energy_type INT AS %%2
)
AS SELECT
              _twstart AS ts,
              CAST(SUM(energy_diff) AS DECIMAL(16,4)) AS energy_chg_value,
              CAST(null AS DECIMAL(16,4)) AS price
   FROM ops_monitor.st_monitor_energy_diff_hour
   WHERE 1=1
     AND station_id = %%1
     AND energy_type = %%2
     AND energy_cal_config_flag = 1
     AND station_cal_config_flag = 0
     AND ts >= _twstart AND ts < _twend;
```

## 5. 变更清单（就这三处，其余逐字不动）

1. **8 条流全部删除 `FILL_HISTORY_FIRST(...)`**。理由：现场新建时建表与建流同步、库是空的，fhf 从来无历史可算；它只对「库里已有数据时建流」生效（测试环境遗留），本次对 103 万子表存量重建若带着它 = 建流瞬间自造全量补算风暴。运行期重算与 fhf 无关（两轮实验实证），故删除不影响任何运行期行为。
2. **8 条流全部新增 `EXPIRED_TIME(1h)`**（候选项 A；若最终裁决用 `IGNORE_DISORDER` 则同位置替换，其余不动）。目的=挡迁移回灌乱序重算。
3. **`stream_monitor_load_all_stat_min` 对齐 init/215 现行版本**（§3.9 旧实现 → §4.2）：窗口语义 15m 不变，输出 ts 从 `_twstart` 改回 `_twend`、去掉 `event_type(window_close)`，与迁移 RECOMP_LOAD（`_wend` 出数）、页面取数、215 现行口径一致。

## 6. 候选对照（对「常态运行 + 迁移回灌」两个场景）

| 维度 | IGNORE_DISORDER | EXPIRED_TIME(1h) |
|---|---|---|
| 迁移回灌（13 天前乱序） | 挡住 ✅ | 挡住 ✅ |
| 迟到几分钟~1h 的实时数据（站所短断网重连补传） | **丢弃**，窗口统计留缺口，常态无兜底 | 照常重算补齐 ✅ |
| 迟到 >1h 的实时数据 | 丢弃 | 丢弃（`RECALCULATE STREAM … FROM..TO` 可按段补） |
| 同 ts 更新 | 一并忽略（含上游对 diff 行的更新） | 1h 内的照常处理 |
| 参数依赖 | 无（与迁移上界解耦） | 值必须 < 迁移上界余量 2h（1h 成立） |
| 下游 5 条流对上游修正的响应 | 全部忽略（偏小值风险，推断未实测） | 近期修正仍触发重算 |

我方倾向 **EXPIRED_TIME(1h)**：主目标两者等效，分歧只在常态容错。IGNORE 的支持理由：语义最简单、无参数。

## 7. 请对抗的问题

1. **Q1 语义陷阱**：在我们形态下（回灌远旧 + 常态迟到分钟级 + 二级下游消费），两选项有没有 §6 没覆盖的行为差异或坑？
2. **Q2 同 ts 更新的「年龄」判定**：EXPIRED_TIME 文档只明说「顺序写入永不过期」，对「同 ts 更新」未明说——更新行按其 ts 参与过期判定吗？若 diff 子表同时有实时近窗行，历史行同 ts 更新应判过期忽略；该判据请对照源码（`sql.y`/`streamTriggerTask`）复核。
3. **Q3 空子表量级**：无实时点位（215 曾 364/486 站）顺序回灌流仍会算一遍。`IGNORE_NODATA_TRIGGER` 能挡吗（它防的是无数据触发还是无数据分组不建）？不能挡就确认量级可接受。
4. **Q4 部署冲击**：8 条流 × 103 万子表重建，215 历史部署 12~46 分钟且 #35952（v3.3.7~v3.4.3.9）流部署持元数据锁 delays login；161 同机跑 MySQL/Redis（应用跨机依赖）。逐条 vs 一次全建、先上游后下游还是反之、窗口选择，给实操建议。
5. **Q5 与 MAX_DELAY 相互作用**：未关窗按 max_delay 补发时，若触发数据已过期，是整个触发跳过还是只跳过过期分组？
6. **Q6 容错边界**：floorHour(创建−2h) 真实余量可能略小于 2h，EXPIRED_TIME(1h) 是否足够安全？现场站所断网 >1h 后流不补算，常态化缺口兜底入口现在有哪些？
7. **Q7 第三条路**：DELETE_RECALC / IGNORE_NODATA_TRIGGER / 双层流（热流实时 + 冷流批量）等，有没有比二选一更优的方案？
8. **Q8 对齐 load_all 的副作用**：§3.9 旧实现（1m 触发、`_twstart` 出数）→ §4.2（15m 窗、`_twend` 出数）切换后，下游/页面读 `min_load_` 表在切换时刻附近会不会出现窗口错位或双值？需要清空 `st_monitor_load_all_stat_min` 存量再切吗（`_twstart` vs `_twend` 出数的 ts 相位差 15m）？

## 8. 未实测清单（实测/推断纪律）

- EXPIRED_TIME/IGNORE_DISORDER 运行期行为=文档+源码核对，**未在 161 实测**（本次重建即实测，验收=trigger-fire 断崖、写入段回落）。
- 「下游忽略上游迟到修正→偏小值」=文档推断，未实测。
- 部署时长 12~46 分钟=215 历史值，161 未实测。
- 161 的 load_all 旧实现已运行 51 天（11-04 建），`min_load_` 表内 ts 相位以旧实现为准积累——Q8 切换错位风险未评估。

## 9. MongoDB 源：cmMonitorDataLog 全字段清单（215:27017 ops 库，抽样 50 文档实测）

集合规模：**1,688,979,600 文档**、avgObjSize 986B、storageSize 176.4GB、索引合计 63.6GB（`_id` + `{stationId:1, collectionTime:1, _id:1}`，仅此一个复合索引）。33 个字段（含 _class/_id）：

| 字段 | BSON 类型 | 样例 | 进 TD |
|---|---|---|---|
| _class | str | com.galileo...CmMonitorDataLog | 否 |
| _id | Int64 | 3768659530164994447 | 否 |
| ancestors | str | 0 | 否 |
| collectionTime | datetime | 2026-12-12 00:55:00 | → ts |
| createBy | Int64 | 0 | 否 |
| createTime | datetime | 2026-12-12 00:55:00.599 | 否 |
| currentValue | **str** | "56.81" | → current_value（str→DECIMAL） |
| dataSource | int | 2000 | 否 |
| dataStatus | int | 1000 | 否 |
| dataType | int | 2000 | 否 |
| deptAncestors | str | 0,1451...,2083... | → dept_ancestors（TAG） |
| deptId | Int64 | 2083... | → dept_id（TAG） |
| deptName | str | XX工区 | 否 |
| deviceCode | str | b093bcbe-29ad-... | 否 |
| deviceId | Int64 | 2083... | → device_id（TAG） |
| deviceLargeType | str | 9000 | 否 |
| deviceLargeTypeName | str | 在线监测 | 否 |
| deviceName | str | 202主变低压_GIS开关柜 | 否 |
| deviceTypeCode | str | 4083 | → device_type_code（TAG） |
| lineId | Int64 | 2083... | → line_id（TAG） |
| lineName | str | XX线路 | 否 |
| minusValue | **str** | "56.81" | → last_chg（str→DECIMAL） |
| monitorCommonCode | str | 4044C692qqU2V1000150A1 | → monitor_common_code（TAG） |
| monitorDescription | str | ...隔离开关合闸动作时长 | → monitor_description（TAG） |
| monitorDeviceId | Int64 | 2083... | → monitor_device_id（TAG） |
| monitorDeviceTypeCode | str | 4083 | → monitor_device_type_code（TAG） |
| monitorType | int | 9000 | → monitor_type（TAG） |
| monitorTypeCode | str | C692 | → monitor_type_code（TAG） |
| monitorTypeName | str | 隔离开关合闸动作时长 | 否 |
| registerNumber | str | 20641 | → register_number（TAG） |
| stationId | Int64 | 2083... | → station_id（TAG） |
| stationName | str | #1配电所 | 否 |
| unit | str | ms/24h | → unit（TAG；约 20% 文档缺此字段） |

**15 个字段不进 TD**（展示/快照字段）。数值字段在 Mongo 里是字符串，写入时做 str→DECIMAL 转换；解析失败的行跳过并计数。

## 10. TDengine 目标：st_monitor_data_realtime 结构（161 DESCRIBE 实测）

- 数据列（3）：`ts TIMESTAMP`、`current_value DECIMAL(16,4)`、`last_chg DECIMAL(16,4)`
- TAG 列（18）：`monitor_common_code VARCHAR(128)`、`station_id BIGINT`、`remote_type INT`、`device_id BIGINT`、`monitor_device_id BIGINT`、`line_id BIGINT`、`dept_id BIGINT`、`energy_type INT`、`energy_cal_config_flag INT`、`station_cal_config_flag INT`、`device_type_code VARCHAR(32)`、`monitor_device_type_code VARCHAR(32)`、`monitor_type INT`、`monitor_type_code VARCHAR(32)`、`monitor_description VARCHAR(256)`、`dept_ancestors VARCHAR(256)`、`register_number VARCHAR(32)`、`unit VARCHAR(16)`
- 161 上该超表子表数：**993,378**；子表名 = 18 个 TAG 值按序拼接后的 MD5。

## 11. 映射结论与写入阻碍点（实测/既定设计）

- 18 个 TAG 中 **14 个可直接映射 Mongo 字段；4 个（remote_type / energy_type / energy_cal_config_flag / station_cal_config_flag）Mongo 文档中不存在**，必须按点位查 MySQL（cm_device 等档案表）现查——设计纪律是不采信 Mongo 里的维度快照字段（配置漂移会导致 MD5 子表名变化 → 历史进 B 表实时进 A 表的数据分裂）。
- **子表名 = 18 个 TAG 值拼接后的 MD5**，每行需 18 值规范化拼接 + MD5 计算。
- 孤儿点位（Mongo 有数据但 MySQL 档案无对应点位）需跳过并单独计数（运维口径要求）。
- DataX 无跨源 join 能力；无原生断点续传；主线 TDengine writer 插件对 3.4.3.9 + 18 TAG 超表 + DECIMAL(16,4) + 多子表批量写的兼容性与性能**未验证**。
- 换任何写入方，写入触发流重算的问题仍在——与本材料 §2/§4 的流改造正交，必须配合执行。

## 12. DataX 可行性评估请求（Q9~Q13）

- **Q9 可行性打分**：基于 §9~§11 的缺口（4 个 TAG 需 MySQL join + 每行 MD5 子表名 + 孤儿过滤 + 18 TAG 超表写入 + str→DECIMAL），请给「纯 DataX（mongodbreader + GroovyTransformer + TDengine writer）」方案 0~10 分并列出扣分项。
- **Q10 架构形态**：若做，最合理形态排序——a) 纯 DataX（groovy transformer 内嵌 MySQL 点位映射缓存 + MD5）；b) DataX 只做 Mongo→中间存储，再由脚本写 TD；c) 放弃 DataX，自研轻量 runner（pymongo + taospy stmt2）；d) 其他。给排序与理由。
- **Q11 吞吐预估**：现 Java 链实测 ~8000 行/s（TD 本机）/ ~4500 行/s（TD 跨机），进程内转换仅占 4%（每批 1 万行 58ms）——瓶颈全在等待。DataX 通道模型写 TD 的吞吐上限预估？多通道并行对 taosd vnode 写入/流触发的压力？
- **Q12 断点续传**：按 stationId×时间窗切任务 + 外部记账表，vs 改造插件内置 checkpoint——工程量与可靠性哪个优？
- **Q13 工程量与性价比**：Q10 选定形态的人日估算、升级/驱动兼容的维护成本，对「一次性历史迁移」这个场景的最终建议（做/不做/什么条件下做）。
