# 金仓数据库生态｜搭建数据中台实时接入链路：Kingbase FlySync部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/53066dc0-5540-449d-9b93-dfdd01e79bed.webp)

本文旨在为运维工程师提供一份可操作的实操指南，指导如何基于电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)搭建数据中台实时数据接入链路。KFS 是一款面向异构数据平台间实现实时、增量数据同步的软件，主要面向异地容灾、数据集中共享与分发、数据分析平台建设等场景。通过部署管控平台、服务中心及同步程序，可构建高可用、断点续传的实时数据链路，满足数据中台对亚秒级低延迟同步的需求。

## 1. 操作目标与适用环境

### 1.1 操作目标
本次操作的目标是在 Linux 环境下完成 KFS 核心组件的安装与配置，建立源端数据库到目标端数据库的实时同步链路。操作完成后，应实现数据从源端到目标端的自动捕获、传输与应用，并具备故障后的断点续传能力。

### 1.2 适用环境说明
本指南适用于已采购 KFS 的 DBA 和运维工程师。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为异构数据源，本文以 MySQL 作为源端、KingbaseES（KES）作为目标端进行演示。KES 版本默认 V9；若使用 V8/V7 版本，请确保知识库证据明确支持，并保持全文版本一致。

## 2. 环境准备

### 2.1 系统依赖与前置检查
在开始安装前，请确保目标服务器满足以下基础条件：
1. <strong>操作系统</strong>：支持主流 Linux 发行版（如 CentOS 7+、Ubuntu 18.04+）。
2. <strong>用户权限</strong>：建议使用非 root 用户（如 `kfsuser`）进行安装，避免权限冲突。
3. <strong>JDK 环境</strong>：KFS 管控平台依赖 Java 运行环境，请确保已安装 JDK 1.8 或更高版本，并配置 `JAVA_HOME` 环境变量。

### 2.2 网络与安全策略规划
KFS 各组件间通过特定端口通信，需在防火墙中开放相应端口。
- <strong>管控平台（Console）</strong>：默认 HTTP 端口 <strong>8089</strong>。
- <strong>服务中心（Manager）</strong>：默认端口 <strong>8090</strong>。
- <strong>比对服务（Compare）</strong>：默认端口 <strong>8091</strong>。
- <strong>RMI/JMX 通信</strong>：默认端口 <strong>11000/11001</strong>。
- <strong>KUFL 日志解析端口</strong>：默认端口 <strong>3112</strong>（源端）/ <strong>3113</strong>（目标端）。

⚠️ <strong>警告</strong>：请勿将 8088 端口配置为默认管控端口，官方无此依据。若生产环境需修改默认端口，请确保所有节点间网络互通且防火墙策略已更新。

## 3. 安装部署

### 3.1 解压与初始化
将安装包上传至服务器指定目录，并解压。
```bash
# 假设安装包为 flysync.tar.gz，解压至 /opt/kfs
tar -zxvf flysync.tar.gz -C /opt/kfs/
```
预期结果：`/opt/kfs` 目录下生成 `bin`、`conf`、`lib` 等标准目录结构。

### 3.2 编写配置文件
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，需包含 `[defaults]` 及源/目标端服务段。

<strong>关键步骤</strong>：确保 `[defaults]` 段中 `install-directory` 指向实际安装路径，且 `profile-script` 指向用户环境变量文件。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置示例，需根据实际拓扑调整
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
# 过滤规则示例
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值，实际部署请根据业务容忍度调整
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

### 3.3 安装与启动
使用 `fspm` 工具进行校验和安装。
```bash
# 1. 校验配置
fspm validate

# 2. 执行安装（生成 profile-script）
fspm install

# 3. 复制 License 文件
cp license.dat /opt/kfs/install/

# 4. 启动同步程序
replicator start
```
预期结果：`replicator` 进程启动成功，后台日志无报错。

## 4. 配置步骤

### 4.1 高可用（HA）配置要点
若需构建高可用同步链路，需配置 HA 集群。
1. <strong>拓扑约束</strong>：HA 至少需要 2 台物理机器 + 1 个虚拟节点。虚拟节点的 `nodeId` 端口应设为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
2. <strong>配置一致性</strong>：`flysync.ini` 中的 `repl_ha_local_cluster_server_lists`（目标端集群）与 `repl_ha_master_cluster_server_lists`（源端集群）必须与 `config.properties` 中的 `nodeLists` 保持成员集合完全一致。
3. <strong>选主逻辑</strong>：未达到半数节点在线时，HA 不会进行主备切换。

### 4.2 同步链路参数调优
在 `flysync.ini` 中，通过 `property` 键控制同步范围。
- <strong>数据范围控制</strong>：`property=replicator.filter.replicate.do` 定义了同步的对象范围（如表、库）。
- <strong>恢复策略</strong>：`repl_auto_recovery_max_attempts` 等参数控制故障后的自动恢复尝试次数与间隔。默认示例值为 30 次、60s 间隔、300s 重置间隔，<strong>此为示例值</strong>，生产环境建议根据网络稳定性调整。

## 5. 验证测试

### 5.1 服务状态检查
启动同步程序后，使用 `fsrepctl` 命令检查服务状态。
```bash
# 查看整体服务状态
fsrepctl services

# 查看特定服务状态
fsrepctl -service replicator status
```
预期结果：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

### 5.2 实时同步链路验证
1. <strong>源端写入测试</strong>：在 MySQL 源端插入测试数据。
2. <strong>目标端核对</strong>：在 KES 目标端查询对应表。
3. <strong>延迟监控</strong>：通过管控平台或命令行查看 `appliedLatency`。企业版支持最小数据同步延迟 <strong>50ms</strong>，标准版应达到亚秒级。

### 5.3 数据一致性校验
KFS 支持同步结果自动校验。执行比对服务后，查看差异报告。若发现不一致，可使用内置修复功能进行修复，确保数据中台数据的准确性。

## 6. 常见问题

### Q: 同步延迟过高排查
A: 首先检查网络带宽与延迟；其次确认源端数据库负载，避免高峰期日志解析阻塞；最后检查 `flysync.ini` 中的 `repl_auto_recovery_*` 参数是否设置过短导致频繁重试。

### Q: 断点续传失效处理
A: 确保 `flysync.ini` 中 `repl_auto_recovery_max_attempts` 大于 0。若节点故障重启，KFS 应自动从上次检查点恢复。若失效，请检查 `fsrepsvc.log` 中的错误码，确认是否因元数据损坏导致。

### Q: 源端日志解析失败
A: 检查源端数据库是否开启了归档日志（Archive Log）或 Binlog。对于 MySQL，需确保 `binlog_format=ROW` 且 `binlog_row_image=FULL`。若使用 Oracle，需确保归档模式正常且 `supplemental log` 已开启。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，<strong>务必开启同步记录审计功能</strong>。KFS 支持详细的同步日志记录，包括 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。定期轮转这些日志文件，并配置监控告警，以便在出现 `state: ERROR` 时第一时间介入处理。

💡 <strong>建议</strong>：对于数据中台场景，<strong>建议配置心跳检测与自动恢复机制</strong>。通过合理设置 `repl_auto_recovery_delay_interval`，可以在网络抖动时避免频繁切换，同时保证在故障恢复后能快速重新同步，确保数据中台接入链路的稳定性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
