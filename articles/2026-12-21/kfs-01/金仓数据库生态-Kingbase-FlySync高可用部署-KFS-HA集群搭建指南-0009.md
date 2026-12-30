# 金仓数据库生态｜Kingbase FlySync高可用部署：KFS-HA集群搭建指南

本指南面向已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，旨在提供一份<strong>“跟着做就能跑通”</strong>的实操手册。我们将通过标准命令行形态，完成[KFS-HA组件的安装、配置与验证](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，实现集群内节点的主备自动切换，确保数据同步链路的高可靠性。操作环境需满足KFS-HA组件的部署基础要求，<strong>核心目标是在至少2台物理服务器加1个虚拟节点的环境中，建立稳定的主备自动切换能力</strong>。

## 操作目标与环境准备

在开始部署前，请确认已获取包含HA功能的KFS安装包（如 `KingbaseFlySync-V002R002Bxxxx-ha.tar.gz`）。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，因此HA部署仅针对同步链路本身。

<strong>环境前置检查清单：</strong>
1. <strong>节点数量</strong>：HA集群至少需要2台物理机器 + 1个可ping通的虚拟节点（用于仲裁）。
2. <strong>网络互通</strong>：所有节点间需保持网络互通，确保RMI、KUFL及同步端口可达。
3. <strong>系统用户</strong>：使用指定的安装用户执行后续命令，确保 `$HOME` 目录权限正确。
4. <strong>端口规划</strong>：确认管控平台、服务中心及同步链路端口未被占用。默认管控平台端口为8089，服务中心为8090，比对服务为8091。示例配置中使用的8081端口仅为演示值，实际部署请根据环境调整。

## 安装部署：HA安装包安装与节点初始化

请在一台主节点服务器上执行以下安装步骤，随后将安装目录同步至其他节点。

<strong>步骤1：解压安装包</strong>
```bash
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz -C /opt/kfs/
```
*预期结果*：`/opt/kfs/` 目录下生成完整的KFS安装目录结构。

<strong>步骤2：初始化基础配置</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。这是KFS的核心配置文件，所有服务参数均在此定义。

<strong>步骤3：校验配置</strong>
执行 `fspm validate` 命令（整行不带参数），校验 `flysync.ini` 语法。
*预期结果*：无报错输出，提示校验通过。

⚠️ <strong>警告</strong>：<安装包解压目录>/tools` 等路径，KFS使用 `fspm` 工具链管理生命周期。

<strong>步骤4：执行安装</strong>
```bash
fspm install
```
*预期结果*：安装程序将配置环境变量并生成必要的启动脚本。

<strong>步骤5：部署许可证</strong>
将 `license.dat` 复制到安装目录：
```bash
cp license.dat /opt/kfs/install/
```

<strong>步骤6：启动服务</strong>
```bash
replicator start
```
*预期结果*：同步服务启动，需通过后续步骤验证状态。

## 配置步骤：关键参数配置与优先级定义

HA功能的核心在于 `flysync.ini` 和 `config.properties` 的协同配置。请务必区分源端集群（Master Cluster）与目标端集群（Local Cluster）的配置差异。

### 1. 配置 flysync.ini

在 `flysync.ini` 中，需为每个同步链路配置HA相关参数。以下以MySQL源至KingbaseES目标为例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 开启HA集群模式
repl_ha_cluster_mode=true
# 目标端HA集群配置（Local Cluster）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置（Master Cluster）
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 自动恢复参数（示例值，默认值见下文说明）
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

<strong>关键配置说明：</strong>
- <strong>优先级格式</strong>：`IP:PORT::PRIORITY`。数字越大，优先级越高，KFS-HA将自动选择优先级高的节点作为主机。
- <strong>自动恢复参数</strong>：手册中提到的 `repl_auto_recovery_max_attempts=100`、`repl_auto_recovery_delay_interval=10s` 为示例值，<strong>实际默认值建议参考官方文档或按 `30`、`60s`、`300s` 配置</strong>，避免过于激进的恢复导致震荡。
- <strong>集群列表一致性</strong>：`repl_ha_local_cluster_server_lists` 必须列出目标端集群的全部成员；`repl_ha_master_cluster_server_lists` 必须列出源端集群的全部成员。<strong>两者不得混列，成员集合必须完全一致</strong>。

### 2. 配置 config.properties

在HA包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>⚠️ 警告</strong>：
- `nodeId` 中的端口若为虚拟节点，请使用 `-1`（如 `DB_HOST:-1::0`），该节点仅参与仲裁，不承载同步。
- `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 或 `repl_ha_master_cluster_server_lists` <strong>完全一致</strong>，否则HA无法形成法定人数。
- 若未达到半数节点在线，HA不会进行主备切换，请确保集群节点数量满足多数派要求。

## 验证测试：HA链路连通性与故障切换测试

配置完成后，需按顺序验证链路状态与HA切换能力。

<strong>步骤1：验证服务状态</strong>
```bash
fsrepctl services
```
*预期结果*：查看各服务状态，关键指标为 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 或 `failure_record_file.log`。

<strong>步骤2：等待同步就绪</strong>
```bash
fsrepctl wait -state ONLINE -limit 300
```
*预期结果*：命令返回成功，表示同步链路已稳定运行。

<strong>步骤3：模拟主节点故障切换</strong>
1. 停止当前Master节点的同步服务：`fsrepctl -service <服务名> stop`。
2. 观察日志 `fsrepsvc.log`，确认HA组件检测到节点下线。
3. 检查其他节点日志，确认优先级较高的节点是否自动提升为Master。
4. 执行 `fsrepctl services`，确认新Master节点状态为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长。

<strong>步骤4：验证数据一致性</strong>
在目标端执行校验任务，确认主备切换期间数据无丢失、无重复。<strong>注意：KFS支持断点续传与校验修复，切换后应能自动从断点继续同步</strong>。

## 常见问题

### Q：KFS-HA支持的主备节点数量限制是多少？是否支持多活？
A：HA拓扑至少需要2台物理机器加1个虚拟节点。目前主要支持主备自动切换，<strong>多活（Multi-Active）能力需结合具体版本与组件确认</strong>，建议查阅官方最新版本说明。

### Q：配置节点优先级时，端口号是默认8089还是示例中的8081？
A：8081为配置示例值。默认管控平台端口为8089，服务中心为8090。在 `IP:PORT::PRIORITY` 格式中，PORT应填写实际监听的HA通信端口（如示例中的8081），<strong>请确保该端口在防火墙中开放且未被其他服务占用</strong>。

### Q：repl_ha_cluster_mode设置为true后，是否需要重启所有节点？
A：是的。HA模式属于集群级配置，修改 `flysync.ini` 中的 `repl_ha_cluster_mode` 或集群列表后，<strong>需重启所有相关节点</strong>以使新拓扑生效。

### Q：自动恢复次数repl_auto_recovery_max_attempts设置为0会发生什么？
A：设置为0表示禁用自动恢复尝试。当同步链路出现错误时，KFS将不会自动重试恢复，需人工介入排查。建议设置为大于0的值（如30）以应对临时网络抖动。

### Q：如何查看当前集群中哪个节点被判定为Master？
A：通过 `fsrepctl services` 查看各节点状态，或通过日志 `fsrepsvc.log` 搜索 `Master Election` 相关关键字，确认当前选主结果。

## 最佳实践

💡 <strong>建议</strong>：
1. <strong>优先级梯度设计</strong>：在配置 `IP:PORT::PRIORITY` 时，为主节点设置最高优先级（如100），备用节点设置较低优先级（如90），虚拟仲裁节点使用 `-1::0`。这能确保在正常情况下的预期主节点明确。
2. <strong>监控自动恢复次数</strong>：定期检查 `repl_auto_recovery_max_attempts` 的消耗情况。若频繁触发恢复，可能暗示底层网络或源端数据库存在不稳定因素，需深入排查。
3. <strong>定期演练故障切换</strong>：在生产环境变更前，建议在测试环境中模拟主节点宕机，验证HA切换时间（RTO）及数据一致性，确保运维团队熟悉应急流程。
4. <strong>配置一致性校验</strong>：部署后，务必比对所有节点的 `flysync.ini` 和 `config.properties`，确保 `nodeLists` 和 `server_lists` 完全一致，避免因配置漂移导致HA集群分裂。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
