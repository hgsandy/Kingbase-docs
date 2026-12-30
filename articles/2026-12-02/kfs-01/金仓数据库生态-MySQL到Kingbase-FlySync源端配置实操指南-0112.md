# 金仓数据库生态｜MySQL到Kingbase FlySync源端配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f8824f44-3124-4bf0-8874-a712fd295bfa.webp)

本文档旨在指导运维工程师将 MySQL 数据库配置为电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的源端。KFS 通过伪装成 MySQL 从库（Slave），利用标准的 MySQL 协议连接源端，读取 binlog 日志并进行事件解析，从而实现基于增量日志的实时数据捕获与同步。

**核心操作目标**是完成 KFS 对 MySQL 源端的配置，实现基于 binlog 的实时数据捕获与同步。此方案适用于 MySQL 到 KingbaseES 或其他异构数据库的数据实时同步与迁移场景。前提条件包括 KFS 已安装部署，且 MySQL 源端已开启 binlog 并具备只读账号权限。

## 环境准备与前置检查

在开始配置之前，必须确保源端 MySQL 环境满足以下要求。KFS 对 MySQL 的增量解析是基于 MySQL 主从同步和 binlog 日志机制的，因此源端配置直接影响同步的稳定性。

1.  **开启 Binlog 日志**：确保 MySQL 源端已开启 binlog 日志，格式建议为 ROW 或 MIXED。
2.  **创建专用账号**：创建一个用于 KFS 连接的专用只读账号，需具备 `REPLICATION SLAVE`、`REPLICATION CLIENT` 和 `SELECT` 权限。
3.  **网络连通性**：KFS 服务器需具备稳定的网络连接到 MySQL 源端，确保端口可达。
4.  **获取 Binlog 位置**：在 MySQL 上执行 `SHOW MASTER STATUS;` 或 `SHOW BINARY LOG STATUS;`，记录当前的 File 和 Position。此信息将在后续启动同步时作为 `-from-event` 参数使用。

**验证方法**：使用 KFS 安装用户通过 MySQL 客户端尝试连接源端，确认账号权限及网络连通性正常。

## 安装部署与服务初始化

KFS 的配置修改必须在服务处于 Offline 状态时进行，以避免在线修改导致同步中断或数据不一致。

### 步骤 1：确认 KFS 服务状态

检查 KFS 服务是否正常运行，确保环境就绪。

```bash
# 检查服务状态
fsrepctl status
```

**预期结果**：服务状态显示为 Online 或 Ready，无报错信息。

### 步骤 2：进入 Offline 配置模式

将 replicator 设置为 offline 状态，允许修改连接参数。

```bash
# 启动 replicator 到 offline 状态
replicator start offline
```

**预期结果**：replicator 进入离线配置模式，此时可以安全地修改 `flysync.ini` 中的源端配置。

### 步骤 3：重置旧配置（如有）

如果之前运行过该 service，需重置以避免配置冲突。

```bash
# 重置指定服务的所有配置
fsrepctl -service mysql reset -all -y
```

**预期结果**：配置项被清空，准备重新加载。

## 配置步骤：关键参数详解

KFS 的源端配置集中在 `flysync.ini` 文件中。以下是针对 MySQL 源端的关键参数配置说明。

### 步骤 1：配置数据源类型

指定源端数据库类型为 MySQL。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
datasource-type=mysql
```

### 步骤 2：配置 MySQL 连接与解析参数

此步骤涉及核心连接参数和解析行为控制。

```ini
# 指定 MySQL 客户端配置文件路径，包含 host, port, user, password 等连接元数据
datasource-mysql-conf=/etc/my.cnf

# 源端 MySQL 与 MySQL 数据库节点 serverId 不能重复，必须唯一
property=replicator.extractor.dbms.serverId=1001

# 避免 MySQL 解析字符串出现乱码，建议开启
enable-heterogeneous-master=true

# 中继日志存储路径，值为安装路径/relay
property=replicator.extractor.dbms.binlog_dir=/opt/kfs/install/relay

# 读取超时时间，防止读取超时
property=replicator.extractor.dbms.binlogReadTimeout=120

# binlog 文件名前缀匹配模式
property=replicator.extractor.dbms.binlog_file_pattern=mysql-bin
```

**关键注意事项**：
*   **serverId 唯一性**：`property=replicator.extractor.dbms.serverId` 必须全局唯一，不能与 MySQL 集群中任何节点（包括主库和现有从库）的 `server_id` 重复。
*   **配置文件路径**：`datasource-mysql-conf` 指向 KFS 服务器上的一个有效 MySQL 客户端配置文件（my.cnf/my.conf），该文件需包含正确的 host, port, user, password 等连接信息。

### 步骤 3：配置同步过滤规则

指定需要同步的库表范围，以控制同步流量。

```ini
# 指定同步的范围，例如 flysync.* 表示同步 flysync 库下面的所有表的 DML
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**说明**：`flysync.*` 表示同步 `flysync` 库下的所有表 DML。可根据实际需求调整，如 `flysync.user` 仅同步指定表。

### 步骤 4：保存配置

完成上述参数配置后，保存 `flysync.ini` 文件。

## 验证测试与启动同步

配置完成后，需通过指定 binlog 文件和偏移量启动同步任务，并验证链路通畅性。

### 步骤 1：启动同步任务

启动 replicator 为 online 状态，并指定起始事件。**必须指定 `-from-event` 参数**，否则无法启动。

```bash
# 启动在线同步，指定起始 binlog 文件和偏移量
fsrepctl -service mysql online -from-event mysql-bin.000016:154
```

**预期结果**：服务状态变为 Online，日志显示开始读取指定 binlog 文件。

### 步骤 2：验证同步链路

在 MySQL 源端执行简单的 DML 操作（INSERT/UPDATE/DELETE），检查目标端数据库是否实时出现相同的数据变更。

**验证方法**：
1.  在源端 MySQL 执行 `INSERT INTO flysync.test_table VALUES (1, 'test');`。
2.  检查目标端数据库是否出现相同数据。
3.  观察 KFS 日志中的同步延迟指标。

**预期结果**：目标端数据与源端保持一致，无报错。基于增量日志解析，对线上业务无直接影响。

### 步骤 3：检查性能与延迟

观察 KFS 日志中的同步状态。

**验证方法**：使用 `fsrepctl -service mysql status` 查看状态。

**预期结果**：状态显示为 `state: ONLINE`，`appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围。

## 常见问题

### Q: 启动同步时报错 "serverId conflict"？
**A:** 检查 `property=replicator.extractor.dbms.serverId` 是否与 MySQL 集群中其他节点重复。KFS 伪装成从库，必须拥有唯一的 server_id。

### Q: 同步出现乱码？
**A:** 确保配置了 `enable-heterogeneous-master=true`，并检查 MySQL 与 KFS 目标端的字符集设置是否一致。

### Q: 如何确定 `-from-event` 的值？
**A:** 在 MySQL 上执行 `SHOW MASTER STATUS;` 或 `SHOW BINARY LOG STATUS;` 获取当前的 File 和 Position。若需从特定时间点恢复，需结合 binlog 事件解析工具确定具体位置。

### Q: 存量数据迁移期间，KFS 同步会受影响吗？
**A:** 基于增量日志的同步本身无影响。但若使用主从模式下的从库作为中间库迁移存量数据，需临时暂停 MySQL 主从同步，直到从库数据迁移完成并重新同步，否则可能导致 binlog 位置错乱。

### Q: 配置参数 `datasource-mysql-conf` 指向哪里？
**A:** 指向 KFS 服务器上的一个有效 MySQL 客户端配置文件（my.cnf/my.conf），该文件需包含正确的 host, port, user, password 等连接信息。

## 最佳实践

*   **唯一性原则**：严格管理 `serverId`，避免 IP 或配置复制导致 ID 冲突。
*   **最小权限原则**：KFS 使用的 MySQL 账号仅授予 REPLICATION SLAVE, REPLICATION CLIENT, SELECT 权限，避免使用 root 或高权限账号。
*   **监控 binlog 保留**：确保 MySQL 源端的 binlog 保留时间足够长，避免因 binlog 过期导致 KFS 读取不到历史事件。
*   **测试验证**：在生产环境全量同步前，务必在测试环境进行端到端验证，确认过滤规则和字符集处理符合预期。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
