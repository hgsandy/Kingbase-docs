# 金仓数据库生态｜Kingbase FlySync数据集成运维管理：部署与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导DBA和运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的部署、高可用（HA）配置及同步验证。KFS是一款面向异构数据源的实时数据同步软件，支持Oracle、MySQL、KingbaseES等多种主流关系型数据库及开源数据库之间的任意方向流转。通过本指南，读者将掌握如何构建高可用同步链路、精确控制同步范围，并利用运维管理功能快速排查故障。

## 1. 操作目标与适用环境

本实操指南适用于已采购KFS的DBA和运维工程师。操作目标包括：
1.  完成KFS基础组件的安装与初始化。
2.  配置HA集群模式，实现源端与目标端的高可用自动切换。
3.  设置同步过滤规则，精确控制数据同步范围。
4.  验证同步链路状态，确保端到端事务级数据完整性。

适用环境为异构数据库环境，例如从Oracle/MySQL迁移至KingbaseES，或在不同版本的KingbaseES之间进行数据同步。

## 2. 环境准备

### 2.1 支持的数据源清单

KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端和目标端。在部署前，请确认您的数据库版本在支持列表中。

<strong>源端支持</strong>：包括多种主流关系型数据库（如Oracle 10g-19c、MySQL 5.7/8.0、SQL Server 2008-2022等）及KingbaseES（V7-V9R1）。
<strong>目标端支持</strong>：包括Oracle、MySQL、MariaDB、SQL Server、KingbaseES、国产数据库、DB2、Kafka、Greenplum、PostgreSQL等。

> <strong>注意</strong>：具体兼容性建议联系厂商确认，特别是对于较新版本或特定云数据库，需核实最新支持列表。

### 2.2 系统前置检查

在开始安装前，请确保网络连通性正常，并检查防火墙端口。关键端口包括：
*   <strong>RMI/JMX端口</strong>：默认11000/11001
*   <strong>KUFL端口</strong>：默认3112
*   <strong>管控平台/服务中心/比对服务</strong>：默认8089/8090/8091
*   <strong>HA示例端口</strong>：8081（需核实实际环境合规性，非绝对默认值）

同时，确保数据库用户具备CDC（Change Data Capture）所需的读取权限。

## 3. 安装部署

### 3.1 基础组件安装

1.  解压KFS安装包。
2.  在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3.  执行校验命令，确保配置无误：
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：命令执行无报错，提示配置校验通过。

4.  执行安装命令：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：KFS服务安装至指定目录（如 `/opt/kfs/install`）。

⚠️ <strong>警告</strong>：请确保安装目录具有足够的磁盘空间，并避免使用特殊字符命名目录。

### 3.2 高可用（HA）集群配置

KFS支持源端和目标端的集群部署。在 `flysync.ini` 中配置HA参数，启用集群模式。

<strong>配置示例</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>节点标识格式</strong>：`IP:PORT::PRIORITY`。数字越大，优先级越高，KFS-HA将自动选择优先级高的节点作为主机。

<strong>验证方法</strong>：
安装完成后，复制 `license.dat` 到安装目录，启动服务：
```bash
replicator start
```
检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：看到 `state: ONLINE` 表示服务正常启动。

## 4. 配置步骤

### 4.1 核心参数配置

在 `flysync.ini` 中分别配置源端（master）和目标端（slave）的连接信息。

<strong>源端配置示例</strong>：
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
```

<strong>目标端配置示例</strong>：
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

### 4.2 同步范围与过滤控制

默认情况下，KFS可能解析所有表对象DML。为避免同步无关数据，需通过 `property=replicator.filter.replicate.do` 指定同步范围。

<strong>配置示例</strong>：
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
此配置表示仅同步 `flysync` 库下的所有表。

<strong>验证方法</strong>：
在源端创建测试表并插入数据，观察目标端是否仅同步指定库的数据。

### 4.3 异常恢复策略配置

配置自动恢复参数，以应对网络抖动或短暂中断。

<strong>配置示例</strong>：
```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
> <strong>说明</strong>：上述参数为示例值，实际环境中可根据业务容忍度调整。

## 5. 验证测试

### 5.1 服务状态监控

通过运维管理功能查询服务状态。支持按状态、角色、IP查询。
<strong>预期状态</strong>：`ONLINE`（正常）、`OFFLINE`（下线）、`ERROR`（异常）。

<strong>验证方法</strong>：
```bash
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。

### 5.2 数据同步验证

1.  在源端插入一条测试记录。
2.  观察目标端是否实时出现该记录。
3.  检查 `appliedLastSeqno` 是否增长，`appliedLatency` 是否保持在合理范围。

<strong>预期结果</strong>：<strong>端到端事务级数据完整性得到保证</strong>，目标端数据与源端一致。

## 6. 常见问题

### Q：同步链路中断如何处理？
A：使用“断点启动”或“跳过错误继续同步”功能。在运维管理界面或命令行中，对异常服务执行重置或跳过错误操作。

### Q：HA节点未自动切换？
A：检查 `repl_ha_master_cluster_group_id` 及节点优先级配置是否正确。确保源端和目标端的 `ha.KVPrefix` 一致。同时检查网络连通性，确保未达到半数节点在线阈值。

### Q：同步数据乱码？
A：检查源端和目标端数据库的字符集配置，以及KFS的字符集参数设置。确保两端字符集兼容。

### Q：如何只同步特定表？
A：配置 `replicator.filter.replicate.do` 参数，指定具体的库名和表名模式，如 `db_name.table_name`。

### Q：服务状态显示“异常”？
A：查看日志文件（如 `fsrepsvc.log`、`failure_record_file.log`），检查数据库连接凭证或网络策略。尝试在运维管理中“重置服务”。

## 7. 最佳实践

💡 <strong>建议1：HA部署时间同步</strong>
确保集群节点时间同步，避免因时间偏差导致HA切换异常。

💡 <strong>建议2：同步范围最小化</strong>
初期仅同步必要表，避免性能损耗。通过 `replicator.filter.replicate.do` 精确控制。

💡 <strong>建议3：建立监控告警</strong>
建立对“异常”状态的自动告警机制。虽然KFS提供丰富的运维管理功能，但建议结合第三方监控工具，对服务状态、同步延迟、吞吐量等关键指标进行实时监控。

<strong>总结</strong>：通过正确配置HA集群和同步过滤规则，KFS能够提供稳定、高效的数据同步服务。运维过程中，重点关注服务状态和数据一致性，利用断点续传和错误跳过功能快速恢复业务。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
