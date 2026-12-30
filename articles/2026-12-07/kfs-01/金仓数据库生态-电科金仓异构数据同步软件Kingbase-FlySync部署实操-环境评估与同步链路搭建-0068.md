# 金仓数据库生态｜电科金仓异构数据同步软件Kingbase FlySync部署实操：环境评估与同步链路搭建

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/253e55e6-b4d0-4505-aadf-4ff299726298.webp)

本文档旨在指导DBA和运维工程师完成 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的部署实操。KFS是一款面向异构数据平台的实时数据同步工具，支持源端与目标端之间的实时增量同步、全量搬迁及双向同步。本文重点涵盖部署前的环境评估、核心配置文件 `flysync.ini` 的编写、同步链路的搭建与验证，以及高可用（HA）模式的关键配置。通过标准化的步骤，确保用户能够快速建立稳定、一致的数据同步链路。

## 1. 操作目标与环境准备

### 1.1 适用场景与版本要求

KFS企业版支持多种同步拓扑部署模式，包括 <strong>1-1、1-N、N-1、双轨并行及双向同步</strong>。它面向异地容灾、数据集中共享及云迁移等场景，能够保证数据不丢失、状态可监控、流转量可统计且结果可校验。

在源端与目标端支持方面，KFS兼容多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括但不限于：
- <strong>关系型数据库</strong>：Oracle (10g-19c), MySQL (5.7/8.0), MariaDB, SQL Server (2008-2019), KingbaseES (V7-V9), 国产数据库, DB2, KADB。
- <strong>开源与大数据</strong>：国产数据库DB, GreatSQL, PostgreSQL, Greenplum, Kafka。

<strong>建议</strong>：部署前请确认源端和目标端的数据库版本在支持列表中。<strong>源端与目标端建议保持KFS软件版本一致</strong>（如均使用C4版本），以避免潜在的不兼容问题。

### 1.2 前置检查清单

在开始安装前，请完成以下检查：
1. <strong>操作系统</strong>：确认服务器架构为 x86_64。
2. <strong>网络端口</strong>：规划并开通以下端口，确保防火墙策略允许通信：
   - RMI端口（默认11000，可自定义）
   - Kufl端口（默认3112，可自定义）
   - 源/目标数据库端口
3. <strong>依赖组件</strong>：准备对应数据库的JDBC驱动包，以及有效的 `license.dat` 文件。

## 2. 部署实操：从解压到启动

### 2.1 安装部署步骤

1. <strong>解压安装包</strong>：
   将KFS安装包解压至安装目录。
   ```bash
   tar -zxvf KingbaseFlySync-xxxx.tar.gz
   ```
   <strong>预期结果</strong>：生成包含 `bin`, `conf`, `lib` 等目录的安装结构。

2. <strong>部署驱动与License</strong>：
   将对应数据库的JDBC驱动拷贝至 `lib` 目录，并将 `license.dat` 放置于安装目录下。

3. <strong>验证目录结构</strong>：
   检查 `bin/fspm` 脚本是否存在且可执行。

### 2.2 关键配置文件 `flysync.ini` 编辑

KFS的核心配置位于 `flysync.ini`。需根据实际拓扑修改以下关键参数：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他默认配置...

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

<strong>⚠️ 警告</strong>：
- <strong>严禁</strong>在生产环境随意修改 `replication-user` 和 `replication-password` 导致断连。
- `role` 必须严格区分：源端设为 `master`，目标端设为 `slave`。
- `master` 参数需填写源端服务的IP地址。
- MySQL源端必须配置唯一的 `serverId`，避免冲突。

### 2.3 服务启动与状态检查

1. <strong>验证配置</strong>：
   执行 `fspm validate` 命令校验 `flysync.ini` 语法。
   ```bash
   ./fspm validate
   ```
   <strong>预期结果</strong>：无报错输出，提示配置合法。

2. <strong>安装服务</strong>：
   ```bash
   ./fspm install
   ```

3. <strong>启动服务</strong>：
   ```bash
   ./replicator start
   ```

4. <strong>验证状态</strong>：
   使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查状态。
   <strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志 `fsrepsvc.log`。

## 3. 同步链路搭建与评估

### 3.1 使用内置评估工具

[KFS企业版内置同步程序评估功能](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，可在启动前检测配置合规性。

1. <strong>执行评估</strong>：
   运行评估命令，系统会自动检查数据源连接、权限及配置参数。
   ```bash
   ./fspm evaluate
   ```
   <strong>预期结果</strong>：生成评估报告，列出“错误”、“警告”和“提示”项。

2. <strong>处理评估结果</strong>：
   - 对于“错误”项，必须修复后方可继续。
   - 对于“警告”或“提示”项（如非关键性能配置），可选择忽略并继续配置。
   - 支持导出评估报告以便归档。

### 3.2 配置同步规则与过滤

通过 `flysync.ini` 中的 `property` 参数控制同步范围：
- `property=replicator.filter.replicate.do=flysync.*`：表示同步 `flysync` 库下的所有表DML。
- 若需同步特定表，可修改为 `flysync.table_a,flysync.table_b`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `replicate.do` 属性控制。

### 3.3 启动同步任务

配置完成后，重启服务使新配置生效：
```bash
./replicator restart
```
<strong>验证点</strong>：登录KFS可视化监控看板，查看同步拓扑中源端与目标端连接状态是否为绿色，并观察同步速率进度。

## 4. 验证测试与故障排查

### 4.1 功能验证方法

1. <strong>源端插入数据</strong>：
   在源端数据库执行 `INSERT` 或 `UPDATE` 操作。
2. <strong>观察目标端</strong>：
   检查目标端数据库是否在 <strong>亚秒级</strong> 内同步了相同数据。
3. <strong>查看监控</strong>：
   在监控看板中确认 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在低位。

### 4.2 数据一致性校验

KFS提供同步结果自动校验功能。若发现数据不一致，系统可提供修复手段。建议在生产环境定期执行全量或增量校验任务，确保数据完整性。

### 4.3 常见问题与解决方案 (FAQ)

### Q：KFS支持哪些数据库作为源端和目标端？版本兼容性如何？
A：KFS企业版支持广泛的异构数据源，包括国产数据库DB, GreatSQL, Oracle (10g-19c), MySQL (5.7/8.0), MariaDB, SQL Server (2008-2019), KingbaseES (V7-V9), 国产数据库(v7/v8), DB2, Kafka, KADB, Greenplum, PostgreSQL等。具体版本需参照产品手册中的详细清单，部署前建议使用内置评估工具进行兼容性检查。

### Q：部署KFS时，`flysync.ini` 中必须修改哪些关键参数？
A：必须根据实际环境修改 `rmi-port` (默认11000), `kufl-port` (默认3112), `role` (源端设为master，目标端设为slave), `master` (源端IP), 以及 `replication-host/port/user/password` 数据库连接信息。若涉及MySQL源端，需确保 `serverId` 唯一。

### Q：如何确认KFS部署成功且同步链路正常？
A：首先检查服务状态是否为 `online`。其次，通过KFS提供的可视化监控看板查看同步拓扑、状态及速率。最后，在源端插入测试数据，观察目标端是否能在亚秒级内同步，并使用内置校验功能验证数据一致性。

### Q：如果同步过程中出现网络抖动或节点故障，KFS如何保证数据不丢失？
A：KFS以事务为单位保证一致性，支持断点续传和自动恢复。当节点故障重启时，同步会自动恢复。可通过配置 `repl_auto_recovery_max_attempts` (默认或自定义尝试次数) 和 `repl_auto_recovery_delay_interval` 来优化恢复行为。

### Q：KFS的高可用(HA)部署需要注意哪些关键配置？
A：HA部署需解压专门的HA压缩包，并重点配置 `property=ha.KVPrefix`，确保源端和目标端的HA存储前缀完全一致。同时，建议配置 `repl_auto_recovery_max_attempts` (如100) 和 `repl_auto_recovery_reset_interval` (如300s) 以增强稳定性。

## 5. 最佳实践与高可用配置

### 5.1 高可用(HA)部署关键参数

若需部署HA模式，需使用HA安装包，并在 `flysync.ini` 中配置HA相关参数：

```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>⚠️ 警告</strong>：
- `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 必须列出同一集群的全部节点，成员集合完全一致。
- 目标端 `local` 列表放目标集群成员，`master` 列表放源集群成员，<strong>两者不得混列</strong>。
- HA至少需要 <strong>2台机器 + 1个虚拟节点</strong>。虚拟节点的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- 未达到半数节点在线时，HA不会选主。

### 5.2 性能优化建议

1. <strong>恢复参数调优</strong>：
   默认恢复参数为 `repl_auto_recovery_max_attempts=30`, `repl_auto_recovery_delay_interval=60s`, `repl_auto_recovery_reset_interval=300s`。若网络环境较差，可适当增加 `repl_auto_recovery_max_attempts` 和 `repl_auto_recovery_delay_interval`，但需注意这仅是示例值，应根据实际网络抖动情况调整。

2. <strong>监控看板使用</strong>：
   充分利用可视化监控看板，重点关注 `appliedLatency`（同步延迟）。若延迟持续升高，需检查源端数据库性能或网络带宽。

3. <strong>日志排查</strong>：
   遇到问题时，优先查看 `fsrepsvc.log`（服务日志）、`failure_record_file.log`（故障记录）和 `replicator-user.log`（同步日志）。<strong>不要</strong>查找不存在的 `flysync.log`。

通过遵循上述步骤，您可以快速完成KFS的部署与验证，建立稳定可靠的数据同步链路。具体兼容性建议向厂商确认，以确保最佳运行效果。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
