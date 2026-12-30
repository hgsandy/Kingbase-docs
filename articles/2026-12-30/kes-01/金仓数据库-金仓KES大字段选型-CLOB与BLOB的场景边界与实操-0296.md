# 金仓数据库｜金仓KES大字段选型：CLOB与BLOB的场景边界与实操

![文章示意图](https://ewidget.top/media/ed369daa3f55b8d0b389a1a9.png)

你是否曾在处理长文本或图片上传时，面对数据库里那一堆 `VARCHAR` 和 `BLOB` 字段感到困惑？当业务量从几万条膨胀到几千万条，原本流畅的查询突然变得卡顿，日志里充斥着关于大对象（LOB）的性能警告。这不仅是存储大小的问题，更是选型逻辑与场景边界模糊带来的架构隐患。

很多开发者在从 [MySQL](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/MySQL迁移/SQL语法/MySQL和KingbaseES字符串排序规则对比)、Oracle 迁移到国产数据库时，最容易踩坑的就是大字段数据类型的兼容问题。MySQL 的 `LONGTEXT` 在金仓里怎么对应？JDBC 的 `Clob` 接口能不能直接用？Mybatis 的 `TypeHandler` 要不要改？作为有十几年经验的老 DBA，这次我们用金仓 KES V9 的 MySQL 兼容版，从零搭建 SpringBoot 项目，完整走一遍 CLOB 字段的建表、写入、查询、更新、流式读取全流程，把踩过的坑和实测结论都记下来，方便大家迁移时直接参考。

## 概念边界：CLOB 与 BLOB 的本质区别

在深入代码之前，我们必须先厘清 CLOB 和 BLOB 的核心定义。

<strong>CLOB（Character Large Object）</strong>，即字符大对象，专门用于存储超长的<strong>文本数据</strong>。比如富文本编辑器生成的 HTML 内容、长篇技术文档、XML 配置文件或者 JSON 大报文。它的核心特征是“字符集敏感”，数据库在处理 CLOB 时，会考虑字符编码（如 UTF-8、GBK）和校对规则（Collation）。

<strong>BLOB（Binary Large Object）</strong>，即二进制大对象，用于存储<strong>非文本的二进制数据</strong>。比如用户上传的图片（JPG/PNG）、语音文件、视频片段、PDF 扫描件，或者序列化后的二进制流。BLOB 的核心特征是“字节流导向”，它不关心数据代表什么字符，只关心字节的原始排列。

在 [KingbaseES](https://bbs.kingbase.com.cn/knowledge/kes/SQL和数据对象/数据库对象/KingbaseES的临时表) 中，LOB 数据类型主要提供了四种不同类型的 LOB：CLOB、NCLOB、BLOB、BYTEA。

- 文本型的大数据对象可以使用 CLOB 类型进行存储。
- 语音、图片、视频等非文本型的大数据对象可以使用 BLOB 类型进行存储。
- 当以上几种 LOB 都能满足应用要求时，推荐使用 BLOB，因为 BLOB 没有字符集转换的开销。

为了更直观地理解，我们可以做一个类比：

| 数据类型 | 类比对象 | 适用场景 | 核心特征 |
| :--- | :--- | :--- | :--- |
| <strong>CLOB</strong> | <strong>长篇手稿</strong> | 富文本、日志详情、长文章 | 字符集敏感，需考虑编码转换 |
| <strong>BLOB</strong> | <strong>密封档案袋</strong> | 图片、语音、视频、二进制流 | 二进制流，无字符集转换开销 |
| <strong>VARCHAR</strong> | <strong>便签纸</strong> | 短文本（< 4KB） | 定长或变长，索引友好 |

<strong>注意</strong>：非结构化数据是指不能被分解为标准组件的数据。例如：一个员工可以分解为姓名（字符串），标识（数字），薪水等等。但是，若给的是一张图片，会发现数据是由一长串 0 和 1 的数字流，在数据存储方面，它们不能分解为良好的结构。非结构化的数据往往是非常大的，如文本、图片、视频片断或音乐等。一个典型的员工纪录可以有几百个字节，但是即使是少量的多媒体数据也可能有它几千倍那么大。

## 场景边界与反例对照表

选型的关键在于“什么场景用 CLOB，什么场景用 BLOB，什么场景根本不该用 LOB”。以下是基于金仓 KES 实际运行经验的场景边界分析。

### 场景边界判定

1. <strong>数据性质判定</strong>：
   - 如果数据是<strong>可读的文本</strong>，且业务逻辑需要对其进行字符集转换、排序或比较，选择 <strong>CLOB</strong>。
   - 如果数据是<strong>二进制流</strong>（如图片、视频），或者虽然也是文本但无需字符集转换（追求极致写入性能），选择 <strong>BLOB</strong>。

2. <strong>访问频率判定</strong>：
   - LOB 字段通常访问频率较低。如果某个字段在绝大多数查询中都不被使用，或者只在详情页单独加载，<strong>不要</strong>把它放在主表中。

3. <strong>OLTP 事务判定</strong>：
   - LOB 字段不适合在有大批量删除、更新操作的 OLTP 表上使用。因为这会占用大量数据块，严重影响业务响应时间和数据库性能。

### 反例对照表

以下表格列出了常见的错误选型及其后果，帮助你在设计阶段避开陷阱。

| 错误场景 | 错误选型 | 后果与风险 | 正确实践 |
| :--- | :--- | :--- | :--- |
| <strong>存储图片/文件</strong> | 使用 CLOB 存储二进制图片 | 数据库需进行字符集转换，浪费 CPU，且易产生编码乱码问题 | 使用 <strong>BLOB</strong> 或 <strong>BYTEA</strong> |
| <strong>存储长文章/富文本</strong> | 使用 VARCHAR(4000) 截断 | 数据丢失，业务报错 | 使用 <strong>CLOB</strong> |
| <strong>高频更新的日志表</strong> | 将 LOB 字段与主键放在同一表 | 大对象碎片化，导致表空间膨胀，更新操作锁定数据块时间长，影响并发 | LOB 字段<strong>单独存放在另外表中</strong>，通过中间表或外键关联 |
| <strong>对 LOB 字段创建索引</strong> | 对 CLOB/BLOB 直接建索引 | 数据库不支持直接对 LOB 内容建全量索引，可能导致语法错误或性能无提升 | <strong>不建议创建索引</strong>。如需检索，建议在应用层建立元数据索引，或存储路径信息 |

<strong>核心原则</strong>：LOB 字段主要用于存储非结构化数据，优化处理大量的非结构化数据，为存储在数据库内或者数据库外非结构化数据提供统一的访问方式。若需要存储 LOB 类型结构化数据，应与业务数据分开，设计单独表存储；图片、扫描件存储在文件系统、文件服务中，数据库存储路径信息。

## 深入分析：KingbaseES 底层存储与 JDBC 适配

为什么金仓 KES 对 CLOB/BLOB 的处理如此特殊？这与其兼容模式和底层存储机制密切相关。

在 KingbaseES 中，大对象数据用于保存那些无法在通常 SQL 表里面保存的数据，例如声音、图象、大文本等。

### 不同兼容模式的存储差异

金仓 KES 提供多种兼容模式，不同模式下 LOB 的存储方式截然不同，这直接影响了你的建表语句和 Java 代码。

- <strong>Oracle 兼容模式</strong>：
  在 Oracle 兼容模式下，CLOB 和 BLOB 是原生的列类型。
  ```sql
  CREATE TABLE clob_table(col1 Clob, col2 Clob, col3 Clob);
  CREATE TABLE blob_table(col1 Blob, col2 Blob, col3 Blob);
  ```
  此时，数据库直接管理大对象，JDBC 的 `java.sql.Clob` 和 `java.sql.Blob` 接口均完整实现，支持读取和写入。

- <strong>PostgreSQL 兼容模式</strong>：
  在 PG 兼容模式下，大对象统一存储在一张系统表中，用户表中只存储大对象实际存储的地址，类型为 `oid`。
  ```sql
  CREATE TABLE clob_table(col1 oid, col2 oid, col3 oid);
  CREATE TABLE blob_table(col1 oid, col2 oid, col3 oid);
  ```
  这种设计将大对象数据与业务数据分离，减少了主表的 I/O 压力。但需要注意的是，PG 兼容模式下驱动的 Clob 类只实现了部分获取数据的接口，设置数据的接口均未实现。故 Clob 接口只能进行数据的接收，如果要更新大对象数据只能使用 Blob 的接口。

- <strong>MySQL 兼容模式</strong>：
  在 MySQL 兼容模式下，金仓 KES 对 JDBC Blob 标准接口的兼容度非常高，`setBlob`、`getBlob`、`getBinaryStream`、`setBinaryStream`、`getBytes`、`setBytes` 等核心方法行为与 MySQL 完全一致。
  ```sql
  CREATE TABLE clob_table(col1 Clob, col2 Clob, col3 Clob);
  CREATE TABLE blob_table(col1 Blob, col2 Blob, col3 Blob);
  ```
  这种模式下，SpringBoot + Mybatis 项目迁移时，Blob 大字段不需要额外适配工作，原有业务代码可直接复用。对于文件存储、图片、大文本等依赖 Blob 的业务系统，选用金仓 MySQL 兼容版本可以实现无感迁移，大幅降低信创改造的开发量和回归测试成本。

### 性能陷阱：为什么不建议在 OLTP 表中频繁更新 LOB？

当你在一个包含成千上万条记录的表中，频繁执行 `UPDATE` 操作修改 CLOB/BLOB 字段时，数据库引擎需要定位到存储大对象的数据页。由于大对象通常体积庞大（最大可达 1G），修改操作会引发大量的数据块移动和碎片整理。

此外，LOB 字段不建议创建索引。因为索引本身也需要占用空间，而对 LOB 内容进行索引通常意味着要索引其前缀，这依然需要读取大量数据。如果业务需要检索 LOB 内容，建议在应用层建立元数据索引，或者将 LOB 的物理存储路径存入数据库，数据库只存储路径信息。

## 实践应用：SpringBoot 项目中的 CLOB/BLOB 全流程

在实际项目中，如何处理 CLOB 和 BLOB 的 CRUD（增删改查）？以下以金仓 KES V9 的 MySQL 兼容版为例，展示在 SpringBoot + Mybatis 环境下的最佳实践。

### 1. 建表与数据类型映射

在 MySQL 兼容模式下，你可以直接使用标准的 SQL 语句创建包含 CLOB 或 BLOB 字段的表。

```sql
-- 创建包含 Clob 字段的表
CREATE TABLE article_content (
    id BIGINT PRIMARY KEY,
    title VARCHAR(200),
    content Clob
);

-- 创建包含 Blob 字段的表
CREATE TABLE image_store (
    id BIGINT PRIMARY KEY,
    file_name VARCHAR(200),
    file_data Blob
);
```

### 2. Java 代码写入（Set）

使用 JDBC 标准接口进行写入。对于 CLOB，你可以先写入一个空对象，然后通过流写入具体内容；对于 BLOB，可以直接设置字节数组。

```java
// 写入 CLOB 示例
String sql_insert = "INSERT INTO article_content (id, title, content) VALUES (?, ?, EMPTY_CLOB())";
PreparedStatement pstmt = connection.prepareStatement(sql_insert);
pstmt.setLong(1, 1001L);
pstmt.setString(2, "金仓大字段处理实战");
pstmt.executeUpdate();
pstmt.close();

// 获取刚插入的 CLOB 对象并写入内容
Statement stmt = connection.createStatement();
ResultSet rs = stmt.executeQuery("SELECT content FROM article_content WHERE id = 1001 FOR UPDATE");
if (rs.next()) {
    Clob clob = rs.getClob("content");
    Writer writer = clob.setCharacterStream(1);
    writer.write("这是一篇关于金仓数据库大字段处理的长文章...");
    writer.close();
}
rs.close();
stmt.close();
```

### 3. Java 代码读取（Get）与流式处理

对于大对象，推荐使用流式读取，避免一次性将几 MB 甚至几十 MB 的数据加载到内存中，防止 OOM（内存溢出）。

```java
String sql_select = "select * from article_content where id = 1001";
Statement statement = connection.createStatement();
ResultSet resultSet = statement.executeQuery(sql_select);

if (resultSet.next()) {
    Clob clob1 = resultSet.getClob(1);
    // 使用 CharacterStream 读取，适合文本
    Reader reader = clob1.getCharacterStream();
    char[] buffer = new char[1024];
    int len;
    while ((len = reader.read(buffer)) != -1) {
        System.out.print(new String(buffer, 0, len));
    }
    reader.close();
}
```

对于 BLOB，使用 `InputStream` 读取二进制数据：

```java
if (resultSet.next()) {
    Blob blob = resultSet.getBlob("file_data");
    InputStream is = blob.getBinaryStream();
    // 将 InputStream 写入文件或传输
    // ...
    is.close();
}
```

### 4. Spring JDBC 的 LobHandler 配置

如果你使用 Spring JDBC 框架，可以通过配置 `LobHandler` 来统一访问接口，不管底层数据库究竟是以大对象的方式还是以一般数据类型的方式进行操作。

```xml
<bean id="defaultLobHandler"
      class="org.springframework.jdbc.support.lob.DefaultLobHandler" lazy-init="true"/>
```

在 Mybatis 中，金仓对 JDBC Blob 标准接口的兼容度非常高，通常不需要额外配置 TypeHandler，原有业务代码可直接复用。这大大降低了从 MySQL 迁移到金仓的开发量。

### 5. 迁移与兼容性验证

对于从 MySQL 迁移到金仓的项目，最关键的验证点是：

1.  <strong>类型映射</strong>：确认 MySQL 的 `LONGTEXT` 映射为 KES 的 `CLOB`，`LONGBLOB` 映射为 `KES` 的 `BLOB`。
2.  <strong>JDBC 接口</strong>：验证 `setClob`、`getClob`、`setBlob`、`getBlob` 在驱动中是否正常工作。
3.  <strong>字符集</strong>：确保 CLOB 数据的字符集（如 UTF-8）在写入和读取时保持一致，避免乱码。

在 KingbaseES 兼容 SQLServer 版本中提供了用来存储大对象数据的数据类型 BLOB 和 CLOB，用来存储大数据量的二进制数据和字符数据。在兼容 PG 的版本中，大对象统一存储在一张系统表中，用户表中只存储大对象实际存储的地址，类型为 oid。

## 结语

CLOB 与 BLOB 的选型，本质上是<strong>字符数据</strong>与<strong>二进制数据</strong>的区分，以及<strong>访问频率</strong>与<strong>存储结构</strong>的权衡。在金仓 KES 中，通过兼容多种数据库模式，你可以根据源端习惯灵活选择 MySQL 兼容版（简化迁移）或 PG 兼容版（原生 PG 体验）。记住：<strong>LOB 字段不要和主表放在一起</strong>，<strong>不建议创建索引</strong>，<strong>优先使用 BLOB 避免字符集转换开销</strong>。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
