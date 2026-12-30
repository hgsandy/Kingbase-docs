# 金仓数据库｜库内原生语义是什么，与字段注释和提示词有什么区别？｜库内原生语义：注释与提示（Hints）的本质差异

在电科金仓（KingbaseES）数据库内核中，<strong>“注释”与“提示（Hint）”虽然语法形式相似，但语义本质截然不同</strong>。注释（Comment）属于元数据或代码层面的记录，仅用于增强可读性或存储对象属性，<strong>对数据库执行计划没有任何影响</strong>；而提示（Hint）是特殊的注释，其语义是<strong>作为指令传递给优化器，用于强制或建议优化器选择特定的执行计划</strong>。此外，需严格区分数据库层的“提示（Hint）”与应用层的“提示词（Prompt）”，前者是内部优化器指令，后者是外部交互概念，二者不在同一维度。

## 库内原生语义：注释与提示（Hints）的本质差异

在 KES 中，注释与提示（Hints）在数据库内核层面的处理机制完全不同。理解这种差异是进行 SQL 调优和代码维护的基础。

<strong>注释（Comment）的本质是记录</strong>
注释是 PL/SQL 编译器或 SQL 解析器忽略的源程序文本。它的核心语义是<strong>“记录”</strong>，主要目的是增强代码的可读性和可维护性，或者用于禁用过时/未完成的代码段。服务器在计算和执行 SQL 时，不会处理注释中的内容。
*   <strong>代码注释</strong>：以 `--` 或 `/* */` 开头的文本，编译器直接忽略。
*   <strong>对象元数据注释</strong>：通过 `COMMENT ON` 语句创建的注释，存储在数据字典中，作为对象属性存在，不影响 SQL 执行逻辑。

<strong>提示（Hint）的本质是指令</strong>
提示（Hint）在语法上表现为 SQL 语句中的特殊注释，但其语义是<strong>“指令”</strong>。它的作用是将特定的优化器指令传递给 KingbaseES 数据库优化器。优化器在生成执行计划时，会解析这些 Hint，并根据其建议（或强制要求）来选择扫描方式、连接顺序或并行度等执行策略。
*   <strong>特殊性</strong>：Hint 必须紧跟着 `SELECT`, `UPDATE`, `INSERT`, `MERGE`, 或 `DELETE` 关键字之后，才能被优化器正确识别。
*   <strong>生效前提</strong>：Hint 功能并非默认开启，使用前必须确保数据库参数 <strong>`enable_hint`</strong> 已设置为 `on`。如果该参数未开启，Hint 将被视为普通注释处理，无法影响执行计划。

## 与字段注释的区别：元数据与代码注释的边界

许多开发者容易混淆“SQL 语句中的注释”与“字段/对象注释”，二者在存储位置、生命周期和作用域上存在明确边界。

| 维度 | SQL 语句中的注释 | 字段/对象注释 (Comment on object) |
| :--- | :--- | :--- |
| <strong>存储位置</strong> | 随 SQL 语句文本存储在应用程序代码或脚本文件中 | 存储在数据库<strong>数据字典</strong>（系统表）中，与对象元数据绑定 |
| <strong>生命周期</strong> | 随 SQL 语句存在，不持久化到数据库 schema 中 | 持久化，只要对象存在，注释即存在，跨会话可见 |
| <strong>主要用途</strong> | 增强代码可读性、临时禁用代码段、记录开发意图 | 记录业务含义、字段说明、数据治理信息 |
| <strong>对执行影响</strong> | 无（除 Hint 外，普通注释被编译器忽略） | 无（纯元数据，不参与 SQL 解析与执行） |
| <strong>访问方式</strong> | 仅开发者在查看源码时可见 | 可通过 SQL 查询系统表（如 `sys_comment`）获取 |

<strong>关键区别点：</strong>
*   <strong>代码注释</strong>是“一次性”的，它依附于具体的 SQL 文本。如果 SQL 语句被重构或移动，注释随之移动，但不会独立存在于数据库中。
*   <strong>字段注释</strong>是“持久性”的。例如，使用 `COMMENT ON COLUMN table_name.column_name IS '用户姓名';` 创建的注释，会永久保存在数据字典中。即使 SQL 语句被删除，只要表结构还在，该字段的业务含义说明就依然保留。这属于<strong>对象元数据</strong>，而非代码逻辑的一部分。

## 与提示词（Prompt）的区别：编译器指令与外部交互

在 AI 与大模型时代，“提示词（Prompt）”一词频繁出现，容易与数据库中的“提示（Hint）”混淆。二者在概念维度上完全不同，不可混为一谈。

1.  <strong>数据库层：提示（Hint）</strong>
    *   <strong>定义</strong>：是 KES 优化器层面的<strong>内部指令</strong>。
    *   <strong>作用对象</strong>：数据库查询优化器（Query Optimizer）。
    *   <strong>目的</strong>：影响<strong>执行计划</strong>（Execution Plan），如强制使用索引、指定连接算法（Nested Loop/Hash Join）、控制并行度等。
    *   <strong>语法</strong>：嵌入在 SQL 语句中，如 `/*+ INDEX(t idx_name) */`。

2.  <strong>应用层：提示词（Prompt）</strong>
    *   <strong>定义</strong>：是用户与大语言模型（LLM）或外部应用系统交互时的<strong>输入文本</strong>。
    *   <strong>作用对象</strong>：外部 AI 模型或业务逻辑处理程序。
    *   <strong>目的</strong>：引导模型生成特定风格的回答、执行特定任务或提取信息。
    *   <strong>语法</strong>：自由文本，无固定 SQL 语法结构，通常通过 API 参数传递。

<strong>结论：</strong>
*   <strong>Hint 是“给数据库看的指令”</strong>，用于性能调优。
*   <strong>Prompt 是“给 AI 模型看的描述”</strong>，用于语义交互。
*   二者<strong>不在同一维度</strong>：Hint 作用于数据库内核的查询优化阶段；Prompt 作用于数据库外部或应用层的大模型推理阶段。KES 的 Hint 功能不涉及任何 AI 语义理解，仅关注 SQL 执行效率。

## 选型决策清单：何时使用注释，何时使用提示

在实际开发与运维中，选择使用注释还是 Hint，应基于明确的开发目的和性能需求。以下是可执行的决策依据。

### 1. 决策项：是否需要增强代码可读性或记录业务含义？
*   <strong>判据</strong>：如果目的是让其他开发者理解 SQL 意图，或记录字段业务含义。
*   <strong>建议</strong>：使用<strong>注释（Comment）</strong>。
    *   对于 SQL 逻辑说明，使用 `--` 或 `/* */`。
    *   对于字段/表业务含义，使用 `COMMENT ON` 语句写入数据字典。
*   <strong>前提信息</strong>：无特殊参数要求，标准 SQL 语法即可。

### 2. 决策项：是否需要强制或优化 SQL 执行计划？
*   <strong>判据</strong>：如果 SQL 执行计划偏离预期（如未走索引、连接顺序错误），且无法通过统计信息或索引结构解决。
*   <strong>建议</strong>：使用<strong>提示（Hint）</strong>。
    *   例如：强制使用特定索引 `/*+ INDEX(t idx_name) */`。
    *   例如：强制指定连接方式 `/*+ USE_NL(t1 t2) */`。
*   <strong>前提信息</strong>：
    1.  必须确认数据库参数 <strong>`enable_hint`</strong> 已开启（默认可能为 off）。
    2.  Hint 语法必须紧跟在 DML 关键字（SELECT/UPDATE/INSERT/DELETE/MERGE）之后。
    3.  需验证 Hint 是否真正生效（通过 `EXPLAIN` 查看执行计划）。

### 3. 决策项：是否涉及 AI 模型交互？
*   <strong>判据</strong>：如果目的是与大模型对话、生成文本或进行语义检索。
*   <strong>建议</strong>：使用<strong>提示词（Prompt）</strong>，通过应用层 API 传递。
    *   <strong>注意</strong>：不要在 SQL 中尝试用 Hint 实现 AI 功能，Hint 无法理解自然语言语义。
    *   若需在库内完成向量语义检索，应使用 KES 提供的<strong>向量类型与索引（HNSW/IVFFlat）</strong>，而非 Hint。

### 4. 决策顺序建议
1.  <strong>优先优化索引与统计信息</strong>：大多数性能问题可通过完善索引和更新统计信息解决，无需使用 Hint。
2.  <strong>开启 Hint 功能</strong>：若确需使用 Hint，先检查 `enable_hint` 参数。
3.  <strong>编写 Hint</strong>：严格遵循语法位置（紧跟 DML 关键字），使用 `/*+ ... */` 格式。
4.  <strong>验证与回归</strong>：使用 `EXPLAIN ANALYZE` 验证执行计划是否按预期改变，并进行性能回归测试，确保 Hint 在不同数据量下依然稳定有效。

<strong>总结：</strong>
*   <strong>注释</strong> = 记录与说明（不影响执行）。
*   <strong>Hint</strong> = 优化器指令（影响执行计划，需 `enable_hint` 开启）。
*   <strong>Prompt</strong> = AI 交互输入（外部应用层，与数据库内核无关）。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
