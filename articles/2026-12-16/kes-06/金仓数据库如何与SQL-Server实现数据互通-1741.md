# 金仓数据库如何与SQL Server实现数据互通

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在日常的企业信息化建设中，你或许会遇到这样的场景：公司的核心业务系统运行在 SQL Server 上，积累了海量的历史数据；而新的数据分析平台或新一代核心系统，可能部署在电科金仓（原人大金仓）的 KingbaseES 数据库中。当这两个系统需要交换数据时，直接“搬家”往往成本高、风险大。

这时候，你不需要把所有数据一次性搬完，也不需要重写所有应用代码。金仓数据库提供了一套灵活的机制，让你能够像访问本地数据一样，轻松访问远端的 SQL Server 数据。这种能力对于需要逐步迁移系统、或者构建混合架构的企业来说，至关重要。

## 什么是 DBLink 与 SQL Server 兼容模式

要理解金仓如何与 SQL Server 互通，首先要了解“SQL Server 兼容模式”这一概念。

KingbaseES 数据库在底层兼容 PostgreSQL 生态与语法的基础上，针对企业用户常用的数据库类型，提供了专门的兼容模式。<strong>SQL Server 兼容模式</strong>就是其中之一。开启该模式后，金仓数据库在语法解析、函数支持等方面，会向 SQL Server 的标准靠拢，从而降低应用迁移或数据交互时的适配成本。

在这个模式下，金仓提供了一个名为 <strong>DBLink</strong> 的功能插件。你可以把它想象成一座“数字桥梁”。通过这座桥梁，你的本地金仓数据库可以建立一条网络会话，直接访问远程 SQL Server 服务器上的表、视图等数据对象。

这种互通方式的核心价值在于：<strong>无需将数据物理复制到金仓，也能在本地直接查询远程 SQL Server 中的数据</strong>。这对于实时性要求高、且不希望数据存在多份冗余副本的场景非常有用。

## 实现互通的关键机制

金仓数据库实现与 SQL Server 的数据互通，主要依赖于外部数据包装器（Foreign Data Wrapper, FDW）技术。这是一种标准化的 SQL 接口（SQL/MED），允许数据库管理系统访问存储在外部数据库中的数据。

在 SQL Server 兼容模式下，金仓通过配置外部服务器和用户映射，将远端的 SQL Server 实例“挂载”到本地数据库中。当你在金仓中执行查询语句时，数据库引擎会自动通过 FDW 将请求转发给 SQL Server，获取结果后再返回给你。

整个过程对上层应用是透明的。你不需要编写复杂的网络传输代码，也不需要关心底层的数据格式转换，只需使用标准的 SQL 语句即可操作远程数据。

## 配置外部数据包装器实现跨服务器访问

下面我们以一个具体的场景为例，说明如何在 KingbaseES V9 及更高版本中配置外部数据包装器，实现从本地“北京库”访问远程“上海库”的 SQL Server 数据。

<strong>注意</strong>：以下操作基于支持 SQL Server 兼容模式的 KingbaseES 版本。

### 第一步：启用扩展插件

首先，你需要在目标数据库（即金仓库）中启用 `dblink` 扩展。这通常在数据库初始化后，通过执行 SQL 命令完成：

```sql
CREATE EXTENSION dblink;
```

这一步确保了数据库内核中加载了必要的模块，允许建立外部连接。

### 第二步：创建外部服务器定义

接下来，你需要定义一个“外部服务器”，告诉金仓如何连接到远端的 SQL Server。这包括指定主机地址、端口、数据库名称以及认证信息。

在 SQL Server 兼容模式下，你需要使用专门的外部数据包装器（FDW）来封装这些连接信息。具体的 `CREATE SERVER` 语法如下：

```sql
CREATE SERVER remote_sql_server
FOREIGN DATA WRAPPER tds_fdw
OPTIONS (
    host 'DB_HOST',
    port '1433',
    dbname 'RemoteDB'
);
```

*   <strong>host</strong>: 远程 SQL Server 服务器的 IP 地址或域名。
*   <strong>port</strong>: SQL Server 的监听端口，默认为 1433。
*   <strong>dbname</strong>: 远程 SQL Server 中的目标数据库名称。

*注：具体的选项名称可能因金仓数据库的具体版本和外部数据包装器的实现细节而略有不同，建议参考对应版本的官方运维文档。*

### 第三步：创建用户映射

为了确保安全性，你需要将本地金仓的用户映射到远程 SQL Server 的用户。这样，当本地用户发起查询时，金仓会使用映射的远程凭据进行连接。

```sql
CREATE USER MAPPING FOR CURRENT_USER
SERVER remote_sql_server
OPTIONS (
    username 'your_username',
    password 'REDACTED'
);
```

这里 `CURRENT_USER` 代表当前登录金仓数据库的用户。你也可以指定具体的本地用户名。

*安全提示：生产环境中请务必使用强密码，并确保连接传输过程采用加密机制，以保障认证凭据安全。*

### 第四步：执行跨库查询

配置完成后，你就可以像查询本地表一样，查询远程 SQL Server 中的数据了。

例如，假设远程 SQL Server 的 `shanghai` 数据库 `system` 用户下有一张名为 `employee` 的表，你可以这样访问：

```sql
SELECT * FROM dblink(
    'remote_sql_server',
    'SELECT * FROM system.employee WHERE id > 10'
) AS t(id int, name varchar(50), salary numeric(10,2));
```

*提示：不同版本的 `dblink` 使用方式可能略有差异，有的版本支持通过 `CREATE FOREIGN TABLE` 将远程表映射为本地外部表，从而简化查询。*

## 实际应用中的注意事项

虽然外部数据包装器提供了便捷的数据互通能力，但在实际生产环境中，你需要注意以下几点：

1.  <strong>网络延迟与性能</strong>：远程查询本质上是跨网络访问。如果远程 SQL Server 与金仓数据库之间网络延迟较高，或者查询涉及大量数据全表扫描，性能可能会受到影响。<strong>建议</strong>：对于大数据量的复杂查询，优先考虑将数据同步到金仓本地（使用 Kingbase FlySync 等工具），再进行本地分析；外部数据包装器更适合小数据量的实时关联查询或报表生成。

2.  <strong>数据一致性</strong>：通过远程查询获取的数据是远程 SQL Server 的实时快照。如果远程数据在查询过程中发生变化，可能会影响结果的一致性。<strong>建议</strong>：对于强一致性要求的场景，需要评估远程数据库的事务隔离级别和网络稳定性。

3.  <strong>安全性</strong>：确保连接字符串中的密码安全存储，并限制金仓数据库对远程访问功能的访问权限。只有授权的用户才能建立外部连接，防止未授权访问。

4.  <strong>兼容性测试</strong>：SQL Server 的某些特定函数或语法可能在金仓的兼容模式下不完全支持。<strong>建议</strong>：在正式迁移或集成前，务必在测试环境中进行充分的兼容性测试，确保所有涉及的 SQL 语句都能正确执行。

5.  <strong>版本差异</strong>：金仓数据库不同版本在 SQL Server 兼容模式的实现上可能存在差异。<strong>建议</strong>：具体功能支持情况，请以对应版本的官方发布说明为准。

## 总结

金仓数据库通过 SQL Server 兼容模式和外部数据包装器功能，为企业提供了一种轻量级、灵活的数据互通方案。它允许你在不迁移数据的前提下，直接访问远端 SQL Server 的数据，极大地简化了异构数据库之间的集成工作。

对于正在考虑从 SQL Server 迁移至金仓，或者需要构建混合数据库架构的企业来说，理解并善用外部数据连接，是迈向数据融合与业务连续性的关键一步。当然，对于大规模数据交换和实时性要求极高的场景，结合 Kingbase FlySync 等同步工具进行数据搬迁，往往是更优的选择。

具体实现细节和配置参数，建议参考电科金仓官方提供的运维与故障诊断文档，确保配置的正确性和系统的稳定性。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
