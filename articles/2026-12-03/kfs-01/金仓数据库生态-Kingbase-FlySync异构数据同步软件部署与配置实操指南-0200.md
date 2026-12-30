# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置实操指南

本文档面向已采购<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>的DBA与运维工程师，旨在提供一份从环境准备、安装部署到链路验证的完整实操指南。KFS是一款面向同城/异地灾备、数据库平滑迁移/升级、数据集中共享与分发、应用上云迁移及数据库负载均衡等场景的实时数据同步产品，对标主流商业方案。它基于增量日志解析技术，支持异构数据源之间大规模增量数据的任意方向流转和实时同步，具备端到端的事务级数据完整性和高可用性。通过本指南，读者可快速完成KFS在Linux环境下的搭建，并验证源端至目标端的数据流转是否正常。

## 1. 环境准备与前置检查

在开始安装前，需确保目标服务器满足基础运行环境要求，并检查关键端口是否被占用。

### 1.1 系统与环境要求
KFS运行于标准Linux环境（如CentOS、RedHat等）。**建议生产环境至少配置2C4G及以上资源**，以保障同步进程对源系统CPU占用率控制在5%以内，并支持TB级日增量处理。

### 1.2 前置检查清单
- **Java环境**：确保系统已安装兼容版本的JDK。
- **端口检查**：KFS核心组件依赖特定端口，需确保以下端口未被其他服务占用：
  - **RMI端口**：默认11000（用于服务间通信）。
  - **KUFL端口**：默认3112（用于日志解析通信）。
  - **HA集群端口**：示例中常用8081（需根据实际规划修改，非全局默认管控端口）。
  - **管控平台端口**：默认8089（HTTP）、8090（服务中心）、8091（比对服务）。
- **数据库权限**：源端与目标端需创建专用的同步账号（如`sync_user`），具备读取日志及写入数据的权限。

## 2. 安装部署流程

KFS采用命令行工具`fspm`进行安装与管理，过程标准化，需严格按步骤执行。

### 2.1 解压与初始化
将安装包解压至目标目录，并在安装用户`$HOME`下准备配置文件。

```bash
# 解压安装包（示例）
tar -zxvf KFS_Linux_64_V*.tar.gz -C /opt/

# 进入安装目录
cd /opt/kfs/install
```

### 2.2 配置 flysync.ini
创建或编辑`flysync.ini`文件。**注意：配置文件中的HA参数需区分源端集群与目标端集群，严禁混列。**

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端HA集群配置示例
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置示例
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
# 恢复参数示例值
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

⚠️ **警告**：`flysync.ini`中的`repl_ha_local_cluster_*`仅针对目标端集群，`repl_ha_master_cluster_*`仅针对源端集群。若将源端IP误写入目标端列表，将导致HA选举失败。

### 2.3 安装与启动
执行校验、安装并启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装
fspm install

# 3. 复制License文件至安装目录
cp license.dat /opt/kfs/install/

# 4. 启动同步服务
replicator start
```

**验证方法**：执行`fsrepctl services`或`fsrepctl -service <服务名> status`，确认输出中包含`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志。

## 3. HA高可用与同步链路配置

KFS支持基于优先级的HA部署，确保单点故障时自动切换。

### 3.1 HA节点配置
在HA包conf目录下创建`config.properties`，仅包含以下四个关键键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**关键点**：
- `nodeId`与`nodeLists`必须与`flysync.ini`中的HA列表完全一致。
- 虚拟节点（如`DB_HOST:-1::0`）仅参与仲裁，不承载同步任务，其端口应设为-1。
- HA至少需2台物理机加1个虚拟节点，**未达半数节点在线时不会发生主备切换**。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

**💡 建议**：在配置同步范围时，务必使用通配符或明确指定表名，避免同步全库导致性能抖动。

## 4. 验证测试

部署完成后，需通过多维度验证确保链路连通及数据一致性。

### 4.1 服务状态验证
检查进程存活及端口监听情况。

```bash
# 检查端口监听
netstat -tlnp | grep -E '11000|3112|8081'
```

### 4.2 链路连通性验证
在源端执行少量数据变更，观察目标端接收情况。

**验证方法**：
1. 在源端MySQL插入一条测试记录。
2. 观察目标端数据库是否实时出现该记录。
3. 检查`replicator-user.log`，确认`appliedLastSeqno`持续增长，且`appliedLatency`保持在**50ms以内**。

### 4.3 断点续传验证
模拟源端数据库重启或主备切换，验证同步是否自动恢复。

**验证方法**：
1. 重启源端数据库服务。
2. 观察KFS服务是否自动重连并继续同步，无需重新全量初始化。
3. 确认`state`恢复为`ONLINE`，且无数据丢失。

## 5. 常见问题排查

### Q: KFS默认的服务端口有哪些？如果端口被占用怎么办？
A: 默认RMI端口为11000，KUFL端口为3112。若被占用，需在`flysync.ini`中修改为可用端口，并确保防火墙放行。管控平台端口（8089/8090/8091）也需确保未被占用。

### Q: 如何实现KFS的高可用（HA）部署？
A: 通过配置`flysync.ini`中的HA参数及`config.properties`，设置节点优先级与通信端口（示例8081）。系统会根据优先级自动选择主机，确保高可用。

### Q: 源端数据库重启后，同步会中断吗？
A: 不会。KFS支持数据库重启后的断点续传，重启后服务自动恢复并继续同步，无需重新全量初始化。

### Q: KFS对源系统性能影响大吗？
A: 影响极小。同步进程对源系统的CPU占用率通常在5%以内，且支持最小50ms的数据同步延迟。

### Q: 如果发生数据库主备切换，同步链路还能保持吗？
A: 可以。KFS支持数据库主备集群切换后的断点续传，确保数据一致性不丢失。

## 6. 最佳实践

1. **性能调优**：监控源端CPU占用率，若超过5%，建议增加同步线程数或优化源端日志解析效率。
2. **断点续传机制**：确保`repl_auto_recovery_max_attempts`等恢复参数配置合理，默认值（30次/60s/300s）适用于大多数场景，可根据网络波动情况调整。
3. **日志监控**：定期巡检`fsrepsvc.log`、`failure_record_file.log`及`replicator-user.log`，及时发现并处理同步异常。

通过遵循本指南，您可以快速搭建稳定可靠的异构数据同步环境，实现数据的高效流转与灾备保护。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
