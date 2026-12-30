# 金仓数据库与 SQL 数据库互通：DBLink 与迁移工具实战

![文章示意图](https://ewidget.top/media/aa90a35932c39ece574922e0.png)

你是否有过这样的经历：业务系统已经跑在 SQL Server 或 MySQL 上，但为了合规或性能升级，你决定引入金仓数据库（KingbaseES）作为新的核心存储。然而，新旧系统之间的数据“断联”成了最大的痛点。

你不想为了打通数据孤岛而重写所有的应用层代码，也不希望为了同步数据而搭建复杂的 ETL 流程。你真正需要的是，在金仓数据库内部，能够像操作本地表一样，直接访问远程 SQL 数据库中的数据。这种“无感互通”的能力，正是解决异构数据源整合的关键。

## 问题引出：数据孤岛与互通难题

在数字化转型的深水区，企业往往面临着“数据烟囱”林立的困境。核心业务系统可能基于成熟的 SQL Server 或 MySQL 构建，积累了海量数据；而新的分析型应用或合规性存储则可能部署在金仓数据库中。

当业务需要查询跨数据库的数据时，传统的做法是在应用层编写复杂的 JDBC/ODBC 连接逻辑，或者开发中间件进行数据搬运。这不仅增加了代码的维护成本，还引入了网络延迟和数据一致性的风险。

你需要的是一种更底层、更高效的互通机制。这种机制应当具备以下特征：
1. <strong>透明性</strong>：对应用层屏蔽底层异构数据库的差异。
2. <strong>实时性</strong>：能够实时访问远程数据，而非依赖离线批处理。
3. <strong>安全性</strong>：在跨网络访问时，确保身份认证和数据传输的安全。

金仓数据库通过提供 <strong>DBLink（数据库链接）</strong> 和 <strong>KDTS（数据迁移服务）</strong> 两大核心能力，分别解决了“在线实时互通”和“离线全量迁移”两类截然不同的技术挑战。

## 概念解释：什么是 DBLink 与 KDTS？

为了让你更直观地理解，我们可以把数据库比作“图书馆”。

<strong>DBLink（数据库链接）</strong> 就像是一张“跨馆借阅卡”。
当你持有这张卡时，你不需要把隔壁图书馆的书搬到自己图书馆，而是可以直接通过这张卡，在本地目录中查询隔壁图书馆的书目，并读取内容。在金仓数据库中，DBLink 允许本地数据库通过建立网络会话，直接访问远程数据库（如 SQL Server、Oracle、MySQL 等）中的表、视图等对象。你只需编写标准的 SQL 语句，金仓会自动处理底层的网络通信和协议转换。

<strong>KDTS（Kingbase Data Transformation Service）</strong> 就像是一个“专业搬家团队”。
当你决定彻底搬入新家（金仓数据库）时，你需要将旧家（SQL Server/MySQL）的所有家具（数据）和装修（结构）完整地搬运过来。KDTS 负责执行对象与数据的搬迁、智能转换、容错重试以及断点续传。它处理的是全量或增量的数据迁移任务，确保数据在新环境中完整、准确地落地。

| 能力维度 | DBLink (金仓数据库内核插件) | KDTS (金仓数据迁移服务) |
| :--- | :--- | :--- |
| <strong>核心场景</strong> | 在线实时跨库查询/交互 | 离线/在线全量数据迁移 |
| <strong>数据状态</strong> | 实时访问，数据留在源端 | 数据搬迁至目标端金仓库 |
| <strong>技术原理</strong> | 建立网络会话，远程 SQL 执行 | 抽取-转换-加载 (ETL) 流程 |
| <strong>典型应用</strong> | 报表关联查询、跨库事务 | 系统升级、数据仓库建设 |

## 深入分析：金仓如何实现与 SQL 数据库的互通？

金仓数据库与 SQL 数据库的互通，并非简单的“连接”，而是基于内核级的协议适配和引擎兼容。我们以金仓数据库在 <strong>SQL Server 兼容模式</strong> 下通过 <strong>DBLink</strong> 实现跨服务器数据互通为例，深入解析其技术原理。

### 1. DBLink 的架构设计与原理

在金仓数据库中，DBLink 是一个数据库链接插件。它允许本地数据库通过建立网络会话访问远程数据库中的表、视图等对象。其核心工作流程如下：

1. <strong>会话建立</strong>：当用户发起远程查询时，金仓数据库实例会在本地创建一个 DBLink 会话。这个会话负责维护与远程 SQL 服务器（如 SQL Server）的网络连接。
2. <strong>协议转换</strong>：金仓数据库内核中内置了针对 SQL Server 的协议适配器。当本地 SQL 语句被解析后，金仓会将相关的查询操作转换为远程 SQL Server 能够理解的 T-SQL 或标准协议请求。
3. <strong>远程执行与结果返回</strong>：远程 SQL Server 执行查询，并将结果集通过网络返回给金仓数据库。金仓数据库接收结果集，并将其映射为本地数据格式，供用户查询。

以模拟北京库（beijing）的 system 用户访问上海库（shanghai）中 system 用户下的数据为例：
- 你在金仓数据库中创建 DBLink，指向上海 SQL Server 的地址。
- 执行 `SELECT * FROM remote_table@dblink_name`。
- 金仓内核自动处理网络握手、身份认证、SQL 转换和结果集回传。

这种机制的优势在于<strong>应用透明</strong>。应用层无需关心数据到底存在哪里，只需使用标准的 SQL 语法即可。这对于需要跨库关联查询的复杂报表系统尤为重要。

### 2. 兼容性引擎与迁移评估

除了在线互通，金仓数据库还通过其强大的兼容性引擎支持离线迁移。

金仓数据库提供迁移评估工具。它可以扫描源 SQL Server 或 MySQL 的数据库对象，分析兼容性，评估改造工作量和成本。

在迁移执行阶段，<strong>KDTS (Kingbase Data Transformation Service)</strong> 介入。它支持异构数据库对象与数据迁移、智能转换、容错重试、断点续传、失败对象二次迁移和迁移报告。

在金仓数据库中，不同用户通过不同的实例与数据库服务器建立连接。不同实例可兼容不同模式的数据库，可通俗理解为一个实例即为一个数据库用户。这种架构设计使得金仓能够灵活适配各种源库环境。

## 实践应用：从连接配置到迁移落地

在实际项目中，如何配置这些互通能力？以下以两个典型场景为例，展示具体的操作步骤和注意事项。

### 场景一：配置 DBLink 实现 SQL Server 到金仓的实时访问

<strong>前提条件</strong>：
- 源端：SQL Server 数据库，已创建用户和表。
- 目标端：金仓数据库（SQL Server 兼容模式），已安装 DBLink 插件。

<strong>操作步骤</strong>：
1. <strong>创建 DBLink</strong>：在金仓数据库中执行 SQL 命令，创建指向 SQL Server 的 DBLink。
   ```sql
   CREATE DATABASE LINK dlink_sqlserver
   CONNECT TO 'sqlserver_user' IDENTIFIED BY 'REDACTED'
   USING 'sql_server_ip:port/database_name';
   ```
2. <strong>测试连接</strong>：执行简单的查询，验证连通性。
   ```sql
   SELECT * FROM remote_table@dlink_sqlserver;
   ```
3. <strong>性能优化</strong>：对于频繁访问的远程表，建议建立本地索引或物化视图，以减少网络往返开销。

<strong>注意事项</strong>：
- 确保金仓数据库与 SQL Server 之间的网络通畅，防火墙允许相应端口（如 1433）通信。
- DBLink 的性能受网络延迟影响较大，建议用于低频、小数据量的跨库查询。

### 场景二：使用 KDTS 进行 MySQL 到金仓的数据迁移

<strong>前提条件</strong>：
- 源端：MySQL 数据库，包含业务数据。
- 目标端：金仓数据库，已创建目标数据库和用户。

<strong>操作步骤</strong>：
1. <strong>新建源和目标端连接</strong>：
   - 在 KDTS 界面中，点击“新建连接”。
   - 输入连接名称，如 `t-mysql` 和 `t-kingbase`。
   - 选择数据库类型和版本。
   - 输入服务器地址、端口、用户名和密码。
   - 点击“测试连接”，确保成功后保存。

2. <strong>创建迁移任务</strong>：
   - 进入“迁移任务管理”，新建任务。
   - 选择数据源（MySQL）和目标端（Kingbase）。
   - 配置迁移对象（表、视图、存储过程等）。

3. <strong>字段类型对齐与转换</strong>：
   - MySQL 里的 `TEXT` / `MEDIUMTEXT` / `LONGTEXT`，迁到金仓统一用 `CLOB`（底层是 TEXT，支持到 1GB）。
   - 建表语句把类型改一下就行，其他约束、索引、默认值逻辑不变。

4. <strong>执行迁移与验证</strong>：
   - 启动任务，监控进度。
   - 迁移完成后，进行数据一致性校验。

<strong>金仓数据库语法差异提示</strong>：
- 在 MySQL 兼容模式下，金仓数据库使用 `ENCODING` 代替 MySQL 的 `CHARACTER SET`。
- 用户创建语法略有不同，金仓使用 `WITH PASSWORD`。
- 权限授予方式不同，金仓使用 `GRANT ALL PRIVILEGES ON DATABASE`。
- 金仓数据库不需要执行 `FLUSH PRIVILEGES` 命令。
- 对于 `collation` 的设置，金仓使用 `LC_COLLATE` 和 `LC_CTYPE` 参数。

## 结语

金仓数据库通过 <strong>DBLink</strong> 和 <strong>KDTS</strong> 两大核心能力，分别解决了异构数据源的实时互通和全量迁移问题。DBLink 让你能够像操作本地数据一样访问远程 SQL 数据库，而 KDTS 则确保了数据迁移的完整性和准确性。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
