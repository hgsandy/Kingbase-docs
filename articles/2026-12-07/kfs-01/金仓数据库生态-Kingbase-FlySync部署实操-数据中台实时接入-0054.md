# 金仓数据库生态｜Kingbase FlySync部署实操：数据中台实时接入

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a4595e6d-6155-42d0-80d8-4d89562cdba5.webp)

本文档旨在为DBA和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的标准化部署指南。KFS是一款面向异构数据平台间实现实时、增量数据同步的软件，主要采用物理日志解析技术，支持多种同步拓扑结构，具备高容错、断点续传及数据一致性校验能力。

<strong>操作目标</strong>：完成KFS基础环境搭建，建立源端（如Oracle/MySQL）到目标端（如KingbaseES）的实时同步链路，并验证数据一致性。<strong>适用环境</strong>：Linux操作系统、已安装JDK 8+环境、网络互通的异构数据库集群。

## 1. 环境准备与前置检查

在部署KFS前，需确保源端与目标端的数据库环境满足同步要求。KFS支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库及云数据库，<strong>核心优势在于低延迟（企业版支持最小50ms延迟）及高容错（断点续传、支持集群切换）</strong>。

### 1.1 系统与环境要求
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, RedHat 7/8, Ubuntu 18.04+）。
- <strong>Java环境</strong>：需安装JDK 8或更高版本，确保`java`命令在系统PATH中可用。
- <strong>磁盘空间</strong>：KFS运行需预留足够空间用于日志及中间文件存储。

### 1.2 网络与端口规划
KFS包含管控平台、服务中心、比对服务等多个组件，需确保服务器间网络互通，并规划非冲突端口。<strong>管控平台、服务中心及比对服务的默认端口需根据实际部署环境进行规划，避免与现有服务冲突</strong>。

### 1.3 前置检查清单
1. <strong>源端数据库</strong>：
   - 开启归档日志模式。
   - 创建同步专用用户，赋予读取归档日志及系统视图的权限。
   - 若为Oracle，需确保无侵入式远程日志解析的网络可达性。
2. <strong>目标端数据库</strong>：
   - 创建同步专用用户，赋予DDL/DML执行权限。
   - 确保目标库字符集与源端兼容或已配置转换规则。

## 2. 安装部署流程

KFS作为独立的数据同步工具，需通过命令行进行安装与初始化。

### 2.1 解压与目录结构
将KFS安装包上传至服务器，并解压至指定目录。
```bash
# 假设安装包为 kfs_install.tar.gz
tar -zxvf kfs_install.tar.gz -C /opt/kfs/
cd /opt/kfs/
```
<strong>预期结果</strong>：解压后目录包含`bin`、`conf`、`lib`等标准子目录。

### 2.2 配置文件初始化
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了KFS的运行参数及数据源连接信息。

<strong>⚠️ 警告</strong>：配置文件中的密码等敏感信息需妥善保管，生产环境建议使用加密存储或环境变量注入。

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

### 2.3 服务安装与启动
执行以下命令完成服务安装并启动核心服务。

```bash
# 1. 校验配置文件
fspm validate

# 2. 安装服务
fspm install

# 3. 复制许可证文件（如有）
cp license.dat /opt/kfs/install/

# 4. 启动同步服务
replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件。

## 3. 配置步骤详解

KFS的配置核心在于定义数据源、同步拓扑及过滤规则。

### 3.1 数据源注册
在 `flysync.ini` 中，通过 `[mysql_master]` 和 `[kes_slave]` 等段定义源端与目标端。
- <strong>role</strong>：定义角色，`master` 为源端，`slave` 为目标端。
- <strong>replication-host/port/user/password</strong>：填写目标数据库的连接信息。
- <strong>datasource-type</strong>：指定数据库类型（如 `mysql`, `kingbase`, `oracle` 等）。

### 3.2 同步链路配置
#### 3.2.1 捕获配置（Extractor）
源端通过解析物理日志捕获变更数据。
- <strong>kufl-port</strong>：KUFL中间文件存储端口，用于源端与目标端间的数据传输。
- <strong>property=replicator.filter.replicate.do</strong>：<strong>关键参数</strong>，用于指定同步范围。默认解析所有表对象，可通过此参数过滤。例如 `flysync.*` 表示仅同步 `flysync` 库下的所有表。

#### 3.2.2 投递配置（Replicator）
目标端接收并应用变更数据。
- <strong>master</strong>：指向源端IP。
- <strong>master-kufl-port</strong>：指向源端的KUFL端口。

### 3.3 关键参数调优
针对<strong>数据中台实时数据接入</strong>场景，需关注延迟与资源占用。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts=30`（示例值，默认30次），`repl_auto_recovery_delay_interval=60s`（示例值，默认60秒），`repl_auto_recovery_reset_interval=300s`（示例值，默认300秒）。这些参数控制服务中断后的自动恢复行为。
- <strong>资源配额</strong>：KFS支持资源配额管理，官方标准是同步进程对源系统的CPU占用率控制在5%以内。可通过调整并发线程数及启用数据传输压缩来优化。

## 4. 验证测试

部署完成后，必须进行链路验证，确保数据实时、准确同步。

### 4.1 链路状态检查
通过管控平台或CLI检查进程状态。
```bash
fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令执行后，捕获（Extractor）和投递（Replicator）进程状态均为 `state: ONLINE`。

### 4.2 数据一致性验证
1. <strong>全量比对</strong>：使用KFS内置的一致性比对工具，对源端和目标端的历史数据进行校验。
2. <strong>增量验证</strong>：
   - 在源端插入测试数据。
   - 观察目标端数据到达时间，<strong>企业版支持最小50ms延迟</strong>，可根据实际网络环境评估。
   - 检查 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在预期范围内。

### 4.3 容错与断点续传验证
- <strong>模拟中断</strong>：停止KFS服务或重启源/目标数据库。
- <strong>恢复测试</strong>：重新启动KFS服务。
- <strong>验证结果</strong>：KFS具备高容错能力，支持断点续传。服务恢复后，应从断点处继续同步，无需全量重传，且数据一致性得以保证。

## 5. 常见问题与最佳实践

### Q: KFS是否支持从Oracle到KingbaseES的实时同步？
A: 支持。KFS支持Oracle到KingbaseES的异构数据同步，并支持Oracle无侵入式远程日志解析，减少对生产库影响。

### Q: 如何配置KFS只同步特定表的数据？
A: 通过参数 `property=replicator.filter.replicate.do` 指定。例如 `flysync.*` 表示只同步 `flysync` 库下的所有表。

### Q: KFS在高负载下对源数据库的性能影响？
A: KFS支持资源配额，同步进程对源系统CPU占用率控制在5%以内。支持数据传输压缩和KUFL中间文件存储，降低源库压力。

### Q: 服务中断后数据会丢失吗？
A: 不会。KFS支持断点续传，即使在数据库重启或主备集群切换后，也能从断点处继续同步。

### 💡 建议：生产环境部署
1. <strong>集群模式</strong>：建议采用HA集群部署，利用 `repl_ha_cluster_mode=true` 实现高可用。
2. <strong>监控审计</strong>：开启同步记录审计，监控同步延迟与吞吐量，确保数据流转可统计。
3. <strong>日志管理</strong>：定期清理 `fsrepsvc.log`、`failure_record_file.log` 等日志文件，避免磁盘占满。

通过上述步骤，您可以快速构建稳定、高效的<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>数据中台实时接入链路，实现异构数据源的无缝集成与实时共享。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
