# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/dac0f444-53cc-4c2d-a5c5-e5128b732a7b.webp)

本文档旨在为DBA和运维工程师提供电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的端到端部署指南。KFS是一款独立于KingbaseES数据库的实时数据同步工具，专为异构数据平台间的实时增量同步、异地容灾、数据集中共享及云迁移场景设计。通过本文档，读者将掌握从环境准备、安装部署、核心配置到链路验证的完整实操流程，确保同步链路“跟着做就能跑通”。

## 1. 操作目标与适用环境

### 1.1 本文档目标：从部署到验证的端到端实操
本指南的核心目标是帮助读者快速搭建KFS运行环境，并建立源端至目标端的可靠数据同步链路。我们将重点覆盖**高可靠性配置**、**双向同步链路搭建**以及**数据一致性校验**。KFS具备断点续传和故障自动恢复能力，以事务为单位保证交易完整性，确保数据不丢失、状态可监控、流转数据量可统计。

### 1.2 适用环境：操作系统与数据库兼容性概览
KFS支持广泛的异构数据源。源端和目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括Oracle（10g至19c，支持RAC等集群）、MySQL（5.7/8.0）、PostgreSQL（10-13）、SQL Server（2008-2019）、国产数据库、DB2等。
**关键提示**：KFS作为同步工具，不承载业务数据存储与查询，与KingbaseES数据库互补。部署前请确认源端数据库已开启必要的日志归档或CDC功能。

## 2. 环境准备与前置检查

### 2.1 系统资源要求
KFS设计注重对源系统资源的低侵入性。在标准配置下，同步进程对源系统CPU占用率控制在5%以内。对于1C2G的测试环境，增量同步能力约为文档给出的吞吐口径/天；在生产环境中，单数据源日增归档量极限可达5TB。全量搬迁性能需结合具体硬件配置评估，建议预留充足的磁盘I/O空间用于中间文件存储。

### 2.2 网络与端口规划
部署前需规划以下关键端口，确保防火墙策略放行：
- **RMI端口**：默认11000，用于服务间通信。
- **KUFL端口**：默认3112，用于日志解析传输。
- **管控平台**：默认8089。
- **服务中心**：默认8090。
- **比对服务**：默认8091。
⚠️ **警告**：请勿将8088、8080或8081作为默认端口写入配置，可能导致服务冲突。

### 2.3 源端与目标端数据库前置配置
- **源端**：创建同步专用用户（如`sync_user`），赋予读取日志和查询字典的权限。
- **目标端**：创建同步专用用户，赋予表创建、插入、更新及DDL执行权限。
- **网络**：确保KFS服务器能双向访问源端和目标端的数据库端口。

## 3. KFS安装部署实操

### 3.1 安装包解压与环境变量配置
1. 将KFS安装包上传至服务器指定目录。
2. 解压安装包：
   ```bash
   tar -zxvf kfs-installer.tar.gz -C /opt/
   ```
3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，所有服务参数均在此定义。

### 3.2 服务启动与进程验证
1. 执行完整性校验，确保配置文件语法正确：
   ```bash
   fspm validate
   ```
   **预期结果**：无报错输出，提示校验通过。
2. 执行安装命令，生成必要的脚本和环境变量：
   ```bash
   fspm install
   ```
3. 将 `license.dat` 复制到安装目录：
   ```bash
   cp license.dat /opt/kfs/install/
   ```
4. 启动同步服务：
   ```bash
   replicator start
   ```

### 3.3 验证方法：检查进程状态与端口监听
启动后，使用以下命令检查服务状态：
```bash
fsrepctl services
```
**预期结果**：
- 看到服务列表，且关键服务的 `state` 显示为 `ONLINE`。
- 若需等待特定状态，可使用：`fsrepctl wait -state ONLINE -limit 60`。
- 检查端口监听：`netstat -tlnp | grep -E '11000|3112|8089'`，确保RMI和KUFL端口正常监听。

## 4. 核心配置步骤

### 4.1 关键配置文件参数详解
在 `flysync.ini` 中，需配置 `[defaults]` 段，包含安装路径、RMI端口及HA集群模式。
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
```
**关键配置**：`repl_ha_cluster_mode=true` 启用高可用模式。HA集群至少需要2台机器加1个虚拟节点，虚拟节点仅参与仲裁，不承载同步。

### 4.2 数据源连接配置
配置源端（如MySQL）和目标端（如KingbaseES）的连接信息。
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
```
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
**注意**：源端和目标端的 `members` 列表必须准确反映实际集群节点，不得混列。

### 4.3 同步范围与过滤规则配置
默认情况下，KFS解析所有表对象的DML。若需指定同步范围，使用以下参数：
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
**预期结果**：仅同步 `flysync` 模式下的对象。可通过正则表达式精确控制同步的表、列，或过滤特定DDL。

### 4.4 并行化与性能优化参数设置
为提升同步性能，可配置并行解析和入库：
```ini
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
**说明**：`repl_auto_recovery_max_attempts`、`repl_auto_recovery_delay_interval` 和 `repl_auto_recovery_reset_interval` 为恢复参数默认值，确保在断网或故障后能自动重试恢复。

## 5. 验证测试：链路连通性与数据同步

### 5.1 基础链路验证
在配置完成后，执行以下命令验证链路连通性：
```bash
fsrepctl status
```
**预期结果**：
- 看到 `state: ONLINE`。
- `appliedLastSeqno` 数值持续增长。
- `appliedLatency` 保持在毫秒级（最小延迟可达50ms）。

### 5.2 实时同步验证
1. 在源端执行DML操作（INSERT/UPDATE/DELETE）。
2. 观察目标端数据是否实时同步。
3. 检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`，确认无报错。

### 5.3 数据一致性校验
KFS支持强大的数据校验功能，包括分区子表校验和逻辑标记（I/D/U）一致性校验。
1. 手动触发校验任务。
2. 查看校验结果，确认源端与目标端数据一致。
3. 若发现不一致，KFS支持自动修复或跳过错误记录。

## 6. 常见问题与快速解决方案 (FAQ)

### Q：KFS安装后，如何确认服务已正常启动且端口监听正确？
A：执行 `fsrepctl services` 查看状态是否为 `ONLINE`，并使用 `netstat` 检查11000和3112端口是否监听。

### Q：如何配置KFS仅同步特定表或特定Schema，而不同步全部数据？
A：修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do`，使用正则表达式指定需要同步的表对象，如 `schema.table.*`。

### Q：部署过程中遇到“源端日志解析失败”或权限不足，该如何排查？
A：首先检查源端数据库用户是否具备读取日志和查询字典的权限。其次，确认网络连通性及KUFL端口是否被防火墙拦截。对于Oracle源端，需确保无侵入式远程日志解析权限已正确配置。

### Q：KFS是否支持双向同步？如何实现双活容灾？
A：支持。KFS具备双向同步能力，可配置两条反向同步链路，实现双活容灾。需确保两端均配置为master或slave角色，并避免循环同步冲突。

### Q：数据同步完成后，如何验证源端和目标端数据的一致性？
A：使用KFS内置的数据校验功能，支持手动、定时或定期执行校验任务。可针对分区子表进行校验，并查看逻辑标记（I/D/U）的一致性报告。

## 7. 最佳实践与运维建议

### 7.1 高可用与容灾部署建议
建议采用HA集群部署，至少包含2台物理机器和1个虚拟节点。虚拟节点仅参与选主仲裁，不承载同步负载。当未达到半数节点在线时，HA不会发生主节点切换，确保数据一致性。

### 7.2 性能调优：并行度与批处理大小
在生产环境中，建议开启多处理器和多线程并行解析/入库。通过调整 `maxRowBatchSize` 等参数优化小事务合并入库效率。同时，启用数据传输压缩（含KUFL中间文件存储/传输压缩），以降低网络带宽压力。

### 7.3 监控与审计：同步状态可视化
定期查看 `failure_record_file.log` 以排查同步失败记录。KFS支持同步记录审计，建议开启审计功能，以便追踪数据流转全生命周期。对于关键业务，建议配置定时校验任务，确保数据长期一致性。

💡 **建议**：在生产环境变更前，务必先在测试环境验证 `flysync.ini` 配置，特别是HA集群节点列表和同步过滤规则，避免因配置错误导致同步中断或数据不一致。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
