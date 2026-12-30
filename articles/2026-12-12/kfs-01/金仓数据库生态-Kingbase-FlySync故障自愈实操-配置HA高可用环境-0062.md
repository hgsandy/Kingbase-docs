# 金仓数据库生态｜Kingbase FlySync故障自愈实操：配置HA高可用环境

## 1. 操作目标

本文档面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，旨在提供一套“跟着做就能跑通”的 <strong>Kingbase FlySync</strong> 高可用（HA）环境配置与故障自愈验证指南。核心目标是帮助读者掌握如何通过HA集群机制，实现同步软件、数据库、网络及主机层面的自动故障切换与恢复，确保业务连续性。

适用环境为Linux操作系统（CentOS 7+ / RHEL 7+），源端与目标端均支持多种主流数据库及数据源（如关系型数据库、开源数据库、云数据库等）。本文基于KFS企业版HA部署逻辑编写，重点解决 <strong>KFS</strong> 在单点故障下的服务中断问题，通过配置多节点集群实现 <strong>断点续传</strong> 与 <strong>自动重连</strong>，确保数据同步的 <strong>高可用性</strong>。

## 2. 环境准备

### 2.1 系统要求与依赖项

在部署HA集群前，需确保节点满足以下基础条件：
- <strong>操作系统</strong>：推荐CentOS 7.9或RHEL 7.9及以上版本，内核版本建议3.10+。
- <strong>硬件资源</strong>：HA节点建议至少2C4G，若涉及大规模数据同步，需根据数据量评估磁盘IOPS与内存。
- <strong>网络环境</strong>：节点间需保持低延迟通信，<strong>防火墙需开放RMI端口（默认11000/11001）、KUFL端口（默认3112/3113）及管控端口（默认8089/8090/8091）</strong>。

### 2.2 前置检查清单

执行以下检查以确保部署顺利：
1. <strong>主机名解析</strong>：确保所有HA节点通过 `/etc/hosts` 或DNS正确解析彼此IP。
2. <strong>时间同步</strong>：所有节点需配置NTP服务，时间偏差控制在毫秒级，避免日志时间戳错乱。
3. <strong>用户权限</strong>：使用非root用户（如 `kfsadmin`）进行安装，确保该用户对安装目录有读写权限。
4. <strong>Java环境</strong>：确认已安装JDK 8或JDK 11，并配置 `JAVA_HOME` 环境变量。

## 3. 安装部署（HA集群模式）

### 3.1 节点规划与部署

假设我们部署一个包含2个物理节点和1个虚拟仲裁节点的HA集群：
- <strong>节点1（源端集群主节点）</strong>：IP `DB_HOST`，角色为 `master`。
- <strong>节点2（目标端集群主节点）</strong>：IP `DB_HOST`，角色为 `slave`。
- <strong>节点3（虚拟仲裁节点）</strong>：IP `DB_HOST`，仅参与选主，不承载同步任务。

<strong>操作步骤：</strong>
1. 在所有节点解压KFS安装包。
2. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

<strong>预期结果</strong>：所有节点解压完成，配置文件模板就绪。

### 3.2 初始化HA集群

使用 `fspm` 工具进行安装验证与初始化。

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 执行安装（生成profile脚本及基础结构）
fspm install

# 3. 复制license文件至安装目录
cp license.dat /opt/kfs/install/

# 4. 启动Replicator服务
replicator start
```

<strong>预期结果</strong>：`fspm validate` 无报错；`replicator start` 返回启动成功信息。

<strong>验证方法</strong>：执行 `fsrepctl services`，应看到所有服务状态为 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 排查端口冲突或配置错误。

⚠️ <strong>警告</strong>：`fspm validate` 仅校验 `flysync.ini` 语法，<strong>不带</strong> 安装包路径参数。切勿手动修改 `profile-script` 中的环境变量，配置已写入 `flysync.ini` 的 `[defaults]` 段，由安装脚本自动注入。

## 4. 配置步骤

### 4.1 关键HA配置文件解析

HA配置的核心在于 `flysync.ini` 中的HA集群参数与 `conf/config.properties` 中的节点定义。

<strong>1. flysync.ini 配置示例</strong>

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 目标端HA集群配置
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100

# 源端HA集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90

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
# 自动恢复参数（示例值，实际需根据业务容忍度调整）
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

<strong>2. config.properties 配置（HA包conf目录）</strong>

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键配置说明：</strong>
- <strong>节点一致性</strong>：`flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。
- <strong>虚拟节点</strong>：虚拟节点端口写 `-1`（如 `DB_HOST:8081::90` 中的 `90` 为自定义ID，端口为-1表示不参与选主，仅参与仲裁）。
- <strong>源/目标隔离</strong>：`local_cluster` 列表放目标集群成员，`master_cluster` 列表放源集群成员，<strong>不得混列</strong>。

### 4.2 同步任务与断点续传配置

<strong>KFS</strong> 默认支持断点续传。在 `flysync.ini` 中，通过 `repl_auto_recovery_*` 参数控制故障后的自动恢复行为：
- `repl_auto_recovery_max_attempts=30`：最大重试次数。
- `repl_auto_recovery_delay_interval=60s`：重试间隔。
- `repl_auto_recovery_reset_interval=300s`：重置间隔。

<strong>💡 建议</strong>：生产环境中，建议将 `repl_auto_recovery_max_attempts` 设置为较高值（如30-50），`repl_auto_recovery_delay_interval` 根据网络抖动情况调整为30-60秒，以平衡恢复速度与资源占用。

## 5. 验证测试

### 5.1 软件故障自愈验证（进程Kill测试）

<strong>操作步骤：</strong>
1. 在节点2（`DB_HOST`）上执行 `kill -9 <replicator_pid>` 模拟进程崩溃。
2. 观察节点3（虚拟节点）与节点2的状态变化。

<strong>预期结果</strong>：
- 节点2状态变为 `OFFLINE`。
- 若集群中剩余在线节点达到半数以上，<strong>KFS</strong> 应自动触发选主，虚拟节点或备用节点接管服务。
- 执行 `fsrepctl wait -state ONLINE -limit 60` 应等待服务恢复至 `ONLINE`。

<strong>验证方法</strong>：检查 `fsrepsvc.log`，应看到类似 `HA: Node switched to master` 的日志，且同步任务自动重启，`appliedLastSeqno` 持续增长。

### 5.2 数据库故障恢复验证

<strong>操作步骤：</strong>
1. 停止源端主流关系型数据库服务。
2. 观察KFS同步状态。
3. 重启数据库服务。

<strong>预期结果</strong>：
- 数据库停止期间，KFS连接失败，状态可能短暂显示 `ERROR`。
- 数据库重启后，<strong>KFS</strong> 应自动重连（默认重试5次），并自动恢复同步。

<strong>验证方法</strong>：查看 `replicator-user.log`，确认出现 `Connection established` 及 `Resume replication from seqno: XXX` 日志，证明 <strong>断点续传</strong> 生效。

### 5.3 网络故障恢复验证

<strong>操作步骤：</strong>
1. 在源端KFS与源数据库之间配置iptables规则，阻断相应端口。
2. 恢复网络连接。

<strong>预期结果</strong>：
- 网络中断期间，同步暂停。
- 网络恢复后，<strong>KFS</strong> 自动检测链路通畅，无需人工干预即可恢复同步。

<strong>💡 建议</strong>：在复杂网络环境中，建议开启KFS的 <strong>心跳检测</strong> 功能，以便更快感知网络故障。

## 6. 常见问题

### Q：故障切换后，如何确认数据一致性且无丢失？
A：KFS通过 <strong>断点续传</strong> 机制确保数据不丢失。切换后，检查 `appliedLastSeqno` 是否连续增长，并比对源端与目标端的最新数据记录数。若业务允许，可执行一次全量校验任务（如有相关组件支持）或抽样比对关键表数据。

### Q：KFS自动重连失败时，日志中通常显示什么错误？
A：日志 `replicator-user.log` 中通常显示 `Connection refused` 或 `Timeout`。若重试5次后仍失败，检查目标数据库端口是否开放、防火墙规则及 `replication-user` 权限。

### Q：HA集群中主备节点切换时，同步任务会自动重启吗？
A：是的。当主节点故障且新主节点选举成功后，<strong>KFS</strong> 会自动重启Replicator服务并尝试连接数据源，恢复同步任务。

### Q：断点续传功能是否默认开启？如何检查当前状态？
A：是的，<strong>断点续传</strong> 是KFS的默认核心能力。通过 `fsrepctl status` 查看当前同步序列号，或通过日志中的 `Resume replication` 关键字确认。

### Q：网络恢复后，KFS多久能自动重新建立连接？
A：取决于 `repl_auto_recovery_delay_interval` 配置（默认60秒）。网络恢复后，KFS会在下一个重试周期自动尝试连接。若网络立即恢复，可能在当前周期内快速重连。

## 7. 最佳实践

1. <strong>节点数量</strong>：HA集群至少包含2个物理节点加1个虚拟仲裁节点，确保达到半数以上在线即可选主，避免单点故障。
2. <strong>端口管理</strong>：严格遵循端口白名单，开放11000/11001（RMI/JMX）、3112/3113（KUFL）、8089/8090/8091（管控/服务/比对）。
3. <strong>日志监控</strong>：建立对 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log` 的实时监控，重点关注 `state: ONLINE` 状态变化及 `appliedLatency` 延迟指标。
4. <strong>配置备份</strong>：定期备份 `flysync.ini` 和 `config.properties`，以便在节点损坏时快速恢复配置。

<strong>💡 建议</strong>：在生产环境首次部署HA时，建议在业务低峰期进行故障切换演练，验证自动恢复流程及数据一致性，确保运维团队熟悉应急操作。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
