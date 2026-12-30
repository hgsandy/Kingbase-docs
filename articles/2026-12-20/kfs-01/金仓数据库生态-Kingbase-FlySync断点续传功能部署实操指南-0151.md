# 金仓数据库生态｜Kingbase FlySync断点续传功能部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8ecd70cc-e52b-42ed-8450-db82d73b895e.webp)

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)作为独立于数据库运行的数据同步软件，具备高容错能力，支持断点续传。本文旨在指导运维工程师在异构数据同步场景中，通过标准命令行配置KFS，确保在网络抖动、数据库重启或进程崩溃等异常场景下，同步链路能自动恢复并从断点继续，无需人工干预重传全量数据。

## 操作目标与适用环境

本指南适用于已采购KFS的企业版用户。操作目标是配置KFS的自动恢复与断点续传机制，确保在源端/目标端服务器故障、数据库故障、网络中断或同步程序故障等异常场景下，KFS能从特定断点处继续解析，<strong>保证数据不重复、不丢失</strong>。

适用环境包括：
- <strong>操作系统</strong>：支持的主流Linux发行版（如CentOS、Ubuntu等）。
- <strong>数据库环境</strong>：源端和/或目标端为多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>网络环境</strong>：源端、KFS服务器、目标端之间网络互通，且具备稳定的心跳检测条件。

## 环境准备与前置检查

在开始部署前，需确认KFS版本为企业版，并检查源端数据库的日志保留策略。

<strong>前置检查清单：</strong>
- [ ] 确认KFS版本为企业版（基于能力矩阵支持断点续传）。
- [ ] 检查源库与KFS服务器、KFS服务器与目标库之间的网络连通性。
- [ ] 确认源库日志保留策略满足断点续传所需的回溯时间窗口。

<strong>⚠️ 警告：</strong> 若源库归档日志保留时间过短，当故障恢复时间超过保留窗口时，KFS将无法找到对应的日志位点，导致同步中断且无法自动续传。请务必在源库侧配置足够的归档日志保留时间。

## 安装部署与配置

KFS的安装部署遵循标准链路：解压安装包 → 在安装用户 $HOME 写 flysync.ini → `fspm validate` → `fspm install` → 复制 license.dat 到 install-directory → `replicator start`。

### 步骤1：配置 flysync.ini

在 `$HOME` 目录下创建或编辑 `flysync.ini` 文件。为确保断点续传能力生效，需配置自动恢复参数及HA集群信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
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

<strong>关键参数说明：</strong>
- `repl_auto_recovery_max_attempts=30`：自动恢复最大尝试次数，<strong>示例值为30</strong>，可根据网络稳定性调整。
- `repl_auto_recovery_delay_interval=60s`：自动恢复延迟间隔，<strong>示例值为60s</strong>。
- `repl_auto_recovery_reset_interval=300s`：自动恢复重置间隔，<strong>示例值为300s</strong>。

<strong>预期结果：</strong> 配置文件语法正确，HA集群节点列表完整。

<strong>验证方法：</strong>
执行以下命令校验配置：
```bash
fspm validate
```
若输出无报错，则配置通过。

### 步骤2：安装与启动

执行安装命令，复制许可证文件，并启动服务。

```bash
# 1. 安装
fspm install

# 2. 复制许可证
cp license.dat /opt/kfs/install/

# 3. 启动服务
replicator start
```

<strong>预期结果：</strong> 服务进程正常启动，日志中无报错。

<strong>验证方法：</strong>
使用 `fsrepctl` 查看服务状态，确认 `state: ONLINE`。
```bash
fsrepctl services
# 或
fsrepctl -service replicator status
```
输出中应包含 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

## 验证测试：断点续传能力

通过模拟故障场景，验证KFS的断点自动续传能力。

### 测试1：模拟网络中断恢复

1. <strong>操作</strong>：在同步运行中，暂时阻断KFS与源库/目标库的网络连接（如使用iptables DROP规则）。
2. <strong>恢复</strong>：恢复网络。
3. <strong>验证方法</strong>：观察KFS进程日志，确认是否自动重连并继续处理后续日志位点，无数据丢失提示。

### 测试2：模拟数据库重启

1. <strong>操作</strong>：重启源端或目标端数据库服务。
2. <strong>验证方法</strong>：数据库启动后，KFS进程应能自动重新连接并继续同步。检查目标端数据一致性，确认未出现重复数据或数据缺口。

### 测试3：模拟进程崩溃

1. <strong>操作</strong>：强制杀掉KFS的Extract或Apply进程。
2. <strong>验证方法</strong>：重启KFS服务，检查是否从上次检查点（Checkpoint）或日志位点继续，而非从头开始。

<strong>💡 建议：</strong> 在生产环境中，建议配置监控告警，对“暂停”、“重试”、“位点滞后”等状态设置告警，以便及时发现并介入。

## 常见问题

### Q：断点续传失败，提示“日志文件缺失”怎么办？
A：检查源库归档日志保留策略，确保KFS所需的日志文件未被删除。清理KFS缓存的无效位点信息。

### Q：网络频繁抖动导致同步反复中断？
A：调整心跳检测间隔和重连退避策略，增加 `repl_auto_recovery_max_attempts` 的值。

### Q：断点续传后，目标端数据与源端不一致？
A：检查是否有手动插入/删除操作，或配置了不正确的数据过滤规则。使用KFS提供的数据校验工具进行比对。

### Q：如何查看当前的断点位置（位点）？
A：通过KFS管理界面查看进程状态中的“Last Read/Write Position”或相关日志字段。

### Q：断点续传对源库性能影响大吗？
A：具体影响指标需参考官方性能测试报告。通常，持续挖掘日志会产生一定IO和CPU负载，建议在生产环境进行压力测试评估。

## 最佳实践

1. <strong>日志保留策略</strong>：务必在源库侧配置足够的归档日志保留时间，以覆盖可能的最长故障恢复窗口。
2. <strong>监控告警</strong>：配置KFS进程状态监控，对“暂停”、“重试”、“位点滞后”等状态设置告警，以便及时发现并介入。
3. <strong>定期校验</strong>：定期执行全量或增量数据校验，确保在断点续传机制未被触发或异常时，数据一致性仍可控。
4. <strong>配置备份</strong>：每次修改KFS配置前，备份配置文件，以便在配置错误导致同步异常时快速回滚。

<strong>💡 建议：</strong> 对于HA集群，确保至少2台机器加1个可ping通的虚拟节点，未达到半数节点在线时HA不会选主。配置时，`repl_ha_local_cluster_server_lists` 与 `config.properties` 的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
