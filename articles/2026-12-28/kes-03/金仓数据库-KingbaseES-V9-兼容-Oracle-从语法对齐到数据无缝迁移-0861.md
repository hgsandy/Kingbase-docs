# 金仓数据库｜KingbaseES V9 兼容 Oracle：从语法对齐到数据无缝迁移

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8a83df51-ecad-41a6-bd52-c95c18f1871b.webp)


你是否曾遇到过这样的场景：在 Oracle 数据库里运行得顺风顺水的存储过程，一旦迁移到新的数据库平台，就报出各种各样的语法错误？那些复杂的 PL/SQL 代码、特有的数据类型，甚至是客户端连接的 API，都像是一道道难以跨越的鸿沟。对于很多运维人员和开发者来说，异构数据库迁移不仅仅是数据的搬迁，更是一场涉及语法重构、应用适配和性能调优的“大考”。

这种焦虑非常普遍。通常，异构数据库迁移的工作量主要集中在数据类型、SQL 语言、PL/SQL 语言、甚至客户端应用编程接口等诸多方面对两个数据库所进行的、大量的语法或功能的对齐处理，Oracle 向 KingbaseES 迁移的情况也是如此 []。如果缺乏深度的兼容性支持，迁移项目往往会陷入工期无限延长、代码反复修改的泥潭。那么，金仓数据库是如何解决这一行业共性难题的？

## Oracle 兼容特性概览：从数据类型到 SQL 语句

要理解 KingbaseES 如何兼容 Oracle，首先需要拆解“兼容性”的具体构成。它不是简单的“能查能插”，而是深入到数据库内核对 Oracle 特有语法的理解与执行。

目标数据库对于源数据库数据类型的兼容度直接影响迁移的难易程度。在 KingbaseES V9R2C16 中，支持几乎所有的 Oracle 的特有数据类型，如 Oracle 的 NUMBER、VARCHAR2、CHAR(n)、DATE、INTERVAL 和 ROWID 等 []。不仅如此，KingbaseES 也支持 Oracle PL/SQL 中常用的复杂数据类型，如 Oracle 的 RECORD 类型、%TYPE 属性、%ROWTYPE 属性、关联数组、可变数组和嵌套表等 []。这意味着，在定义表结构时，你几乎不需要对字段类型进行大规模的重写。

在 SQL 语句的使用上，在 V9R2C14 版本中，KingbaseES 支持 Oracle 大多数常用的 SQL 语句。

例如，TRUNCATE 语句、层次查询（Hierarchical Query）、DUAL 伪表、SELECT INTO 的 FOR UPDATE 语句等，都能在 KingbaseES 中直接运行 []。此外，还包括 UPDATE 多列更新、INSERT INTO TABLE、DELETE FROM 语句、WITH 子句、DBLINK、CREATE FORCE VIEW 等高级特性 []。

为了降低迁移工作量，在 V9R3C11 版本中，KingbaseES 在其内部实现了大量兼容 Oracle 语法和功能的特性，且对于未提供支持的 Oracle 功能，KingbaseES 也给出了相应的迁移建议 []。这种深度的内部兼容实现，使得在实际的迁移过程中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改 []。

## PL/SQL 兼容：迁移的核心难点与解决方案

如果说 SQL 语句的兼容是迁移的“表层工作”，那么 PL/SQL（过程化 SQL）的兼容则是迁移的“深水区”。很多企业的核心业务逻辑都封装在存储过程、函数和触发器中，这部分代码的迁移难度最大，工作量也最高。

在 V9R1C10 及后续版本中，KingbaseES 在 PL/SQL 语法兼容和 PL/SQL 对象兼容方面均提供了支持 []。这意味着，数据库内核层面能够解析并执行 Oracle 风格的 PL/SQL 代码，包括复杂的控制流、异常处理以及对象类型的方法调用等。

然而，需要注意的是，并非所有 Oracle 特有的高级特性都能做到 100% 无缝兼容。例如，Object type 的方法的连续调用在 KingbaseES 中是不支持的 []。同样，PL/SQL 同名同参数的存储过程和函数（重载）在 KingbaseES 中也是不支持的 []。对于这些不支持的特性，KingbaseES 并非简单报错，而是通过迁移工具提供智能转换建议，或在官方文档中给出明确的改造指引。

在实际项目中，这种“大部分自动兼容 + 小部分人工辅助”的模式，极大地降低了迁移风险。迁移工程师可以利用工具先进行自动化扫描和转换，再针对少量不兼容对象进行人工复核与代码修正 []。

## 迁移实战：从环境准备到参数配置

理解了兼容特性后，我们来看具体的迁移实战流程。Oracle 向 KingbaseES 的迁移通常包含数据库迁移、用户迁移、数据迁移和应用程序迁移，这些内容必须严格按照顺序进行，否则可能会导致迁移受阻 []。

### 迁移准备与环境部署

基于 V9R2C14 版本的建议，在完成迁移评估后，迁移工程师需要开始准备迁移环境。部署目的数据库服务器应遵循以下原则：目的数据库服务器的 CPU、内存、网络环境等硬件应尽量采用较高的配置；如果需要迁移的 Oracle 数据库系统规模较大，如超过 1GB，则建议把 Oracle 和 KingbaseES 部署在不同的物理机器上；为确保迁移效率，应尽量把 KingbaseES 和 Oracle 服务器部署到同一局域网内 []。

迁移前应获取并安装必要的软件，包括 Oracle 数据库系统、KingbaseES 数据库系统、PL/SQL Developer、JDBC 和 ODBC 驱动程序、C 语言开发工具、OCI 软件等 []。如果迁移数据规模较大，建议对安装的 KingbaseES 数据库服务器进行适当的优化，如增大 shared_buffers 大小、预先创建较大的日志文件，预先申请足够的表空间数据库文件等 []。

### 关键参数配置：让 KingbaseES 像 Oracle 一样工作

在迁移过程中，配置 KingbaseES 的 Oracle 兼容开关是关键一步。根据实际情况，应对目的数据库 KingbaseES 进行适当的 Oracle 兼容配置。

首先，需要配置会话级兼容参数 `nls_length_semantics`。该参数设定 char 类型字段默认单位是 byte 还是 char。在 KingbaseES 系统参数 `nls_length_semantics` 缺省值是 "CHAR"，需要与待迁移的 Oracle 相同 []。Oracle 字符类型的 byte|char 属性的默认值是由 Oracle 提供的数据库参数 NLS_LENGTH_SEMANTICS 决定的。如果未修改可能会出现：迁移 char 类型时，由于数据库存储的类型不同，导致迁移的数据存在多余空格的情况 []。

其次，配置 `search_path`。例如 `search_path` 为 `$USER,SCOTT,PUBLIC` 时，系统将首先搜索与登录用户同名的模式对象，然后搜索 SCOTT 模式对象，最后搜索 PUBLIC 模式对象 []。这有助于保持对象引用的逻辑一致性。

此外，还需要配置 `default_with_oids`，即 OID 伪列开关。Oracle 中某些特性依赖于 OID 的隐式支持，开启此开关可以模拟 Oracle 的行为 []。

### 数据库、用户与数据迁移

在目标 KingbaseES 上，需创建与源 Oracle 用户（如 scott）同名的用户，并创建与源 Oracle（如 ORCL）同名的数据库，属主为 scott []。所创建数据库的字符集应与 Oracle 数据库字符集一致。

确定使用在线迁移还是离线迁移，根据不同需要制定不同的迁移策略，使用 KDTS 和 FlySync 完成数据库迁移 []。KDTS 用于对象与数据的搬迁，而 FlySync 用于基于日志的增量实时同步，确保在割接前数据的一致性 []。

## 应用程序移植与测试

应用程序移植是指将 Oracle API 方式或嵌入式 SQL 方式的应用程序迁移至 KingbaseES。它主要包括接口驱动程序和连接方法的迁移，以及 Oracle 扩展或私有的、且 KingbaseES 未兼容的 API 迁移 []。

在实际应用中，应用程序迁移与移植系统测试与调试通常交叉进行。由于 KingbaseES 内部提供了大量的 Oracle 兼容特性，通常该项任务的工作量较少 []。但在迁移前，务必检查数据库对象迁移是否完成，因为应用程序中可能会访问和操作前面迁移的数据库对象 []。

通过上述步骤，企业可以系统性地将 Oracle 业务平滑迁移至 KingbaseES，实现从语法兼容到数据无缝迁移的完整闭环。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
