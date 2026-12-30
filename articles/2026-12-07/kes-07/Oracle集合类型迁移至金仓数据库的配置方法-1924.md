# Oracle集合类型迁移至金仓数据库的配置方法

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c472d995-50f4-4933-879d-624d6e319ade.webp)


在 Oracle 数据库开发中，你是否遇到过这样的场景：一段在源端运行完美的代码，一旦迁移到新的数据库环境，就在处理数组或嵌套表时突然报错？

你或许曾试图通过简单的“查找替换”来解决，却发现 Oracle 特有的集合类型（如 `TABLE OF`、`VARRAY`）在新环境中变得难以捉摸。对于习惯了 Oracle 原生集合操作的开发者来说，迁移到金仓数据库（KingbaseES）时，这种“水土不服”往往源于对底层兼容机制的不了解。

本文将深入解析在 KingbaseES 中配置和迁移 Oracle 集合类型的具体方法，帮助你在异构迁移中避开陷阱。

## 迁移准备：理解 Oracle 集合类型的本质

在开始配置之前，我们需要先厘一个概念：什么是 Oracle 集合类型？

在 Oracle 中，集合类型主要分为三种：
1.  <strong>嵌套表（Nested Table）</strong>：无序的元素集合。
2.  <strong>可变数组（VARRAY）</strong>：有序且长度有限的元素集合。
3.  <strong>关联数组（Associative Array）</strong>：键值对集合，通常仅存在于 PL/SQL 会话中。

这些类型在 Oracle 的 PL/SQL 引擎中运行非常高效，但它们并非标准的 SQL 数据类型。当我们将业务从 Oracle 迁移至金仓数据库时，核心挑战在于<strong>如何保持这些非标准类型在 KingbaseES 中的兼容性</strong>。

金仓数据库提供了 Oracle 兼容模式。在特定版本中，通过开启兼容参数，可以一定程度上降低迁移成本。

## 核心配置：Oracle 兼容开关详解

要让 Oracle 的集合类型在金仓数据库中正常工作，仅仅导入代码是不够的。你需要在目标数据库 KingbaseES 中进行关键的参数配置。

### 1. 字符集与长度语义配置

Oracle 中的 `CHAR` 类型默认行为可能与 KingbaseES 不同。如果配置不当，迁移后的数据可能会出现多余空格或长度截断。

在 KingbaseES 中，你需要配置会话级的兼容参数，以匹配源库的长度语义。

```sql
-- 在 KingbaseES 会话中设置
SET nls_length_semantics = 'CHAR';
```

<strong>为什么这很重要？</strong>
在 Oracle 中，如果数据库参数 `NLS_LENGTH_SEMANTICS` 设置为 `BYTE`，那么 `CHAR(10)` 表示 10 个字节。而在 KingbaseES 的 Oracle 兼容模式下，通常默认或推荐设置为 `CHAR`，即 10 个字符。

如果源端 Oracle 使用 `CHAR` 语义，而目标端 KingbaseES 使用 `BYTE` 语义，迁移后的数据在比较和存储时会出现偏差。特别是在处理包含多字节字符（如中文）的集合元素时，这种偏差会导致业务逻辑错误。

### 2. 标识符最大长度设置

Oracle 的标识符（如表名、列名、变量名）最大长度通常为 30 个字符。但在 KingbaseES 的 Oracle 兼容模式下，标识符的最大长度受长度语义参数影响。

当长度语义设置为 `CHAR` 时，标识符最大长度可能有所扩展。

<strong>技术细节：</strong>
如果你迁移的代码中包含长变量名或集合类型名称，需核对具体版本的标识符长度限制，确保它们在允许范围内。如果超出，KingbaseES 可能会报错。

### 3. OID 伪列开关

Oracle 集合类型在某些内部操作中可能依赖 OID（Object Identifier）。KingbaseES 支持 OID 伪列，但默认行为可能与 Oracle 不同。

```sql
-- 开启 OID 伪列支持
SET default_with_oids = true;
```

你可以将 OID 想象为数据库对象的“身份证号”。在 Oracle 中，某些集合操作隐含地依赖这个 ID 进行追踪。开启 `default_with_oids` 后，KingbaseES 会像 Oracle 一样，为表隐式添加 OID 列，从而兼容依赖该列的迁移代码。

## 深入分析：金仓如何实现 Oracle 集合兼容

金仓数据库的 Oracle 兼容能力并非简单的“语法翻译”，而是深入到了内核层面。

### 1. 兼容模式架构

KingbaseES 提供了两种主要兼容模式：PG 模式和 Oracle 模式。对于涉及集合类型的迁移，<strong>Oracle 模式</strong>是首选。

在 Oracle 模式下，KingbaseES 的内核引擎会拦截 PL/SQL 代码的执行请求，并将其转换为内部可执行的格式。这个过程包括：
- <strong>语法解析</strong>：识别 `TABLE OF`、`VARRAY` 等关键字。
- <strong>语义检查</strong>：验证集合类型的定义是否符合规范。
- <strong>执行计划生成</strong>：生成兼容 Oracle 执行逻辑的计划。

### 2. 存储过程与函数迁移

Oracle 的集合类型通常用于存储过程和函数中。KingbaseES 的 PL/SQL 兼容引擎能够解析这些过程。

<strong>关键事实：</strong>
KingbaseES 支持 Oracle 存储过程、函数、触发器的迁移。对于集合类型，迁移工具会尝试将其转换为 KingbaseES 兼容的内部类型，具体迁移效果需评估兼容性。

### 3. 数据类型映射

在迁移过程中，Oracle 的集合类型会被映射为 KingbaseES 中的相应类型。

| Oracle 类型 | KingbaseES 映射 | 说明 |
| :--- | :--- | :--- |
| `TABLE OF VARCHAR2` | `VARCHAR2[]` 或兼容类型 | 数组类型 |
| `VARRAY` | `VARRAY` 兼容类型 | 可变数组 |
| `RAW` | `BYTEA` | 二进制数据 |

<strong>注意：</strong>
对于 `RAW` 类型，KingbaseES 中需转换为 `BYTEA`。具体映射规则建议参考官方文档。

## 实践应用：使用 KDTS 进行迁移

在实际项目中，推荐使用 <strong>KingbaseES 数据迁移工具 KDTS</strong> 来完成 Oracle 到 KingbaseES 的迁移。

### 1. 迁移工具选择

KDTS 支持主流 Oracle 版本到 KingbaseES 的数据迁移。它提供 WEB 和 SHELL 两种形态，适应不同网络环境。

- <strong>离线迁移</strong>：使用 KDTS 完成全量迁移。
- <strong>在线迁移</strong>：先使用 KDTS 迁移历史数据，再使用 KFS（Kingbase FlySync）追平增量数据。

### 2. 迁移步骤

#### 步骤一：配置源端和目标端

在 KDTS 中，配置 Oracle 源端和 KingbaseES 目标端。

```yaml
# 源端配置示例
sources:
- dbType: oracle
  dbVersion: 11g
  url: jdbc:oracle:thin:@ip:port/dbName
  driver-class-name: oracle.jdbc.OracleDriver
  username: SCOTT
  password: REDACTED
  schemas: SCOTT
  table-includes: EMP, DEPT
```

#### 步骤二：迁移数据库对象

使用 KDTS 迁移存储过程、函数和集合类型定义。

<strong>关键点：</strong>
确保在迁移前，目标库 KingbaseES 已开启 Oracle 兼容模式，并配置了上述参数。

#### 步骤三：验证迁移结果

迁移完成后，执行以下验证：

```sql
-- 检查集合类型是否迁移成功
SELECT * FROM USER_TYPES WHERE TYPE_NAME LIKE '%COLLECTION%';

-- 测试存储过程
EXECUTE test_procedure();
```

### 3. 常见问题处理

<strong>问题：迁移后集合类型报错“类型不存在”</strong>

<strong>解决方案：</strong>
1. 检查 KingbaseES 是否开启了 Oracle 兼容模式。
2. 确认 `nls_length_semantics` 参数是否正确设置。
3. 检查存储过程的权限，确保用户有执行权限。

<strong>问题：数据迁移后出现乱码</strong>

<strong>解决方案：</strong>
1. 确认源端和目标端的字符集一致（如 AL32UTF8）。
2. 在 KingbaseES 中设置 `client_encoding` 为 `UTF8`。

## 结语

Oracle 集合类型迁移至金仓数据库，核心在于<strong>开启 Oracle 兼容模式</strong>并<strong>正确配置会话参数</strong>。通过 KDTS 工具和金仓的深度兼容引擎，你可以平滑完成迁移，保持业务连续性。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
