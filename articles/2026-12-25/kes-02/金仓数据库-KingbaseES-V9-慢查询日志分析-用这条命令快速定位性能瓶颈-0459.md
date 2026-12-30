# 金仓数据库｜KingbaseES V9 慢查询日志分析：用这条命令快速定位性能瓶颈

生产数据库查询变慢时，你是否遇到过这样的困境：业务响应延迟明显增加，但生产环境严禁随意执行大量的诊断操作？你不敢直接在数据库里跑复杂的 `EXPLAIN` 或占用大量 CPU 的分析脚本，生怕加剧系统负载导致服务中断。这时候，<strong>被动式日志分析</strong>成为唯一安全且高效的定位手段。

通过开启特定的日志参数，让数据库自动记录“慢动作”，随后利用命令行工具或可视化报表进行事后复盘，是数据库运维中的标准动作。在金仓 KingbaseES V9 中，你只需配置一条关键命令，即可开启慢查询审计，配合 `kblogger` 工具，快速从海量日志中揪出性能瓶颈。

## 开启日志：定位慢查询的第一步

在 KingbaseES V9 中，开启慢查询日志并非通过复杂的 GUI 界面，而是通过修改核心配置文件或执行动态 SQL 命令来实现。这种设计符合传统 Unix/Linux 数据库的运维习惯，确保即使在无图形界面的服务器上也能完成配置。

<strong>关键命令</strong>是设置 `log_min_duration_statement` 参数。

这个参数的作用是设定一个阈值（单位为毫秒）。任何执行时间超过该阈值的 SQL 语句，都会被数据库系统自动记录到日志文件中。例如，将阈值设置为 1000 毫秒（1 秒），意味着所有超过 1 秒的查询都会被捕获。

```sql
-- 方法一：动态设置（需超级用户权限，即时生效，重启失效）
SET log_min_duration_statement = 1000;
SET log_statement = 'select';
```

或者，你也可以在 `kingbase.auto.conf` 配置文件中直接写入：

```ini
log_min_duration_statement = 1000
log_statement = 'select'
```

<strong>为什么选择 1000ms 作为起点？</strong>

这并非随意设定。对于大多数在线交易型业务（OLTP），单次查询应在毫秒级完成。如果一条查询耗时超过 1 秒，它很可能已经阻塞了其他事务，或者触发了全表扫描。将阈值设为 1000ms，既能过滤掉正常的微秒/毫秒级查询，避免日志文件爆炸，又能捕捉到那些真正影响用户体验的“慢动作”。

<strong>注意</strong>：`log_statement = 'select'` 确保只有查询语句和慢查询被记录，避免无关的系统日志干扰分析。配置完成后，数据库会立即开始记录超过阈值的 SQL 文本、执行耗时以及客户端连接信息。

## 工具赋能：从枯燥日志到可视化报表

日志记录只是第一步。面对动辄几百 MB 甚至几 GB 的纯文本日志文件，使用 `grep` 或 `awk` 手动统计不仅效率低下，还容易遗漏关键信息。金仓数据库内置了 `kblogger` 工具，专为解决这一痛点而生。

<strong>kblogger 是什么？</strong>

它是一款命令行工具，专门用于分析 KingbaseES 产生的大型日志文件，并将其转化为易于阅读的 HTML 图形化报告。无需额外安装复杂的第三方软件，它随数据库一同发布，开箱即用。

<strong>它能帮你看到什么？</strong>

通过运行 `kblogger`，你可以生成一份包含以下关键指标的报表：

1.  <strong>总体统计</strong>：连接数、会话数、检查点次数、临时文件生成量等。
2.  <strong>性能热点</strong>：占用时间最多的查询、最常见的查询类型。
3.  <strong>错误分析</strong>：最常见的错误代码及发生频率。
4.  <strong>时间分布</strong>：查询时间和会话时间的直方图，帮助你了解慢查询的时间分布规律。
5.  <strong>用户与应用画像</strong>：哪些用户或应用程序产生了最多的慢查询。

<strong>如何使用？</strong>

在终端中执行以下命令即可生成报告：

```bash
# 指定日志目录和输出报告路径
kblogger /opt/Kingbase/ES/V9/Server/data/sys_log /tmp/report.html
```

生成的 `report.html` 可以用任何现代浏览器打开。报告中，SQL 查询语句会被高亮显示，图表支持缩放和单独下载为 PNG 格式。这种可视化的方式，让 DBA 能够从宏观上把握数据库的健康状况，从微观上定位具体的慢 SQL。

<strong>重要提示</strong>：由于日志分析过程本身也会消耗 CPU 和 I/O 资源，且日志文件会持续增长，建议在分析完成后及时关闭日志追踪功能，或配置日志自动清理策略（如 `log_rotation_size` 和 `log_rotation_age`），防止磁盘空间耗尽。

## 深度优化：从定位到解决

定位到慢查询后，下一步是在测试环境中复现并优化。在 KingbaseES V9 中，你可以使用 `EXPLAIN ANALYZE` 命令来查看查询的执行计划。

<strong>案例：慢查询优化实录</strong>

假设通过 `kblogger` 报表发现，一条 `SELECT * FROM slow_log_test WHERE data LIKE '%abc%'` 的查询耗时高达 7663 毫秒，是 TOP 1 慢查询。

<strong>问题分析</strong>：

`LIKE '%abc%'` 这种前导通配符的查询，无法利用普通的 B-Tree 索引，导致数据库进行全表扫描。在数据量较大时，这种扫描会消耗大量的 I/O 和 CPU 时间。

<strong>解决方案</strong>：

1.  <strong>添加 GIN 索引</strong>：对于包含大量文本且需要模糊匹配的列，GIN（Generalized Inverted Index）索引是更合适的选择。

    ```sql
    CREATE INDEX idx_slow_log_data_gin ON slow_log_test USING gin (data gin_trgm_ops);
    ```

2.  <strong>验证效果</strong>：

    再次执行该查询，耗时从 7663 毫秒降至 608 毫秒，性能提升超过 10 倍。此时，该查询不再超过 1000ms 的阈值，日志中将不再出现该慢查询记录。

<strong>更高级的监控：sys_stat_statements</strong>

除了日志分析，金仓数据库还提供了一个强大的扩展模块 `sys_stat_statements`，用于实时监控和统计 SQL 执行情况。你可以通过查询系统视图，直接获取耗时最长的 SQL 及其 ID：

```sql
SELECT queryid AS sql_id, query, total_exec_time
FROM sys_stat_statements
ORDER BY total_exec_time DESC
LIMIT 5;
```

这种方式比分析日志更实时，适合用于日常的性能巡检。结合 `kblogger` 的日志回溯能力，你可以全面掌握数据库的性能演变趋势。

## 结语

在金仓 KingbaseES V9 中，慢查询日志分析并非复杂的黑魔法，而是一套标准化的运维流程：<strong>配置阈值 -> 日志记录 -> 工具可视化 -> 索引优化</strong>。通过 `log_min_duration_statement` 和 `kblogger` 的配合，你可以轻松定位性能瓶颈，保障业务的高效稳定运行。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
