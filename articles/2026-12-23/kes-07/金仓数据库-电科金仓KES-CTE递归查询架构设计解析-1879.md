# 金仓数据库｜电科金仓KES CTE递归查询架构设计解析

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/73ba050c-e791-404b-bf7a-1df264df1964.webp)


你是否遇到过这样的数据查询难题：公司的组织架构像一棵大树，从总公司到事业部，再到部门、小组，层级错综复杂。你想查询某个部门的所有下属团队，或者追溯某个人向谁汇报、最终向谁汇报，传统的查询方式往往需要预先知道层级深度，写出一层层嵌套的 `JOIN` 语句。一旦组织架构调整，层级变得更深或更浅，原来的查询代码可能就直接报错或查不出结果了。

这种“树形结构”的查询在企业管理、文件系统、分类目录中非常普遍。在电科金仓（原人大金仓）KingbaseES V9 数据库中，通过 <strong>CTE（公共表表达式）递归查询</strong> 功能，你可以用更简洁、动态的方式处理这种层级数据，无需预先写死层级数量，让数据库帮你自动“爬”完整棵树。

## 什么是递归查询：解决“无限层级”的难题

在处理层级数据时，你常会遇到一个痛点：层级是不固定的。

想象一下，你正在维护一个企业的部门表。每一行数据包含“部门ID”、“部门名称”和“上级部门ID”。总公司没有上级，是根节点；事业部是总公司的下级；部门是事业部的下级……这种关系在数据库中通常表现为自引用表。

如果使用传统的 SQL 写法，当你需要查询“某事业部下的所有部门”时，如果只有两级，你可能写两个 `JOIN`。如果有十级，你就得写十个 `JOIN`。这不仅代码冗长，而且无法适应动态变化的组织架构。

<strong>CTE（Common Table Expression）</strong>，即公共表表达式，是 SQL 标准中一种定义临时结果集的手段。而 <strong>递归 CTE</strong> 则在此基础上增加了一个关键能力：<strong>允许这个临时结果集引用它自己</strong>。

简单来说，递归查询就像是一个“自动迭代器”：
1.  先找到起点（比如总公司）。
2.  拿着起点的 ID，去表中找它的直接下级。
3.  把找到的下级当作新的起点，继续找它们的下级。
4.  重复这个过程，直到找不到新的下级为止。

这种机制让数据库引擎能够动态地遍历任意深度的树形结构，无论你的组织架构是扁平的还是金字塔型的，查询语句都不需要修改。

## 架构设计原理：迭代而非真正的“递归”

在 KingbaseES V9 中，递归查询的底层执行逻辑其实是一种高效的<strong>迭代算法</strong>，而非函数调用式的递归。理解这一点有助于你更好地优化查询性能。

一个标准的递归 CTE 查询通常由三部分组成：
1.  <strong>非递归项（Anchor Member）</strong>：这是递归的起点，通常查询根节点或初始集合。
2.  <strong>连接操作符（UNION ALL / UNION）</strong>：用于合并非递归项的结果和递归项的结果。
3.  <strong>递归项（Recursive Member）</strong>：这是核心，它引用 CTE 自身的输出，查找下一层级的数据。

### 执行过程详解

当你在 KingbaseES V9 中执行如下结构的查询时：

```sql
WITH RECURSIVE dept_tree AS (
    -- 1. 非递归项：找到根节点（例如总公司）
    SELECT id, name, parent_id, 1 as level
    FROM departments
    WHERE parent_id IS NULL

    UNION ALL

    -- 2. 递归项：查找当前层级的下级
    SELECT d.id, d.name, d.parent_id, dt.level + 1
    FROM departments d
    INNER JOIN dept_tree dt ON d.parent_id = dt.id
)
SELECT * FROM dept_tree;
```

数据库引擎的工作流程如下：

1.  <strong>初始化工作表</strong>：引擎首先执行非递归项，找到所有根节点（如总公司），将结果放入一个临时的“工作表”中。
2.  <strong>迭代循环</strong>：
    *   只要工作表不为空，引擎就执行递归项。
    *   它利用工作表中当前的所有 ID，去 `departments` 表中查找这些 ID 对应的直接下级部门。
    *   找到的新下级被放入一个“中间表”。
    *   将“中间表”的内容追加到最终结果集中，并替换“工作表”的内容（清空旧数据，装入新数据）。
3.  <strong>终止条件</strong>：当某次迭代中，递归项找不到任何新的下级部门时，工作表为空，循环终止，查询结束。

<strong>关键点</strong>：虽然语法上叫 `RECURSIVE`，但底层是通过循环迭代实现的。这意味着 KingbaseES V9 能够很好地控制内存使用，避免像函数递归那样导致栈溢出。

### UNION 与 UNION ALL 的选择

在递归查询中，你可以选择 `UNION` 或 `UNION ALL`：
*   <strong>UNION ALL</strong>：保留所有行，包括重复行。这是处理树形结构时的常用选择，因为树形数据通常不会有重复的父子关系。
*   <strong>UNION</strong>：会自动去除重复行。如果你的数据存在环（即 A 是 B 的上级，B 又是 A 的上级，形成闭环），使用 `UNION` 可以防止无限循环，但性能开销较大。

## 实际应用场景：从组织架构到路径追踪

递归 CTE 在 KingbaseES V9 中的应用远不止于展示部门树。以下是两个典型的业务场景，展示了其强大的数据处理能力。

### 场景一：统计每个部门的总人数（包含子部门）

在很多绩效考核或预算分配场景中，你需要知道某个管理部门下辖的所有团队总共有多少人。这不仅仅是求和，而是需要递归地累加所有子部门的员工数。

假设你有一个 `employee` 表，记录了每个员工所属的部门 ID。你可以这样写：

```sql
WITH RECURSIVE dept_hierarchy AS (
    -- 起点：所有根部门，初始人数为该部门直接员工数
    SELECT
        d.id,
        d.name,
        COUNT(e.id) as direct_count,
        1 as level
    FROM departments d
    LEFT JOIN employee e ON d.id = e.dept_id
    WHERE d.parent_id IS NULL

    UNION ALL

    -- 递归：查找下级部门，并累加人数
    SELECT
        d.id,
        d.name,
        dt.direct_count + COUNT(e.id), -- 父级已有人数 + 当前直接人数
        dt.level + 1
    FROM departments d
    INNER JOIN dept_hierarchy dt ON d.parent_id = dt.id
    LEFT JOIN employee e ON d.id = e.dept_id
    GROUP BY d.id, d.name, dt.direct_count, dt.level
)
SELECT * FROM dept_hierarchy;
```

在这个例子中，KingbaseES V9 的优化器会自动处理递归过程中的聚合计算。你不需要编写复杂的存储过程，只需声明“起点”和“增长规则”，数据库就会帮你完成所有层级的累加。

### 场景二：查询完整的汇报路径

除了向下遍历，递归查询也可以向上追溯。比如，HR 想知道某个新入职员工（在某个小组）的完整汇报线：他向组长汇报，组长向经理汇报，经理向总监汇报……

通过修改递归项中的连接条件，你可以轻松实现“自顶向下”或“自底向上”的路径拼接：

```sql
WITH RECURSIVE report_path AS (
    -- 起点：目标员工所在的最低层级部门
    SELECT
        emp_id,
        dept_id,
        dept_name,
        dept_name as path
    FROM employee e
    JOIN departments d ON e.dept_id = d.id
    WHERE e.emp_id = 1001 -- 假设查询员工 1001

    UNION ALL

    -- 递归：向上查找上级部门
    SELECT
        rp.emp_id,
        d.id,
        d.name,
        d.name || ' -> ' || rp.path as path -- 拼接路径
    FROM report_path rp
    JOIN departments d ON rp.dept_id = d.parent_id
)
SELECT * FROM report_path;
```

这种动态路径生成能力，在权限管理系统中也非常有用。例如，计算某个用户是否拥有访问某个深层节点的权限，可以通过递归检查其所属的所有父级部门是否拥有相应权限。

## 性能优化与注意事项

虽然递归查询功能强大，但在 KingbaseES V9 中处理大规模数据时，仍需注意以下性能要点：

1.  <strong>避免无限循环</strong>：确保你的数据中没有“环”。如果 A 是 B 的上级，B 也是 A 的上级，递归查询可能会陷入死循环。在数据建模时，应通过业务逻辑或约束防止环的出现。
2.  <strong>限制递归深度</strong>：对于特别大的树，如果只需要前几层，可以在递归项中添加 `WHERE` 条件来限制层级深度，避免不必要的计算。
3.  <strong>索引优化</strong>：递归查询中的连接条件（如 `d.parent_id = dt.id`）涉及自连接。确保 `parent_id` 和 `id` 上有适当的索引，可以显著提升递归项的执行效率。
4.  <strong>迭代次数控制</strong>：KingbaseES V9 内部对递归迭代次数有限制（通常默认较大，但可配置）。如果数据量极大且层级极深，建议评估是否适合使用递归查询，或者考虑在应用层预处理树形结构。

## 结语

电科金仓 KingbaseES V9 中的 CTE 递归查询功能，为处理树形和层级数据提供了一种优雅且高效的 SQL 解决方案。它让数据库引擎承担了复杂的遍历逻辑，开发者只需关注数据的起点和增长规则，无需编写冗长的嵌套查询或复杂的存储过程。

无论是组织架构管理、文件系统遍历，还是权限路径追踪，递归 CTE 都能以清晰的语法实现动态、深度的数据查询。掌握这一特性，能让你在 KingbaseES V9 中更从容地应对各类复杂业务场景。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
