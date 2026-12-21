<!-- 拆分说明开始（这一段是拆分时加的，不属于原文） -->

# 原文拆分 · 第 3 份 / 共 3 份

- 原始文件：`2026-12-21-stream-problem-v2-1636.md`，实际共 1771 行，sha256 前 16 位是 `a2f38928e9de07e1`。
- 本份是原文**第 671 ~ 1771 行**，共 **1101 行**。
- 每行开头的「NNNN | 」是原文行号，竖线后面一个空格之后就是原文。原文逐字没有改动，空行也保留。原文第 n 行，就是本份里以「n | 」开头的那一行。
- 本份原文部分（去掉行号前缀以后）的 sha256 前 16 位是 `b6b8bc61de5a336f`。
- **更正一处我们自己的错**：原文第 3 行写的是「全文共 1772 行」，多数了一行，文末换行符后面没有内容，实际是 **1771 行**。这是生成原文时算错的；原文没有为此改动，请以 1771 行为准。
- 本份最后一行（原文第 1771 行）是空行。最后一行有内容的行是原文第 1770 行：

```text
| stream_station_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 |
```

收全要求：三份都收到，并且每一份的行数、起止行号、最后一行都和下表对上以后，再开始回答第 8 节的问题；缺份或对不上，请报告是哪一份、差在哪。

| 份 | 原文行号 | 行数 | 最后一行有内容的行（行号：内容开头） |
|---|---|---|---|
| 1 | 第 1 ~ 661 行 | 661 | 第 660 行：- 没有直接证据说明涨出来的内存具体是哪一块持有的，TDengine 没有按组件拆开的内存指标。间接证据是：内存只在流任务被撤掉时回落，不回灌不涨，一回灌就涨。 |
| 2 | 第 662 ~ 670 行 | 9 | 第 669 行：6. 针对「流在跑，同时要回灌大量历史数据」这种场景，你建议的做法和参数（读线程数、`streamBufferSize`、`cachemodel`、WAL 相关… |
| 3 | 第 671 ~ 1771 行 | 1101 | 第 1770 行：| stream_station_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 | |

<!-- 原文开始：第 671 ~ 1771 行 -->

0671 | ## 9. 现查结果（两条只读 SQL，查询时间 2026-12-21 16:36:20）
0672 | 
0673 | ### 9.1 `information_schema.ins_streams`（10 行）
0674 | 
0675 | ```sql
0676 | SELECT
0677 |     stream_name,
0678 |     status,
0679 |     realtime_lag_ms,
0680 |     input_rows_per_sec_1m,
0681 |     output_rows_per_sec_1m,
0682 |     runner_result_latency_avg_1m_ms,
0683 |     history_progress_pct,
0684 |     message
0685 | FROM information_schema.ins_streams;
0686 | ```
0687 | 
0688 | | stream_name | status | realtime_lag_ms | input_rows_per_sec_1m | output_rows_per_sec_1m | runner_result_latency_avg_1m_ms | history_progress_pct | message |
0689 | |---|---|---|---|---|---|---|---|
0690 | | stream_monitor_stat_day | Stopped | NULL | NULL | NULL | NULL | NULL |  |
0691 | | stream_monitor_stat_hour | Stopped | NULL | NULL | NULL | NULL | NULL |  |
0692 | | stream_device_energy_stat_hour_other | Running | 14548 | 0 | 7.133333333333334 | 106773.4190186916 | 100 | Running start from: 2026-12-17 15:25:20.984 |
0693 | | stream_dept_energy_stat_hour | Running | 14804 | 0 | 0 | NULL | 100 | Running start from: 2026-12-17 15:25:19.774 |
0694 | | stream_monitor_load_all_stat_min | Running | 38786 | 0 | 126.16666666666667 | 128249.4847651255 | 100 | Running start from: 2026-12-20 14:12:43.995 |
0695 | | stream_device_energy_stat_hour_cm | Running | 9210 | 0 | 16.966666666666665 | 101071.14098231828 | 100 | Running start from: 2026-12-19 08:46:43.076 |
0696 | | stream_station_energy_stat_hour | Running | 9662 | 0 | 0 | NULL | 100 | Running start from: 2026-12-17 15:25:20.380 |
0697 | | stream_monitor_load_stat_96point | Running | 15112 | 0 | 0 | NULL | 100 | Running start from: 2026-12-17 15:25:17.960 |
0698 | | stream_energy_type_energy_stat_hour | Running | 11058 | 0 | 7.233333333333333 | 105664.63803211009 | 100 | Running start from: 2026-12-17 15:25:19.169 |
0699 | | stream_monitor_energy_diff_hour | Running | 11193 | 0 | 0 | NULL | 100 | Running start from: 2026-12-20 14:12:44.600 |
0700 | 
0701 | ### 9.2 `information_schema.ins_stream_tasks`（962 行）
0702 | 
0703 | ```sql
0704 | SELECT
0705 |     stream_name,
0706 |     task_id,
0707 |     type,
0708 |     node_type,
0709 |     node_id,
0710 |     status,
0711 |     start_time,
0712 |     last_update,
0713 |     input_rows_per_sec_1m,
0714 |     output_rows_per_sec_1m,
0715 |     runner_result_latency_avg_1m_ms,
0716 |     message
0717 | FROM information_schema.ins_stream_tasks;
0718 | ```
0719 | 
0720 | 这张表一共 17 列，查询取了 12 列。没取的 5 列是 `stream_id`、`serious_id`、`deploy_id`、`task_idx`、`extra_info`，后三列的分组统计在附录里。
0721 | 
0722 | 每行 12 列，用 ` | ` 分隔，顺序同上面的 SELECT。`last_update` 共 4 个不同取值，范围 2026-12-21 16:36:18.469 ~ 2026-12-21 16:36:20.890。
0723 | 
0724 | ```
0725 | stream_name | task_id | type | node_type | node_id | status | start_time | last_update | input_rows_per_sec_1m | output_rows_per_sec_1m | runner_result_latency_avg_1m_ms | message
0726 | stream_device_energy_stat_hour_other | 186a2 | Reader | vnode | 3 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0727 | stream_device_energy_stat_hour_other | 186a3 | Reader | vnode | 4 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0728 | stream_device_energy_stat_hour_other | 186a4 | Reader | vnode | 5 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0729 | stream_device_energy_stat_hour_other | 186a5 | Reader | vnode | 6 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0730 | stream_device_energy_stat_hour_other | 186a6 | Reader | vnode | 7 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0731 | stream_device_energy_stat_hour_other | 186a7 | Reader | vnode | 8 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0732 | stream_device_energy_stat_hour_other | 186a8 | Reader | vnode | 9 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0733 | stream_device_energy_stat_hour_other | 186a9 | Reader | vnode | 10 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0734 | stream_device_energy_stat_hour_other | 186aa | Reader | vnode | 11 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0735 | stream_device_energy_stat_hour_other | 186ab | Reader | vnode | 12 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0736 | stream_device_energy_stat_hour_other | 186ac | Reader | vnode | 13 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0737 | stream_device_energy_stat_hour_other | 186ad | Reader | vnode | 14 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0738 | stream_device_energy_stat_hour_other | 186ae | Reader | vnode | 15 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0739 | stream_device_energy_stat_hour_other | 186af | Reader | vnode | 16 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0740 | stream_device_energy_stat_hour_other | 186b0 | Reader | vnode | 17 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0741 | stream_device_energy_stat_hour_other | 186b1 | Reader | vnode | 18 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0742 | stream_device_energy_stat_hour_other | 186b2 | Reader | vnode | 19 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0743 | stream_device_energy_stat_hour_other | 186b3 | Reader | vnode | 20 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0744 | stream_device_energy_stat_hour_other | 186b4 | Reader | vnode | 21 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0745 | stream_device_energy_stat_hour_other | 186b5 | Reader | vnode | 22 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0746 | stream_device_energy_stat_hour_other | 186b6 | Reader | vnode | 23 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0747 | stream_device_energy_stat_hour_other | 186b7 | Reader | vnode | 24 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0748 | stream_device_energy_stat_hour_other | 186b8 | Reader | vnode | 25 | Running | 2026-12-17 15:25:45.185 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0749 | stream_device_energy_stat_hour_other | 186b9 | Reader | vnode | 26 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0750 | stream_device_energy_stat_hour_other | 186ba | Reader | vnode | 27 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0751 | stream_device_energy_stat_hour_other | 186bb | Reader | vnode | 28 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0752 | stream_device_energy_stat_hour_other | 186bc | Reader | vnode | 29 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0753 | stream_device_energy_stat_hour_other | 186bd | Reader | vnode | 30 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0754 | stream_device_energy_stat_hour_other | 186be | Reader | vnode | 31 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0755 | stream_device_energy_stat_hour_other | 186bf | Reader | vnode | 32 | Running | 2026-12-17 15:25:48.210 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
0756 | stream_device_energy_stat_hour_other | 186c0 | Reader | vnode | 3 | Running | 2026-12-17 15:43:08.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0757 | stream_device_energy_stat_hour_other | 186c1 | Reader | vnode | 4 | Running | 2026-12-17 15:43:05.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0758 | stream_device_energy_stat_hour_other | 186c2 | Reader | vnode | 5 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0759 | stream_device_energy_stat_hour_other | 186c3 | Reader | vnode | 6 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0760 | stream_device_energy_stat_hour_other | 186c4 | Reader | vnode | 7 | Running | 2026-12-17 15:42:56.710 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0761 | stream_device_energy_stat_hour_other | 186c5 | Reader | vnode | 8 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0762 | stream_device_energy_stat_hour_other | 186c6 | Reader | vnode | 9 | Running | 2026-12-17 15:42:35.534 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0763 | stream_device_energy_stat_hour_other | 186c7 | Reader | vnode | 10 | Running | 2026-12-17 15:42:32.511 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0764 | stream_device_energy_stat_hour_other | 186c8 | Reader | vnode | 11 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0765 | stream_device_energy_stat_hour_other | 186c9 | Reader | vnode | 12 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0766 | stream_device_energy_stat_hour_other | 186ca | Reader | vnode | 13 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0767 | stream_device_energy_stat_hour_other | 186cb | Reader | vnode | 14 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0768 | stream_device_energy_stat_hour_other | 186cc | Reader | vnode | 15 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0769 | stream_device_energy_stat_hour_other | 186cd | Reader | vnode | 16 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0770 | stream_device_energy_stat_hour_other | 186ce | Reader | vnode | 17 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0771 | stream_device_energy_stat_hour_other | 186cf | Reader | vnode | 18 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0772 | stream_device_energy_stat_hour_other | 186d0 | Reader | vnode | 19 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0773 | stream_device_energy_stat_hour_other | 186d1 | Reader | vnode | 20 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0774 | stream_device_energy_stat_hour_other | 186d2 | Reader | vnode | 21 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0775 | stream_device_energy_stat_hour_other | 186d3 | Reader | vnode | 22 | Running | 2026-12-17 15:42:08.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0776 | stream_device_energy_stat_hour_other | 186d4 | Reader | vnode | 23 | Running | 2026-12-17 15:42:05.285 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0777 | stream_device_energy_stat_hour_other | 186d5 | Reader | vnode | 24 | Running | 2026-12-17 15:41:50.160 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0778 | stream_device_energy_stat_hour_other | 186d6 | Reader | vnode | 25 | Running | 2026-12-17 15:41:47.134 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0779 | stream_device_energy_stat_hour_other | 186d7 | Reader | vnode | 26 | Running | 2026-12-17 15:41:38.060 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0780 | stream_device_energy_stat_hour_other | 186d8 | Reader | vnode | 27 | Running | 2026-12-17 15:41:32.010 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0781 | stream_device_energy_stat_hour_other | 186d9 | Reader | vnode | 28 | Running | 2026-12-17 15:41:22.934 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0782 | stream_device_energy_stat_hour_other | 186da | Reader | vnode | 29 | Running | 2026-12-17 15:41:07.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0783 | stream_device_energy_stat_hour_other | 186db | Reader | vnode | 30 | Running | 2026-12-17 15:41:01.760 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0784 | stream_device_energy_stat_hour_other | 186dc | Reader | vnode | 31 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0785 | stream_device_energy_stat_hour_other | 186dd | Reader | vnode | 32 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0786 | stream_device_energy_stat_hour_other | 186a1 | Trigger | snode | 1 | Running | 2026-12-17 15:25:20.984 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0787 | stream_device_energy_stat_hour_other | 186de | Runner | snode | 1 | Running | 2026-12-17 15:43:45.104 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0788 | stream_device_energy_stat_hour_other | 186df | Runner | snode | 1 | Running | 2026-12-17 15:43:26.955 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0789 | stream_device_energy_stat_hour_other | 186e0 | Runner | snode | 1 | Running | 2026-12-17 15:43:23.931 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0790 | stream_device_energy_stat_hour_other | 186e1 | Runner | snode | 1 | Running | 2026-12-17 15:43:23.931 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0791 | stream_device_energy_stat_hour_other | 186e2 | Runner | snode | 1 | Running | 2026-12-17 15:43:20.905 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0792 | stream_device_energy_stat_hour_other | 186e3 | Runner | snode | 1 | Running | 2026-12-17 15:43:17.885 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0793 | stream_device_energy_stat_hour_other | 186e4 | Runner | snode | 1 | Running | 2026-12-17 15:43:11.834 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0794 | stream_device_energy_stat_hour_other | 186e5 | Runner | snode | 1 | Running | 2026-12-17 15:43:08.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0795 | stream_device_energy_stat_hour_other | 186e6 | Runner | snode | 1 | Running | 2026-12-17 15:43:08.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0796 | stream_device_energy_stat_hour_other | 186e7 | Runner | snode | 1 | Running | 2026-12-17 15:43:02.760 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0797 | stream_device_energy_stat_hour_other | 186e8 | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0798 | stream_device_energy_stat_hour_other | 186e9 | Runner | snode | 1 | Running | 2026-12-17 15:42:56.710 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0799 | stream_device_energy_stat_hour_other | 186ea | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0800 | stream_device_energy_stat_hour_other | 186eb | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0801 | stream_device_energy_stat_hour_other | 186ec | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0802 | stream_device_energy_stat_hour_other | 186ed | Runner | snode | 1 | Running | 2026-12-17 15:42:41.585 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0803 | stream_device_energy_stat_hour_other | 186ee | Runner | snode | 1 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0804 | stream_device_energy_stat_hour_other | 186ef | Runner | snode | 1 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0805 | stream_device_energy_stat_hour_other | 186f0 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0806 | stream_device_energy_stat_hour_other | 186f1 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0807 | stream_device_energy_stat_hour_other | 186f2 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0808 | stream_device_energy_stat_hour_other | 186f3 | Runner | snode | 1 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0809 | stream_device_energy_stat_hour_other | 186f4 | Runner | snode | 1 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0810 | stream_device_energy_stat_hour_other | 186f5 | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0811 | stream_device_energy_stat_hour_other | 186f6 | Runner | snode | 1 | Running | 2026-12-17 15:42:08.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0812 | stream_device_energy_stat_hour_other | 186f7 | Runner | snode | 1 | Running | 2026-12-17 15:41:59.235 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0813 | stream_device_energy_stat_hour_other | 186f8 | Runner | snode | 1 | Running | 2026-12-17 15:41:50.160 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0814 | stream_device_energy_stat_hour_other | 186f9 | Runner | snode | 1 | Running | 2026-12-17 15:41:44.110 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0815 | stream_device_energy_stat_hour_other | 186fa | Runner | snode | 1 | Running | 2026-12-17 15:41:04.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0816 | stream_device_energy_stat_hour_other | 186fb | Runner | snode | 1 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0817 | stream_device_energy_stat_hour_other | 186fc | Runner | snode | 1 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
0818 | stream_device_energy_stat_hour_other | 186fd | Runner | snode | 1 | Running | 2026-12-17 15:43:05.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0819 | stream_device_energy_stat_hour_other | 186fe | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0820 | stream_device_energy_stat_hour_other | 186ff | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0821 | stream_device_energy_stat_hour_other | 18700 | Runner | snode | 1 | Running | 2026-12-17 15:42:56.710 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0822 | stream_device_energy_stat_hour_other | 18701 | Runner | snode | 1 | Running | 2026-12-17 15:42:53.684 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0823 | stream_device_energy_stat_hour_other | 18702 | Runner | snode | 1 | Running | 2026-12-17 15:42:35.534 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0824 | stream_device_energy_stat_hour_other | 18703 | Runner | snode | 1 | Running | 2026-12-17 15:42:32.511 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0825 | stream_device_energy_stat_hour_other | 18704 | Runner | snode | 1 | Running | 2026-12-17 15:42:29.484 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0826 | stream_device_energy_stat_hour_other | 18705 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0827 | stream_device_energy_stat_hour_other | 18706 | Runner | snode | 1 | Running | 2026-12-17 15:42:26.460 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0828 | stream_device_energy_stat_hour_other | 18707 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0829 | stream_device_energy_stat_hour_other | 18708 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0830 | stream_device_energy_stat_hour_other | 18709 | Runner | snode | 1 | Running | 2026-12-17 15:42:20.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0831 | stream_device_energy_stat_hour_other | 1870a | Runner | snode | 1 | Running | 2026-12-17 15:42:14.360 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0832 | stream_device_energy_stat_hour_other | 1870b | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0833 | stream_device_energy_stat_hour_other | 1870c | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0834 | stream_device_energy_stat_hour_other | 1870d | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0835 | stream_device_energy_stat_hour_other | 1870e | Runner | snode | 1 | Running | 2026-12-17 15:42:11.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0836 | stream_device_energy_stat_hour_other | 1870f | Runner | snode | 1 | Running | 2026-12-17 15:42:08.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0837 | stream_device_energy_stat_hour_other | 18710 | Runner | snode | 1 | Running | 2026-12-17 15:42:05.285 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0838 | stream_device_energy_stat_hour_other | 18711 | Runner | snode | 1 | Running | 2026-12-17 15:41:50.160 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0839 | stream_device_energy_stat_hour_other | 18712 | Runner | snode | 1 | Running | 2026-12-17 15:41:47.134 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0840 | stream_device_energy_stat_hour_other | 18713 | Runner | snode | 1 | Running | 2026-12-17 15:41:38.060 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0841 | stream_device_energy_stat_hour_other | 18714 | Runner | snode | 1 | Running | 2026-12-17 15:41:32.010 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0842 | stream_device_energy_stat_hour_other | 18715 | Runner | snode | 1 | Running | 2026-12-17 15:41:22.934 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0843 | stream_device_energy_stat_hour_other | 18716 | Runner | snode | 1 | Running | 2026-12-17 15:41:07.810 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0844 | stream_device_energy_stat_hour_other | 18717 | Runner | snode | 1 | Running | 2026-12-17 15:41:01.760 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0845 | stream_device_energy_stat_hour_other | 18718 | Runner | snode | 1 | Running | 2026-12-17 15:40:46.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0846 | stream_device_energy_stat_hour_other | 18719 | Runner | snode | 1 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0847 | stream_device_energy_stat_hour_other | 1871a | Runner | snode | 1 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0848 | stream_device_energy_stat_hour_other | 1871b | Runner | snode | 1 | Running | 2026-12-17 15:40:10.335 | 2026-12-21 16:36:18.469 | NULL | 0.16666666666666666 | 103246.5047 | 
0849 | stream_device_energy_stat_hour_other | 1871c | Runner | snode | 1 | Running | 2026-12-17 15:44:54.685 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0850 | stream_device_energy_stat_hour_other | 1871d | Runner | snode | 1 | Running | 2026-12-17 15:44:51.660 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0851 | stream_device_energy_stat_hour_other | 1871e | Runner | snode | 1 | Running | 2026-12-17 15:44:51.660 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0852 | stream_device_energy_stat_hour_other | 1871f | Runner | snode | 1 | Running | 2026-12-17 15:44:48.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0853 | stream_device_energy_stat_hour_other | 18720 | Runner | snode | 1 | Running | 2026-12-17 15:44:48.635 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0854 | stream_device_energy_stat_hour_other | 18721 | Runner | snode | 1 | Running | 2026-12-17 15:44:42.585 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0855 | stream_device_energy_stat_hour_other | 18722 | Runner | snode | 1 | Running | 2026-12-17 15:44:39.560 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0856 | stream_device_energy_stat_hour_other | 18723 | Runner | snode | 1 | Running | 2026-12-17 15:44:24.434 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0857 | stream_device_energy_stat_hour_other | 18724 | Runner | snode | 1 | Running | 2026-12-17 15:44:21.410 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0858 | stream_device_energy_stat_hour_other | 18725 | Runner | snode | 1 | Running | 2026-12-17 15:44:18.384 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0859 | stream_device_energy_stat_hour_other | 18726 | Runner | snode | 1 | Running | 2026-12-17 15:44:18.384 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0860 | stream_device_energy_stat_hour_other | 18727 | Runner | snode | 1 | Running | 2026-12-17 15:44:12.334 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0861 | stream_device_energy_stat_hour_other | 18728 | Runner | snode | 1 | Running | 2026-12-17 15:44:12.334 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0862 | stream_device_energy_stat_hour_other | 18729 | Runner | snode | 1 | Running | 2026-12-17 15:44:09.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0863 | stream_device_energy_stat_hour_other | 1872a | Runner | snode | 1 | Running | 2026-12-17 15:44:09.310 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0864 | stream_device_energy_stat_hour_other | 1872b | Runner | snode | 1 | Running | 2026-12-17 15:44:03.260 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0865 | stream_device_energy_stat_hour_other | 1872c | Runner | snode | 1 | Running | 2026-12-17 15:44:00.230 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0866 | stream_device_energy_stat_hour_other | 1872d | Runner | snode | 1 | Running | 2026-12-17 15:44:00.230 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0867 | stream_device_energy_stat_hour_other | 1872e | Runner | snode | 1 | Running | 2026-12-17 15:44:00.230 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0868 | stream_device_energy_stat_hour_other | 1872f | Runner | snode | 1 | Running | 2026-12-17 15:43:57.205 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0869 | stream_device_energy_stat_hour_other | 18730 | Runner | snode | 1 | Running | 2026-12-17 15:43:57.205 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0870 | stream_device_energy_stat_hour_other | 18731 | Runner | snode | 1 | Running | 2026-12-17 15:43:54.180 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0871 | stream_device_energy_stat_hour_other | 18732 | Runner | snode | 1 | Running | 2026-12-17 15:43:54.180 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0872 | stream_device_energy_stat_hour_other | 18733 | Runner | snode | 1 | Running | 2026-12-17 15:43:54.180 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0873 | stream_device_energy_stat_hour_other | 18734 | Runner | snode | 1 | Running | 2026-12-17 15:43:48.130 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0874 | stream_device_energy_stat_hour_other | 18735 | Runner | snode | 1 | Running | 2026-12-17 15:43:45.104 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0875 | stream_device_energy_stat_hour_other | 18736 | Runner | snode | 1 | Running | 2026-12-17 15:43:36.033 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0876 | stream_device_energy_stat_hour_other | 18737 | Runner | snode | 1 | Running | 2026-12-17 15:43:29.980 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0877 | stream_device_energy_stat_hour_other | 18738 | Runner | snode | 1 | Running | 2026-12-17 15:43:05.785 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0878 | stream_device_energy_stat_hour_other | 18739 | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
0879 | stream_device_energy_stat_hour_other | 1873a | Runner | snode | 1 | Running | 2026-12-17 15:42:59.734 | 2026-12-21 16:36:18.469 | NULL | 6.966666666666667 | 106857.79495933015 | 
0880 | stream_dept_energy_stat_hour | 1873c | Reader | vnode | 3 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0881 | stream_dept_energy_stat_hour | 1873d | Reader | vnode | 4 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0882 | stream_dept_energy_stat_hour | 1873e | Reader | vnode | 5 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0883 | stream_dept_energy_stat_hour | 1873f | Reader | vnode | 6 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0884 | stream_dept_energy_stat_hour | 18740 | Reader | vnode | 7 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0885 | stream_dept_energy_stat_hour | 18741 | Reader | vnode | 8 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0886 | stream_dept_energy_stat_hour | 18742 | Reader | vnode | 9 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0887 | stream_dept_energy_stat_hour | 18743 | Reader | vnode | 10 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0888 | stream_dept_energy_stat_hour | 18744 | Reader | vnode | 11 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0889 | stream_dept_energy_stat_hour | 18745 | Reader | vnode | 12 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0890 | stream_dept_energy_stat_hour | 18746 | Reader | vnode | 13 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0891 | stream_dept_energy_stat_hour | 18747 | Reader | vnode | 14 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0892 | stream_dept_energy_stat_hour | 18748 | Reader | vnode | 15 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0893 | stream_dept_energy_stat_hour | 18749 | Reader | vnode | 16 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0894 | stream_dept_energy_stat_hour | 1874a | Reader | vnode | 17 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0895 | stream_dept_energy_stat_hour | 1874b | Reader | vnode | 18 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0896 | stream_dept_energy_stat_hour | 1874c | Reader | vnode | 19 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0897 | stream_dept_energy_stat_hour | 1874d | Reader | vnode | 20 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0898 | stream_dept_energy_stat_hour | 1874e | Reader | vnode | 21 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0.06666666666666667 | NULL | NULL | 
0899 | stream_dept_energy_stat_hour | 1874f | Reader | vnode | 22 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0900 | stream_dept_energy_stat_hour | 18750 | Reader | vnode | 23 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0901 | stream_dept_energy_stat_hour | 18751 | Reader | vnode | 24 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0902 | stream_dept_energy_stat_hour | 18752 | Reader | vnode | 25 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0903 | stream_dept_energy_stat_hour | 18753 | Reader | vnode | 26 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0904 | stream_dept_energy_stat_hour | 18754 | Reader | vnode | 27 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 1.5833333333333333 | NULL | NULL | 
0905 | stream_dept_energy_stat_hour | 18755 | Reader | vnode | 28 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0906 | stream_dept_energy_stat_hour | 18756 | Reader | vnode | 29 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0907 | stream_dept_energy_stat_hour | 18757 | Reader | vnode | 30 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 2.45 | NULL | NULL | 
0908 | stream_dept_energy_stat_hour | 18758 | Reader | vnode | 31 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0909 | stream_dept_energy_stat_hour | 18759 | Reader | vnode | 32 | Running | 2026-12-17 15:25:43.975 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
0910 | stream_dept_energy_stat_hour | 1875a | Reader | vnode | 3 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0911 | stream_dept_energy_stat_hour | 1875b | Reader | vnode | 4 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0912 | stream_dept_energy_stat_hour | 1875c | Reader | vnode | 5 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0913 | stream_dept_energy_stat_hour | 1875d | Reader | vnode | 6 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0914 | stream_dept_energy_stat_hour | 1875e | Reader | vnode | 7 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0915 | stream_dept_energy_stat_hour | 1875f | Reader | vnode | 8 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0916 | stream_dept_energy_stat_hour | 18760 | Reader | vnode | 9 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0917 | stream_dept_energy_stat_hour | 18761 | Reader | vnode | 10 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0918 | stream_dept_energy_stat_hour | 18762 | Reader | vnode | 11 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0919 | stream_dept_energy_stat_hour | 18763 | Reader | vnode | 12 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0920 | stream_dept_energy_stat_hour | 18764 | Reader | vnode | 13 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0921 | stream_dept_energy_stat_hour | 18765 | Reader | vnode | 14 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0922 | stream_dept_energy_stat_hour | 18766 | Reader | vnode | 15 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0923 | stream_dept_energy_stat_hour | 18767 | Reader | vnode | 16 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0924 | stream_dept_energy_stat_hour | 18768 | Reader | vnode | 17 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0925 | stream_dept_energy_stat_hour | 18769 | Reader | vnode | 18 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0926 | stream_dept_energy_stat_hour | 1876a | Reader | vnode | 19 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0927 | stream_dept_energy_stat_hour | 1876b | Reader | vnode | 20 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0928 | stream_dept_energy_stat_hour | 1876c | Reader | vnode | 21 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0929 | stream_dept_energy_stat_hour | 1876d | Reader | vnode | 22 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0930 | stream_dept_energy_stat_hour | 1876e | Reader | vnode | 23 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0931 | stream_dept_energy_stat_hour | 1876f | Reader | vnode | 24 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0932 | stream_dept_energy_stat_hour | 18770 | Reader | vnode | 25 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0933 | stream_dept_energy_stat_hour | 18771 | Reader | vnode | 26 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0934 | stream_dept_energy_stat_hour | 18772 | Reader | vnode | 27 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0935 | stream_dept_energy_stat_hour | 18773 | Reader | vnode | 28 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0936 | stream_dept_energy_stat_hour | 18774 | Reader | vnode | 29 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0937 | stream_dept_energy_stat_hour | 18775 | Reader | vnode | 30 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0938 | stream_dept_energy_stat_hour | 18776 | Reader | vnode | 31 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0939 | stream_dept_energy_stat_hour | 18777 | Reader | vnode | 32 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0940 | stream_dept_energy_stat_hour | 1873b | Trigger | snode | 1 | Running | 2026-12-17 15:25:19.774 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0941 | stream_dept_energy_stat_hour | 18778 | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0942 | stream_dept_energy_stat_hour | 18779 | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0943 | stream_dept_energy_stat_hour | 1877a | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0944 | stream_dept_energy_stat_hour | 1877b | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0945 | stream_dept_energy_stat_hour | 1877c | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0946 | stream_dept_energy_stat_hour | 1877d | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0947 | stream_dept_energy_stat_hour | 1877e | Runner | snode | 1 | Running | 2026-12-17 15:26:41.450 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0948 | stream_dept_energy_stat_hour | 1877f | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0949 | stream_dept_energy_stat_hour | 18780 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0950 | stream_dept_energy_stat_hour | 18781 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0951 | stream_dept_energy_stat_hour | 18782 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0952 | stream_dept_energy_stat_hour | 18783 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0953 | stream_dept_energy_stat_hour | 18784 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0954 | stream_dept_energy_stat_hour | 18785 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0955 | stream_dept_energy_stat_hour | 18786 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0956 | stream_dept_energy_stat_hour | 18787 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0957 | stream_dept_energy_stat_hour | 18788 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0958 | stream_dept_energy_stat_hour | 18789 | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0959 | stream_dept_energy_stat_hour | 1878a | Runner | snode | 1 | Running | 2026-12-17 15:26:35.401 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0960 | stream_dept_energy_stat_hour | 1878b | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0961 | stream_dept_energy_stat_hour | 1878c | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0962 | stream_dept_energy_stat_hour | 1878d | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0963 | stream_dept_energy_stat_hour | 1878e | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0964 | stream_dept_energy_stat_hour | 1878f | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0965 | stream_dept_energy_stat_hour | 18790 | Runner | snode | 1 | Running | 2026-12-17 15:26:29.351 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0966 | stream_dept_energy_stat_hour | 18791 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0967 | stream_dept_energy_stat_hour | 18792 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0968 | stream_dept_energy_stat_hour | 18793 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0969 | stream_dept_energy_stat_hour | 18794 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0970 | stream_dept_energy_stat_hour | 18795 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0971 | stream_dept_energy_stat_hour | 18796 | Runner | snode | 1 | Running | 2026-12-17 15:26:26.325 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
0972 | stream_dept_energy_stat_hour | 18797 | Runner | snode | 1 | Running | 2026-12-17 16:04:39.306 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0973 | stream_dept_energy_stat_hour | 18798 | Runner | snode | 1 | Running | 2026-12-17 16:04:39.306 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0974 | stream_dept_energy_stat_hour | 18799 | Runner | snode | 1 | Running | 2026-12-17 16:04:18.130 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0975 | stream_dept_energy_stat_hour | 1879a | Runner | snode | 1 | Running | 2026-12-17 16:04:15.105 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0976 | stream_dept_energy_stat_hour | 1879b | Runner | snode | 1 | Running | 2026-12-17 16:04:09.055 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0977 | stream_dept_energy_stat_hour | 1879c | Runner | snode | 1 | Running | 2026-12-17 16:04:03.005 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0978 | stream_dept_energy_stat_hour | 1879d | Runner | snode | 1 | Running | 2026-12-17 16:03:50.905 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0979 | stream_dept_energy_stat_hour | 1879e | Runner | snode | 1 | Running | 2026-12-17 16:03:47.880 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0980 | stream_dept_energy_stat_hour | 1879f | Runner | snode | 1 | Running | 2026-12-17 16:03:44.855 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0981 | stream_dept_energy_stat_hour | 187a0 | Runner | snode | 1 | Running | 2026-12-17 16:03:41.830 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0982 | stream_dept_energy_stat_hour | 187a1 | Runner | snode | 1 | Running | 2026-12-17 16:03:20.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0983 | stream_dept_energy_stat_hour | 187a2 | Runner | snode | 1 | Running | 2026-12-17 16:03:17.630 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0984 | stream_dept_energy_stat_hour | 187a3 | Runner | snode | 1 | Running | 2026-12-17 16:03:05.531 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0985 | stream_dept_energy_stat_hour | 187a4 | Runner | snode | 1 | Running | 2026-12-17 16:03:02.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0986 | stream_dept_energy_stat_hour | 187a5 | Runner | snode | 1 | Running | 2026-12-17 16:02:59.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0987 | stream_dept_energy_stat_hour | 187a6 | Runner | snode | 1 | Running | 2026-12-17 16:02:59.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0988 | stream_dept_energy_stat_hour | 187a7 | Runner | snode | 1 | Running | 2026-12-17 16:02:35.280 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0989 | stream_dept_energy_stat_hour | 187a8 | Runner | snode | 1 | Running | 2026-12-17 16:02:29.230 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0990 | stream_dept_energy_stat_hour | 187a9 | Runner | snode | 1 | Running | 2026-12-17 16:02:23.180 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0991 | stream_dept_energy_stat_hour | 187aa | Runner | snode | 1 | Running | 2026-12-17 16:02:14.105 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0992 | stream_dept_energy_stat_hour | 187ab | Runner | snode | 1 | Running | 2026-12-17 16:02:08.055 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0993 | stream_dept_energy_stat_hour | 187ac | Runner | snode | 1 | Running | 2026-12-17 16:02:05.030 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0994 | stream_dept_energy_stat_hour | 187ad | Runner | snode | 1 | Running | 2026-12-17 16:02:02.005 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0995 | stream_dept_energy_stat_hour | 187ae | Runner | snode | 1 | Running | 2026-12-17 16:01:49.906 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0996 | stream_dept_energy_stat_hour | 187af | Runner | snode | 1 | Running | 2026-12-17 16:01:22.680 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0997 | stream_dept_energy_stat_hour | 187b0 | Runner | snode | 1 | Running | 2026-12-17 16:01:10.580 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0998 | stream_dept_energy_stat_hour | 187b1 | Runner | snode | 1 | Running | 2026-12-17 16:00:10.080 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
0999 | stream_dept_energy_stat_hour | 187b2 | Runner | snode | 1 | Running | 2026-12-17 16:00:04.030 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1000 | stream_dept_energy_stat_hour | 187b3 | Runner | snode | 1 | Running | 2026-12-17 15:59:45.880 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1001 | stream_dept_energy_stat_hour | 187b4 | Runner | snode | 1 | Running | 2026-12-17 15:59:30.756 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1002 | stream_dept_energy_stat_hour | 187b5 | Runner | snode | 1 | Running | 2026-12-17 15:59:30.756 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
1003 | stream_dept_energy_stat_hour | 187b6 | Runner | snode | 1 | Running | 2026-12-19 03:48:33.016 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1004 | stream_dept_energy_stat_hour | 187b7 | Runner | snode | 1 | Running | 2026-12-19 03:48:33.016 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1005 | stream_dept_energy_stat_hour | 187b8 | Runner | snode | 1 | Running | 2026-12-19 03:48:08.815 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1006 | stream_dept_energy_stat_hour | 187b9 | Runner | snode | 1 | Running | 2026-12-19 03:47:53.690 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1007 | stream_dept_energy_stat_hour | 187ba | Runner | snode | 1 | Running | 2026-12-19 03:47:50.665 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1008 | stream_dept_energy_stat_hour | 187bb | Runner | snode | 1 | Running | 2026-12-19 03:47:41.590 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1009 | stream_dept_energy_stat_hour | 187bc | Runner | snode | 1 | Running | 2026-12-19 03:46:50.150 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1010 | stream_dept_energy_stat_hour | 187bd | Runner | snode | 1 | Running | 2026-12-19 03:46:41.075 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1011 | stream_dept_energy_stat_hour | 187be | Runner | snode | 1 | Running | 2026-12-19 03:46:38.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1012 | stream_dept_energy_stat_hour | 187bf | Runner | snode | 1 | Running | 2026-12-19 03:46:22.900 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1013 | stream_dept_energy_stat_hour | 187c0 | Runner | snode | 1 | Running | 2026-12-19 03:46:19.875 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1014 | stream_dept_energy_stat_hour | 187c1 | Runner | snode | 1 | Running | 2026-12-19 03:46:01.725 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1015 | stream_dept_energy_stat_hour | 187c2 | Runner | snode | 1 | Running | 2026-12-19 03:41:29.476 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1016 | stream_dept_energy_stat_hour | 187c3 | Runner | snode | 1 | Running | 2026-12-19 03:39:43.600 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1017 | stream_dept_energy_stat_hour | 187c4 | Runner | snode | 1 | Running | 2026-12-19 03:39:34.525 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1018 | stream_dept_energy_stat_hour | 187c5 | Runner | snode | 1 | Running | 2026-12-19 03:39:28.476 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1019 | stream_dept_energy_stat_hour | 187c6 | Runner | snode | 1 | Running | 2026-12-19 03:39:22.426 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1020 | stream_dept_energy_stat_hour | 187c7 | Runner | snode | 1 | Running | 2026-12-19 03:39:07.301 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1021 | stream_dept_energy_stat_hour | 187c8 | Runner | snode | 1 | Running | 2026-12-19 03:38:31.000 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1022 | stream_dept_energy_stat_hour | 187c9 | Runner | snode | 1 | Running | 2026-12-19 03:38:27.975 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1023 | stream_dept_energy_stat_hour | 187ca | Runner | snode | 1 | Running | 2026-12-19 03:38:24.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1024 | stream_dept_energy_stat_hour | 187cb | Runner | snode | 1 | Running | 2026-12-19 03:38:24.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1025 | stream_dept_energy_stat_hour | 187cc | Runner | snode | 1 | Running | 2026-12-19 03:38:06.800 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1026 | stream_dept_energy_stat_hour | 187cd | Runner | snode | 1 | Running | 2026-12-19 03:37:48.650 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1027 | stream_dept_energy_stat_hour | 187ce | Runner | snode | 1 | Running | 2026-12-19 03:36:33.026 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1028 | stream_dept_energy_stat_hour | 187cf | Runner | snode | 1 | Running | 2026-12-19 03:36:30.000 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1029 | stream_dept_energy_stat_hour | 187d0 | Runner | snode | 1 | Running | 2026-12-19 03:35:53.700 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1030 | stream_dept_energy_stat_hour | 187d1 | Runner | snode | 1 | Running | 2026-12-19 03:35:35.550 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1031 | stream_dept_energy_stat_hour | 187d2 | Runner | snode | 1 | Running | 2026-12-19 03:35:29.500 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1032 | stream_dept_energy_stat_hour | 187d3 | Runner | snode | 1 | Running | 2026-12-19 03:35:26.475 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1033 | stream_dept_energy_stat_hour | 187d4 | Runner | snode | 1 | Running | 2026-12-19 03:35:26.475 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
1034 | stream_monitor_load_all_stat_min | 190be | Reader | vnode | 3 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1035 | stream_monitor_load_all_stat_min | 190bf | Reader | vnode | 4 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1036 | stream_monitor_load_all_stat_min | 190c0 | Reader | vnode | 5 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1037 | stream_monitor_load_all_stat_min | 190c1 | Reader | vnode | 6 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1038 | stream_monitor_load_all_stat_min | 190c2 | Reader | vnode | 7 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1039 | stream_monitor_load_all_stat_min | 190c3 | Reader | vnode | 8 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1040 | stream_monitor_load_all_stat_min | 190c4 | Reader | vnode | 9 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1041 | stream_monitor_load_all_stat_min | 190c5 | Reader | vnode | 10 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1042 | stream_monitor_load_all_stat_min | 190c6 | Reader | vnode | 11 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1043 | stream_monitor_load_all_stat_min | 190c7 | Reader | vnode | 12 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1044 | stream_monitor_load_all_stat_min | 190c8 | Reader | vnode | 13 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1045 | stream_monitor_load_all_stat_min | 190c9 | Reader | vnode | 14 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1046 | stream_monitor_load_all_stat_min | 190ca | Reader | vnode | 15 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1047 | stream_monitor_load_all_stat_min | 190cb | Reader | vnode | 16 | Running | 2026-12-20 14:12:56.095 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1048 | stream_monitor_load_all_stat_min | 190cc | Reader | vnode | 17 | Running | 2026-12-20 14:12:56.095 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1049 | stream_monitor_load_all_stat_min | 190cd | Reader | vnode | 18 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1050 | stream_monitor_load_all_stat_min | 190ce | Reader | vnode | 19 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1051 | stream_monitor_load_all_stat_min | 190cf | Reader | vnode | 20 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1052 | stream_monitor_load_all_stat_min | 190d0 | Reader | vnode | 21 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1053 | stream_monitor_load_all_stat_min | 190d1 | Reader | vnode | 22 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1054 | stream_monitor_load_all_stat_min | 190d2 | Reader | vnode | 23 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1055 | stream_monitor_load_all_stat_min | 190d3 | Reader | vnode | 24 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1056 | stream_monitor_load_all_stat_min | 190d4 | Reader | vnode | 25 | Running | 2026-12-20 14:12:47.021 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1057 | stream_monitor_load_all_stat_min | 190d5 | Reader | vnode | 26 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1058 | stream_monitor_load_all_stat_min | 190d6 | Reader | vnode | 27 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1059 | stream_monitor_load_all_stat_min | 190d7 | Reader | vnode | 28 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1060 | stream_monitor_load_all_stat_min | 190d8 | Reader | vnode | 29 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1061 | stream_monitor_load_all_stat_min | 190d9 | Reader | vnode | 30 | Running | 2026-12-20 14:12:50.046 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1062 | stream_monitor_load_all_stat_min | 190da | Reader | vnode | 31 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1063 | stream_monitor_load_all_stat_min | 190db | Reader | vnode | 32 | Running | 2026-12-20 14:12:53.071 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1064 | stream_monitor_load_all_stat_min | 190dc | Reader | vnode | 3 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1065 | stream_monitor_load_all_stat_min | 190dd | Reader | vnode | 4 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1066 | stream_monitor_load_all_stat_min | 190de | Reader | vnode | 5 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1067 | stream_monitor_load_all_stat_min | 190df | Reader | vnode | 6 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1068 | stream_monitor_load_all_stat_min | 190e0 | Reader | vnode | 7 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1069 | stream_monitor_load_all_stat_min | 190e1 | Reader | vnode | 8 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1070 | stream_monitor_load_all_stat_min | 190e2 | Reader | vnode | 9 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1071 | stream_monitor_load_all_stat_min | 190e3 | Reader | vnode | 10 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1072 | stream_monitor_load_all_stat_min | 190e4 | Reader | vnode | 11 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1073 | stream_monitor_load_all_stat_min | 190e5 | Reader | vnode | 12 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1074 | stream_monitor_load_all_stat_min | 190e6 | Reader | vnode | 13 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1075 | stream_monitor_load_all_stat_min | 190e7 | Reader | vnode | 14 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1076 | stream_monitor_load_all_stat_min | 190e8 | Reader | vnode | 15 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1077 | stream_monitor_load_all_stat_min | 190e9 | Reader | vnode | 16 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1078 | stream_monitor_load_all_stat_min | 190ea | Reader | vnode | 17 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1079 | stream_monitor_load_all_stat_min | 190eb | Reader | vnode | 18 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1080 | stream_monitor_load_all_stat_min | 190ec | Reader | vnode | 19 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1081 | stream_monitor_load_all_stat_min | 190ed | Reader | vnode | 20 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1082 | stream_monitor_load_all_stat_min | 190ee | Reader | vnode | 21 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1083 | stream_monitor_load_all_stat_min | 190ef | Reader | vnode | 22 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1084 | stream_monitor_load_all_stat_min | 190f0 | Reader | vnode | 23 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1085 | stream_monitor_load_all_stat_min | 190f1 | Reader | vnode | 24 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1086 | stream_monitor_load_all_stat_min | 190f2 | Reader | vnode | 25 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1087 | stream_monitor_load_all_stat_min | 190f3 | Reader | vnode | 26 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1088 | stream_monitor_load_all_stat_min | 190f4 | Reader | vnode | 27 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1089 | stream_monitor_load_all_stat_min | 190f5 | Reader | vnode | 28 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1090 | stream_monitor_load_all_stat_min | 190f6 | Reader | vnode | 29 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1091 | stream_monitor_load_all_stat_min | 190f7 | Reader | vnode | 30 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1092 | stream_monitor_load_all_stat_min | 190f8 | Reader | vnode | 31 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1093 | stream_monitor_load_all_stat_min | 190f9 | Reader | vnode | 32 | Running | 2026-12-20 14:13:23.320 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1094 | stream_monitor_load_all_stat_min | 190bd | Trigger | snode | 1 | Running | 2026-12-20 14:12:43.995 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1095 | stream_monitor_load_all_stat_min | 190fa | Runner | snode | 1 | Running | 2026-12-20 14:13:20.296 | 2026-12-21 16:36:20.285 | NULL | 126.16666666666667 | 128249.4847651255 | 
1096 | stream_monitor_load_all_stat_min | 190fb | Runner | snode | 1 | Running | 2026-12-21 08:22:17.706 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
1097 | stream_monitor_load_all_stat_min | 190fc | Runner | snode | 1 | Running | 2026-12-21 08:29:54.475 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
1098 | stream_device_energy_stat_hour_cm | 18ca4 | Reader | vnode | 3 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1099 | stream_device_energy_stat_hour_cm | 18ca5 | Reader | vnode | 4 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1100 | stream_device_energy_stat_hour_cm | 18ca6 | Reader | vnode | 5 | Running | 2026-12-19 08:47:28.450 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1101 | stream_device_energy_stat_hour_cm | 18ca7 | Reader | vnode | 6 | Running | 2026-12-19 08:47:28.450 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1102 | stream_device_energy_stat_hour_cm | 18ca8 | Reader | vnode | 7 | Running | 2026-12-19 08:47:19.376 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1103 | stream_device_energy_stat_hour_cm | 18ca9 | Reader | vnode | 8 | Running | 2026-12-19 08:47:07.275 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1104 | stream_device_energy_stat_hour_cm | 18caa | Reader | vnode | 9 | Running | 2026-12-19 08:54:25.920 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1105 | stream_device_energy_stat_hour_cm | 18cab | Reader | vnode | 10 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1106 | stream_device_energy_stat_hour_cm | 18cac | Reader | vnode | 11 | Running | 2026-12-19 08:48:22.900 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1107 | stream_device_energy_stat_hour_cm | 18cad | Reader | vnode | 12 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1108 | stream_device_energy_stat_hour_cm | 18cae | Reader | vnode | 13 | Running | 2026-12-19 08:48:22.900 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1109 | stream_device_energy_stat_hour_cm | 18caf | Reader | vnode | 14 | Running | 2026-12-19 08:47:25.425 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1110 | stream_device_energy_stat_hour_cm | 18cb0 | Reader | vnode | 15 | Running | 2026-12-19 08:48:28.950 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1111 | stream_device_energy_stat_hour_cm | 18cb1 | Reader | vnode | 16 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1112 | stream_device_energy_stat_hour_cm | 18cb2 | Reader | vnode | 17 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1113 | stream_device_energy_stat_hour_cm | 18cb3 | Reader | vnode | 18 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1114 | stream_device_energy_stat_hour_cm | 18cb4 | Reader | vnode | 19 | Running | 2026-12-19 08:49:02.225 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1115 | stream_device_energy_stat_hour_cm | 18cb5 | Reader | vnode | 20 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1116 | stream_device_energy_stat_hour_cm | 18cb6 | Reader | vnode | 21 | Running | 2026-12-19 08:47:37.525 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1117 | stream_device_energy_stat_hour_cm | 18cb7 | Reader | vnode | 22 | Running | 2026-12-19 08:49:41.551 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1118 | stream_device_energy_stat_hour_cm | 18cb8 | Reader | vnode | 23 | Running | 2026-12-19 08:47:19.376 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1119 | stream_device_energy_stat_hour_cm | 18cb9 | Reader | vnode | 24 | Running | 2026-12-19 08:48:25.925 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1120 | stream_device_energy_stat_hour_cm | 18cba | Reader | vnode | 25 | Running | 2026-12-19 08:47:25.425 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1121 | stream_device_energy_stat_hour_cm | 18cbb | Reader | vnode | 26 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1122 | stream_device_energy_stat_hour_cm | 18cbc | Reader | vnode | 27 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1123 | stream_device_energy_stat_hour_cm | 18cbd | Reader | vnode | 28 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1124 | stream_device_energy_stat_hour_cm | 18cbe | Reader | vnode | 29 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1125 | stream_device_energy_stat_hour_cm | 18cbf | Reader | vnode | 30 | Running | 2026-12-19 08:47:16.350 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1126 | stream_device_energy_stat_hour_cm | 18cc0 | Reader | vnode | 31 | Running | 2026-12-19 08:47:22.400 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1127 | stream_device_energy_stat_hour_cm | 18cc1 | Reader | vnode | 32 | Running | 2026-12-19 08:47:34.500 | 2026-12-21 16:36:20.285 | 0 | NULL | NULL | 
1128 | stream_device_energy_stat_hour_cm | 18cc2 | Reader | vnode | 3 | Running | 2026-12-19 09:10:55.139 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1129 | stream_device_energy_stat_hour_cm | 18cc3 | Reader | vnode | 4 | Running | 2026-12-19 09:10:36.991 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1130 | stream_device_energy_stat_hour_cm | 18cc4 | Reader | vnode | 5 | Running | 2026-12-19 09:10:18.840 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1131 | stream_device_energy_stat_hour_cm | 18cc5 | Reader | vnode | 6 | Running | 2026-12-19 09:10:09.760 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1132 | stream_device_energy_stat_hour_cm | 18cc6 | Reader | vnode | 7 | Running | 2026-12-19 09:09:15.300 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1133 | stream_device_energy_stat_hour_cm | 18cc7 | Reader | vnode | 8 | Running | 2026-12-19 09:09:09.250 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1134 | stream_device_energy_stat_hour_cm | 18cc8 | Reader | vnode | 9 | Running | 2026-12-19 09:09:06.225 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1135 | stream_device_energy_stat_hour_cm | 18cc9 | Reader | vnode | 10 | Running | 2026-12-19 09:09:03.201 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1136 | stream_device_energy_stat_hour_cm | 18cca | Reader | vnode | 11 | Running | 2026-12-19 09:09:00.175 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1137 | stream_device_energy_stat_hour_cm | 18ccb | Reader | vnode | 12 | Running | 2026-12-19 09:08:45.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1138 | stream_device_energy_stat_hour_cm | 18ccc | Reader | vnode | 13 | Running | 2026-12-19 09:08:38.995 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1139 | stream_device_energy_stat_hour_cm | 18ccd | Reader | vnode | 14 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1140 | stream_device_energy_stat_hour_cm | 18cce | Reader | vnode | 15 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1141 | stream_device_energy_stat_hour_cm | 18ccf | Reader | vnode | 16 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1142 | stream_device_energy_stat_hour_cm | 18cd0 | Reader | vnode | 17 | Running | 2026-12-19 09:08:29.920 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1143 | stream_device_energy_stat_hour_cm | 18cd1 | Reader | vnode | 18 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1144 | stream_device_energy_stat_hour_cm | 18cd2 | Reader | vnode | 19 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1145 | stream_device_energy_stat_hour_cm | 18cd3 | Reader | vnode | 20 | Running | 2026-12-19 09:07:53.620 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1146 | stream_device_energy_stat_hour_cm | 18cd4 | Reader | vnode | 21 | Running | 2026-12-19 09:07:38.496 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1147 | stream_device_energy_stat_hour_cm | 18cd5 | Reader | vnode | 22 | Running | 2026-12-19 09:07:35.470 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1148 | stream_device_energy_stat_hour_cm | 18cd6 | Reader | vnode | 23 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1149 | stream_device_energy_stat_hour_cm | 18cd7 | Reader | vnode | 24 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1150 | stream_device_energy_stat_hour_cm | 18cd8 | Reader | vnode | 25 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1151 | stream_device_energy_stat_hour_cm | 18cd9 | Reader | vnode | 26 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1152 | stream_device_energy_stat_hour_cm | 18cda | Reader | vnode | 27 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1153 | stream_device_energy_stat_hour_cm | 18cdb | Reader | vnode | 28 | Running | 2026-12-19 09:07:05.220 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1154 | stream_device_energy_stat_hour_cm | 18cdc | Reader | vnode | 29 | Running | 2026-12-19 09:07:02.195 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1155 | stream_device_energy_stat_hour_cm | 18cdd | Reader | vnode | 30 | Running | 2026-12-19 09:06:59.170 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1156 | stream_device_energy_stat_hour_cm | 18cde | Reader | vnode | 31 | Running | 2026-12-19 09:06:56.145 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1157 | stream_device_energy_stat_hour_cm | 18cdf | Reader | vnode | 32 | Running | 2026-12-19 09:06:50.095 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1158 | stream_device_energy_stat_hour_cm | 18ca3 | Trigger | snode | 1 | Running | 2026-12-19 08:46:43.076 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1159 | stream_device_energy_stat_hour_cm | 18ce0 | Runner | snode | 1 | Running | 2026-12-19 09:22:52.135 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1160 | stream_device_energy_stat_hour_cm | 18ce1 | Runner | snode | 1 | Running | 2026-12-19 09:22:52.135 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1161 | stream_device_energy_stat_hour_cm | 18ce2 | Runner | snode | 1 | Running | 2026-12-19 09:22:49.110 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1162 | stream_device_energy_stat_hour_cm | 18ce3 | Runner | snode | 1 | Running | 2026-12-19 09:22:33.980 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1163 | stream_device_energy_stat_hour_cm | 18ce4 | Runner | snode | 1 | Running | 2026-12-19 09:22:30.956 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1164 | stream_device_energy_stat_hour_cm | 18ce5 | Runner | snode | 1 | Running | 2026-12-19 09:22:18.855 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1165 | stream_device_energy_stat_hour_cm | 18ce6 | Runner | snode | 1 | Running | 2026-12-19 09:21:48.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1166 | stream_device_energy_stat_hour_cm | 18ce7 | Runner | snode | 1 | Running | 2026-12-19 09:21:39.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1167 | stream_device_energy_stat_hour_cm | 18ce8 | Runner | snode | 1 | Running | 2026-12-19 09:21:18.357 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1168 | stream_device_energy_stat_hour_cm | 18ce9 | Runner | snode | 1 | Running | 2026-12-19 09:20:42.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1169 | stream_device_energy_stat_hour_cm | 18cea | Runner | snode | 1 | Running | 2026-12-19 09:20:32.975 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1170 | stream_device_energy_stat_hour_cm | 18ceb | Runner | snode | 1 | Running | 2026-12-19 09:20:29.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1171 | stream_device_energy_stat_hour_cm | 18cec | Runner | snode | 1 | Running | 2026-12-19 09:20:29.950 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1172 | stream_device_energy_stat_hour_cm | 18ced | Runner | snode | 1 | Running | 2026-12-19 09:20:26.926 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1173 | stream_device_energy_stat_hour_cm | 18cee | Runner | snode | 1 | Running | 2026-12-19 09:20:02.725 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1174 | stream_device_energy_stat_hour_cm | 18cef | Runner | snode | 1 | Running | 2026-12-19 09:19:59.700 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1175 | stream_device_energy_stat_hour_cm | 18cf0 | Runner | snode | 1 | Running | 2026-12-19 09:19:56.675 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1176 | stream_device_energy_stat_hour_cm | 18cf1 | Runner | snode | 1 | Running | 2026-12-19 09:18:10.796 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1177 | stream_device_energy_stat_hour_cm | 18cf2 | Runner | snode | 1 | Running | 2026-12-19 09:17:46.596 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1178 | stream_device_energy_stat_hour_cm | 18cf3 | Runner | snode | 1 | Running | 2026-12-19 09:17:40.545 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1179 | stream_device_energy_stat_hour_cm | 18cf4 | Runner | snode | 1 | Running | 2026-12-19 09:17:28.445 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1180 | stream_device_energy_stat_hour_cm | 18cf5 | Runner | snode | 1 | Running | 2026-12-19 09:17:22.395 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1181 | stream_device_energy_stat_hour_cm | 18cf6 | Runner | snode | 1 | Running | 2026-12-19 09:17:10.295 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1182 | stream_device_energy_stat_hour_cm | 18cf7 | Runner | snode | 1 | Running | 2026-12-19 09:16:03.741 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1183 | stream_device_energy_stat_hour_cm | 18cf8 | Runner | snode | 1 | Running | 2026-12-19 09:15:54.660 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1184 | stream_device_energy_stat_hour_cm | 18cf9 | Runner | snode | 1 | Running | 2026-12-19 09:15:39.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1185 | stream_device_energy_stat_hour_cm | 18cfa | Runner | snode | 1 | Running | 2026-12-19 09:15:27.430 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1186 | stream_device_energy_stat_hour_cm | 18cfb | Runner | snode | 1 | Running | 2026-12-19 09:14:42.056 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1187 | stream_device_energy_stat_hour_cm | 18cfc | Runner | snode | 1 | Running | 2026-12-19 09:14:26.930 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1188 | stream_device_energy_stat_hour_cm | 18cfd | Runner | snode | 1 | Running | 2026-12-19 09:14:02.735 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1189 | stream_device_energy_stat_hour_cm | 18cfe | Runner | snode | 1 | Running | 2026-12-19 09:14:02.735 | 2026-12-21 16:36:20.285 | NULL | 0.26666666666666666 | 95911.295625 | 
1190 | stream_device_energy_stat_hour_cm | 18cff | Runner | snode | 1 | Running | 2026-12-19 09:10:36.991 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1191 | stream_device_energy_stat_hour_cm | 18d00 | Runner | snode | 1 | Running | 2026-12-19 09:10:18.840 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1192 | stream_device_energy_stat_hour_cm | 18d01 | Runner | snode | 1 | Running | 2026-12-19 09:10:09.760 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1193 | stream_device_energy_stat_hour_cm | 18d02 | Runner | snode | 1 | Running | 2026-12-19 09:09:15.300 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1194 | stream_device_energy_stat_hour_cm | 18d03 | Runner | snode | 1 | Running | 2026-12-19 09:09:09.250 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1195 | stream_device_energy_stat_hour_cm | 18d04 | Runner | snode | 1 | Running | 2026-12-19 09:09:06.225 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1196 | stream_device_energy_stat_hour_cm | 18d05 | Runner | snode | 1 | Running | 2026-12-19 09:09:03.201 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1197 | stream_device_energy_stat_hour_cm | 18d06 | Runner | snode | 1 | Running | 2026-12-19 09:09:00.175 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1198 | stream_device_energy_stat_hour_cm | 18d07 | Runner | snode | 1 | Running | 2026-12-19 09:08:45.050 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1199 | stream_device_energy_stat_hour_cm | 18d08 | Runner | snode | 1 | Running | 2026-12-19 09:08:38.995 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1200 | stream_device_energy_stat_hour_cm | 18d09 | Runner | snode | 1 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1201 | stream_device_energy_stat_hour_cm | 18d0a | Runner | snode | 1 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1202 | stream_device_energy_stat_hour_cm | 18d0b | Runner | snode | 1 | Running | 2026-12-19 09:08:32.945 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1203 | stream_device_energy_stat_hour_cm | 18d0c | Runner | snode | 1 | Running | 2026-12-19 09:08:29.920 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1204 | stream_device_energy_stat_hour_cm | 18d0d | Runner | snode | 1 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1205 | stream_device_energy_stat_hour_cm | 18d0e | Runner | snode | 1 | Running | 2026-12-19 09:08:17.820 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1206 | stream_device_energy_stat_hour_cm | 18d0f | Runner | snode | 1 | Running | 2026-12-19 09:07:53.620 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1207 | stream_device_energy_stat_hour_cm | 18d10 | Runner | snode | 1 | Running | 2026-12-19 09:07:38.496 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1208 | stream_device_energy_stat_hour_cm | 18d11 | Runner | snode | 1 | Running | 2026-12-19 09:07:35.470 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1209 | stream_device_energy_stat_hour_cm | 18d12 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1210 | stream_device_energy_stat_hour_cm | 18d13 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1211 | stream_device_energy_stat_hour_cm | 18d14 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1212 | stream_device_energy_stat_hour_cm | 18d15 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1213 | stream_device_energy_stat_hour_cm | 18d16 | Runner | snode | 1 | Running | 2026-12-19 09:07:29.420 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1214 | stream_device_energy_stat_hour_cm | 18d17 | Runner | snode | 1 | Running | 2026-12-19 09:07:05.220 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1215 | stream_device_energy_stat_hour_cm | 18d18 | Runner | snode | 1 | Running | 2026-12-19 09:07:02.195 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1216 | stream_device_energy_stat_hour_cm | 18d19 | Runner | snode | 1 | Running | 2026-12-19 09:06:59.170 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1217 | stream_device_energy_stat_hour_cm | 18d1a | Runner | snode | 1 | Running | 2026-12-19 09:06:56.145 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1218 | stream_device_energy_stat_hour_cm | 18d1b | Runner | snode | 1 | Running | 2026-12-19 09:06:50.095 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1219 | stream_device_energy_stat_hour_cm | 18d1c | Runner | snode | 1 | Running | 2026-12-19 09:06:47.070 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1220 | stream_device_energy_stat_hour_cm | 18d1d | Runner | snode | 1 | Running | 2026-12-19 09:06:47.070 | 2026-12-21 16:36:20.285 | NULL | 16.7 | 101153.53372255489 | 
1221 | stream_device_energy_stat_hour_cm | 18d1e | Runner | snode | 1 | Running | 2026-12-19 09:23:49.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1222 | stream_device_energy_stat_hour_cm | 18d1f | Runner | snode | 1 | Running | 2026-12-19 09:23:49.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1223 | stream_device_energy_stat_hour_cm | 18d20 | Runner | snode | 1 | Running | 2026-12-19 09:23:49.655 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1224 | stream_device_energy_stat_hour_cm | 18d21 | Runner | snode | 1 | Running | 2026-12-19 09:23:46.630 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1225 | stream_device_energy_stat_hour_cm | 18d22 | Runner | snode | 1 | Running | 2026-12-19 09:23:46.630 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1226 | stream_device_energy_stat_hour_cm | 18d23 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1227 | stream_device_energy_stat_hour_cm | 18d24 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1228 | stream_device_energy_stat_hour_cm | 18d25 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1229 | stream_device_energy_stat_hour_cm | 18d26 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1230 | stream_device_energy_stat_hour_cm | 18d27 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1231 | stream_device_energy_stat_hour_cm | 18d28 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1232 | stream_device_energy_stat_hour_cm | 18d29 | Runner | snode | 1 | Running | 2026-12-19 09:23:43.605 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1233 | stream_device_energy_stat_hour_cm | 18d2a | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1234 | stream_device_energy_stat_hour_cm | 18d2b | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1235 | stream_device_energy_stat_hour_cm | 18d2c | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1236 | stream_device_energy_stat_hour_cm | 18d2d | Runner | snode | 1 | Running | 2026-12-19 09:23:40.579 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1237 | stream_device_energy_stat_hour_cm | 18d2e | Runner | snode | 1 | Running | 2026-12-19 09:23:37.555 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1238 | stream_device_energy_stat_hour_cm | 18d2f | Runner | snode | 1 | Running | 2026-12-19 09:23:37.555 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1239 | stream_device_energy_stat_hour_cm | 18d30 | Runner | snode | 1 | Running | 2026-12-19 09:23:37.555 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1240 | stream_device_energy_stat_hour_cm | 18d31 | Runner | snode | 1 | Running | 2026-12-19 09:23:34.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1241 | stream_device_energy_stat_hour_cm | 18d32 | Runner | snode | 1 | Running | 2026-12-19 09:23:34.530 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1242 | stream_device_energy_stat_hour_cm | 18d33 | Runner | snode | 1 | Running | 2026-12-19 09:23:31.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1243 | stream_device_energy_stat_hour_cm | 18d34 | Runner | snode | 1 | Running | 2026-12-19 09:23:31.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1244 | stream_device_energy_stat_hour_cm | 18d35 | Runner | snode | 1 | Running | 2026-12-19 09:23:31.505 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1245 | stream_device_energy_stat_hour_cm | 18d36 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1246 | stream_device_energy_stat_hour_cm | 18d37 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1247 | stream_device_energy_stat_hour_cm | 18d38 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1248 | stream_device_energy_stat_hour_cm | 18d39 | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1249 | stream_device_energy_stat_hour_cm | 18d3a | Runner | snode | 1 | Running | 2026-12-19 09:23:28.480 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1250 | stream_device_energy_stat_hour_cm | 18d3b | Runner | snode | 1 | Running | 2026-12-19 09:23:25.455 | 2026-12-21 16:36:20.285 | NULL | NULL | NULL | 
1251 | stream_device_energy_stat_hour_cm | 18d3c | Runner | snode | 1 | Running | 2026-12-19 09:23:25.455 | 2026-12-21 16:36:20.285 | NULL | 0 | NULL | 
1252 | stream_station_energy_stat_hour | 188b0 | Reader | vnode | 3 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1253 | stream_station_energy_stat_hour | 188b1 | Reader | vnode | 4 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1254 | stream_station_energy_stat_hour | 188b2 | Reader | vnode | 5 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1255 | stream_station_energy_stat_hour | 188b3 | Reader | vnode | 6 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1256 | stream_station_energy_stat_hour | 188b4 | Reader | vnode | 7 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1257 | stream_station_energy_stat_hour | 188b5 | Reader | vnode | 8 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1258 | stream_station_energy_stat_hour | 188b6 | Reader | vnode | 9 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1259 | stream_station_energy_stat_hour | 188b7 | Reader | vnode | 10 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1260 | stream_station_energy_stat_hour | 188b8 | Reader | vnode | 11 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1261 | stream_station_energy_stat_hour | 188b9 | Reader | vnode | 12 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1262 | stream_station_energy_stat_hour | 188ba | Reader | vnode | 13 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1263 | stream_station_energy_stat_hour | 188bb | Reader | vnode | 14 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1264 | stream_station_energy_stat_hour | 188bc | Reader | vnode | 15 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1265 | stream_station_energy_stat_hour | 188bd | Reader | vnode | 16 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1266 | stream_station_energy_stat_hour | 188be | Reader | vnode | 17 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1267 | stream_station_energy_stat_hour | 188bf | Reader | vnode | 18 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1268 | stream_station_energy_stat_hour | 188c0 | Reader | vnode | 19 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1269 | stream_station_energy_stat_hour | 188c1 | Reader | vnode | 20 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1270 | stream_station_energy_stat_hour | 188c2 | Reader | vnode | 21 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1271 | stream_station_energy_stat_hour | 188c3 | Reader | vnode | 22 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1272 | stream_station_energy_stat_hour | 188c4 | Reader | vnode | 23 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1273 | stream_station_energy_stat_hour | 188c5 | Reader | vnode | 24 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1274 | stream_station_energy_stat_hour | 188c6 | Reader | vnode | 25 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1275 | stream_station_energy_stat_hour | 188c7 | Reader | vnode | 26 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1276 | stream_station_energy_stat_hour | 188c8 | Reader | vnode | 27 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1277 | stream_station_energy_stat_hour | 188c9 | Reader | vnode | 28 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1278 | stream_station_energy_stat_hour | 188ca | Reader | vnode | 29 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1279 | stream_station_energy_stat_hour | 188cb | Reader | vnode | 30 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1280 | stream_station_energy_stat_hour | 188cc | Reader | vnode | 31 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1281 | stream_station_energy_stat_hour | 188cd | Reader | vnode | 32 | Running | 2026-12-17 15:25:47.605 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1282 | stream_station_energy_stat_hour | 188ce | Reader | vnode | 3 | Running | 2026-12-17 16:09:09.144 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1283 | stream_station_energy_stat_hour | 188cf | Reader | vnode | 4 | Running | 2026-12-17 16:09:06.120 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1284 | stream_station_energy_stat_hour | 188d0 | Reader | vnode | 5 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1285 | stream_station_energy_stat_hour | 188d1 | Reader | vnode | 6 | Running | 2026-12-17 16:08:50.995 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1286 | stream_station_energy_stat_hour | 188d2 | Reader | vnode | 7 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1287 | stream_station_energy_stat_hour | 188d3 | Reader | vnode | 8 | Running | 2026-12-17 16:08:17.716 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1288 | stream_station_energy_stat_hour | 188d4 | Reader | vnode | 9 | Running | 2026-12-17 16:08:14.690 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1289 | stream_station_energy_stat_hour | 188d5 | Reader | vnode | 10 | Running | 2026-12-17 16:08:08.635 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1290 | stream_station_energy_stat_hour | 188d6 | Reader | vnode | 11 | Running | 2026-12-17 16:08:05.610 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1291 | stream_station_energy_stat_hour | 188d7 | Reader | vnode | 12 | Running | 2026-12-17 16:07:47.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1292 | stream_station_energy_stat_hour | 188d8 | Reader | vnode | 13 | Running | 2026-12-17 16:07:26.280 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1293 | stream_station_energy_stat_hour | 188d9 | Reader | vnode | 14 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1294 | stream_station_energy_stat_hour | 188da | Reader | vnode | 15 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1295 | stream_station_energy_stat_hour | 188db | Reader | vnode | 16 | Running | 2026-12-17 16:07:14.180 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1296 | stream_station_energy_stat_hour | 188dc | Reader | vnode | 17 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1297 | stream_station_energy_stat_hour | 188dd | Reader | vnode | 18 | Running | 2026-12-17 16:07:08.130 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1298 | stream_station_energy_stat_hour | 188de | Reader | vnode | 19 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1299 | stream_station_energy_stat_hour | 188df | Reader | vnode | 20 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1300 | stream_station_energy_stat_hour | 188e0 | Reader | vnode | 21 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1301 | stream_station_energy_stat_hour | 188e1 | Reader | vnode | 22 | Running | 2026-12-17 16:05:49.480 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1302 | stream_station_energy_stat_hour | 188e2 | Reader | vnode | 23 | Running | 2026-12-17 16:05:43.435 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1303 | stream_station_energy_stat_hour | 188e3 | Reader | vnode | 24 | Running | 2026-12-17 16:05:31.335 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1304 | stream_station_energy_stat_hour | 188e4 | Reader | vnode | 25 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1305 | stream_station_energy_stat_hour | 188e5 | Reader | vnode | 26 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1306 | stream_station_energy_stat_hour | 188e6 | Reader | vnode | 27 | Running | 2026-12-17 16:05:07.135 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1307 | stream_station_energy_stat_hour | 188e7 | Reader | vnode | 28 | Running | 2026-12-17 16:04:52.010 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1308 | stream_station_energy_stat_hour | 188e8 | Reader | vnode | 29 | Running | 2026-12-17 16:04:39.910 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1309 | stream_station_energy_stat_hour | 188e9 | Reader | vnode | 30 | Running | 2026-12-17 16:04:18.735 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1310 | stream_station_energy_stat_hour | 188ea | Reader | vnode | 31 | Running | 2026-12-17 16:03:45.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1311 | stream_station_energy_stat_hour | 188eb | Reader | vnode | 32 | Running | 2026-12-17 16:03:36.385 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1312 | stream_station_energy_stat_hour | 188af | Trigger | snode | 1 | Running | 2026-12-17 15:25:20.380 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1313 | stream_station_energy_stat_hour | 188ec | Runner | snode | 1 | Running | 2026-12-17 16:09:06.120 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1314 | stream_station_energy_stat_hour | 188ed | Runner | snode | 1 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1315 | stream_station_energy_stat_hour | 188ee | Runner | snode | 1 | Running | 2026-12-17 16:08:50.995 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1316 | stream_station_energy_stat_hour | 188ef | Runner | snode | 1 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1317 | stream_station_energy_stat_hour | 188f0 | Runner | snode | 1 | Running | 2026-12-17 16:08:17.716 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1318 | stream_station_energy_stat_hour | 188f1 | Runner | snode | 1 | Running | 2026-12-17 16:08:14.690 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1319 | stream_station_energy_stat_hour | 188f2 | Runner | snode | 1 | Running | 2026-12-17 16:08:08.635 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1320 | stream_station_energy_stat_hour | 188f3 | Runner | snode | 1 | Running | 2026-12-17 16:08:05.610 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1321 | stream_station_energy_stat_hour | 188f4 | Runner | snode | 1 | Running | 2026-12-17 16:07:47.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1322 | stream_station_energy_stat_hour | 188f5 | Runner | snode | 1 | Running | 2026-12-17 16:07:26.280 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1323 | stream_station_energy_stat_hour | 188f6 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1324 | stream_station_energy_stat_hour | 188f7 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1325 | stream_station_energy_stat_hour | 188f8 | Runner | snode | 1 | Running | 2026-12-17 16:07:14.180 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1326 | stream_station_energy_stat_hour | 188f9 | Runner | snode | 1 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1327 | stream_station_energy_stat_hour | 188fa | Runner | snode | 1 | Running | 2026-12-17 16:07:08.130 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1328 | stream_station_energy_stat_hour | 188fb | Runner | snode | 1 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1329 | stream_station_energy_stat_hour | 188fc | Runner | snode | 1 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1330 | stream_station_energy_stat_hour | 188fd | Runner | snode | 1 | Running | 2026-12-17 16:05:52.504 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1331 | stream_station_energy_stat_hour | 188fe | Runner | snode | 1 | Running | 2026-12-17 16:05:49.480 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1332 | stream_station_energy_stat_hour | 188ff | Runner | snode | 1 | Running | 2026-12-17 16:05:43.435 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1333 | stream_station_energy_stat_hour | 18900 | Runner | snode | 1 | Running | 2026-12-17 16:05:31.335 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1334 | stream_station_energy_stat_hour | 18901 | Runner | snode | 1 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1335 | stream_station_energy_stat_hour | 18902 | Runner | snode | 1 | Running | 2026-12-17 16:05:19.235 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1336 | stream_station_energy_stat_hour | 18903 | Runner | snode | 1 | Running | 2026-12-17 16:05:07.135 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1337 | stream_station_energy_stat_hour | 18904 | Runner | snode | 1 | Running | 2026-12-17 16:04:52.010 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1338 | stream_station_energy_stat_hour | 18905 | Runner | snode | 1 | Running | 2026-12-17 16:04:39.910 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1339 | stream_station_energy_stat_hour | 18906 | Runner | snode | 1 | Running | 2026-12-17 16:04:18.735 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1340 | stream_station_energy_stat_hour | 18907 | Runner | snode | 1 | Running | 2026-12-17 16:03:45.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1341 | stream_station_energy_stat_hour | 18908 | Runner | snode | 1 | Running | 2026-12-17 16:03:36.385 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1342 | stream_station_energy_stat_hour | 18909 | Runner | snode | 1 | Running | 2026-12-17 16:03:21.260 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1343 | stream_station_energy_stat_hour | 1890a | Runner | snode | 1 | Running | 2026-12-17 16:03:21.260 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
1344 | stream_station_energy_stat_hour | 1890b | Runner | snode | 1 | Running | 2026-12-17 16:12:16.710 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1345 | stream_station_energy_stat_hour | 1890c | Runner | snode | 1 | Running | 2026-12-17 16:11:46.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1346 | stream_station_energy_stat_hour | 1890d | Runner | snode | 1 | Running | 2026-12-17 16:11:31.330 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1347 | stream_station_energy_stat_hour | 1890e | Runner | snode | 1 | Running | 2026-12-17 16:11:16.205 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1348 | stream_station_energy_stat_hour | 1890f | Runner | snode | 1 | Running | 2026-12-17 16:10:52.005 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1349 | stream_station_energy_stat_hour | 18910 | Runner | snode | 1 | Running | 2026-12-17 16:10:36.875 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1350 | stream_station_energy_stat_hour | 18911 | Runner | snode | 1 | Running | 2026-12-17 16:10:27.795 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1351 | stream_station_energy_stat_hour | 18912 | Runner | snode | 1 | Running | 2026-12-17 16:10:09.645 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1352 | stream_station_energy_stat_hour | 18913 | Runner | snode | 1 | Running | 2026-12-17 16:10:09.645 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1353 | stream_station_energy_stat_hour | 18914 | Runner | snode | 1 | Running | 2026-12-17 16:09:57.545 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1354 | stream_station_energy_stat_hour | 18915 | Runner | snode | 1 | Running | 2026-12-17 16:09:57.545 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1355 | stream_station_energy_stat_hour | 18916 | Runner | snode | 1 | Running | 2026-12-17 16:09:45.445 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1356 | stream_station_energy_stat_hour | 18917 | Runner | snode | 1 | Running | 2026-12-17 16:09:39.394 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1357 | stream_station_energy_stat_hour | 18918 | Runner | snode | 1 | Running | 2026-12-17 16:09:24.270 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1358 | stream_station_energy_stat_hour | 18919 | Runner | snode | 1 | Running | 2026-12-17 16:09:24.270 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1359 | stream_station_energy_stat_hour | 1891a | Runner | snode | 1 | Running | 2026-12-17 16:09:00.070 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1360 | stream_station_energy_stat_hour | 1891b | Runner | snode | 1 | Running | 2026-12-17 16:08:29.815 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1361 | stream_station_energy_stat_hour | 1891c | Runner | snode | 1 | Running | 2026-12-17 16:08:23.765 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1362 | stream_station_energy_stat_hour | 1891d | Runner | snode | 1 | Running | 2026-12-17 16:08:20.740 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1363 | stream_station_energy_stat_hour | 1891e | Runner | snode | 1 | Running | 2026-12-17 16:08:17.716 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1364 | stream_station_energy_stat_hour | 1891f | Runner | snode | 1 | Running | 2026-12-17 16:08:11.660 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1365 | stream_station_energy_stat_hour | 18920 | Runner | snode | 1 | Running | 2026-12-17 16:08:08.635 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1366 | stream_station_energy_stat_hour | 18921 | Runner | snode | 1 | Running | 2026-12-17 16:08:02.585 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1367 | stream_station_energy_stat_hour | 18922 | Runner | snode | 1 | Running | 2026-12-17 16:07:59.560 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1368 | stream_station_energy_stat_hour | 18923 | Runner | snode | 1 | Running | 2026-12-17 16:07:59.560 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1369 | stream_station_energy_stat_hour | 18924 | Runner | snode | 1 | Running | 2026-12-17 16:07:47.460 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1370 | stream_station_energy_stat_hour | 18925 | Runner | snode | 1 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1371 | stream_station_energy_stat_hour | 18926 | Runner | snode | 1 | Running | 2026-12-17 16:07:11.155 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1372 | stream_station_energy_stat_hour | 18927 | Runner | snode | 1 | Running | 2026-12-17 16:07:02.080 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1373 | stream_station_energy_stat_hour | 18928 | Runner | snode | 1 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1374 | stream_station_energy_stat_hour | 18929 | Runner | snode | 1 | Running | 2026-12-17 16:06:56.030 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
1375 | stream_station_energy_stat_hour | 1892a | Runner | snode | 1 | Running | 2026-12-17 16:13:32.335 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1376 | stream_station_energy_stat_hour | 1892b | Runner | snode | 1 | Running | 2026-12-17 16:13:14.185 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1377 | stream_station_energy_stat_hour | 1892c | Runner | snode | 1 | Running | 2026-12-17 16:13:05.111 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1378 | stream_station_energy_stat_hour | 1892d | Runner | snode | 1 | Running | 2026-12-17 16:12:31.835 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1379 | stream_station_energy_stat_hour | 1892e | Runner | snode | 1 | Running | 2026-12-17 16:12:04.609 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1380 | stream_station_energy_stat_hour | 1892f | Runner | snode | 1 | Running | 2026-12-17 16:11:31.330 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1381 | stream_station_energy_stat_hour | 18930 | Runner | snode | 1 | Running | 2026-12-17 16:11:25.280 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1382 | stream_station_energy_stat_hour | 18931 | Runner | snode | 1 | Running | 2026-12-17 16:11:16.205 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1383 | stream_station_energy_stat_hour | 18932 | Runner | snode | 1 | Running | 2026-12-17 16:11:04.105 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1384 | stream_station_energy_stat_hour | 18933 | Runner | snode | 1 | Running | 2026-12-17 16:10:55.030 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1385 | stream_station_energy_stat_hour | 18934 | Runner | snode | 1 | Running | 2026-12-17 16:10:52.005 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1386 | stream_station_energy_stat_hour | 18935 | Runner | snode | 1 | Running | 2026-12-17 16:10:39.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1387 | stream_station_energy_stat_hour | 18936 | Runner | snode | 1 | Running | 2026-12-17 16:10:36.875 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1388 | stream_station_energy_stat_hour | 18937 | Runner | snode | 1 | Running | 2026-12-17 16:10:33.850 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1389 | stream_station_energy_stat_hour | 18938 | Runner | snode | 1 | Running | 2026-12-17 16:10:33.850 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1390 | stream_station_energy_stat_hour | 18939 | Runner | snode | 1 | Running | 2026-12-17 16:09:57.545 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1391 | stream_station_energy_stat_hour | 1893a | Runner | snode | 1 | Running | 2026-12-17 16:09:09.144 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1392 | stream_station_energy_stat_hour | 1893b | Runner | snode | 1 | Running | 2026-12-17 16:09:03.095 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1393 | stream_station_energy_stat_hour | 1893c | Runner | snode | 1 | Running | 2026-12-17 16:09:00.070 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1394 | stream_station_energy_stat_hour | 1893d | Runner | snode | 1 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1395 | stream_station_energy_stat_hour | 1893e | Runner | snode | 1 | Running | 2026-12-17 16:08:57.045 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1396 | stream_station_energy_stat_hour | 1893f | Runner | snode | 1 | Running | 2026-12-17 16:08:47.969 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1397 | stream_station_energy_stat_hour | 18940 | Runner | snode | 1 | Running | 2026-12-17 16:08:41.915 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1398 | stream_station_energy_stat_hour | 18941 | Runner | snode | 1 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1399 | stream_station_energy_stat_hour | 18942 | Runner | snode | 1 | Running | 2026-12-17 16:08:38.890 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1400 | stream_station_energy_stat_hour | 18943 | Runner | snode | 1 | Running | 2026-12-17 16:08:32.840 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1401 | stream_station_energy_stat_hour | 18944 | Runner | snode | 1 | Running | 2026-12-17 16:07:59.560 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1402 | stream_station_energy_stat_hour | 18945 | Runner | snode | 1 | Running | 2026-12-17 16:07:50.485 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1403 | stream_station_energy_stat_hour | 18946 | Runner | snode | 1 | Running | 2026-12-17 16:07:32.330 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1404 | stream_station_energy_stat_hour | 18947 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1405 | stream_station_energy_stat_hour | 18948 | Runner | snode | 1 | Running | 2026-12-17 16:07:23.255 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
1406 | stream_monitor_load_stat_96point | 1894a | Reader | vnode | 3 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1407 | stream_monitor_load_stat_96point | 1894b | Reader | vnode | 4 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1408 | stream_monitor_load_stat_96point | 1894c | Reader | vnode | 5 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1409 | stream_monitor_load_stat_96point | 1894d | Reader | vnode | 6 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1410 | stream_monitor_load_stat_96point | 1894e | Reader | vnode | 7 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1411 | stream_monitor_load_stat_96point | 1894f | Reader | vnode | 8 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1412 | stream_monitor_load_stat_96point | 18950 | Reader | vnode | 9 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1413 | stream_monitor_load_stat_96point | 18951 | Reader | vnode | 10 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1414 | stream_monitor_load_stat_96point | 18952 | Reader | vnode | 11 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1415 | stream_monitor_load_stat_96point | 18953 | Reader | vnode | 12 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1416 | stream_monitor_load_stat_96point | 18954 | Reader | vnode | 13 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1417 | stream_monitor_load_stat_96point | 18955 | Reader | vnode | 14 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1418 | stream_monitor_load_stat_96point | 18956 | Reader | vnode | 15 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1419 | stream_monitor_load_stat_96point | 18957 | Reader | vnode | 16 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1420 | stream_monitor_load_stat_96point | 18958 | Reader | vnode | 17 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1421 | stream_monitor_load_stat_96point | 18959 | Reader | vnode | 18 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1422 | stream_monitor_load_stat_96point | 1895a | Reader | vnode | 19 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1423 | stream_monitor_load_stat_96point | 1895b | Reader | vnode | 20 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1424 | stream_monitor_load_stat_96point | 1895c | Reader | vnode | 21 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1425 | stream_monitor_load_stat_96point | 1895d | Reader | vnode | 22 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1426 | stream_monitor_load_stat_96point | 1895e | Reader | vnode | 23 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1427 | stream_monitor_load_stat_96point | 1895f | Reader | vnode | 24 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1428 | stream_monitor_load_stat_96point | 18960 | Reader | vnode | 25 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1429 | stream_monitor_load_stat_96point | 18961 | Reader | vnode | 26 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1430 | stream_monitor_load_stat_96point | 18962 | Reader | vnode | 27 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1431 | stream_monitor_load_stat_96point | 18963 | Reader | vnode | 28 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1432 | stream_monitor_load_stat_96point | 18964 | Reader | vnode | 29 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1433 | stream_monitor_load_stat_96point | 18965 | Reader | vnode | 30 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1434 | stream_monitor_load_stat_96point | 18966 | Reader | vnode | 31 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1435 | stream_monitor_load_stat_96point | 18967 | Reader | vnode | 32 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | 0 | NULL | NULL | 
1436 | stream_monitor_load_stat_96point | 18968 | Reader | vnode | 3 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1437 | stream_monitor_load_stat_96point | 18969 | Reader | vnode | 4 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1438 | stream_monitor_load_stat_96point | 1896a | Reader | vnode | 5 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1439 | stream_monitor_load_stat_96point | 1896b | Reader | vnode | 6 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1440 | stream_monitor_load_stat_96point | 1896c | Reader | vnode | 7 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1441 | stream_monitor_load_stat_96point | 1896d | Reader | vnode | 8 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1442 | stream_monitor_load_stat_96point | 1896e | Reader | vnode | 9 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1443 | stream_monitor_load_stat_96point | 1896f | Reader | vnode | 10 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1444 | stream_monitor_load_stat_96point | 18970 | Reader | vnode | 11 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1445 | stream_monitor_load_stat_96point | 18971 | Reader | vnode | 12 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1446 | stream_monitor_load_stat_96point | 18972 | Reader | vnode | 13 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1447 | stream_monitor_load_stat_96point | 18973 | Reader | vnode | 14 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1448 | stream_monitor_load_stat_96point | 18974 | Reader | vnode | 15 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1449 | stream_monitor_load_stat_96point | 18975 | Reader | vnode | 16 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1450 | stream_monitor_load_stat_96point | 18976 | Reader | vnode | 17 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1451 | stream_monitor_load_stat_96point | 18977 | Reader | vnode | 18 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1452 | stream_monitor_load_stat_96point | 18978 | Reader | vnode | 19 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1453 | stream_monitor_load_stat_96point | 18979 | Reader | vnode | 20 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1454 | stream_monitor_load_stat_96point | 1897a | Reader | vnode | 21 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1455 | stream_monitor_load_stat_96point | 1897b | Reader | vnode | 22 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1456 | stream_monitor_load_stat_96point | 1897c | Reader | vnode | 23 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1457 | stream_monitor_load_stat_96point | 1897d | Reader | vnode | 24 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1458 | stream_monitor_load_stat_96point | 1897e | Reader | vnode | 25 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1459 | stream_monitor_load_stat_96point | 1897f | Reader | vnode | 26 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1460 | stream_monitor_load_stat_96point | 18980 | Reader | vnode | 27 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1461 | stream_monitor_load_stat_96point | 18981 | Reader | vnode | 28 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1462 | stream_monitor_load_stat_96point | 18982 | Reader | vnode | 29 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1463 | stream_monitor_load_stat_96point | 18983 | Reader | vnode | 30 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1464 | stream_monitor_load_stat_96point | 18984 | Reader | vnode | 31 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1465 | stream_monitor_load_stat_96point | 18985 | Reader | vnode | 32 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1466 | stream_monitor_load_stat_96point | 18949 | Trigger | snode | 1 | Running | 2026-12-17 15:25:17.960 | 2026-12-21 16:36:18.469 | NULL | NULL | NULL | 
1467 | stream_monitor_load_stat_96point | 18986 | Runner | snode | 1 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
1468 | stream_monitor_load_stat_96point | 18987 | Runner | snode | 1 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
1469 | stream_monitor_load_stat_96point | 18988 | Runner | snode | 1 | Idle | NULL | 2026-12-21 16:36:18.469 | NULL | 0 | NULL | 
1470 | stream_energy_type_energy_stat_hour | 1898a | Reader | vnode | 3 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1471 | stream_energy_type_energy_stat_hour | 1898b | Reader | vnode | 4 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1472 | stream_energy_type_energy_stat_hour | 1898c | Reader | vnode | 5 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1473 | stream_energy_type_energy_stat_hour | 1898d | Reader | vnode | 6 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1474 | stream_energy_type_energy_stat_hour | 1898e | Reader | vnode | 7 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1475 | stream_energy_type_energy_stat_hour | 1898f | Reader | vnode | 8 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1476 | stream_energy_type_energy_stat_hour | 18990 | Reader | vnode | 9 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1477 | stream_energy_type_energy_stat_hour | 18991 | Reader | vnode | 10 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1478 | stream_energy_type_energy_stat_hour | 18992 | Reader | vnode | 11 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1479 | stream_energy_type_energy_stat_hour | 18993 | Reader | vnode | 12 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1480 | stream_energy_type_energy_stat_hour | 18994 | Reader | vnode | 13 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1481 | stream_energy_type_energy_stat_hour | 18995 | Reader | vnode | 14 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.13333333333333333 | NULL | NULL | 
1482 | stream_energy_type_energy_stat_hour | 18996 | Reader | vnode | 15 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1483 | stream_energy_type_energy_stat_hour | 18997 | Reader | vnode | 16 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1484 | stream_energy_type_energy_stat_hour | 18998 | Reader | vnode | 17 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1485 | stream_energy_type_energy_stat_hour | 18999 | Reader | vnode | 18 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1486 | stream_energy_type_energy_stat_hour | 1899a | Reader | vnode | 19 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1487 | stream_energy_type_energy_stat_hour | 1899b | Reader | vnode | 20 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0.13333333333333333 | NULL | NULL | 
1488 | stream_energy_type_energy_stat_hour | 1899c | Reader | vnode | 21 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1489 | stream_energy_type_energy_stat_hour | 1899d | Reader | vnode | 22 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1490 | stream_energy_type_energy_stat_hour | 1899e | Reader | vnode | 23 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1491 | stream_energy_type_energy_stat_hour | 1899f | Reader | vnode | 24 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1492 | stream_energy_type_energy_stat_hour | 189a0 | Reader | vnode | 25 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1493 | stream_energy_type_energy_stat_hour | 189a1 | Reader | vnode | 26 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1494 | stream_energy_type_energy_stat_hour | 189a2 | Reader | vnode | 27 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1495 | stream_energy_type_energy_stat_hour | 189a3 | Reader | vnode | 28 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1496 | stream_energy_type_energy_stat_hour | 189a4 | Reader | vnode | 29 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1497 | stream_energy_type_energy_stat_hour | 189a5 | Reader | vnode | 30 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1498 | stream_energy_type_energy_stat_hour | 189a6 | Reader | vnode | 31 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0.06666666666666667 | NULL | NULL | 
1499 | stream_energy_type_energy_stat_hour | 189a7 | Reader | vnode | 32 | Running | 2026-12-17 15:25:22.194 | 2026-12-21 16:36:19.680 | 0 | NULL | NULL | 
1500 | stream_energy_type_energy_stat_hour | 189a8 | Reader | vnode | 3 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1501 | stream_energy_type_energy_stat_hour | 189a9 | Reader | vnode | 4 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1502 | stream_energy_type_energy_stat_hour | 189aa | Reader | vnode | 5 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1503 | stream_energy_type_energy_stat_hour | 189ab | Reader | vnode | 6 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1504 | stream_energy_type_energy_stat_hour | 189ac | Reader | vnode | 7 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1505 | stream_energy_type_energy_stat_hour | 189ad | Reader | vnode | 8 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1506 | stream_energy_type_energy_stat_hour | 189ae | Reader | vnode | 9 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1507 | stream_energy_type_energy_stat_hour | 189af | Reader | vnode | 10 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1508 | stream_energy_type_energy_stat_hour | 189b0 | Reader | vnode | 11 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1509 | stream_energy_type_energy_stat_hour | 189b1 | Reader | vnode | 12 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1510 | stream_energy_type_energy_stat_hour | 189b2 | Reader | vnode | 13 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1511 | stream_energy_type_energy_stat_hour | 189b3 | Reader | vnode | 14 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1512 | stream_energy_type_energy_stat_hour | 189b4 | Reader | vnode | 15 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1513 | stream_energy_type_energy_stat_hour | 189b5 | Reader | vnode | 16 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1514 | stream_energy_type_energy_stat_hour | 189b6 | Reader | vnode | 17 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1515 | stream_energy_type_energy_stat_hour | 189b7 | Reader | vnode | 18 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1516 | stream_energy_type_energy_stat_hour | 189b8 | Reader | vnode | 19 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1517 | stream_energy_type_energy_stat_hour | 189b9 | Reader | vnode | 20 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1518 | stream_energy_type_energy_stat_hour | 189ba | Reader | vnode | 21 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1519 | stream_energy_type_energy_stat_hour | 189bb | Reader | vnode | 22 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1520 | stream_energy_type_energy_stat_hour | 189bc | Reader | vnode | 23 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1521 | stream_energy_type_energy_stat_hour | 189bd | Reader | vnode | 24 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1522 | stream_energy_type_energy_stat_hour | 189be | Reader | vnode | 25 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1523 | stream_energy_type_energy_stat_hour | 189bf | Reader | vnode | 26 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1524 | stream_energy_type_energy_stat_hour | 189c0 | Reader | vnode | 27 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1525 | stream_energy_type_energy_stat_hour | 189c1 | Reader | vnode | 28 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1526 | stream_energy_type_energy_stat_hour | 189c2 | Reader | vnode | 29 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1527 | stream_energy_type_energy_stat_hour | 189c3 | Reader | vnode | 30 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1528 | stream_energy_type_energy_stat_hour | 189c4 | Reader | vnode | 31 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1529 | stream_energy_type_energy_stat_hour | 189c5 | Reader | vnode | 32 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1530 | stream_energy_type_energy_stat_hour | 18989 | Trigger | snode | 1 | Running | 2026-12-17 15:25:19.169 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1531 | stream_energy_type_energy_stat_hour | 189c6 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1532 | stream_energy_type_energy_stat_hour | 189c7 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1533 | stream_energy_type_energy_stat_hour | 189c8 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1534 | stream_energy_type_energy_stat_hour | 189c9 | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1535 | stream_energy_type_energy_stat_hour | 189ca | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1536 | stream_energy_type_energy_stat_hour | 189cb | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1537 | stream_energy_type_energy_stat_hour | 189cc | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1538 | stream_energy_type_energy_stat_hour | 189cd | Runner | snode | 1 | Running | 2026-12-17 15:29:36.295 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1539 | stream_energy_type_energy_stat_hour | 189ce | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1540 | stream_energy_type_energy_stat_hour | 189cf | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1541 | stream_energy_type_energy_stat_hour | 189d0 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1542 | stream_energy_type_energy_stat_hour | 189d1 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1543 | stream_energy_type_energy_stat_hour | 189d2 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1544 | stream_energy_type_energy_stat_hour | 189d3 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1545 | stream_energy_type_energy_stat_hour | 189d4 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1546 | stream_energy_type_energy_stat_hour | 189d5 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1547 | stream_energy_type_energy_stat_hour | 189d6 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1548 | stream_energy_type_energy_stat_hour | 189d7 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1549 | stream_energy_type_energy_stat_hour | 189d8 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1550 | stream_energy_type_energy_stat_hour | 189d9 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1551 | stream_energy_type_energy_stat_hour | 189da | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1552 | stream_energy_type_energy_stat_hour | 189db | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1553 | stream_energy_type_energy_stat_hour | 189dc | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1554 | stream_energy_type_energy_stat_hour | 189dd | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1555 | stream_energy_type_energy_stat_hour | 189de | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1556 | stream_energy_type_energy_stat_hour | 189df | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1557 | stream_energy_type_energy_stat_hour | 189e0 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1558 | stream_energy_type_energy_stat_hour | 189e1 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1559 | stream_energy_type_energy_stat_hour | 189e2 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1560 | stream_energy_type_energy_stat_hour | 189e3 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1561 | stream_energy_type_energy_stat_hour | 189e4 | Runner | snode | 1 | Running | 2026-12-17 15:29:33.269 | 2026-12-21 16:36:19.680 | NULL | 0.26666666666666666 | 109887.57483333333 | 
1562 | stream_energy_type_energy_stat_hour | 189e5 | Runner | snode | 1 | Running | 2026-12-17 15:42:12.544 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1563 | stream_energy_type_energy_stat_hour | 189e6 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1564 | stream_energy_type_energy_stat_hour | 189e7 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1565 | stream_energy_type_energy_stat_hour | 189e8 | Runner | snode | 1 | Running | 2026-12-17 15:42:06.494 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1566 | stream_energy_type_energy_stat_hour | 189e9 | Runner | snode | 1 | Running | 2026-12-17 15:42:06.494 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1567 | stream_energy_type_energy_stat_hour | 189ea | Runner | snode | 1 | Running | 2026-12-17 15:41:54.394 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1568 | stream_energy_type_energy_stat_hour | 189eb | Runner | snode | 1 | Running | 2026-12-17 15:41:51.370 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1569 | stream_energy_type_energy_stat_hour | 189ec | Runner | snode | 1 | Running | 2026-12-17 15:41:48.344 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1570 | stream_energy_type_energy_stat_hour | 189ed | Runner | snode | 1 | Running | 2026-12-17 15:41:45.319 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1571 | stream_energy_type_energy_stat_hour | 189ee | Runner | snode | 1 | Running | 2026-12-17 15:41:42.294 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1572 | stream_energy_type_energy_stat_hour | 189ef | Runner | snode | 1 | Running | 2026-12-17 15:41:39.270 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1573 | stream_energy_type_energy_stat_hour | 189f0 | Runner | snode | 1 | Running | 2026-12-17 15:41:33.219 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1574 | stream_energy_type_energy_stat_hour | 189f1 | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1575 | stream_energy_type_energy_stat_hour | 189f2 | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1576 | stream_energy_type_energy_stat_hour | 189f3 | Runner | snode | 1 | Running | 2026-12-17 15:41:12.044 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1577 | stream_energy_type_energy_stat_hour | 189f4 | Runner | snode | 1 | Running | 2026-12-17 15:41:05.995 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1578 | stream_energy_type_energy_stat_hour | 189f5 | Runner | snode | 1 | Running | 2026-12-17 15:41:05.995 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1579 | stream_energy_type_energy_stat_hour | 189f6 | Runner | snode | 1 | Running | 2026-12-17 15:41:02.969 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1580 | stream_energy_type_energy_stat_hour | 189f7 | Runner | snode | 1 | Running | 2026-12-17 15:40:35.747 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1581 | stream_energy_type_energy_stat_hour | 189f8 | Runner | snode | 1 | Running | 2026-12-17 15:40:26.669 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1582 | stream_energy_type_energy_stat_hour | 189f9 | Runner | snode | 1 | Running | 2026-12-17 15:40:26.669 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1583 | stream_energy_type_energy_stat_hour | 189fa | Runner | snode | 1 | Running | 2026-12-17 15:40:14.569 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1584 | stream_energy_type_energy_stat_hour | 189fb | Runner | snode | 1 | Running | 2026-12-17 15:40:11.544 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1585 | stream_energy_type_energy_stat_hour | 189fc | Runner | snode | 1 | Running | 2026-12-17 15:39:56.420 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1586 | stream_energy_type_energy_stat_hour | 189fd | Runner | snode | 1 | Running | 2026-12-17 15:39:20.120 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1587 | stream_energy_type_energy_stat_hour | 189fe | Runner | snode | 1 | Running | 2026-12-17 15:39:17.094 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1588 | stream_energy_type_energy_stat_hour | 189ff | Runner | snode | 1 | Running | 2026-12-17 15:39:14.070 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1589 | stream_energy_type_energy_stat_hour | 18a00 | Runner | snode | 1 | Running | 2026-12-17 15:39:14.070 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1590 | stream_energy_type_energy_stat_hour | 18a01 | Runner | snode | 1 | Running | 2026-12-17 15:38:04.499 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1591 | stream_energy_type_energy_stat_hour | 18a02 | Runner | snode | 1 | Running | 2026-12-17 15:37:52.400 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1592 | stream_energy_type_energy_stat_hour | 18a03 | Runner | snode | 1 | Running | 2026-12-17 15:37:52.400 | 2026-12-21 16:36:19.680 | NULL | 6.966666666666667 | 105482.78907894736 | 
1593 | stream_energy_type_energy_stat_hour | 18a04 | Runner | snode | 1 | Running | 2026-12-17 15:42:57.920 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1594 | stream_energy_type_energy_stat_hour | 18a05 | Runner | snode | 1 | Running | 2026-12-17 15:42:54.895 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1595 | stream_energy_type_energy_stat_hour | 18a06 | Runner | snode | 1 | Running | 2026-12-17 15:42:45.819 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1596 | stream_energy_type_energy_stat_hour | 18a07 | Runner | snode | 1 | Running | 2026-12-17 15:42:33.719 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1597 | stream_energy_type_energy_stat_hour | 18a08 | Runner | snode | 1 | Running | 2026-12-17 15:42:33.719 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1598 | stream_energy_type_energy_stat_hour | 18a09 | Runner | snode | 1 | Running | 2026-12-17 15:42:30.694 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1599 | stream_energy_type_energy_stat_hour | 18a0a | Runner | snode | 1 | Running | 2026-12-17 15:42:24.644 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1600 | stream_energy_type_energy_stat_hour | 18a0b | Runner | snode | 1 | Running | 2026-12-17 15:42:24.644 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1601 | stream_energy_type_energy_stat_hour | 18a0c | Runner | snode | 1 | Running | 2026-12-17 15:42:15.569 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1602 | stream_energy_type_energy_stat_hour | 18a0d | Runner | snode | 1 | Running | 2026-12-17 15:42:15.569 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1603 | stream_energy_type_energy_stat_hour | 18a0e | Runner | snode | 1 | Running | 2026-12-17 15:42:12.544 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1604 | stream_energy_type_energy_stat_hour | 18a0f | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1605 | stream_energy_type_energy_stat_hour | 18a10 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1606 | stream_energy_type_energy_stat_hour | 18a11 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1607 | stream_energy_type_energy_stat_hour | 18a12 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1608 | stream_energy_type_energy_stat_hour | 18a13 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1609 | stream_energy_type_energy_stat_hour | 18a14 | Runner | snode | 1 | Running | 2026-12-17 15:42:09.519 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1610 | stream_energy_type_energy_stat_hour | 18a15 | Runner | snode | 1 | Running | 2026-12-17 15:42:03.470 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1611 | stream_energy_type_energy_stat_hour | 18a16 | Runner | snode | 1 | Running | 2026-12-17 15:41:51.370 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1612 | stream_energy_type_energy_stat_hour | 18a17 | Runner | snode | 1 | Running | 2026-12-17 15:41:51.370 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1613 | stream_energy_type_energy_stat_hour | 18a18 | Runner | snode | 1 | Running | 2026-12-17 15:41:39.270 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1614 | stream_energy_type_energy_stat_hour | 18a19 | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1615 | stream_energy_type_energy_stat_hour | 18a1a | Runner | snode | 1 | Running | 2026-12-17 15:41:24.145 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1616 | stream_energy_type_energy_stat_hour | 18a1b | Runner | snode | 1 | Running | 2026-12-17 15:41:05.995 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1617 | stream_energy_type_energy_stat_hour | 18a1c | Runner | snode | 1 | Running | 2026-12-17 15:40:44.820 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1618 | stream_energy_type_energy_stat_hour | 18a1d | Runner | snode | 1 | Running | 2026-12-17 15:40:35.747 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1619 | stream_energy_type_energy_stat_hour | 18a1e | Runner | snode | 1 | Running | 2026-12-17 15:40:29.694 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1620 | stream_energy_type_energy_stat_hour | 18a1f | Runner | snode | 1 | Running | 2026-12-17 15:40:26.669 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1621 | stream_energy_type_energy_stat_hour | 18a20 | Runner | snode | 1 | Running | 2026-12-17 15:39:53.395 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1622 | stream_energy_type_energy_stat_hour | 18a21 | Runner | snode | 1 | Running | 2026-12-17 15:39:50.369 | 2026-12-21 16:36:19.680 | NULL | NULL | NULL | 
1623 | stream_energy_type_energy_stat_hour | 18a22 | Runner | snode | 1 | Running | 2026-12-17 15:39:50.369 | 2026-12-21 16:36:19.680 | NULL | 0 | NULL | 
1624 | stream_monitor_energy_diff_hour | 1907e | Reader | vnode | 3 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1625 | stream_monitor_energy_diff_hour | 1907f | Reader | vnode | 4 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1626 | stream_monitor_energy_diff_hour | 19080 | Reader | vnode | 5 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1627 | stream_monitor_energy_diff_hour | 19081 | Reader | vnode | 6 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1628 | stream_monitor_energy_diff_hour | 19082 | Reader | vnode | 7 | Running | 2026-12-20 14:12:47.625 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1629 | stream_monitor_energy_diff_hour | 19083 | Reader | vnode | 8 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1630 | stream_monitor_energy_diff_hour | 19084 | Reader | vnode | 9 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1631 | stream_monitor_energy_diff_hour | 19085 | Reader | vnode | 10 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1632 | stream_monitor_energy_diff_hour | 19086 | Reader | vnode | 11 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1633 | stream_monitor_energy_diff_hour | 19087 | Reader | vnode | 12 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1634 | stream_monitor_energy_diff_hour | 19088 | Reader | vnode | 13 | Running | 2026-12-20 14:12:50.650 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1635 | stream_monitor_energy_diff_hour | 19089 | Reader | vnode | 14 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1636 | stream_monitor_energy_diff_hour | 1908a | Reader | vnode | 15 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1637 | stream_monitor_energy_diff_hour | 1908b | Reader | vnode | 16 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 3.6 | NULL | NULL | 
1638 | stream_monitor_energy_diff_hour | 1908c | Reader | vnode | 17 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1639 | stream_monitor_energy_diff_hour | 1908d | Reader | vnode | 18 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1640 | stream_monitor_energy_diff_hour | 1908e | Reader | vnode | 19 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1641 | stream_monitor_energy_diff_hour | 1908f | Reader | vnode | 20 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1642 | stream_monitor_energy_diff_hour | 19090 | Reader | vnode | 21 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1643 | stream_monitor_energy_diff_hour | 19091 | Reader | vnode | 22 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1644 | stream_monitor_energy_diff_hour | 19092 | Reader | vnode | 23 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1645 | stream_monitor_energy_diff_hour | 19093 | Reader | vnode | 24 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 7.85 | NULL | NULL | 
1646 | stream_monitor_energy_diff_hour | 19094 | Reader | vnode | 25 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1647 | stream_monitor_energy_diff_hour | 19095 | Reader | vnode | 26 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1648 | stream_monitor_energy_diff_hour | 19096 | Reader | vnode | 27 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1649 | stream_monitor_energy_diff_hour | 19097 | Reader | vnode | 28 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1650 | stream_monitor_energy_diff_hour | 19098 | Reader | vnode | 29 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1651 | stream_monitor_energy_diff_hour | 19099 | Reader | vnode | 30 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1652 | stream_monitor_energy_diff_hour | 1909a | Reader | vnode | 31 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1653 | stream_monitor_energy_diff_hour | 1909b | Reader | vnode | 32 | Running | 2026-12-20 14:12:56.700 | 2026-12-21 16:36:20.890 | 0 | NULL | NULL | 
1654 | stream_monitor_energy_diff_hour | 1909c | Reader | vnode | 3 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1655 | stream_monitor_energy_diff_hour | 1909d | Reader | vnode | 4 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1656 | stream_monitor_energy_diff_hour | 1909e | Reader | vnode | 5 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1657 | stream_monitor_energy_diff_hour | 1909f | Reader | vnode | 6 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1658 | stream_monitor_energy_diff_hour | 190a0 | Reader | vnode | 7 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1659 | stream_monitor_energy_diff_hour | 190a1 | Reader | vnode | 8 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1660 | stream_monitor_energy_diff_hour | 190a2 | Reader | vnode | 9 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1661 | stream_monitor_energy_diff_hour | 190a3 | Reader | vnode | 10 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1662 | stream_monitor_energy_diff_hour | 190a4 | Reader | vnode | 11 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1663 | stream_monitor_energy_diff_hour | 190a5 | Reader | vnode | 12 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1664 | stream_monitor_energy_diff_hour | 190a6 | Reader | vnode | 13 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1665 | stream_monitor_energy_diff_hour | 190a7 | Reader | vnode | 14 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1666 | stream_monitor_energy_diff_hour | 190a8 | Reader | vnode | 15 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1667 | stream_monitor_energy_diff_hour | 190a9 | Reader | vnode | 16 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1668 | stream_monitor_energy_diff_hour | 190aa | Reader | vnode | 17 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1669 | stream_monitor_energy_diff_hour | 190ab | Reader | vnode | 18 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1670 | stream_monitor_energy_diff_hour | 190ac | Reader | vnode | 19 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1671 | stream_monitor_energy_diff_hour | 190ad | Reader | vnode | 20 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1672 | stream_monitor_energy_diff_hour | 190ae | Reader | vnode | 21 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1673 | stream_monitor_energy_diff_hour | 190af | Reader | vnode | 22 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1674 | stream_monitor_energy_diff_hour | 190b0 | Reader | vnode | 23 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1675 | stream_monitor_energy_diff_hour | 190b1 | Reader | vnode | 24 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1676 | stream_monitor_energy_diff_hour | 190b2 | Reader | vnode | 25 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1677 | stream_monitor_energy_diff_hour | 190b3 | Reader | vnode | 26 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1678 | stream_monitor_energy_diff_hour | 190b4 | Reader | vnode | 27 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1679 | stream_monitor_energy_diff_hour | 190b5 | Reader | vnode | 28 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1680 | stream_monitor_energy_diff_hour | 190b6 | Reader | vnode | 29 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1681 | stream_monitor_energy_diff_hour | 190b7 | Reader | vnode | 30 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1682 | stream_monitor_energy_diff_hour | 190b8 | Reader | vnode | 31 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1683 | stream_monitor_energy_diff_hour | 190b9 | Reader | vnode | 32 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1684 | stream_monitor_energy_diff_hour | 1907d | Trigger | snode | 1 | Running | 2026-12-20 14:12:44.600 | 2026-12-21 16:36:20.890 | NULL | NULL | NULL | 
1685 | stream_monitor_energy_diff_hour | 190ba | Runner | snode | 1 | Running | 2026-12-20 14:13:20.900 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
1686 | stream_monitor_energy_diff_hour | 190bb | Runner | snode | 1 | Running | 2026-12-20 14:13:23.925 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
1687 | stream_monitor_energy_diff_hour | 190bc | Runner | snode | 1 | Running | 2026-12-21 08:46:00.059 | 2026-12-21 16:36:20.890 | NULL | 0 | NULL | 
1688 | ```
1689 | 
1690 | ## 附录 任务数统计（从 9.2 的结果里数出来的）
1691 | 
1692 | | 流 | Trigger | Reader | Runner | 合计 |
1693 | |---|---|---|---|---|
1694 | | stream_device_energy_stat_hour_other | 1 | 60 | 93 | 154 |
1695 | | stream_dept_energy_stat_hour | 1 | 60 | 93 | 154 |
1696 | | stream_monitor_load_all_stat_min | 1 | 60 | 3 | 64 |
1697 | | stream_device_energy_stat_hour_cm | 1 | 60 | 93 | 154 |
1698 | | stream_station_energy_stat_hour | 1 | 60 | 93 | 154 |
1699 | | stream_monitor_load_stat_96point | 1 | 60 | 3 | 64 |
1700 | | stream_energy_type_energy_stat_hour | 1 | 60 | 93 | 154 |
1701 | | stream_monitor_energy_diff_hour | 1 | 60 | 3 | 64 |
1702 | | **合计** | 8 | 480 | 474 | **962** |
1703 | 
1704 | `extra_info` 是任务角色：Reader 分 `trigReader` 和 `calcReader`；Runner 有 `topRunner`，其余 Runner 的角色为空。`deploy_id` 是部署组编号，`task_idx` 是同一角色同一部署组里的序号。
1705 | 
1706 | | 流 | 类型 | 角色（extra_info） | deploy_id | 个数 | task_idx |
1707 | |---|---|---|---|---|---|
1708 | | stream_dept_energy_stat_hour | Reader | calcReader | 0 | 30 | 0~29 |
1709 | | stream_dept_energy_stat_hour | Reader | trigReader | 0 | 30 | 0~0 |
1710 | | stream_dept_energy_stat_hour | Runner | （空） | 0 | 30 | 0~0 |
1711 | | stream_dept_energy_stat_hour | Runner | （空） | 1 | 30 | 0~0 |
1712 | | stream_dept_energy_stat_hour | Runner | （空） | 2 | 30 | 0~0 |
1713 | | stream_dept_energy_stat_hour | Runner | topRunner | 0 | 1 | 0~0 |
1714 | | stream_dept_energy_stat_hour | Runner | topRunner | 1 | 1 | 0~0 |
1715 | | stream_dept_energy_stat_hour | Runner | topRunner | 2 | 1 | 0~0 |
1716 | | stream_dept_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 |
1717 | | stream_device_energy_stat_hour_cm | Reader | calcReader | 0 | 30 | 0~29 |
1718 | | stream_device_energy_stat_hour_cm | Reader | trigReader | 0 | 30 | 0~0 |
1719 | | stream_device_energy_stat_hour_cm | Runner | （空） | 0 | 30 | 0~0 |
1720 | | stream_device_energy_stat_hour_cm | Runner | （空） | 1 | 30 | 0~0 |
1721 | | stream_device_energy_stat_hour_cm | Runner | （空） | 2 | 30 | 0~0 |
1722 | | stream_device_energy_stat_hour_cm | Runner | topRunner | 0 | 1 | 0~0 |
1723 | | stream_device_energy_stat_hour_cm | Runner | topRunner | 1 | 1 | 0~0 |
1724 | | stream_device_energy_stat_hour_cm | Runner | topRunner | 2 | 1 | 0~0 |
1725 | | stream_device_energy_stat_hour_cm | Trigger | （空） | 0 | 1 | 0~0 |
1726 | | stream_device_energy_stat_hour_other | Reader | calcReader | 0 | 30 | 0~29 |
1727 | | stream_device_energy_stat_hour_other | Reader | trigReader | 0 | 30 | 0~0 |
1728 | | stream_device_energy_stat_hour_other | Runner | （空） | 0 | 30 | 0~0 |
1729 | | stream_device_energy_stat_hour_other | Runner | （空） | 1 | 30 | 0~0 |
1730 | | stream_device_energy_stat_hour_other | Runner | （空） | 2 | 30 | 0~0 |
1731 | | stream_device_energy_stat_hour_other | Runner | topRunner | 0 | 1 | 0~0 |
1732 | | stream_device_energy_stat_hour_other | Runner | topRunner | 1 | 1 | 0~0 |
1733 | | stream_device_energy_stat_hour_other | Runner | topRunner | 2 | 1 | 0~0 |
1734 | | stream_device_energy_stat_hour_other | Trigger | （空） | 0 | 1 | 0~0 |
1735 | | stream_energy_type_energy_stat_hour | Reader | calcReader | 0 | 30 | 0~29 |
1736 | | stream_energy_type_energy_stat_hour | Reader | trigReader | 0 | 30 | 0~0 |
1737 | | stream_energy_type_energy_stat_hour | Runner | （空） | 0 | 30 | 0~0 |
1738 | | stream_energy_type_energy_stat_hour | Runner | （空） | 1 | 30 | 0~0 |
1739 | | stream_energy_type_energy_stat_hour | Runner | （空） | 2 | 30 | 0~0 |
1740 | | stream_energy_type_energy_stat_hour | Runner | topRunner | 0 | 1 | 0~0 |
1741 | | stream_energy_type_energy_stat_hour | Runner | topRunner | 1 | 1 | 0~0 |
1742 | | stream_energy_type_energy_stat_hour | Runner | topRunner | 2 | 1 | 0~0 |
1743 | | stream_energy_type_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 |
1744 | | stream_monitor_energy_diff_hour | Reader | calcReader | 0 | 30 | 0~29 |
1745 | | stream_monitor_energy_diff_hour | Reader | trigReader | 0 | 30 | 0~0 |
1746 | | stream_monitor_energy_diff_hour | Runner | topRunner | 0 | 1 | 0~0 |
1747 | | stream_monitor_energy_diff_hour | Runner | topRunner | 1 | 1 | 0~0 |
1748 | | stream_monitor_energy_diff_hour | Runner | topRunner | 2 | 1 | 0~0 |
1749 | | stream_monitor_energy_diff_hour | Trigger | （空） | 0 | 1 | 0~0 |
1750 | | stream_monitor_load_all_stat_min | Reader | calcReader | 0 | 30 | 0~29 |
1751 | | stream_monitor_load_all_stat_min | Reader | trigReader | 0 | 30 | 0~0 |
1752 | | stream_monitor_load_all_stat_min | Runner | topRunner | 0 | 1 | 0~0 |
1753 | | stream_monitor_load_all_stat_min | Runner | topRunner | 1 | 1 | 0~0 |
1754 | | stream_monitor_load_all_stat_min | Runner | topRunner | 2 | 1 | 0~0 |
1755 | | stream_monitor_load_all_stat_min | Trigger | （空） | 0 | 1 | 0~0 |
1756 | | stream_monitor_load_stat_96point | Reader | calcReader | 0 | 30 | 0~29 |
1757 | | stream_monitor_load_stat_96point | Reader | trigReader | 0 | 30 | 0~0 |
1758 | | stream_monitor_load_stat_96point | Runner | topRunner | 0 | 1 | 0~0 |
1759 | | stream_monitor_load_stat_96point | Runner | topRunner | 1 | 1 | 0~0 |
1760 | | stream_monitor_load_stat_96point | Runner | topRunner | 2 | 1 | 0~0 |
1761 | | stream_monitor_load_stat_96point | Trigger | （空） | 0 | 1 | 0~0 |
1762 | | stream_station_energy_stat_hour | Reader | calcReader | 0 | 30 | 0~29 |
1763 | | stream_station_energy_stat_hour | Reader | trigReader | 0 | 30 | 0~0 |
1764 | | stream_station_energy_stat_hour | Runner | （空） | 0 | 30 | 0~0 |
1765 | | stream_station_energy_stat_hour | Runner | （空） | 1 | 30 | 0~0 |
1766 | | stream_station_energy_stat_hour | Runner | （空） | 2 | 30 | 0~0 |
1767 | | stream_station_energy_stat_hour | Runner | topRunner | 0 | 1 | 0~0 |
1768 | | stream_station_energy_stat_hour | Runner | topRunner | 1 | 1 | 0~0 |
1769 | | stream_station_energy_stat_hour | Runner | topRunner | 2 | 1 | 0~0 |
1770 | | stream_station_energy_stat_hour | Trigger | （空） | 0 | 1 | 0~0 |
1771 | 

<!-- 原文结束：第 1771 行 -->
