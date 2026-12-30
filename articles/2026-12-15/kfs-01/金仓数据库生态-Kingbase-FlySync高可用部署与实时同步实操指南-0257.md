# 金仓数据库生态｜Kingbase FlySync高可用部署与实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份可落地的操作指南。KFS是一款面向异构数据源的实时数据同步软件，独立于数据库运行、不承载业务数据存储与查询，与KingbaseES（KES）互补。通过本文，您将掌握KFS的高可用（HA）集群部署流程、核心参数配置方法以及同步链路的验证手段，确保数据在源端与目标端之间实现低延迟、高可靠的流转。

## 1. 操作目标

本指南的操作目标是完成KFS的高可用集群部署，并建立稳定的实时同步链路。KFS对标业界主流同步方案，支持同城/异地灾备、数据库平滑迁移/升级及数据集中共享等场景。其核心优势在于[基于增量日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，支持异构数据源之间大规模增量数据的任意方向流转，并具备端到端的事务级数据完整性保障。

<strong>适用环境</strong>：
- <strong>源端/目标端</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>部署架构</strong>：至少2台物理机或虚拟机，配置KFS-HA组件实现集群管理。
- <strong>网络环境</strong>：节点间网络互通，防火墙开放必要的RMI、KUFL及HA通信端口。

## 2. 环境准备

在开始安装前，必须完成系统依赖检查与网络端口规划，这是避免后续部署冲突的关键。

### 2.1 系统依赖与前置检查清单

确保安装用户（通常为`kfs`或`root`）具有相应的读写权限。检查操作系统内核参数，确保支持多线程并行解析与入库所需的资源限制。

<strong>预期结果</strong>：系统资源满足KFS运行要求，安装目录存在且权限正确。

### 2.2 网络端口规划（关键）

KFS涉及多个服务端口，规划不当会导致服务启动失败或HA集群通信中断。请严格遵守以下默认端口规范，避免与现有业务冲突。

- <strong>RMI/JMX端口</strong>：默认 `11000`（示例中可能配置为11003，请以实际配置为准）。
- <strong>KUFL端口</strong>：默认 `3112`（示例中可能配置为4754，请以实际配置为准）。
- <strong>管控平台端口</strong>：默认 `8089`。
- <strong>服务中心端口</strong>：默认 `8090`。
- <strong>比对服务端口</strong>：默认 `8091`。
- <strong>HA通信端口</strong>：示例中使用 `8081`，需确保集群内所有节点及虚拟节点端口一致。

⚠️ <strong>警告</strong>：自定义端口需在配置文件中显式声明。

## 3. 安装部署

KFS的安装采用命令行方式，通过 `fspm` 工具进行包管理与服务初始化。

### 3.1 主节点安装与初始化

1.  <strong>解压安装包</strong>：将KFS安装包解压至目标目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3.  <strong>校验配置</strong>：执行整行校验命令，确保配置语法无误。

```bash
# 执行整行校验，不带任何参数
fspm validate
```

<strong>预期结果</strong>：命令执行后无报错输出，提示配置校验通过。

4.  <strong>安装服务</strong>：执行安装命令，初始化服务结构。

```bash
fspm install
```

<strong>预期结果</strong>：安装目录 `/opt/kfs/install` 下生成相应的服务脚本与目录结构。

5.  <strong>部署License</strong>：复制有效的 `license.dat` 文件到安装目录。

```bash
cp license.dat /opt/kfs/install/
```

### 3.2 KFS-HA高可用集群配置

KFS-HA通过集群管理实现故障自动恢复。配置核心在于 `flysync.ini` 中的HA参数与 `config.properties` 中的节点定义。

<strong>预期结果</strong>：HA集群节点识别正确，主备角色可自动选举。

## 4. 配置步骤

配置是KFS部署的核心，错误的配置会导致同步中断或HA切换失败。

### 4.1 核心配置文件 `flysync.ini` 详解

`flysync.ini` 是KFS的主配置文件，每个服务段必须包含完整的连接与HA参数。以下是一个标准的配置模板，请根据实际IP和端口修改。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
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
# 恢复参数示例值，默认值为30/60s/300s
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

<strong>关键点说明</strong>：
- `repl_ha_local_cluster_*` 用于配置目标端集群成员。
- `repl_ha_master_cluster_*` 用于配置源端集群成员。
- 恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`；手册中的其他数值仅为示例，需标注“示例”。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：仅同步 `flysync` 库下的所有对象，其他库不受影响。

<strong>config.properties 配置</strong>：
在HA包的 `conf` 目录下，`config.properties` 仅包含以下四个键，且 `nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的HA列表一致。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：`nodeId` / `nodeLists` / `groupId` / `dataPath` 只出现在 `config.properties` 中。`flysync.ini` 的HA键是 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`，两边不得互换，也不得将源端和目标端机器混入同一个 `local` 列表。

## 5. 验证测试

部署完成后，必须分两步验证：先验证HA集群状态，再验证数据同步链路。

### 5.1 HA高可用状态验证

启动KFS服务并检查集群状态。

```bash
# 启动服务
replicator start

# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
- 执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 后，应看到 `state: ONLINE`。
- 严禁使用 `running`、`active` 或 `UP` 等非官方状态描述。
- <strong>关键信息</strong>：HA至少需要2台机器加1个可ping通的虚拟节点。虚拟节点的 `nodeId` 端口应写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。若未达到半数节点在线，HA不会进行主备切换。

### 5.2 实时同步链路验证

验证数据是否从源端实时同步至目标端，并检查延迟。

```bash
# 等待同步状态变为ONLINE，最长等待300秒
fsrepctl wait -state ONLINE -limit 300
```

<strong>预期结果</strong>：
- 命令执行后，`appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。
- <strong>关键信息</strong>：KFS的最小数据同步延迟为 <strong>50ms</strong>。在1C2G环境下，增量同步能力约为一天文档给出的吞吐口径，但这并非全量搬迁指标。全量搬迁对外口径为文档给出的全量搬迁口径。

## 6. 常见问题

### Q：KFS高可用部署中，RMI和KUFL端口的默认值是多少？如何避免冲突？
A：RMI端口默认 <strong>11000</strong>，KUFL端口默认 <strong>3112</strong>。避免冲突的方法是：在规划阶段记录所有节点使用的端口，并在 `flysync.ini` 中显式配置非默认端口，确保集群内所有节点配置一致。

### Q：配置 `flysync.ini` 时，如何指定特定表或Schema的同步范围？
A：通过修改 `property=replicator.filter.replicate.do` 参数实现。例如，设置 `property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### Q：如果主节点故障，KFS-HA如何自动切换？切换后数据会丢失吗？
A：KFS-HA通过心跳检测机制监控节点状态。当主节点不可达且未达到半数节点在线时，集群不会切换；一旦满足切换条件，备节点自动提升为主节点。企业版支持 <strong>断点续传</strong> 和 <strong>故障自动恢复</strong>，切换后数据不会丢失，同步进程会从断点继续。

### Q：如何验证KFS的实时同步延迟是否在50ms以内？
A：通过监控 `appliedLatency` 指标。在同步稳定后，该值应保持在毫秒级。若延迟超过50ms，需检查网络带宽、源端归档生成速度及目标端写入性能。

### Q：KFS企业版相比标准版，在HA和断点续传方面有哪些关键增强？
A：企业版支持数据库重启/主备集群切换后的 <strong>断点续传</strong>，支持同步软件故障自动恢复及恢复后的断点续传，并支持多处理器、多线程并行解析/入库、小事务合并入库及资源配额管理，显著提升大规模数据同步效率。

## 7. 最佳实践

### 💡 建议：性能优化与监控

1.  <strong>资源配额管理</strong>：在生产环境中，建议启用资源配额管理，限制KFS进程对源系统CPU的占用率保持在 <strong>5%以内</strong>，避免同步任务影响业务数据库性能。
2.  <strong>多线程并行</strong>：对于大规模数据同步，启用多线程并行解析与入库功能，可显著提升吞吐量。
3.  <strong>监控集成</strong>：虽然KFS未内置第三方监控集成代码，但建议通过监控 `fsrepsvc.log`、`failure_record_file.log` 及 `replicator-user.log` 日志文件，结合 `fsrepctl` 命令输出，构建自定义监控看板。
4.  <strong>版本一致性</strong>：KFS版本序列与数据库产品相互独立。部署时请确保源端与目标端数据库版本符合兼容性列表，具体兼容性建议向厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
