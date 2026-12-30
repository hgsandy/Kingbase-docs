# 金仓数据库｜KingbaseES cdc 实时备份配置详解

在金仓数据库（KingbaseES）架构中，CDC（Change Data Capture，变更数据捕获）并非传统意义上的“实时备份”工具，而是用于实现数据增量同步、实时数仓构建及异构系统间数据流转的核心机制。实现 KingbaseES 的实时数据同步，核心依赖于其内置的逻辑解码（Logical Decoding）插件 `kingbasecdc` 或兼容的 `wal2json` 插件，结合流式传输协议，将 WAL（Write-Ahead Log）中的变更事件转换为结构化数据流。该方案适用于需要低延迟数据同步的场景，如实时报表、多活架构数据分发及从 Oracle/MySQL 迁移至 KingbaseES 后的双写验证。实施成功的关键在于正确配置 `wal_level` 为 `logical`，合理规划发布（Publication）与订阅（Subscription）关系，并确保网络带宽与磁盘 I/O 能够支撑持续的高频写入压力。

## 核心机制与前置条件配置

要实现 KingbaseES 的 CDC 功能，首先必须理解其底层工作原理。KingbaseES 基于 PostgreSQL 内核开发，其 CDC 能力建立在 WAL 日志之上。当数据库执行 INSERT、UPDATE 或 DELETE 操作时，这些变更首先被记录在 WAL 日志中。逻辑解码插件负责解析这些二进制日志，提取出有意义的 SQL 变更语句或行级变更数据，并将其封装为特定的格式（如 JSON 或 Protobuf）。

在配置之前，需满足以下硬性条件：
1. **版本要求**：确保使用的 KingbaseES 版本支持逻辑解码插件。通常企业版或高级版支持更为完善。
2. **WAL 级别配置**：修改 `postgresql.conf` 文件，将 `wal_level` 参数设置为 `logical`。这是启用逻辑复制的前提。若设置为 `minimal` 或 `replica`，则无法进行逻辑解码。
3. **最大复制槽位**：调整 `max_replication_slots` 参数，确保其值大于等于计划创建的复制槽位数量。每个发布（Publication）通常需要一个对应的复制槽位来保留必要的 WAL 片段，以防订阅端延迟导致 WAL 被提前清理。
4. **最大 WAL 发送器**：根据并发订阅端的数量，适当增加 `max_wal_senders` 的值，以允许足够的后端进程与订阅端建立连接。
5. **权限配置**：用于执行逻辑复制的用户需要具备 `REPLICATION` 权限，且对需要同步的表拥有 `SELECT` 权限。

完成上述配置后，重启 KingbaseES 服务使配置生效。可通过执行 `SELECT pg_is_in_recovery();` 或检查 `pg_replication_slots` 视图来验证环境是否就绪。

## 发布端（Publisher）配置步骤

发布端即数据源端，负责将数据库中的变更数据捕获并发送出去。在 KingbaseES 中，配置过程分为创建发布对象和授权用户两步。

首先，登录到 KingbaseES 数据库，创建逻辑发布（Publication）。发布可以针对全库、特定表或特定 Schema。例如，创建一个名为 `pub_kingbase_sync` 的发布，包含所有表：

```sql
CREATE PUBLICATION pub_kingbase_sync FOR ALL TABLES;
```

若仅需同步特定表，可指定表名：

```sql
CREATE PUBLICATION pub_specific_tables FOR TABLE table_a, table_b;
```

如果需要更精细的控制，例如排除某些列或仅捕获更新操作，可在创建发布时添加参数，但 KingbaseES 的标准逻辑复制通常默认捕获所有 DML 操作。若需捕获 DDL，需确认版本是否支持 `FOR ALL TABLES INCLUDE SCHEMA` 等高级特性，否则 DDL 变更不会通过 CDC 流传输，需另行处理。

接下来，必须为订阅端用户授权访问该发布。假设订阅端用户名为 `sync_user`，执行以下命令：

```sql
GRANT USAGE ON SCHEMA public TO sync_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO sync_user;
-- 若发布包含特定表，需单独授权
GRANT SELECT ON TABLE table_a TO sync_user;
```

此时，发布端配置完毕。可通过查询 `pg_publication` 系统视图确认发布状态：

```sql
SELECT * FROM pg_publication;
```

## 订阅端（Subscriber）配置与连接

订阅端是数据接收方，可以是另一台 KingbaseES 实例，也可以是支持 PostgreSQL 协议的其他数据库或中间件（如 Kafka 连接器、Debezium 等）。在 KingbaseES 内部同步的场景下，配置最为直接。

在订阅端数据库上，创建订阅（Subscription），指向发布端的连接信息。假设发布端 IP 为 `DB_HOST`，端口为 `54321`，发布名称为 `pub_kingbase_sync`，执行以下 SQL：

```sql
CREATE SUBSCRIPTION sub_kingbase_sync
CONNECTION 'host=DB_HOST port=54321 dbname=kingbase user=sync_user password=REDACTED'
PUBLICATION pub_kingbase_sync;
```

创建订阅后，KingbaseES 会自动建立复制槽，并开始从发布端拉取 WAL 日志。初始同步阶段，订阅端会先全量拷贝表结构及现有数据，随后进入增量同步阶段。

若订阅端为异构系统（如 MySQL 或 Kafka），则不能直接使用 `CREATE SUBSCRIPTION` 语法。此时需借助中间件，如 Debezium。在 Debezium 配置中，JDBC URL 指向 KingbaseES，连接器类型设为 `KingbaseES`（或兼容的 PostgreSQL 连接器），并指定 `publication.name` 为 `pub_kingbase_sync`。Debezium 负责解析 CDC 数据流并将其转换为 Kafka 消息。

## 验证、监控与风险提示

配置完成后，必须进行严格的验证以确保数据一致性和同步延迟在可控范围内。

**验证方法：**
1. **检查订阅状态**：在订阅端执行 `SELECT * FROM pg_subscription_rel;` 查看各表的同步状态。`srsubstate` 为 `r` 表示已就绪，`d` 表示数据已加载，`i` 表示正在初始化。所有表应最终稳定在 `r` 状态。
2. **检查复制槽**：在发布端执行 `SELECT * FROM pg_replication_slots;`，确认槽位状态为 `active`，且 `active_pid` 不为空，表明有活跃的订阅端连接。
3. **数据比对**：在发布端执行少量 INSERT/UPDATE 操作，在订阅端查询对应数据，确认延迟时间（可通过 `pg_stat_replication` 中的 `sent_lsn` 和 `write_lsn` 差值估算）在秒级或毫秒级（取决于网络和处理能力）。

**风险提示：**
1. **WAL 积压风险**：若订阅端长时间断开或处理缓慢，发布端的 WAL 文件会不断累积，导致磁盘空间耗尽。需监控 `pg_replication_slots` 中的 `restart_lsn`，确保其未被过度滞后。
2. **性能影响**：逻辑解码和发送 WAL 会增加 CPU 和 I/O 开销。在高并发写入场景下，建议评估对主库性能的影响，必要时将 CDC 部署在只读副本上。
3. **数据类型兼容性**：KingbaseES 的部分特有数据类型（如某些几何类型或自定义类型）可能在异构订阅端无法直接映射，需在中间件层进行转换或忽略。
4. **DDL 不同步**：标准逻辑复制不包含 DDL 变更。若发布端表结构变更，订阅端需手动执行相同 DDL，否则会导致数据不一致。建议通过 CI/CD 流程或脚本自动化管理 DDL 同步。

通过上述配置与监控，金仓数据库（KingbaseES）可实现稳定、高效的实时数据同步，满足企业级实时业务需求。具体性能指标需以实际环境测试为准，建议在非生产环境充分验证后再上线。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
