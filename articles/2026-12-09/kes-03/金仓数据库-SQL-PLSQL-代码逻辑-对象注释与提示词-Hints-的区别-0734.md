# 金仓数据库｜SQL/PLSQL 代码逻辑、对象注释与提示词（Hints）的区别

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a6ef8e74-ef60-4129-96ae-b175f723d794.webp)

在电科金仓（KES）数据库的开发与运维中，文本形态的准确使用直接影响代码的执行结果与系统性能。许多用户容易混淆<strong>[SQL/PLSQL 代码逻辑](https://bbs.kingbase.com.cn/knowledge/kes/PLSQL/PLSQL过程和语句/PLSQL语句/PLSQL程序结构-PLSQL中的流程控制)</strong>、<strong>对象注释</strong>与<strong>提示词（Hints）</strong>。这三者在数据库中的定义、存储位置、生效机制及作用对象完全不同。

本文将明确这三者的概念界定，并从存储位置、生效机制、语法规范、作用对象四个维度进行对照说明，最后给出使用场景与注意事项。

## SQL/PLSQL 代码逻辑、对象注释、提示词的概念界定

在 KES 中，这三种文本形态分别对应代码逻辑、元数据描述与优化器指令。

<strong>SQL/PLSQL 代码逻辑</strong>
SQL/PLSQL 代码逻辑是指遵循 SQL/PLSQL 标准语法的代码结构，由数据库引擎解析执行。注释会被忽略，不影响执行。例如，`SELECT * FROM table` 中的 `SELECT` 和 `FROM` 就是标准语法，决定了查询的基本动作。

<strong>对象注释</strong>
对象注释是指与单个模式或非模式对象关联的注释，与对象本身的元数据一起存储在数据字典中。它主要用于描述表、列等对象的含义，供开发人员或数据字典查询使用，不参与 SQL 语句的执行。

<strong>提示词（Hints）</strong>
提示词（Hints）是指 SQL 语句中传递给优化器的指令，用于选择执行计划。Hints 是一种特殊的注释，需要开启 `enable_hint` 参数，且必须紧接 `SELECT`、`UPDATE`、`INSERT`、`MERGE` 或 `DELETE` 关键字。

## 核心差异维度对照

以下从存储位置、生效机制、语法规范、作用对象四个维度对比三者的区别。

| 维度 | SQL/PLSQL 代码逻辑 | 对象注释 | 提示词（Hints） |
| :--- | :--- | :--- | :--- |
| <strong>存储位置</strong> | 应用程序代码或 SQL 脚本中 | 数据字典中（与对象元数据关联） | SQL 语句内部（紧跟关键字） |
| <strong>生效机制</strong> | 数据库引擎解析执行 | 静态元数据，供查询或工具读取 | 动态优化器指令，影响执行计划 |
| <strong>语法规范</strong> | 遵循 SQL/PLSQL 标准语法 | 使用 `COMMENT ON` 语句创建 | 特殊注释格式，需开启 `enable_hint` |
| <strong>作用对象</strong> | 决定业务逻辑与数据操作 | 描述对象含义，辅助开发与维护 | 指导优化器选择特定执行路径 |

### 存储位置差异
- <strong>SQL/PLSQL 代码逻辑</strong>：作为应用程序代码的一部分存储，直接由服务器解析执行。
- <strong>对象注释</strong>：与单个模式或非模式对象关联，存储在数据字典中。
- <strong>提示词（Hints）</strong>：作为 SQL 语句中的注释存储，紧跟着 `SELECT`、`UPDATE` 等关键字。

### 生效机制差异
- <strong>SQL/PLSQL 代码逻辑</strong>：决定 SQL 语句的实际执行逻辑，如查询哪些列、过滤哪些行。
- <strong>对象注释</strong>：静态元数据，不参与 SQL 执行，仅用于描述对象。
- <strong>提示词（Hints）</strong>：动态优化器指令，影响执行计划的选择，如强制使用特定索引。

### 语法规范差异
- <strong>SQL/PLSQL 代码逻辑</strong>：遵循 SQL/PLSQL 标准语法，如 `SELECT ... FROM ... WHERE ...`。
- <strong>对象注释</strong>：使用 `COMMENT ON` 语句创建，如 `COMMENT ON COLUMN table.column IS '描述';`。
- <strong>提示词（Hints）</strong>：特殊注释格式，需开启 `enable_hint` 参数，且必须紧接关键字。

### 作用对象差异
- <strong>SQL/PLSQL 代码逻辑</strong>：作用于数据操作本身，决定查询结果。
- <strong>对象注释</strong>：作用于对象描述，辅助开发与维护。
- <strong>提示词（Hints）</strong>：作用于优化器，影响执行计划。

## 使用场景与注意事项

### 何时使用对象注释
对象注释主要用于描述表、列等对象的含义，辅助开发与维护。例如，在创建表时添加注释，说明列的业务含义。

```sql
COMMENT ON COLUMN employees.salary IS '员工月薪，单位为元';
```

### 何时使用提示词（Hints）
提示词（Hints）用于指导优化器选择特定的执行计划。例如，强制使用特定索引或禁用并行查询。

<strong>注意事项：</strong>
- 使用前需要开启 `enable_hint` 参数。
- Hints 必须紧跟着 `SELECT`、`UPDATE`、`INSERT`、`MERGE` 或 `DELETE` 关键字。
- Hints 是 SQL 语句中的注释，用于将指令传递给优化器。

```sql
-- 开启 enable_hint 参数后，可以使用 Hints
SELECT /*+ INDEX(employees idx_emp_salary) */ * FROM employees;
```

### SQL 语句中普通注释的局限性
SQL 语句中的普通注释（以 `--` 或 `/* */` 开头）仅用于代码可读性，服务器不计算，不影响执行。

<strong>局限性：</strong>
- 普通注释不会影响语句的执行。
- 普通注释不能用于传递优化器指令。
- 普通注释仅用于代码说明或禁用代码。

```sql
-- 这是一行普通注释，不影响执行
/* 这是一个多行普通注释，不影响执行 */
```

### 总结
- <strong>SQL/PLSQL 代码逻辑</strong>：决定业务逻辑，由引擎解析执行。
- <strong>对象注释</strong>：描述对象含义，存储在数据字典。
- <strong>提示词（Hints）</strong>：指导优化器，影响执行计划。

正确区分这三者，有助于提高代码可读性、优化查询性能，并避免常见的开发误区。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
