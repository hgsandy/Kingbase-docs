# MySQL迁移至金仓数据库：存储过程兼容陷阱与改造指南

你是否曾对着 MySQL 里成百上千个存储过程发愁？

当业务系统需要从开源数据库迁移到国产数据库时，最让人头疼的往往不是简单的数据搬迁，而是那些深埋业务逻辑的存储过程。

你习惯了在 MySQL 里用 `LIMIT m,n` 分页，习惯了用 `auto_increment` 自增，甚至习惯了某些 MySQL 特有的字符串函数。突然有一天，运维告诉你：“我们要做信创替代，源库要换成金仓数据库。”

这时候，你面临的选择很残酷：改代码？几百个存储过程改到吐；不改？兼容性报错让你怀疑人生。

金仓数据库通过其内核级的兼容能力，提供了高度的语法和数据类型支持，旨在实现应用的低成本迁移。但在迁移过程中，<strong>存储过程</strong>和<strong>特殊字符处理</strong>往往是“深水区”。本文将深入探讨从 MySQL 迁移到金仓数据库时，如何避开存储过程兼容陷阱，并实现数据完整性的无损迁移。

## 一、 迁移的痛点：存储过程与特殊字符的双重挑战

在数据库迁移项目中，数据结构的迁移相对容易，但存储过程（Stored Procedures）和触发器（Triggers）的迁移往往充满不确定性。

### 1. 存储过程：逻辑的黑盒

存储过程是封装在数据库内部的代码块，用于执行特定的数据库操作。在 MySQL 中，存储过程通常使用 SQL 语句结合流控制结构（如 `IF`, `LOOP`, `WHILE`）编写。

当迁移到金仓数据库时，虽然金仓提供了 MySQL 兼容模式，但不同数据库底层对 SQL 标准的实现细节存在差异。

- <strong>语法差异</strong>：MySQL 的存储过程语法与 Oracle 或 SQL Server 兼容模式下的语法存在区别。金仓在 MySQL 兼容模式下，旨在兼容 MySQL 的存储过程语法，但在复杂逻辑、自定义函数调用、异常处理机制上，可能遇到细微的语义差异。
- <strong>数据类型映射</strong>：MySQL 中的 `LONGTEXT`、`TEXT` 等大字段类型，在金仓中对应 `CLOB` 类型。JDBC 的 `Clob` 接口、MyBatis 的 `TypeHandler` 都需要相应调整。
- <strong>变量与游标</strong>：MySQL 存储过程中常用的局部变量、游标（Cursor）和条件处理器，在金仓中需要验证其生命周期和异常捕获机制是否一致。

### 2. 特殊字符：数据完整性的试金石

除了代码逻辑，数据的完整性也是迁移的核心生命线。

特别是在政务、金融、文化等领域，数据库中广泛存在<strong>生僻字、古汉字、特殊符号</strong>。这些字符在 MySQL 和金仓数据库中的底层二进制存储是否一致？

- <strong>字符集配置</strong>：迁移必须在<strong>同等的字符集配置</strong>下进行，才能确保底层二进制存储一致。
- <strong>非法字符处理</strong>：系统在遇到编码错配、数据溢出等边界情况时，错误处理机制是否稳定？
- <strong>迁移工具</strong>：使用官方迁移工具（如 KDTS）时，能否实现生僻字数据的<strong>无损迁移</strong>？

## 二、 概念解析：金仓 MySQL 兼容模式与迁移工具链

要解决上述问题，首先需要理解金仓数据库的兼容架构和迁移工具链。

### 1. KingbaseES MySQL 兼容模式

金仓数据库（KingbaseES）提供了 MySQL 兼容模式。该模式旨在提供高度的语法、数据类型及函数兼容性，助力实现应用的平滑迁移。

- <strong>内核级兼容</strong>：通过内核级的优化，兼容 MySQL 的 SQL 语法、数据类型（如 `INT`, `VARCHAR`, `TEXT`/`CLOB`）、函数（如 `SUBSTRING`, `CONCAT`）以及存储过程语法。
- <strong>配置一致性</strong>：迁移时，需确保金仓 MySQL 兼容模式与源 MySQL 的字符集、排序规则（Collation）保持一致，这是数据完整性的基石。

### 2. 迁移工具链：KDMS 与 KDTS

金仓提供了完整的迁移工具链，分别负责评估和执行：

- <strong>KDMS (Kingbase Data Migration System)</strong>：迁移评估系统。用于迁移采集、兼容性分析、改造工作量和成本评估。在迁移前，通过 KDMS 扫描源库对象，识别存储过程、触发器等复杂对象，并生成兼容性分析报告。
- <strong>KDTS (Kingbase Data Transformation Service)</strong>：数据迁移服务。用于异构数据库对象与数据搬迁、智能转换、容错重试、断点续传。在迁移执行阶段，KDTS 负责将 MySQL 的存储过程、数据表、数据迁移到金仓，并提供迁移报告。

> 注意：KFS (Kingbase FlySync) 是异构数据同步软件，用于实时同步，不负责迁移评估或一次性迁移执行。

## 三、 深入分析：存储过程兼容陷阱与解决方案

在实际迁移中，存储过程迁移失败是常见痛点。根据 KDTS 的常见问题排查，主要原因包括 SQL 语法差异、数据类型兼容错误等。

### 1. 存储过程/函数迁移失败：SQL 语法差异

<strong>问题现象</strong>：迁移时提示存储过程或函数迁移失败。

<strong>可能原因</strong>：MySQL 与金仓在存储过程语法上存在细微差异。例如，MySQL 的 `DELIMITER` 语句、局部变量声明、游标定义等，在金仓 MySQL 兼容模式下可能需要微调。

<strong>解决方案</strong>：
- <strong>查看日志定位</strong>：进入 KDTS 的「迁移日志」→「Error 日志」查看详细报错信息。
- <strong>手动改写</strong>：根据日志提示，定位不兼容的 SQL 语法，手动改写存储过程代码。例如，调整变量声明方式、修改异常处理逻辑等。
- <strong>重新迁移</strong>：修改后，通过 KDTS 进行失败对象的二次迁移。

### 2. 数据类型兼容错误：大字段与特殊字符

<strong>问题现象</strong>：迁移时报数据类型兼容错误，或迁移后出现乱码、数据截断。

<strong>可能原因</strong>：
- <strong>大字段映射</strong>：MySQL 的 `LONGTEXT`、`TEXT` 在金仓中对应 `CLOB` 类型。应用程序中的 JDBC `Clob` 接口、MyBatis `TypeHandler` 需要适配。
- <strong>字符集不一致</strong>：源库与目标库字符集配置不一致，导致生僻字、特殊符号在迁移过程中丢失或乱码。

<strong>解决方案</strong>：
- <strong>检查类型映射</strong>：在迁移前，通过 KDMS 检查数据类型映射关系，必要时手动调整目标表结构。
- <strong>统一字符集</strong>：确保金仓 MySQL 兼容模式的字符集与源 MySQL 一致（如 `utf8mb4`）。
- <strong>流式读取</strong>：对于大文本数据，使用流式读取方式（如 JDBC 的 `getCharacterStream()`），避免一次性加载大对象到内存，提高性能并减少内存溢出风险。

### 3. 连接与配置问题

<strong>问题现象</strong>：连接测试失败、工具启动报错。

<strong>可能原因</strong>：
- <strong>网络不通</strong>：源端和目标端端口未开放，防火墙拦截。
- <strong>环境缺失</strong>：缺少 JDK 或 JAVA_HOME 未配置。
- <strong>目标模式不存在</strong>：未提前创建目标数据库。

<strong>解决方案</strong>：
- <strong>检查网络</strong>：确保源端和目标端端口双向开放。
- <strong>配置 JDK</strong>：确认已安装 JDK 8 及以上版本，并正确配置 JAVA_HOME。
- <strong>预创建模式</strong>：在 KingbaseES 中预先创建目标数据库并授权。

## 四、 实践应用：从 MySQL 到金仓的迁移最佳实践

以一个典型的 SpringBoot 项目为例，演示如何从 MySQL 迁移到金仓数据库，并处理存储过程和大字段问题。

### 1. 迁移前评估：使用 KDMS

在迁移开始前，使用 KDMS 对 MySQL 源库进行扫描。

- <strong>对象扫描</strong>：扫描存储过程、函数、触发器、视图等对象。
- <strong>兼容性分析</strong>：识别不兼容的存储过程语法、数据类型。
- <strong>工作量评估</strong>：生成改造工作量报告，为迁移计划提供依据。

### 2. 迁移执行：使用 KDTS

根据 KDMS 的评估结果，使用 KDTS 执行迁移。

- <strong>结构迁移</strong>：迁移表结构、索引、约束。注意大字段类型映射（`TEXT` -> `CLOB`）。
- <strong>数据迁移</strong>：迁移业务数据。对于包含生僻字的数据，确保字符集一致，实现无损迁移。
- <strong>存储过程迁移</strong>：迁移存储过程。对于迁移失败的存储过程，根据错误日志手动改写后，进行二次迁移。

> 在实际迁移中，确保源库与目标库字符集配置一致，是实现生僻字数据无损迁移的关键。

### 3. 应用层适配：大字段与存储过程调用

迁移完成后，需对应用层进行适配。

- <strong>大字段适配</strong>：
    - <strong>JDBC</strong>：使用 `PreparedStatement.setClob()` 和 `ResultSet.getClob()` 处理大字段。
    - <strong>MyBatis</strong>：配置 `ClobTypeHandler` 或自定义 TypeHandler，确保大字段读写正确。
    - <strong>流式处理</strong>：对于超大文本，使用流式读取，避免内存溢出。

- <strong>存储过程调用</strong>：
    - <strong>JDBC</strong>：使用 `Connection.prepareCall()` 和 `call` SQL 转义序列调用存储过程。
    - <strong>参数映射</strong>：确保输入输出参数类型与金仓存储过程定义一致。

### 4. 迁移后验证：数据校验

迁移完成后，进行数据校验。

- <strong>行数校验</strong>：对比源库和目标库的表行数。
- <strong>数据内容校验</strong>：抽样对比关键字段数据，特别是生僻字、大字段数据。
- <strong>业务功能验证</strong>：运行核心业务功能，验证存储过程调用是否正常。

## 五、 结语

从 MySQL 迁移到金仓数据库，存储过程和大字段是两大核心挑战。通过金仓的 MySQL 兼容模式、KDMS 评估工具和 KDTS 迁移工具，结合应用层的适配，可以实现平滑迁移。

<strong>核心要点</strong>：迁移前用 KDMS 评估兼容性，迁移中用 KDTS 执行并处理失败对象，迁移后重点校验大字段和生僻字数据的完整性。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
