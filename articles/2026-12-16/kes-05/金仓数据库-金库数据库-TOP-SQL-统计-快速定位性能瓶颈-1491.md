# 金仓数据库｜金库数据库 TOP SQL 统计：快速定位性能瓶颈

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5b8ab4ed-1640-467e-93ef-b1879a728e36.webp)


你是否曾经历过这样的时刻：业务系统突然变慢，监控大屏上的 CPU 和内存曲线直线上升，但 DBA 盯着服务器资源却一头雾水？明明数据库配置看起来没问题，连接池也正常，为什么核心的查询就像被卡住的咽喉，导致前端页面加载超时、用户投诉不断？这种“慢”往往不是系统崩溃，而是隐藏在海量 SQL 请求中的几个“害群之马”在作祟。

在很多企业的运维日常中，最头疼的并非数据库无法启动，而是性能调优缺乏抓手。当面对成千上万条并发执行的 SQL 语句时，人工逐条排查无异于大海捞针。如果无法准确识别出执行时间最长、资源消耗最大的“TOP SQL”，所有的优化努力都可能像是在盲人摸象。今天，我们就来聊聊如何利用数据库内核提供的 <strong>TOP SQL 统计</strong> 能力，像拥有“透视眼”一样，快速锁定性能瓶颈，让优化有的放矢。

## 为什么我们需要 TOP SQL 统计？

在数据库的日常运行中，SQL 语句是驱动业务的核心引擎。然而，并非所有的 SQL 执行效率都一样。有的语句经过精心优化，毫秒级返回结果；而有的语句可能因为索引缺失、数据倾斜或执行计划不当，消耗了巨大的计算资源，导致数据库性能断崖式下跌。

<strong>TOP SQL 统计</strong>，本质上就是数据库内核提供的一种“黑匣子”数据记录机制。它不关注某一条 SQL 的瞬时执行结果，而是关注一组相似 SQL 在一段时间内的<strong>统计特征</strong>。

想象一下，如果你想知道某个十字路口哪个时间段最拥堵，你不会去记录每一辆通过汽车的车牌号，而是统计每小时通过的车辆总数、平均等待时间以及拥堵指数。TOP SQL 统计就是数据库的“交通监控摄像头”，它通过聚合统计，将海量的 SQL 执行数据浓缩为有限的几个关键指标。

在电科金仓（原人大金仓）的 KingbaseES 数据库系统中，这种统计能力主要通过 <strong>`kdb_stat_statements`</strong> 模块来实现。它记录了 SQL 语句级别执行情况的详细统计信息，帮助运维人员和开发者从宏观视角俯瞰数据库的性能健康状况。

## 深入理解 TOP SQL 统计的核心指标

要快速定位瓶颈，首先得读懂统计报表里的“语言”。TOP SQL 统计提供 SQL 语句级别执行情况的统计，其核心在于一组唯一标识和一组关键指标。

### 1. 唯一标识：谁在执行？

在 KingbaseES 中，每一条被统计的 SQL 语句通常由三个关键字段组成的组合键来唯一标识：

*   <strong>`userid`</strong>：执行该 SQL 的用户 ID。这有助于区分不同业务模块或不同应用账号的资源消耗。
*   <strong>`dbid`</strong>：数据库 ID。在多租户或共享数据库环境中，这能帮你快速定位是哪个库在“捣乱”。
*   <strong>`queryid`</strong>：查询 ID。这是最关键的一个字段，它代表 SQL 语句标准化后的结构指纹。无论 SQL 中的参数如何变化（如 `SELECT * FROM t WHERE id = 1` 和 `SELECT * FROM t WHERE id = 2`），只要 SQL 结构相同，它们的 `queryid` 就是相同的。这使得数据库可以将相同的 SQL 语句聚合统计，而不是将其视为成千上万条不同的语句。

### 2. 关键指标：消耗在哪里？

除了标识符，统计信息涵盖了 SQL 语句从解析到执行的各个阶段，主要包含以下几类关键指标：

*   <strong>调用次数</strong>：统计 SQL 执行的总次数（`calls`）。高频执行的 SQL 即使单次耗时短，累积的资源消耗也可能非常巨大。
*   <strong>时间消耗</strong>：
    *   <strong>`total_parse_time`</strong>：解析时间。SQL 文本被转化为内部数据结构的时间。
    *   <strong>`total_plan_time`</strong>：计划时间。优化器生成执行计划的时间。对于复杂查询，这一步可能耗时较长。
    *   <strong>`total_exec_time`</strong>：执行时间。这是最核心的指标，指 SQL 真正在 CPU 和 I/O 上消耗的时间。
*   <strong>资源消耗</strong>：包括 IO 块数（`shared_blks_hit`, `shared_blks_read` 等）和 IO 时间。这能直接反映 SQL 对磁盘和内存缓冲区的压力。

以电科金仓 KingbaseES 为例，通过启用 <strong>`kdb_stat_statements`</strong> 模块，可以清晰地展示这些维度。例如，通过查询 `total_exec_time`，你可以一眼看出哪些 SQL 是真正的“时间杀手”。

```sql
-- 在 KingbaseES 中查询 TOP SQL 的典型方式
SELECT userid, dbid, queryid, substr(query, 1, 50), total_parse_time, total_plan_time, total_exec_time
FROM kdb_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

这段 SQL 会返回执行时间最长的前 10 条 SQL 统计信息。通过观察 `total_exec_time` 的绝对值和相对占比，你可以迅速判断是少数几条慢 SQL 拖累了整体性能，还是大量中等耗时 SQL 的累积效应。

## 从统计到优化：技术原理与实战应用

有了数据，如何将其转化为优化行动？这需要理解数据库内核是如何捕捉这些数据的，以及如何结合其他工具进行深度分析。

### 内核视角：统计是如何生成的？

在数据库内核层面，当一条 SQL 语句被提交时，它会经历 <strong>解析（Parse）</strong>、<strong>规划（Plan）</strong> 和 <strong>执行（Execute）</strong> 三个阶段。

1.  <strong>解析阶段</strong>：数据库检查 SQL 语法，构建抽象语法树（AST）。`kdb_stat_statements` 会在此阶段记录解析耗时。
2.  <strong>规划阶段</strong>：查询优化器根据统计信息（如表大小、索引分布）选择最优的执行计划。如果优化器选择了错误的计划（例如全表扫描代替索引扫描），`plan_time` 可能不高，但后续的 `exec_time` 会极高。
3.  <strong>执行阶段</strong>：数据库引擎根据执行计划读取数据。这是资源消耗最大的阶段。内核会在此处累计 CPU 时间和 I/O 时间。

KingbaseES 通过拦截这些内核钩子（Hook），将统计信息累加到共享内存中的统计结构中。通常情况下，即使 SQL 执行失败，只要它进入了执行引擎，其部分统计信息（如解析和计划时间）也可能被记录，这为排查“为什么没执行完”提供了线索。

### 实战三步走：定位、分析、优化

在实际项目中，面对 TOP SQL 报表，建议遵循以下三步走策略：

<strong>第一步：锁定“十大恶人”</strong>

不要试图优化所有 SQL。首先，找出消耗资源最多的前 10% 的 SQL。

```sql
-- 找出总执行时间最长的 SQL
SELECT userid::regrole, dbid, query, total_exec_time
FROM kdb_stat_statements
ORDER BY total_exec_time DESC
LIMIT 5;

-- 找出单次平均执行时间最长的 SQL（可能是高频慢查询）
SELECT userid::regrole, dbid, query, total_exec_time / calls AS mean_exec_time
FROM kdb_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 5;
```

<strong>第二步：深入执行计划</strong>

找到可疑的 SQL 后，不能只看统计数字，必须看它的“行动路线”——执行计划。KingbaseES 提供了多种查看执行计划的方式：

*   <strong>使用 `EXPLAIN` 命令</strong>：这是最直接的调试方式。它可以查看指定 SQL 在当前 session 下的执行计划，帮助你了解数据库打算如何执行这条语句。
*   <strong>使用 `AUTO_EXPLAIN`</strong>：这是一个更强大的工具。它可以自动记录所有后台 SQL 语句的执行计划，并将其写入日志。对于难以复现的偶发性慢 SQL，`AUTO_EXPLAIN` 是捕捉“现场”的神器。

<strong>第三步：针对性优化</strong>

根据执行计划中的线索，采取相应措施：
*   如果显示 <strong>Seq Scan（全表扫描）</strong> 且数据量大，考虑添加或优化索引。
*   如果 <strong>Plan Time</strong> 占比过高，考虑简化 SQL 逻辑或更新统计信息（`ANALYZE` 表）。
*   如果 <strong>Exec Time</strong> 高且 IO 读取多，考虑引入缓存或优化数据访问模式。

在 KingbaseES 中，你可以结合金仓运维管理系统等智能运维工具，将 `kdb_stat_statements` 的数据可视化，实现从“被动查询”到“主动监控”的转变。

## 结语

TOP SQL 统计不是银弹，但它是性能优化的基石。通过理解 `kdb_stat_statements` 背后的统计原理，并结合 `EXPLAIN` 等工具深入分析，你可以将模糊的性能问题转化为具体的技术行动。记住，<strong>优化不是修修补补，而是基于数据的精准打击。</strong>

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
