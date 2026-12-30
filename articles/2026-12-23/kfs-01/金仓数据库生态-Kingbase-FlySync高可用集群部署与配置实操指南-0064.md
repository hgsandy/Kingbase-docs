# 金仓数据库生态｜Kingbase FlySync高可用集群部署与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7ba452c4-000a-4230-a15a-1775d7f441f8.webp)

本文档旨在指导运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的高可用（HA）集群部署。通过配置Manager节点与Worker节点，实现同步服务的自动故障切换与断点续传，消除单点故障，确保数据同步链路的连续性。

## 环境准备与前置检查

在开始部署前，需确保运行环境满足基础要求。KFS独立于数据库运行，不承载业务数据存储与查询，因此对操作系统稳定性有较高要求。

1.  <strong>操作系统与依赖</strong>：推荐使用 CentOS 7+、RedHat 7+ 或 Ubuntu 18.04+。确保已安装 JDK 8 或 JDK 11，KFS 运行依赖 JVM 环境。
2.  <strong>网络与时间同步</strong>：各节点间需保持网络互通，建议配置 NTP 或 Chrony 服务，确保节点间时间误差小于 1 秒，避免日志时间戳混乱导致同步异常。
3.  <strong>端口规划</strong>：
    *   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于管理服务间的通信。
    *   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于源端日志捕获与传输。
    *   <strong>HA 通信端口</strong>：示例配置中常使用 <strong>8081</strong>，需确保该端口未被占用。
    *   <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于 Web 管理界面。
    *   ⚠️ <strong>警告</strong>：请提前在防火墙中开放上述端口，特别是 HA 通信端口，否则 Worker 节点将无法注册到 Manager，导致集群组建失败。

## 安装部署流程

KFS 的安装过程标准化，建议在安装用户（如 `kfs`）的 `$HOME` 目录下进行操作。

### 步骤 1：解压与初始化

将安装包解压至指定目录，例如 `/opt/kfs`。

```bash
# 假设安装包为 tar.gz 格式
tar -zxvf kingbase-flysync-xxx.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs` 目录下生成 `bin`、`conf`、`lib` 等标准目录结构。

<strong>验证方法</strong>：进入 `bin` 目录，执行 `./fspm --version` 查看是否输出版本信息。

### 步骤 2：编写配置文件

在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置，定义了源端、目标端及 HA 集群参数。

<strong>关键配置项说明</strong>：
*   `[defaults]` 段：配置安装目录、RMI 端口及 HA 集群模式。
*   `[mysql_master]` 段：配置源端（如 MySQL）连接信息。
*   `[kes_slave]` 段：配置目标端（如 KingbaseES）连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端 HA 集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 恢复参数示例值，实际生产建议根据负载调整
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

⚠️ <strong>注意</strong>：
1.  `repl_ha_local_cluster_server_lists` 必须包含目标集群的所有成员节点。
2.  `repl_ha_master_cluster_server_lists` 必须包含源集群的所有成员节点。
3.  源端和目的端的集群列表<strong>不得混列</strong>，必须严格区分。
4.  恢复参数 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s` 为默认值，文档中的其他数值仅为示例，请根据实际环境确认。

<strong>预期结果</strong>：`flysync.ini` 文件生成，语法结构完整。

### 步骤 3：校验与安装

执行 `fspm validate` 校验配置文件合法性，随后执行安装命令。

```bash
# 进入安装目录
cd <安装包解压目录>/tools

# 校验配置
./fspm validate

# 执行安装（此步骤会更新 profile-script）
./fspm install
```

<strong>预期结果</strong>：校验通过无报错，安装完成后提示成功。

<strong>验证方法</strong>：检查 `~/.bash_profile` 是否已自动注入 KFS 相关环境变量路径。

## HA 集群配置与启动

KFS 的 HA 特性依赖于 `config.properties` 文件，该文件位于 HA 包的 `conf` 目录下，仅包含四个关键键值对。

### 步骤 4：配置 HA 节点属性

在 Manager 节点和目标 Worker 节点上，分别配置 `conf/config.properties`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键约束</strong>：
1.  <strong>节点一致性</strong>：`nodeLists` 必须列出同一集群的全部节点，且与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 成员集合完全一致。
2.  <strong>虚拟节点</strong>：若需仲裁节点，可使用 `-1` 端口（如 `DB_HOST:-1::0`），该节点只参与选主，不承载同步任务。
3.  <strong>选主逻辑</strong>：HA 集群至少需要 2 台机器加 1 个可 ping 通的虚拟节点。<strong>未达到半数节点在线时，HA 不会进行主备切换</strong>，请务必在切换前核对节点在线状态。

### 步骤 5：启动集群

复制 License 文件到安装目录后，启动 Replicator 服务。

```bash
# 复制 license.dat 到 install-directory
cp license.dat /opt/kfs/install/

# 启动服务
./replicator start
```

<strong>预期结果</strong>：服务启动，后台进程运行。

<strong>验证方法</strong>：执行 `./fsrepctl services` 或 `./fsrepctl -service <服务名> status`，确认输出状态为 `state: ONLINE`。

## 验证与故障切换测试

部署完成后，需通过以下步骤验证 HA 集群的有效性。

### 步骤 6：状态监控

使用 `fsrepctl` 工具监控同步状态。

```bash
# 查看服务状态
./fsrepctl services

# 等待特定状态（如 ONLINE）
./fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：
*   服务状态显示为 `ONLINE`。
*   `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平（企业版支持最小延迟 <strong>50ms</strong>）。
*   源端 CPU 占用率应控制在 <strong>5%</strong> 以内。

### 步骤 7：HA 故障切换测试

这是验证高可用性的核心步骤。

1.  <strong>模拟故障</strong>：手动停止主 Worker 节点上的 Replicator 进程，或模拟网络中断。
2.  <strong>观察切换</strong>：Manager 节点应检测到故障，并自动将服务切换至备用 Worker。
3.  <strong>验证续传</strong>：故障恢复后，同步任务应从最近的检查点（Checkpoint）继续，实现<strong>断点续传</strong>，无需重新全量同步。

⚠️ <strong>警告</strong>：在生产环境执行切换测试前，请确保已备份配置，并在业务低峰期进行。

<strong>预期结果</strong>：日志中出现 `Failover` 或 `Switch` 记录，数据同步延迟短暂增加后恢复正常，业务无感知或中断时间极短。

## 常见问题与最佳实践

### Q: HA 节点无法通信怎么办？
A: 首先检查防火墙是否开放了 HA 通信端口（示例 8081）及 RMI 端口（默认 11000）。其次，确认 `flysync.ini` 和 `config.properties` 中的 IP 地址和端口配置是否一致，且各节点间 SSH 免密登录正常。

### Q: 同步延迟高或 CPU 占用高如何处理？
A: 企业版指标要求同步进程对源系统 CPU 占用率在 <strong>5%</strong> 以内，极限同步性能为单个数据源日增归档量 <strong>≤5TB</strong>。若指标超标，请检查源端归档生成速度，适当调整抽取频率和线程数，避免对源库造成过大压力。

### Q: 全量搬迁性能如何？
A: 官方口径主要强调增量同步性能（日增 ≤5TB）。对于全量搬迁，对外通用口径为 <strong>文档给出的全量搬迁口径</strong>，但此指标受硬件配置和网络环境影响，具体全量性能建议结合实际环境压测确认。

### 💡 建议
1.  <strong>端口管理</strong>：虽然默认端口为 11000/3112/8081，但建议在生产环境中自定义 HA 通信端口，避免与常见 Web 服务（如 8080/8089）冲突。
2.  <strong>版本一致性</strong>：确保集群中所有节点（Manager 和 Worker）的 KFS 软件版本完全一致，避免因版本差异导致的兼容性问题。
3.  <strong>定期备份配置</strong>：定期备份 `conf` 目录下的 `flysync.ini` 和 `config.properties`，以便在故障时能快速恢复集群配置。
4.  <strong>资源监控</strong>：启用 KFS 监控，重点关注同步延迟（目标 <50ms）和源端资源占用，确保同步链路稳定。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
