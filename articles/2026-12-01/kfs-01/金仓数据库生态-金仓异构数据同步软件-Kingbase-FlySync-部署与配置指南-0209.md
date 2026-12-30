# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync 部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0161cd2c-a87e-4a4b-9c3e-2426373784e4.webp)

本文档旨在为数据库管理员和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的标准化部署与配置指南。KFS是一款面向异构数据源的实时数据同步工具，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时、增量数据同步。通过本文档，您可以快速搭建同步链路，掌握关键配置参数，并通过标准化验证步骤确保数据一致性。

## 操作目标与环境准备

在开始部署前，需明确KFS的定位：它独立于数据库运行，不承载业务数据存储与查询，与[金仓数据库（KingbaseES）](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)互补。KFS具备高容错能力，支持断点续传、双向同步及数据校验。

### 系统要求与依赖项检查清单

KFS支持广泛的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。在准备环境时，请确保服务器满足以下基础条件：

1.  **操作系统**：主流Linux发行版（如CentOS 7+、Ubuntu 18.04+等）。
2.  **资源预留**：KFS同步进程对源系统CPU占用率控制在5%以内，但需预留足够的内存用于缓存和解析。
3.  **网络连通性**：确保源端与目标端之间，以及KFS各组件端口间的网络互通。

**关键信息**：KFS企业版具备高性能特性，**最小数据同步延迟为50ms**，单个数据源日增归档量极限性能为**≤5TB**。

## 安装部署步骤

KFS的安装采用命令行形态，通过`fspm`工具进行包管理。请确保以非root用户（如`kfsuser`）执行以下操作。

### 软件包获取与解压

1.  将KFS安装包上传至服务器指定目录。
2.  解压安装包。

```bash
# 示例：解压安装包（具体文件名以实际版本为准）
tar -zxvf kfs-installer.tar.gz
cd kfs-install-dir
```

### 基础环境初始化

解压后，需在安装用户 `$HOME` 目录下创建配置文件 `flysync.ini`。这是KFS的核心配置文件，所有服务参数均在此定义。

**⚠️ 警告**：配置文件路径错误将导致服务无法启动。请确保 `$HOME` 目录权限正确，且用户有读写权限。

## 关键配置指南

配置是KFS部署的核心环节。需严格遵循端口规范与参数格式，避免配置冲突。

### 核心配置文件参数说明

在 `flysync.ini` 中，需配置 `[defaults]` 段以及具体的源端/目标端服务段。以下是关键默认端口与参数：

*   **RMI端口**：默认 **11000**（用于服务间通信）。
*   **KUFL端口**：默认 **3112**（用于日志解析）。
*   **管控平台端口**：默认 **8089**。
*   **服务中心端口**：默认 **8090**。
*   **比对服务端口**：默认 **8091**。

以下是一个典型的 `flysync.ini` 配置模板，包含源端（MySQL Master）与目标端（Kingbase Slave）的基础配置：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA相关配置，若不使用HA可设为false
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
# 恢复参数示例值
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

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

**💡 建议**：`repl_auto_recovery_max_attempts` 等恢复参数默认值为30/60s/300s，示例中的100/10s/300s仅为参考，请根据实际业务容忍度调整。

### 同步范围与过滤策略配置

KFS默认解析所有表对象的DML操作。若需按需定制同步（如指定模式、表、字段），需使用 `property` 参数进行过滤。

*   **同步范围控制**：通过 `property=replicator.filter.replicate.do` 指定。例如，`property=replicator.filter.replicate.do=flysync.*` 表示同步该库下所有表的DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
svc-extractor-filters=replicate

## 验证测试与链路调通

配置完成后，需按顺序执行校验、安装、启动及状态检查。

### 服务状态检查

1.  **校验配置**：执行 `fspm validate`（整行不带参数），校验 `flysync.ini` 语法。
2.  **安装服务**：执行 `fspm install`。
3.  **部署License**：将 `license.dat` 复制到 `install-directory`。
4.  **启动服务**：执行 `replicator start`。

### 同步链路连通性验证

启动后，需验证服务状态是否为 `ONLINE`。

```bash
# 查看服务状态
fsrepctl services
# 或针对特定服务
fsrepctl -service <服务名> status
```

**预期结果**：输出中应显示 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log`、`failure_record_file.log` 或 `replicator-user.log`。

**💡 建议**：可使用 `fsrepctl wait -state ONLINE -limit <秒>` 命令等待服务就绪，避免脚本执行过快导致的状态误判。

## 常见问题与快速排查

### Q：KFS默认支持的异构数据库有哪些具体版本？
A：KFS支持多种主流关系型数据库、开源数据库及云数据库，包括金仓数据库（KingbaseES V7/V8/V9）、Oracle (10g-19c)、MySQL (5.7/8.0)、PostgreSQL (10-13)、国产数据库厂商库(v7/v8)、SQL Server (2008-2019)等。具体兼容性建议联系厂商确认。

### Q：部署KFS时，RMI和KUFL端口的默认值是多少？
A：RMI端口默认 **11000**，KUFL端口默认 **3112**。管控平台、服务中心、比对服务默认端口分别为8089、8090、8091。

### Q：如何配置KFS仅同步特定库或特定表的变更数据？
A：在 `flysync.ini` 的目标端或源端配置段中，使用 `property=replicator.filter.replicate.do` 参数指定正则表达式或模式匹配规则，如 `flysync.*` 匹配所有表，或 `flysync.user_info` 匹配特定表。

### Q：KFS企业版在数据库重启或主备切换后，同步任务能否自动恢复？
A：可以。KFS企业版支持高容错能力，具备断点续传功能。在数据库重启或主备切换后，同步软件故障可自动恢复，并从断点处继续同步，确保数据一致性。

### Q：KFS的同步性能上限是多少，对源数据库CPU资源消耗大吗？
A：KFS企业版单个数据源日增归档量极限性能为 **≤5TB**。同步进程对源系统CPU占用率控制在 **5%以内**，资源消耗较低，适合生产环境使用。

## 最佳实践建议

1.  **HA集群配置**：若启用HA，需至少2台机器加1个可ping通的虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
2.  **节点列表一致性**：`repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致，不得混列源端和目标端机器。
3.  **日志监控**：重点关注 `fsrepsvc.log` 和 `failure_record_file.log`。同步状态仅通过 `state: ONLINE/OFFLINE/ERROR` 判断，配合 `appliedLastSeqno` 增长与 `appliedLatency` 监控延迟。
4.  **性能优化**：利用KFS的多处理器、多线程并行解析/入库能力，以及小事务合并入库特性，提升同步效率。

通过遵循上述步骤与配置规范，您可以快速搭建稳定、高效的异构数据同步链路，实现业务数据的实时一致性与高可用容灾。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
