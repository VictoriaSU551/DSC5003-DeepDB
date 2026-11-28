# JOB-light query timings from 27 October 2026

The local PostgreSQL 16.15 audit verified exact counts for all 70 queries (IDs 0–69). The original SQL completed for 69 queries. ID 59 completed using an equivalent grouped count. During retries the database settings changed. A benchmark that repeats all 70 original queries under one configuration is still outstanding.

- [Final successful executions](truth_counts.csv) gives one row per query, including elapsed seconds, the timeout limit, counts, the original SQL and the SQL actually executed. The `seconds` field covers only the successful attempt.
- [All 76 attempts](attempts.csv) lists each execution in log order, including the phase, SQL form, elapsed seconds, timeout limit and outcome. `MATCH` means the count matched the official reference. The error categories summarize the [original database logs](../evidence/logs/database.log.gz).

## Timing results

Of the 69 successful original statements, 48 finished within 12 seconds and 21 took longer. Query 59 has no completed original-SQL runtime. Its equivalent rewrite took **9.074618 s**. Including that rewrite gives 49 successful attempts within 12 seconds and 21 above 12 seconds. These are retrospective counts from a run with higher timeout limits.

The 76 attempts yielded 70 matches, 3 timeouts and 3 errors. The following IDs had timeout attempts.

| Query ID | Original SQL outcome | Successful execution |
| ---: | --- | --- |
| 57 | Timed out at the 120 s limit, then completed | Original SQL, 97.865735 s |
| 59 | Timed out at the 600 s limit and also encountered a temporary-file limit and connection errors | Grouped rewrite, 9.074618 s |
| 60 | Timed out at the 120 s limit, then completed | Original SQL, 45.399612 s |

The initial phase used a 120 s first-attempt limit, a 600 s retry limit, zero parallel workers per gather, 32 MB work memory and a 4 GB temporary-file limit. Later retries used up to 2 workers per gather, 64 MB work memory, a 16 GB temporary-file limit and disabled nested loops. Their timeout limits were 600 or 900 s. ID 59's attempt with a 900 s limit ended in a connection error after 56.142103 s. The final rewrite used a 600 s limit. Elapsed time includes time spent waiting for cancellation or an error.

## Cardinality accuracy on the same 70 queries

The two DeepDB configurations use one million samples per model and seed 1. The values below use the stored [predictions](../predictions.csv) and verified row counts, including query 59. For each query, Q-error is the larger of estimate / actual and actual / estimate. All counts and predictions in these three runs are positive. The median and linearly interpolated 95th percentile use all 70 queries. SQL execution times do not enter this calculation.

| Estimator | Median Q-error | P95 Q-error |
| --- | ---: | ---: |
| PostgreSQL | 8.6874 | 842.7846 |
| DeepDB relationship ensemble | 1.4997 | 6.9010 |
| DeepDB RDC ensemble | 1.3847 | 6.9630 |

## 中文说明

这两张表记录的是 10 月 27 日在同一台机器上的历史核验。70 条查询的计数全部与官方答案一致。原始 SQL 有 48 条在 12 秒内完成，21 条超过 12 秒。只有编号 59 的原始 SQL 没有成功完成，它的 9.074618 秒是等价改写的耗时。原始 SQL 出现过超时的编号是 57、59、60，其中 57、60 重试成功。

逐条成功耗时见 [truth_counts.csv](truth_counts.csv)，全部执行尝试见 [attempts.csv](attempts.csv)。重试期间更改过并行度、内存和超时上限，统一配置下重复测量全部 70 条原始 SQL 的工作仍待完成。上表的 Q-error 由预测行数和实际行数计算，与查询耗时分开统计。
