# 金仓数据库生态｜Kingbase FlySync部署与性能调优实操指南

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备、标准部署到性能调优的完整实操指南。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，旨在解决异构数据源间的实时同步、增量同步及数据一致性校验问题。通过合理的端口规划、参数调优及验证步骤，确保同步链路的高可用性与低延迟。

## 1. 操作目标与适用环境

### 1.1 本文目标
本指南旨在帮助运维人员快速完成KFS的基础部署，掌握核心配置文件（`flysync.ini`）的关键参数设置，并通过调整批量大小、缓冲区等参数优化同步吞吐量。同时，提供标准化的验证流程，确保数据在异构源端与目标端之间实现<strong>亚秒级同步</strong>与事务级一致性。

### 1.2 适用版本与操作系统要求
KFS支持多种主流操作系统与CPU架构，具备广泛的兼容性。适用环境包括但不限于：
- <strong>操作系统</strong>：CentOS (6.X/7.X/8.X)、Redhat (6.X/7.X/9.X)、Kylin (4.0/6.0)、UOS (22)、统信UOS欧拉版、凝思、麒麟 (V10/V11) 等。
- <strong>CPU架构</strong>：X86_64、飞腾 (Phytium-FT1500A)、龙芯 (Loongson-3系列)、鲲鹏 (920)、申威等。
- <strong>数据库源端/目标端</strong>：支持多种主流数据库及数据源，包括关系型数据库（如Oracle、MySQL、MariaDB、SQL Server、KingbaseES、国产数据库、DB2、PostgreSQL等）、NoSQL（如MongoDB）、大数据组件（如StarRocks、Kafka）等。

## 2. 环境准备与前置检查

### 2.1 系统依赖与兼容性清单
在部署前，需确认源端与目标端数据库版本及网络连通性。KFS支持多种同步拓扑结构，包括1对1、1对N、N对1、双向及级联等，可根据业务需求灵活组合。

### 2.2 网络与端口规划
KFS运行依赖多个核心端口，规划时需避免与现有服务冲突。关键端口默认值如下：
- <strong>RMI端口</strong>：默认 `11000`，用于服务间通信。
- <strong>KUFL端口</strong>：默认 `3112`，用于日志捕获与传输。
- <strong>管控平台</strong>：默认 `8089`。
- <strong>服务中心</strong>：默认 `8090`。
- <strong>比对服务</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：请勿将 `8088` 误写为默认管控端口。若生产环境端口被占用，需在配置文件中自定义端口，并确保防火墙放行。

### 2.3 数据库源端/目标端前置配置
- <strong>源端</strong>：需开启归档日志，并创建具备读取权限的同步用户（如 `sync_user`）。
- <strong>目标端</strong>：需创建对应的目标库及表结构，确保目标用户具备DML写入权限。

## 3. 安装部署实操

### 3.1 解压与目录结构初始化
1. 将安装包上传至服务器指定目录。
2. 解压安装包，建议安装路径为 `/opt/kfs/install`。
3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

### 3.2 关键配置文件参数设置
编辑 `flysync.ini`，配置源端（Master）与目标端（Slave）信息。以下为基础配置模板，需根据实际网络环境修改IP与端口。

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

### 3.3 服务启动与状态检查
1. 执行 `fspm validate` 校验配置文件合法性（不带参数）。
2. 执行 `fspm install` 安装服务。
3. 将 `license.dat` 复制到 `install-directory`。
4. 启动服务：`replicator start`。
5. 验证状态：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出包含 `state: ONLINE`。

## 4. 配置步骤与性能参数调优

### 4.1 同步拓扑与范围配置
通过 `property=replicator.filter.replicate.do` 控制同步对象范围。例如，`flysync.*` 表示同步 `flysync` 库下的所有表DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.2 核心性能参数调优指南
为实现<strong>亚秒级同步</strong>及高吞吐量，需关注以下参数：
- <strong>`property=replicator.applier.dbms.maxRowBatchSize`</strong>：控制单次提交行数，示例值为 `5000`。增大此值可提升吞吐量，但需评估内存压力。
- <strong>`property=replicator.global.buffer.size`</strong>：全局缓冲区大小，示例值为 `1`。适当增加缓冲区可减少IO等待。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 默认 `30`，`repl_auto_recovery_delay_interval` 默认 `60s`，`repl_auto_recovery_reset_interval` 默认 `300s`。这些参数确保在网络抖动或短暂故障时自动恢复，保障<strong>端到端的事务级完整性</strong>。

💡 <strong>建议</strong>：具体最佳值需根据服务器内存和数据写入速度进行压测确定。对于1C2G环境，增量同步能力约为文档给出的吞吐口径/天，全量搬迁对外口径为文档给出的全量搬迁口径，请勿线性外推性能。

### 4.3 一致性校验与断点续传配置
KFS支持断点续传，重启后能从断点继续同步。同时，提供可视化监控看板，支持同步结果自动校验。若发现数据差异，可利用内置工具进行修复，确保<strong>数据一致性</strong>。

## 5. 验证测试

### 5.1 基础连通性验证
在源端执行简单的DML操作（INSERT/UPDATE/DELETE），观察目标端数据是否实时变更。检查日志文件 `fsrepsvc.log` 和 `replicator-user.log` 是否有报错。

### 5.2 同步链路状态监控
通过 `fsrepctl services` 查看各节点状态，确保所有节点 `state: ONLINE`。监控看板应显示 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在低位。

### 5.3 数据一致性比对验证
使用比对服务（默认端口8091）对源端与目标端数据进行校验。KFS支持事务级完整性和一致性保护，校验结果应显示无差异或差异已修复。

## 6. 常见问题 (FAQ)

### Q：KFS 默认 RMI 和 KUFL 端口是多少？如何避免冲突？
A：RMI 端口默认为 11000，KUFL 端口默认为 3112。建议在 `conf` 目录下修改对应配置文件中的 `rmi-port` 和 `kufl-port` 为未被占用的端口（如示例中的 11003 和 4754），并确保防火墙放行。

### Q：如何调整 KFS 以优化大数据量同步的吞吐量？
A：可调整 `replicator.applier.dbms.maxRowBatchSize` 参数（示例值为 5000）以控制单次提交行数；同时适当调整 `replicator.global.buffer.size`。需注意，具体最佳值需根据服务器内存和数据写入速度进行压测确定。

### Q：KFS 支持哪些异构数据源？源端和目的端可以不同吗？
A：KFS 支持丰富的异构数据源，包括多种主流数据库及数据源。源端和目的端可以是不同的数据库类型（如关系型数据库到NoSQL），也可配置为同构同步。

### Q：同步过程中数据不一致怎么办？
A：KFS 支持数据一致性比对和修复。可通过可视化监控看板查看同步状态和数据差异，并利用内置的一致性校验工具进行自动或手动修复，保证交易完整性。

### Q：如何确认 KFS 安装成功且同步链路正常？
A：启动服务后，检查进程状态；通过监控看板查看各节点连接状态；配置简单的测试表 DML 同步，观察目标端数据是否实时变更，并检查日志中是否有报错或断点续传记录。

## 7. 最佳实践

### 7.1 小批量高频次同步建议
对于高并发场景，建议适当减小 `maxRowBatchSize` 以避免目标端锁竞争，同时保持较高的同步频率，以实现更低的延迟。

### 7.2 监控看板与告警配置
利用KFS提供的可视化监控看板，配置关键指标告警（如同步延迟超过阈值、节点状态变为OFFLINE等），以便及时发现并处理故障。

### 7.3 大规模数据迁移注意事项
在进行大规模数据迁移时，建议先进行小批量测试，评估性能瓶颈。对于复杂拓扑（如级联、双向），需仔细规划网络带宽与服务器资源，确保<strong>高可用与性能调优</strong>能力得到充分发挥。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
