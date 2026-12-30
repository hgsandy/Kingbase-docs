# 金仓数据库生态｜Kingbase FlySync 实时数据同步部署与配置实操指南：操作目标

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3caf0fc1-a757-41a4-b7e8-94f0fb166bdd.webp)

本文档旨在为已采购 <strong>电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）</strong> 的 DBA 和运维工程师提供一套完整的部署与配置实操指南。KFS 是一款基于物理日志解析技术[的异构数据](https://www.kingbase.com.cn/product/details_552_584.html)同步软件，对标 Oracle GoldenGate，支持实时增量数据同步、断点续传、数据一致性比对及多种拓扑结构。

本指南覆盖[从环境准备](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)、安装部署、核心配置到链路验证的全流程。通过本指南，您将能够搭建起支持<strong>同城/异地灾备</strong>、<strong>数据库平滑迁移/升级</strong>等场景的实时同步链路。KFS 独立于数据库运行，不承载业务数据存储与查询，与 KingbaseES 互补，确保数据在异构源之间大规模增量数据的任意方向流转。

## 1. 操作目标

### 1.1 适用场景与目标
本操作指南的核心目标是实现源端数据库到目标端数据库的<strong>实时增量数据同步</strong>。KFS 适用于以下典型场景：
- <strong>同城/异地灾备</strong>：保证核心业务数据在两地间的实时一致性。
- <strong>数据库平滑迁移/升级</strong>：在不停机或低停机时间窗口内，完成数据从旧版本或异构库向金仓数据库的迁移。
- <strong>数据集中共享与分发</strong>：将分散在各个业务库中的数据实时汇聚到数据仓库或分析平台。
- <strong>应用上云迁移</strong>：支持本地数据中心到云数据库的实时同步。

### 1.2 版本与环境说明
- <strong>产品定位</strong>：KFS 是数据同步工具。
- <strong>版本兼容性</strong>：具体支持的源端（如多种主流关系型数据库、开源数据库）和目标端详细版本列表需参考官方最新版技术资料，本文不列出具体的版本号，请务必在实施前查阅官方文档确认兼容性。
- <strong>环境要求</strong>：KFS 支持分离部署和集中部署。若采用 redo 方式同步或特定兼容模式，需采取集中部署；Oracle 离线日志解析场景下，支持 KFS 与数据库部署在不同机器上（通过 NFS 等共享日志）。

## 2. 环境准备

### 2.1 系统要求与依赖项
KFS 基于物理日志解析技术，需要确保源端数据库已开启必要的日志模式：
- <strong>Oracle</strong>：需开启 Archive Log 模式，并配置 Logminer 所需参数。
- <strong>MySQL</strong>：需开启 Binlog，且格式为 ROW。
- <strong>KingbaseES</strong>：需确保 WAL 日志完整可用。

系统层面需满足基本的 Linux 环境要求，并预留足够的磁盘空间用于存储 KUFL（加密跟踪文件）文件和日志。

### 2.2 前置检查清单
在启动安装前，请完成以下检查：
1. <strong>网络连通性</strong>：确保 KFS 服务器与源/目标数据库服务器之间网络互通，特别是 <strong>KUFL 端口</strong> 和 <strong>RMI 端口</strong>。
2. <strong>磁盘空间</strong>：检查用于存放 KUFL 文件的磁盘分区剩余空间，确保能容纳至少 24 小时的增量数据。
3. <strong>用户权限</strong>：确保安装用户具有对安装目录的读写权限，以及源端数据库的只读同步账号权限。

### 2.3 端口规划与网络检查
KFS 涉及多个组件端口，规划时需避免冲突。根据官方默认值，关键端口如下：
- <strong>RMI 端口</strong>：默认 `11000`（用于服务间通信）。
- <strong>KUFL 端口</strong>：默认 `3112`（用于增量数据传输）。
- <strong>管控平台</strong>：默认 `8089`。
- <strong>服务中心</strong>：默认 `8090`。
- <strong>比对服务</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：请勿将 `8088` 误写为默认管控端口，官方依据中无此默认值。若需自定义端口，请在配置文件中明确指定，并确保防火墙放行。

## 3. 安装部署

### 3.1 解压与目录结构
1. 将 KFS 安装包上传至服务器指定目录。
2. 解压安装包，生成安装目录（例如 `/opt/kfs/install`）。
3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

### 3.2 启动 KFS 服务
KFS 的安装与启动遵循标准命令行形态，请按顺序执行：

1. <strong>校验配置</strong>：
   执行 `fspm validate` 命令（整行不带参数），校验 `flysync.ini` 的语法正确性。

2. <strong>安装服务</strong>：
   执行 `fspm install` 命令，将服务注册到系统。

3. <strong>部署 License</strong>：
   将 `license.dat` 文件复制到安装目录（`install-directory`）。

4. <strong>启动服务</strong>：
   执行 `replicator start` 启动同步服务。

### 3.3 验证服务状态
启动后，需验证服务是否正常运行。

<strong>预期结果</strong>：服务状态显示为 `ONLINE`。

<strong>验证方法</strong>：
使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 命令查看状态。
```bash
fsrepctl services
```
输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

## 4. 配置步骤

### 4.1 全局参数配置
在 `flysync.ini` 的 `[defaults]` 段中，需配置基础运行参数。以下是关键配置项示例：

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
```
<strong>注意</strong>：HA（高可用）配置中，`repl_ha_local_cluster_*` 用于目标端集群，`repl_ha_master_cluster_*` 用于源端集群，两者不得混列。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。

### 4.2 同步链路配置（抽取与投递）
配置源端（Master）和目标端（Slave）的同步链路。KFS 通过解析源端物理日志（如 MySQL redolog、Oracle Logminer）识别增量数据，并通过 KUFL 文件传输。

<strong>源端配置示例（MySQL Master）</strong>：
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

<strong>目标端配置示例（Kingbase Slave）</strong>：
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
<strong>关键点</strong>：
- `repl_auto_recovery_*` 参数定义了故障自动恢复的默认值：最大尝试次数 `30`，延迟间隔 `60s`，重置间隔 `300s`。这些是手册示例值，实际生产环境可根据业务容忍度调整。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.3 数据一致性校验配置
KFS 支持数据一致性比对和修复，保证端到端的事务级数据完整性。在配置文件中，通过启用比对服务来实现。

<strong>最佳实践</strong>：建议在非业务高峰期进行全量一致性比对，以确保数据完整性。

## 5. 验证测试

### 5.1 服务连通性验证
<strong>预期结果</strong>：所有服务状态为 `ONLINE`，端口监听正常。

<strong>验证方法</strong>：
1. 检查端口监听：
   ```bash
   netstat -tlnp | grep -E '11000|3112|8089|8090|8091'
   ```
2. 检查服务状态：
   ```bash
   fsrepctl services
   ```
   确保输出中包含 `state: ONLINE`。

### 5.2 同步链路功能验证
启动同步任务后，观察同步状态和延迟。

<strong>预期结果</strong>：同步状态稳定，延迟保持在毫秒级，数据量持续增长。

<strong>验证方法</strong>：
1. 在源端插入测试数据。
2. 在目标端查询是否实时出现。
3. 查看管控平台或命令行输出的 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围内（企业版最小延迟可达 <strong>50ms</strong>）。

### 5.3 数据一致性比对验证
执行一致性比对任务，验证数据是否一致。

<strong>预期结果</strong>：比对任务完成，无差异或差异已自动修复。

<strong>验证方法</strong>：
通过管控平台查看比对报告，或使用命令行触发比对任务。KFS 支持发现不一致时进行修复或记录日志，确保<strong>端到端的事务级数据完整性</strong>。

## 6. 常见问题

### Q: KFS 支持哪些具体的源端和目标端数据库版本？
A: KFS 支持异构数据同步，具体支持的版本列表需参考官方最新版技术资料。通常支持主流版本的 Oracle、MySQL、Kingbase 等多种主流数据库及数据源。由于具体版本列表未在此列出，请务必查阅官方文档确认兼容性。

### Q: KFS 的安装需要哪些系统依赖或前置条件？
A: KFS 基于物理日志解析，需要确保源端数据库已开启必要的日志模式（如 Oracle 的 Archive Log，MySQL 的 Binlog）。系统层面需满足基本的 Linux/Windows 环境要求，并预留足够的磁盘空间用于存储 KUFL 文件和日志。具体依赖项请参考官方安装手册。

### Q: 如何验证 KFS 安装成功且服务正常运行？
A: 安装完成后，启动 KFS 服务，通过命令行工具或可视化管控平台检查服务状态。验证方法包括：检查 rmi-port（默认 11000）和 kufl-port（默认 3112）是否监听正常；通过管控平台查看服务状态是否为“运行中”；尝试发起一个简单的同步测试任务，观察是否成功创建并运行。

### Q: KFS 的默认端口有哪些？如何修改？
A: KFS 默认 rmi-port 为 11000，kufl-port 为 3112。管控平台、服务中心等组件的默认端口需参考具体版本的配置文档（可能涉及 8089/8090/8091 等，需确认）。修改端口通常在 `flysync.ini` 中指定，修改后需重启服务生效。

### Q: KFS 如何实现数据一致性校验？
A: KFS 支持数据一致性比对和修复功能。在配置同步链路时，可启用一致性校验模块。该模块会定期或触发比对源端和目标端的数据，发现不一致时可根据配置进行修复或记录日志。建议在非业务高峰期进行全量一致性比对，以确保数据完整性。

## 7. 最佳实践

### 7.1 性能优化建议
KFS 的性能指标具有企业级保障：
- <strong>最小数据同步延迟</strong>：可达 <strong>50ms</strong>。
- <strong>极限同步性能</strong>：单个数据源日增归档量 <strong>≤5TB</strong>。
- <strong>资源占用</strong>：同步进程对源系统的 CPU 占用率在 <strong>5% 以内</strong>。

<strong>💡 建议</strong>：在生产环境中，建议持续监控源端数据库的 CPU 和 I/O 占用。若发现同步进程占用过高，可考虑增加 KUFL 文件的磁盘 IO 性能，或调整同步线程数。

### 7.2 高可用与监控建议
KFS 支持数据库重启后的断点续传、主备集群切换后的断点续传，以及同步软件故障自动恢复。

<strong>💡 建议</strong>：
1. <strong>配置 HA 拓扑</strong>：确保 HA 集群至少包含 2 台物理机器和 1 个虚拟节点（不参与选主，仅仲裁）。未达到半数节点在线时，HA 不会选主，避免脑裂。
2. <strong>监控告警</strong>：利用 KFS 统一可视化管控平台，配置同步速度、成功率、延迟时间的告警阈值。重点关注 `state: ERROR` 状态，以便快速定位故障。
3. <strong>日志保留</strong>：定期清理 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，避免磁盘写满。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
