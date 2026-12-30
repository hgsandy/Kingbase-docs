# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

![文章示意图](https://ewidget.top/media/cc0d7e2ebe60b391e399a5cc.png)

本文面向已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为同城/异地容灾、数据集中共享与分发、应用上云迁移等场景设计。本指南提供基于官方标准环境的部署实操步骤，涵盖从环境准备、安装部署、关键配置（含HA端口8081默认值、同步范围过滤）到链路验证的全流程。通过可视化管控平台进行监控，确保数据同步的稳定性与一致性。

## 操作目标与适用范围

KFS支持多种同步拓扑结构，包括一对一、一对多、多对一及级联结构，能够满足复杂的[异构数据集成需求](https://www.kingbase.com.cn/solution/details_556_751.html)。其核心能力包括实时同步、增量同步、断点续传、数据一致性校验与修复，并提供统一的可视化管控平台。本文档旨在帮助运维人员快速搭建从源端到目标端的数据同步链路，确保数据在异构数据库之间的准确、高效流转。

## 环境准备

在开始部署前，必须确认操作系统、CPU、内存及磁盘IO满足基础运行要求。由于具体数值随版本和硬件环境变化，建议查阅对应版本的《安装部署手册》获取精确的系统资源指标。

### 数据源兼容性检查清单

KFS企业版支持广泛的异构数据源组合。在配置同步任务前，请核对源端与目标端的数据库版本是否在支持列表中。

<strong>源端支持列表：</strong>
*   <strong>Oracle</strong>：10g, 11g, 12c, 19c
*   <strong>MySQL</strong>：5.5.48, 5.7, 8.0
*   <strong>MariaDB</strong>：5.x, 10.x
*   <strong>SQL Server</strong>：2008 - 2022
*   <strong>KingbaseES</strong>：V7 - V9R1
*   <strong>GreatSQL</strong>：8

<strong>目标端支持列表：</strong>
*   <strong>KingbaseES</strong>：V7 - V9
*   <strong>Oracle</strong>：10g - 19c
*   <strong>MySQL/MariaDB</strong>：5.x - 8.0
*   <strong>SQL Server</strong>：2008 - 2019
*   <strong>DB2</strong>：LUW 9.x - 11.x
*   <strong>Kafka</strong>：2.1.0, 2.4.0
*   <strong>KADB</strong>：V1R1
*   <strong>Greenplum</strong>：V8
*   <strong>PostgreSQL</strong>：10, 11.5, 12, 13
*   <strong>其他</strong>：SQL文件, RDS云数据库等

> 💡 <strong>建议</strong>：在配置异构同步时，务必确认源库和目标库的字符集设置一致，以避免数据乱码问题。具体兼容性建议向厂商确认。

## 安装部署

KFS的安装过程标准化，主要涉及安装包解压、配置文件生成、服务初始化及License部署。

### 安装包获取与解压

从官方渠道获取KFS企业版安装包。假设安装包名为 `kfs-install.tar.gz`，请将其上传至目标服务器，并在安装用户（如 `kfsadmin`）的 `$HOME` 目录下执行解压。

```bash
# 解压安装包
tar -zxvf kfs-install.tar.gz
```

解压后，进入解压后的目录，结构通常包含 `bin`, `conf`, `lib` 等子目录。

### 基础服务初始化

在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。这是KFS的核心配置文件，定义了安装路径、端口、HA集群信息及数据源连接信息。

<strong>关键步骤：</strong>
1.  编写 `flysync.ini`，参考下方提供的模板。
2.  执行 `fspm validate` 校验配置文件语法。
3.  执行 `fspm install` 安装服务。

⚠️ <strong>警告</strong>：`fspm validate` 命令仅校验 `flysync.ini` 的语法和逻辑，<strong>不带</strong>任何安装包或目录参数。错误的参数可能导致校验失败或静默错误。

```bash
# 校验配置文件
fspm validate
```

若校验通过，继续执行安装：

```bash
# 安装服务
fspm install
```

安装完成后，将获取的 `license.dat` 文件复制到安装目录（`install-directory`）下。

## 配置步骤

KFS的配置主要围绕 `flysync.ini` 和 HA 集群的 `config.properties` 展开。配置错误是导致同步失败或HA切换异常的主要原因。

### 核心配置文件修改

`flysync.ini` 包含 `[defaults]` 全局配置以及各数据源实例的配置段。以下是关键配置项说明：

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

<strong>配置要点：</strong>
*   <strong>端口规范</strong>：管控平台默认端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。HA节点间通信端口在示例中为 <strong>8081</strong>（需标明为示例值，实际配置请根据网络规划调整）。
*   <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 默认为 <strong>30</strong>，`repl_auto_recovery_delay_interval` 默认为 <strong>60s</strong>，`repl_auto_recovery_reset_interval` 默认为 <strong>300s</strong>。这些是官方默认值，非示例值。
*   <strong>同步范围</strong>：`property=replicator.filter.replicate.do` 用于指定同步范围。默认解析所有表DML，示例中 `flysync.*` 表示同步 `flysync` 库下的所有表。

### HA集群通信端口配置

KFS的高可用（HA）部署至少需要 <strong>2台物理机器 + 1个虚拟节点</strong>。虚拟节点仅参与仲裁，不承载同步，其 `nodeId` 端口应写为 `-1`（如 `DB_HOST:-1::0`）。

在HA包 `conf` 目录下，仅存放 `config.properties`，包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>HA拓扑硬约束：</strong>
1.  <strong>节点一致性</strong>：`flysync.ini` 中的 `repl_ha_local_cluster_server_lists`（目标端）和 `repl_ha_master_cluster_server_lists`（源端）必须与 `config.properties` 中的 `nodeLists` 列出同一集群的全部节点，成员集合完全一致。
2.  <strong>源目标分离</strong>：目标端 `local` 列表放目标集群成员，`master` 列表放源集群成员，两者不得混列。
3.  <strong>选主机制</strong>：未达到半数节点在线时，HA不会选主。使用 `-1::0` 表示不参与选主的节点。

### 同步范围与过滤配置

若需限制同步对象，通过 `property=replicator.filter.replicate.do` 进行配置。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 验证测试

安装配置完成后，需按顺序验证服务状态、管控平台及数据同步链路。

### 服务启动与状态检查

启动KFS服务并检查状态。

```bash
# 启动服务
replicator start
```

使用 `fsrepctl` 命令检查服务状态，预期结果应显示 `state: ONLINE`。

```bash
# 检查服务状态
fsrepctl services
# 或检查特定服务
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
*   状态显示为 `state: ONLINE`。
*   日志文件 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 中无报错信息。
*   监控指标 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围。

> 💡 <strong>建议</strong>：不要使用 `running`、`active` 或 `UP` 等非标准状态词，KFS官方标准状态仅为 `ONLINE`、`OFFLINE` 或 `ERROR`。

### 可视化管控平台登录

通过浏览器访问管控平台地址（默认端口 <strong>8089</strong>）。

*   <strong>URL格式</strong>：`http://<管控平台IP>:8089`
*   <strong>验证方法</strong>：确认UI界面正常加载，左侧导航栏显示“同步任务”、“监控中心”、“系统管理”等模块。

### 数据同步链路连通性验证

1.  在管控平台创建同步任务，选择源端和目标端数据源。
2.  在源端数据库插入测试数据。
3.  在目标端数据库查询对应数据。
4.  <strong>验证方法</strong>：确认目标端数据与源端一致，且延迟在秒级以内（实时同步场景）。

## 常见问题

### Q：HA节点通信失败怎么办？
<strong>A：</strong> 检查防火墙是否放行默认端口 <strong>8081</strong>（或自定义端口）。确认 `flysync.ini` 中的 `repl_ha_*_server_lists` 与 `config.properties` 中的 `nodeLists` 配置一致，且IP地址可达。

### Q：同步范围未生效，所有表都被同步？
<strong>A：</strong> 检查 `property=replicator.filter.replicate.do` 参数格式。确认是否使用了正确的通配符（如 `schema.table`）。默认行为是解析所有表DML，若未配置此参数或配置错误，将同步所有对象。

### Q：异构数据源连接超时？
<strong>A：</strong> 检查网络连通性、数据库监听状态及KFS支持的数据源版本是否匹配。确认 `replication-user` 拥有足够的权限（如读取redo/binlog权限）。

### Q：数据一致性校验发现差异？
<strong>A：</strong> KFS支持MD5模式、精简模式、详细模式及抽样校验。使用校验功能定位差异数据后，可启用自动修复或手动干预。注意，校验和修复是KFS的核心能力之一，适用于同构/异构场景。

### Q：管控平台无法访问？
<strong>A：</strong> 检查服务是否启动（`state: ONLINE`）。确认IP和端口（默认 <strong>8089</strong>）配置无误。检查浏览器兼容性，建议使用Chrome或Firefox最新版。

## 最佳实践

### 拓扑结构选择建议

*   <strong>同城/异地容灾</strong>：建议采用 <strong>主备（一对一）</strong> 或 <strong>主主（双中心）</strong> 拓扑，确保数据实时同步与快速切换。
*   <strong>数据分发</strong>：采用 <strong>一对多</strong> 拓扑，将核心库数据同步至多个分析库或应用库。
*   <strong>级联同步</strong>：对于跨地域、多层级的数据汇聚，采用 <strong>级联</strong> 拓扑，减轻源端压力，但需注意延迟累积。

### 性能与监控优化

*   <strong>断点续传</strong>：利用KFS的断点续传功能应对网络抖动，确保数据不丢失、不重复。
*   <strong>监控告警</strong>：定期查看管控平台的监控指标，重点关注 `appliedLatency`（延迟）和 `state`（状态）。
*   <strong>资源隔离</strong>：KFS作为独立同步软件，建议部署在与业务数据库不同的服务器上，避免资源争抢影响业务性能。

> 💡 <strong>建议</strong>：在生产环境中，建议开启数据一致性校验任务，定期（如每日凌晨）执行全量或增量校验，确保数据长期一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
