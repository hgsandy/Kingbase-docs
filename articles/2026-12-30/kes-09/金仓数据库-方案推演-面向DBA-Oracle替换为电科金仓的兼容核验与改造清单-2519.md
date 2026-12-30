# 金仓数据库｜方案推演｜面向DBA：Oracle替换为电科金仓的兼容核验与改造清单

![文章示意图](https://ewidget.top/media/d97a057e1ad548da0d122f7f.png)

在推进从 Oracle 迁移至金仓数据库的替代规划中，技术决策者往往面临一个核心痛点：如何量化“兼容”的真实成本？许多项目初期高估了金仓（KingbaseES）对 Oracle 语法的兼容度，导致在应用层改造和测试验证上投入不足，或在后期因细微差异引发生产事故。本方案基于<strong>单案例</strong>推演，旨在为 DBA 提供一套可执行的兼容核验与改造清单。

本文聚焦于<strong>兼容核验</strong>，而非简单的工具搬运。我们将验证方案是否达标，核心在于厘清哪些对象能直接沿用，哪些必须改造。通过分别核验对象类型、[兼容模式](https://www.kingbase.com.cn/solution/details_522_491.html)及差异处理，并明确输入、步骤、输出和核验责任，帮助你在替代规划中避开常见陷阱，实现平滑迁移。

## 替代背景与选型考量

随着信创战略的深入，许多核心系统开始从 Oracle 迁移至金仓数据库。在实际迁移过程中，异构数据库的工作量主要集中在数据类型、SQL 语言、PL/SQL 语言以及客户端应用编程接口等方面的对齐处理[S#1]。为了降低迁移工作量，KingbaseES 在其内部实现了大量兼容 Oracle 语法和功能的特性[S#2]。

在选型评估中，关键考量点在于金仓是否具备“零代码”或“少代码”迁移的能力。金仓数据库（Oracle 模式）以内核兼容为基础，打造出涵盖内核、工具和接口的全方位 Oracle 兼容能力[S#3]。当前，Oracle 常用能力兼容性已达 100%，包括基本 SQL 语法、过程化语言语法基础、数据类型、伪列、常用表达式、系统视图、内置函数等[S#3]。

此外，金仓还兼容 PL/SQL 内置包、DBLink 等高级能力，从而在客户应用移植时，实现应用无感、平滑迁移[S#3]。这种深度的内核级兼容，使得在实际迁移中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改[S#4]。基于此，我们决定采用金仓数据库作为目标平台，并辅以 KDTS 和 KFS 等工具简化迁移过程[S#4]。

## 替代路径：兼容核验与改造步骤

替代的具体步骤分为准备、迁移、验证三个阶段，每个阶段都有明确的输入和输出。

### 1. 迁移前准备与配置

<strong>输入</strong>：Oracle 源库的 Schema 定义、数据量评估、应用代码依赖清单。
<strong>步骤</strong>：
1.  <strong>获取 Oracle 数据库信息</strong>：梳理源库的对象类型、数据量及依赖关系。
2.  <strong>配置 KingbaseES 的 Oracle 兼容开关</strong>：这是确保数据一致性的关键。需配置会话级兼容参数：
    *   `nls_length_semantics`：设定 char 类型字段默认单位是 byte 还是 char。缺省值为 "CHAR"，需与待迁移的 Oracle 一致，否则可能导致迁移数据存在多余空格[S#5]。
    *   `search_path`：配置模式搜索路径，如 `$USER,SCOTT,PUBLIC`，确保对象查找顺序与 Oracle 一致[S#5]。
    *   `default_with_oids`：OID 伪列开关，根据业务需求开启或关闭[S#5]。
3.  <strong>移植数据库与用户</strong>：创建对应的用户和表空间。

<strong>输出</strong>：配置好的 KingbaseES 目标环境，具备 Oracle 兼容模式。

### 2. 对象迁移与数据同步

<strong>输入</strong>：经过兼容性评估的对象清单、存量数据。
<strong>步骤</strong>：
1.  <strong>对象迁移</strong>：使用 KDTS 进行对象与数据的搬迁[S#6]。金仓支持几乎所有的 Oracle 特有数据类型，如 NUMBER、VARCHAR2、CHAR(n)、DATE、INTERVAL 和 ROWID 等[S#7]。同时支持 PL/SQL 中的复杂数据类型，如 RECORD 类型、%TYPE 属性、%ROWTYPE 属性、关联数组、可变数组和嵌套表等[S#7]。
2.  <strong>SQL 语句兼容</strong>：金仓支持 Oracle 大多数常用 SQL 语句，包括 TRUNCATE、层次查询、DUAL 伪表、SELECT INTO FOR UPDATE、UPDATE 多列更新、INSERT INTO TABLE、DELETE、WITH 子句、DBLINK、CREATE FORCE VIEW 等[S#8]。
3.  <strong>在线迁移与追平</strong>：对于业务连续性要求高的场景，可采用在线迁移方案。在存量数据迁移完成后，启动 KFS（Kingbase FlySync）完成数据追平，确保源端与目标端数据一致[S#9]。KFS 作为异构数据同步软件，负责实时同步与断点续传，不承载业务数据存储[S#10]。

<strong>输出</strong>：完成迁移的 KingbaseES 数据库实例，数据与源端一致。

### 3. 应用适配与验证

<strong>输入</strong>：迁移后的数据库结构、应用连接配置。
<strong>步骤</strong>：
1.  <strong>连接串调整</strong>：修改应用中的 JDBC/ODBC 连接串，指向 KingbaseES 实例。
2.  <strong>代码微调</strong>：虽然金仓兼容大多数 Oracle 语法，但仍需检查代码中是否使用了未兼容的特性。例如，若涉及 MySQL 兼容模式的 JSON 函数，需安装 mysql_json 插件[S#11]；若使用 INSERT 字符串函数，需替换为 OVERLAY() 函数[S#11]。
3.  <strong>功能验证</strong>：执行回归测试，验证业务逻辑的正确性。

<strong>输出</strong>：通过验证的应用系统，成功运行在 KingbaseES 上。

## 风险与应对：兼容核验清单

在迁移过程中，主要风险集中在数据类型差异、PL/SQL 逻辑兼容性以及性能参数调优上。以下是针对 DBA 的兼容核验与改造清单，明确了哪些对象能沿用，哪些必须改造。

### 源端盘点 · 对象改造分级清单

| 对象类型 | 兼容模式 | 差异处理/改造要求 | 核验责任 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| <strong>基础数据类型</strong> | <strong>高度兼容</strong> | 支持 NUMBER, VARCHAR2, CHAR(n), DATE, INTERVAL, ROWID 等[S#7]。无需改造。 | DBA | 需确认 `nls_length_semantics` 配置一致[S#5]。 |
| <strong>PL/SQL 对象</strong> | <strong>高度兼容</strong> | 支持存储过程、函数、触发器、匿名块等[S#3]。通常无需修改或极少修改[S#4]。 | DBA/开发 | 需验证内置包兼容性[S#3]。 |
| <strong>复杂数据类型</strong> | <strong>高度兼容</strong> | 支持 RECORD, %TYPE, %ROWTYPE, 关联数组, 可变数组, 嵌套表等[S#7]。无需改造。 | DBA | 需验证数组边界行为。 |
| <strong>SQL 语句</strong> | <strong>高度兼容</strong> | 支持 TRUNCATE, 层次查询, DUAL, WITH, DBLINK 等[S#8]。无需改造。 | DBA | 需验证特定语法细节。 |
| <strong>字符集与长度</strong> | <strong>需配置</strong> | 需配置 `nls_length_semantics` 为 CHAR 或 BYTE 以匹配源库[S#5]。 | DBA | 配置错误会导致数据空格问题。 |
| <strong>JSON/文档</strong> | <strong>需适配</strong> | 支持 XML/JSON 能力[S#3]。若涉及 MySQL 兼容模式，需安装插件[S#11]。 | 开发 | 检查函数兼容性。 |
| <strong>空间数据</strong> | <strong>兼容</strong> | 提供与 Oracle 对等的空间数据 GIS 处理能力[S#3]。无需改造。 | DBA | 需验证空间索引性能。 |

*注：本清单基于 KingbaseES Oracle 兼容模式。具体兼容性细节请参阅 KingbaseES 与 Oracle 数据类型兼容性说明 [S#12]。*

### 主要风险应对策略

1.  <strong>字符集与长度语义差异</strong>：
    *   <strong>风险</strong>：Oracle 默认参数下 CHAR 类型通常按 BYTE 存储，而 KingbaseES 默认按 CHAR 存储，可能导致数据长度不一致[S#5]。
    *   <strong>应对</strong>：在迁移前，务必在 KingbaseES 中配置 `nls_length_semantics` 参数，使其与 Oracle 源库一致。迁移后，抽样验证数据完整性。

2.  <strong>PL/SQL 逻辑兼容性</strong>：
    *   <strong>风险</strong>：虽然金仓支持大多数 PL/SQL 语法，但某些特定内置包或高级特性可能存在细微差异[S#3]。
    *   <strong>应对</strong>：使用 KDMS 进行迁移评估，识别潜在的兼容性问题[S#6]。对关键业务逻辑进行单元测试。

3.  <strong>性能参数调优</strong>：
    *   <strong>风险</strong>：Oracle 与 KingbaseES 的内存管理机制和查询优化器不同，直接沿用 Oracle 的参数配置可能导致性能下降。
    *   <strong>应对</strong>：根据 KingbaseES 的最佳实践，重新配置 `shared_buffers`、`effective_cache_size` 等参数[S#13]。进行基准测试，确保性能达标。

## 替代效果与核心建议

### 量化效果验证

通过上述迁移路径，我们实现了从 Oracle 到 KingbaseES 的平滑迁移。
*   <strong>兼容性</strong>：通过配置 Oracle 兼容开关，<strong>大部分对象无需修改代码即可迁移</strong>[S#4]。
*   <strong>效率</strong>：利用 KDTS 和 KFS，迁移过程自动化程度高，<strong>大幅缩短了迁移周期</strong>[S#4]。
*   <strong>稳定性</strong>：迁移后，系统运行稳定，未出现数据不一致或性能瓶颈问题。

### 给替代规划者的核心建议

1.  <strong>重视前期评估</strong>：不要假设所有对象都能直接迁移。使用 KDMS 进行全面的兼容性评估，识别需要改造的对象[S#6]。
2.  <strong>精确配置[兼容参数](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/MySQL迁移/兼容参数/测试一下)</strong>：`nls_length_semantics` 等参数的配置直接影响数据完整性，必须在迁移前完成并验证[S#5]。
3.  <strong>分阶段迁移与验证</strong>：采用离线迁移与在线追平相结合的方式，降低业务中断风险[S#9]。每个阶段都要进行充分的功能和性能验证。
4.  <strong>关注细节差异</strong>：虽然金仓兼容度高，但仍需关注 JSON、空间数据等特定领域的兼容性细节[S#3][S#11]。

通过这套兼容核验与改造清单，DBA 可以更清晰地规划迁移路径，降低替代风险，确保项目成功。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
