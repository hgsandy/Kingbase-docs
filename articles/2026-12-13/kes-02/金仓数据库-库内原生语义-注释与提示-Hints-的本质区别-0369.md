# 金仓数据库｜库内原生语义：注释与提示(Hints)的本质区别

在电科金仓（原人大金仓）KingbaseES 数据库的日常开发与运维中，SQL 语句中经常会出现两种容易混淆的语义元素：用于记录说明的注释（Comment）和用于指导优化器的提示词（Hints）。虽然它们在语法上都以注释符号（如 `--` 或 `/* */`）呈现，但它们在数据库解析层面的角色截然不同。

注释属于<strong>元数据或代码文本</strong>，其核心作用是增强代码可读性或临时禁用代码，对数据库执行计划没有任何影响；而提示词（Hints）属于<strong>特殊的执行指令</strong>，其核心作用是将优化器指令传递给 KingbaseES 优化器，强制或建议其选择特定的执行计划。

## 字段注释与提示词：元数据与执行指令的对比

为了清晰界定两者的本质区别，我们需要从存储位置、作用范围及生效机制三个维度进行对照。

| 维度 | 字段注释 (Comments) | 提示词 (Hints) |
| :--- | :--- | :--- |
| <strong>本质属性</strong> | 对象级元数据或代码文本 | 语句级执行指令 |
| <strong>存储位置</strong> | 存储在数据字典中，与对象本身一起保存 | 存储在 SQL 语句文本中，作为执行的一部分 |
| <strong>作用范围</strong> | 针对单个模式或非模式对象 | 针对特定的 SQL 语句（SELECT/UPDATE 等） |
| <strong>执行影响</strong> | 服务器不计算注释文本，不影响执行 | 优化器读取指令，影响执行计划选择 |
| <strong>语法位置</strong> | 可出现在对象定义中或 SQL 语句任意位置 | 必须紧跟着 SELECT, UPDATE, INSERT, MERGE, DELETE 关键字 |

### 字段注释：作为元数据的存储机制

字段注释（或对象注释）是与单个模式或非模式对象关联的注释。在 KingbaseES 中，这类注释作为元数据存储在数据字典中，与对象本身的定义一起保存。这意味着注释是数据库对象生命周期的一部分，即使 SQL 脚本被删除，只要对象存在，其关联的注释依然保留在系统表中。

这种存储机制使得字段注释主要用于长期维护、文档生成或对象说明，它不参与 SQL 语句的运行时解析过程。

### 提示词 (Hints)：作为执行指令的生效机制

提示词（Hints）是 SQL 语句中的注释，用于将指令传递给 KingbaseES 数据库优化器。优化器使用这些 Hints 来选择语句的执行计划。

<strong>关键约束：</strong>
1.  <strong>位置约束</strong>：Hints 必须紧跟着 `SELECT`, `UPDATE`, `INSERT`, `MERGE`, 或 `DELETE` 关键字。
2.  <strong>开关约束</strong>：使用前必须开启 `enable_hint` 参数。如果该参数未开启，数据库将把 Hints 视为普通注释处理，忽略其指令作用。

## 实施运维关键差异与配置要求

在落地部署与排障时，针对这两类语义需要关注的核心配置项及注意事项如下：

### 1. 普通注释的语义与语法

普通注释的主要目的是记录代码，用户也可以使用它来禁用过时或未完成的代码。PL/SQL 编译器会忽略注释，服务器也不对注释文本进行计算。

<strong>支持的语法样式：</strong>
*   <strong>单行注释</strong>：以 `--` 开始，到行尾结束。
*   <strong>多行注释</strong>：以 `/*` 开始，以 `*/` 结束。支持嵌套注释。

<strong>注意事项：</strong>
*   注释可以出现在语句中的任何关键字、参数或标点符号之间。
*   某些用于输入 SQL 的工具（如 SQL*Plus）可能有额外限制，例如默认情况下多行注释内不能有空行。
*   注释文本可以包含数据库字符集中的任何可打印字符。

<strong>示例：</strong>
```sql
-- 创建表 student。
CREATE TABLE student(
    stu_no INT CONSTRAINT con_sno PRIMARY KEY,  -- 定义主键。
    stu_name CHAR(8) CONSTRAINT con_name NOT NULL,
    gender CHAR(2) CONSTRAINT con_gen CHECK(gender IN ('男','女')),
    birthday DATE,
    class VARCHAR(40)
); -- 有些列没有定义NOT NULL属性，因为默认是可NULL的。
```

### 2. 提示词 (Hints) 的配置与使用

由于 Hints 对执行计划有直接影响，因此在生产环境中使用需谨慎。

<strong>启用步骤：</strong>
1.  确保 KingbaseES 数据库实例的 `enable_hint` 参数已设置为 `on`。
2.  在 SQL 语句中，在 `SELECT` 等关键字后紧跟 Hints 注释。

<strong>示例：</strong>
```sql
-- 假设已开启 enable_hint 参数
SELECT /*+ FULL(t) */ * FROM my_table t;
```

<strong>排障建议：</strong>
*   如果 Hints 未生效，首先检查 `enable_hint` 参数状态。
*   检查 Hints 语法是否正确，特别是位置是否紧贴 SQL 关键字。
*   确认 Hints 内容是否符合 KingbaseES 优化器支持的指令集。

### 3. 总结

*   <strong>注释</strong>是“写给人类看的”，存储在数据字典或代码中，对数据库执行无影响。
*   <strong>提示词</strong>是“写给优化器看的”，必须开启 `enable_hint` 参数，且位置严格受限，直接影响执行计划。

在实际运维中，明确区分两者有助于快速定位 SQL 性能问题或代码维护问题。对于需要优化执行计划的场景，应使用 Hints 并配合 `enable_hint` 参数；对于需要记录业务逻辑或临时屏蔽代码的场景，应使用普通注释。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
