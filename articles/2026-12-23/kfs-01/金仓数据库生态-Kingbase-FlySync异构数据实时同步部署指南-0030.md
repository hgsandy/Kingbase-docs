# 金仓数据库生态｜Kingbase FlySync异构数据实时同步部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3b3147d2-49db-4360-ab77-07c0c6ec4f89.webp)

本文档旨在为 DBA 和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的端到端部署实操指南。KFS 是一款基于增量日志解析技术的异构数据同步软件，<strong>独立于数据库运行、不承载业务数据存储与查询</strong>，与 KingbaseES 互补。本文覆盖从环境准备、单机及 HA 集群安装、关键配置到链路验证的全流程，帮助读者快速搭建稳定可靠的数据同步链路。

## 1. 操作目标

本指南适用于异构数据实时同步、同城/异地灾备、平滑迁移及数据共享分发等场景。KFS 支持端到端事务级数据完整性，具备高容错、断点续传、数据一致性比对和修复能力。通过本文档，读者将掌握如何从零开始安装 KFS，配置 RMI/KUFL/HA 通信端口，定义同步范围，并验证同步链路的连通性与数据一致性。

## 2. 环境准备

在开始部署前，必须确认源端和目标端数据库环境符合 KFS 的支持矩阵，并完成网络与权限检查。

### 2.1 系统要求与依赖项

KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。

<strong>源端支持示例</strong>：Oracle (10g-19c, 支持 RAC/DataGuard)、MySQL (5.5.48-8.0, 支持集群)、MariaDB、SQL Server (2008-2022, 支持集群)、KingbaseES (V7-V9R1, 支持读写分离集群) 等。

<strong>目标端支持示例</strong>：Oracle、MySQL、MariaDB、SQL Server、KingbaseES、国产数据库(v7/v8)、DB2、Kafka、KADB、Greenplum、PostgreSQL、RDS 云数据库等。

> <strong>注意</strong>：具体兼容性建议向厂商确认，不同版本可能存在细微差异。

### 2.2 前置检查清单

1.  <strong>网络连通性</strong>：确保 KFS 服务器与源/目标数据库服务器之间的网络互通。
2.  <strong>端口开放</strong>：
    *   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
    *   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志捕获。
    *   <strong>HA 集群节点通信端口</strong>：默认 <strong>8081</strong>，格式为 `IP:8081::优先级`。
    *   <strong>管控平台 HTTP 端口</strong>：默认 <strong>8089</strong>。
    *   <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
    *   <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
    *   ⚠️ <strong>警告</strong>：请勿将 HA 通信端口 (8081) 与管控平台端口 (8089) 混淆，确保防火墙已开放所有必要端口。
3.  <strong>数据库权限</strong>：
    *   源端：需开启归档日志或 Binlog，并创建具有读取权限的同步用户。
    *   目标端：需具备写入权限，确保目标库存在且可访问。

## 3. 安装部署

KFS 提供标准的命令行安装流程，支持单机部署及高可用（HA）集群部署。

### 3.1 单机版安装步骤

1.  <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。
3.  <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法。
4.  <strong>安装服务</strong>：执行 `fspm install` 安装 KFS 服务。
5.  <strong>部署 License</strong>：复制 `license.dat` 到安装目录 (`install-directory`)。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

### 3.2 HA 高可用集群部署

HA 部署需至少 2 台物理机加 1 个虚拟节点。虚拟节点仅参与仲裁，不承载同步，其 `nodeId` 端口应写为 `-1`（如 `DB_HOST:-1::0`）。

<strong>关键配置说明</strong>：
*   <strong>config.properties</strong>：位于 HA 包 `conf` 目录，仅包含 `dataPath`、`groupId`、`nodeId`、`nodeLists` 四个键。
*   <strong>flysync.ini</strong>：HA 相关键为 `repl_ha_local_cluster_*`（目标端集群）和 `repl_ha_master_cluster_*`（源端集群）。

<strong>HA 启动验证</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中 `state: ONLINE`。

### 3.3 预期结果与验证

安装完成后，应看到以下结果：
1.  服务进程正常运行，无报错日志。
2.  管控平台可通过 `http://<IP>:8089` 访问。
3.  HA 集群状态显示为 `ONLINE`，且节点数量符合预期（如 2 主 1 备或 3 节点）。

## 4. 配置步骤

配置的核心在于定义同步规则（Filter）及确保端口通信正常。

### 4.1 关键配置文件解析

以下是一个标准的 `flysync.ini` 配置模板，包含源端（MySQL Master）和目标端（Kingbase Slave）及 HA 配置：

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

<strong>版本适配性说明</strong>：
*   `repl_auto_recovery_max_attempts`：默认值为 <strong>30</strong>（示例值，可根据业务容忍度调整）。
*   `repl_auto_recovery_delay_interval`：默认值为 <strong>60s</strong>。
*   `repl_auto_recovery_reset_interval`：默认值为 <strong>300s</strong>。

### 4.2 同步范围配置（Filter 示例）

通过 `property=replicator.filter.replicate.do` 指定同步范围。
*   <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 模式下的所有表。
*   <strong>默认行为</strong>：若未配置或配置为空，默认解析所有表对象的 DML 操作。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。范围由上述 `property` 控制。

## 5. 验证测试

安装配置完成后，需进行多维度验证以确保同步链路正常工作。

### 5.1 基础连通性验证

执行 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务进入在线状态。检查日志文件 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确认无连接报错。

### 5.2 同步链路状态检查

在管控平台查看同步任务状态。同步状态应显示为 <strong>state: ONLINE</strong>，并伴随 `appliedLastSeqno` 的增长和 `appliedLatency` 的更新。
*   <strong>注意</strong>：不得使用 `running/active/UP` 等非标准状态描述，仅以 `state: ONLINE / OFFLINE / ERROR` 为准。

### 5.3 数据一致性验证方法

1.  <strong>实时性验证</strong>：在源端执行 INSERT/UPDATE 操作，观察目标端是否实时出现相同数据。
2.  <strong>一致性比对</strong>：利用 KFS 内置的一致性比对工具进行抽样或全量比对，确保数据无差异。若发现差异，可使用修复功能进行同步。

## 6. 常见问题

### Q：KFS 的 HA 集群节点通信端口是多少？如何配置？
A：默认端口为 <strong>8081</strong>。在 HA 配置文件中，格式为 `IP:8081::优先级`。请注意区分管控平台默认 HTTP 端口 (8089) 和服务中心端口 (8090)，避免混淆。

### Q：如何指定只同步特定的表或 Schema？
A：通过修改同步规则配置文件，使用属性 `property=replicator.filter.replicate.do`。例如，设置为 `flysync.*` 可同步 flysync 模式下的所有表。默认情况下会解析所有表对象的 DML 操作。

### Q：KFS 支持哪些源端和目标端数据库？
A：
*   <strong>源端</strong>：Oracle (10g-19c), MySQL (5.5.48-8.0), MariaDB (5.x-10), SQL Server (2008-2022), KingbaseES (V7-V9R1), 国产数据库DB, GreatSQL 等。
*   <strong>目标端</strong>：Oracle, MySQL, MariaDB, SQL Server, KingbaseES, 国产数据库(v7/v8), DB2, Kafka, KADB, Greenplum, PostgreSQL, RDS 等。

### Q：安装 KFS 时，RMI 和 KUFL 端口默认值是多少？
A：RMI 端口默认值为 <strong>11000</strong>，KUFL 端口默认值为 <strong>3112</strong>。请确保这些端口在操作系统防火墙中开放，且未被其他服务占用。

### Q：如何验证 KFS 同步链路是否正常工作？
A：1. 在管控平台查看同步任务状态是否为“运行中”。2. 在源端执行 DML 操作（如 INSERT/UPDATE）。3. 在目标端实时查询对应数据是否已同步。4. 检查 KFS 日志中是否有错误报错或断点续传记录。

## 7. 最佳实践

### 7.1 性能调优建议

*   <strong>断点续传</strong>：利用 KFS 的断点续传能力，在网络抖动或服务重启后避免全量重传，提升恢复效率。
*   <strong>资源隔离</strong>：在生产环境中，建议为 KFS 分配独立的计算资源，避免与业务数据库争抢 CPU 和 IO。

### 7.2 安全配置建议

*   <strong>密码保护</strong>：`flysync.ini` 中的 `replication-password` 应使用占位符或加密存储，严禁明文提交至版本控制系统。
*   <strong>网络隔离</strong>：仅开放必要的 RMI (11000)、KUFL (3112) 及 HA 通信 (8081) 端口，管控平台 (8089) 建议仅在管理网段访问。
*   <strong>HA 节点检查</strong>：在切换步骤前，必须先核对节点数量与在线状态。<strong>未达到半数节点在线时 HA 不会选主</strong>，需确保集群高可用性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
