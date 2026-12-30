# SQL Server迁移至金仓数据库，兼容性评估与改造指南

![文章示意图](https://ewidget.top/media/cf2678fed11ab58dbad798bb.png)

你是否曾经因为业务系统升级，面临要把 SQL Server 数据库迁移到国产数据库的难题？这不仅是技术人员的挑战，更关乎业务系统的稳定运行。很多企业在数字化转型过程中，都会遇到核心[数据库替换](https://www.kingbase.com.cn/solution/details_522_490.html)的场景。

从 SQL Server 迁移至[金仓](https://www.kingbase.com.cn/news/details_584_54542.html)数据库（KingbaseES），你担心的往往是：原来的代码能不能直接用？数据会不会丢？改造起来难不难？

本文将为你拆解迁移过程中的关键问题，帮助你理解如何评估兼容性，以及如何利用工具降低改造成本。

## 迁移的核心挑战

[数据库迁移](https://www.kingbase.com.cn/solution/details_522_30276.html)不仅仅是把数据搬个家，更是一场“语法”与“习惯”的翻译工作。

异构数据库迁移的工作量，主要集中在数据类型、SQL 语言以及客户端应用编程接口（API）的对齐处理上 。SQL Server 向金仓数据库迁移的情况也是如此。

你需要理解两个核心概念：

1.  <strong>源端与目标端</strong>：源端是你当前的 SQL Server 数据库，目标端是你要迁移到的金仓数据库。
2.  <strong>兼容性评估</strong>：在动手迁移前，必须先了解两个数据库之间的“语言差异”。

金仓数据库在其内部实现了大量兼容 SQL Server 语法和功能的特性，这大大降低了迁移的工作量 。对于未提供支持的 SQL Server 功能，金仓也给出了相应的迁移建议 。

## 数据类型：数据的“容器”是否匹配

数据迁移的第一步，是确保“容器”匹配。SQL Server 中的每种数据，在金仓数据库中都有对应的存储方式。

目标数据库对于源数据库数据类型的兼容度，直接影响迁移的难易程度 。

金仓数据库支持几乎所有的 SQL Server 特有数据类型，例如：

*   <strong>INT / BIGINT</strong>
*   <strong>VARCHAR / NVARCHAR</strong>
*   <strong>DATETIME / DATETIME2</strong>
*   <strong>MONEY</strong>
*   <strong>UNIQUEIDENTIFIER</strong>
*   <strong>HIERARCHYID</strong>

这意味着，你在 SQL Server 中定义的整数、变长字符串、日期等字段，在金仓数据库中都能找到对应的类型。

<strong>具体请参阅</strong> KingbaseES与SQLServer数据类型兼容性说明。

> <strong>注意</strong>：虽然金仓支持大多数常用类型，但具体的映射规则（如精度、长度限制）可能因版本而异。建议在迁移前进行详细的对象扫描。

## SQL语句：业务逻辑的“翻译”

除了数据类型，SQL 语句的兼容性是迁移成败的关键。你的应用程序中可能包含了大量复杂的查询、插入和更新语句。

金仓数据库支持 SQL Server 大多数常用的 SQL 语句 。

以下是金仓兼容的 SQL Server SQL 语句示例：

*   <strong>层次查询</strong>：用于处理树状结构数据（如组织架构）。
*   <strong>WITH 子句</strong>：用于构建公共表表达式，简化复杂查询。
*   <strong>多种表达式</strong>：包括 JSON 表达式、ALL 表达式等。
*   <strong>TOP / OFFSET-FETCH 子句</strong>：用于分页或限制返回行数。
*   <strong>MERGE、INSERT、UPDATE、DELETE</strong>：针对表、视图、子查询的合并与操作。
*   <strong>BULK INSERT / BCP</strong>：用于高效的数据导入导出。

上述这些 SQL 语句，均从语法和功能上实现了 SQL Server 兼容 。

这意味着，你的许多业务逻辑代码，可能无需修改或仅需少量修改，就能在金仓数据库中运行。

<strong>具体请参阅</strong> KingbaseES与SQLServer的SQL语法兼容性说明。

## 迁移工具：评估与执行的双引擎

在实际操作中，迁移通常分为两个阶段：<strong>评估</strong>和<strong>执行</strong>。

### 1. 迁移评估：KES DMS

在正式迁移前，你需要知道“哪里不兼容”以及“改起来有多难”。

<strong>KES DMS（Kingbase Data Migration System）</strong> 是金仓提供的<strong>数据库迁移评估系统</strong> 。它只做评估，不搬迁数据 。

KES DMS 的主要功能包括：

*   <strong>对象扫描</strong>：自动发现源库中的表、视图、存储过程等对象。
*   <strong>兼容性分析</strong>：识别哪些对象不兼容，并给出改造建议。
*   <strong>工作量评估</strong>：预估改造所需的人力和时间成本。

通过 KES DMS，你可以在迁移前获得一份详细的“体检报告”，从而制定精准的改造计划。

### 2. 迁移执行：KES DTS

评估完成后，进入数据搬迁阶段。

<strong>KES DTS（Kingbase Data Transformation Service）</strong> 是金仓提供的<strong>数据迁移工具</strong> 。它负责对象与数据的搬迁 。

KES DTS 支持：

*   <strong>对象迁移</strong>：自动转换并创建表结构、索引、约束等。
*   <strong>数据搬迁</strong>：将 SQL Server 中的数据迁移到金仓数据库。
*   <strong>转换与重试</strong>：处理数据格式转换，并在失败时自动重试。
*   <strong>迁移报告</strong>：生成详细的迁移结果报告。

### 3. 数据同步：KFS

对于需要实时同步数据的场景，可以使用 <strong>KFS（Kingbase FlySync）</strong>。

KFS 是<strong>异构数据同步软件</strong> ，它独立于数据库运行，不承载业务数据存储与查询 。

KFS 擅长：

*   <strong>实时同步</strong>：保持源库与目标库的数据实时一致。
*   <strong>断点续传</strong>：在网络中断后，从断点继续传输。
*   <strong>校验与修复</strong>：确保数据在传输过程中的完整性。

> <strong>区分</strong>：KES DMS 负责评估，KES DTS 负责迁移，KFS 负责同步。它们各司其职，共同构成完整的迁移解决方案。

## 实际应用：迁移流程与注意事项

基于上述工具和能力，你可以按照以下流程进行迁移：

1.  <strong>环境准备</strong>：安装并配置金仓数据库实例。
2.  <strong>兼容性评估</strong>：使用 KES DMS 对 SQL Server 库进行扫描，生成评估报告。
3.  <strong>代码改造</strong>：根据评估报告，修改不兼容的 SQL 语句和应用程序代码。
4.  <strong>数据迁移</strong>：使用 KES DTS 进行对象和数据的搬迁。
5.  <strong>实时同步</strong>：如果需要双活或实时同步，部署 KFS。
6.  <strong>验证测试</strong>：进行功能测试和性能测试。

<strong>注意事项</strong>：

*   <strong>版本选择</strong>：金仓数据库有多个大版本，涉及 KingbaseES 产品时，根据实际使用的版本进行表述 。
*   <strong>配置文件</strong>：目标端金仓统一使用 `kingbase.conf` 和对应的前缀 。源端 SQL Server 使用其自身的配置文件（如 `mssql.conf` 或 AlwaysOn 配置），二者不得混用 。
*   <strong>小工具辅助</strong>：对于小数据量且允许停机的场景，也可以使用 SQL Server 原生备份工具（如 BACPAC 包或第三方迁移工具）进行导入 ，但这不是主流推荐做法。

## 结语

从 SQL Server 迁移至金仓数据库，并非从零开始，而是站在巨人的肩膀上。

金仓数据库通过兼容 SQL Server 的数据类型和 SQL 语句，大幅降低了迁移门槛 。配合 KES DMS 的精准评估、KES DTS 的可靠执行，以及 KFS 的实时同步能力，你可以从容应对迁移挑战。

记住，迁移的核心在于<strong>评估先行</strong>和<strong>工具辅助</strong>。通过科学的流程和专业的工具，你可以将风险降至最低，确保业务系统的平稳过渡。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

<strong>FAQ</strong>

### Q：迁移过程中，应用程序代码需要大量修改吗？

A：如果应用程序主要使用标准的 SQL 语句，且金仓数据库已兼容你使用的 SQL Server 特性（如层次查询、WITH 子句等），则代码修改量可能很小 。具体修改量需通过 KES DMS 评估报告确定。

### Q：KES DMS 和 KES DTS 有什么区别？

A：KES DMS 是迁移评估系统，只负责分析兼容性和估算工作量，不搬迁数据 。KES DTS 是数据迁移工具，负责实际的对象和数据搬迁 。两者配合使用，先评估后执行。

### Q：金仓数据库支持 SQL Server 的所有功能吗？

A：金仓数据库支持 SQL Server 大多数常用的 SQL 语句和特有数据类型 。对于未提供支持的功能，金仓会给出迁移建议 。建议迁移前进行详细评估。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
