# MySQL兼容金仓数据库是什么

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1acd287b-ecb3-48bc-a048-fcf1a1390dbe.webp)


如果你跟我一样经常做数据库迁移，一定遇到过这种场景：业务代码全是用 MySQL 语法写的，突然要切到一个国产数据库。改代码？几百个存储过程改到吐。不改？兼容性报错让你怀疑人生。

金仓数据库（KingbaseES）针对这一痛点，提供了 MySQL 兼容模式。简单来说，它就像是一个拥有“同声传译”功能的翻译官，能够理解并执行原生的 MySQL 指令，让你原来的应用在迁移后，大概率能直接跑起来，无需重写代码。

本文将为你解释什么是 MySQL 兼容金仓数据库，以及它是如何帮助你将业务平滑迁移到国产数据库的。

## 什么是 MySQL 兼容金仓数据库？

KingbaseES（MySQL兼容版）是电科金仓（原人大金仓）自主研发的商用关系型数据库管理系统（DBMS）[]。

它不是简单的“翻译器”，而是通过内核级的兼容模式，提供了高度的语法、数据类型及函数兼容性 []。

这意味着：
- 你原来在 MySQL 里写的那堆 SQL，拿过来大概率能直接跑 []。
- 它支持 MySQL 常用功能，从功能兼容阶段过渡到强性能兼容、生态全面兼容阶段 []。
- 在迁移过程中对上层应用透明，实现低成本、低难度、低风险的平滑迁移 []。

## 兼容性体现在哪些方面？

### 基础语法与数据类型

KingbaseES 完成了对 SQL 语法及 PL/MySQL 过程化语言的语法基础兼容 []。

具体包括：
- <strong>数据类型</strong>：兼容 MySQL 的常用数据类型。
- <strong>内置函数</strong>：支持 MySQL 的常用字符串、日期等函数。
- <strong>DML/DQL 语句</strong>：支持 SELECT、INSERT、UPDATE、DELETE 等数据操作。
- <strong>控制语句</strong>：支持存储过程、函数、触发器、游标等 []。

### 高级特性与语法糖

除了基础兼容，KingbaseES 还支持一些 MySQL 特有的高级特性：
- <strong>特殊类型</strong>：支持 BIT、ENUM、SET 类型 []。
- <strong>INTERVAL 表达式</strong>：支持 MySQL 的时间间隔计算 []。
- <strong>用户变量</strong>：支持 MySQL 的用户变量机制 []。
- <strong>REPLACE 语句</strong>：支持 REPLACE INTO 语法 []。
- <strong>INSERT ON DUPLICATE KEY</strong>：支持 MySQL 的“存在则更新，不存在则插入”逻辑 []。
- <strong>INSERT IGNORE INTO</strong>：支持忽略报错的插入操作 []。
- <strong>DELETE/UPDATE LIMIT</strong>：支持在删除和更新语句中使用 LIMIT 子句 []。
- <strong>CURRENT_TIMESTAMP ON UPDATE</strong>：建表时兼容自动更新时间戳 []。
- <strong>COMMENT 子句</strong>：支持表和字段的注释 []。
- <strong>多表更新</strong>：支持多表联合更新 []。

### 协议与驱动兼容

KingbaseES 实现了 MySQL 协议和驱动的兼容，这意味着你的应用程序无需修改连接字符串或驱动包，即可直接连接金仓数据库 []。

## 迁移过程如何操作？

### 迁移前的准备

迁移前，你需要了解源端和目标端的差异。
- <strong>源端</strong>：你的 MySQL 数据库。
- <strong>目标端</strong>：金仓数据库（KingbaseES MySQL 兼容版）。

建议先进行迁移评估，使用 <strong>KES DMS（Kingbase Data Migration System）</strong> 进行对象扫描、兼容性分析和改造点评估 []。

### 数据迁移执行

对于数据的搬迁，可以使用 <strong>KES DTS（Kingbase Data Transformation Service）</strong> 进行对象与数据搬迁 []。

迁移流程通常包括：
1. <strong>逻辑导出/导入</strong>：使用工具将 MySQL 数据导出，再导入到金仓数据库。
2. <strong>使用官方迁移工具</strong>：如 KDTS，验证生僻字数据能否实现无损迁移 []。

### 生僻字与数据完整性

在政务、金融、文化等领域，生僻字、古汉字、特殊符号应用广泛，是数据完整性的“试金石” []。

KingbaseES 通过内核级 MySQL 兼容模式，验证了存储一致性：在同等字符集配置下，KingbaseES（MySQL 模式）与 MySQL 对生僻字的底层二进制存储完全一致 []。

同时，验证了操作兼容性：关键 DML 操作、常用字符串函数、LIKE 查询、排序等行为在金仓 MySQL 模式下与原生 MySQL 一致 []。

## 性能与高可用能力

### SQL 优化

KingbaseES V9R3C18 版本在 MySQL 兼容版中提供了丰富的 SQL 优化能力 []。

- <strong>OR Expansion</strong>：优化 OR 条件查询。
- <strong>DISTINCT+LIMIT 下推</strong>：将去重和限制行数操作下推到存储层执行。
- <strong>Memoize 缓存</strong>：缓存中间结果，提升重复查询性能。
- <strong>扩展统计信息</strong>：提供更准确的统计信息，帮助优化器选择更优的执行计划 []。

### 高可用架构

KingbaseES 软件能够提供一主一备以及一主多备的高可用集群架构 []。

- <strong>故障容灾</strong>：实现数据及实例级（异地）故障容灾 []。
- <strong>高并发性能</strong>：提供多节点并行服务，内存融合及存储共享，实现高并发性能利用最大化 []。
- <strong>读写分离</strong>：结合读写分离或备份使用同步，实现数据保护最大化 []。

在 V9R3C18 版本中，还引入了集群扩容速率控制、并行故障检测、智能故障恢复、重做日志 DDL 解析等高可用能力 []。

## 适用场景与注意事项

### 适用场景

KingbaseES MySQL 兼容版适用于以下场景：
- <strong>业务系统国产化替代</strong>：将基于 MySQL 的业务系统迁移至国产金仓数据库 []。
- <strong>遗留系统迁移</strong>：应用代码全是用 MySQL 语法写的，需要迁移到国产数据库 []。
- <strong>数据完整性要求高</strong>：涉及生僻字、古汉字等复杂字符数据的迁移 []。

### 注意事项

- <strong>字符集配置</strong>：迁移时需确保源端和目标端的字符集配置一致，以保证存储一致性 []。
- <strong>边界情况测试</strong>：建议系统性测试系统在遇到非法字符、编码错配、数据溢出等边界情况时的错误处理机制 []。
- <strong>版本选择</strong>：KingbaseES 提供标准版、企业版、专业版、开发版等多种版本，这些版本构建于同一数据库引擎上，不同平台版本完全兼容 []。

## 常见问题解答

### Q：MySQL 兼容版是否支持所有 MySQL 功能？
A：KingbaseES 兼容 MySQL 常用功能，包括语法、数据类型、内置函数、DML、DQL 语句、存储过程、函数、触发器等 []。具体支持情况需结合版本确认。

### Q：迁移过程中是否需要修改应用程序代码？
A：在大多数情况下，由于 KingbaseES 实现了 MySQL 协议和驱动的兼容，应用程序无需修改连接字符串或驱动包即可直接连接 []。但对于使用了 MySQL 特有且未兼容功能的代码，可能需要进行少量调整。

### Q：生僻字迁移会不会乱码？
A：KingbaseES 通过内核级 MySQL 兼容模式，验证了在同等字符集配置下，与 MySQL 对生僻字的底层二进制存储完全一致 []。只要配置正确，可以实现无损迁移。

### Q：性能相比原生 MySQL 如何？
A：KingbaseES 在 MySQL 兼容版中提供了丰富的 SQL 优化能力，如 OR Expansion、DISTINCT+LIMIT 下推、Memoize 缓存等，旨在实现强性能兼容 []。具体性能表现因场景而异。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
