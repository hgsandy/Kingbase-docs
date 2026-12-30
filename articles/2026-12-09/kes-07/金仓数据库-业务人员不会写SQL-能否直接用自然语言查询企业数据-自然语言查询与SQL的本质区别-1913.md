# 金仓数据库｜业务人员不会写SQL，能否直接用自然语言查询企业数据？｜自然语言查询与SQL的本质区别

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在数字化转型的浪潮中，业务人员希望直接通过自然语言查询企业数据，这种诉求非常普遍。然而，<strong>KingbaseES（KES）作为关系型数据库，其核心交互语言是[结构化查询语言（SQL）](https://docs.kingbase.com.cn/cn/KES-V9R1C10/reference/system_principles/数据访问/sql)，并不支持原生的自然语言直接查询接口</strong>。这意味着，业务人员无法像在搜索引擎中提问那样，直接输入“上个月销售额最高的产品是什么”并获取结果。

要准确理解这一技术边界，我们需要厘清自然语言与SQL的本质区别，明确KES中数据访问的标准路径，并识别那些容易被混淆的“工具辅助”功能。

## 自然语言查询与SQL的本质区别

自然语言（Natural Language）是人类日常交流所使用的语言，具有模糊性、多义性和上下文依赖性。例如，“查询一下最近的数据”中的“最近”和“数据”在不同业务场景下可能有完全不同的定义。而SQL（Structured Query Language，结构化查询语言）是一种用于管理关系数据库中信息的标准化语言，具有严格的语法结构和明确的语义定义。

<strong>KES的核心查询语言是SQL，不支持原生的自然语言直接查询接口</strong>。KES通过解析和执行SQL语句来访问和管理数据，而不是直接理解自然语言的含义。

| 维度 | 自然语言查询 | SQL查询（KES标准路径） |
| :--- | :--- | :--- |
| <strong>输入形式</strong> | 日常用语，如“我要看北京地区的销售” | 结构化语句，如 `SELECT * FROM sales WHERE region='Beijing'` |
| <strong>语义明确性</strong> | 模糊，依赖上下文和解释 | 精确，语法和逻辑由标准定义 |
| <strong>处理主体</strong> | 应用层AI模型或中间件 | 数据库内核（KES） |
| <strong>KES原生支持</strong> | 不支持 | 完全支持（DML/DDL/PL/SQL） |

这种区别决定了，<strong>在KES内核层面，业务人员必须通过SQL语句来与数据库交互</strong>。试图让KES直接“听懂”自然语言，在技术架构上是不成立的，除非引入外部的转换机制。

## KES中数据访问的标准路径

既然KES不直接支持自然语言，那么业务人员或技术人员如何从KES中获取数据？KES提供了一套完整且标准的数据访问路径，主要基于SQL及其扩展。

<strong>KES提供的SQL功能涵盖DML（SELECT/INSERT等）、DDL及PL/SQL扩展</strong>。这是KES进行数据管理的核心范式，任何数据访问需求最终都需要映射到这些标准操作上。

1.  <strong>数据操纵语言（DML）</strong>：这是最常用的部分，用于查询和操作数据。
    *   <strong>SELECT</strong>：从一个或多个表或视图中检索数据。
    *   <strong>INSERT</strong>：向表中添加新行。
    *   <strong>UPDATE</strong>：更改现有行中的值。
    *   <strong>DELETE</strong>：从表中删除行。
    *   <strong>MERGE</strong>：更新或有条件地插入行。
    *   <strong>EXPLAIN PLAN</strong>：查看SQL语句的执行计划，用于性能优化。
    *   <strong>LOCK TABLE</strong>：临时限制其他用户访问，用于并发控制。

2.  <strong>数据定义语言（DDL）</strong>：用于更改数据库对象的结构，如创建、修改或删除表、索引等。

3.  <strong>PL/SQL扩展</strong>：KES支持PL/SQL语言，这是一种过程化SQL扩展，支持数据类型声明、控制结构（If/Loop/Case等）、存储过程、函数、游标、事务控制和异常处理。这使得复杂的数据逻辑可以在数据库内核中执行。

<strong>KES兼容多种SQL方言（Oracle/MySQL/SQLServer），但均基于SQL标准而非自然语言</strong>。KES提供了不同兼容形态的版本，以适应不同的迁移和开发需求，但其底层的数据交互语言始终是SQL。

| 兼容形态 | 版本示例 | 主要特点 |
| :--- | :--- | :--- |
| <strong>Oracle兼容版</strong> | V9R2C12, V8R6C9B14 | 兼容Oracle SQL语法和PL/SQL，适合Oracle迁移场景 |
| <strong>MySQL兼容版</strong> | V9R3C11, V8R3C11 | 兼容MySQL SQL语法，适合MySQL迁移场景 |
| <strong>SQLServer兼容版</strong> | V9R4C12 | 兼容SQL Server T-SQL语法，适合SQL Server迁移场景 |
| <strong>标准SQL版</strong> | V9R1C10, V9R1C2B14 | 遵循SQL标准，适合新项目或通用场景 |

无论选择哪种兼容形态，<strong>KES的核心交互语言始终是SQL</strong>。业务人员需要学习[SQL基础](https://docs.kingbase.com.cn/cn/KES-V9R1C10/quick_start/usage/quick_start-03)，或者通过其他工具将自然语言转换为SQL，才能从KES中获取数据。

## 实现自然语言查询的常见技术路径

虽然KES内核不直接理解自然语言，但这并不意味着业务人员无法享受自然语言查询带来的便利。在现代数据架构中，自然语言查询通常是通过<strong>应用层转换</strong>来实现的，而不是数据库内核的直接功能。

<strong>自然语言查询通常依赖应用层转换（Text-to-SQL），而非数据库内核直接理解</strong>。这种架构将“理解语言”和“执行查询”分离，由不同的组件承担。

常见的技术路径包括：

1.  <strong>LLM集成（大语言模型）</strong>：
    *   在应用层集成大语言模型（LLM）。
    *   用户输入自然语言问题。
    *   LLM结合数据库的元数据（表结构、字段含义等）和上下文，生成对应的SQL语句。
    *   生成的SQL语句被发送给KES执行。
    *   KES返回结果，应用层再将结果以自然语言形式反馈给用户。
    *   <strong>注意</strong>：KES本身只是执行SQL，不参与自然语言的理解过程。

2.  <strong>Text-to-SQL中间件</strong>：
    *   使用专门的Text-to-SQL工具或中间件。
    *   这些工具通常基于规则或机器学习模型，将自然语言映射为SQL。
    *   同样，SQL最终由KES执行。

3.  <strong>BI工具内置的NL查询</strong>：
    *   一些商业智能（BI）工具（如Tableau, PowerBI, FineBI等）提供了自然语言查询功能。
    *   这些功能是在BI工具层面实现的，BI工具底层仍然向KES发送SQL查询。
    *   业务人员通过BI工具界面提问，BI工具负责转换和执行。

<strong>在不改变KES内核的前提下，通常通过外部应用层（如LLM集成、Text-to-SQL中间件）实现自然语言转SQL</strong>。KES在这些架构中扮演的是“数据执行引擎”的角色，而不是“自然语言理解引擎”。

这种架构的优势在于：
*   <strong>解耦</strong>：自然语言理解能力可以独立于数据库进行升级和优化。
*   <strong>灵活性</strong>：可以根据业务需求选择不同的LLM或Text-to-SQL模型。
*   <strong>安全性</strong>：生成的SQL可以经过审计和校验后再发送给KES，防止SQL注入等安全风险。

## 常见误判：把'工具辅助'当成'原生支持'

在实际工作中，业务人员和技术人员容易混淆一些概念，误以为KES支持自然语言查询。这种误判主要源于对“工具辅助”和“原生支持”的界限不清。

<strong>KES自带的SQL编辑器/辅助功能与真正的自然语言交互能力存在本质区别</strong>。KES提供的KES Studio等客户端工具，以及KES内核中的某些辅助功能，旨在帮助技术人员更高效地编写和执行SQL，而不是让非技术人员通过自然语言直接查询数据。

常见的误判场景包括：

1.  <strong>误将SQL编辑器智能提示当作自然语言理解</strong>：
    *   KES Studio等客户端工具提供了SQL语法高亮、自动补全、代码片段等功能。
    *   这些功能帮助用户更快地写出正确的SQL语句，但用户仍然需要知道表名、字段名和SQL语法。
    *   <strong>判断标准</strong>：用户是否需要自己编写SQL语句？如果是，则是工具辅助，不是自然语言查询。

2.  <strong>误将BI工具的NL功能当作数据库原生功能</strong>：
    *   如前所述，BI工具的NL查询是在BI层实现的，底层仍然依赖SQL。
    *   如果BI工具宕机或配置错误，业务人员可能无法使用NL查询，但依然可以通过BI工具执行预定义的SQL报表。
    *   <strong>判断标准</strong>：NL查询功能是否依赖于数据库之外的组件？如果是，则不是数据库原生支持。

3.  <strong>误将PL/SQL的灵活性当作自然语言支持</strong>：
    *   PL/SQL支持复杂的逻辑控制，可以编写存储过程来处理数据。
    *   但这需要技术人员编写代码，业务人员无法直接使用自然语言调用。
    *   <strong>判断标准</strong>：是否需要编写代码？如果需要，则不是自然语言查询。

<strong>区分KES自带的SQL编辑器/辅助功能与真正的自然语言交互能力，避免混淆</strong>。KES的核心价值在于高效、稳定地执行SQL，而不是理解自然语言。业务人员应明确，<strong>KES不支持原生的自然语言直接查询接口</strong>，任何NL查询功能都需要外部组件的支持。

## 业务人员获取数据的有效替代方案

既然KES不支持原生自然语言查询，业务人员该如何高效地获取数据？答案并非只有“学习SQL”这一条路。根据业务人员的技术背景和数据需求，有多种有效的替代方案。

<strong>业务人员应通过BI工具、报表系统或简化SQL查询来访问数据，而非依赖数据库原生NL功能</strong>。这些方案可以根据业务人员的技能水平和数据需求的复杂度进行选择。

1.  <strong>BI工具与报表系统（推荐非技术人员使用）</strong>：
    *   <strong>适用场景</strong>：业务人员需要查看固定维度的数据，如销售报表、库存统计、用户分析等。
    *   <strong>实现方式</strong>：由技术人员预先在BI工具中配置数据源（连接KES），并制作好可视化报表或仪表板。
    *   <strong>业务人员操作</strong>：通过BI工具的界面进行筛选、钻取、联动等操作，无需编写SQL。
    *   <strong>优势</strong>：界面友好，数据可视化效果好，权限控制方便。
    *   <strong>注意</strong>：BI工具本身可能提供NL查询功能，但这属于BI工具的能力，而非KES的原生能力。

2.  <strong>SQL简化策略（推荐有一定技术基础的业务人员使用）</strong>：
    *   <strong>适用场景</strong>：业务人员需要灵活查询特定数据，且数据量不大，逻辑不复杂。
    *   <strong>实现方式</strong>：
        *   提供预定义的SQL查询模板或视图（View）。业务人员只需替换参数（如日期、部门ID）即可。
        *   使用SQL简化工具或低代码平台，提供图形化界面来生成简单的SELECT语句。
        *   对业务人员进行基础的SQL培训，重点讲解SELECT、WHERE、GROUP BY、ORDER BY等常用语句。
    *   <strong>优势</strong>：灵活度高，可以直接获取原始数据。
    *   <strong>注意</strong>：需要确保业务人员具备基本的SQL知识，并遵守数据访问规范，避免误操作。

3.  <strong>数据服务API（推荐集成到业务系统中）</strong>：
    *   <strong>适用场景</strong>：数据查询需求需要嵌入到业务系统中，如CRM、ERP等。
    *   <strong>实现方式</strong>：由开发人员将KES中的数据查询封装成API接口。业务人员通过业务系统界面触发查询。
    *   <strong>优势</strong>：用户体验好，数据与业务流程紧密结合。
    *   <strong>注意</strong>：需要开发和维护API，适合有IT支持的企业。

4.  <strong>Text-to-SQL中间件（适合有IT资源的企业）</strong>：
    *   <strong>适用场景</strong>：业务人员有强烈的NL查询需求，且企业有IT资源可以部署和维护相关中间件。
    *   <strong>实现方式</strong>：部署Text-to-SQL工具或集成LLM，为业务人员提供NL查询入口。
    *   <strong>优势</strong>：用户体验接近自然语言，灵活性高。
    *   <strong>注意</strong>：实施成本高，需要维护元数据，NL转SQL的准确率需要持续优化。

<strong>提供针对非技术人员的实际可行建议，如报表工具、BI对接或SQL简化策略</strong>。选择哪种方案，取决于业务人员的技术能力、数据需求的复杂度以及企业的IT资源。

*   <strong>如果业务人员完全不懂技术</strong>：首选BI工具/报表系统，由IT人员预先配置好。
*   <strong>如果业务人员有一定技术基础</strong>：可以考虑SQL简化策略，如使用视图和参数化查询。
*   <strong>如果企业有IT资源且需求强烈</strong>：可以考虑部署Text-to-SQL中间件或LLM集成方案。

无论选择哪种方案，<strong>业务人员获取数据的有效替代方案都不应依赖于KES的原生NL功能</strong>，因为KES本身并不提供这一功能。明确这一技术边界，有助于业务人员和IT部门制定更合理的数据访问策略。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
