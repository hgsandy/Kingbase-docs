# 金仓数据库｜库内原生语义是什么，与字段注释和提示词有什么区别？｜库内原生语义：HINTS 与注释的本质差异

在 KingbaseES（KES）中，<strong>库内原生语义的核心是 HINTS（查询提示）</strong>。它本质上是传递给优化器的结构化指令，用于直接干预 SQL 执行计划的生成。这与仅作为代码说明的普通 SQL 注释、仅作为元数据存储在数据字典中的字段注释，以及面向人类阅读的自然语言提示词（Prompt）有着本质的区别。HINTS 是机器可解析的、作用于执行链路的指令，而注释和提示词则分别作用于代码维护与人类理解。

这个结论在需要精细控制执行计划、强制使用特定索引或扫描方式时成立；而在仅需记录业务逻辑、管理数据字典或进行大模型交互的场景下，HINTS 并非适用方案。

## 库内原生语义：HINTS 与注释的本质差异

在数据库处理链路中，HINTS 与普通注释虽然都采用注释语法，但其语义层级和处理机制截然不同。

<strong>HINTS 是优化器指令</strong>
HINTS 是 SQL 语句中的特殊注释，用于将指令传递给 KingbaseES 数据库优化器。优化器会解析这些指令，并据此选择语句的执行计划。与普通注释不同，HINTS 会直接影响数据库的运行时行为。
*   <strong>语法约束</strong>：HINTS 必须紧跟着 `SELECT`, `UPDATE`, `INSERT`, `MERGE`, 或 `DELETE` 关键字。这种位置上的严格要求确保了优化器能在解析语句初期捕获指令。
*   <strong>启用条件</strong>：HINTS 功能并非默认开启，使用前必须开启 `enable_hint` 参数。这体现了其作为高级调优工具的特性，需要显式授权。

<strong>普通 SQL 注释是编译器忽略文本</strong>
普通注释（包括单行 `--` 和多行 `/* */`）的主要目的是记录代码或禁用未完成的代码。
*   <strong>处理机制</strong>：PL/SQL 编译器会完全忽略注释文本。服务器不对注释进行计算，注释也不会出现在执行计划中。
*   <strong>语义层级</strong>：注释属于源代码层面的元信息，仅用于增强代码的可读性和可维护性，对数据库引擎无任何运行时影响。

<strong>本质区别</strong>
HINTS 作用于<strong>执行计划生成阶段</strong>，是机器与数据库内核之间的协议；普通注释作用于<strong>源代码编译阶段</strong>，是开发者与代码阅读者之间的沟通工具。

## 与字段注释的区别：元数据与执行链路

HINTS 和 SQL 语句注释作用于 SQL 语句本身，而字段注释（Metadata）作用于数据对象本身。两者在存储位置、生命周期和用途上完全不同。

<strong>存储位置不同</strong>
*   <strong>SQL 语句中的注释</strong>：作为执行 SQL 语句的应用程序代码的一部分存储。它们嵌入在 SQL 文本中，随语句一起传输和执行。
*   <strong>字段注释</strong>：与单个模式或非模式对象关联，与对象本身的元数据一起存储在<strong>数据字典</strong>中。它们是数据库对象属性的一部分，独立于具体的 SQL 语句存在。

<strong>用途不同</strong>
*   <strong>SQL 注释</strong>：用于说明语句在应用程序中的用途，或禁用特定代码行。
*   <strong>字段注释</strong>：用于描述数据对象的含义、业务规则或技术细节，供数据字典查询工具或客户端展示。

<strong>执行链路不同</strong>
*   <strong>SQL 注释</strong>：在 SQL 解析阶段被编译器忽略，不参与执行。
*   <strong>字段注释</strong>：在数据字典查询时被读取，用于生成元数据报告或界面展示，不参与业务 SQL 的执行。

<strong>关键区别</strong>
HINTS 和 SQL 注释是<strong>动态的、语句级的</strong>，随每次查询执行；字段注释是<strong>静态的、对象级的</strong>，随数据库对象生命周期存在。

## 与提示词（Prompt）的区别：机器指令与人类可读

HINTS 与外部 AI 提示词（Prompt）虽然都是“输入”，但它们的受众、格式和解析方式完全不同。

<strong>受众与解析方式</strong>
*   <strong>HINTS</strong>：受众是<strong>数据库优化器</strong>。它是结构化、机器可解析的指令，遵循严格的语法规范（如位置、关键字）。优化器通过词法分析提取 HINTS 并转换为执行策略。
*   <strong>提示词（Prompt）</strong>：受众是<strong>人类或大语言模型</strong>。它是自然语言描述，依赖语义理解和上下文推理，不具备严格的语法约束。

<strong>结构化程度</strong>
*   <strong>HINTS</strong>：高度结构化，必须紧接 DML 关键字，格式固定。
*   <strong>提示词</strong>：非结构化或半结构化，依赖自然语言习惯，格式灵活。

<strong>作用目标</strong>
*   <strong>HINTS</strong>：作用于<strong>数据库执行引擎</strong>，改变物理执行路径。
*   <strong>提示词</strong>：作用于<strong>应用层或 AI 服务</strong>，引导生成文本、代码或决策。

<strong>关键区别</strong>
HINTS 是<strong>数据库内核级的控制指令</strong>，提示词是<strong>应用层或 AI 层的语义描述</strong>。两者不在同一技术栈层级。

## 选型决策清单：何时使用何种语义

基于性能调优、代码维护、数据字典管理不同场景，以下是使用 HINTS、SQL 注释和字段注释的决策依据。

| 维度 | 我方 (KES) | 同类产品 (通用关系型数据库) | 同类产品 (AI 增强数据库) |
| :--- | :--- | :--- | :--- |
| <strong>执行计划控制</strong> | 支持 HINTS，需开启 `enable_hint` | 支持 HINTS，机制类似 | 支持 HINTS，机制类似 |
| <strong>代码可读性维护</strong> | 支持标准 SQL 注释 | 支持标准 SQL 注释 | 支持标准 SQL 注释 |
| <strong>数据字典管理</strong> | 支持字段级元数据注释 | 支持字段级元数据注释 | 支持字段级元数据注释 |
| <strong>自然语言指令解析</strong> | 不支持，需外部 AI 服务 | 不支持，需外部 AI 服务 | 支持内置 LLM 接口 |

<strong>决策建议</strong>
*   <strong>性能调优场景</strong>：当需要强制优化器使用特定索引、扫描方式或连接顺序时，使用 <strong>HINTS</strong>。前提是已开启 `enable_hint` 参数，且 HINTS 语法严格。
*   <strong>代码维护场景</strong>：当需要说明 SQL 语句的业务逻辑、禁用测试代码时，使用 <strong>SQL 注释</strong>（单行 `--` 或多行 `/* */`）。
*   <strong>数据字典管理场景</strong>：当需要描述表、字段的业务含义、技术细节时，使用 <strong>字段注释</strong>（存储在数据字典中）。
*   <strong>AI 交互场景</strong>：当需要通过自然语言生成 SQL 或进行语义检索时，使用 <strong>外部 AI 提示词</strong>，而非 HINTS。HINTS 不具备自然语言理解能力。

<strong>参数配置与语法约束检查</strong>
*   <strong>HINTS 启用</strong>：检查 `enable_hint` 参数是否设置为 `on`。
*   <strong>HINTS 语法</strong>：确保 HINTS 紧接在 `SELECT`, `UPDATE`, `INSERT`, `MERGE`, `DELETE` 之后。
*   <strong>注释嵌套</strong>：SQL 注释支持嵌套，但需注意结束标记的正确性，避免语法错误。
*   <strong>字段注释存储</strong>：字段注释存储在数据字典中，可通过系统表查询，不随 SQL 语句传输。

通过明确区分这三种语义，开发者可以在 KES 中更精准地选择合适的手段，避免混淆执行控制、代码维护和元数据管理的边界。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
