# Oracle迁移至金仓数据库：3步搞定兼容性适配

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否曾在深夜盯着满屏红色的编译报错，看着 Oracle 存储过程迁移到目标数据库后报出 `PL/SQL: ORA-00947` 类似的错误而头疼不已？或者，在将核心业务从 Oracle 迁移至 KingbaseES 的过程中，你是否因为数据类型映射偏差、字符集编码差异，以及 PL/SQL 兼容性问题，而担心迁移后的业务逻辑出现细微的偏差？这种“迁移即重构”的恐惧，是许多企业在数据库国产化替代过程中最真实的痛点。

异构数据库迁移不仅仅是数据的搬运，更是一场关于语法、语义和执行计划的深度对齐。Oracle 向金仓数据库迁移的情况也是如此。为了降低迁移工作量，<strong>KingbaseES 在其内部实现了大量兼容 Oracle 语法和功能的特性</strong>，且对于未提供支持的 Oracle 功能，KingbaseES 也给出了相应的迁移建议。本文将带你深入理解如何通过科学的步骤，解决 Oracle 迁移至 KingbaseES 过程中的兼容性适配难题。

## 第一步：精准评估与全景扫描

迁移前的评估是决定项目成败的关键。在 Oracle 迁移至 KingbaseES 前，需先明确目标数据库对 Oracle 数据库的兼容度，得出结论后再进行迁移。这一步并非简单的数据量统计，而是对源端对象进行全面“体检”。

### 1. 组建专业团队与明确目标

应用系统从 Oracle 数据库迁移至 KingbaseES 数据库需要健全的项目团队和全面细致的项目执行过程。通常，将一个 Oracle 数据库迁移至 KingbaseES 主要包括迁移评估、迁移准备、数据迁移、应用迁移和测试与调试迁移后的系统 5 个步骤。

迁移评估包含确定迁移目标、评估迁移任务、组建迁移团队三个阶段。在这个过程中，<strong>Kingbase Data Migration System (KDTS)</strong> 发挥了重要作用。KDTS 用于迁移评估，包括迁移采集、兼容性分析、改造工作量和成本等指标评估。通过 KDTS，你可以自动化地采集 Oracle 源端的对象信息，分析其与 KingbaseES 的兼容性差异，从而量化改造工作量。

### 2. 兼容特性概览

Oracle 兼容特性概览是迁移评估的核心。异构数据库迁移的工作量主要集中在数据类型、SQL 语言、PL/SQL 语言、甚至客户端应用编程接口等诸多方面对两个数据库所进行的、大量的语法或功能的对齐处理。

<strong>数据类型</strong>

目标数据库对于源数据库数据类型的兼容度直接影响迁移的难易程度。KingbaseES 支持几乎所有的 Oracle 的特有数据类型，如 Oracle 的 `NUMBER`、`VARCHAR2`、`CHAR(n)`、`DATE`、`INTERVAL` 和 `ROWID` 等。不仅如此，KingbaseES 也支持 Oracle PL/SQL 中常用的复杂数据类型，如 Oracle 的 `RECORD` 类型、`%TYPE` 属性、`%ROWTYPE` 属性、关联数组、可变数组和嵌套表等。

*   根据《KingbaseES 与 Oracle 数据类型兼容性说明》，KingbaseES 在 Oracle 兼容模式下，能够自动映射大部分常见类型。例如，部分特殊数据类型需根据官方兼容性说明进行转换，否则 DDL 执行可能会失败。

<strong>SQL 语句与 PL/SQL</strong>

在 SQL 语句的使用上，KingbaseES 支持 Oracle 大多数常用语法。对于存储过程、函数和触发器，KingbaseES 提供了深度的兼容支持。有对应版本官方依据时，KDTS 支持这些对象的迁移与智能转换，不得一概写成“仅迁移结构”或“逻辑必须全部重写”。

*   在迁移过程中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改。用户还可使用 KDTS、KFS 等多种工具简化迁移过程。

## 第二步：环境准备与配置对齐

完成迁移评估后，迁移工程师需要开始准备迁移环境。这些准备工作诸如部署目的数据库服务器、获取并安装必要的软件、获取 Oracle 数据库的相关信息等。

### 1. 部署目的数据库服务器

部署目的数据库服务器应遵循以下原则：

*   目的数据库服务器的 CPU、内存、网络环境等硬件应尽量采用较高的配置。
*   如果需要迁移的 Oracle 数据库系统规模较大，如超过 1GB，则建议把 Oracle 和 KingbaseES 部署在不同的物理机器上。
*   为确保迁移效率，应尽量把 KingbaseES 和 Oracle 服务器部署到同一局域网内。

如果迁移数据规模较大，建议对安装的 KingbaseES 数据库服务器进行适当的优化，如增大 `shared_buffer` 大小（可根据内存情况调整）、预先创建较大的日志文件，预先申请足够的表空间数据库文件等。

### 2. 配置 Oracle 兼容开关

KingbaseES 内部提供了大量的 Oracle 兼容特性，因此，在实际的迁移过程中，一般只需对导出脚本做很少的修改。为了达到最佳兼容效果，需对目的数据库 KingbaseES 进行适当的 Oracle 兼容配置。

通常，应配置以下会话级兼容参数：

1.  <strong>`nls_length_semantics`</strong>：设定 `char` 类型字段默认单位是 `byte` 还是 `char`。此外，标识符最大长度以此值为单位。如果它为 `char`，则标识符最大长度为 63 个 `char`，否则为 63 `byte`。在 KingbaseES 系统参数 `nls_length_semantics` 缺省值是 "CHAR"，需要与待迁移的 Oracle 相同。Oracle 字符类型的 byte|char 属性的默认值是由 Oracle 提供的数据库参数 `NLS_LENGTH_SEMANTICS` 决定的。如果未修改可能会出现：迁移 `char` 类型时，由于数据库存储的类型不同，导致迁移的数据存在多余空格的情况。

2.  <strong>`search_path`</strong>：模式搜索路径。例如 `search_path` 为 `$USER,SCOTT,PUBLIC` 时，系统将首先搜索与登录用户同名的模式对象，然后搜索 SCOTT 模式对象，最后搜索 PUBLIC 模式对象。这有助于解决对象名冲突和权限问题。

3.  <strong>`default_with_oids`</strong>：OID 伪列开关。KingbaseES 支持 OID 伪列，这对于某些依赖 OID 的应用系统至关重要。

*   `nls_length_semantics` 默认值为 CHAR，标识符最大长度为 63 个 char 或 63 byte。这些配置细节直接影响迁移后的数据一致性和应用兼容性。

### 3. 源端配置优化

在迁移前的准备工作中，我们首先对 Oracle 数据库进行配置优化，确保数据一致性和日志可获取性，包括：

*   <strong>开启归档日志模式</strong>，确保数据可回滚、可增量追踪；
*   <strong>启用附加日志（Supplemental Log）</strong>，以支持更精确的数据变更捕获；
*   <strong>关闭回收站机制</strong>，避免无效对象干扰迁移过程；
*   <strong>创建迁移专用账户</strong>，并授权最低限度的数据读取和 DDL 执行权限。

## 第三步：数据迁移与智能转换

数据迁移是核心环节。KingbaseES 提供了多种工具来简化这一过程，如 <strong>Kingbase Data Transformation Service (KDTS)</strong>。

### 1. 对象与数据迁移

KDTS 用于异构数据库对象与数据迁移、智能转换、容错重试、断点续传、失败对象二次迁移和迁移报告。

在迁移过程中，你可能会遇到各种数据类型映射偏差。例如，Oracle 的 `RAW` 特有类型在 KingbaseES 中无直接对应，需转换为 `BYTEA`。系统时间作为默认值无直接对应，需手动进行转换。

*   KDTS 支持存储过程、函数和触发器的迁移与智能转换。复杂或失败对象应依据迁移报告人工复核，可修正 SQL 后二次迁移，并完成对象、数据和业务验证。

### 2. 增量同步与平滑切换

对于要求业务连续性高的场景，可以使用 <strong>Kingbase FlySync (KFS)</strong> 进行基于日志的增量实时同步。KFS 是异构数据同步软件，支持数据一致性校验。

通过 KFS，你可以实现 Oracle 到 KingbaseES 的实时数据同步，确保在切换期间数据的一致性。在切换前，需进行充分的数据校验和业务验证。

*   KFS 用于基于日志的增量实时同步，与 KingbaseES 互补。它不承载业务数据存储与查询，而是作为数据集成平台的一部分。

### 3. 应用层适配

在应用层，你需要检查 JDBC 驱动、连接池配置以及 SQL 语句的兼容性。KingbaseES 兼容 PostgreSQL 生态与语法，支持基于 PostgreSQL 开发的应用平滑迁移。

*   KingbaseES 支持 JDBC 驱动程序，方便应用层无缝切换。

## 结语

Oracle 迁移至 KingbaseES 并非简单的数据搬运，而是一场涉及语法、语义和执行计划的深度对齐。通过精准评估、环境准备与配置对齐、数据迁移与智能转换这 3 步，你可以有效降低迁移风险，确保业务平滑过渡。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
