# 金仓数据库｜业务人员自然语言查询企业数据：KES PoC验证方案

对于业务人员无法编写 SQL 查询企业数据的需求，核心在于评估金仓数据库（KingbaseES）是否具备<strong>自然语言转 SQL（NL2SQL）</strong>能力，以及通过何种架构实现这一目标。

KingbaseES 作为关系型数据库内核，其核心职责是提供标准 SQL 语法支持、事务处理与多模数据存储。在评估“业务人员能否直接用自然语言查询”时，必须明确：<strong>KES 数据库内核本身并不内置大模型（LLM）推理引擎或 NL2SQL 转换模块</strong>。这意味着，业务人员无法直接在数据库内部通过自然语言完成查询。

要实现这一目标，必须采用<strong>应用层集成</strong>或<strong>外部中间件</strong>方案。本文档旨在为技术评估团队提供一套可复用的 PoC（概念验证）设计框架，帮助读者验证通过外部 AI 组件或应用层集成 NL2SQL 的可行性、准确率及性能边界。

## 自然语言查询（NL2SQL）能力边界与定位

在评估 KES 是否支持自然语言查询前，必须厘清数据库内核与 AI 应用层的边界。

<strong>KES 的定位是数据底座</strong>，而非 AI 推理平台。根据产品能力基线，KES 提供了库内 ONNX 推理引擎，但这主要用于执行预训练的模型（如向量检索、特定业务逻辑推理），而非动态生成 SQL 的大语言模型。KES 遵循标准 SQL 语法，支持复杂的 DML（数据操纵语言）、DCL（数据控制语言）及 PL/SQL 过程化扩展，但<strong>不包含</strong>将自然语言实时解析为 SQL 的内置组件。

<strong>业务人员直接查询的可行性边界</strong>：

1.  <strong>原生不支持</strong>：KES 数据库内核无法直接接收自然语言指令并返回结果。
2.  <strong>集成路径</strong>：必须通过“前端应用层”或“AI 中间件”作为桥梁。架构通常为：`业务人员提问 -> AI 大模型（LLM）解析 -> 生成 SQL -> KES 执行 -> 返回结果`。
3.  <strong>性能与延迟</strong>：由于增加了 LLM 解析与 SQL 生成环节，查询延迟将显著高于原生 SQL 查询。在 PoC 中需重点验证这一延迟是否在业务可接受范围内（例如，简单查询是否在秒级返回）。

<strong>关键结论</strong>：KES 本身不支持 NL2SQL，但作为执行引擎，它可以完美承接由外部组件生成的标准 SQL。评估重点应从“KES 是否支持 NL2SQL”转移到“<strong>KES 执行外部生成的 SQL 的性能、准确率及权限控制机制</strong>”。

## 验证假设与测试设计

基于上述边界，PoC 的核心假设是：<strong>通过集成外部 NL2SQL 引擎，业务人员可以使用自然语言查询 KES 中的数据，且查询结果准确、响应时间在可接受范围内。</strong>

测试设计需覆盖从简单到复杂的场景，并重点考察语义歧义的处理能力。

### 测试场景设计

1.  <strong>简单查询（单表/基础聚合）</strong>
    *   <strong>自然语言</strong>：“查询上个月销售额最高的前 10 个产品。”
    *   <strong>预期 SQL</strong>：`SELECT product_name, SUM(sales_amount) FROM sales_table WHERE sale_date >= ... GROUP BY product_name ORDER BY SUM(sales_amount) DESC LIMIT 10;`
    *   <strong>验证点</strong>：SQL 生成准确率、执行结果与预期是否一致。

2.  <strong>复杂关联查询（多表 Join）</strong>
    *   <strong>自然语言</strong>：“找出所有在华东地区购买过 A 类产品的客户，并列出他们的最近一次订单日期。”
    *   <strong>预期 SQL</strong>：涉及 `customers`、`orders`、`products`、`regions` 等多表 Join，包含子查询与过滤条件。
    *   <strong>验证点</strong>：复杂语义解析准确率、Join 逻辑是否正确、KES 执行计划是否高效。

3.  <strong>语义歧义处理</strong>
    *   <strong>自然语言</strong>：“显示活跃用户。”
    *   <strong>歧义点</strong>：“活跃”的定义是什么？是最近 7 天登录？还是最近 30 天有交易？
    *   <strong>验证点</strong>：系统是否提供澄清机制（如反问用户），或是否默认使用预定义的“活跃”逻辑。

### 测试步骤

1.  <strong>环境搭建</strong>：部署 KES 数据库实例，并配置 NL2SQL 中间件（如 LangChain 应用、RAG 框架或第三方 NL2SQL 服务）。
2.  <strong>数据注入</strong>：准备测试数据集（见下文）。
3.  <strong>执行测试</strong>：输入预设的自然语言问题，记录生成的 SQL 语句及 KES 的执行结果。
4.  <strong>对比验证</strong>：将 NL2SQL 生成的结果与手工编写的标准 SQL 结果进行比对。
5.  <strong>性能监控</strong>：记录从“用户提问”到“结果返回”的全链路耗时，以及 KES 执行生成 SQL 的耗时。

## 通过标准与数据准备

为确保 PoC 结果可量化、可复现，需定义明确的通过标准与数据准备要求。

### 验证通过标准

1.  <strong>准确率（Accuracy）</strong>
    *   <strong>简单查询</strong>：SQL 生成准确率需达到 <strong>90%</strong> 以上。
    *   <strong>复杂查询</strong>：SQL 生成准确率需达到 <strong>70%</strong> 以上。
    *   <strong>结果一致性</strong>：NL2SQL 生成的 SQL 执行结果与手工 SQL 结果完全一致（行级对比）。

2.  <strong>响应时间（Latency）</strong>
    *   <strong>简单查询</strong>：全链路响应时间应小于 <strong>3 秒</strong>。
    *   <strong>复杂查询</strong>：全链路响应时间应小于 <strong>10 秒</strong>。
    *   <strong>注意</strong>：此时间包含 LLM 推理时间。若 LLM 响应过慢，需评估是否引入缓存机制或简化模型。

3.  <strong>容错机制</strong>
    *   当自然语言无法解析或存在严重歧义时，系统应返回明确的错误提示或澄清请求，而非返回错误数据或崩溃。

### 数据准备要求

1.  <strong>测试数据集构建</strong>
    *   <strong>规模</strong>：建议准备 <strong>10 万 - 100 万</strong> 行测试数据，以覆盖基本索引与全表扫描场景。
    *   <strong>结构</strong>：包含至少 3-5 张关联表，涵盖常见数据类型（整数、字符串、日期、金额）。
    *   <strong>脱敏</strong>：<strong>严禁使用生产环境真实数据</strong>。所有测试数据必须经过脱敏处理，或使用合成数据生成工具创建。

2.  <strong>元数据准备</strong>
    *   NL2SQL 引擎需要数据库的元数据（表名、列名、注释、关系）才能准确生成 SQL。
    *   <strong>验证点</strong>：检查 KES 的系统字典（如 `sys_tables`, `sys_columns`）是否能被 NL2SQL 组件正确读取。

### 注意事项

1.  <strong>模型幻觉（Hallucination）</strong>
    *   LLM 可能生成不存在的表名或列名。PoC 中需记录幻觉率，并验证 KES 的 SQL 语法检查器是否能拦截这些错误。
2.  <strong>数据隐私与权限控制</strong>
    *   <strong>核心风险</strong>：NL2SQL 生成的 SQL 可能绕过应用层权限，直接访问底层数据。
    *   <strong>验证点</strong>：必须验证 KES 的<strong>行级安全（RLS）</strong>或<strong>视图权限</strong>是否能在 NL2SQL 场景下生效。建议通过 KES 的 `GRANT` 语句限制 NL2SQL 服务账号的权限，确保其只能访问特定视图或列。
3.  <strong>SQL 注入风险</strong>
    *   自然语言中可能包含恶意意图。PoC 中需测试输入包含 SQL 关键字的自然语言，验证 NL2SQL 引擎是否具备过滤机制，以及 KES 是否启用了参数化查询以防止注入。

## 替代方案与集成验证

若业务方坚持要求“原生支持”，需明确 KES 内核的限制，并验证替代方案的可行性。

### 方案 A：应用层集成 NL2SQL（推荐）

*   <strong>架构</strong>：在 KES 之上部署一个基于 LLM 的应用服务（如使用 LangChain、LlamaIndex 等框架）。
*   <strong>可行性</strong>：高。这是目前业界主流做法。
*   <strong>验证重点</strong>：
    *   <strong>RAG（检索增强生成）</strong>：验证系统是否能结合 KES 中的业务术语表（Glossary）来提高 SQL 生成的准确性。
    *   <strong>上下文窗口</strong>：验证当表结构复杂时，LLM 的上下文窗口是否足够容纳所有元数据。

### 方案 B：KES 扩展插件或外部工具

*   <strong>现状</strong>：KES 目前<strong>没有</strong>内置的 NL2SQL 扩展插件。
*   <strong>可行性</strong>：中。需评估第三方 NL2SQL 工具与 KES 的兼容性。
*   <strong>验证重点</strong>：
    *   <strong>驱动兼容性</strong>：验证 NL2SQL 工具使用的 JDBC/ODBC 驱动是否与 KES 版本匹配。
    *   <strong>方言转换</strong>：KES 兼容多种 SQL 方言（Oracle、MySQL、SQL Server）。验证 NL2SQL 生成的 SQL 是否符合 KES 的特定语法要求（如分页语法 `LIMIT/OFFSET` vs `ROWNUM`）。

### 方案 C：低代码/BI 工具内置 NL2SQL

*   <strong>架构</strong>：使用支持 NL2SQL 的 BI 工具（如 Tableau、Power BI 或国产 BI 工具）连接 KES。
*   <strong>可行性</strong>：高。适合非技术人员在 BI 界面内查询。
*   <strong>验证重点</strong>：
    *   <strong>工具限制</strong>：验证 BI 工具的 NL2SQL 能力是否受限于其内置的模型，而非 KES 本身。
    *   <strong>数据刷新</strong>：验证自然语言查询结果是否能实时反映 KES 中的数据变化。

<strong>结论建议</strong>：
对于“业务人员不会写 SQL”的场景，<strong>不建议</strong>等待 KES 内核原生支持 NL2SQL（目前无此规划）。<strong>推荐采用方案 A（应用层集成）</strong>，将 NL2SQL 能力作为 KES 的上层应用服务进行部署。PoC 应重点验证该集成方案的<strong>准确率、延迟及权限控制机制</strong>，而非 KES 内核本身的能力。

在 PoC 执行过程中，若发现 NL2SQL 生成的 SQL 在 KES 上执行性能不佳，需结合 KES 的执行计划（`EXPLAIN ANALYZE`）进行优化，必要时调整索引策略或改写 SQL。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
