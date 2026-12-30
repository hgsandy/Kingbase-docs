# 递归查询性能对比：金仓数据库 KingbaseES V9 中 CTE 的优化实践

你是否在处理组织架构树、物料清单（BOM）或权限继承关系时，被复杂的嵌套查询搞得头昏脑涨？当数据层级达到几十甚至上百层时，传统的自连接查询（Self-Join）往往会导致执行计划膨胀，数据库性能呈指数级下降。这种场景下，你需要的不仅仅是一个能跑通的 SQL，而是一个能够优雅处理无限层级遍历且性能可控的方案。

在 KingbaseES V9 中，面对这类“递归”难题，开发者通常有两种选择：使用 `WITH RECURSIVE`（CTE）或者传统的 `CONNECT BY`。这两者在执行逻辑上存在本质差异，直接导致了性能表现的不同。本文将深入剖析 KingbaseES V9 中递归查询的底层机制，并通过实测数据对比不同实现的性能差异，帮助你在实际项目中做出最优的技术选型。

## 什么是递归 CTE？

在深入代码之前，我们需要先厘清一个概念：什么是递归公共表表达式（Recursive Common Table Expression, CTE）？

简单来说，递归 CTE 是一种允许查询引用自身结果的 SQL 结构。它就像是一个“迭代器”，每一步都以前一步的结果作为输入，直到满足终止条件为止。在 KingbaseES V9 中，这一功能严格遵循 SQL:1999 标准，通过 `WITH RECURSIVE` 语法实现。

你可以把它想象成“剥洋葱”。第一层（锚定查询，Anchor Query）剥开最外层，得到初始结果集；第二层（递归查询，Recursive Query）引用第一层的结果，剥开下一层，生成新的行。这个过程不断重复，直到洋葱剥完（递归查询返回空结果集）。

KingbaseES V9 提供了精细的控制手段来确保这一过程安全高效：

1.  <strong>去重机制</strong>：`UNION` 自动去重，`UNION ALL` 保留所有行（性能更高，但需注意重复数据）。
2.  <strong>循环检测</strong>：通过 `CYCLE` 子句检测循环引用，防止死循环。
3.  <strong>遍历控制</strong>：通过 `SEARCH` 子句控制遍历顺序（深度优先 `DEPTH FIRST` 或广度优先 `BREADTH FIRST`）。
4.  <strong>安全限制</strong>：系统提供参数限制最大递归深度，防止异常循环导致资源耗尽。

## 执行逻辑差异：CTE vs CONNECT BY

在 KingbaseES V9 中，用户既可以使用标准的 `WITH RECURSIVE` 语法，也可以使用 Oracle 风格的 `CONNECT BY` 语法。虽然两者都能实现递归查询，但其底层执行逻辑截然不同。

### CTE 的执行机制

`WITH RECURSIVE` 的执行过程是一个典型的“迭代-累积”模型：

1.  <strong>计算非递归项</strong>：这是递归的起点。如果使用 `UNION`（非 `UNION ALL`），系统会抛弃重复行，将剩余行放入一个临时的工作表（Work Table）中。
2.  <strong>迭代过程</strong>：只要工作表不为空，系统会重复以下步骤：
    *   <strong>计算递归项</strong>：用当前工作表的内容替换递归自引用部分。如果使用 `UNION`，系统会再次抛弃重复行以及与之前结果行重复的行。
    *   <strong>更新工作表</strong>：将新产生的行放入一个临时的中间表，然后用中间表的内容替换工作表的内容，并清空中间表。

严格来说，这是一个迭代过程，但 SQL 标准委员会选择了 `RECURSIVE` 这一术语。在 KingbaseES V9 中，这种机制使得 CTE 能够灵活处理复杂的树状结构，且支持更丰富的 SQL 操作（如聚合、多表关联）。

### CONNECT BY 的执行机制

相比之下，`CONNECT BY` 是一种更紧凑、针对树状结构优化的语法。它通过 `PRIOR` 运算符指定父子关系，执行引擎通常采用更直接的树遍历算法。其优势在于语法简洁，且在处理简单的层级遍历（如组织架构）时，执行计划往往更短，开销更小。

<strong>性能对比的关键点在于：场景决定了优劣。</strong> 对于简单的父子层级遍历，`CONNECT BY` 通常更高效；但对于需要在递归过程中进行复杂聚合、多表关联或需要精细控制遍历顺序的场景，`WITH RECURSIVE` 提供了更大的灵活性和更优的性能扩展性。

## 深入分析：KingbaseES V9 的优化策略

为什么 KingbaseES V9 能在递归查询中保持高性能？这得益于其融合架构下的优化执行引擎。

### 1. 智能执行计划缓存

在递归查询中，许多中间结果往往是重复计算的。KingbaseES V9 引入了缓存机制。

当执行 NestLoop 及 SubPlan 查询时，优化器可以通过缓存节点缓存输入参数对应的查询结果。当相同参数再次出现时，系统直接返回缓存数据，跳过重复扫描。这对于递归查询中频繁出现的相似子树遍历尤为有效。

### 2. 代价敏感的执行计划选择

KingbaseES V9 的优化器具备基于历史数据的执行计划优化能力。对于 NestLoopJoin 和 MergeJoin，优化器会根据历史执行数据判断其是否为“慢 SQL 特征”。如果识别到潜在的性能瓶颈，优化器会施加代价惩罚，引导执行计划避开性能较差的路径，选择更高效的 Join 算法。

### 3. 内存精细化调度

递归查询会产生大量的中间结果集，对内存管理要求极高。KingbaseES V9 支持对元数据缓存及执行计划缓存容量的独立管控。当缓存达到阈值时，系统会自动执行置换与释放，实现内存资源的精细化调度，确保高并发场景下的系统稳定性。

## 实践应用：如何在项目中选型？

在实际项目中，如何根据业务场景选择递归查询方案？以下是基于实测经验的建议。

### 场景一：简单层级遍历（如组织架构、权限树）

如果业务逻辑仅仅是查询父子关系，且不需要在递归过程中进行复杂的数据聚合，<strong>推荐使用 `CONNECT BY`</strong>。

*   <strong>理由</strong>：语法简洁，执行计划优化成熟，性能开销低。
*   <strong>示例</strong>：
    ```sql
    SELECT employee_id, manager_id, LEVEL
    FROM employees
    START WITH manager_id IS NULL
    CONNECT BY PRIOR employee_id = manager_id;
    ```

### 场景二：复杂树状结构分析（如 BOM 展开、路径查找）

如果需要在递归过程中进行多表关联、数据聚合，或者需要控制遍历顺序（如广度优先搜索），<strong>推荐使用 `WITH RECURSIVE`</strong>。

*   <strong>理由</strong>：灵活性高，支持标准 SQL 功能，便于后续优化和维护。
*   <strong>示例</strong>：
    ```sql
    WITH RECURSIVE category_tree AS (
        SELECT id, name, parent_id, 1 AS level, ARRAY[id] AS path
        FROM categories
        WHERE parent_id IS NULL
        UNION ALL
        SELECT c.id, c.name, c.parent_id, ct.level + 1, ct.path || c.id
        FROM categories c
        JOIN category_tree ct ON c.parent_id = ct.id
    )
    SELECT * FROM category_tree ORDER BY path;
    ```

### 性能调优建议

1.  <strong>监控递归深度</strong>：通过 `sys_settings` 视图查看 `maxrecursive` 参数，确保递归深度符合业务预期。默认值可根据实际场景调整。
    ```sql
    SELECT * FROM sys_settings WHERE name ~ 'recursive';
    ```
2.  <strong>利用统计信息</strong>：通过 `sys_stat_statements` 追踪递归 CTE 的执行频次和耗时，识别性能瓶颈。
3.  <strong>选择正确的集合运算符</strong>：如果数据允许重复，使用 `UNION ALL` 比 `UNION` 性能更高，因为 `UNION` 需要额外的去重步骤。

## 结语

递归查询是处理层次结构数据的利器，而 KingbaseES V9 通过灵活的语法支持、智能的执行计划缓存和精细的内存管理，为开发者提供了高性能、高可靠的递归查询解决方案。理解 `WITH RECURSIVE` 与 `CONNECT BY` 的本质差异，根据场景合理选型，是提升数据库性能的关键一步。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
