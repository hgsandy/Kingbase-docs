# 金仓数据库｜KingbaseES 自定义函数编写规范：从语法到性能优化

你是否曾在处理复杂业务逻辑时，发现数据库内置的函数就像一套固定尺寸的西装——虽然合身，却总有些地方不够贴合？比如，你需要计算某种特定的加权移动平均，或者对非结构化数据进行特殊的清洗统计，而标准 SQL 里根本找不到现成的工具。这时候，很多开发者会感到困惑：是写个复杂的存储过程硬扛，还是能像搭积木一样，让数据库“理解”我的业务逻辑？

这种“工具不够用”的焦虑，其实源于对数据库内核能力的误解。自定义函数并非简单的代码堆砌，而是数据库内核与业务逻辑的桥梁。在 KingbaseES 中，编写自定义函数（尤其是聚合函数）不仅涉及 PL/PGSQL 语法的准确映射，更关乎底层执行计划、内存管理与并行计算的深度优化。如果语法写错了，可能导致数据结果偏差；如果性能没优化好，一个简单的统计可能拖垮整个生产集群。

本文将深入解析 KingbaseES 自定义函数的编写规范，从底层语法原理到并行优化策略，帮助你在满足复杂业务需求的同时，确保系统的稳定与高效。

## 自定义聚合函数的语法架构与原理

自定义聚合函数是数据库中最具表现力的扩展能力之一，它允许用户定义全新的聚合行为，如自定义方差、特定算法的中位数等。在 KingbaseES 中，聚合函数的核心在于理解其“状态机”式的迭代过程。

聚合函数的创建语法基于 `CREATE AGGREGATE` 命令，其核心参数包括 `SFUNC`（状态函数）、`STYPE`（状态数据类型）、`FINALFUNC`（最终计算函数）等。你可以将其想象为一个流水线作业：

1.  <strong>初始化</strong>：通过 `INITCOND` 设定初始状态值，就像给流水线设置初始库存。
2.  <strong>迭代计算</strong>：`SFUNC` 是核心引擎，它接收当前的聚合状态和新一行数据，返回新的状态。这个过程对每一行数据重复执行。
3.  <strong>最终处理</strong>：`FINALFUNC` 在所有行处理完毕后，对最终的状态值进行一次性的规则计算，得出结果。

以 KingbaseES 为例，其支持的自定义聚合函数语法如下：

```sql
CREATE AGGREGATE your_agg_name (numeric, numeric) (
    SFUNC = your_sfunc_name,
    STYPE = numeric,
    FINALFUNC = your_finalfunc_name,
    INITCOND = '0'
);
```

其中，`SFUNC` 的定义至关重要。它通常是一个接受三个参数的函数：第一个参数是上一次迭代的状态值，第二个参数是当前行的数据值，第三个参数是内部类型（用于标识聚合实例）。例如，在计算加权总和时，`SFUNC` 会将之前的总和加上当前行的加权值。

<strong>关键概念类比</strong>：
-   <strong>`STYPE`（状态类型）</strong>：相当于流水线上搬运货物的“托盘”。它决定了中间结果的数据类型。
-   <strong>`SFUNC`（状态函数）</strong>：相当于流水线上的“工人”。每来一个货物（一行数据），工人就根据当前货物和托盘上的旧货，计算出新的货物放在托盘上。
-   <strong>`FINALFUNC`（最终函数）</strong>：相当于出厂前的“质检员”。当所有货物处理完毕，质检员对托盘上的最终结果进行最后加工，输出成品。

理解这一原理，是编写高效自定义函数的第一步。如果状态类型选择不当，或者 `SFUNC` 逻辑复杂，会导致内存溢出或执行效率低下。

## 非并行与并行聚合函数的深度差异

在实际生产环境中，数据量往往达到千万甚至亿级。此时，串行聚合函数的性能瓶颈会暴露无遗。KingbaseES 提供了并行聚合的支持，但其执行机制与非并行模式有显著不同。

### 非并行聚合函数

非并行聚合函数是基础形态。其执行流程为：
1.  扫描分组内的每一行数据。
2.  调用 `SFUNC` 更新状态。
3.  所有行扫描完毕后，调用 `FINALFUNC` 输出结果。

这种模式在数据量较小时表现良好，但在大数据量下，聚合计算的串行执行可能成为瓶颈。

### 并行聚合函数：引入 `COMBINEFUNC`

为了实现并行计算，KingbaseES 引入了部分聚合（Partial Aggregation）概念。其核心在于增加了一个 <strong>`COMBINEFUNC`（合并函数）</strong>。

并行聚合的执行流程如下：
1.  <strong>并行扫描</strong>：多个工作进程（Worker）同时扫描不同的数据片段，各自生成局部的聚合状态。
2.  <strong>部分合并</strong>：每个工作进程使用 `COMBINEFUNC` 将多个局部的状态合并成一个中间状态。这类似于多个小组分别计算总分，然后小组长将各组的分数相加。
3.  <strong>全局合并</strong>：最后，将所有工作进程产生的中间状态再次通过 `COMBINEFUNC` 合并，或者通过 `FINALFUNC` 得出最终结果。

在 KingbaseES 中，定义并行聚合函数必须显式声明 `COMBINEFUNC` 和 `PARALLEL = SAFE`。

```sql
CREATE AGGREGATE your_parallel_agg_name (numeric) (
    SFUNC = your_sfunc_name,
    STYPE = numeric,
    COMBINEFUNC = your_combinefunc_name,  -- 关键：合并函数
    FINALFUNC = your_finalfunc_name,
    PARALLEL = SAFE,                     -- 关键：声明可并行
    INITCOND = '0'
);
```

<strong>技术原理分析</strong>：
`COMBINEFUNC` 的设计必须满足<strong>结合律</strong>（Associative Law）。即 `(A + B) + C = A + (B + C)`。只有满足结合律，数据才能被任意拆分、并行计算后再合并，而不会改变最终结果。如果 `COMBINEFUNC` 不满足结合律，并行计算将产生错误结果，数据库内核会拒绝执行或产生数据不一致。

此外，`PARALLEL = SAFE` 参数告诉查询优化器，该函数内部没有使用锁、临时文件或依赖会话状态等不安全操作，因此可以安全地并行执行。如果函数内部使用了 `RAISE NOTICE` 或访问了非确定性数据，优化器可能会将其降级为 `UNSAFE`，从而禁止并行。

## 性能优化策略与工程实践

编写自定义函数不仅仅是语法正确，更要在工程实践中追求极致性能。以下是在 KingbaseES 中优化自定义函数的关键策略。

### 1. 状态类型的精简设计

`STYPE` 的选择直接影响内存带宽和 CPU 缓存命中率。
-   <strong>避免大对象</strong>：尽量使用原生数据类型（如 `numeric`, `double precision`, `integer`）作为状态类型。避免在状态中传递复杂的 JSON 或大文本，除非业务强制要求。
-   <strong>位图优化</strong>：如果业务允许，使用位图（Bitmask）代替多个布尔标志位，可以显著减少状态体积。

### 2. 并行参数的合理配置

并行计算并非开启即快，需要系统资源配合。在特定高吞吐场景下，可适当降低 `parallel_setup_cost` 和 `parallel_tuple_cost` 以鼓励并行，但需结合具体硬件和负载进行测试，不建议全局设置为 0。

```sql
-- 设置最大并行工作进程数
SET max_parallel_workers = 8;
SET max_parallel_workers_per_gather = 4;
-- 谨慎调整并行启动与元组传输成本，需根据实际场景评估
-- SET parallel_setup_cost = 0;
-- SET parallel_tuple_cost = 0;
```

同时，确保目标表统计信息最新，并设置合适的并行度：

```sql
ALTER TABLE your_table SET (parallel_workers = 4);
```

<strong>注意</strong>：并行度并非越高越好。需结合 CPU 核心数和 `work_mem` 大小进行调优。过高的并行度会导致上下文切换开销超过计算收益。

### 3. 函数内部的 PL/PGSQL 优化

在 `SFUNC` 和 `FINALFUNC` 的 PL/PGSQL 实现中，应避免复杂的控制流。
-   <strong>使用 C 语言或 SQL 语言</strong>：如果性能至关重要，考虑将 `SFUNC` 用 C 语言或 SQL 语言重写，而非 PL/PGSQL。PL/PGSQL 的解释执行开销较大。
-   <strong>减少异常处理</strong>：在高性能循环中，尽量避免使用 `BEGIN ... EXCEPTION` 块，除非确实需要捕获错误。异常处理是昂贵的操作。

### 4. 兼容性与迁移场景下的函数改写

在从 Oracle 等数据库迁移至 KingbaseES 的场景中，自定义聚合函数的改写是常见挑战。Oracle 的自定义聚合通常基于 `ODCI` 接口，而 KingbaseES 原生支持基于 `SFUNC/STYPE/FINALFUNC` 的语法。

以电科金仓的迁移实践为例，在将 Oracle 自定义聚合迁移至 KingbaseES 时，开发者需：
1.  <strong>解析原逻辑</strong>：理解 Oracle `ODCIAggregateIterate` 中的状态维护逻辑。
2.  <strong>映射为 SFUNC</strong>：将 `Iterate` 逻辑转换为 KingbaseES 的 `SFUNC`，确保状态类型兼容。
3.  <strong>补充 COMBINEFUNC</strong>：如果原数据库支持并行，需在 KingbaseES 中补充 `COMBINEFUNC` 的实现，以满足结合律要求。
4.  <strong>验证结果</strong>：迁移完成后，必须通过对比查询结果验证函数逻辑的正确性。

<strong>案例参考</strong>：
在部分金融机构的核心系统迁移实践中，原数据库系统包含大量自定义统计函数。通过兼容性分析后，发现部分自定义聚合函数因依赖源数据库特定内部函数而无法直接迁移。开发团队依据电科金仓的聚合语法规范，手动重写了这些函数，并引入 `COMBINEFUNC` 以利用并行计算能力，显著提升了查询性能。

## 结语

KingbaseES 自定义函数的编写，是连接业务逻辑与数据库内核的艺术。从语法结构的精确映射，到并行计算中 `COMBINEFUNC` 的结合律约束，再到内存状态的精简设计，每一步都影响着系统的稳定性与性能。掌握这些规范，不仅能让你写出正确的代码，更能写出高性能、可扩展的数据库应用。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
