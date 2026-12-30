# 金仓数据库如何处理 CLOB BLOB 大字段

你是否遇到过这样的场景：业务系统迁移时，原本存储图片、PDF 或长文本的字段突然报错了？在 MySQL 中，你可能习惯了 `LONGTEXT` 或 `BLOB` 的无缝衔接，但迁移到国产数据库时，却发现大字段（CLOB/BLOB）的读写行为变得异常。尤其是当应用层使用 MyBatis 等 ORM 框架时，`getBlob` 或 `getClob` 的调用方式稍有不同，就会导致数据截断、乱码甚至连接超时。这种“大字段适配”的坑，往往是项目迁移中最隐蔽、也最耗时的一环。

更令人头疼的是，不同兼容模式下的数据库内核实现机制完全不同。有的数据库将大对象独立存储，用户表只存一个 ID；有的则像 MySQL 一样直接内联存储。如果你不了解底层的 OID 机制和 JDBC 驱动的差异，在更新大字段时可能会发现接口失效，或者读取时性能极差。作为开发者，我们需要的不仅仅是一个能存下 1GB 文本的字段，更是一套稳定、高效且兼容现有代码的解决方案。

## 什么是 CLOB 和 BLOB？为什么它们让人头疼？

CLOB（Character Large Object）和 BLOB（Binary Large Object）是数据库中用于存储大型数据的两种特殊类型。简单来说，<strong>BLOB 用于存储二进制数据</strong>，如图片、音频、视频文件；而 <strong>CLOB 用于存储大型字符数据</strong>，如长篇文章、富文本、XML 文档或 JSON 大报文。

为什么它们比普通字段让人头疼？因为大字段的数据量远超常规行数据。如果处理不当，它们会占用大量内存，导致数据库 I/O 飙升，甚至拖垮整个事务。在传统关系型数据库中，大字段通常不直接存储在行内，而是通过一种特殊的机制进行外置存储，这引入了额外的读取步骤和复杂性。

以 KingbaseES 为例，它针对不同的应用场景提供了灵活的兼容模式，确保无论是存储二进制图片还是超长文本，都能找到最合适的方式。

## KingbaseES 的大对象存储机制解析

在 KingbaseES 中，大对象的处理机制因兼容模式的不同而有所差异。理解这一差异，是解决大字段问题的关键。

在 <strong>Oracle 兼容模式</strong>下，KingbaseES 提供了原生的 `BLOB` 和 `CLOB` 数据类型。这意味着你可以像在 Oracle 中一样，直接在表中定义 `col1 CLOB` 或 `col2 BLOB`。数据库内核会直接管理这些大对象数据，JDBC 驱动也提供了完整的 `java.sql.Blob` 和 `java.sql.Clob` 接口实现。在这种模式下，你可以自由地使用 `setClob`、`setBlob` 等方法进行读写，行为与 Oracle 高度一致。

而在 <strong>PostgreSQL 兼容模式</strong>下，机制则有所不同。为了保持与 PG 生态的兼容性，KingbaseES 将大对象统一存储在系统大对象表中，而用户表中只存储大对象的实际存储地址，类型为 `oid`（Object Identifier）。这意味着，当你创建一个包含大对象的表时，系统实际上是在系统大对象表中分配空间，并在用户表中记录一个 OID 引用。这种设计实现了行数据与具体大对象内容的解耦，有助于提高查询性能，避免大对象数据阻塞常规行读取。

<strong>在 MySQL 兼容模式下</strong>，KingbaseES 同样提供了 `BLOB` 类型，并兼容 `TEXT`/`LONGTEXT` 类型，以支持从 MySQL 平滑迁移的业务系统。这种模式下，大字段的处理方式与 MySQL 类似，极大地降低了迁移成本。

## 深入分析：JDBC 驱动与 API 的差异

理解了存储机制，我们还需要关注应用层如何通过 JDBC 驱动与数据库交互。这是开发中最容易出错的环节。

KingbaseES 的 JDBC 驱动实现了 JDBC 标准的两个核心接口：`java.sql.Blob` 和 `java.sql.Clob`。不同兼容模式下的接口实现程度存在差异。

在 <strong>Oracle 兼容模式</strong>中，两个类的接口均已完整实现。你可以正常使用 `setBinaryStream`、`setBytes` 来设置 BLOB 数据，使用 `setCharacterStream`、`setString` 来设置 CLOB 数据。这种全功能支持，使得从 Oracle 迁移来的应用无需修改代码即可运行。

但在 <strong>PG 兼容模式</strong>下，情况则稍显复杂。由于 PG 兼容模式下大对象统一存储在系统表中，且驱动对 `Clob` 类的实现与标准 PG 驱动保持一致，<strong>Clob 和 Blob 接口均实现了标准的获取和设置数据的接口</strong>。这意味着，在 PG 兼容模式下，你可以像使用标准 PG 驱动一样直接使用 `setClob`、`setBlob` 等标准接口，无需特殊区分或降级使用 Blob 接口。这种设计符合 PG 的内核逻辑，简化了开发者的使用。

<strong>在 MySQL 兼容模式下</strong>，KingbaseES 对 JDBC Blob 标准接口的兼容度非常高。`setBlob`、`getBlob`、`getBinaryStream`、`setBinaryStream`、`getBytes`、`setBytes` 等核心方法的行为与 MySQL 完全一致。这对于从 MySQL 迁移的应用来说，意味着<strong>大字段数据不需要额外的适配工作</strong>，原有业务代码可以直接复用。

## 实践应用：SpringBoot + MyBatis 中的大字段处理

理论再好，也要落实到代码中。以下是在 SpringBoot + MyBatis 项目中处理 CLOB/BLOB 大字段的具体实践。

### 1. 建表语句的差异

首先，你需要根据目标数据库的兼容模式，编写正确的建表语句。

在 <strong>Oracle 兼容模式</strong>下：
```sql
CREATE TABLE clob_table(col1 CLOB, col2 CLOB, col3 CLOB);
CREATE TABLE blob_table(col1 BLOB, col2 BLOB, col3 BLOB);
```

在 <strong>PG 兼容模式</strong>下：
用户表依然支持直接定义 CLOB/BLOB 类型，KingbaseES 内核会自动处理底层存储（可能通过 OID 机制或 TOAST 机制）。
```sql
CREATE TABLE clob_table(col1 CLOB, col2 CLOB, col3 CLOB);
CREATE TABLE blob_table(col1 BLOB, col2 BLOB, col3 BLOB);
```
注意：在 PG 兼容模式下，虽然用户层使用 CLOB/BLOB 类型，但底层存储可能涉及 OID 引用，这是内部存储细节，用户无需手动指定 `oid` 类型。

在 <strong>MySQL 兼容模式</strong>下：
通常使用 `LONGTEXT` 或 `BLOB` 类型，与标准 MySQL 一致。

### 2. 数据写入与更新

在应用层，使用 `PreparedStatement` 来绑定大对象参数是最常见的做法。

<strong>在 Oracle 兼容模式下</strong>，你可以直接使用 `setClob` 和 `setBlob`：
```java
PreparedStatement pstmt = conn.prepareStatement(
    "insert into bio(image,text) values(?,?)");
pstmt.setBlob(1, authorImage); // 设置 BLOB
pstmt.setClob(2, authorBio);   // 设置 CLOB
pstmt.executeUpdate();
```
此外，还可以使用 `setBinaryStream`、`setBytes` 设置 BLOB，使用 `setCharacterStream`、`setString` 设置 CLOB，提供了多种选择。

<strong>在 PG 兼容模式下</strong>，由于 KingbaseES 的 JDBC 驱动完整实现了标准接口，你可以直接使用 `setClob` 和 `setBlob` 进行更新，无需像某些旧版本或特定配置那样寻找替代接口。

### 3. 数据读取

读取大对象数据的流程相对统一。无论哪种兼容模式，你都可以通过 `ResultSet` 获取大对象句柄，然后调用相应的方法读取数据。

```java
Blob blob = rs.getBlob("col1");
Clob clob = rs.getClob("col2");

// 后续通过 blob.getBinaryStream() 或 clob.getCharacterStream() 读取数据
```

<strong>对于 SpringBoot 项目迁移到 KingbaseES MySQL 兼容版本</strong>，由于 JDBC 接口的高度兼容，原有的 MyBatis 配置和代码通常无需修改。例如，存储长篇文章、富文本内容、日志详情等场景，直接使用原有的 `CLOB` 类型字段（或对应的 `TEXT` 类型）即可，实现了<strong>无感迁移</strong>，大幅降低了信创改造的开发量和回归测试成本。

## 大对象管理的最佳实践

虽然 KingbaseES 提供了强大的大对象支持，但在实际生产中，仍有一些最佳实践需要注意。

<strong>1. 孤儿对象清理</strong>
在 PG 兼容模式下，大对象存储在系统大对象表中，而用户表只存 OID。如果用户删除了记录，但忘记清理系统大对象表中的对应数据，就会产生“孤儿对象”，占用存储空间。建议定期使用 `sys_lo_unlink` 函数清理，或在应用层删除记录时同步调用清理函数。

<strong>2. 事务一致性控制</strong>
对于频繁读写的大对象，建议配合事务进行一致性控制。KingbaseES 支持通过 `lo_import` 和 `lo_export` 在文件系统和数据库之间导入导出大对象，这在备份和恢复场景中非常有用。

<strong>3. 替代方案考量</strong>
对于只读场景或超大文件，如果大对象管理过于复杂，可以考虑使用外部表或自动存储优化机制作为替代方案。KingbaseES 支持大对象的自动外置存储与压缩（类似 PostgreSQL 的 TOAST 机制），可以自动将大字段压缩并存储在单独的存储区域，对应用透明，简化了开发者的负担。

## 结语

KingbaseES 通过提供多种兼容模式下的 CLOB/BLOB 处理机制，既保证了与 Oracle、MySQL 等传统数据库的无缝迁移，又通过 PG 兼容模式下的 OID 解耦设计提升了大对象管理的灵活性。开发者只需根据目标数据库的兼容模式，选择合适的 JDBC 接口和建表策略，即可轻松应对大字段存储挑战。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
