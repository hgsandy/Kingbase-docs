# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署实操与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9bd78b69-1987-4d92-9c07-f6a7d3a83a97.webp)

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供标准化的部署与配置指南。通过本指南，读者将掌握KFS在异构环境下的安装链路、关键参数配置及验证方法，快速建立稳定、低延迟的数据同步链路。

<strong>适用环境</strong>：
- 源端：多种主流关系型数据库、开源数据库、云数据库及消息队列。
- 目标端：金仓数据库 KingbaseES（KES）。
- 架构：单节点或高可用（HA）集群部署。

## 1. 操作目标

本指南的核心目标是完成KFS实例的初始化安装、HA集群配置及同步链路验证。KFS基于Kingbase xlogical日志解析实现CDC（Change Data Capture），具备<strong>断点续传</strong>、数据一致性校验修复及可视化管控能力。

操作完成后，应实现源端数据库变更实时捕获并同步至目标端，同时通过管控平台监控同步延迟与吞吐量。

## 2. 环境准备

在安装前，请确保服务器满足基础网络与权限要求。

1. <strong>网络端口规划</strong>：
   确保防火墙开放以下关键端口，避免通信阻断：
   - <strong>11000/11001</strong>：RMI/JMX管理端口。
   - <strong>3112</strong>：KUFL日志解析端口。
   - <strong>8089/8090/8091</strong>：管控平台、服务中心及比对服务端口（默认值，可按需修改）。

2. <strong>系统用户</strong>：
   创建专用安装用户（如 `kfsadmin`），并配置无密码SSH登录，以便进行集群节点间的免密通信。

3. <strong>源端数据库准备</strong>：
   在源端数据库创建同步专用账号（如 `sync_user`），并授予其读取归档日志及系统视图的权限。

💡 <strong>建议</strong>：在规划端口时，务必避开操作系统已占用端口。若生产环境已有其他服务占用默认端口，请在 `flysync.ini` 中提前自定义，避免安装后冲突。

## 3. 安装部署

本节描述标准命令行安装链路。请严格遵循顺序执行。

<strong>步骤 1：解压安装包</strong>
将KFS安装包解压至目标目录。

<strong>步骤 2：编写配置文件 `flysync.ini`</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini`。
⚠️ <strong>警告</strong>：配置文件中的IP地址、端口及密码必须与实际环境一致，错误配置将导致服务无法启动。

以下以 MySQL 源端、KES 目标端的 HA 架构为例，展示关键配置结构：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 配置示例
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
# 同步范围控制：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值（具体需按实际环境调整）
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

<strong>步骤 3：执行校验与安装</strong>
使用 `fspm` 工具进行配置校验并安装服务。

```bash
# 1. 校验配置语法
fspm validate

# 2. 安装服务（此步骤会更新 profile-script）
fspm install
```

<strong>步骤 4：复制 License 并启动</strong>
将 `license.dat` 复制到安装目录，并启动 replicator 服务。

```bash
# 复制许可证文件
cp license.dat /opt/kfs/install/

# 启动 replicator 服务
replicator start
```

<strong>预期结果</strong>：
服务启动后，通过 `fsrepctl services` 查看服务状态。

<strong>验证方法</strong>：
执行 `fsrepctl services`，应看到所有关键服务状态为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志排查端口占用或配置错误。

## 4. 配置步骤

KFS 的配置核心在于 `flysync.ini` 中的源/目标定义及 HA 集群参数。

<strong>关键配置说明</strong>：

1. <strong>同步范围控制</strong>：
   通过 `property=replicator.filter.replicate.do` 指定同步对象。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

2. <strong>HA 集群配置</strong>：
   - <strong>目标端 Local 集群</strong>：`repl_ha_local_cluster_server_lists` 和 `repl_ha_local_cluster_node_id` 需配置目标端集群成员。
   - <strong>源端 Master 集群</strong>：`repl_ha_master_cluster_server_lists` 需配置源端集群成员。
   - <strong>虚拟节点</strong>：HA 至少需要 2 台物理机器加 1 个虚拟节点。虚拟节点的 nodeId 端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步数据。
   - <strong>一致性要求</strong>：`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中的 HA 列表成员完全一致，不得混列源端和目标端机器。

💡 <strong>建议</strong>：在配置 HA 时，务必确保 `config.properties`（位于 HA 包 conf 目录）中的 `groupId`、`nodeId`、`nodeLists` 与 `flysync.ini` 中的 HA 参数逻辑对应。`config.properties` 仅包含这四个键，切勿混淆。

## 5. 验证测试

部署完成后，需验证同步链路的连通性及数据一致性。

<strong>步骤 1：等待服务上线</strong>
使用官方支持的等待命令，确保服务完全就绪。

```bash
fsrepctl wait -state ONLINE -limit 300
```

<strong>步骤 2：检查同步状态</strong>
查看同步线程状态及延迟指标。

```bash
fsrepctl status
```

<strong>预期结果</strong>：
- 状态显示为 `state: ONLINE`。
- `appliedLastSeqno` 数值持续增长。
- `appliedLatency` 保持在较低水平（企业版支持最小 50ms 延迟）。

<strong>步骤 3：数据一致性校验</strong>
在管控平台或通过命令行工具执行数据比对，确保源端与目标端数据一致。KFS 支持断点续传，若数据库重启或主备切换，同步将从断点继续，无需全量重传。

## 6. 常见问题

### Q：KFS 支持哪些具体的源端和目标端数据库版本？
A：KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端，包括但不限于 Oracle (10g-19c)、MySQL (5.7/8.0)、SQL Server (2008-2019)、KingbaseES (V7-V9)、国产数据库、DB2、Kafka、PostgreSQL、Greenplum 等。具体兼容性建议联系厂商确认。

### Q：KFS 实例的默认 RMI 端口和 Kufl 端口分别是多少？
A：KFS 实例 RMI 端口默认为 <strong>11000</strong>，Kufl 端口默认为 <strong>3112</strong>。管控平台默认端口为 8089，服务中心为 8090，比对服务为 8091。

### Q：如何配置 `property=replicator.filter.replicate.do` 来指定需要同步的表或库？
A：在 `flysync.ini` 的 `[source]` 或 `[slave]` 段中，使用 `property=replicator.filter.replicate.do=库名.表名` 格式。例如 `property=replicator.filter.replicate.do=mydb.*` 表示同步 `mydb` 库下所有表。

### Q：当数据库发生主备切换或重启时，KFS 是否支持断点续传？
A：是的。KFS 基于日志解析，具备断点续传能力。在数据库重启或主备切换后，KFS 会自动从断点位置继续同步，确保数据不丢失。

### Q：如何通过管控平台查看实时同步速度和延迟情况？
A：登录 KFS 可视化管控平台，在监控大屏中可查看历史/今日/昨日累计同步量、日环比、系统运行天数、最大延迟时间及数据量、实时同步速度（条数/分钟）、同步成功率、物理拓扑及故障信息等。

## 7. 最佳实践

1. <strong>性能基准参考</strong>：
   KFS 企业版支持最小数据同步延迟 50ms，极限同步性能为单个数据源日增归档量 ≤5TB。请注意，<strong>1C2G 环境下一天 文档给出的吞吐口径 的描述仅指增量同步能力，而非全量搬迁指标</strong>。全量搬迁性能需根据实际硬件评估。

2. <strong>日志监控</strong>：
   定期巡检 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。避免使用不存在的 `flysync.log` 作为监控依据。

3. <strong>HA 节点管理</strong>：
   HA 集群中，若未达到半数节点在线，系统将不会进行选主切换。在编写切换脚本或执行维护前，务必核对节点数量与在线状态，避免脑裂或数据不一致。

4. <strong>恢复参数调优</strong>：
   `repl_auto_recovery_max_attempts`、`repl_auto_recovery_delay_interval` 和 `repl_auto_recovery_reset_interval` 的默认值分别为 30、60s 和 300s。手册中的其他数值（如 100/10s/300s）仅为示例，请根据实际网络抖动情况调整。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
