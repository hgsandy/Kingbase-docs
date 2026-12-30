# 金仓数据库生态｜Kingbase FlySync异构实时数据集成实操指南

本文档旨在指导已采购 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 的DBA和运维工程师，快速完成异构数据源之间的实时同步配置与验证。KFS 是一款高性能、高可用的数据集成平台，基于增量日志解析技术，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的任意方向流转。

**操作目标**：通过可视化管控平台完成 KFS 安装、数据源注册、同步任务配置及一致性比对。**适用环境**：Linux 操作系统，源端与目标端网络互通，具备 root 或 sudo 权限。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次实操的核心是构建一条**端到端的事务级数据完整性**链路。KFS 支持一对一、一对多、多对一及级联等多种拓扑结构，确保数据在异构环境间的高可用流转。

### 1.2 系统与环境要求
- **操作系统**：主流 Linux 发行版（如 CentOS 7+/Ubuntu 18.04+）。
- **网络要求**：源端与目标端之间低延迟通信，防火墙需放行 KFS 服务端口。
- **资源要求**：建议部署节点内存不低于 4GB，CPU 核心数根据同步吞吐量评估。

### 1.3 前置检查清单
- [ ] 确认源端数据库已开启归档日志（如 Oracle Archive Log, MySQL binlog）。
- [ ] 确认同步用户具备足够的读取权限（如 `REPLICATION CLIENT` 或等效权限）。
- [ ] 检查防火墙策略，确保管控平台（默认 8089/8090/8091）及 RMI/KUFL 端口（11000/3112）畅通。

## 2. 安装部署指南

### 2.1 管控平台与服务安装
KFS 的安装依赖于 `fspm` 工具链。请遵循标准命令行形态进行部署。

1.  **解压安装包**：将安装包解压至安装目录。
2.  **编写配置文件**：在安装用户 `$HOME` 下创建 `flysync.ini`。
3.  **校验配置**：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法。
4.  **执行安装**：执行 `fspm install`。
5.  **部署 License**：复制 `license.dat` 到 `install-directory`。
6.  **启动服务**：执行 `replicator start`。

⚠️ **警告**：请勿使用 `export KFS_HOME` 或 `RMI_PORT` 等环境变量，KFS 配置统一写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 自动更新 profile-script。

### 2.2 服务启动与端口验证
安装完成后，需验证关键服务是否在线。

```bash
# 查看服务状态，预期看到 state: ONLINE
fsrepctl services
```

**预期结果**：
- 管控平台端口：**8089**（默认）
- 服务中心端口：**8090**（默认）
- 比对服务端口：**8091**（默认）
- RMI 端口：**11000**
- KUFL 端口：**3112**

**验证方法**：
执行 `fsrepctl services` 后，确认关键服务状态为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 和 `failure_record_file.log` 日志。

💡 **建议**：在生产环境中，建议通过防火墙策略严格限制 11000/11001（RMI/JMX）和 3112（KUFL）端口的访问来源，仅允许 KFS 节点间通信，以增强安全性。

## 3. 实时同步配置实操

### 3.1 数据源注册
在可视化管控平台中，首先注册源端和目标端数据源。KFS 支持异构数据源，例如从多种主流关系型数据库、开源数据库同步至其他商业方案或云数据库等。

1.  登录管控平台（默认地址 `http://<IP>:8089`）。
2.  进入“数据源管理”，点击“新增”。
3.  填写连接信息（Host, Port, User, Password）。
4.  测试连接，确保元数据获取成功。

### 3.2 同步任务创建与参数配置
创建同步任务时，需指定拓扑结构（如 Master-Slave）及同步方向。

**关键配置示例**（`flysync.ini` 片段）：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群配置示例，需根据实际拓扑调整
repl_ha_cluster_mode=true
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，需根据实际环境调整）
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

**注意**：
- `property=replicator.filter.replicate.do` 用于指定同步范围，例如 `flysync.*` 表示同步该库下所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- HA 配置中，`repl_ha_local_cluster_*` 用于目标端集群，`repl_ha_master_cluster_*` 用于源端集群，**严禁混列**。

### 3.3 关键参数说明
- **过滤参数**：通过 `property=replicator.filter.replicate.do` 精确控制同步对象，避免无效数据同步。
- **并发控制**：KFS 支持多处理器、多线程并行解析与入库，建议根据源端 CPU 负载（建议占用率 <5%）调整并行度。

## 4. 验证测试与监控

### 4.1 连通性与元数据验证
在任务启动前，务必验证链路连通性。

**验证方法**：
在管控平台点击“测试同步”，观察日志输出。应看到 `state: ONLINE` 且无报错。

### 4.2 实时同步链路测试
1.  在源端插入测试数据。
2.  观察目标端数据是否实时到达。
3.  **性能指标**：KFS 最小数据同步延迟可达 **50ms**，单数据源日增归档量极限支持 **≤5TB**。

**验证方法**：
使用 `fsrepctl wait -state ONLINE -limit 60` 等待服务稳定。监控 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否保持在低位。

### 4.3 数据一致性比对
KFS 提供端到端的数据一致性比对和修复功能。

**操作步骤**：
1.  在管控平台进入“数据比对”模块。
2.  选择源端和目标端表。
3.  执行全量或增量比对。

**预期结果**：
比对服务（端口 8091）应返回一致性报告。若发现不一致，KFS 支持自动或手动修复，确保**端到端的事务级数据完整性**。

## 5. 常见问题与快速解决

### Q: KFS 管控平台的默认端口号是多少？
A: 管控平台默认端口为 **8089**，服务中心默认端口为 **8090**，比对服务默认端口为 **8091**。HA 示例中使用的 8081 仅为示例端口，非官方默认值。请确保防火墙放行这些端口。

### Q: KFS 支持哪些异构数据源？是否支持多种主流数据库之间的同步？
A: KFS 企业版支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列等。**支持** Oracle 与 KingbaseES 之间的双向或单向实时同步。

### Q: 如何配置 KFS 以实现最小延迟（50ms）并确保 CPU 占用率低于 5%？
A: 1. 启用多线程并行解析与入库。2. 启用 KUFL 中间文件存储/数据传输压缩。3. 合理设置资源配额，限制同步进程对源系统的 CPU 占用率。4. 确保网络带宽充足，避免传输瓶颈。

### Q: 同步任务中断后，KFS 是否支持断点续传？如何验证数据一致性？
A: **支持**。KFS 具备高容错能力，支持数据库重启、主备集群切换、同步软件故障后的断点续传及自动恢复。验证一致性可通过管控平台的“数据比对”功能，或监控 `appliedLastSeqno` 的连续性。

### Q: 在配置同步范围时，如何使用 `replicate.do` 参数过滤特定表或库？
A: 在 `flysync.ini` 或任务配置中，使用 `property=replicator.filter.replicate.do`。例如，`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表；若需过滤特定表，可使用通配符或正则表达式（具体语法参考版本文档）。

## 6. 最佳实践建议

### 6.1 资源配额与性能优化
- **CPU 保护**：KFS 同步进程对源系统的 CPU 占用率应控制在 **5% 以内**。建议在 `flysync.ini` 中配置资源配额，防止同步任务拖垮业务数据库。
- **压缩传输**：启用 KUFL 压缩和传输压缩，可显著降低网络带宽占用，提升吞吐量。
- **小事务合并**：启用小事务合并入库功能，减少目标端的 I/O 压力。

### 6.2 高可用与容错配置
- **HA 拓扑**：HA 至少需要 **2 台机器 + 1 个虚拟节点**。虚拟节点（如 `IP:-1::0`）只参与仲裁，不承载同步。
- **节点在线检查**：未达到半数节点在线时，HA 不会选主。在配置切换步骤前，必须核对节点数量与在线状态。
- **自动恢复**：配置 `repl_auto_recovery_max_attempts=30`（示例值，默认 30）、`repl_auto_recovery_delay_interval=60s`（示例值，默认 60s）、`repl_auto_recovery_reset_interval=300s`（示例值，默认 300s），以实现故障后的自动重试与恢复。

💡 **建议**：在生产环境中，定期执行数据一致性比对，并保留比对日志。对于关键业务，建议采用**级联拓扑**，将同步负载分散到多个从节点，避免单点瓶颈。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
