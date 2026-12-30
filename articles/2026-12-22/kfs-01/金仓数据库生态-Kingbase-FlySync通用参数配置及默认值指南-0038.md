# 金仓数据库生态｜Kingbase FlySync通用参数配置及默认值指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，完成核心运行参数的配置与验证。KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询。本文覆盖单机与高可用（HA）集群部署场景下的基础端口、HA 拓扑、同步过滤及自动恢复等关键参数。操作前请确保操作系统兼容、Java 环境就绪，并检查端口占用情况，避免服务启动失败。

## 1. 安装与基础环境准备

在配置参数前，必须确保 KFS 已正确解压并初始化。

1.  <strong>解压安装包</strong>：将安装包解压至目标目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。
3.  <strong>校验配置</strong>：执行 `fspm validate` 命令（整行不带参数）校验 `flysync.ini` 语法。
4.  <strong>安装服务</strong>：执行 `fspm install` 安装 KFS 服务。
5.  <strong>部署 License</strong>：将 `license.dat` 复制到 `install-directory` 目录下。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

<strong>预期结果</strong>：服务启动成功，可通过 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看状态。

<strong>验证方法</strong>：执行状态查看命令后，应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`。

> ⚠️ <strong>警告</strong>：请勿使用 `export KFS_HOME`、`RMI_PORT` 或 `KUFL_PORT` 等环境变量来配置 KFS。KFS 没有这些环境变量，所有配置均写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 更新 profile-script。

## 2. KFS 服务基础端口配置

KFS 依赖特定的端口进行内部通信与管理。正确识别默认端口是避免冲突的关键。

### 2.1 默认端口说明

在 `flysync.ini` 的 `[defaults]` 段中，以下端口具有明确的默认值：

*   <strong>rmi-port</strong>：默认值为 <strong>11000</strong>。这是 KFS 实例的 RMI 远程调用端口。
*   <strong>kufl-port</strong>：默认值为 <strong>3112</strong>。这是 KFS 服务的 KUFL 协议通信端口。

<strong>注意</strong>：在 HA 部署手册的示例中，常出现 `8081` 端口（如 `DB_HOST:8081::100`）。该端口仅作为 HA 集群节点间通信的<strong>示例端口</strong>，并非 KFS 服务的通用默认监听端口。配置时请以 `11000` 和 `3112` 为准，除非明确规划使用自定义端口。

### 2.2 端口冲突处理

若默认端口被占用，需在 `flysync.ini` 中修改对应端口值。

```ini
[defaults]
rmi-port=11000
kufl-port=3112
```

<strong>验证方法</strong>：修改后重启服务，使用 `netstat -tlnp | grep <端口号>` 确认端口已监听。

## 3. HA 集群模式关键参数配置

启用高可用（HA）模式需配置集群拓扑。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点，未达半数节点在线不切换。

### 3.1 集群模式开启

在 `[defaults]` 段中设置以下参数：

*   <strong>repl_ha_cluster_mode</strong>：设置为 `true` 开启 HA 集群模式。
*   <strong>repl_ha_local_cluster_group_id</strong>：目标端集群组 ID，示例值为 `kfsha_target`。
*   <strong>repl_ha_master_cluster_group_id</strong>：源端主集群组 ID，示例值为 `kfsha_source`。

### 3.2 节点拓扑配置

HA 配置分为“本地集群”（Local，通常指目标端集群）和“主集群”（Master，通常指源端集群）。<strong>两者不得混列</strong>。

*   <strong>repl_ha_local_cluster_server_lists</strong>：配置目标端 KFS 集群所有机器的 nodeId，格式为 `IP:PORT::PRIORITY`。
*   <strong>repl_ha_master_cluster_server_lists</strong>：配置源端 KFS 集群所有机器的 nodeId。
*   <strong>repl_ha_local_cluster_node_id</strong>：当前机器的 nodeId，必须与 `server_lists` 中的某一项完全一致。

<strong>示例配置</strong>：

```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

### 3.3 节点优先级与数据路径

在 HA 包的 `conf` 目录下，需创建 `config.properties` 文件，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

*   <strong>nodeId</strong>：本地节点地址，数字越大优先级越高。
*   <strong>nodeLists</strong>：集群所有机器的 nodeId 列表，用英文逗号分隔。
*   <strong>groupId</strong>：集群名称，需与 `flysync.ini` 中的 `group_id` 一致。
*   <strong>dataPath</strong>：数据存储目录。

> ⚠️ <strong>警告</strong>：`nodeId`、`nodeLists`、`groupId`、`dataPath` 只出现在 `config.properties` 中。`flysync.ini` 中的 HA 键是 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`。源端和目标端机器不得混入同一个 local 列表。

<strong>验证方法</strong>：启动后检查 `fsrepsvc.log`，确认 HA 状态为 `ONLINE` 且节点加入成功。

## 4. 同步业务与性能调优参数

在源端或目标端的服务配置段（如 `[mysql_master]` 或 `[kes_slave]`）中，配置同步过滤与性能参数。

### 4.1 同步范围过滤

*   <strong>property=replicator.filter.replicate.do</strong>：指定同步范围。例如 `flysync.*` 表示同步 flysync 库下所有表的 DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。范围由上述 `do` 参数控制。

### 4.2 异构兼容性与性能

针对 MySQL 到 KES 的异构同步，以下参数至关重要：

*   <strong>enable-heterogeneous-master</strong>：避免 MySQL 解析字符串乱码，示例值为 `true`。
*   <strong>property=replicator.extractor.dbms.serverId</strong>：源端 MySQL 与 MySQL 数据库节点 serverId，必须唯一。
*   <strong>property=replicator.applier.dbms.maxRowBatchSize</strong>：最大行批大小，示例值为 <strong>5000</strong>。调整此值可优化批量提交性能。
*   <strong>property=replicator.global.buffer.size</strong>：全局缓冲区大小，示例值为 `1`。

### 4.3 连接稳定性配置

*   <strong>property=replicator.extractor.kufl-remote.maxAttempts</strong>：最大尝试次数，示例值为 `2`。
*   <strong>property=replicator.extractor.kufl-remote.checkSerialization</strong>：序列化检查，示例值为 `false`。
*   <strong>property=ha.KVPrefix</strong>：存储前缀，源端和目标端需保持一致。

<strong>验证方法</strong>：配置后观察 `appliedLatency`（应用延迟）是否稳定，检查 `replicator-user.log` 是否有序列化错误。

## 5. 自动恢复机制配置

KFS 提供自动恢复机制以应对网络波动或服务重启。恢复参数默认值如下：

*   <strong>repl_auto_recovery_max_attempts</strong>：最大恢复尝试次数。默认值为 <strong>100</strong>（也可配置为 `0` 禁用）。
*   <strong>repl_auto_recovery_delay_interval</strong>：恢复延迟间隔。默认值为 <strong>10s</strong>。
*   <strong>repl_auto_recovery_reset_interval</strong>：恢复重置间隔。默认值为 <strong>300s</strong>。

<strong>注意</strong>：手册中的 `100`、`10s`、`300s` 为示例值，实际生产环境可根据网络稳定性调整。若需禁用自动恢复，将 `repl_auto_recovery_max_attempts` 设为 `0`。

<strong>验证方法</strong>：模拟网络中断后恢复，观察日志中是否出现 `recovery` 相关记录，并确认 `appliedLastSeqno` 是否持续增长。

## 6. 验证测试与常见问题

### 6.1 配置验证方法

1.  <strong>检查进程监听端口</strong>：使用 `netstat -tlnp | grep -E '11000|3112'` 确认基础端口正常。
2.  <strong>检查 HA 状态</strong>：执行 `fsrepctl services`，确认 `state: ONLINE`。
3.  <strong>检查同步延迟</strong>：观察 `appliedLatency` 是否保持在合理范围。

### 6.2 常见问题 FAQ

### Q：KFS HA 集群中，如果主备切换失败，最常检查的参数是哪两个？
A：最常检查 `repl_ha_local_cluster_node_id`（当前节点 ID）是否与 `repl_ha_local_cluster_server_lists` 中的某一项完全一致，以及 `groupId` 在 `flysync.ini` 和 `config.properties` 中是否保持一致。

### Q：从 MySQL 同步到 KES 出现中文乱码，应启用哪个参数？
A：应在源端配置段中设置 `enable-heterogeneous-master=true`，以解决 MySQL 字符串解析乱码问题。

### Q：默认情况下，KFS 的 RMI 端口和 KUFL 端口分别是多少？
A：默认 RMI 端口为 <strong>11000</strong>，默认 KUFL 端口为 <strong>3112</strong>。

### Q：如何关闭 KFS 的自动恢复功能？
A：在配置文件中将 `repl_auto_recovery_max_attempts` 设置为 <strong>0</strong>。

### Q：配置 `repl_ha_local_cluster_server_lists` 时，IP:PORT::PRIORITY 中的优先级数字越大代表什么？
A：数字越大代表该节点在选主时的优先级越高。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
