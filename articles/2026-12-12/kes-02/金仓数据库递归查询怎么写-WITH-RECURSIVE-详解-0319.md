# 金仓数据库递归查询怎么写？WITH RECURSIVE 详解

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/732f2840-8329-497f-aec1-178fb983a020.webp)


你是否曾面对一张包含“上级ID”的扁平员工表，却不知如何一次性查出某位员工下属的完整层级？或者在维护一个无限层级的分类目录时，为了获取某个节点下的所有子孙节点，不得不写几十行循环代码，甚至不得不把数据拉到应用层处理？

这种处理层次数据、树状结构或路径追踪的场景，在传统 SQL 开发中曾是一道难以逾越的鸿沟。过去，开发者往往需要借助存储过程、游标循环，或者在代码层反复查询数据库，这不仅增加了系统的复杂度，还极大地消耗了数据库的 CPU 和内存资源。

其实，在 KingbaseES V9 中，你只需要掌握一个强大的 SQL 特性——`WITH RECURSIVE`（递归公共表表达式）。它不仅能让你用一条 SQL 语句搞定复杂的层级查询，还能在底层高效地完成迭代计算。今天，我们就来拆解这个看似高深、实则优雅的技术方案。

## 什么是递归查询？从“非递归”说起

在深入语法之前，我们需要先理解为什么需要“递归”。

想象一下，如果你要计算从 1 加到 100 的和。在普通的 SQL 中，你可能需要一张包含 100 行数字的辅助表，或者在应用代码里写一个 `for` 循环。但如果数据量变成 1 亿，或者你需要遍历一个层级多达 50 层的组织架构，传统的 `SELECT` 语句就显得力不从心了。

递归查询（Recursive Query）的本质，就是让 SQL 具备“自我调用”的能力。它允许一个查询块引用它自己之前计算出的结果，像剥洋葱一样，一层一层地向下或向上提取数据，直到满足终止条件为止。

在 SQL 标准中，这种机制被称为 <strong>CTE（Common Table Expression，公共表表达式）</strong>。当 CTE 带有 `RECURSIVE` 关键字时，它就从一个简单的语法便利，升级成了一个强大的迭代引擎。

简单来说，递归查询就像是一个自动化的“递归函数”：
1.  <strong>找到起点</strong>：先算出初始结果（锚点）。
2.  <strong>寻找下一层</strong>：用刚才的结果去查下一层数据。
3.  <strong>重复执行</strong>：重复第 2 步，直到查不到新数据为止。

在 KingbaseES 中，你可以通过 `WITH RECURSIVE` 语法轻松实现这一过程。

## 核心语法拆解：递归查询的“三步走”

在 KingbaseES V9 中，编写递归查询并不复杂。其标准结构通常由三个核心部分组成：<strong>非递归项</strong>、<strong>连接操作符</strong>和<strong>递归项</strong>。

### 1. 锚点查询（Anchor Query）

这是递归的起点。它通常是一个简单的 `SELECT` 语句，返回初始的几行数据。这一步只执行一次，类似于编程中的“基准条件”。

### 2. 递归项（Recursive Query）

这是核心逻辑所在。它同样是一个 `SELECT` 语句，但关键在于它引用了 CTE 自身的名称。这意味着，数据库引擎会将上一步生成的“工作表”作为输入，再次执行这个查询，生成新的结果行。

### 3. 连接操作符（UNION ALL）

用于将锚点查询的结果和递归项生成的结果合并。

<strong>注意：</strong> 在递归查询中，必须使用 `UNION ALL` 而非 `UNION`。
*   `UNION ALL`：保留所有行，不检查重复。这对于处理树状结构或序列计算至关重要，因为重复检查会消耗大量性能。
*   `UNION`：会尝试去除重复行，这在某些特定场景（如求并集）下有用，但在大多数层级遍历中，`UNION ALL` 是性能更优的选择。

让我们看一个最经典的例子：在 KingbaseES V9 中计算 1 到 100 的整数和。

```sql
WITH RECURSIVE t(n) AS (
    -- 1. 锚点查询：初始值为 1
    VALUES (1)

    UNION ALL

    -- 2. 递归查询：引用 t.n，每次加 1，直到 n 达到 100 停止
    SELECT n + 1 FROM t WHERE n < 100
)
-- 3. 最终查询：从生成的表中求和
SELECT sum(n) FROM t;
```

<strong>执行逻辑解析：</strong>
1.  引擎首先执行 `VALUES (1)`，得到结果集 `{1}`。这被放入一个临时的“工作表”中。
2.  进入循环：检查工作表是否为空。不为空，执行 `SELECT n + 1 FROM t WHERE n < 100`。此时 `n` 为 1，结果是 2。将 2 放入“中间表”。
3.  用“中间表”替换“工作表”，清空“中间表”。现在工作表里是 `{2}`。
4.  再次循环：`n` 为 2，结果是 3。放入中间表。
5.  这个过程不断重复，直到 `n = 100` 时，`WHERE n < 100` 条件不成立，递归项返回空结果。
6.  循环终止，引擎汇总所有生成的行，执行最终的 `SUM`。

<strong>关键事实：</strong> 在 KingbaseES V9 中，递归查询通常受到最大递归深度的限制，以防止无限循环耗尽资源。具体的限制参数及默认值需参考对应版本的官方文档。

## 深入原理：迭代而非真正的“递归”

虽然 SQL 标准委员会将其命名为 `RECURSIVE`，但在数据库内核层面，这实际上是一个<strong>迭代（Iteration）</strong>过程，而非函数调用式的递归。

理解这一点对于优化查询性能至关重要。

### 工作表与中间表机制

KingbaseES 在执行 `WITH RECURSIVE` 时，会在内存中维护两个关键结构：
1.  <strong>工作表（Work Table）</strong>：存储当前递归步骤的输入数据。
2.  <strong>中间表（Intermediate Table）</strong>：存储当前步骤计算出的新数据。

每一轮循环，引擎都会从“工作表”读取数据，通过“递归项”生成新数据放入“中间表”，然后将“中间表”的内容复制到“工作表”中，供下一轮使用。

### 性能差异：UNION 与 UNION ALL

你可能会问，为什么推荐用 `UNION ALL` 而不是 `UNION`？

*   <strong>UNION</strong>：每次生成新数据后，都需要与之前的所有结果进行比对，去除重复行。这引入了额外的哈希或排序操作。在深层树状结构遍历中，数据重复的概率较低，但比对的成本却极高，导致性能急剧下降。
*   <strong>UNION ALL</strong>：直接追加新数据，不进行去重检查。这使得每轮迭代的开销保持恒定且极小。

<strong>建议：</strong> 除非你明确需要去重（例如查找所有可达节点的路径并去重），否则在树状结构遍历中，<strong>始终使用 `UNION ALL`</strong>。

### 终止条件的重要性

递归查询最怕的是“无限循环”。在 KingbaseES V9 中，除了依赖参数作为安全网外，你必须在递归项中显式地编写终止条件（如 `WHERE n < 100` 或 `WHERE parent_id IS NULL`）。

如果缺少有效的终止条件，查询将一直执行直到达到最大递归限制，此时会抛出错误。因此，设计良好的递归查询，其终止条件应当基于业务逻辑（如“到达叶子节点”或“达到最大深度”），而非仅仅依赖数据库的参数保护。

## 实战应用：组织架构与路径追踪

理论讲完了，我们来看两个在 KingbaseES V9 中极具代表性的实战场景。

### 场景一：查询完整的组织汇报线

假设有一张员工表 `employees`，包含 `emp_id`, `name`, `manager_id`。你需要找出员工 "Alice" 的所有上级，直到最高领导。

```sql
WITH RECURSIVE manager_chain AS (
    -- 锚点：找到 Alice
    SELECT emp_id, name, manager_id, 1 as level
    FROM employees
    WHERE name = 'Alice'

    UNION ALL

    -- 递归：向上查找上级
    SELECT e.emp_id, e.name, e.manager_id, mc.level + 1
    FROM employees e
    JOIN manager_chain mc ON e.emp_id = mc.manager_id
)
SELECT * FROM manager_chain ORDER BY level;
```

<strong>KingbaseES 实践建议：</strong>
在 KingbaseES V9 中，你可以利用 `SEARCH` 子句来明确遍历顺序（深度优先或广度优先），虽然在这个简单的向上追溯场景中，顺序可能不那么关键，但在复杂的图遍历中，`SEARCH` 子句能生成额外的路径数组，帮助你还原遍历顺序。

### 场景二：树状结构的深度优先遍历（BFS/DFS）

如果你需要生成一个分类目录的完整路径，例如 “电子产品 > 手机 > 智能手机”，你需要记录每一步的路径。

```sql
WITH RECURSIVE search_tree(id, link, data, path) AS (
    -- 锚点：根节点，初始化路径数组
    SELECT t.id, t.link, t.data, ARRAY[t.id]
    FROM tree t
    WHERE t.link IS NULL  -- 假设 link 为 NULL 表示根节点

    UNION ALL

    -- 递归：查找子节点，追加 ID 到路径数组
    SELECT t.id, t.link, t.data, path || t.id
    FROM tree t
    JOIN search_tree st ON t.link = st.id
)
SELECT * FROM search_tree ORDER BY path;
```

<strong>关键细节：</strong>
*   <strong>路径追踪</strong>：使用 `ARRAY[t.id]` 和 `path || t.id` 可以在每一行记录从根到当前节点的完整 ID 序列。这在 KingbaseES 中执行效率很高，因为数组拼接是内存操作。
*   <strong>广度优先 vs 深度优先</strong>：
    *   上述写法默认是<strong>深度优先（Depth First）</strong>，因为它是沿着一条路径一直走到黑。
    *   如果需要<strong>广度优先（Breadth First）</strong>，你需要额外增加一个 `depth` 字段，并在排序时优先按 `depth` 排序，再按 `path` 排序。

### 性能优化：KingbaseES V9 的调优视角

在 KingbaseES V9 中处理大规模层级数据时，以下优化手段至关重要：

1.  <strong>索引优化</strong>：递归查询中的连接条件（如 `t.link = st.id`）必须依赖索引。确保 `link` 和 `id` 字段上有合适的 B-Tree 索引，否则递归过程中的每次查找都会退化为全表扫描，性能将呈指数级下降。
2.  <strong>限制递归深度</strong>：对于生产环境，务必检查最大递归深度设置。对于极深的树状结构（如百万级节点），建议结合业务逻辑限制最大递归层数，避免单次查询占用过多内存。
3.  <strong>执行计划分析</strong>：使用 `EXPLAIN ANALYZE` 查看递归查询的执行计划。观察 `Recursive Union` 节点的 `Actual Loops` 次数，如果次数远超预期，说明终止条件可能失效或数据量过大。

## 结语

金仓数据库递归查询的核心，在于利用 `WITH RECURSIVE` 将复杂的迭代逻辑转化为声明式的 SQL。通过理解“锚点+递归项+UNION ALL”的结构，并善用 KingbaseES V9 提供的参数控制与索引优化，你可以轻松应对从简单层级表到复杂图遍历的各类挑战。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
