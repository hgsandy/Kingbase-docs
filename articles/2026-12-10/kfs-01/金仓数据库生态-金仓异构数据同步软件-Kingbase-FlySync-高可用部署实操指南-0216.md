# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync 高可用部署实操指南

本文档旨在指导运维工程师与DBA完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的高可用（HA）集群部署。通过本指南，您将掌握 KFS 在异构数据源环境下的自动化故障转移配置、关键参数调优及链路验证方法，确保数据同步链路具备高可用性与容灾能力。

<strong>适用环境</strong>：Linux 操作系统，已安装 JDK，网络互通。

## 1. 操作目标

本指南的核心目标是构建一个具备自动故障转移能力的 KFS 集群。KFS 是一款基于增量日志解析技术的异构数据同步软件，支持同城/异地灾备、平滑迁移及数据共享分发等场景。通过配置 HA 集群，KFS 能够实现端到端的事务级数据完整性保障，确保在主节点故障时，备用节点能自动接管同步任务，保障业务连续性。

<strong>适用场景</strong>：
- <strong>容灾备份</strong>：将源端数据实时同步至异地目标端。
- <strong>平滑迁移</strong>：在不停机的情况下，将业务从源数据库迁移至多种主流数据库及数据源。
- <strong>高可用集群</strong>：消除单点故障，提升同步服务的可用性。

## 2. 环境准备

在开始部署前，请确保满足以下基础条件。

### 2.1 系统要求
- <strong>操作系统</strong>：主流 Linux 发行版（如 CentOS 7/8, Ubuntu 18.04+）。
- <strong>内存与 CPU</strong>：建议至少 1C2G 起步，若涉及大流量同步，需根据实际数据量评估资源。
- <strong>磁盘空间</strong>：预留足够的空间用于安装文件、日志及临时数据。

### 2.2 依赖项
- <strong>JDK</strong>：确保已安装 Java Development Kit，版本需兼容 KFS 要求。

### 2.3 前置检查清单
- <strong>源端数据库</strong>：确认源端（如多种主流关系型数据库、开源数据库等）已开启归档日志或 Binlog，且同步账号具备读取权限。
- <strong>目标端数据库</strong>：确认目标端（如多种主流关系型数据库、开源数据库等）已创建同步账号，并具备写入权限。
- <strong>网络与端口</strong>：
  - <strong>端口白名单</strong>：确保防火墙开放以下端口：
    - <strong>11000/11001</strong>：RMI/JMX 通信端口。
    - <strong>3112</strong>：KUFL 协议端口。
    - <strong>8089</strong>：管控平台默认端口。
    - <strong>8090</strong>：服务中心默认端口。
    - <strong>8091</strong>：比对服务默认端口。
  - <strong>注意</strong>：示例中的 HA 端口 8081 仅为测试参考，生产环境请根据实际规划配置。

## 3. 安装部署

### 步骤 1：解压安装包
将安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。

```bash
tar -zxvf kingbase_flysync.tar.gz
```
<strong>预期结果</strong>：生成 KFS 安装目录，包含 `bin`、`conf`、`lib` 等子目录。

### 步骤 2：初始化环境
在安装用户主目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，所有服务参数均在此定义。

<strong>预期结果</strong>：`flysync.ini` 文件创建成功，具备读写权限。

### 步骤 3：HA 集群节点部署
在 HA 集群的每个节点（至少 2 台物理机 + 1 个虚拟节点）重复上述解压步骤。确保各节点时间同步，网络互通。

<strong>预期结果</strong>：所有节点均完成解压，目录结构一致。

## 4. 配置步骤

### 4.1 配置 `flysync.ini`
在每个节点上编辑 `flysync.ini`。以下配置涵盖了默认设置、源端（MySQL Master）及目标端（KingbaseES Slave）的基本参数。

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

<strong>关键参数说明</strong>：
- <strong>HA 配置</strong>：`repl_ha_local_cluster_*` 用于目标端集群，`repl_ha_master_cluster_*` 用于源端集群。<strong>严禁</strong>将源端和目标端机器混入同一个 `local` 列表。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts=30` 等参数为默认值，若需调整请标注为“示例值”并根据实际测试确认。
- <strong>异构兼容</strong>：`enable-heterogeneous-master=true` 用于避免 MySQL 源端解析乱码。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

⚠️ <strong>警告</strong>：修改配置前请备份原文件。重启服务前请确保无正在进行的同步任务，以防数据不一致。

### 4.2 配置 `config.properties`（HA 专用）
在 HA 包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>HA 拓扑硬约束</strong>：
- <strong>节点数量</strong>：HA 至少需要 2 台物理机加 1 个虚拟节点。虚拟节点 `nodeId` 端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- <strong>一致性</strong>：`nodeLists` 必须列出集群全部节点，且与 `flysync.ini` 中的集群成员集合完全一致。
- <strong>选主逻辑</strong>：未达到半数节点在线时，HA 不会进行选主切换。

## 5. 验证测试

### 步骤 1：执行校验与安装
在每台节点上执行校验命令，确保配置无误。

```bash
fspm validate
```
<strong>预期结果</strong>：无报错信息，提示配置合法。

随后执行安装命令：

```bash
fspm install
```
<strong>预期结果</strong>：安装脚本生成 profile 配置，环境变量生效。

### 步骤 2：启动服务
复制 `license.dat` 到安装目录，然后启动服务。

```bash
cp license.dat /opt/kfs/install/
replicator start
```

### 步骤 3：状态验证
使用 `fsrepctl` 检查服务状态。

```bash
fsrepctl services
# 或检查特定服务状态
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 日志文件 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 无报错。
- 监控 `appliedLastSeqno` 增长，`appliedLatency` 保持低位。

### 步骤 4：HA 故障转移验证
1. 模拟主节点宕机（如 `kill -9` 进程或断网）。
2. 观察备用节点日志，确认是否自动升主。
3. 在源端插入测试数据，验证目标端是否实时同步。

<strong>预期结果</strong>：备用节点在短暂延迟后变为 `ONLINE` 并接管流量，数据同步不中断或中断时间极短（取决于 RPO 要求）。

## 6. 常见问题

### Q：HA 节点无法自动选主？
A：检查 `nodeId` 格式及 `nodeLists` 配置是否正确，确认网络连通性及防火墙是否放行了 RMI 和 KUFL 端口。确保集群节点数达到半数以上。

### Q：MySQL 源端同步出现乱码？
A：在 `flysync.ini` 的 `[mysql_master]` 段中设置 `enable-heterogeneous-master=true`，并确保 `datasource-mysql-conf` 指向正确的 MySQL 配置文件。

### Q：同步范围未生效？
A：检查 `property=replicator.filter.replicate.do` 配置，确认正则表达式匹配规则是否符合预期。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### Q：目标端写入失败？
A：检查目标端账号权限及 `serverId` 是否冲突。确保目标端数据库兼容模式配置正确。

### Q：如何查看同步延迟？
A：通过 KFS 管控平台或查看 `replicator-user.log` 中的 `appliedLatency` 指标。具体性能指标需结合版本与硬件配置确认。

## 7. 最佳实践

💡 <strong>建议</strong>：
1. <strong>源端优化</strong>：确保源端数据库开启足够的归档日志，避免因日志清理导致同步中断。
2. <strong>监控告警</strong>：建议对接监控系统，对 KFS 进程、同步延迟、队列深度进行监控，及时发现 `OFFLINE` 或 `ERROR` 状态。
3. <strong>配置备份</strong>：定期备份 `flysync.ini` 及 `config.properties`，以便快速恢复。
4. <strong>灰度发布</strong>：新拓扑建议先在测试环境验证，确认数据一致后再逐步切换生产流量。

<strong>内链参考</strong>：
- KFS 异构数据同步详细配置指南
- KFS 高可用故障排查手册

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
