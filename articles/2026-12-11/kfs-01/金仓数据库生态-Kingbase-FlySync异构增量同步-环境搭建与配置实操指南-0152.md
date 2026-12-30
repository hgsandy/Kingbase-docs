# 金仓数据库生态｜Kingbase FlySync异构增量同步：环境搭建与配置实操指南

本文档旨在为已采购<strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师提供一份从零开始的实操指南。KFS是一款面向异构数据平台的实时数据同步软件，支持通过解析源端物理日志识别增量变化，利用内部统一格式的加密跟踪文件（KUFL）进行端到端传输。

本文的核心目标是帮助您在异构环境（如从多种主流关系型数据库迁移至金仓数据库/KingbaseES）中，完成KFS环境的搭建、关键参数配置，并验证增量同步链路的连通性与数据一致性。通过本指南，您将掌握基于KUFL文件的断点续传配置方法，确保在数据库重启或主备切换场景下同步任务不中断，实现事务级的数据完整性和一致性保护。

## 1. 操作目标与适用场景

### 1.1 本文档目标
本指南专注于<strong>增量数据同步</strong>场景。我们将演示如何部署KFS的管控平台与同步节点，配置源端日志解析与目标端数据加载链路，并通过命令验证同步状态。操作完成后，应能实现源端数据变更实时同步至目标端，且具备断点续传能力。

### 1.2 适用环境
- <strong>源端</strong>：支持多种主流关系型数据库（如MySQL、Oracle等），需具备物理日志访问权限。
- <strong>目标端</strong>：金仓数据库/KingbaseES（KES），默认版本为V9。
- <strong>网络</strong>：源端与目标端之间需保持低延迟网络连接，以保障<strong>最小数据同步延迟为50ms</strong>的性能指标。
- <strong>资源</strong>：KFS同步进程对源系统的CPU占用率预期在5%以内，部署时需预留相应资源。

## 2. 环境准备与前置检查

在开始安装前，请确保满足以下前置条件，以避免后续安装或同步过程中出现端口冲突或权限错误。

### 2.1 系统资源与网络检查
确认服务器CPU和内存资源充足。检查源端与目标端之间的网络连通性，确保以下端口在白名单中且未被占用：
- <strong>RMI/JMX端口</strong>：默认11000/11001
- <strong>KUFL传输端口</strong>：默认3112（源端）/ 3113（目标端）
- <strong>管控平台端口</strong>：默认8089
- <strong>服务中心端口</strong>：默认8090
- <strong>比对服务端口</strong>：默认8091

⚠️ <strong>警告</strong>：请勿将8088端口配置为默认管控端口，官方依据中未支持此默认值。若端口被占用，请在`flysync.ini`中自定义端口。

### 2.2 数据库前置条件
- <strong>源端</strong>：开启物理日志归档模式，确保KFS能解析增量变化。
- <strong>目标端</strong>：创建与源端对应的Schema，确保同步用户`sync_user`拥有足够的读写权限。

## 3. 安装部署步骤

KFS的安装基于命令行工具`fspm`。请确保以非root用户（如`kfsadmin`）执行以下操作。

### 3.1 解压与初始化配置
1. 解压安装包至指定目录。
2. 在安装用户`$HOME`目录下创建`flysync.ini`配置文件。

```bash
# 示例：解压安装包
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/

# 示例：创建基础配置
cat > ~/flysync.ini << 'EOF'
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他HA配置见下文
EOF
```

<strong>预期结果</strong>：`/opt/kfs/install`目录下生成基础文件结构。

### 3.2 校验与安装
执行`fspm validate`校验配置，然后执行安装。

```bash
# 校验配置
fspm validate

# 安装KFS
fspm install
```

<strong>预期结果</strong>：命令执行无报错，`install-directory`下生成完整的KFS组件目录。

### 3.3 部署License
将购买的`license.dat`文件复制到安装目录。

```bash
cp license.dat /opt/kfs/install/
```

<strong>验证方法</strong>：检查`/opt/kfs/install/license.dat`文件是否存在且非空。

## 4. 关键配置与参数设置

KFS的核心配置集中在`flysync.ini`中。以下配置适用于<strong>异构增量同步</strong>场景，包含源端（MySQL）与目标端（KingbaseES）的HA集群配置。

### 4.1 源端配置（MySQL Master）
配置源端日志解析参数，指定同步范围。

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
# 关键：指定同步范围，例如只同步flysync库
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键信息</strong>：`repl_auto_recovery_max_attempts`默认值为30，`repl_auto_recovery_delay_interval`默认60s，`repl_auto_recovery_reset_interval`默认300s。这些参数确保在同步中断后能自动重试。

### 4.2 目标端配置（KingbaseES Slave）
配置目标端加载参数，指向源端KUFL传输路径。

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

### 4.3 HA集群配置（可选但推荐）
若部署高可用集群，需在`[defaults]`及对应服务段配置HA参数。

```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

⚠️ <strong>警告</strong>：HA配置中，`repl_ha_local_cluster_server_lists`（目标端集群）与`repl_ha_master_cluster_server_lists`（源端集群）不得混列。虚拟节点端口写为-1（如`DB_HOST:-1::0`）仅参与仲裁，不承载同步。

## 5. 验证测试与链路监控

配置完成后，启动同步服务并验证数据同步状态。

### 5.1 启动同步服务
```bash
# 启动Replicator服务
replicator start
```

<strong>预期结果</strong>：服务启动命令返回成功，无报错信息。

### 5.2 验证服务状态
使用`fsrepctl`命令检查服务状态，确保状态为`ONLINE`。

```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service replicator status
```

<strong>验证方法</strong>：
- 执行后应看到输出中包含 `state: ONLINE`。
- 若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`和`failure_record_file.log`日志文件。
- 监控`appliedLastSeqno`是否增长，以及`appliedLatency`是否保持在毫秒级。

### 5.3 验证断点续传能力
1. 在同步过程中，模拟Agent进程重启或网络中断。
2. 重启服务后，观察同步是否从断点处继续，而非从头开始。

<strong>预期结果</strong>：同步任务自动恢复，`appliedLastSeqno`连续增长，无数据丢失。

## 6. 常见问题与快速解决方案

### Q: KFS在异构数据库间的增量同步延迟是多少？
A: 根据官方测试数据，KFS的最小数据同步延迟为<strong>50ms</strong>。具体延迟受网络带宽和源端日志生成速率影响。

### Q: 如果KFS Agent进程意外重启，之前的同步进度会丢失吗？
A: 不会。KFS支持断点续传，包括数据库重启及主备切换后的断点续传，会自动从最后一个Checkpoint继续同步。

### Q: 如何配置只同步特定的几张表，而不是全库同步？
A: 可以通过配置参数`property=replicator.filter.replicate.do`指定需要同步的库或表，实现细粒度过滤。

### Q: KFS对源端数据库的性能影响有多大？
A: KFS通过解析物理日志工作，同步进程对源系统的CPU占用率通常在<strong>5%以内</strong>，对业务性能影响极小。

### Q: 如何验证目标端数据与源端完全一致？
A: KFS支持数据一致性比对和修复功能。可通过可视化工具查看同步状态，或手动比对关键字段及行数确认。

## 7. 最佳实践与建议

💡 <strong>建议</strong>：
1. <strong>监控建议</strong>：利用KFS可视化工具关注队列长度与延迟指标。若延迟持续升高，检查网络带宽及源端日志生成速率。
2. <strong>性能优化</strong>：合理配置并行度，避免源端日志压力过大。对于高并发场景，建议分散部署Manager与Agent，避免单点故障。
3. <strong>高可用部署</strong>：HA集群至少需要2台机器加1个虚拟节点。未达到半数节点在线时HA不会选主，部署前务必核对节点数量与在线状态。

通过遵循上述步骤，您可以构建一个稳定、高效的异构增量同步链路，确保数据在迁移或容灾场景下的实时性与一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
