# 金仓数据库生态｜Kingbase FlySync异构数据同步实战：部署、配置与高可用验证

![文章示意图](https://ewidget.top/media/fe793821ccc0885a64a1010d.png)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在Linux环境下从零开始完成KFS的安装、基础配置及异构同步链路验证。通过本指南，您可以快速搭建起支持 <strong>断点续传</strong> 和 <strong>HA高可用</strong> 的实时数据同步链路，满足同城/异地灾备、平滑迁移及数据共享分发等场景需求。

## 1. 环境准备与前置检查

在开始安装前，必须确认目标环境的兼容性与网络连通性。KFS作为独立运行的数据同步软件，其性能表现与源端数据库的日志状态及网络带宽密切相关。

### 1.1 系统与环境要求
确保操作系统为受支持的Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。虽然KFS本身对硬件要求不高，但建议预留足够的内存以应对高吞吐场景。同步进程对源系统的CPU占用率通常控制在 <strong>5%以内</strong>，但仍建议将KFS部署在与源数据库分离的独立主机上，以避免资源争抢影响业务稳定性。

### 1.2 网络与端口检查
KFS依赖多个端口进行内部通信与数据交互，请在防火墙中提前开放以下端口：
*   <strong>RMI端口</strong>：默认 `11000`（用于管理服务间通信）。
*   <strong>KUFL端口</strong>：默认 `3112`（用于增量日志捕获）。
*   <strong>HA集群通信端口</strong>：默认 `8081`（用于高可用节点间心跳与仲裁）。

<strong>验证方法</strong>：使用 `telnet <IP> <端口>` 或 `nc -zv <IP> <端口>` 测试源端、目标端及管理机之间的端口连通性。若端口被占用，需在后续配置中修改为可用端口。

### 1.3 源端数据库准备
根据目标异构源的不同，需开启相应的日志捕获模式：
*   <strong>Oracle</strong>：需开启归档模式（Archive Log Mode）并启用附加日志（Supplemental Logging）。
*   <strong>MySQL</strong>：需开启Binlog并设置 `binlog_format=ROW`。
*   <strong>KingbaseES/PostgreSQL</strong>：需开启WAL日志并配置 `wal_level=logical`。

> 💡 <strong>建议</strong>：在开启日志前，请评估源端磁盘I/O压力。建议将日志文件存储在独立的磁盘分区上，以减少对业务表空间的争用。

## 2. 安装部署流程

KFS支持自定义安装目录，推荐将软件安装在非系统盘，以便后续维护与数据隔离。

### 2.1 解压与目录规划
从官方渠道获取KFS安装包（通常为 `.tar.gz` 格式）。假设安装用户为 `kfs_admin`，执行以下操作：

```bash
# 1. 创建安装目录
mkdir -p /opt/kfs/install

# 2. 解压安装包（假设包名为 flysync.tar.gz）
tar -zxvf flysync.tar.gz -C /opt/kfs/install/
```

### 2.2 环境变量配置
为确保命令行工具可用，需配置环境变量。编辑 `~/.bash_profile` 或 `/etc/profile`：

```bash
export PATH=<install-directory>/bin:$PATH
```

执行 `source ~/.bash_profile` 使配置生效，并通过 `echo <install-directory>` 验证路径是否正确。

### 2.3 基础服务初始化
KFS使用 `fspm` 工具进行服务管理。在安装前，需生成基础配置文件 `flysync.ini`。

```bash
# 进入安装目录
cd <install-directory>

# 初始化基础配置（生成默认flysync.ini）
./fspm init
```

<strong>预期结果</strong>：在安装目录下生成 `flysync.ini` 文件，包含 `[defaults]` 及默认服务段。

## 3. 核心配置步骤

配置是KFS部署中最关键的一环，需精确指定源端、目标端及HA集群参数。

### 3.1 配置 flysync.ini
编辑 `flysync.ini` 文件，重点配置 `[defaults]` 及具体的源/目标服务段。

<strong>关键参数说明</strong>：
*   `install-directory`：KFS安装路径。
*   `rmi-port`：RMI通信端口，默认 `11000`。
*   `kufl-port`：增量日志捕获端口，默认 `3112`。

<strong>示例配置片段</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

[mysql_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
```

> ⚠️ <strong>警告</strong>：修改配置前务必备份原文件。密码等敏感信息建议使用加密存储或环境变量注入，避免明文硬编码。

### 3.2 HA高可用集群配置
若需部署HA集群，需在 `flysync.ini` 中配置集群模式，并在各节点的 `conf/config.properties` 中指定节点信息。

<strong>HA配置要点</strong>：
1.  <strong>集群模式开启</strong>：在 `[defaults]` 中设置 `repl_ha_cluster_mode=true`。
2.  <strong>节点列表一致性</strong>：`repl_ha_local_cluster_server_lists` 必须包含集群所有成员节点。
3.  <strong>虚拟节点</strong>：HA至少需要2台物理机加1个虚拟节点。虚拟节点仅参与仲裁，不承载同步，其 `nodeId` 端口应设为 `-1`（如 `DB_HOST:-1::0`）。

<strong>config.properties 示例</strong>：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
<strong>注意</strong>：`nodeLists` 中的节点集合必须与 `flysync.ini` 中的HA列表完全一致，否则会导致集群脑裂或无法选主。

## 4. 验证与故障排查

配置完成后，需通过命令行工具验证服务状态及同步链路健康度。

### 4.1 服务启动与验证
使用 `fspm` 工具进行校验和安装，随后启动服务。

```bash
# 1. 校验配置合法性
./fspm validate

# 2. 安装/更新配置到服务
./fspm install

# 3. 启动同步服务
./replicator start

# 4. 检查服务状态
./fsrepctl services
```

<strong>预期结果</strong>：
*   `fspm validate` 无报错输出。
*   `fsrepctl services` 输出中，各服务状态显示为 `state: ONLINE`。
*   日志文件 `fsrepsvc.log` 中无 `ERROR` 级别日志。

### 4.2 同步链路连通性测试
在源端执行少量数据变更（INSERT/UPDATE/DELETE），观察目标端数据是否同步。

<strong>验证指标</strong>：
*   <strong>延迟</strong>：企业版环境下，最小数据同步延迟应低于 <strong>50ms</strong>。
*   <strong>一致性</strong>：目标端数据与源端最终一致。
*   <strong>资源占用</strong>：监控源端CPU，同步进程占用率应保持在 <strong>5%以内</strong>。

### 4.3 常见问题排查

<strong>Q: 服务启动失败，日志显示端口冲突？</strong>
A: 检查 `flysync.ini` 中配置的 `rmi-port` 或 `kufl-port` 是否被其他进程占用。使用 `netstat -tlnp | grep <端口号>` 查找占用进程，终止冲突进程或修改配置文件中的端口号。

<strong>Q: 同步链路中断，如何恢复？</strong>
A: KFS支持 <strong>断点续传</strong>。检查 `failure_record_file.log` 获取失败原因。若为网络抖动导致，重启服务后KFS会自动从最近的事务点继续同步，无需全量重跑。

<strong>Q: HA集群节点无法通信？</strong>
A: 首先检查防火墙是否开放 <strong>8081</strong> 端口。其次，确认各节点的 `config.properties` 中 `nodeLists` 配置是否一致。若未达到半数节点在线，HA不会进行主备切换，请检查节点存活状态。

<strong>Q: 同步延迟突然升高？</strong>
A: 排查源端数据库日志生成速度是否成为瓶颈，或检查网络带宽是否饱和。若源端日志积压过多，KFS会自动调整读取策略，但需关注 `appliedLatency` 指标。

## 5. 最佳实践

1.  <strong>配置版本化管理</strong>：将 `flysync.ini` 和 `config.properties` 纳入Git等版本控制系统，便于回溯与审计。
2.  <strong>监控集成</strong>：将KFS的 `appliedLastSeqno`（已应用序列号）和 `appliedLatency`（应用延迟）接入Prometheus或Zabbix等监控平台，设置阈值告警。
3.  <strong>定期备份配置</strong>：虽然KFS支持断点续传，但建议定期备份 `flysync.ini` 及同步规则配置，以防配置丢失导致重建困难。
4.  <strong>资源隔离</strong>：生产环境中，建议为KFS进程分配独立的CPU核心或Cgroup限制，确保同步任务不会耗尽源端数据库资源。

通过上述步骤，您可以完成KFS的基础部署与验证。对于更复杂的异构同步场景（如多源汇聚、双向同步），建议参考官方高级文档进行深度配置。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
