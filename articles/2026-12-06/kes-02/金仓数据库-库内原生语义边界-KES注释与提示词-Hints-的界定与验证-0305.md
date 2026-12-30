# 金仓数据库｜库内原生语义边界：KES注释与提示词(Hints)的界定与验证

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c4379c5b-9127-4325-ad41-5b6e12c74e62.webp)

在数据库开发过程中，开发者经常混淆“注释”、“字段元数据”与“查询提示(Hints)”的概念。这三者在 KES（KingbaseES）中有着截然不同的语义边界、存储位置与执行期行为。理解这些差异，是编写高质量、可维护且性能可控 SQL 与 PL/SQL 代码的基础。

## 库内原生语义的界定与分类

在 KES 中，<strong>注释</strong>是 PL/SQL 编译器与 SQL 解析器直接忽略的源程序文本。其核心原生语义是<strong>“记录代码”</strong>，用于增强代码可读性，或在调试时禁用过时/未完成的代码。

KES 原生支持两种注释样式，它们在语法和语义上有着严格界定：

1. <strong>单行注释</strong>：以 `--` 开头，直到行尾结束。
2. <strong>块注释</strong>：以 `/*` 开始，以 `*/` 结束，可跨越多行，且支持嵌套。

在 PL/SQL (PL/pgSQL) 中，注释作为源代码的一部分被编译器忽略，不参与执行。

<strong>提示(Hints)</strong> 则是 SQL 语句中一种特殊的注释，其原生语义是<strong>“将指令传递给优化器”</strong>。优化器利用这些指令来选择语句的执行计划。与普通注释不同，Hints 具有明确的语法约束：必须紧跟着 `SELECT`, `UPDATE`, `INSERT`, `MERGE`, 或 `DELETE` 关键字。

## 与字段注释的区别：执行期行为与存储位置

许多开发者容易将 SQL 语句中的“原生注释”与数据库对象级“字段注释”混淆。在 KES 中，这两者在存储位置、执行期表现及维护对象上存在本质差异。

<strong>原生注释</strong>作为执行 SQL 语句的应用程序代码的一部分，直接存储在代码块中。服务器在编译和执行阶段<strong>不对注释进行计算</strong>，也不会将其纳入执行计划。其作用是辅助开发人员阅读和维护代码。

<strong>字段注释</strong>（对象级元数据）则与单个模式或非模式对象关联，与对象本身的元数据一起存储在<strong>数据字典</strong>中。它属于数据库对象的固有属性，而非单纯的代码文本。

| 维度 | 为什么重要 | 怎么验证 | 我方在该维度的具体取值 |
| :--- | :--- | :--- | :--- |
| <strong>存储位置</strong> | 决定注释是作为代码的一部分还是对象元数据存在，影响版本管理与元数据查询。 | 查询数据字典视图（如 `sys_col_description`）查看字段级注释；在代码编辑器中查看 SQL 文本。 | 原生注释存储在代码块中；字段注释存储在数据字典中。 |
| <strong>执行期行为</strong> | 决定注释是否影响数据库的编译、执行或优化过程。 | 执行包含注释的 SQL 语句，观察执行计划是否变化；对比开启/关闭注释后的性能表现。 | 原生注释在编译期被忽略，不参与执行；字段注释作为元数据保留，不影响执行。 |
| <strong>维护对象</strong> | 明确注释是归属于应用程序代码还是数据库对象本身。 | 尝试修改代码中的注释与数据字典中的字段注释，观察对应用程序和数据库对象的影响。 | 原生注释由应用程序代码维护；字段注释由数据库管理员或 DDL 语句维护。 |

## 与提示词(Hints)的区别：优化器干预与语法约束

<strong>普通注释</strong>与<strong>查询提示(Hints)</strong> 在功能、语法约束及开关参数上存在显著差异。普通注释仅用于文档记录，而 Hints 则直接干预执行计划。

在功能上，普通注释用于说明语句在应用程序中的用途，<strong>除提示外，SQL 语句中的注释不会影响语句的执行</strong>。而 Hints 是专门用于将指令传递给 KES 优化器，优化器使用 Hints 来选择语句的执行计划。

在语法约束上，普通注释可以出现在语句中的任何关键字、参数或标点符号之间。例如，可以在 `SELECT` 字段列表中间、`FROM` 子句前后随意插入。而 Hints 有严格的语法位置限制：<strong>必须紧跟着 `SELECT`, `UPDATE`, `INSERT`, `MERGE`, 或 `DELETE` 关键字</strong>。

在开关参数上，普通注释无需任何配置即可生效。而 Hints 功能使用前需确认 `enable_hint` 参数已开启。

| 维度 | 为什么重要 | 怎么验证 | 我方在该维度的具体取值 |
| :--- | :--- | :--- | :--- |
| <strong>功能定位</strong> | 区分代码文档与性能调优指令，避免误用注释进行性能干预。 | 编写包含普通注释和 Hints 的 SQL，观察执行计划是否因 Hints 而改变。 | 普通注释仅用于文档记录；Hints 用于执行计划干预。 |
| <strong>语法约束</strong> | 确保 Hints 被优化器正确识别，避免因位置错误导致优化器忽略指令。 | 尝试将 Hints 放置在非关键字后的位置，观察是否报错或被忽略。 | 普通注释可出现在语句中任何关键字、参数或标点符号之间；Hints 必须紧跟着 `SELECT`, `UPDATE`, `INSERT`, `MERGE`, 或 `DELETE` 关键字。 |
| <strong>开关参数</strong> | 明确 Hints 功能的启用条件，避免在未开启参数时误以为功能不支持。 | 查询 `enable_hint` 参数值，尝试开启或关闭该参数，观察 Hints 是否生效。 | 普通注释无需开关参数；Hints 使用前需确认 `enable_hint` 参数已开启。 |

## 验证与自查方法

要准确验证 KES 中原生语义的边界，可以通过以下具体的 SQL 操作与参数检查方法进行自查。

<strong>1. 验证原生注释的执行期行为</strong>

原生注释在编译和执行期被完全忽略。可以通过执行包含大量注释的复杂 SQL 语句，并查看其执行计划，确认注释部分未对执行计划产生任何影响。

```sql
-- 这是一个单行注释，不应影响执行
SELECT /* 这是一个块注释，不应影响执行 */ last_name, employee_id
FROM employees e
WHERE e.department_id = 10;
```

<strong>2. 验证字段注释的存储位置</strong>

字段注释存储在数据字典中。可以通过查询系统视图来验证字段级注释的存在与内容。

```sql
-- 查询表字段的注释信息
SELECT col_description(c.oid, a.attnum) as comment
FROM pg_class c
JOIN pg_attribute a ON a.attrelid = c.oid
WHERE c.relname = 'your_table_name'
  AND a.attnum > 0
  AND NOT a.attisdropped;
```

<strong>3. 验证 Hints 的语法约束与参数</strong>

首先，检查 `enable_hint` 参数是否开启。如果未开启，Hints 将被视为普通注释而被忽略。

```sql
-- 查看 enable_hint 参数当前值
SHOW enable_hint;

-- 如果未开启，则设置为 on
SET enable_hint = on;
```

其次，验证 Hints 的语法约束。尝试将 Hints 放置在 `SELECT` 关键字之后，观察是否被优化器识别。

```sql
-- 正确的 Hints 位置：紧跟着 SELECT 关键字
SELECT /*+ INDEX(t idx_name) */ *
FROM your_table t
WHERE id = 1;

-- 错误的 Hints 位置：放在 WHERE 子句后，可能被忽略或报错
SELECT *
FROM your_table t
WHERE /*+ INDEX(t idx_name) */ id = 1;
```

<strong>4. 验证 Hints 对执行计划的影响</strong>

在开启 `enable_hint` 后，通过对比开启和关闭 Hints 时的执行计划，验证 Hints 是否成功干预了优化器的选择。

```sql
-- 开启 Hints，查看执行计划
SET enable_hint = on;
EXPLAIN SELECT /*+ INDEX(t idx_name) */ *
FROM your_table t
WHERE id = 1;

-- 关闭 Hints，查看执行计划
SET enable_hint = off;
EXPLAIN SELECT *
FROM your_table t
WHERE id = 1;
```

通过上述验证方法，可以清晰地区分 KES 中注释、字段元数据与 Hints 的语义边界，确保在开发过程中正确使用这些原生语义特性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
