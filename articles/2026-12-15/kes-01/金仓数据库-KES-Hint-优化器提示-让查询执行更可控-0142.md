# 金仓数据库｜KES Hint 优化器提示：让查询执行更可控

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否遇到过这样的场景：在数据库里跑一个简单的查询，明明索引建好了，数据量也不算大，但执行起来却慢得让人抓狂？或者在复杂的报表查询中，优化器“自作聪明”地选择了一个全表扫描，导致 CPU 飙升，业务响应延迟，而你作为开发者，明明知道按某个字段关联效率更高，却只能在 SQL 里干着急？

这种情况在数据库日常运维中并不罕见。数据库优化器虽然强大，但它基于统计信息做出的“成本估算”有时并不符合实际业务场景。当优化器的选择与你的预期背道而驰时，你该如何夺回查询执行的“控制权”？今天我们就来聊聊 KingbaseES 中的 Hint 机制，看它如何成为你精准控制执行计划的得力助手。

## 优化器的“盲区”与 Hint 的介入

在深入技术细节之前，我们先理清一个核心矛盾：优化器是“盲”的。

它依据表上的统计信息（如行数、数据分布）来计算执行成本。但在实际业务中，应用程序的设计者往往比优化器更了解数据。比如，你知道某个查询结果集很小，适合走索引；或者你知道某个大表关联必须用嵌套循环而不是哈希连接。当优化器的估算偏离实际，性能瓶颈就出现了。

这时候，Hint（提示）就派上用场了。

简单来说，Hint 是写在 SQL 语句中的注释，专门给优化器看的“指示牌”。它允许你显式地告诉优化器：“请忽略你的估算，按照我指定的方式执行。”

在 KingbaseES 数据库中，Hint 机制默认开启，无需额外配置即可使用。

## Hint 的核心机制与类型解析

Hint 并非单一的指令，而是一组丰富的控制策略。在 KingbaseES 中，Hint 系统支持多种类型，涵盖了从连接顺序、访问方法到并行执行的全方位控制。

理解这些类型，是有效使用 Hint 的前提。

<strong>1. 控制连接顺序与算法（Leading, NestLoop, HashJoin）</strong>

这是最常用的一类 Hint。在多表关联查询中，连接顺序（Join Order）对性能影响巨大。优化器通常会根据统计信息尝试多种连接顺序，但有时它选中的顺序会导致中间结果集膨胀。

`Leading` Hint 允许你强制指定表的连接顺序。例如，`Leading((t1 t2) t3)` 表示先连接 t1 和 t2，再将结果与 t3 连接。需要注意的是，`Leading` 必须包含所有参与连接的表，且仅支持左深树（Left-Deep Tree）计划。

在指定了连接顺序后，你还可以通过 `NestLoop`、`HashJoin` 或 `MergeJoin` 来指定具体的连接算法。

<strong>2. 控制聚合方式（Hashagg, Groupagg, ParallelHashagg）</strong>

对于分组聚合查询，KingbaseES 提供了 `Hashagg`（哈希聚合）、`Groupagg`（排序聚合）以及 `ParallelHashagg`（并行哈希聚合）等 Hint。

哈希聚合通常比排序聚合更快，因为它不需要先对数据进行排序。但当数据量极大且内存不足时，并行哈希聚合能显著加速。

<strong>3. 控制并行执行（Parallel, ParallelAppend）</strong>

并行查询是提升性能的重要手段，但优化器并不总是能正确启用并行。

`Parallel(table_name workers)` Hint 可以强制对指定表启用并行扫描，并指定并行度（workers）。

`ParallelAppend(workers)` 则专门针对 `UNION` 或 `UNION ALL` 操作，强制其执行节点并行化，这对于涉及大量数据合并的报表查询非常有效。

<strong>4. 设置运行时参数（Set）</strong>

除了控制执行计划，Hint 还可以动态调整会话参数。例如 `Set(work_mem 8192)` 可以在单条 SQL 中临时提高工作内存，从而支持更复杂的哈希或排序操作，而无需修改全局配置。

## 深入分析：Hint 的生效逻辑与验证

很多开发者在使用 Hint 时，最头疼的问题不是“怎么写”，而是“为什么没生效”。

要深入理解 Hint 的工作原理，必须了解 KingbaseES 的 Hint 验证机制。这不仅仅是语法检查，更是一个复杂的语义分析过程。

当你执行一条带有 Hint 的 SQL 时，KingbaseES 会进入 Hint 解析阶段。系统会提取 SQL 中的表名、别名、子查询块（Block Name），并与 Hint 中指定的对象进行匹配。

在这个过程中，你可能会看到几种状态：

- <strong>Used Hint</strong>：Hint 被正确识别并应用。这是最理想的状态。
- <strong>Not Used Hint</strong>：Hint 被识别，但因某种原因未能应用。常见原因包括：Hint 指定的表名与 SQL 中的别名不一致、Hint 之间存在冲突、或者硬件/内存条件不满足（如 `work_mem` 过小导致无法启用并行哈希聚合）。
- <strong>Error Hint</strong>：Hint 语法错误。
- <strong>Duplication Hint</strong>：重复的 Hint。

在实际项目中，你可以通过以下命令查看 Hint 的生效状态：

```sql
SET hint_debug_print TO on;
```

执行查询后，客户端会输出类似如下的 `Hint Status` 信息：

```text
INFO:  Relations(3): t1 t2 t3
Hint Status:
used hint: NestLoop(t2 t3) Leading(((t2 t3) t1)) HashAgg
not used hint:
duplication hint:
error hint:
```

这里的关键字段是 `Relations(N)`，它列出了 Hint 系统识别到的表名。如果 `Relations` 中的表名与你 Hint 中写的不一致，Hint 就会失效。例如，如果你在 Hint 中写了 `t1`，但 SQL 中用的是别名 `a`，且 Hint 未使用别名，就可能导致匹配失败。

此外，Hint 的生效还依赖于具体的执行环境。例如，启用 `ParallelHashagg` 需要足够的 `work_mem`。如果 `work_mem` 太小，哈希表无法在内存中构建，Hint 就会落入 `not used hint` 类别。

这种精细的反馈机制，使得 Hint 不仅仅是一个“强制指令”，更是一个可调优的工具。

## 实践应用：如何高效使用 Hint

在实际的项目开发中，Hint 的使用需要遵循一定的最佳实践，以避免维护困难和性能陷阱。

<strong>1. 明确目标，避免过度使用</strong>

Hint 是“最后的手段”，而不是“日常的拐杖”。如果优化器生成的计划已经很好，不要为了使用 Hint 而使用 Hint。过度使用 Hint 会导致 SQL 代码与数据分布强耦合，当数据分布发生变化时，原本有效的 Hint 可能变成性能杀手。

<strong>2. 使用别名保持一致性</strong>

在编写 Hint 时，务必使用 SQL 中定义的表别名。如果 SQL 中使用了别名，Hint 中也应使用相同的别名。KingbaseES 支持在 Hint 中使用子查询块名称（Block Name）来引用子查询中的表，这为复杂嵌套查询提供了极大的灵活性。

例如：

```sql
SELECT /*+Leading((V.T1 V.T2)) SeqScan(V.T1)*/ *
FROM (SELECT * FROM t1) V.T1
JOIN (SELECT * FROM t2) V.T2 ON V.T1.id = V.T2.id;
```

<strong>3. 结合 SET Hint 调整资源</strong>

当优化器选择的算法本身没问题，但受限于资源（如内存）导致性能不佳时，可以使用 `Set` Hint 临时调整参数。

例如，在 KingbaseES 中，你可以这样写：

```sql
SELECT /*+Set(work_mem 8192) ParallelHashagg*/ id FROM t6 GROUP BY id;
```

这条语句临时将 `work_mem` 设置为 8192KB，从而允许并行哈希聚合生效。相比修改全局配置，这种方式更安全、更精准，不会影响其他会话。

<strong>4. 验证与调试</strong>

在上线前，务必使用 `EXPLAIN` 或 `EXPLAIN ANALYZE` 结合 `hint_debug_print` 来验证 Hint 是否按预期生效。

如果 Hint 未生效，检查 `Hint Status` 中的 `not used hint` 和 `error hint` 字段，根据错误提示调整 Hint 语法或表名。

<strong>5. 兼容性考量</strong>

KingbaseES 提供了类 PostgreSQL 风格的 Hint 语法，因此其 Hint 机制在语法使用习惯上与 PostgreSQL 类似，但也针对企业级场景做了增强。例如，KingbaseES 提供了更细粒度的并行控制和在特定信创环境下的适配优化。

在信创环境下，硬件架构的差异可能影响并行执行的效率。通过 Hint 固定执行计划，可以在一定程度上屏蔽硬件差异带来的优化器行为波动，确保业务的一致性。

## 结语

Hint 是数据库优化器与开发者之间的桥梁，它赋予了你对执行计划的细粒度控制权。在 KingbaseES 中，通过合理的 Hint 配置与验证，你可以让复杂查询的执行路径更加可控和高效。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
