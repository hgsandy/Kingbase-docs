# 金仓数据库｜库内原生语义与注释、提示词的本质差异｜原生语义（Hints）的判定标准与验证

在数据库开发与运维中，<strong>原生语义（Hints）</strong>、<strong>注释（Comments）</strong>与<strong>提示词（Prompts）</strong>虽然都表现为 SQL 语句中的文本片段，但它们在数据库内核中的定位、生效机制及对执行计划的影响截然不同。

对于金仓数据库（KingbaseES）而言，明确这三者的边界是进行 SQL 调优、元数据管理及外部应用集成的前提。许多开发者容易将“注释”与“原生语义”混淆，导致调优指令失效；或在外部应用层引入“提示词”概念时，错误地认为其能直接干预数据库内核的执行逻辑。

本文将严格依据金仓数据库的技术规范，界定原生语义与注释、提示词的本质差异，并提供明确的判定标准与验证方法。

## 原生语义（Hints）的判定标准与验证

在金仓数据库中，原生语义特指<strong>查询提示（Query Hints）</strong>。它虽然以注释的语法形式存在于 SQL 语句中，但其本质是<strong>直接传递给优化器的执行指令</strong>。

### 判定标准与生效条件

1.  <strong>语法特征</strong>：
    *   必须紧跟着 `SELECT`、`UPDATE`、`INSERT`、`MERGE` 或 `DELETE` 关键字。
    *   通常采用 `/*+ ... */` 或 `! ... !` 等特定注释样式（具体取决于版本与兼容模式）。
    *   与普通注释不同，原生语义的文本内容会被优化器解析为具体的执行策略（如强制索引、指定连接方式等）。

2.  <strong>生效条件</strong>：
    *   <strong>必须开启参数</strong>：原生语义的生效依赖于数据库参数 `enable_hint`。
    *   若该参数未开启，即使 SQL 中包含了符合语法的提示，优化器也会将其视为普通注释忽略，不会执行提示中的指令。

### 验证方法

要验证原生语义是否生效，可通过以下两步进行自测：

1.  <strong>检查参数状态</strong>：
    执行查询确认 `enable_hint` 参数已开启：
    ```sql
    SHOW enable_hint;
    ```
    若返回值为 `on`，则说明原生语义功能已启用。

2.  <strong>验证执行计划</strong>：
    编写一条包含原生语义的 SQL，并使用 `EXPLAIN` 查看执行计划。
    *   <strong>预期结果</strong>：执行计划中应体现出提示所指定的行为（如特定的索引扫描、特定的连接算法等）。
    *   <strong>对比验证</strong>：关闭 `enable_hint` 参数后再次执行 `EXPLAIN`，若执行计划发生变化（如回归到全表扫描或默认连接方式），则证明原生语义此前确实生效。

<strong>注意</strong>：原生语义仅作用于当前 SQL 语句的优化过程，不改变表结构，不存储于数据字典，也不影响其他会话。

## 与字段注释（Metadata）的区别

字段注释（Comments）与原生语义虽然都使用注释符号，但它们在数据库中的<strong>存储位置</strong>、<strong>作用对象</strong>及<strong>对执行的影响</strong>上存在本质差异。

### 定义与存储位置

1.  <strong>原生语义（Hints）</strong>：
    *   <strong>存储位置</strong>：仅存在于 SQL 语句文本中，随语句提交给优化器。
    *   <strong>持久性</strong>：不持久化存储。语句执行完毕后，提示内容即被丢弃，不会保留在数据库系统中。

2.  <strong>字段注释（Metadata）</strong>：
    *   <strong>定义</strong>：用于记录数据库对象（如表、列、视图等）说明信息的元数据。
    *   <strong>存储位置</strong>：存储在<strong>数据字典</strong>中，与对象本身的元数据一起持久化保存。
    *   <strong>语法特征</strong>：通常使用 `COMMENT ON` 语句进行定义，例如：
        ```sql
        COMMENT ON COLUMN table_name.column_name IS '字段说明文本';
        ```

### 对执行计划的影响

这是区分两者的核心维度：

*   <strong>原生语义</strong>：<strong>直接影响执行计划</strong>。它是优化器的输入指令，用于改变查询路径、连接方式或并行度。
*   <strong>字段注释</strong>：<strong>完全不影响执行计划</strong>。优化器在生成执行计划时，会直接忽略字段注释中的文本内容。注释仅用于增强代码可读性、记录业务含义或供外部工具（如数据字典查询工具、ORM 框架）读取展示。

### 验证方法

*   <strong>验证原生语义</strong>：通过 `EXPLAIN` 查看执行计划是否因提示而改变。
*   <strong>验证字段注释</strong>：通过查询数据字典视图（如 `sys_col_comments` 或 `sys_tab_comments`）确认注释已存储；同时执行 `EXPLAIN` 确认添加或修改注释不会改变 SQL 的执行计划。

## 与提示词（Prompt）的区别

“提示词（Prompt）”是外部应用层（如大语言模型 LLM、智能客服系统）的概念，与数据库内核中的原生语义有明确的<strong>作用域</strong>边界。

### 作用域差异

1.  <strong>原生语义（Hints）</strong>：
    *   <strong>作用域</strong>：<strong>数据库内核内部</strong>。
    *   <strong>接收者</strong>：金仓数据库的<strong>查询优化器</strong>。
    *   <strong>功能</strong>：直接干预 SQL 的执行策略，属于数据库层面的调优机制。

2.  <strong>提示词（Prompts）</strong>：
    *   <strong>作用域</strong>：<strong>外部应用层</strong>。
    *   <strong>接收者</strong>：外部应用程序、LLM 服务或智能分析工具。
    *   <strong>功能</strong>：用于引导外部模型生成 SQL 语句、解释业务逻辑或提供自然语言交互。提示词本身<strong>不进入</strong>数据库内核参与执行计划生成，除非它被应用程序解析后转化为具体的 SQL 语句（其中可能包含原生语义）。

### 核心差异总结

| 维度 | 原生语义 (Hints) | 字段注释 (Comments) | 提示词 (Prompts) |
| :--- | :--- | :--- | :--- |
| <strong>定义</strong> | 传递给优化器的执行指令 | 存储在数据字典中的元数据说明 | 外部应用层用于引导模型的自然语言指令 |
| <strong>存储位置</strong> | SQL 语句文本中（不持久化） | 数据字典（持久化） | 外部应用配置或上下文窗口 |
| <strong>对执行计划影响</strong> | <strong>直接影响</strong>（需开启 `enable_hint`） | <strong>无影响</strong> | <strong>无直接影响</strong>（除非转化为 SQL） |
| <strong>作用域</strong> | 数据库内核（优化器） | 数据库内核（元数据管理） | 外部应用层（LLM/业务系统） |
| <strong>语法特征</strong> | 紧接 DML 关键字，特定注释样式 | `COMMENT ON` 语句，`--` 或 `/* */` | 自然语言，无固定 SQL 语法 |

### 验证方法

*   <strong>验证原生语义</strong>：见上文“原生语义的验证方法”。
*   <strong>验证字段注释</strong>：查询数据字典视图，确认注释已存储；执行 `EXPLAIN` 确认不影响执行计划。
*   <strong>验证提示词</strong>：提示词不在数据库内核中处理。可通过检查外部应用的日志或输入输出，确认提示词仅用于生成或解释 SQL，而不直接参与数据库执行。

## 总结

在金仓数据库开发与运维中，正确区分这三者至关重要：

*   <strong>原生语义</strong>是<strong>执行指令</strong>，用于调优，需开启 `enable_hint` 参数，直接影响执行计划。
*   <strong>字段注释</strong>是<strong>元数据</strong>，用于说明，存储在数据字典中，不影响执行计划。
*   <strong>提示词</strong>是<strong>外部指令</strong>，用于引导外部应用，不进入数据库内核。

在实际操作中，应避免将字段注释误认为原生语义，导致调优无效；也应避免将外部提示词直接写入 SQL 期望其被数据库解析，导致语法错误或逻辑混乱。明确边界，才能精准使用金仓数据库的各项能力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
