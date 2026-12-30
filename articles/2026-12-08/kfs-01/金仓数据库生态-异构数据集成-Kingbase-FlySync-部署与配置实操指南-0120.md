# 金仓数据库生态｜异构数据集成：Kingbase FlySync 部署与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师提供一份标准化的[异构数据集成部署指南](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)。KFS 是面向同城/异地容灾、数据集中共享及应用上云场景的异构数据同步软件，支持实时/增量同步、数据一致性校验与修复、可视化监控及多种同步拓扑结构。本文基于 Linux 环境，以 MySQL 到 KingbaseES 的异构同步为例，详细拆解从安装、端口配置到链路验证的全流程，确保用户能够“跟着做就能跑通”。

## 1. 操作目标与环境准备

### 1.1 适用场景与目标
本次操作的目标是建立一条稳定、可靠的异构数据同步链路。KFS 支持一对一、一对多、多对一及级联等多种拓扑结构，允许数据在任意方向流转。本指南将演示如何配置源端（如 MySQL）与目标端（如 KingbaseES），并验证数据的一致性。

### 1.2 前置检查清单
在开始部署前，请务必完成以下检查：
1.  <strong>兼容性确认</strong>：确认源端与目标端数据库版本在 KFS 支持列表中。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
2.  <strong>网络连通性</strong>：确保服务器之间网络互通，且防火墙已放行 KFS 所需端口（详见第 2 节）。
3.  <strong>数据库权限</strong>：源端需具备读取 Binlog/Redo Log 的权限；目标端需具备 DDL/DML 执行权限。

## 2. 安装部署与端口配置

### 2.1 KFS 软件安装
请在安装用户（如 `kfs`）的 `$HOME` 目录下解压安装包，并编写配置文件 `flysync.ini`。

<strong>步骤 1：解压与验证</strong>
```bash
# 解压安装包
tar -zxvf kfs-install-package.tar.gz

# 进入安装目录
cd /opt/kfs/install

# 校验配置文件语法
fspm validate
```
> <strong>预期结果</strong>：执行 `fspm validate` 后无报错输出，提示配置文件语法正确。

<strong>步骤 2：安装与启动</strong>
```bash
# 执行安装（此步骤会更新 profile-script）
fspm install

# 复制 license.dat 到安装目录
cp /path/to/license.dat /opt/kfs/install/

# 启动同步服务
replicator start
```

> <strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，确认输出中包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

### 2.2 关键端口配置指南
KFS 的通信依赖于多个端口，错误配置是导致连接失败的主要原因。

| 端口类型 | 默认值 | 用途 | 备注 |
| :--- | :--- | :--- | :--- |
| RMI 端口 | 11000 | 管理服务通信 | 用于管控平台与节点交互 |
| KUFL 端口 | 3112 | 数据捕获与分发 | 源端/目标端间数据通道 |
| 管控平台 | 8089 | Web UI 访问 | 默认 HTTP 端口 |
| 服务中心 | 8090 | 内部服务通信 | 默认端口 |
| 比对服务 | 8091 | 数据校验服务 | 默认端口 |

⚠️ <strong>警告</strong>：请勿将 8088 配置为默认端口，官方无此依据。HA 集群示例中使用的 8081 为特定场景端口，需确保防火墙放行上述所有端口。

## 3. 异构同步链路配置

### 3.1 配置文件详解
在 `$HOME/flysync.ini` 中配置源端与目标端。以下配置涵盖 HA 集群模式及异构同步关键参数。

<strong>源端配置示例（MySQL Master）：</strong>
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端 HA 集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端 HA 集群配置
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
# 异构关键参数：防止解析乱码
enable-heterogeneous-master=true
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 避免 serverId 冲突
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>目标端配置示例（KingbaseES Slave）：</strong>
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

> <strong>💡 建议</strong>：`enable-heterogeneous-master=true` 是解决 MySQL 等异构源端解析乱码的关键参数，务必开启。`property=replicator.filter.replicate.do` 用于精确控制同步对象，避免全库同步带来的性能损耗。

### 3.2 HA 集群节点配置
在 HA 部署包的 `conf/config.properties` 中，仅配置以下四个键。注意区分源端集群与目标端集群。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
> <strong>注意</strong>：`nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中，不得与 `flysync.ini` 中的 HA 键混淆。HA 至少需要 2 台机器加 1 个虚拟节点，虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`）仅参与仲裁。

## 4. 验证测试与监控

### 4.1 基础连通性验证
启动服务后，首先检查节点状态。

```bash
# 等待服务上线，最长等待 60 秒
fsrepctl wait -state ONLINE -limit 60
```
> <strong>预期结果</strong>：命令返回成功，且 `fsrepctl services` 显示所有服务 `state: ONLINE`。

### 4.2 数据同步与一致性校验
KFS 提供强大的数据校验能力，支持图形化界面、命令行、精简模式及 MD5 模式校验。

1.  <strong>监控同步状态</strong>：登录可视化管控平台，查看拓扑图、同步速率及进度。
2.  <strong>执行一致性校验</strong>：
    *   使用命令行工具触发校验任务。
    *   选择“快照比对”或“MD5 模式”进行全量或增量校验。
3.  <strong>自动修复</strong>：若校验发现差异，KFS 支持自动修复差异数据，确保目标端与源端一致。

⚠️ <strong>警告</strong>：校验任务可能会消耗较多 I/O 资源，建议在业务低峰期执行。

## 5. 常见问题与最佳实践

### 5.1 高频问题排查

<strong>Q: KFS 默认的管理端口和 KUFL 端口分别是多少？如果修改了 HA 集群节点端口，需要注意什么？</strong>
A: RMI 默认 11000，KUFL 默认 3112。HA 集群节点端口在 `config.properties` 中配置，需确保集群内所有节点配置一致且防火墙放行，示例中使用 8081 端口。

<strong>Q: 从 MySQL 同步数据到 Oracle 时，出现乱码或解析错误怎么办？</strong>
A: 在配置文件中开启 `enable-heterogeneous-master=true` 参数，以解决异构数据库间的解析兼容性问题。

<strong>Q: 如何验证 KFS 同步链路是否正常，数据是否一致？</strong>
A: 通过可视化管控平台查看同步状态和速率；使用命令行或图形化工具进行数据一致性校验（支持 MD5 和快照比对），并支持自动修复差异数据。

<strong>Q: KFS 支持哪些异构数据库组合？源端和目标端限制一样吗？</strong>
A: 支持广泛组合，包括 Oracle, MySQL, MariaDB, SQL Server, KingbaseES, 国产数据库, DB2, Kafka, Greenplum, PostgreSQL 等。源端和目标端支持列表略有不同（如源端支持 SQL Server 2022，目标端最高支持 2019），需参考具体支持矩阵。

<strong>Q: 如果同步过程中节点故障重启，数据会丢失吗？</strong>
A: 不会。KFS 支持断点续传，节点故障重启后可自动恢复同步，且以事务为单位保证交易完整性和一致性。

### 5.2 运维最佳实践

💡 <strong>建议</strong>：
1.  <strong>定期校验</strong>：建议每周执行一次精简模式或 MD5 校验，及时发现并修复数据差异。
2.  <strong>监控心跳</strong>：密切关注 HA 集群节点的心跳状态，确保未达到半数节点在线时不强行切换，避免脑裂。
3.  <strong>日志归档</strong>：定期归档 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，以便排查历史问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
