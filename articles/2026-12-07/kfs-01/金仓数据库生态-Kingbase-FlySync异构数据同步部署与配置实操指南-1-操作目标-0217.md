# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操指南｜1. 操作目标

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/bf194533-cd9a-463f-80dd-c3555ff70093.webp)

本文旨在为DBA和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操部署指南。KFS是一款面向异构数据平台的实时、增量数据同步产品，支持多种拓扑结构、断点续传、数据校验及按需定制同步。通过本文，您将掌握从环境准备、安装部署到链路验证的完整流程，确保在异构环境（如关系型数据库到多种主流数据库）中快速建立稳定的同步链路。

## 1. 操作目标

本指南适用于需要构建<strong>异构数据同步</strong>链路的运维场景。主要目标包括：
1. 完成KFS软件在目标服务器上的安装与基础配置。
2. 配置同步源与目标端，实现特定表或库的<strong>按需定制同步</strong>。
3. 验证同步链路连通性，确保数据能够实时、准确地从源端复制到目标端。

## 2. 环境准备

在开始部署前，必须确认源数据库和目标数据库的版本兼容性，并检查网络与权限。

### 2.1 数据库兼容性检查

KFS支持多种异构数据源，包括多种主流关系型数据库及数据源。请确保您的源库和目标库在以下支持列表中：
- <strong>Oracle</strong>：10g/11g/12c/19c（支持RAC/DataGuard/Active DataGuard/RAC OneNode）。
- <strong>MySQL</strong>：5.5.48/5.7/8.0（支持集群）。
- <strong>MariaDB</strong>：5.x/10系列。
- <strong>SQL Server</strong>：2008/2012/2014/2016/2017/2019/2022（支持集群）。
- <strong>KingbaseES</strong>：V7/V8R2/V8R3/V8R6/V9R1（支持读写分离集群及多种兼容模式）。

### 2.2 前置检查清单

1. <strong>网络连通性</strong>：确保KFS服务节点与源/目标数据库节点之间网络互通。
2. <strong>端口规划</strong>：
   - <strong>KUFL端口</strong>：KFS服务的KUFL端口号，<strong>默认值为3112</strong>，用户可自行定义。
   - <strong>RMI端口</strong>：KFS实例的RMI端口号，需确保未被占用。
   - 请确保防火墙已放行上述端口。
3. <strong>数据库权限</strong>：
   - 源端需开启归档日志（Oracle）或Binlog（MySQL）。
   - 目标端需创建同步用户，并赋予必要的DML权限。
   - 具体数据库配置命令（如开启归档）需参考对应数据库官方文档，此处不赘述。

## 3. 安装部署

### 3.1 安装介质获取与环境解压

1. 获取KFS安装包，上传至目标服务器。
2. 解压安装包到指定目录。

### 3.2 实例初始化与端口配置

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置文件，需包含defaults段及各服务段配置。

<strong>关键配置项说明</strong>：
- `rmi-port`：RMI端口，默认需配置。
- `kufl-port`：KUFL端口，<strong>默认值为3112</strong>。

以下为一个标准的 `flysync.ini` 配置示例（适配KFS标准命令行形态）：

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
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

⚠️ <strong>警告</strong>：请勿随意修改 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 的集群成员集合，两者必须与HA拓扑约束一致，不得混列源端和目标端机器。

### 3.3 服务启动与状态检查

1. 执行校验命令，检查配置文件的合法性：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：无报错信息，提示校验通过。

2. 执行安装命令，生成profile脚本：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装成功，提示已更新 `~/.bash_profile`。

3. 复制 `license.dat` 到安装目录：
   ```bash
   cp license.dat /opt/kfs/install/
   ```

4. 启动同步服务：
   ```bash
   replicator start
   ```

5. 检查服务状态：
   ```bash
   fsrepctl services
   # 或检查特定服务
   fsrepctl -service <服务名> status
   ```
   <strong>验证方法</strong>：执行后应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 同步源与目标定义

在 `flysync.ini` 中，通过 `[mysql_master]` 和 `[kes_slave]` 等段落定义源端和目标端。
- `role`：定义角色，`master` 为源端，`slave` 为目标端。
- `replication-host/port/user/password`：填写目标数据库的连接信息。

### 4.2 同步范围过滤配置

<strong>关键配置</strong>：参数 `property=replicator.filter.replicate.do` 用于指定同步范围。
- <strong>默认行为</strong>：KFS解析DML时默认解析所有表对象DML。
- <strong>按需定制</strong>：若只需同步特定表，需在此参数中显式指定。例如：
  ```ini
  property=replicator.filter.replicate.do=flysync.*
  ```
  上述示例表示同步 `flysync` 库下所有表。若需过滤，可改为 `flysync.table_a,flysync.table_b`。

⚠️ <strong>警告</strong>：生产环境务必配置过滤规则，避免全量同步导致不必要的网络开销和数据冗余。

### 4.3 校验与监控配置

KFS支持可视化监控。部署完成后，可通过监控平台查看同步状态。
- <strong>日志文件</strong>：关注 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`。
- <strong>状态标识</strong>：同步状态使用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 判断。

## 5. 验证测试

### 5.1 组件健康检查

执行 `fsrepctl services`，确认所有服务状态为 `state: ONLINE`。

### 5.2 同步链路连通性测试

1. 在源端数据库插入测试数据。
2. 观察目标端数据库是否出现相同数据。
3. 检查监控平台中的同步延迟指标，确认是否为<strong>亚秒级</strong>同步。

### 5.3 数据同步实效验证

1. 在源端执行多条DML操作（INSERT/UPDATE/DELETE）。
2. 在目标端查询对应表，确认数据一致。
3. 若使用HA模式，可模拟节点故障，验证<strong>断点续传</strong>机制是否生效，确保数据不丢失。

## 6. 常见问题

### Q: KFS默认使用哪些端口？部署时需要注意什么？
A: KFS服务默认使用 `kufl-port` 3112，以及需配置的 `rmi-port`。部署前需确保这些端口在源库和目标库服务器上未被占用，且防火墙已放行。

### Q: 如何配置KFS只同步特定的几张表，而不是全量同步？
A: 修改同步实例配置，使用参数 `property=replicator.filter.replicate.do`。默认情况下KFS解析所有表对象DML，需在此参数中显式指定需要同步的表名或模式，以实现按需定制同步。

### Q: KFS支持哪些异构数据库组合？
A: KFS支持丰富的异构数据源，包括Oracle (10g-19c), MySQL (5.5-8.0), MariaDB, SQL Server (2008-2022) 以及 KingbaseES (V7-V9R1)。具体版本需参照企业版支持列表。

### Q: 同步过程中如果网络中断，数据会丢失吗？
A: 不会。KFS具有高容错机制，支持<strong>断点续传</strong>。当网络恢复或服务重启后，KFS会从断点处继续同步，确保数据不丢失。

### Q: 如何验证KFS部署是否成功且同步链路正常？
A: 1. 检查KFS服务进程是否运行正常；2. 通过可视化监控工具查看组件状态是否为“正常”；3. 在源端插入测试数据，观察目标端是否在亚秒级内出现该数据，并检查监控中的同步延迟指标。

## 7. 最佳实践

### 7.1 生产环境部署建议

- <strong>端口管理</strong>：建议自定义 `rmi-port` 和 `kufl-port`，避免与系统其他服务冲突。
- <strong>配置备份</strong>：定期备份 `flysync.ini` 和 `license.dat`。

### 7.2 性能优化注意事项

- <strong>过滤规则</strong>：尽量使用表级或字段级过滤，减少网络传输量。
- <strong>资源监控</strong>：关注KFS服务的CPU和内存占用，合理配置JVM参数（如有）。

### 7.3 容灾场景下的同步策略

KFS支持单向主备、双中心双活、多中心多活等容灾场景。建议根据业务的RPO/RTO要求选择同步模式：
- <strong>实时容灾</strong>：使用实时复制模式，确保数据零丢失。
- <strong>平滑迁移</strong>：利用双轨并行方案，实现业务无感切换。
- <strong>数据集成</strong>：对于湖仓汇聚场景，利用其实时分发能力，实现数据实时同步。

通过遵循以上步骤，您可以快速搭建稳定、高效的异构数据同步链路，满足企业级数据集成与容灾需求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
