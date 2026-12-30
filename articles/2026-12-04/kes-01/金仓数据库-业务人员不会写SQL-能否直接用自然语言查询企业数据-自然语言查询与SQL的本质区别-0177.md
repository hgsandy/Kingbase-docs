# 金仓数据库｜业务人员不会写SQL，能否直接用自然语言查询企业数据？｜自然语言查询与SQL的本质区别

在数字化转型的浪潮中，业务人员希望像使用搜索引擎或聊天工具一样，直接输入“上个月销售额最高的产品是什么”这样的自然语言来获取数据，是一种极为普遍且合理的需求。然而，对于金仓数据库（KingbaseES）而言，<strong>自然语言查询并非数据库内核的原生能力</strong>，而是一种依赖于上层应用或中间件的技术形态。

理解这一本质区别，是避免选型误判、合理配置技术架构的第一步。

## 自然语言查询与SQL的本质区别

要回答“能否直接查询”，首先需要厘清“自然语言”与“SQL”在数据库层面的根本差异。

KingbaseES SQL是用于管理KingbaseES数据库中信息的语言，本文档包含了使用SQL语句访问KingbaseES数据库中的数据并完成数据库各项操作的完整描述。用于管理KingbaseES的结构化查询语言（SQL），用于SQL语法的快速查询。

<strong>自然语言查询（Natural Language Query, NLQ）与结构化查询语言（SQL）是两种完全不同的交互范式。</strong>

SQL是一种<strong>声明式编程语言</strong>，它要求用户明确指定数据的来源（`FROM`）、筛选条件（`WHERE`）、聚合方式（`GROUP BY`）以及返回字段（`SELECT`）。例如，查询订单表数据需要遵循严格的数据操纵语言（DML）语法：

```sql
SELECT * FROM orders;
INSERT INTO orders(orderid, customerid, employeeid, orderdate)
    VALUES(101,'RDJC',1,'1999-03-20');
UPDATE orders SET employeeid=2 WHERE orderid=101;
DELETE FROM orders WHERE orderid=101;
```

这种语法虽然严谨，但对于非技术人员而言，学习成本较高，且难以直观表达业务意图。

相比之下，自然语言查询是<strong>基于语义理解的应用层功能</strong>。它通常由大语言模型（LLM）或自然语言处理（NLP）引擎驱动，负责将用户的中文句子转化为标准的SQL语句。

<strong>金仓数据库的核心定位是执行标准SQL的关系型数据库引擎。</strong> 它本身并不包含解析自然语言句子的语义理解模块。这意味着，如果你直接在KingbaseES的命令行或客户端中输入“查询销售额”，数据库会将其视为非法的SQL语法并报错，而不是尝试去理解你的意图。

因此，<strong>自然语言查询并非数据库的“内置功能”，而是“外部能力”</strong>。它依赖于数据库作为可靠的数据源，由外部的智能层完成“翻译”工作。

## KES对非SQL查询的支持现状

明确了数据库的定位后，我们需要客观审视KingbaseES对非SQL查询（即自然语言输入）的实际支持情况。

<strong>KingbaseES本身不提供“直接”的自然语言输入接口。</strong>

业务人员无法像在Excel中那样直接输入中文句子查询数据，需依赖外部工具或二次开发。

KingbaseES提供PL/SQL及多种兼容模式（Oracle/MySQL/SQLServer），但均基于SQL语法体系。这意味着，无论用户使用的是哪种兼容模式，最终进入数据库内核执行的都是SQL语句。

*   <strong>PL/SQL支持</strong>：KingbaseES支持PL/SQL语言基础，包括块语句、赋值语句、控制流程语句（If/Case/Loop等）、静态SQL语句、动态SQL语句、游标操作语句等。这些能力旨在增强数据库内部的逻辑处理能力，而非提供自然语言交互。
*   <strong>兼容模式</strong>：KingbaseES支持Oracle兼容形态、MySQL兼容形态、SQLServer兼容形态。这些兼容模式旨在降低从其他关系型数据库迁移到金仓数据库的SQL语法适配成本，确保现有SQL代码的可执行性，<strong>而非引入自然语言解析能力</strong>。

<strong>结论是明确的：在KingbaseES V9版本中，数据库内核本身不具备直接解析自然语言句子的能力。</strong> 任何声称“金仓数据库直接支持自然语言查询”的说法，如果未指明是依赖上层应用，都是不准确的。

## 常见的误解与误判

在实际的技术选型和架构设计中，业务人员和技术负责人常因概念混淆而产生误判，导致预期落空。

<strong>误解一：将BI工具的自然语言查询功能误认为是数据库本身的功能。</strong>

许多商业智能（BI）工具（如Tableau、FineBI等）或现代数据平台，都提供了“自然语言查询”或“Text-to-SQL”的界面。用户在BI工具的界面中输入中文，工具将其转化为SQL并发送给数据库执行。

<strong>判断线索</strong>：如果自然语言输入界面位于BI工具或独立的应用门户中，而非数据库管理客户端（如KES Studio）中，则该功能属于BI工具或应用层，与数据库内核无关。

<strong>后果</strong>：若误以为数据库自带此功能，在部署环境缺乏BI工具或应用网关时，业务人员将无法直接通过数据库客户端进行自然语言查询，导致项目交付受阻。

<strong>误解二：将金仓KES Studio的智能辅助误认为是自然语言查询引擎。</strong>

KES Studio是金仓数据库的客户端管理工具，主要提供SQL编写辅助、界面配置、数据浏览等功能。

<strong>判断线索</strong>：KES Studio提供的辅助功能（如语法高亮、代码补全、执行计划分析）是基于SQL语法的静态或动态分析，而非基于语义理解的动态翻译。

<strong>后果</strong>：业务人员可能会期望在KES Studio中输入中文并直接获得结果，但实际只能获得SQL语法的提示或帮助文档。这种预期落差会严重影响用户体验，被误认为“数据库智能化程度不足”。

<strong>核心区别</strong>：
*   <strong>BI工具/NLP网关</strong>：输入自然语言 → <strong>语义解析</strong> → 输出SQL → 发送给数据库。
*   <strong>KES Studio/数据库客户端</strong>：输入SQL → <strong>语法检查</strong> → 发送给数据库。

## 实现自然语言查询的技术路径

既然KingbaseES内核不直接支持自然语言查询，那么业务人员“不会写SQL”的痛点该如何解决？可行的技术路径主要依赖上层应用与数据库的协同。

<strong>路径一：使用支持NL2SQL的BI工具连接KES。</strong>

这是最常见且成熟的方案。BI工具作为中间层，内置了自然语言处理引擎或集成了大模型服务。

1.  <strong>架构</strong>：业务人员在BI工具前端输入自然语言。
2.  <strong>处理</strong>：BI工具将自然语言转化为标准SQL。
3.  <strong>执行</strong>：BI工具将SQL发送给KingbaseES执行。
4.  <strong>返回</strong>：KingbaseES返回结果集，BI工具进行可视化展示。

<strong>适用条件</strong>：企业已部署或计划部署支持NL2SQL功能的BI工具。金仓数据库在此路径中扮演<strong>高性能、高可靠的数据源</strong>角色。

<strong>路径二：基于KES开发LLM应用。</strong>

对于有开发能力的企业，可以构建基于大语言模型（LLM）的定制应用。

1.  <strong>架构</strong>：应用后端集成LLM（如通义千问、Kimi、DeepSeek等主流模型服务）。
2.  <strong>处理</strong>：应用接收用户自然语言，调用LLM生成SQL。
3.  <strong>执行</strong>：应用将生成的SQL发送给KingbaseES执行。
4.  <strong>返回</strong>：KingbaseES返回结果，应用展示给用户。

<strong>适用条件</strong>：企业具备应用开发能力，且对数据安全性、隐私性有较高要求，希望将数据留在本地数据库（KingbaseES）中，仅将SQL生成逻辑放在应用层。

<strong>路径三：使用KES Studio等工具辅助SQL编写。</strong>

对于偶尔需要查询数据的业务人员，降低SQL编写门槛是更务实的选择。

1.  <strong>架构</strong>：业务人员使用KES Studio或类似的数据库管理工具。
2.  <strong>处理</strong>：利用工具的图形化界面、SQL生成向导或语法辅助功能，减少手动编写复杂SQL的需求。
3.  <strong>执行</strong>：直接执行生成的SQL。

<strong>适用条件</strong>：查询频率不高，或查询逻辑相对简单。此路径无法实现真正的“自然语言查询”，但能有效降低SQL编写难度。

## 业务人员获取数据的替代方案

针对“不会写SQL”的核心痛点，除了上述技术路径，还可以从数据服务化和自助分析的角度提供替代方案。

<strong>方案一：报表工具与数据门户。</strong>

将常用的业务查询封装成固定的报表或数据门户。业务人员只需在门户中选择参数（如时间范围、部门、产品类别），系统自动生成SQL并返回结果。

*   <strong>优势</strong>：无需学习SQL，操作界面友好，数据权限可控。
*   <strong>局限</strong>：灵活性较低，无法应对临时性的、未预见的查询需求。

<strong>方案二：数据自助分析平台（Self-Service BI）。</strong>

提供拖拽式的自助分析平台，业务人员可以通过选择维度、指标，自动生成查询逻辑。部分高级自助平台也集成了自然语言查询功能。

*   <strong>优势</strong>：兼顾灵活性与易用性，是自然语言查询的另一种常见实现形式。
*   <strong>局限</strong>：需要前期进行数据模型设计和指标体系梳理。

<strong>方案三：数据服务API化。</strong>

将高频、固定的查询需求封装成API接口，由开发人员维护。业务人员通过调用API获取数据。

*   <strong>优势</strong>：性能高，安全性好，与业务系统无缝集成。
*   <strong>局限</strong>：无法应对临时查询，需要开发资源支持。

<strong>总结与建议</strong>

业务人员希望直接用自然语言查询企业数据，这一需求是合理的，但<strong>不能直接通过KingbaseES数据库内核实现</strong>。

*   <strong>金仓数据库（KingbaseES）</strong>的核心能力在于<strong>高效、准确地执行标准SQL</strong>，并提供多种兼容模式以适配不同来源的业务系统。
*   <strong>自然语言查询能力</strong>应通过<strong>上层应用（BI工具、LLM网关、定制应用）</strong>来实现。

在规划技术架构时，建议：
1.  <strong>明确分工</strong>：数据库负责数据存储与SQL执行，应用层负责语义理解与自然语言转换。
2.  <strong>评估现有工具</strong>：检查企业是否已部署支持NL2SQL的BI工具，如有，可直接利用现有架构。
3.  <strong>规划应用层能力</strong>：如需定制自然语言查询体验，应基于KingbaseES作为数据源，开发或集成LLM应用。

通过这种分层架构，既能满足业务人员的易用性需求，又能充分发挥金仓数据库在数据处理上的核心优势。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
