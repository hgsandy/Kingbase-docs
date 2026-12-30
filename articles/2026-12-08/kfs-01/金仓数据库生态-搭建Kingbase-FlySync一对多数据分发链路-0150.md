# 金仓数据库生态｜搭建Kingbase FlySync一对多数据分发链路

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0f6ae43e-30f8-4bef-8383-dc11033cd77f.webp)

本文档旨在指导运维工程师快速搭建电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的“一对多”数据分发链路。该场景适用于总部数据中心向多个分支机构实时分发数据的需求。通过配置一个源端 Extract 进程捕获变更日志，KFS 服务端将数据并行分发至多个目标端 Replicator 实例，实现<strong>实时、增量数据同步</strong>。

## 1. 操作目标

### 1.1 场景定义
KFS 面向“数据集中共享与分发”场景，帮助用户将分散数据集中或总部数据分发给多个分支机构。明确支持<strong>总部向多个分支机构 1 对多实时分发数据</strong>的拓扑结构。

### 1.2 适用环境说明
源端/目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。本文以<strong>源端 MySQL</strong> 向<strong>目标端 KingbaseES</strong> 分发为例，演示配置逻辑。

## 2. 环境准备

### 2.1 系统与环境要求
- <strong>源端数据库</strong>：需开启归档模式或 binlog，确保日志可被远程解析。
- <strong>目标端数据库</strong>：需创建同步专用账号，并开启 WAL 日志（KingbaseES 默认开启）。
- <strong>网络</strong>：源端、KFS 服务端、目标端之间网络互通，需开通特定端口白名单。

### 2.2 前置检查清单
- [ ] 确认源端数据库版本在支持列表中（如 Oracle 10g/11g/12c/19c, MySQL 5.5.48/5.7/8.0 等）。
- [ ] 确认 KFS 服务端磁盘空间充足，用于缓冲断点续传数据。
- [ ] 准备同步账号，具备源端只读权限和目标端读写权限。

## 3. 安装部署

### 3.1 KFS 服务端安装
1. 解压安装包至安装目录。
2. 在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
3. 执行校验命令：
   ```bash
   fspm validate
   ```
4. 执行安装命令：
   ```bash
   fspm install
   ```
5. 复制 `license.dat` 到 `install-directory`。
6. 启动服务：
   ```bash
   replicator start
   ```

### 3.2 源端与目标端 Agent 部署
- <strong>源端</strong>：部署 Extract 组件，配置日志解析参数。
- <strong>目标端</strong>：部署 Replicator 组件，配置数据写入参数。
- <strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认所有服务状态为 `state: ONLINE`。

## 4. 配置步骤

### 4.1 源端 Extract 配置
在 `flysync.ini` 中配置源端信息。KFS 通过一个 Extract 进程捕获源库变更，无需为每个目标库单独配置 Extract。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群配置示例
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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围过滤：默认同步所有 flysync.* 下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 服务器 ID，需唯一
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，实际请根据业务容忍度调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

### 4.2 目标端 Replicator 配置（一对多逻辑）
在 `flysync.ini` 中为每个目标库配置独立的 Replicator 实例。KFS 服务端会自动将源端数据分发给这些实例。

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

<strong>注意</strong>：若需配置 HA（高可用），需在 HA 包 `conf` 目录下创建 `config.properties`，仅包含以下四个键：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
<strong>关键约束</strong>：HA 至少 2 台机器 + 1 个虚拟节点。虚拟节点 `nodeId` 端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁。`repl_ha_local_cluster_server_lists` 与 `config.properties` 的 `nodeLists` 成员集合必须完全一致。

### 4.3 管控平台链路定义
1. 登录 KFS 可视化 Web 管理平台。
2. 在“链路管理”中，确认源端 Extract 与多个目标端 Replicator 的关联关系。
3. 设置同步策略：支持<strong>全量+增量</strong>同步，默认开启断点续传。

## 5. 验证测试

### 5.1 连通性测试
执行以下命令检查各组件状态：
```bash
fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令在 60 秒内返回，所有服务状态显示为 `ONLINE`。

### 5.2 数据同步验证
1. 在源端 MySQL 插入测试数据：
   ```sql
   INSERT INTO flysync.test_table VALUES (1, 'test_data');
   ```
2. 在目标端 KingbaseES 查询：
   ```sql
   SELECT * FROM flysync.test_table;
   ```
<strong>预期结果</strong>：目标端应能立即看到新增数据，且 `appliedLastSeqno` 持续增长。

### 5.3 延迟与性能监控
- <strong>监控指标</strong>：通过管控平台查看 `appliedLatency`（同步延迟）。
- <strong>性能基线</strong>：KFS 同步进程对源系统 CPU 占用率在 <strong>5% 以内</strong>，最小数据同步延迟可达 <strong>50ms</strong>。
- <strong>验证方法</strong>：观察管控平台图表，延迟曲线应平稳，无剧烈波动。

## 6. 常见问题

### Q：KFS 的一对多分发拓扑中，源端需要配置多少个 Extract 进程？
A：通常源端只需配置<strong>一个</strong> Extract 进程捕获源数据库的变更日志（Redo/Archive/WAL）。KFS 服务端通过内部队列和并行 Replicator 实例将数据分发给多个目标端，实现逻辑上的一对多。

### Q：如果某个分支目标库宕机，KFS 会如何处理数据？
A：KFS 支持<strong>断点续传</strong>。当目标库不可用时，KFS 服务端会在队列中缓冲数据（需配置足够的磁盘空间）。待目标库恢复后，自动从断点处继续同步，确保数据不丢失。

### Q：一对多同步对源端数据库的性能影响有多大？
A：根据官方指标，KFS 同步进程对源系统 CPU 占用率在 <strong>5% 以内</strong>。支持无侵入式远程日志解析（如 Oracle），对源库业务性能影响极小。

### Q：如何监控一对多链路中各分支的同步延迟？
A：通过 KFS 可视化 Web 管控平台，可以查看每条链路的实时状态，包括同步数据量、延迟时间、传输速率等关键指标，并支持设置阈值告警。

### Q：KFS 是否支持在分发过程中过滤特定表或列？
A：是的，支持通过参数（如 `property=replicator.filter.replicate.do` 等配置项）指定同步范围，可以排除特定表或不需要同步的列，减少网络传输和写入压力。

## 7. 最佳实践

### 7.1 网络与带宽优化
- <strong>传输压缩</strong>：启用 KFS 的数据传输压缩功能，降低网络带宽占用。
- <strong>并行处理</strong>：利用 KFS 的多线程并行解析和并行入库特性，提升吞吐量。

### 7.2 数据过滤与性能调优
- <strong>精确过滤</strong>：在 `flysync.ini` 中配置 `property=replicator.filter.replicate.do`，仅同步业务所需表，避免无效数据分发。
- <strong>小事务合并</strong>：开启小事务合并入库功能，减少目标端数据库的 I/O 压力。
- <strong>极限性能</strong>：单个数据源日增归档量处理能力可达 <strong>5TB</strong>，具体性能需结合硬件配置评估。

---
<strong>💡 建议</strong>：在生产环境部署一对多分发链路时，务必在测试环境验证<strong>[断点续传](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/start_quickly_deploy)</strong>和<strong>自动恢复</strong>功能，确保在网络抖动或目标库维护时数据的一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
