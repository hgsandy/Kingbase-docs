# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南

本文档旨在为已采购[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）的 DBA 和运维工程师提供一份标准化的部署与配置指南。KFS 是一款面向异构数据平台的实时数据同步工具，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的数据实时复制。通过解析源端物理日志，KFS 能够保证数据不丢失、状态可监控、流转数据量可统计，并具备断点续传、数据一致性比对与修复能力。本文以 <strong>MySQL 源端迁移至 KingbaseES 目标端</strong> 为例，展示从环境准备到链路验证的全流程操作，确保读者“跟着做就能跑通”。

## 操作目标

本指南的操作目标是完成 KFS 基础环境的搭建、核心服务的安装以及基本同步链路的配置。适用环境包括：
- <strong>源端</strong>：支持多种主流关系型数据库（如 MySQL、Oracle 等）。
- <strong>目标端</strong>：金仓数据库 KingbaseES（KES），默认版本为 V9。
- <strong>管控层</strong>：KFS 管控平台，用于可视化监控同步拓扑、状态及性能指标。

<strong>预期结果</strong>：成功启动 KFS 服务，管控平台可访问，源端与目标端之间的同步链路建立，数据能够实时同步。

## 环境准备

在开始安装前，请确认服务器满足以下基础条件。KFS 支持多种 CPU 架构（如 X86_64、飞腾、龙芯等）及主流操作系统。

<strong>关键配置要求</strong>：
- <strong>端口规划</strong>：确保防火墙或安全组开放以下端口，避免服务启动失败。
  - <strong>RMI/JMX 通信端口</strong>：默认 <strong>11000</strong>（用于组件间通信）。
  - <strong>KUFL 端口</strong>：默认 <strong>3112</strong>（用于日志解析）。
  - <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
  - <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
  - <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

- <strong>资源建议</strong>：虽然具体内存阈值需根据实际数据量评估，但建议至少预留足够的内存以支持日志解析缓存。对于增量同步场景，1C2G 环境可支持约 文档给出的吞吐口径/天的增量同步能力；全量搬迁能力对外口径为 文档给出的全量搬迁口径，具体性能受网络带宽和磁盘 IO 影响。

## 安装部署

请在使用 KFS 的用户目录下执行以下操作。

### 步骤1：解压安装包

将 KFS 安装包解压至指定目录。

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/
```

### 步骤2：初始化配置

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置文件，所有服务参数均在此定义。

<strong>预期结果</strong>：生成 `flysync.ini` 文件。

### 步骤3：校验配置

使用 `fspm` 工具校验配置文件语法。

```bash
# 进入安装目录
cd /opt/kfs/install

# 执行校验，整行不带参数
fspm validate
```

<strong>验证方法</strong>：执行后应看到 `Validation passed` 或类似成功提示。若失败，请检查 `flysync.ini` 中的拼写及路径。

### 步骤4：安装服务

```bash
# 执行安装
fspm install
```

<strong>预期结果</strong>：KFS 基础服务安装完成，环境变量自动写入 `~/.bash_profile`。

### 步骤5：部署 License

将获取的 `license.dat` 文件复制到安装目录。

```bash
cp license.dat /opt/kfs/install/
```

### 步骤6：启动服务

```bash
# 启动 Replicator 服务
replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，确认输出中包含 `state: ONLINE`。

⚠️ <strong>警告</strong>：不要使用 `start.sh` 或手动设置 `KFS_HOME`、`RMI_PORT` 等环境变量。KFS 配置统一写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 自动更新 profile-script。

## 配置步骤

KFS 的配置核心在于 `flysync.ini`。以下是一个典型的异构同步配置模板，包含源端（MySQL）和目标端（KES）的定义。

### 1. 全局默认配置

在 `[defaults]` 段中配置基础路径和 HA 集群信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式开关
repl_ha_cluster_mode=true
# 目标端集群 ID
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群节点列表（示例）
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群 ID
repl_ha_master_cluster_group_id=kfsha_source
# 源端集群节点列表（示例）
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

### 2. 源端配置（MySQL Master）

定义源端数据库连接及同步过滤规则。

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
# 指定 MySQL 配置文件路径
datasource-mysql-conf=/etc/my.cnf
# 启用异构主库支持
enable-heterogeneous-master=true
# 同步范围过滤：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 提取器服务 ID
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值（实际默认值见下文 FAQ）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键信息</strong>：`property=replicator.filter.replicate.do` 用于控制同步范围，例如 `flysync.*` 表示同步该库下所有表的 DML 操作。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3. 目标端配置（KES Slave）

定义目标端 KES 数据库连接。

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

## 验证测试

配置完成后，需通过以下步骤验证同步链路及数据一致性。

### 1. 服务状态验证

```bash
fsrepctl services
```

<strong>预期结果</strong>：所有服务状态显示为 `state: ONLINE`。若出现 `ERROR`，请检查 `fsrepsvc.log` 和 `failure_record_file.log`。

### 2. 同步延迟与进度验证

通过管控平台或命令行查看同步指标。

```bash
# 查看同步应用状态
fsrepctl status
```

<strong>预期结果</strong>：
- 看到 `appliedLastSeqno` 持续增长。
- `appliedLatency`（延迟时间）保持在较低水平。
- 管控平台可视化看板显示 <strong>实时同步速度</strong> 和 <strong>同步成功率</strong> 正常。

### 3. 数据一致性比对

KFS 支持[数据一致性比对和修复](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)。在同步稳定后，可执行比对任务验证源端与目标端数据是否一致。

⚠️ <strong>警告</strong>：比对操作可能产生一定的系统负载，建议在业务低峰期执行。

## 常见问题

### Q：恢复参数默认值是多少？
<strong>A</strong>：默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值（如 100/10s/300s）仅为示例值，配置时请注意区分。

### Q：HA 集群节点数量不足怎么办？
<strong>A</strong>：HA 至少需要 2 台机器加 1 个虚拟节点。虚拟节点（如 `DB_HOST:-1::0`）只参与仲裁，不承载同步。若未达到半数节点在线，HA 不会进行选主切换，同步将暂停直至节点恢复。

### Q：如何修改默认端口？
<strong>A</strong>：在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 等参数，或在 `[mysql_master]` / `[kes_slave]` 段中修改 `kufl-port` 及数据库连接端口。修改后需重启服务。

### Q：同步中断后数据会丢失吗？
<strong>A</strong>：KFS 支持断点续传。当网络恢复后，KFS 会从最后成功提交的序列号继续同步，保证数据不丢失。

### Q：如何查看历史同步数据量？
<strong>A</strong>：通过 KFS 企业版管控平台可视化监控看板，可查看历史同步数据量、日均同步量、今日/昨日累计同步量、最大延迟时间及数据量等指标。

## 最佳实践

💡 <strong>建议</strong>：
1. <strong>配置监控告警</strong>：在管控平台配置同步延迟和失败率的告警阈值，确保故障第一时间被发现。
2. <strong>定期一致性校验</strong>：对于关键业务数据，建议定期执行数据一致性比对任务，并启用自动修复功能，确保源端与目标端数据严格一致。
3. <strong>HA 集群规划</strong>：在配置 HA 时，确保 `repl_ha_local_cluster_server_lists`（目标端）和 `repl_ha_master_cluster_server_lists`（源端）列出的节点集合完全一致，且源端和目标端集群不得混列。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
