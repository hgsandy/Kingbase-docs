# 金仓数据库生态｜Kingbase FlySync双轨并行同步搭建实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7a057fab-d84e-4d7b-94a6-058a14667597.webp)

本文档旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，在异构数据库环境中部署“双轨并行”（双向同步）架构。通过本指南，您将掌握如何利用 KFS 企业版的双向同步能力，实现源库与目标库之间的实时数据一致，并支持业务平滑切换。

<strong>适用环境</strong>：KFS 企业版。
<strong>核心目标</strong>：搭建双向同步链路，确保异构数据源间的实时、增量数据同步，具备[断点续传](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)及数据一致性校验修复能力。

## 1. 操作目标与环境准备

在开始部署前，需明确 KFS 的定位：<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询。在“双轨并行”场景中，KFS 通过两个实例互为 Target，实现异构数据库间的双向同步。

### 1.1 操作目标
- 实现异构数据源（如多种主流关系型数据库、开源数据库等）之间的双向数据同步。
- 利用 KFS 的高容错能力，确保在网络波动或节点故障时支持断点续传。
- 通过可视化管控平台监控同步拓扑、状态及速率。

### 1.2 适用环境与版本要求
- <strong>软件版本</strong>：KFS 企业版。
- <strong>网络要求</strong>：确保源端与目标端数据库服务器之间网络互通，且 KFS 实例间通信端口（默认 RMI 11000，KUFL 3112）未被防火墙拦截。
- <strong>资源要求</strong>：根据同步数据量调整服务器配置。一般场景下，1C2G 环境可支撑约 文档给出的吞吐口径/天的增量同步能力；全量搬迁对外口径为 文档给出的全量搬迁口径。*注：性能指标受具体硬件及数据复杂度影响，建议结合实际测试调整。*

### 1.3 前置检查清单
1. 确认源端与目标端数据库版本兼容性。
2. 准备具有 `REPLICATION` 权限的数据库用户。
3. 检查服务器时间同步（NTP），确保各节点时间误差在允许范围内。

## 2. 安装部署

### 2.1 KFS 软件包获取与解压
在源端和目标端服务器分别执行解压操作。

```bash
# 解压安装包至指定目录
tar -zxvf flysync-ee.tar.gz -C /opt/kfs/
```

### 2.2 实例初始化与启动
在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件，并进行校验和安装。

<strong>⚠️ 警告</strong>：配置文件中涉及密码等敏感信息，请确保文件权限设置为 `600`。

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装
fspm install

# 3. 复制 license.dat 到安装目录
cp license.dat /opt/kfs/install/

# 4. 启动服务
replicator start
```

<strong>预期结果</strong>：服务启动后，执行 `fsrepctl services` 应看到各服务状态为 `state: ONLINE`。

## 3. 双轨并行配置步骤

双轨并行的核心在于配置两个 KFS 实例，使其互相作为对方的目标服务器。以下以 MySQL 源端同步至 KingbaseES 目标端，并反向同步为例。

### 3.1 配置源端与目标端连接
在 `flysync.ini` 中定义数据源连接信息。需分别配置 `[mysql_master]` 和 `[kes_slave]` 等段落。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式配置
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
# 过滤规则示例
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

### 3.2 配置双向同步链路（双轨核心）
在目标端服务器上，需配置反向同步链路，将 KingbaseES 作为 Master，MySQL 作为 Slave。

1. <strong>修改角色</strong>：将目标端的 `kes_slave` 段落角色改为 `master`，源端的 `mysql_master` 改为 `slave`。
2. <strong>互换连接信息</strong>：将目标端的 `replication-host` 指向源端数据库，源端的指向目标端数据库。
3. <strong>HA 配置一致性</strong>：确保 `config.properties` 中的 `nodeLists` 与 `flysync.ini` 中的 `repl_ha_*_server_lists` 成员集合完全一致。

<strong>💡 建议</strong>：在配置双向同步时，务必为每个方向设置唯一的 `serverId`，以避免主键冲突或同步循环。

### 3.3 关键参数说明与版本适配
- <strong>RMI 端口</strong>：默认 `11000`，用于 KFS 实例间通信。
- <strong>KUFL 端口</strong>：默认 `3112`，用于数据抽取与加载。
- <strong>HA 端口</strong>：管控平台默认 `8089`，服务中心默认 `8090`，比对服务默认 `8091`。*注：示例中的 8081 为 HA 虚拟节点端口，需确保集群内所有节点端口配置一致。*

## 4. 验证测试

### 4.1 服务状态验证
在源端和目标端分别执行以下命令，确认服务在线。

```bash
fsrepctl services
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`。若出现 `ERROR`，请检查 `fsrepsvc.log` 日志。

### 4.2 同步链路连通性测试
使用 `fsrepctl wait` 命令等待同步状态稳定。

```bash
fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令在 60 秒内返回成功，表示同步链路已建立并处于在线状态。

### 4.3 数据一致性验证
1. <strong>写入测试数据</strong>：在源端数据库插入测试记录。
2. <strong>监控同步</strong>：通过 KFS 可视化管控平台，观察同步速率进度信息。
3. <strong>校验修复</strong>：KFS 支持自动校验同步结果。若发现差异，可通过管控平台查看具体数据差异，并触发修复机制。

<strong>💡 建议</strong>：在生产环境正式切换前，建议先进行小批量数据的双向同步测试，验证 DDL 同步及数据类型映射的正确性。

## 5. 常见问题

### Q：双向同步冲突如何处理？
A：KFS 支持双向同步，但需避免循环写入。建议通过 `property=replicator.filter.replicate.do` 配置过滤规则，或确保两端写入的业务主键不冲突。若发生冲突，KFS 会记录日志，需人工介入或通过配置策略解决。

### Q：端口占用导致启动失败？
A：检查默认端口（RMI 11000, KUFL 3112, 管控 8089 等）是否被其他进程占用。若需修改，请在 `flysync.ini` 和 `config.properties` 中同步更新，并确保防火墙放行新端口。

### Q：异构数据类型映射问题？
A：KFS 支持丰富的异构数据源（如 Oracle, MySQL, KingbaseES 等）。若遇到类型不匹配，需在 `datasource-mysql-conf` 或相应数据源配置中指定类型转换规则，或联系厂商确认具体版本的兼容性。

### Q：同步延迟过高排查？
A：延迟过高可能与网络带宽、数据量大小及硬件配置有关。请检查 `appliedLatency` 指标。在 1C2G 环境下，增量同步能力约为 文档给出的吞吐口径/天，全量搬迁约为 文档给出的全量搬迁口径。若超出此范围，建议优化网络或升级硬件。

### Q：断点续传失效怎么办？
A：KFS 默认支持断点续传。若失效，请检查 `fsrepsvc.log` 中的错误码。确保 `repl_auto_recovery_max_attempts` 等恢复参数配置合理。同时，确认数据库 binlog/redo log 保留时间足够长，以支持断点后的数据回溯。

## 6. 最佳实践

### 6.1 性能调优建议
- <strong>批量提交</strong>：适当调整 `replicator.batch.size`，平衡吞吐量与延迟。
- <strong>网络优化</strong>：确保 KFS 实例与数据库之间的网络低延迟。
- <strong>资源隔离</strong>：为 KFS 服务分配独立的 CPU 和内存资源，避免与数据库进程争抢。

### 6.2 监控与告警配置
- 利用 KFS 统一的可视化管控平台，监控同步拓扑、同步状态、速率进度信息。
- 配置告警规则，当 `appliedLatency` 超过阈值或 `state` 变为 `OFFLINE` 时，及时通知运维人员。

<strong>💡 建议</strong>：定期执行数据一致性比对，利用 KFS 的校验修复功能，确保双轨并行期间数据的高度一致性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
