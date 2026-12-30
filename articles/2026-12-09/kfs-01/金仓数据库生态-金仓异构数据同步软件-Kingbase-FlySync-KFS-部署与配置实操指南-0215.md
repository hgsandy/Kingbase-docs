# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync（KFS）部署与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5ba5e4b9-e614-47da-9e56-b6957087fbdc.webp)

本文旨在为已采购金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的 DBA 和运维工程师提供一份从 0 到 1 的部署与配置实操指南。KFS 是一款面向异构数据源的实时数据同步软件，独立于数据库运行，不承载业务数据存储与查询，与 KingbaseES（KES）互补。本文重点解决“如何安装”、“关键参数怎么配”以及“如何验证同步是否成功”等核心问题，适用于异地容灾、数据集中共享、云迁移及负载均衡等场景。

操作目标：完成 KFS 管控平台与同步引擎的安装，配置源端（如 Oracle/MySQL）到目标端（如 KingbaseES）的异构同步链路，并通过可视化监控看板验证数据同步的实时性与一致性。

适用环境：Linux 操作系统（CentOS 7/8, Ubuntu 18.04/20.04 等），JDK 1.8+。生产环境建议部署在独立服务器上，以避免同步进程与源/目标数据库争抢资源，确保同步进程对源系统 CPU 占用率在 5% 以内。

## 1. 操作目标与环境准备

### 1.1 本文适用场景与环境要求

KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的异构数据同步。其核心优势在于基于增量日志解析技术（KUFL），实现亚秒级同步延迟，并具备断点续传、数据校验及高可用特性。企业版具备高性能与细粒度控制能力，最小数据同步延迟可达 50ms，单个数据源日增归档处理能力可达 5TB。

在开始部署前，请确认服务器环境满足以下要求：
- <strong>操作系统</strong>：支持主流 Linux 发行版，需确保时区设置一致（建议全部设置为 UTC 或统一时区）。
- <strong>Java 环境</strong>：安装 JDK 1.8 或更高版本。
- <strong>资源规划</strong>：KFS 同步进程对源系统 CPU 占用率控制在 5% 以内，建议独立部署以避免资源争抢。

### 1.2 前置检查清单

在正式安装前，请完成以下检查，确保网络连通性与权限合规：
1. <strong>网络连通性</strong>：确认管控节点、同步节点以及源/目标数据库之间的端口通畅。
2. <strong>权限检查</strong>：运维账号需具备 sudo 权限；数据库账号需具备 DDL/DML 权限及日志读取权限。
3. <strong>依赖项检查</strong>：确认 JDK 环境已配置，且各节点时间同步正常。

## 2. 安装部署实操

KFS 的安装链路遵循标准命令行形态：解压安装包 → 配置 → 验证 → 安装 → 启动。请严格按照以下步骤执行。

### 2.1 同步引擎安装（核心步骤）

同步引擎是 KFS 的核心组件，负责数据的抽取、转换和加载。请在需要同步的每个节点上执行以下操作。

<strong>步骤 1：解压安装包</strong>
将安装包解压至指定目录，例如 `/opt/kfs/`。

<strong>步骤 2：配置 flysync.ini</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 配置的核心，必须包含 `[defaults]`、源端服务段（如 `[mysql_master]`）和目标端服务段（如 `[kes_slave]`）。

⚠️ <strong>警告</strong>：配置文件中涉及密码等敏感信息，请妥善保管。`<占位符>` 处需替换为实际数据库密码。

```ini
# 示例配置片段，请根据实际环境修改 IP 和端口
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置示例，需确保 local 和 master 列表正确区分源端和目标端集群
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
# 过滤规则示例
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

<strong>步骤 3：验证配置</strong>
执行 `fspm validate` 命令（整行不带参数）校验 `flysync.ini` 的语法和逻辑正确性。

<strong>步骤 4：执行安装</strong>
执行 `fspm install` 命令。该命令会自动更新 `profile-script` 中的环境变量，无需手动 `export` 任何 KFS 相关环境变量。

<strong>步骤 5：部署 License</strong>
将 `license.dat` 文件复制到 `install-directory` 目录下。

<strong>步骤 6：启动服务</strong>
执行 `replicator start` 启动同步引擎服务。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log` 和 `failure_record_file.log`。

### 2.2 管控平台安装

管控平台提供可视化监控与管理界面。

<strong>步骤</strong>：解压管控平台安装包，执行安装脚本（通常为 `install.sh` 或类似命令，具体参考对应版本手册）。
<strong>预期结果</strong>：服务启动，日志显示 "Control Center started successfully"。
<strong>验证方法</strong>：浏览器访问 `http://<IP>:8089`（默认管控平台端口，具体以实际配置为准），若能登录控制台即表示安装成功。

## 3. 关键配置步骤

### 3.1 源端配置

源端配置的核心是开启增量日志解析所需的日志功能。

- <strong>Oracle 源端</strong>：需开启强制归档日志，设置合理的保留策略，并配置 KUFL（加密跟踪文件）相关参数，确保 KFS 能无侵入式地解析日志。
- <strong>MySQL 源端</strong>：需开启 Binlog，设置 `binlog_format=ROW`，并确保 `binlog_row_image=FULL`，以捕获完整的行变更数据。
- <strong>KingbaseES/国产数据库源端</strong>：需开启 WAL 日志，配置归档路径，确保归档日志可被 KFS 读取。

⚠️ <strong>警告</strong>：修改源库参数（如 Oracle 的 `log_archive_dest` 或 MySQL 的 `my.cnf`）可能需重启实例或在线生效，操作前请务必备份配置文件并评估业务影响。

### 3.2 目标端配置

目标端配置主要涉及权限和对象兼容性。

1. <strong>创建同步账号</strong>：在目标库创建专用同步账号（如 `sync_user`），赋予 DDL 和 DML 权限。
2. <strong>字符集兼容</strong>：确保目标库字符集与源库兼容，或在 KFS 中配置字符集转换规则。
3. <strong>DDL 支持</strong>：若需同步表结构变更，需开启目标库的 DDL 同步支持（如 Oracle 的 DDL 同步开关）。

### 3.3 同步链路配置

在管控平台创建“同步项目”，添加源端和目标端连接，配置同步对象。

<strong>关键参数配置</strong>：
- <strong>同步模式</strong>：选择“实时同步”（基于日志）或“全量+增量”。
- <strong>映射规则</strong>：配置表名映射、列名映射及大小写转换，解决异构数据库对象命名差异。
- <strong>过滤规则</strong>：通过 `property=replicator.filter.replicate.do` 等参数指定同步范围，排除不需要同步的表或用户操作。

<strong>💡 建议</strong>：在生产环境首次同步前，建议先进行小范围数据表的同步测试，验证映射规则和过滤逻辑是否符合预期。

## 4. 验证测试

### 4.1 链路连通性验证

在管控平台点击“测试连接”，检查源/目标库连接状态。
<strong>预期结果</strong>：显示“连接成功”。

### 4.2 全量数据加载验证

启动全量同步任务，观察控制台“进度条”及日志。
<strong>验证方法</strong>：对比源端与目标端的记录数（`Count(*)`），确保数据总量一致。同时监控同步进程 CPU 占用率，确保在 5% 以内（企业版指标）。

### 4.3 增量同步与一致性校验

在源端插入/更新/删除测试数据，观察目标端延迟。
<strong>验证方法</strong>：
1. <strong>延迟观察</strong>：KFS 基于增量日志解析，应实现亚秒级同步。
2. <strong>一致性校验</strong>：使用 KFS 内置的“一致性校验”工具，执行校验任务，查看报告是否无差异。支持手动、定时或周期校验。
3. <strong>断点续传验证</strong>：手动停止同步进程，模拟故障后重启，观察是否从断点继续而非重新开始。

## 5. 常见问题与解决方案

### Q: KFS 支持哪些数据库作为源端和目标端？
A: KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括 Oracle、MySQL、KingbaseES、国产数据库、DB2、PostgreSQL、SQL Server 等 20 多种数据源，可实现异构平台间的双向或单向同步。

### Q: 部署 KFS 需要开启源库的哪些日志功能？
A: 需根据源库类型开启相应日志。Oracle 需开启强制归档日志；MySQL 需开启 Binlog 并设置为 ROW 格式；KingbaseES/国产数据库需开启 WAL 日志并配置归档路径。

### Q: 如何验证 KFS 同步的数据一致性？
A: 可通过 KFS 内置的一致性校验工具进行自动校验，支持 I/D/U 标记场景下的修复。也可通过对比源端和目标端的记录数及关键字段值进行手动验证。

### Q: KFS 在企业版下有哪些性能优势？
A: 企业版具备高性能与细粒度控制能力，最小数据同步延迟可达 50ms，单个数据源日增归档处理能力可达 5TB，且同步进程对源系统 CPU 占用率控制在 5% 以内。

### Q: 同步过程中出现中断，KFS 支持断点续传吗？
A: 支持。KFS 具备断点续传特性，在数据库重启、主备切换或软件故障后，同步任务可从断点处继续执行，无需重新全量同步。

## 6. 最佳实践

### 6.1 监控与告警
启用可视化监控看板，重点关注拓扑状态、同步速率、队列长度及同步延迟。配置 CPU、内存、同步延迟超过阈值时的告警，确保及时响应。

### 6.2 性能调优
- <strong>并行处理</strong>：根据数据量调整并行解析/入库的线程数。
- <strong>小事务合并</strong>：启用“小事务合并入库”特性，减少目标库的 I/O 压力。
- <strong>资源隔离</strong>：建议 KFS 部署在独立服务器，避免与源/目标库争抢资源。

### 6.3 高可用配置
生产环境务必配置 KFS 高可用集群。确保 HA 集群至少包含 2 台机器加 1 个虚拟节点，利用其自动恢复特性保障业务连续性。当节点故障时，集群能自动切换主节点，保证同步服务不中断。

<strong>💡 建议</strong>：在配置 HA 时，务必核对 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 的成员集合，确保源端和目标端集群节点不混淆，且达到半数节点在线时才会进行选主切换。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
