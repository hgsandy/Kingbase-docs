# 金仓数据库生态｜Kingbase FlySync异构数据源源端配置指南

本文档旨在指导DBA和运维工程师完成异构数据源作为Kingbase FlySync（简称KFS）源端（Master）的配置工作。KFS支持多种主流关系型数据库、开源数据库及云数据库作为同步源。配置过程分为两部分：一是源端数据库自身的日志参数调整，二是KFS软件端的 `flysync.ini` 配置文件修改。本文仅涵盖KFS软件配置及通用数据库参数调整逻辑，具体数据库内部参数（如WAL或Binlog的具体数值）需参考对应数据库官方文档。

## 1. 操作目标

### 1.1 适用场景与环境

本指南适用于需要将多种主流数据库作为源端，通过KFS进行实时数据同步的场景。KFS作为独立于数据库运行的[数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，不承载业务数据存储与查询，通过解析源端数据库日志实现增量同步。

<strong>适用环境要求</strong>：
- 源端数据库已正常部署并运行。
- 部署KFS软件的服务器与源端数据库网络互通。
- 具备源端数据库的管理员权限（用于修改参数）及KFS安装用户权限。

### 1.2 配置范围说明

配置范围包括：
1. <strong>数据库源端参数调整</strong>：开启必要的日志捕获功能（如WAL、Binlog）。
2. <strong>KFS软件配置</strong>：修改 `flysync.ini` 文件，定义源端角色为 `master`，配置通信端口及同步过滤规则。
3. <strong>服务验证</strong>：启动KFS源端服务并验证链路连通性。

<strong>注意</strong>：本文不涉及目标端（Slave）配置及高可用（HA）集群模式的特殊配置，仅针对单机源端场景。

## 2. 环境准备

### 2.1 系统与环境要求

在开始配置前，请确保满足以下基础条件：
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04, Kylin V10等）。
- <strong>用户权限</strong>：使用非root用户安装和运行KFS，该用户需拥有对安装目录的读写权限。
- <strong>网络环境</strong>：KFS服务器与源端数据库服务器之间，需开放RMI端口（默认11000）、KUFL端口（默认3112）及源端数据库业务端口。

### 2.2 前置检查清单

- [ ] 确认源端数据库版本在KFS支持列表中（如MySQL 5.7/8.0, PostgreSQL 10+, KingbaseES V7+等）。
- [ ] 确认KFS安装包已解压至目标服务器。
- [ ] 确认源端数据库存在用于同步的专用账号，并具备读取日志及元数据的权限。

## 3. 数据库源端参数调整

KFS通过捕获源端数据库的日志流来识别数据变更。不同数据库需开启相应的日志模式。由于具体参数值随数据库版本和架构变化，<strong>此处仅提供通用逻辑，具体参数调整请严格参考对应数据库的官方文档</strong>。

### 3.1 PostgreSQL/KingbaseES 源端配置 (WAL)

对于基于WAL（Write-Ahead Logging）的数据库（如PostgreSQL、KingbaseES），需确保日志级别足以支持逻辑解码或物理复制。

<strong>通用调整方向</strong>：
- 修改 `kingbase.conf` 或 `kingbase.conf`。
- 确保 `wal_level` 设置为 `logical` 或 `replica`（具体取决于KFS版本对逻辑解码的支持情况）。
- 确保 `max_wal_senders` 足够容纳KFS连接。
- 确保 `max_replication_slots` 不为0。

<strong>验证方法</strong>：
执行SQL查询当前日志级别：
```sql
SHOW wal_level;
```
预期结果应显示为 `logical` 或 `replica`。

### 3.2 MySQL/MariaDB 源端配置 (Binlog)

对于MySQL和MariaDB，KFS通过解析Binlog获取变更数据。

<strong>通用调整方向</strong>：
- 修改 `my.cnf` 或 `mariadb.cnf`。
- 确保 `log_bin` 设置为 `ON`。
- 确保 `binlog_format` 设置为 `ROW`（KFS通常推荐行模式以保证数据一致性）。
- 确保 `binlog_row_image` 设置为 `FULL`（以捕获所有列数据）。

<strong>验证方法</strong>：
执行SQL查询当前Binlog状态：
```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';
```
预期结果中 `log_bin` 应为 `ON`，`binlog_format` 应为 `ROW`。

### 3.3 关键参数验证方法

在完成数据库参数调整后，<strong>建议重启数据库服务</strong>以使配置生效（部分参数如 `log_bin` 可能需重启）。重启后，再次执行上述验证命令，确保参数持久化且生效。

## 4. KFS 源端软件配置

KFS的配置核心在于 `flysync.ini` 文件。该文件位于KFS安装目录下，定义了同步服务的角色、网络通信参数及同步范围。

### 4.1 flysync.ini 核心参数详解

`flysync.ini` 包含公共配置段 `[defaults]` 和具体服务配置段。源端配置需重点关注以下公共参数：

- `user`：KFS软件安装运行的用户。
- `install-directory`：KFS的安装路径。
- `profile-script`：环境变量脚本路径，用于加载KFS运行环境。
- `rmi-port`：RMI远程访问端口，<strong>默认值为 11000</strong>。
- `kufl-port`：KFS内部通信端口，<strong>默认值为 3112</strong>。

### 4.2 角色与端口配置 (Master/Slave)

在 `flysync.ini` 中，必须明确指定当前服务为源端（Master）。以下是一个典型的源端配置片段示例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=false
# 其他HA相关参数若不使用HA可保持默认或注释

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<请替换为实际密码>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键配置说明</strong>：
- `role=master`：标识该服务为源端。
- `replication-host` 和 `replication-port`：指向实际的源端数据库地址和端口。
- `datasource-type`：指定源端数据库类型，如 `mysql`、`postgresql`、`kingbase` 等。
- `repl_auto_recovery_*`：自动恢复参数，<strong>默认值</strong>为 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些是恢复尝试次数和间隔的默认值，非示例值，无需标注“示例”。

⚠️ <strong>警告</strong>：`replication-password` 必须替换为真实的数据库同步用户密码，切勿保留占位符。

### 4.3 同步范围与过滤规则 (property)

KFS默认解析所有表对象的DML操作。若需限制同步范围，可使用 `property` 参数进行过滤。

- `property=replicator.filter.replicate.do`：用于指定同步的表对象范围。
  - 例如：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。
  - 若需同步特定表，可配置为 `flysync.table_a,flysync.table_b`。
  - 若需排除特定表，可使用 `exclude` 相关属性（具体语法参考KFS版本文档）。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围的控制主要依赖 `flysync.ini` 中的 `property` 参数。

## 5. 服务启动与验证

### 5.1 启动 KFS 源端服务

配置完成后，按以下步骤启动KFS源端服务：

1. <strong>验证配置</strong>：
   在安装用户目录下执行校验命令，确保 `flysync.ini` 语法正确。
   ```bash
   fspm validate
   ```
   预期结果：无错误输出，提示配置校验通过。

2. <strong>安装/更新配置</strong>：
   执行安装命令，将配置写入运行环境。
   ```bash
   fspm install
   ```

3. <strong>复制License</strong>：
   将 `license.dat` 文件复制到KFS安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

4. <strong>启动服务</strong>：
   启动Replicator服务。
   ```bash
   replicator start
   ```

### 5.2 连通性与同步链路验证

服务启动后，需验证其状态及与源端数据库的连通性。

1. <strong>检查服务状态</strong>：
   使用 `fsrepctl` 命令查看服务状态。
   ```bash
   fsrepctl services
   ```
   预期结果：源端服务的 `state` 应显示为 `ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志。

2. <strong>查看日志排查</strong>：
   若状态异常，检查日志文件：
   - `fsrepsvc.log`：服务启动及运行日志。
   - `failure_record_file.log`：失败记录。
   - `replicator-user.log`：同步业务日志。

   使用 `tail` 命令实时观察日志输出：
   ```bash
   tail -f /opt/kfs/install/logs/replicator-user.log
   ```
   预期结果：应看到连接源端数据库成功，并开始捕获日志事件的日志条目。

3. <strong>等待在线状态</strong>：
   若服务刚启动，可等待其完全就绪：
   ```bash
   fsrepctl wait -state ONLINE -limit 60
   ```
   预期结果：60秒内服务状态变为 `ONLINE`。

## 6. 常见问题

### 6.1 无法连接源端数据库

<strong>A：</strong> 检查 `flysync.ini` 中的 `replication-host` 和 `replication-port` 是否正确；确认源端数据库防火墙是否放行了数据库端口；确认同步用户权限是否足够。

### 6.2 同步数据缺失或延迟

<strong>A：</strong> 检查 `property` 过滤规则是否误排了数据表；检查源端数据库日志级别是否支持KFS的解析需求；监控 `appliedLastSeqno` 是否增长，若停滞则检查网络或源端日志是否被清理。

### 6.3 端口冲突处理

<strong>A：</strong> 若 `rmi-port` (11000) 或 `kufl-port` (3112) 被占用，需在 `flysync.ini` 的 `[defaults]` 段中修改为其他空闲端口，并重启服务。

### 6.4 角色配置错误排查

<strong>A：</strong> 确保源端服务的 `role` 参数设置为 `master`。若误设为 `slave`，服务将无法正确解析源端日志。

### 6.5 日志权限不足

<strong>A：</strong> 确保KFS安装用户对 `logs` 目录有写入权限；确保数据库同步用户有读取日志的权限。

## 7. 最佳实践

### 7.1 配置规范建议

<strong>💡 建议</strong>：在修改 `flysync.ini` 前，务必先备份原文件。对于生产环境，建议将 `repl_auto_recovery_max_attempts` 等恢复参数根据业务容忍度进行微调，默认值适用于大多数场景，但高并发场景下可能需要调整 `repl_auto_recovery_delay_interval` 以避免频繁重试。

### 7.2 性能调优提示

<strong>💡 建议</strong>：若源端数据库负载较高，建议将KFS部署在独立的服务器上，避免同步解析日志对源端业务造成额外I/O压力。同时，合理配置 `property` 过滤规则，<strong>只同步必要的数据表</strong>，可显著降低网络带宽消耗和KFS的处理开销。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
