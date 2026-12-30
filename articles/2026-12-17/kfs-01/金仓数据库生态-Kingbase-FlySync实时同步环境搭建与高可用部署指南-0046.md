# 金仓数据库生态｜Kingbase FlySync实时同步环境搭建与高可用部署指南

本文档旨在指导运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的生产级部署，重点解决<strong>高可用（HA）</strong>集群的配置与验证问题。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为异构数据源的实时同步、断点续传及容灾设计。

<strong>操作目标</strong>：
1. 完成KFS基础环境的安装与初始化。
2. 配置KFS-HA集群，实现主备节点自动切换。
3. 验证同步链路状态（`state: ONLINE`）及故障自动恢复能力。

<strong>适用环境</strong>：
- 操作系统：Linux（CentOS/RedHat/Ubuntu等）。
- 网络：源库、目标库与KFS服务器间网络互通，防火墙放行管理端口（默认8089/8090/8091）及同步端口（RMI 11000, KUFL 3112）。

## 1. 环境准备与安装

### 1.1 前置检查
在部署前，请确认以下环境条件：
- <strong>资源基准</strong>：参考<strong>1C2G环境一天文档给出的吞吐口径增量同步能力</strong>基准，根据实际数据量调整CPU与内存。
- <strong>端口规划</strong>：
    - RMI端口（默认11000）：用于服务间远程调用。
    - KUFL端口（默认3112）：用于数据通信。
    - 管控平台（默认8089）、服务中心（默认8090）、比对服务（默认8091）。
    - ⚠️ <strong>注意</strong>：避免将8088误写为默认端口，HA示例端口8081需根据实际规划调整。

### 1.2 安装步骤
1. <strong>解压安装包</strong>
   在安装用户 `$HOME` 目录下执行：
   ```bash
   tar -zxvf kingbase_flysync_<version>.tar.gz
   ```
   预期结果：生成 `bin`, `conf`, `lib` 等标准目录。

2. <strong>初始化配置</strong>
   在安装目录下创建 `flysync.ini` 文件。该文件是KFS的核心配置入口，<strong>禁止</strong>使用 `export KFS_HOME` 或 `RMI_PORT` 等环境变量，所有配置均写入 `flysync.ini` 的 `[defaults]` 段，由安装脚本自动更新 profile。

## 2. 核心配置（HA重点）

KFS的高可用能力依赖于 `flysync.ini` 与 `config.properties` 的协同配置。

### 2.1 配置 `flysync.ini`
此文件定义源端（Master）与目标端（Slave）角色及HA集群成员。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群模式开关
repl_ha_cluster_mode=true
# 目标端HA集群配置（Local Cluster）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置（Master Cluster）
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
# 同步范围控制：仅同步 flysync.* 下的对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值（实际生产建议根据负载调整）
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

<strong>关键说明</strong>：
- <strong>HA列表一致性</strong>：`repl_ha_local_cluster_server_lists`（目标端）与 `repl_ha_master_cluster_server_lists`（源端）必须分别列出各自集群的全部成员，<strong>不得混列</strong>。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s` 为默认值，手册中的其他数值（如100/10s）仅为示例，请根据实际环境调整。

### 2.2 配置 `config.properties`
该文件位于HA包 `conf` 目录下，仅包含四个关键键，用于集群节点管理。

```properties
dataPath=../data
groupId=kfsha_target
# nodeId格式：IP:PORT::PRIORITY，优先级数字越大越优先
nodeId=DB_HOST:8081::100
# nodeLists列出集群所有节点，必须与flysync.ini中的members集合一致
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>⚠️ 警告</strong>：
1. <strong>节点数量约束</strong>：HA至少需要 <strong>2台机器 + 1个虚拟节点</strong>。虚拟节点的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
2. <strong>半数原则</strong>：未达到半数节点在线时，HA不会选主切换。
3. <strong>配置隔离</strong>：`nodeId`/`nodeLists` 仅出现在 `config.properties`；HA键 `repl_ha_local_*` 与 `repl_ha_master_*` 仅出现在 `flysync.ini`，两者不得互换。

## 3. 验证与测试

### 3.1 安装与启动
1. <strong>校验配置</strong>
   执行 `fspm validate`（整行不带参数），校验 `flysync.ini` 语法。

2. <strong>安装服务</strong>
   执行 `fspm install`，将配置写入系统。

3. <strong>部署License</strong>
   将 `license.dat` 复制到 `install-directory` 下。

4. <strong>启动服务</strong>
   ```bash
   replicator start
   ```

### 3.2 状态验证
使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务整体状态
fsrepctl services

# 或查看特定服务状态
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
- 看到 `state: ONLINE`。
- 监控 `appliedLastSeqno` 增长及 `appliedLatency`。
- <strong>禁止</strong>使用 `running`、`active` 或 `UP` 等非标准状态描述。

### 3.3 HA故障切换验证
1. <strong>模拟故障</strong>：杀掉主节点进程或断开网络。
2. <strong>观察切换</strong>：备节点应在设定时间内自动提升为主节点。
3. <strong>断点续传</strong>：故障恢复后，同步应从上次 checkpoint 位置继续，确保<strong>数据不重复、不丢失</strong>。

<strong>验证指标</strong>：
- <strong>延迟</strong>：企业版支持最小数据同步延迟 <strong>50ms</strong>。
- <strong>性能</strong>：单个数据源日增归档量极限为 <strong>≤5TB</strong>，同步进程对源系统CPU占用率在 <strong>5%以内</strong>。

## 4. 常见问题排查

### Q: HA切换失败，备节点未接管？
<strong>A:</strong>
1. 检查 `nodeId` 格式是否为 `IP:PORT::PRIORITY`。
2. 确认集群节点数量是否满足半数以上在线。
3. 检查防火墙是否阻断心跳包（端口8081等）。

### Q: 同步延迟高，超过50ms？
<strong>A:</strong>
1. 检查源库CPU占用率是否超过5%。
2. 检查网络带宽及归档日志生成速度。
3. 确认 `repl_auto_recovery_*` 参数是否配置合理。

### Q: 端口冲突导致启动失败？
<strong>A:</strong>
检查默认端口占用情况：
- RMI: 11000
- KUFL: 3112
- 管控平台: 8089
- 服务中心: 8090
- 比对服务: 8091
若冲突，需在 `flysync.ini` 中修改对应端口，并确保防火墙放行。

## 5. 最佳实践

💡 <strong>建议</strong>：
1. <strong>同步范围控制</strong>：生产环境务必通过 `property=replicator.filter.replicate.do` 精确指定表对象（如 `flysync.tableA`），避免使用全库通配符导致性能瓶颈。
2. <strong>监控告警</strong>：配置对 `state: ONLINE/OFFLINE/ERROR` 及 `appliedLatency` 的监控，及时发现同步中断。
3. <strong>版本兼容</strong>：KFS版本序列与数据库产品独立，具体兼容性建议向厂商确认，不要将数据库版本号直接套用于KFS。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
