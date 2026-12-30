# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync（KFS）实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2c7e1cd8-3528-4a16-9e08-34049f398dea.webp)

本文档旨在为数据库管理员（DBA）和运维工程师提供金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的标准化实操指南。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于异构数据源间的实时/增量同步、数据校验修复及高可用部署。通过本指南，读者将掌握从零开始搭建异构数据同步环境、配置同步链路及验证数据一致性的全流程操作。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作的核心目标是建立一条稳定、可靠的异构数据同步链路。KFS 基于物理日志解析技术，能够捕获源端数据库的变更日志并实时传输至目标端，确保数据一致性、状态可监控及断点续传。我们将以从 MySQL 源端同步至 KingbaseES 目标端为例，演示标准配置流程。

### 1.2 系统与环境要求
在开始安装前，请确保运行环境满足以下基础条件。虽然具体硬件推荐配置需结合现场业务负载评估，但通常建议部署 KFS 的服务节点具备独立的计算资源，以避免与业务数据库争抢资源。

<strong>⚠️ 警告</strong>：请勿将 KFS 服务与源端或目标端数据库实例部署在同一高负载进程中，以免因资源竞争导致同步延迟或数据库性能抖动。

### 1.3 前置检查清单
在解压安装包之前，请逐项确认以下环境依赖：
1.  <strong>操作系统兼容性</strong>：确认服务器操作系统版本在 KFS 支持范围内（通常为主流 Linux 发行版）。
2.  <strong>网络连通性</strong>：确保 KFS 管理节点、源端数据库、目标端数据库之间的网络互通。
3.  <strong>端口检查</strong>：确认以下默认端口未被占用：
    *   <strong>RMI 端口</strong>：默认 `11000`（用于服务间通信）。
    *   <strong>KUFL 端口</strong>：默认 `3112`（用于日志捕获）。
    *   <strong>管控平台端口</strong>：默认 `8089`。
    *   <strong>服务中心端口</strong>：默认 `8090`。
    *   <strong>比对服务端口</strong>：默认 `8091`。
    *   <strong>HA 示例端口</strong>：若启用高可用，需预留如 `8081` 等端口用于集群通信（具体以配置为准）。
4.  <strong>数据库权限</strong>：源端需具备读取物理日志的权限（如 Oracle 的 archive log 权限，MySQL 的 binlog 权限）；目标端需具备写入数据的权限。

## 2. 安装部署指南

### 2.1 软件包获取与解压
登录 KFS 服务器，使用安装用户（如 `kfsadmin`）执行解压操作。将安装包解压至安装用户的主目录 `$HOME` 下。

```bash
# 假设安装包名为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C $HOME
cd $HOME/flysync
```

### 2.2 安装 KFS 服务
KFS 的安装配置核心在于 `flysync.ini` 文件。请在 `$HOME` 下创建或编辑该文件，确保包含所有必要的服务段配置。

<strong>关键配置示例</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 注意：HA 相关配置需根据实际拓扑填写，此处仅为结构示意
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

<strong>⚠️ 警告</strong>：
1.  <strong>不要</strong> 手动 `export` 环境变量如 `KFS_HOME` 或 `RMI_PORT`，KFS 的配置由 `flysync.ini` 管理，安装脚本会自动更新 `profile-script`。
2.  <strong>不要</strong> 臆造 `start.sh` 或 `<安装包解压目录>/tools` 等路径，严格遵循解压后的目录结构。
3.  HA 配置中，`repl_ha_local_cluster_server_lists` 必须列出目标集群成员，`repl_ha_master_cluster_server_lists` 必须列出源集群成员，<strong>严禁混列</strong>。

执行安装命令：
```bash
./fspm install
```

### 2.3 验证安装状态
安装完成后，需复制 `license.dat` 至安装目录，并启动服务。

```bash
# 复制许可证文件
cp license.dat /opt/kfs/install/

# 启动服务
./replicator start
```

<strong>预期结果</strong>：服务启动后，通过以下命令检查服务状态，应看到 `state: ONLINE`。

```bash
./fsrepctl services
# 或
./fsrepctl -service <服务名> status
```

## 3. 配置步骤详解

### 3.1 源端与目标端连接配置
在 `flysync.ini` 中，`[mysql_master]` 段定义了源端连接信息，`[kes_slave]` 段定义了目标端连接信息。
*   <strong>源端</strong>：配置 `replication-host`、`replication-port` 及认证信息。确保 `datasource-type` 正确标识为 `mysql`。
*   <strong>目标端</strong>：配置 `replication-host`、`replication-port` 及认证信息。确保 `datasource-type` 正确标识为 `kingbase`。

### 3.2 同步链路拓扑配置
KFS 支持一对一、一对多、多对一及级联等多种拓扑结构。
*   <strong>一对一</strong>：配置一个源端对应一个目标端。
*   <strong>高可用（HA）配置</strong>：若需部署 HA，需在 `config.properties`（位于 HA 包 conf 目录）中配置 `groupId`、`nodeId` 和 `nodeLists`。
    *   `nodeId` 格式为 `IP:Port::Weight`。
    *   <strong>虚拟节点</strong>：若需参与仲裁但不承载同步，端口可设为 `-1`（如 `DB_HOST:-1::0`）。
    *   <strong>半数原则</strong>：HA 集群至少需 2 台机器 + 1 个虚拟节点。未达到半数节点在线时，不会进行主节点切换。

### 3.3 数据过滤与同步范围设置
默认情况下，KFS 可能同步所有对象。若需指定同步范围，需使用过滤参数。

<strong>关键配置</strong>：
```ini
property=replicator.filter.replicate.do=flysync.*
```
此参数控制同步的对象范围（如库、表）。`dbselector.db` 仅指定解析哪个逻辑库，并非同步开关，<strong>请勿混淆</strong>。

<strong>💡 建议</strong>：在生产环境中，务必通过 `property=replicator.filter.replicate.do` 精确指定需要同步的库表，避免不必要的数据传输和性能损耗。

## 4. 验证测试与监控

### 4.1 基础连通性验证
启动服务后，首先检查服务状态。
```bash
./fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令执行后，若服务在 60 秒内启动成功，将返回成功提示。若超时，请检查日志 `fsrepsvc.log`。

### 4.2 同步链路状态检查
通过命令行工具查看同步进度和延迟。

```bash
./fsrepctl status
```
<strong>关键指标</strong>：
*   <strong>state</strong>：必须为 `ONLINE`。若为 `OFFLINE` 或 `ERROR`，需立即排查。
*   <strong>appliedLastSeqno</strong>：该数值应持续增长，表示已应用的事务序列号。
*   <strong>appliedLatency</strong>：同步延迟，理想情况下应保持在亚秒级。

<strong>⚠️ 警告</strong>：不要使用 `running`、`active` 或 `UP` 等非标准状态词，KFS 官方状态仅为 `ONLINE`/`OFFLINE`/`ERROR`。

### 4.3 数据一致性校验
KFS 提供图形化界面和命令行工具进行数据校验。
1.  启动比对服务（默认端口 8091）。
2.  创建校验任务，选择 <strong>MD5 模式</strong> 或 <strong>全量校验</strong>。
3.  执行校验，系统会自动比对源端和目标端的数据。
4.  若发现差异，可使用 <strong>快照比对修复</strong> 功能，基于数据库快照定位差异并修复，避免冲突。

## 5. 常见问题与排查 (FAQ)

### Q：KFS 支持哪些版本的 Oracle 和 MySQL 作为源端？
A：KFS 支持广泛的异构数据源。源端支持 <strong>Oracle</strong> (10g/11g/12c/19c，支持 RAC/DataGuard)、<strong>MySQL</strong> (5.5.48/5.7/8.0，支持集群)、<strong>SQL Server</strong> (2008-2022，支持集群) 等多种主流数据库及数据源。具体版本兼容性建议联系厂商确认，以确保最佳支持。

### Q：默认情况下 KFS 使用的 RMI 端口和 KUFL 端口是多少？
A：默认 <strong>RMI 端口</strong> 为 `11000`，默认 <strong>KUFL 端口</strong> 为 `3112`。管控平台、服务中心和比对服务的默认端口分别为 `8089`、`8090` 和 `8091`。若环境中存在端口冲突，需在配置文件中自定义端口。

### Q：如何配置 KFS 以仅同步特定的数据库或表？
A：在 `flysync.ini` 的源端配置段中，使用 `property=replicator.filter.replicate.do` 参数指定同步范围。例如，`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有对象。请根据实际需求调整通配符或指定具体表名。

### Q：如果同步过程中出现数据不一致，KFS 提供哪些修复机制？
A：KFS 支持基于数据库快照的 <strong>数据一致性校验与修复</strong>。当校验发现差异时，系统可生成修复任务，基于快照定位差异数据并进行修复，同时避免同步冲突。建议定期执行校验任务，及时发现并处理数据不一致问题。

### Q：在进行 HA 高可用部署时，需要注意哪些关键配置？
A：HA 部署需满足以下硬约束：
1.  <strong>节点数量</strong>：至少 2 台物理机器 + 1 个虚拟节点（参与仲裁，不承载同步）。
2.  <strong>配置一致性</strong>：`flysync.ini` 中的 `repl_ha_local_cluster_server_lists`（目标集群）和 `repl_ha_master_cluster_server_lists`（源集群）必须与 `config.properties` 中的 `nodeLists` 成员集合完全一致，不得混列。
3.  <strong>选主逻辑</strong>：未达到半数节点在线时，HA 不会进行主节点切换。请确保集群节点数量满足半数以上在线的要求。

## 6. 最佳实践建议

<strong>💡 建议</strong>：
1.  <strong>定期校验</strong>：不要依赖实时同步的绝对一致性，建议每日或每周执行一次全量或增量数据校验，确保数据最终一致性。
2.  <strong>监控告警</strong>：配置对 `state: OFFLINE` 和 `appliedLatency` 异常的告警，以便在同步中断或延迟过高时及时介入。
3.  <strong>权限最小化</strong>：同步用户应仅授予必要的读取和写入权限，避免使用 `root` 或 `sysadmin` 等高权限账户运行同步任务，以提升系统安全性。
4.  <strong>日志归档</strong>：定期归档 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，以便在排查问题时快速定位历史错误。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
