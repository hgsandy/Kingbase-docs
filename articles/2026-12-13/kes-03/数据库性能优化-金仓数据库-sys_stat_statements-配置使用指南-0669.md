# 数据库性能优化：金仓数据库 sys_stat_statements 配置使用指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/77d93863-ea56-4628-8610-7b191005f039.webp)


你是否遇到过这样的场景：数据库突然变得响应缓慢，或者 CPU 占用率居高不下，但你打开监控面板，却发现只有几个孤立的慢查询记录，无法拼凑出全貌？

或者，你正在为一个关键业务模块进行性能调优，明明知道某些 SQL 语句执行效率低，却找不到它们在全局查询中的确切占比，只能靠“猜”来调整索引？

这种“盲人摸象”式的数据库运维，是许多开发者和 DBA 的痛点。在复杂的业务逻辑中，海量的 SQL 语句像流水一样经过数据库内核，如果只是盯着某一条慢查询修修补补，往往治标不治本。真正的高手，懂得从全局视角去审视数据库的“健康状况”。

今天，我们就来聊聊金仓数据库（KingbaseES）中一个至关重要的性能诊断利器——`sys_stat_statements` 插件。它将帮助你看清那些隐藏在海量数据背后的性能真相，从“凭感觉优化”走向“数据驱动优化”。

## 一、 为什么你需要全局视角的 SQL 统计？

在传统的数据库运维中，我们往往容易陷入一个误区：认为“慢查询日志”就是性能分析的全部。

慢查询日志（Slow Query Log）确实重要，但它有一个天然的缺陷：它通常只记录那些超过了设定阈值（比如 1 秒）的语句。对于执行时间在 100 毫秒到 1 秒之间的“中等性能”语句，慢查询日志往往视而不见。然而，正是这些看似“正常”但执行频率极高的语句，可能占据了数据库 80% 以上的资源消耗。

这就是行业通用的性能监控挑战：<strong>如何识别出那些“虽然单次不快，但总量巨大”的潜在瓶颈？</strong>

`sys_stat_statements` 插件正是为了解决这个问题而生。它不是简单的日志记录工具，而是一个服务器端的统计扩展。它会跟踪服务器上所有已执行 SQL 语句的详细统计信息，包括执行次数、总耗时、平均耗时、行数影响等。

通过它，你可以回答一个关键问题：<strong>“在整个系统运行过程中，究竟是哪几条 SQL 语句消耗了最多的资源？”</strong>

在金仓数据库中，`sys_stat_statements` 是内置的核心性能监控插件。从 V9 版本开始，该插件已深度集成，通常需要在数据库中执行 `CREATE EXTENSION sys_stat_statements;` 创建扩展，并在 `kingbase.conf` 中配置 `shared_preload_libraries` 后重启实例即可使用。它能够帮助 DBA 快速定位 TOP SQL，分析查询性能开销，是数据库优化、资源利用分析以及性能回归测试的基石。

## 二、 核心概念解析：从“单次查询”到“统计画像”

要理解 `sys_stat_statements`，我们可以把它想象成数据库的“黑匣子”或“飞行记录仪”。

普通的查询计划分析（Explain）告诉你某一条语句“打算”怎么执行，而 `sys_stat_statements` 告诉你这条语句“实际”执行了多少次，花了多少时间。

### 关键统计维度

当你在数据库中启用该插件后，它会收集以下维度的数据：

1.  <strong>调用次数（calls）</strong>：该 SQL 模式被执行的总次数。
2.  <strong>总耗时（total_time）</strong>：所有执行时间的总和。
3.  <strong>平均耗时（mean_time）</strong>：总耗时除以调用次数，反映单次执行的平均成本。
4.  <strong>行处理量（rows）</strong>：语句处理或返回的总行数。

### 四种视图，四种视角

金仓数据库的 `sys_stat_statements` 提供了四个核心视图，它们构成了一个完整的监控体系：

*   <strong>`sys_stat_statements`</strong>：<strong>顶层 SQL 统计</strong>。这是最常用的视图，展示所有顶层查询的统计信息。如果你只关心最外层的业务 SQL，看这个就够了。
*   <strong>`sys_stat_statements_all`</strong>：<strong>全量 SQL 统计</strong>。它不仅包含顶层查询，还包含子查询（子层）的统计信息。这对于分析复杂的嵌套查询或存储过程内部的 SQL 至关重要。
*   <strong>`sys_stat_statements_tree`</strong>：<strong>调用链关系展示</strong>。它以树状结构展示 SQL 之间的调用关系。例如，一个存储过程调用了另一个存储过程，层层嵌套，通过这个视图你可以清晰地看到调用链的拓扑结构。
*   <strong>`sys_stat_statements_leaf`</strong>：<strong>叶子节点 SQL 统计</strong>。它只展示最底层的、没有子调用的 SQL 语句。这有助于你剥离上层逻辑的干扰，直接定位到底层物理访问的真实成本。

<strong>通俗类比</strong>：
如果把数据库执行过程比作一次物流发货：
*   `sys_stat_statements` 看的是“总共发了多少单快递”（顶层业务）。
*   `sys_stat_statements_all` 看的是“每一单里包含的所有包裹”（包含子查询）。
*   `sys_stat_statements_tree` 看的是“物流分拣中心的层级关系”（调用链）。
*   `sys_stat_statements_leaf` 看的是“最后一公里快递员送出的具体包裹”（叶子节点）。

## 三、 深入分析：配置参数的技术原理

仅仅知道有哪些视图是不够的，真正的技术深度在于如何配置这些参数，以平衡“监控粒度”与“系统开销”。

`sys_stat_statements` 的核心配置参数主要在 `kingbase.conf` 文件中。理解这些参数的原理，是避免监控失效或性能损耗的关键。

### 1. 加载机制：`shared_preload_libraries`

```ini
# kingbase.conf
shared_preload_libraries = '..., sys_stat_statements'
```

<strong>技术原理</strong>：数据库内核在启动时，会预加载指定的共享库。`sys_stat_statements` 需要在共享内存中分配空间来存储统计信息。因此，它必须在数据库启动前加载，而不是在会话中动态创建。修改此参数后，必须重启数据库实例才能生效。

### 2. 容量控制：`sys_stat_statements.max`

```ini
sys_stat_statements.max = 10000
```

<strong>技术原理</strong>：这是一个哈希表的容量限制。默认值通常为 5000，但在生产环境中，考虑到复杂的业务 SQL 模式，5000 可能不够用。建议根据业务 SQL 模式的复杂度设置合理的 `max` 值，例如 10000，以避免统计信息截断。
*   <strong>如果设置过小</strong>：新的 SQL 模式会被截断（truncate），旧的统计信息丢失，导致监控数据不完整。
*   <strong>如果设置过大</strong>：会占用过多的共享内存。
*   <strong>注意</strong>：该参数只能在服务器启动时设置，运行时修改无效。

### 3. 跟踪级别：`sys_stat_statements.track`

```ini
sys_stat_statements.track = 'top'
```

这是最关键的参数之一，决定了插件“看”得有多深。

*   <strong>`top`（默认推荐）</strong>：仅跟踪顶层查询，不包括子查询。
    *   <strong>优点</strong>：开销最小，数据最直观，直接反映业务层面的 SQL 性能。
    *   <strong>适用场景</strong>：绝大多数 OLTP 业务场景。
*   <strong>`all`</strong>：跟踪所有语句，包括顶层和子层。
    *   <strong>优点</strong>：信息最完整。
    *   <strong>缺点</strong>：开销较大，数据量爆炸。
    *   <strong>特定场景</strong>：如果你需要优化 <strong>PL/SQL 函数</strong> 或 <strong>存储过程</strong> 内部的 SQL，必须将此配置为 `all`。因为存储过程内部的 SQL 被视为子层语句，`top` 模式会忽略它们。
*   <strong>`none`</strong>：不跟踪任何语句。

### 4. 细节粒度：解析与计划时间

除了主跟踪参数，还有两个细节参数：

*   <strong>`sys_stat_statements.track_parse`</strong>（默认 `on`）：是否跟踪 SQL 解析时间。解析是将 SQL 字符串转换为内部树的过程。
*   <strong>`sys_stat_statements.track_plan`</strong>（默认 `on`）：是否跟踪查询计划（Plan）生成时间。
*   <strong>`sys_stat_statements.track_utility`</strong>（默认 `true`）：是否跟踪 DDL 语句（如 `CREATE`, `ALTER`, `DROP`）和其他实用操作。

<strong>技术洞察</strong>：
在现代数据库中，SQL 的执行过程分为：解析（Parse）-> 规划（Plan）-> 执行（Execute）。
通常，执行时间占大头。但在某些极端复杂或缓存失效的场景下，规划时间也可能很高。开启 `track_plan` 可以帮助你发现那些“执行很快，但生成计划很慢”的 SQL，这通常意味着查询优化器陷入了局部最优或遇到了复杂的类型推断问题。

## 四、 实践应用：在金仓数据库中落地监控体系

理解了原理，我们来看看在实际项目中，如何一步步搭建基于 `sys_stat_statements` 的性能监控体系。

### 第一步：基础配置与加载

在 KingbaseES V9 中，启用该插件通常需要在 `kingbase.conf` 中配置 `shared_preload_libraries` 并重启实例，同时在数据库中执行 `CREATE EXTENSION sys_stat_statements;` 创建扩展。

打开 `kingbase.conf` 文件，添加或修改以下配置：

```ini
# 1. 确保插件被预加载
shared_preload_libraries = 'sys_stat_statements'

# 2. 设置合理的统计容量，防止数据截断
sys_stat_statements.max = 10000

# 3. 根据业务需求选择跟踪级别
# 如果是常规 Web 业务，选 'top'
# 如果涉及大量存储过程/PL/SQL 优化，选 'all'
sys_stat_statements.track = 'top'

# 4. 开启详细的时间分解（可选，用于深度诊断）
sys_stat_statements.track_parse = on
sys_stat_statements.track_plan = on
sys_stat_statements.track_utility = on
```

配置完成后，<strong>重启数据库实例</strong>。这是唯一生效的方式。

### 第二步：查询与分析 TOP SQL

重启后，插件开始工作。你可以通过查询系统视图来获取统计信息。

<strong>场景 1：找出消耗总时间最多的 SQL</strong>

```sql
SELECT query,
       calls,
       total_time,
       mean_time,
       rows,
       shared_blks_hit,
       shared_blks_read
FROM sys_stat_statements
ORDER BY total_time DESC
LIMIT 10;
```

<strong>解读</strong>：
*   `total_time` 最高的 SQL，即使 `mean_time` 不高，也可能因为 `calls`（调用次数）巨大而拖垮数据库。
*   `shared_blks_read` 高，说明该 SQL 产生了大量的磁盘读（Buffer Cache 命中率低），可能需要调整索引或增加共享内存。

<strong>场景 2：找出平均执行最慢的 SQL</strong>

```sql
SELECT query,
       mean_time,
       calls,
       total_time
FROM sys_stat_statements
ORDER BY mean_time DESC
LIMIT 10;
```

<strong>解读</strong>：
*   这有助于发现那些“虽然不常执行，但一旦执行就极慢”的异常 SQL，通常是数据倾斜或索引缺失导致的。

<strong>场景 3：分析存储过程内部的 SQL（需配置 `track='all'`）</strong>

如果你的业务重度依赖 PL/SQL 函数，且发现函数执行缓慢，但顶层视图看不到具体 SQL，请切换到 `all` 模式，并查询：

```sql
SELECT query,
       calls,
       total_time
FROM sys_stat_statements_all
ORDER BY total_time DESC
LIMIT 20;
```

### 第三步：结合 KWR 报告进行深度诊断

金仓数据库还内置了 <strong>KWR（Kingbase Workload Repository）</strong> 报告工具。KWR 依赖于 `sys_stat_statements` 和 `sys_kwr` 插件。

在实际运维中，你可以定期生成 KWR 报告，对比两个时间点之间的性能变化。`sys_stat_statements` 的数据是 KWR 报告的核心输入之一，它能告诉你哪些 SQL 的性能在两次采样之间发生了显著恶化或改善。

### 最佳实践建议

1.  <strong>生产环境默认 `top`</strong>：除非有明确的存储过程优化需求，否则保持 `track = 'top'`。这能显著减少监控带来的系统开销。
2.  <strong>定期清理或归档</strong>：`sys_stat_statements` 的数据存储在共享内存中，重启后会重置（除非配置了 `save = on` 并启用了持久化机制，但通常建议定期将数据导出到业务库中归档分析，避免依赖重启后的数据）。
3.  <strong>参数调优需重启</strong>：切记 `sys_stat_statements.max` 和 `track` 参数的修改需要重启生效。在生产环境调整时，请选择低峰期。
4.  <strong>关注 `rows` 与 `calls` 的乘积</strong>：有时候，一条 SQL 单次只返回 10 行，但调用了 100 万次，总处理行数就是 1000 万。这种“高频小数据”查询往往是应用层设计问题（如 N+1 问题），而非单纯的数据库索引问题。

## 结语

`sys_stat_statements` 不仅是金仓数据库的一个插件，更是你从“被动救火”转向“主动预防”的性能管理基石。通过合理的配置和深入的视图分析，你能透过现象看本质，精准定位那些隐藏的资源消耗大户。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件、参数默认值及版本差异，请以电科金仓官方发布的 KingbaseES V9 版本文档为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
