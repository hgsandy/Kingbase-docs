# 金仓数据库生态｜Kingbase FlySync实现多源数据分发：拓扑搭建实操指南

本文旨在指导运维工程师使用电科金仓异构数据同步软件Kingbase FlySync（简称KFS）搭建多源数据分发拓扑。通过配置 Extract、Data Pump 和 Replicat 进程，实现从多种主流关系型数据库向单一目标库的实时同步。操作环境需确保网络连通、权限充足，并遵循 KFS 的标准安装链路。

## 1. 操作目标与环境准备

### 1.1 构建多源到单点的数据分发链路
KFS 支持一对一、一对多、多对一及级联等多种同步拓扑。在多源汇聚场景下，多个源端（如多种主流关系型数据库）的变更数据被独立捕获，经传输层汇聚后，由目标端的 Replicat 进程统一应用。这种架构适用于数据集中共享与分发场景，确保<strong>异构数据源之间大规模增量数据的任意方向流转</strong>。

### 1.2 系统要求与依赖项检查
在部署前，需确认源端数据库处于归档模式或开启 Binlog，并创建具备读取权限的同步用户。目标端需预留足够的存储空间以处理初始搬迁与实时增量数据。

### 1.3 前置检查清单
- <strong>网络</strong>：源端、目标端及 KFS 服务器间需互通，开放 RMI、KUFL 及数据库端口。
- <strong>权限</strong>：确保同步用户对源端数据字典、日志及目标端表空间有读写权限。
- <strong>日志</strong>：确认源端日志保留策略满足断点续传需求，避免日志被过早清理。

## 2. KFS安装部署与基础配置

### 2.1 KFS服务端与客户端安装步骤
KFS 的安装遵循标准命令行形态，需在安装用户 `$HOME` 目录下完成配置。

1. 解压安装包。
2. 编写 `flysync.ini` 配置文件。
3. 执行校验与安装。
4. 部署 License 文件。
5. 启动服务并验证状态。

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装
fspm install

# 3. 复制 License 到安装目录
cp license.dat /opt/kfs/install/

# 4. 启动 replicator
replicator start
```

### 2.2 关键配置文件解析
`flysync.ini` 是核心配置，需定义源端（Extract）、传输（Pump）及目标端（Replicat）的角色与连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 相关配置，按需开启
repl_ha_cluster_mode=true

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
# 过滤规则，按需定制同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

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

### 2.3 启动KFS管理进程与管理器验证
安装完成后，需验证服务状态。

```bash
# 查看服务状态，预期结果为 state: ONLINE
fsrepctl services
```

⚠️ <strong>警告</strong>：若状态显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志文件，确认端口占用或网络连通性问题。

## 3. 多源数据分发拓扑搭建实操

### 3.1 场景定义：多源到目标
本场景配置两个源端（多种主流关系型数据库）向单一目标端（金仓数据库）进行数据分发。KFS 通过独立的 Extract 进程捕获各源端变更，确保<strong>数据一致性比对和修复</strong>能力在汇聚过程中依然有效。

### 3.2 配置源端Extract进程捕获变更
为每个源端配置独立的 `[source_name]` 段。以 MySQL 为例，需指定 `datasource-type=mysql` 及连接参数。
datasource-mysql-conf=<my.cnf 路径>

```ini
[mysql_source_1]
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

### 3.3 配置Data Pump进程进行网络传输
Data Pump 负责将 Extract 产生的数据通过 KUFL 协议传输至目标端。在 `flysync.ini` 中，Pump 通常与 Extract 配置在同一节点，或通过 `repl_ha_local_cluster_server_lists` 指定传输路径。

### 3.4 配置目标端Replicat进程应用数据
目标端配置 `[target_name]` 段，指定 `role=slave` 及目标数据库连接信息。

```ini
[kes_target]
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

### 3.5 高级配置：数据过滤与按需定制同步
KFS 支持通过正则表达式进行数据对象过滤，实现按需定制同步。

```ini
# 仅同步 flysync 模式下的特定表
property=replicator.filter.replicate.do=flysync.table_1,flysync.table_2
```

## 4. 验证测试与链路监控

### 4.1 基础链路连通性测试
执行 `fsrepctl wait -state ONLINE -limit 60` 等待进程上线。预期结果为所有进程状态变为 `ONLINE`。

### 4.2 实时同步延迟与吞吐量验证
使用 `fsrepctl stats replicator` 查看 `appliedLatency` 字段。<strong>同步状态只用 `state: ONLINE / OFFLINE / ERROR`</strong>，配合 `appliedLastSeqno` 增长情况判断同步进度。

### 4.3 数据一致性比对与修复机制验证
在同步过程中，KFS 支持断点续传。若发生中断，重启服务后自动从断点继续。可通过比对源端与目标端的记录数验证<strong>数据一致性保障</strong>能力。

## 5. 常见问题与快速解决方案

### Q: 源端日志解析失败怎么办？
A: 检查源端数据库日志模式是否开启，并确认 `replication-user` 具有读取权限。查看 `failure_record_file.log` 获取具体错误码。

### Q: 目标端应用进程中断如何恢复？
A: 检查网络连通性及目标端数据库状态。若因目标端锁表导致中断，解锁后重启 Replicat 进程，KFS 将自动从断点续传。

### Q: 异构数据类型转换异常处理
A: KFS 内置异构转换能力，若出现类型不匹配，需在 `flysync.ini` 中检查 `datasource-type` 配置，或联系厂商确认特定版本的兼容性。

## 6. 最佳实践建议

### 6.1 高可用拓扑设计建议
建议采用 HA 集群部署，配置至少 2 台机器加 1 个虚拟节点。虚拟节点仅参与仲裁，不承载同步负载，确保<strong>未达到半数节点在线时 HA 不会选主</strong>，避免脑裂。

### 6.2 性能调优与资源隔离
在多源汇聚场景下，建议调整 `repl_auto_recovery_max_attempts` 等恢复参数。默认示例值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`，可根据实际网络延迟调整。

💡 <strong>建议</strong>：在配置 `flysync.ini` 时，务必区分源端集群（`repl_ha_master_cluster_*`）与目标端集群（`repl_ha_local_cluster_*`）的节点列表，不得混列，以确保 HA 切换逻辑正确。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
