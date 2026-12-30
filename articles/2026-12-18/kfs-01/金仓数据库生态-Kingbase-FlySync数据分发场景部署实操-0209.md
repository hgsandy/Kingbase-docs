# 金仓数据库生态｜Kingbase FlySync数据分发场景部署实操

本文档旨在指导运维工程师在异构数据源之间部署 <strong>金仓异构数据同步软件 Kingbase FlySync（简称KFS）</strong> 数据分发架构。通过配置一对多（1:N）拓扑结构，实现源端数据向多个目标端（如分析型数据库、消息队列或容灾节点）的实时同步与分发。操作前请确保已理解KFS作为独立数据同步软件与数据库内核的区别，并准备好符合要求的源端与目标端环境。

## 操作目标与环境准备

### 场景定义：数据分发（一对多/多对一）
数据分发是KFS的核心能力之一，适用于同城/异地容灾、数据集中共享与分发、应用上云迁移等场景。在1:N分发场景中，<strong>一个源端数据库</strong>（如MySQL或Oracle）作为数据生产者，KFS通过Extract进程捕获变更日志，并通过Replicator进程将数据并行分发至<strong>多个目标端</strong>（如金仓数据库、Kafka或Greenplum）。这种架构避免了源库直接承受多路连接压力，同时保证了目标端数据的一致性。

### 适用版本与系统要求
KFS支持异构数据源之间的大规模增量数据任意方向流转。
- <strong>源端支持</strong>：多种主流关系型数据库及数据源，包括Oracle、MySQL、SQL Server、金仓数据库、高斯数据库、GreatSQL等。
- <strong>目标端支持</strong>：多种主流关系型数据库及数据源，包括Oracle、MySQL、金仓数据库、国产数据库厂商库、DB2、Kafka、KADB、Greenplum、PostgreSQL、RDS云数据库等。
- <strong>系统要求</strong>：KFS作为独立服务运行，需部署在源和目标数据库所在服务器或独立节点。建议每台节点至少2核CPU、4GB内存，生产环境建议更高配置以应对高吞吐。

### 前置检查清单
在开始部署前，请确认以下事项：
1. 网络连通性：源端与所有目标端之间的端口（如3306, 54321, 8089等）是否互通。
2. 权限准备：源端需开启Binlog/WAL日志，并创建具有`REPLICATION`或`SELECT`权限的同步用户。
3. 资源规划：确认目标端集群节点数量，确保满足HA半数以上节点在线的要求。

## 安装部署

### 源端与目标端组件安装
KFS的安装过程标准化，建议在源端和目标端分别执行以下步骤。

1. <strong>解压安装包</strong>
   将KFS安装包上传至服务器，并解压至指定目录。
   ```bash
   tar -zxvf KingbaseFlySync-Vxxx.tar.gz -C /opt/kfs/
   ```

2. <strong>配置环境变量</strong>
   虽然KFS不强制使用`KFS_HOME`，但建议配置`flysync.ini`中的`install-directory`以便管理。

3. <strong>初始化配置</strong>
   在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。此文件是KFS的核心配置，需根据拓扑结构填写源端和目标端信息。

### 服务初始化与启动
安装完成后，需通过命令行工具进行校验和启动。

1. <strong>校验配置</strong>
   执行 `fspm validate` 命令检查 `flysync.ini` 语法是否正确。
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ```
   <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示。若失败，请根据报错信息修正 `flysync.ini`。

2. <strong>安装服务</strong>
   执行安装命令，将KFS注册为系统服务。
   ```bash
   ./fspm install
   ```

3. <strong>复制License</strong>
   将购买的 `license.dat` 文件复制到安装目录。
   ```bash
   cp /path/to/license.dat /opt/kfs/install/
   ```

4. <strong>启动服务</strong>
   启动Replicator服务。
   ```bash
   ./replicator start
   ```

## 配置步骤

### 源端Extract进程配置（捕获CDC）
在 `flysync.ini` 中配置源端（Master）信息。以下以MySQL为源端为例。

```ini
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

<strong>关键参数解析</strong>：
- `serverId=1001`：<strong>必须唯一</strong>。在数据分发场景中，若源端为MySQL，该ID用于标识源库，避免与目标端或中间节点冲突。
- `enable-heterogeneous-master=true`：针对MySQL源端，开启此参数可避免异构同步时的解析乱码问题。
- `property=replicator.filter.replicate.do`：定义同步范围，支持库表级过滤。

### 目标端Replicator进程配置（分发应用）
在数据分发（1:N）场景中，每个目标端需独立配置一个Replicator实例。以下以金仓数据库为目标端为例。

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

<strong>注意</strong>：
- 若配置多个目标端（如同时同步到Kafka和Greenplum），需分别创建不同的段（如 `[kafka_target]`, `[gp_target]`），并确保每个段的 `kufl-port` 和 `replication-port` 不冲突。
- `serverId` 在目标端通常不需要显式配置为冲突值，但需确保整个拓扑中ID唯一性由源端或KFS内部机制管理。

### 高可用（HA）配置
若目标端需要高可用，需在 `flysync.ini` 和 `config.properties` 中配置HA集群。

1. <strong>flysync.ini HA配置</strong>
   在 `[defaults]` 段添加HA相关参数：
   ```ini
   repl_ha_cluster_mode=true
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100
   ```

2. <strong>config.properties 配置</strong>
   在HA包的 `conf` 目录下创建 `config.properties`：
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```
   <strong>警告</strong>：`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的HA列表一致。HA至少需要2台机器+1个虚拟节点，未达半数节点在线时不会切换主节点。

## 验证测试

### 进程状态检查
启动服务后，需确认服务状态是否为 `ONLINE`。

1. <strong>查看服务状态</strong>
   使用 `fsrepctl` 命令检查。
   ```bash
   ./fsrepctl services
   ```
   <strong>预期结果</strong>：
   ```text
   service_name: replicator
   state: ONLINE
   appliedLastSeqno: 12345
   appliedLatency: 0.5s
   ```
   若状态为 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

2. <strong>等待同步就绪</strong>
   在启动后可使用等待命令确保服务完全就绪。
   ```bash
   ./fsrepctl wait -state ONLINE -limit 60
   ```

### 数据一致性验证
1. <strong>源端写入测试数据</strong>
   在源端MySQL中插入一条测试记录。
   ```sql
   INSERT INTO flysync.test_table (id, name) VALUES (1, 'kfs_test');
   ```

2. <strong>目标端核对</strong>
   在目标端金仓数据库中查询相同表。
   ```sql
   SELECT * FROM flysync.test_table WHERE id=1;
   ```
   <strong>预期结果</strong>：目标端应能立即（亚秒级）看到该条记录。

3. <strong>校验与修复</strong>
   KFS支持数据校验与修复。若发现不一致，可触发校验任务，KFS将自动修复差异数据，保证事务级数据完整性。

## 常见问题

### Q：在数据分发场景中，多个目标端如何配置以避免serverId冲突？
A：`serverId` 主要用于源端标识。在1:N分发中，<strong>源端只需配置一个唯一的serverId</strong>。多个目标端（Slave）不需要配置冲突的serverId，因为它们不产生数据，只消费数据。若目标端也作为其他链路的源端，则需为其配置独立的serverId。

### Q：当源端为MySQL而目标端为金仓数据库时，如何解决潜在的乱码问题？
A：在源端配置中设置 `enable-heterogeneous-master=true`。该参数指示KFS在解析MySQL Binlog时采用兼容模式，避免字符集转换错误导致的乱码。同时，确保目标端金仓数据库的字符集设置为UTF8。

### Q：KFS支持的最大同步延迟是多少？如何监控实时性？
A：KFS支持亚秒级实时同步。具体延迟取决于网络带宽、数据量和系统负载。可通过 `fsrepctl services` 命令中的 `appliedLatency` 字段实时监控延迟。若延迟持续升高，需检查网络或目标端写入性能。

### Q：如果数据分发链路中断，KFS是否支持自动断点续传？
A：支持。KFS具备断点续传能力。当链路恢复后，Replicator进程会自动从上次提交的位点（Checkpoint）继续同步，无需重新全量搬迁。

### Q：如何配置KFS仅同步部分库表，而不是全量数据分发？
A：在源端配置中使用 `property=replicator.filter.replicate.do` 参数。例如，`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。支持通配符和正则表达式进行精细控制。

## 最佳实践

### 网络与带宽规划
数据分发场景下，多个目标端并行消费可能导致源端出口带宽压力增大。
<strong>💡 建议</strong>：在规划时，确保源端到KFS节点、KFS节点到各目标端的网络带宽充足。若目标端较多，建议将KFS部署在靠近源端的独立集群，并通过内部高速网络分发数据，避免直接占用源端业务网络。

### 断点续传与容灾策略
KFS不仅用于实时同步，还具备容灾能力。
<strong>💡 建议</strong>：在生产环境中，务必启用HA配置。对于关键业务数据，建议配置多活或主备容灾拓扑。定期执行数据校验任务，确保分发数据的一致性。若遇到大规模数据搬迁，KFS支持增量同步，可先全量初始化，后续仅同步增量，大幅缩短停机窗口。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
