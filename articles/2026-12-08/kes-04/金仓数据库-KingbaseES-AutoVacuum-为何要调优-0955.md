# 金仓数据库｜KingbaseES AutoVacuum 为何要调优

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否遇到过这样的场景：数据库平时运行平稳，但偶尔会在深夜或业务低峰期突然出现查询变慢，或者磁盘空间占用异常增长？对于负责数据库运维的同事来说，这往往不是硬件故障，也不是代码写错了，而是数据库内部在进行“大扫除”。

在 KingbaseES 数据库中，这个负责清理垃圾数据、回收空间的自动机制叫做 AutoVacuum（自动清理）。对于许多非技术人员甚至初级开发者来说，AutoVacuum 就像是一个默默无闻的后台管家，平时看不见摸不着，一旦它“罢工”或“干活太猛”，整个系统的体验就会大打折扣。

为什么我们要专门讨论 AutoVacuum 的调优？因为默认的“通用配置”并不能适应所有业务场景。如果不管不顾，可能会导致磁盘爆满、查询性能下降，甚至引发更严重的系统故障。本文旨在为你揭开 AutoVacuum 的面纱，解释它的工作原理，并提供在 KingbaseES 中对其进行合理调优的实用指南。

## 什么是 AutoVacuum：数据库的“大扫除”机制

要理解为什么要调优，首先得知道 AutoVacuum 到底是干什么的。

在 KingbaseES 数据库中，当你删除（DELETE）或更新（UPDATE）数据时，数据并没有真正从磁盘上消失。相反，它被标记为“过期”或“死亡”，但依然占用着存储空间。如果你不处理这些垃圾数据，数据库文件会越来越大，查询时需要扫描的数据量也会增加，导致速度变慢。

AutoVacuum 就是电科金仓（原人大金仓）提供的一个后台守护进程。它的主要任务有两个：

1.  <strong>清理垃圾数据</strong>：执行清理操作，释放被标记为死亡的数据所占用的空间。
2.  <strong>更新统计信息</strong>：通过 ANALYZE 命令，收集表中数据的分布情况。这些信息对查询优化器至关重要，能帮助 KingbaseES 选择最高效的执行计划。

<strong>AutoVacuum 的工作方式</strong>

它不是实时运行的，而是基于“阈值”触发的。当系统检测到某个表的修改量（插入、删除、更新）超过了预设的阈值，或者达到了一定的时间间隔，AutoVacuum 就会启动。

你可以把它想象成图书馆的图书管理员。读者借书（插入）、还书（删除）或换页（更新）时，管理员不会立刻把书架整理一遍。只有当某个区域的书籍混乱程度达到一定程度，或者到了固定的打扫时间，管理员才会去整理。

<strong>为什么默认配置不够用？</strong>

KingbaseES 的默认配置通常旨在适应大多数通用场景。但在实际业务中，每个系统的特点截然不同：

*   有的系统数据写入量极大，垃圾产生速度远超默认阈值，导致 AutoVacuum 来不及清理。
*   有的系统对实时性要求极高，不能容忍 AutoVacuum 在业务高峰期占用过多资源。
*   有的表数据量巨大，但修改频率低，默认的扫描策略可能效率不高。

因此，调优 AutoVacuum 的目的，就是让这位“图书管理员”的工作节奏，与你们业务的“书籍流动速度”相匹配。

## AutoVacuum 的工作原理与核心参数

在 KingbaseES 数据库中，AutoVacuum 的行为由一系列参数控制。理解这些参数，是调优的基础。

### 触发机制：何时开始打扫？

AutoVacuum 的触发主要依赖两个核心阈值：<strong>autovacuum_vacuum_threshold</strong> 和 <strong>autovacuum_analyze_threshold</strong>。

默认情况下，这两个值的基准是 50。这意味着，如果一个表的修改量（插入、删除、更新）超过 50 条，系统就会考虑启动清理。

但对于一个大表来说，50 条修改微不足道。KingbaseES 引入了一个比例机制：<strong>autovacuum_vacuum_cost_limit</strong> 和相关比例参数。实际上，系统会计算表大小的一定比例作为额外阈值。也就是说，实际触发阈值由基础阈值（如50）加上表行数的一定比例（默认比例系数为0.2）共同决定。

<strong>关键点</strong>：对于小表，50 条修改就能触发；对于千万级的大表，可能需要数百万条修改才会触发。如果业务是小批量高频更新，小表可能会频繁触发清理，造成资源浪费；如果业务是大批量更新，大表可能长期不触发，导致空间浪费。

### 资源控制：打扫时占用多少资源？

AutoVacuum 是一个后台进程，它不能抢走前台业务查询的资源。KingbaseES 通过以下参数控制其“力度”：

*   <strong>autovacuum_max_workers</strong>：最大工作进程数。默认通常为 3。如果同时需要清理的表很多，增加这个值可以提高并行清理效率。
*   <strong>autovacuum_vacuum_cost_limit</strong>：自动清理的成本限制。默认值为 -1，表示使用全局的 `vacuum_cost_limit` 值。这个参数限制了 AutoVacuum 在单位时间内可以执行的 I/O 操作成本。如果设置得太高，清理过程可能会影响业务查询速度；设置得太低，清理速度会很慢，垃圾数据堆积更久。
*   <strong>autovacuum_naptime</strong>：检查间隔。默认值为 1 分钟。系统每隔 1 分钟检查一次是否有表需要清理。

### 关键参数详解

在 KingbaseES 中，有几个参数对调优至关重要，它们存储在 `kingbase.conf` 配置文件中：

| 参数名 | 默认值 | 作用 |
| :--- | :--- | :--- |
| `autovacuum` | on | 是否开启自动清理功能。必须为 on。 |
| `autovacuum_vacuum_threshold` | 50 | 触发清理的最小修改行数。 |
| `autovacuum_analyze_threshold` | 50 | 触发统计信息更新的最小修改行数。 |
| `autovacuum_vacuum_cost_limit` | -1 | 清理操作的成本限制。-1 表示继承全局设置。 |
| `autovacuum_naptime` | 1min | AutoVacuum 启动器检查新任务的间隔时间。 |
| `log_autovacuum_min_duration` | -1 | 日志记录阈值。-1 表示不记录。设置为正数（如 200ms）可记录耗时超过该值的清理操作，便于排查问题。 |

<strong>注意</strong>：`log_autovacuum_min_duration` 设置为 0 会记录所有 AutoVacuum 动作，设置为 -1 则禁用日志。建议生产环境设置为 200ms 或 1000ms，以便监控长期运行的清理任务。

## 实际场景下的调优策略

调优不是盲目修改参数，而是基于业务特征进行针对性调整。以下是几种常见场景及对应的调优建议。

### 场景一：高并发写入，垃圾数据堆积快

<strong>问题表现</strong>：数据库日志中频繁出现 AutoVacuum 启动记录，磁盘空间增长迅速，查询性能偶尔下降。

<strong>原因分析</strong>：默认阈值（50 + 20%表大小）对于高写入表来说太低，导致 AutoVacuum 过于频繁，或者清理速度跟不上写入速度，垃圾数据在表中堆积。

<strong>调优策略</strong>：

1.  <strong>增加工作进程</strong>：如果服务器 CPU 资源充足，可以适当增加 `autovacuum_max_workers`，例如从 3 增加到 5 或 8，以并行处理多个表的清理任务。
2.  <strong>调整阈值</strong>：对于写入量极大的表，可以在表级别调整存储参数，或者在 `kingbase.conf` 中适当提高 `autovacuum_vacuum_threshold` 和 `autovacuum_analyze_threshold` 的比例系数。
3.  <strong>提高成本限制</strong>：适当提高 `autovacuum_vacuum_cost_limit`，让 AutoVacuum 在单位时间内做更多工作，加速垃圾清理。但需注意不要影响前台业务。

<strong>操作示例</strong>：
在 `kingbase.conf` 中修改：
可根据服务器资源适当增加 `autovacuum_max_workers` 至 5-8，并提高 `autovacuum_vacuum_cost_limit` 以加速清理，具体数值需根据服务器资源调整。

### 场景二：对实时性要求极高，不能容忍清理延迟

<strong>问题表现</strong>：业务查询对延迟非常敏感，但 AutoVacuum 在业务高峰期占用大量 I/O 和 CPU，导致查询响应时间变长。

<strong>原因分析</strong>：AutoVacuum 在高峰期与业务查询争抢资源。

<strong>调优策略</strong>：

1.  <strong>降低清理力度</strong>：降低 `autovacuum_vacuum_cost_limit`，让 AutoVacuum “慢下来”，优先保证前台业务。
2.  <strong>调整检查间隔</strong>：增加 `autovacuum_naptime`，例如改为 5 分钟或 10 分钟，减少 AutoVacuum 启动器频繁检查带来的开销。
3.  <strong>表级别隔离</strong>：对于关键业务表，可以在建表或修改表时设置存储参数，限制其 AutoVacuum 的频率或资源使用。

### 场景三：长事务与快照清理

<strong>问题表现</strong>：数据库中存在长事务，导致 AutoVacuum 无法清理某些“死亡”行，因为这些行可能被长事务的快照看到。

<strong>原因分析</strong>：KingbaseES 使用 MVCC（多版本并发控制），如果有一个长事务未提交，AutoVacuum 就不能删除该事务开始前修改过的行。

<strong>调优策略</strong>：

1.  <strong>监控长事务</strong>：使用 `log_autovacuum_min_duration` 监控清理过程，结合系统视图 `pg_stat_activity` 查找长事务。
2.  <strong>优化应用代码</strong>：从根本上解决长事务问题，避免事务长时间不提交。
3.  <strong>调整冻结阈值</strong>：KingbaseES 有防止事务 ID 回绕的机制（如 `autovacuum_freeze_max_age` 参数）。如果存在大量长事务，需确保 AutoVacuum 能正常清理这些行，防止因事务 ID 耗尽导致数据库只读。

### 场景四：分析型报表，数据更新少但查询多

<strong>问题表现</strong>：数据库中有大量只读或极少更新的报表数据表，但查询性能下降。

<strong>原因分析</strong>：AutoVacuum 不仅清理垃圾，还负责更新统计信息（ANALYZE）。如果统计信息过期，查询优化器可能选择错误的执行计划。

<strong>调优策略</strong>：

1.  <strong>确保统计信息及时更新</strong>：对于分析型表，即使没有数据修改，也可能需要定期手动或自动触发 ANALYZE。
2.  <strong>调整 analyze 阈值</strong>：可以针对特定表设置较低的 `autovacuum_analyze_threshold`，确保统计信息尽快更新。
3.  <strong>使用表级存储参数</strong>：KingbaseES 允许为单个表设置存储参数，覆盖全局配置。例如，为报表表设置更高的 `autovacuum_vacuum_threshold`，减少不必要的清理，同时保持 `autovacuum_analyze_threshold` 较低，确保统计信息新鲜。

## 如何验证调优效果

调优后，如何知道是否有效？

1.  <strong>查看日志</strong>：启用 `log_autovacuum_min_duration`，观察日志中 AutoVacuum 的执行频率和耗时。如果清理耗时过长，可能需要调整成本限制。
2.  <strong>监控系统视图</strong>：使用 `pg_stat_user_tables` 视图，查看 `n_dead_tup`（死亡行数）和 `last_vacuum`、`last_analyze` 字段。如果 `n_dead_tup` 持续高位不降，说明清理不及时。
3.  <strong>监控磁盘空间</strong>：观察数据库表空间的使用情况。如果空间增长平稳，说明清理机制工作正常。
4.  <strong>监控查询性能</strong>：对比调优前后的慢查询数量和执行时间。如果慢查询减少，说明统计信息更新和垃圾清理起到了积极作用。

<strong>重要提醒</strong>：调优是一个持续的过程。业务场景会变化，参数也需要随之调整。建议定期回顾 AutoVacuum 的运行状态，结合业务负载进行微调。

## 结语

KingbaseES 的 AutoVacuum 是数据库健康运行的基石。它不是一个可以“设置后就忘记”的功能，而是一个需要关注和维护的系统组件。通过理解其工作原理，并根据业务场景调整阈值、资源限制和检查间隔，你可以让数据库在高效清理垃圾数据和保证前台业务性能之间找到最佳平衡点。

对于电科金仓（原人大金仓）的用户来说，掌握 AutoVacuum 调优技巧，不仅能提升数据库的稳定性，还能延长硬件使用寿命，降低运维成本。希望本文的解析能帮助你更好地驾驭这一强大的后台机制。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准。不同版本或配置下，`autovacuum_vacuum_cost_limit` 的默认行为可能不同，请查阅对应版本手册。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
