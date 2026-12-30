# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置指南

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的部署指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析源端物理日志实现异构数据源间的实时同步、断点续传及一致性保障。

<strong>操作目标</strong>：完成KFS在源端（Master）与目标端（Slave）的安装、配置及链路验证，确保数据从异构源库（如多种主流关系型数据库、开源数据库等）准确、低延迟地同步至目标库。
<strong>适用环境</strong>：Linux操作系统，已安装金仓数据库KingbaseES（KES V9）或其他异构数据库作为数据源/目标，网络互通。

## 1. 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是建立一条稳定、可监控的异构数据同步链路。KFS支持多种同步拓扑结构（一对一、一对多、多对一、级联等），适用于同城/异地容灾、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设、应用上云迁移、数据库负载均衡等场景。通过本指南，您将掌握如何配置源端捕获日志、目标端应用日志，并利用可视化管控平台进行全生命周期管理。

### 1.2 环境要求与前置检查
在开始部署前，请确保满足以下基础条件：
1. <strong>网络连通性</strong>：源端与目标端服务器之间网络互通，且防火墙已放行KFS所需的通信端口。
2. <strong>用户权限</strong>：建议使用非root用户进行安装，该用户需具备对安装目录的读写权限。
3. <strong>数据库账号</strong>：源端需具备CDC（Change Data Capture）读取权限或特定日志解析权限；目标端需具备DML（INSERT/UPDATE/DELETE）写入权限。
4. <strong>资源预留</strong>：KFS同步进程对源系统的CPU占用率通常控制在5%以内，请确保源端有充足的计算资源。

## 2. 安装部署

### 2.1 软件包准备
从官方渠道获取KFS安装包（通常为tar.gz格式）。确保安装包完整且未被篡改。

### 2.2 服务安装步骤
请严格遵循以下标准命令行形态进行安装。

<strong>步骤1：解压安装包</strong>
将安装包解压至目标目录。

<strong>步骤2：编写配置文件</strong>
在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。此文件是KFS的核心配置，所有服务参数均在此定义。

<strong>步骤3：校验配置</strong>
执行校验命令，确保配置语法正确。
```bash
fspm validate
```
> <strong>预期结果</strong>：命令执行无报错，提示配置校验通过。

<strong>步骤4：执行安装</strong>
根据校验结果执行安装命令。
```bash
fspm install
```
> <strong>预期结果</strong>：安装程序将配置文件写入指定目录，并生成相应的服务脚本。

<strong>步骤5：部署License</strong>
将获取的 `license.dat` 文件复制到安装目录下的指定位置。
```bash
cp license.dat <install-directory>/
```

<strong>步骤6：启动服务</strong>
启动KFS核心服务。
```bash
replicator start
```
> <strong>预期结果</strong>：服务启动成功，后台进程正常运行。

## 3. 配置步骤

KFS的配置核心在于 `flysync.ini` 文件。以下提供源端（Master）和目标端（Slave）的标准配置模板。请根据实际IP和端口修改占位符。

### 3.1 源端（Master）关键配置
源端负责解析数据库日志并抽取变更数据。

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
```
> <strong>注意</strong>：`repl_auto_recovery_max_attempts` 默认值为30，`repl_auto_recovery_delay_interval` 默认60s，`repl_auto_recovery_reset_interval` 默认300s。若需调整，请确保符合业务容忍度。

### 3.2 目标端（Slave）关键配置
目标端负责接收源端发送的日志并应用到本地数据库。

```ini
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

### 3.3 同步规则定义
同步范围由 `property=replicator.filter.replicate.do` 控制。例如 `flysync.*` 表示同步 `flysync` 模式下的所有对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 4. 验证测试

### 4.1 基础服务状态验证
启动服务后，需立即验证服务状态是否为在线。

```bash
fsrepctl services
# 或针对特定服务
fsrepctl -service replicator status
```
> <strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `failure_record_file.log`。

### 4.2 同步链路连通性测试
使用等待命令确认服务是否稳定在线。
```bash
fsrepctl wait -state ONLINE -limit 60
```
> <strong>预期结果</strong>：命令在60秒内返回成功，表示服务已稳定在线。

<strong>监控验证方法</strong>：
登录可视化管控平台，检查以下关键指标：
1. <strong>同步状态</strong>：确保链路状态为正常。
2. <strong>延迟监控</strong>：企业版支持最小数据同步延迟50ms，请监控 `appliedLatency` 指标。
3. <strong>数据量统计</strong>：确认 `appliedLastSeqno` 持续增长，表示数据正在同步。
4. <strong>成功率</strong>：确保同步成功率接近100%。

## 5. 常见问题

### Q: KFS默认的管理端口和通信端口是多少？
A: RMI端口默认为11000，Kufl端口默认3112。管控平台默认端口8089，服务中心默认端口8090，比对服务默认端口8091。请勿将8088误认为默认端口。

### Q: 如何配置源端以捕获特定数据库（如SQL Server）的CDC数据？
A: 需根据源端数据库类型配置 `datasource-type` 及对应的连接参数。对于SQL Server，需确保注册了正确的CDC文件组，并配置相应的连接字符串。具体兼容性建议联系厂商确认。

### Q: 同步过程中出现延迟报警，如何排查是网络问题还是源端日志解析瓶颈？
A: 首先检查网络带宽和延迟。其次，查看源端CPU占用率，KFS同步进程CPU占用率应控制在5%以内。若CPU过高，可能是大事务或长事务导致。KFS支持大事务分片同步和长事务同步，可尝试优化事务大小。

### Q: 如果目标端数据库重启，KFS能否自动恢复同步而无需人工干预？
A: 是的。KFS支持高容错能力，包括断点续传。当目标端数据库重启后，KFS会自动尝试重连并恢复同步。配置中 `repl_auto_recovery_max_attempts=30` 等参数决定了重试机制。

### Q: KFS是否支持将UPDATE/DELETE操作转换为带标记的INSERT操作？
A: 支持。KFS支持数据转换与过滤，可以将UPDATE/DELETE转换为带标记的INSERT，适用于特定的数据仓库或分析场景。

## 6. 最佳实践

### 6.1 性能优化建议
- <strong>资源控制</strong>：确保源端服务器有足够资源，避免同步进程占用过多CPU（建议<5%）。
- <strong>事务管理</strong>：对于大事务，KFS支持分片同步，建议合理设置事务大小，避免单条日志过大。
- <strong>过滤策略</strong>：在源端配置 `svc-extractor-filters` 和 `property=replicator.filter.replicate.do`，仅同步必要的数据对象，减少网络传输和解析开销。

### 6.2 高可用与容错配置
- <strong>HA集群</strong>：KFS支持高可用集群模式。配置 `repl_ha_cluster_mode=true`，并确保至少2台机器加1个虚拟节点。
- <strong>虚拟节点</strong>：虚拟节点的 `nodeId` 端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- <strong>节点在线检查</strong>：未达到半数节点在线时，HA不会选主。在切换步骤前，务必核对节点数量与在线状态。
- <strong>断点续传</strong>：KFS支持断点续传，包括数据库重启、主备切换、软件故障等场景，确保数据不丢失。

> <strong>💡 建议</strong>：在生产环境部署前，务必在测试环境中验证断点续传和HA切换功能，确保故障恢复时间（RTO）符合业务要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
