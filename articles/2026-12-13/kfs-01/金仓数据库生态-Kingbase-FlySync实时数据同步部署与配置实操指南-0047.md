# 金仓数据库生态｜Kingbase FlySync实时数据同步部署与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/780027cc-0583-4d2e-8f77-d0d966ad0e37.webp)

本文旨在为DBA和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操部署指南。KFS是一款基于物理日志解析技术的异构数据同步工具，支持多种主流关系型数据库与金仓数据库之间的高性能实时同步。通过本文，读者可以掌握从环境准备、安装部署到链路配置及故障排查的完整流程，确保在异构数据源之间实现<strong>最小50ms延迟</strong>的实时数据同步，满足同城/异地灾备及数据平滑迁移的业务需求。

## 1. 操作目标

### 1.1 场景说明
KFS的核心价值在于解决异构数据库之间的数据实时同步问题。通过解析源端数据库的物理日志（如MySQL的redolog或Oracle的Logminer），KFS能够识别数据的增量变化，并通过KUFL加密跟踪文件进行端到端传输。这种机制不仅支持<strong>增量同步</strong>，还具备断点续传能力，确保在网络抖动或节点故障后，数据能够自动恢复并保持一致性。

### 1.2 适用环境
- <strong>源端数据库</strong>：支持多种主流关系型数据库（如MySQL、Oracle等）。
- <strong>目标端数据库</strong>：KingbaseES（KES）及其他兼容数据库。
- <strong>操作系统</strong>：Linux或Windows平台。
- <strong>网络环境</strong>：源端与目标端之间需保持网络连通，且防火墙需开放KFS所需的服务端口。

## 2. 环境准备

### 2.1 系统与环境要求
KFS支持分离部署和集中部署模式。在部署前，请确保服务器满足以下基础条件：
- <strong>CPU/内存</strong>：KFS对源系统CPU占用率通常控制在较低水平（建议预留充足资源以应对峰值同步压力）。
- <strong>磁盘空间</strong>：需预留足够空间用于存放KUFL跟踪文件、日志文件及临时数据。
- <strong>网络带宽</strong>：根据数据增量大小规划带宽，确保同步链路稳定。

### 2.2 前置检查清单
在正式安装前，请完成以下检查：
1. <strong>源端归档模式</strong>：确保源数据库已开启归档模式，并配置了足够的日志解析权限。
2. <strong>目标端用户权限</strong>：在目标端创建用于同步的用户，并授予相应的Schema写入权限。
3. <strong>端口连通性</strong>：确认源端与目标端之间的网络端口（如RMI端口、KUFL端口、管控平台端口等）未被占用且可互通。

### 2.3 资源预留建议
建议在生产环境部署前进行小规模压测，以确认实际资源占用情况。KFS支持多处理器、多线程并行解析与入库，可根据数据量合理分配线程资源。

## 3. 安装部署

### 3.1 下载与解压
1. 从官方渠道获取KFS安装包。
2. 在目标服务器上使用解压工具解压安装包。
3. 将解压后的目录移动到指定的安装路径（如 `/opt/kfs/install`）。

### 3.2 服务初始化与启动
1. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件，配置源端和目标端的连接信息。
2. <strong>校验配置</strong>：执行 `fspm validate` 命令校验配置文件语法。
3. <strong>安装服务</strong>：执行 `fspm install` 命令安装KFS服务。
4. <strong>部署License</strong>：将 `license.dat` 文件复制到安装目录。
5. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

### 3.3 验证服务状态
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 命令，检查服务状态。
<strong>预期结果</strong>：服务状态应显示为 `state: ONLINE`，表示服务已成功启动并准备就绪。

## 4. 配置步骤

### 4.1 创建同步链路（Link）
在 `flysync.ini` 中定义源端和目标端的连接信息。KFS通过配置文件中的 `[defaults]` 段管理全局参数，并通过 `[mysql_master]` 和 `[kes_slave]` 等段定义具体的同步角色。

### 4.2 配置源端（Extractor）
源端负责解析物理日志。以MySQL为例，配置示例如下：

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>注意</strong>：`repl_auto_recovery_*` 参数为恢复参数示例值，实际生产中可根据业务容忍度调整。

### 4.3 配置目标端（Loader）
目标端负责接收并写入数据。以KES为例，配置示例如下：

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

### 4.4 启动同步任务
配置完成后，重启KFS服务使配置生效。
<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务进入在线状态。

## 5. 验证测试

### 5.1 基础连通性验证
在源端插入一条测试数据，观察目标端是否能在短时间内同步到该数据。
<strong>预期结果</strong>：目标端应能查询到刚插入的测试数据。

### 5.2 数据一致性校验
KFS提供数据一致性保障机制。可通过管控平台查看同步成功率及数据量变化趋势。
<strong>验证方法</strong>：检查管控平台上的“同步记录审计”日志，确认无异常报错。

### 5.3 延迟与性能监控
KFS企业版支持<strong>最小数据同步延迟50ms</strong>。通过可视化管控平台，可以实时查看同步速度、延迟时间（TOP10列表）及成功率。
<strong>监控要点</strong>：重点关注 `appliedLatency` 指标，确保其保持在合理范围内。

## 6. 常见问题

### Q: KFS支持哪些异构数据源之间的实时同步？
A: KFS支持广泛的异构数据源，包括但不限于MySQL、Oracle、Kingbase等。具体支持矩阵请参考官方最新兼容性列表，通常支持主流关系型数据库的物理日志解析。

### Q: 部署KFS对源端数据库的性能影响有多大？
A: KFS通过物理日志解析技术，对源系统CPU占用率通常控制在5%以内。极限同步性能支持单个数据源日增归档量≤5TB。建议在生产环境部署前进行小规模压测以确认资源占用。

### Q: 如果同步过程中源端数据库重启或网络中断，数据会丢失吗？
A: 不会。KFS支持断点续传和同步软件故障自动恢复。它会记录同步位点（SCN/LSN），在故障恢复后从断点继续同步，确保数据一致性。

### Q: 如何监控实时同步的延迟情况？
A: 可以通过KFS提供的可视化管控平台查看。平台支持查看实时同步速度、延迟时间（含TOP10列表）、成功率及数据量变化趋势。企业版目标延迟为最小50ms。

### Q: KFS是集中部署还是分离部署更好？
A: 两者均支持。集中部署适合运维统一、资源集中管理的场景；分离部署适合源端和目标端距离较远、网络隔离或资源独立的场景。建议根据实际网络拓扑和管理需求选择。

## 7. 最佳实践

### 7.1 高可用配置建议
KFS支持高可用集群部署。通过配置 `repl_ha_cluster_mode=true` 及相关的HA集群参数，可以实现主备切换和自动故障恢复。
<strong>💡 建议</strong>：在HA配置中，确保至少有两台物理节点加一个虚拟节点，以保证仲裁机制的有效性。

### 7.2 性能调优参数
根据数据量大小，合理调整 `repl_auto_recovery_max_attempts` 等恢复参数，以平衡恢复速度与资源消耗。
<strong>💡 建议</strong>：对于大表同步，建议启用多线程并行解析，以提升入库效率。

### 7.3 监控与审计规范
启用KFS的同步记录审计功能，定期审查同步日志，及时发现并处理潜在的数据不一致问题。
<strong>💡 建议</strong>：将KFS管控平台集成到现有的运维监控系统中，实现统一的告警管理。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
