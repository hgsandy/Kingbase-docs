# 金仓数据库生态｜异构数据库实时同步：Kingbase FlySync部署指南

本文旨在指导运维工程师完成<strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的部署与配置。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于异构数据平台间的实时、增量数据同步。本指南以从 Oracle/MySQL 源端同步至 KingbaseES 目标端为例，详细拆解安装链路、核心配置及验证方法。

## 1. 操作目标与适用环境

本操作的目标是搭建一套高可用的异构数据同步链路，实现<strong>[亚秒级实时同步](https://www.kingbase.com.cn/solution/details_556_751.html)</strong>，并具备数据一致性校验、断点续传及可视化监控能力。

<strong>适用环境：</strong>
- <strong>源端</strong>：多种主流关系型数据库及数据源，包括 Oracle、MySQL、MariaDB、SQL Server 等。
- <strong>目标端</strong>：KingbaseES（支持读写分离集群及多种兼容模式）。
- <strong>网络要求</strong>：源端与目标端之间网络互通，需开放 RMI 端口（默认 11000）及 KUFL 端口（默认 3112）。

## 2. 环境准备

在部署 KFS 之前，请确保源数据库已开启必要的日志模式，并准备好 JDK 运行环境。

<strong>前置检查清单：</strong>
1. <strong>源端日志配置</strong>：
   - Oracle：需开启归档模式（ArchiveLog）及补充日志（Supplemental Logging）。
   - MySQL：需开启 Binlog 且格式为 `ROW`。
2. <strong>权限配置</strong>：
   - 源端需创建具有 CDC（变更数据捕获）读取权限的用户。
   - 目标端需创建具有 DDL/DML 执行权限的同步用户。
3. <strong>依赖项</strong>：确保服务器已安装 JDK 8 或更高版本，并下载对应版本的 KFS 安装包。

## 3. 安装部署

KFS 的安装采用命令行工具 `fspm` 进行管理。请按照以下步骤在源端（Master）和目标端（Slave）分别执行。

### 步骤一：Master 节点（源端）安装

1. <strong>解压安装包</strong>：
   将安装包解压至安装目录，例如 `/opt/kfs/install`。

2. <strong>配置 `flysync.ini`</strong>：
   在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 文件。源端需配置为 `master` 角色。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

3. <strong>验证与安装</strong>：
   执行校验命令，确认配置无误后安装并启动服务。

```bash
# 校验配置
fspm validate

# 安装服务
fspm install

# 复制 license.dat 到 install-directory

# 启动 replicator 服务
replicator start
```

<strong>预期结果</strong>：服务启动后，执行 `fsrepctl services` 应看到 `state: ONLINE`。

### 步骤二：Slave 节点（目标端）安装

1. <strong>配置 `flysync.ini`</strong>：
   目标端需配置为 `slave` 角色，指向源端 Master 的地址。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

2. <strong>安装与启动</strong>：
   执行与源端相同的 `fspm validate`、`fspm install` 及 `replicator start` 命令。

<strong>预期结果</strong>：目标端服务状态同样显示为 `state: ONLINE`，且 `appliedLastSeqno` 开始增长。

## 4. 配置步骤

KFS 的核心配置集中在 `flysync.ini` 中，主要涉及同步范围过滤、HA 集群参数及自动恢复策略。

### 关键配置解析

1. <strong>指定同步范围</strong>：
   使用 `property=replicator.filter.replicate.do` 参数控制同步对象。例如 `flysync.*` 表示同步 `flysync` 模式下的所有表。若需精确控制，可指定具体表名或使用正则表达式。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

2. <strong>高可用（HA）配置</strong>：
   KFS 支持基于主备集群的高可用架构。
   - <strong>源端集群</strong>：配置在 `repl_ha_master_cluster_*` 键下。
   - <strong>目标端集群</strong>：配置在 `repl_ha_local_cluster_*` 键下。
   - <strong>虚拟节点</strong>：HA 至少需要 2 台物理机器加 1 个虚拟节点。虚拟节点的端口应设置为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步任务。
   - <strong>一致性要求</strong>：`repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。

3. <strong>自动恢复参数</strong>：
   默认恢复参数为：`repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些参数确保在网络抖动或节点短暂故障时，同步链路能自动重试并恢复。

⚠️ <strong>警告</strong>：修改 `flysync.ini` 或 `config.properties` 后，必须重启 `replicator` 服务才能生效。

## 5. 验证测试

部署完成后，请按以下步骤验证同步链路的正确性。

1. <strong>链路状态验证</strong>：
   在源端和目标端分别执行：
   ```bash
   fsrepctl -service replicator status
   ```
   确认输出中包含 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

2. <strong>数据同步验证</strong>：
   - 在源端数据库中插入测试数据。
   - 在目标端数据库中查询对应表，确认数据已实时到达。
   - 观察 `appliedLatency` 指标，正常情况应保持在毫秒级或秒级低延迟状态。

3. <strong>监控平台验证</strong>：
   登录 KFS 可视化管控平台（默认端口 8089），检查拓扑图中各节点状态是否为“正常”，并确认数据同步速率符合预期。

## 6. 常见问题

### Q：端口冲突如何处理？
A：KFS 默认使用 RMI 端口 11000 和 KUFL 端口 3112。若端口被占用，请在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port`，并在源/目标端配置中修改 `kufl-port`，确保两端端口不冲突且网络可达。

### Q：同步延迟高如何排查？
A：首先检查网络带宽和延迟；其次检查源端数据库日志生成速度是否跟得上业务写入；最后检查目标端数据库写入性能。若 `appliedLatency` 持续升高，可尝试增加并发线程数或优化目标端索引。

### Q：断点续传失效怎么办？
A：KFS 支持断点续传。若重启后同步未自动恢复，请检查 `repl_auto_recovery_max_attempts` 是否设置过小，并确认 `fsrepsvc.log` 中是否有自动重连记录。确保源端日志未被清理，否则可能导致断点续传失败。

### Q：过滤规则不生效？
A：请检查 `property=replicator.filter.replicate.do` 的语法是否正确。确保模式名和表名拼写无误，且目标端已创建对应的表结构。KFS 不自动创建表结构，需提前在目标端建表。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议启用 KFS 的高可用（HA）模式，并配置至少 2 台物理节点加 1 个虚拟节点，以确保单点故障时同步链路不中断。同时，建议配置监控告警，对 `appliedLatency` 和 `appliedLastSeqno` 增长停滞进行实时告警，以便快速响应同步异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
