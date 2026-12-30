# 金仓数据库生态｜Kingbase FlySync 高可用部署与双向同步实操指南

本文档面向已采购电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的 DBA 和运维工程师。操作目标是在生产环境中完成 KFS 的高可用（HA）架构搭建，并配置源端与目标端之间的双向同步链路。预期成果包括：构建具备主备切换能力的同步集群，实现异构数据源的实时双向同步，并具备事务级一致性保护与断点续传能力。

<strong>适用环境</strong>：本文基于 KFS 企业版特性编写，适用于需要异地容灾、数据集中共享或云迁移场景的企业级部署。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，需确保源端与目标端网络互通，且已准备好相应的数据库实例。

## 1. 环境准备

在开始安装前，需完成系统前置检查与网络规划。KFS 对操作系统有基本要求，需确保内核版本兼容且依赖库齐全。

### 1.1 系统要求与前置检查
检查目标服务器的操作系统版本、内核参数及文件句柄限制。确保安装用户具备 sudo 权限，并创建专用的 KFS 运行用户。

### 1.2 网络与端口规划
KFS 涉及多个组件端口，需严格区分管控端口与 HA 通信端口，避免冲突。
- <strong>管控平台</strong>：默认端口 <strong>8089</strong>，用于 Web 管理界面访问。
- <strong>服务中心</strong>：默认端口 <strong>8090</strong>，用于服务注册与发现。
- <strong>比对服务</strong>：默认端口 <strong>8091</strong>，用于数据一致性校验。
- <strong>HA 内部通信</strong>：示例中常使用 <strong>8081</strong> 端口，此为 HA 集群节点间心跳与选主通信端口，非全局默认端口，具体需参考实际部署文档确认。

⚠️ <strong>警告</strong>：请勿将 HA 配置中的示例端口（如 8081）误认为是管控平台默认端口。若端口被占用，需在配置中自定义端口，并确保防火墙放行相应端口。

### 1.3 数据库源准备
准备源端数据库和目标端数据库。确保同步账号具备必要的读取权限（源端）和写入权限（目标端）。对于异构同步，需确认源端数据库已开启必要的日志模式（如 MySQL 的 binlog）。

## 2. 安装部署（HA 架构）

KFS 支持高可用部署，通过多节点集群实现故障自动切换。

### 2.1 软件安装
在各节点解压 KFS 安装包。在安装用户的 `$HOME` 目录下编写配置文件 `flysync.ini`。

```bash
# 示例：解压安装包
tar -zxvf KingbaseFlySync-Enterprise-Linux-x64.tar.gz

# 创建安装目录
mkdir -p /opt/kfs/install
```

### 2.2 HA 集群配置
在 `flysync.ini` 中配置 HA 集群参数。HA 至少需要 2 台机器加 1 个虚拟节点。虚拟节点端口写 `-1`（形如 `IP:-1::0`），只参与仲裁，不承载同步。

<strong>关键配置项说明</strong>：
- `repl_ha_local_cluster_server_lists`：目标端集群成员列表。
- `repl_ha_master_cluster_server_lists`：源端集群成员列表。
- 节点地址格式：`IP:Port::Priority`。

```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
# 目标端 HA 集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:-1::0
repl_ha_local_cluster_node_id=DB_HOST:8081::100

# 源端 HA 集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

⚠️ <strong>警告</strong>：`repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致，不得一处 1 台、另一处 2 台。源端和目标端机器不得混入同一个 local 列表。

### 2.3 启动服务与状态检查
执行 `fspm install` 安装服务，复制 `license.dat` 到安装目录，然后启动服务。

```bash
# 安装服务
fspm install

# 启动 replicator 服务
replicator start

# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：执行 `fsrepctl services` 后，应看到服务状态为 `state: ONLINE`。若状态为 `ERROR` 或 `OFFLINE`，需检查日志 `fsrepsvc.log`。

## 3. 配置步骤（双向同步）

KFS 支持一对一、一对多、多对一、级联及双向同步拓扑。双向同步需配置两条反向链路，并处理潜在冲突。

### 3.1 同步链路创建
在管控平台或通过命令行创建同步任务。需分别配置“源 A -> 目标 B”和“源 B -> 目标 A”两条链路。

### 3.2 关键参数配置
在 `flysync.ini` 中配置数据源及同步过滤规则。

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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 指定同步范围，如 flysync.*
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 恢复参数示例值
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>参数说明</strong>：
- `property=replicator.filter.replicate.do`：控制同步对象范围，如 `flysync.*` 表示同步该 Schema 下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- 恢复参数：`repl_auto_recovery_max_attempts` 默认 30，`repl_auto_recovery_delay_interval` 默认 60s，`repl_auto_recovery_reset_interval` 默认 300s。手册中的其他数值（如 100/10s/300s）为示例值，实际部署需根据业务容忍度调整。

### 3.3 双向冲突处理策略
双向同步可能产生数据冲突。KFS 支持基于时间戳或业务主键的冲突解决策略。建议在配置中启用事务级完整性保护，确保端到端事务一致性。

## 4. 验证测试

### 4.1 HA 高可用验证
模拟主节点故障，观察备节点是否自动接管。
1. 停止主节点服务：`fsrepctl -service replicator stop`。
2. 检查备节点状态：`fsrepctl services`。
3. <strong>预期结果</strong>：备节点状态应变为 `state: ONLINE`，且同步链路未中断。
4. 恢复主节点，确认其重新加入集群。

### 4.2 双向同步验证
1. 在源端 A 写入测试数据。
2. 在目标端 B 查询，确认数据已同步。
3. 在目标端 B 写入测试数据，在源端 A 查询，确认反向同步成功。
4. <strong>性能监控</strong>：通过可视化监控平台查看同步延迟。KFS 最小数据同步延迟可达 <strong>50ms</strong>。
5. <strong>资源监控</strong>：确认同步进程对源系统 CPU 占用率在 <strong>5% 以内</strong>。

⚠️ <strong>警告</strong>：验证断点续传时，需模拟同步进程中断（如 kill 进程），重启后检查是否从断点继续，而非全量重传。

## 5. 常见问题

### Q：KFS HA 部署中，节点地址配置的 `IP:Port::Priority` 格式中，端口和优先级分别代表什么？
A：端口用于 HA 内部通信（示例为 8081），优先级决定主备切换顺序，数值越大优先级越高。需与管控平台端口 8089 区分，避免配置冲突。

### Q：双向同步配置时，如何指定需要同步的表或 Schema？
A：使用 `property=replicator.filter.replicate.do` 参数指定同步范围，如 `flysync.*` 表示同步指定 Schema 下的所有对象。支持异构 DML/DDL 同步。

### Q：如果主节点宕机，KFS 能否自动切换到备节点？数据会丢失吗？
A：KFS 支持自动恢复及断点续传。在事务级一致性保护机制下，切换过程中数据不会丢失，同步链路会自动从断点继续。

### Q：KFS 同步延迟达到 50ms 是正常现象吗？如何监控？
A：是正常性能基线。KFS 具备“亚秒”级同步能力，最小延迟 50ms。可通过 KFS 可视化监控平台查看 `appliedLatency` 指标进行监控。

### Q：KFS 企业版支持哪些异构数据源进行双向同步？
A：企业版支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体支持列表（如 MongoDB V5/V6、YonMatrix 等）需结合具体 KFS 版本确认，建议联系厂商获取最新兼容性矩阵。

## 6. 最佳实践

### 6.1 资源配额与性能优化
- <strong>资源配额</strong>：在资源紧张环境中，建议配置资源配额管理，限制同步进程对源库 CPU 和 IO 的影响。
- <strong>小事务合并</strong>：启用小事务合并入库功能，减少目标端写入开销，提升吞吐量。
- <strong>多线程并行</strong>：开启多线程并行解析与入库，充分利用多核 CPU 资源，提升同步效率。

### 6.2 监控与审计
- <strong>日志管理</strong>：定期轮转 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，避免磁盘占满。
- <strong>审计追踪</strong>：利用 KFS 的审计功能，记录所有同步操作和数据变更，满足合规要求。

💡 <strong>建议</strong>：在生产环境中，建议先在小规模数据上进行双向同步测试，验证冲突解决策略的有效性，再逐步扩大同步范围。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
