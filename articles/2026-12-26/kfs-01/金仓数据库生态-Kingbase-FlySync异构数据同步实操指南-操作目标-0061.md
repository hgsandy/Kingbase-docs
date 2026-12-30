# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南：操作目标

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师提供一套“跟着做就能跑通”的实操指南。KFS 是一款基于物理[日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的异构数据同步软件，独立于数据库运行，不承载业务数据存储与查询。本文覆盖从环境准备、安装部署、链路配置到验证测试的全流程，重点解决端口冲突、配置校验及故障恢复等实操痛点。

## 1. 操作目标

### 1.1 适用场景与目标
KFS 主要面向同城/异地容灾、平滑升级、数据共享分发、上云迁移及负载均衡等场景。通过基于物理日志的解析技术，实现异构平台间任意方向的数据按需流转，保证数据不丢失、状态可监控、一致性可保障。

### 1.2 读者对象与前置知识
本文档目标读者为具备基础 Linux 操作能力及主流关系型数据库运维经验的工程师。读者需了解基本的网络端口概念及数据库用户权限管理。

## 2. 环境准备

### 2.1 系统与环境要求
KFS 对源端数据库的 CPU 占用率要求极低，同步进程对源系统 CPU 占用率保持在 <strong>5% 以内</strong>。建议源端服务器保留充足的 IO 带宽以应对多线程并行解析。

### 2.2 前置检查清单
在部署前，请确保以下端口未被占用，且防火墙已放行：
- <strong>RMI 端口</strong>：默认 <strong>11000</strong>（用于服务间通信）。
- <strong>KUFL 端口</strong>：默认 <strong>3112</strong>（用于日志解析通信）。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>（HTTP 访问）。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>注意</strong>：请勿将 8088 误认为是默认端口，官方无此默认配置依据。若需自定义端口，请在 `flysync.ini` 中明确指定。

## 3. 安装部署

### 3.1 同步服务组件安装
1. 解压安装包至目标目录。
2. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3. 执行校验命令：
   ```bash
   fspm validate
   ```
   此命令仅校验 `flysync.ini` 格式，不带任何参数。若校验失败，请检查配置语法。
4. 执行安装命令：
   ```bash
   fspm install
   ```
   该命令会自动更新 profile-script 并初始化环境。

### 3.2 许可证上传与激活
将 `license.dat` 文件复制到同步服务的安装目录（通常为 `install-directory` 下）。
```bash
cp license.dat /opt/kfs/install/
```

### 3.3 启动服务
启动同步服务并验证状态：
```bash
replicator start
fsrepctl services
```
预期结果：服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

## 4. 配置步骤

### 4.1 关键配置文件解析
KFS 的核心配置集中在 `flysync.ini` 文件中。每个服务段必须包含以下关键键值：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 相关配置，若无需高可用可忽略，但需确保格式正确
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

### 4.2 数据源与同步链路配置
在 `[source]` 和 `[target]` 段中，需指定源/目标端的数据库 IP、端口、用户及数据库类型。KFS 支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。

### 4.3 高级特性配置
- <strong>断点续传</strong>：KFS 支持数据库重启、主备切换后的断点续传。
- <strong>自动重连</strong>：配置连接失败自动重连次数（默认支持 5 次）。
- <strong>数据过滤</strong>：通过 `property=replicator.filter.replicate.do` 控制同步对象范围，支持模式/表/列名映射及 DDL 过滤。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。精确的同步范围应通过 `replicator.filter.replicate.do` 属性配置。

## 5. 验证测试

### 5.1 服务状态检查
执行以下命令确认服务在线：
```bash
fsrepctl -service <服务名> status
```
预期输出应包含 `state: ONLINE`。

### 5.2 同步链路连通性验证
使用等待命令确认同步链路建立：
```bash
fsrepctl wait -state ONLINE -limit 60
```
若 60 秒内未返回，说明链路未通或配置有误。

### 5.3 数据一致性比对测试
KFS 提供统一可视化管控平台，支持数据一致性比对和修复。在管控平台中查看 `appliedLastSeqno` 是否持续增长及 `appliedLatency` 是否在合理范围。企业版最小同步延迟可达 <strong>50ms</strong>，单数据源日增归档处理极限为 <strong>≤5TB</strong>。

## 6. 常见问题

### Q: KFS 同步服务组件和管控平台的默认端口分别是什么？
A: 同步服务组件默认 RMI 端口为 <strong>11000</strong>，KUFL 端口为 <strong>3112</strong>。管控平台 HTTP 端口默认 <strong>8089</strong>，服务中心默认 <strong>8090</strong>，比对服务默认 <strong>8091</strong>。需确保防火墙放行这些端口。

### Q: 如果同步过程中数据库重启或网络抖动，数据会丢失吗？
A: 不会。KFS 支持<strong>断点续传</strong>机制，包括数据库重启、主备切换、软件故障后的断点续传。同步进程具备自动恢复能力，确保数据不丢失。

### Q: KFS 支持哪些异构数据源？
A: KFS 支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列等。对于具体数据源的兼容性，建议参考官方最新的技术资料。

### Q: 如何验证 KFS 的同步性能是否达标？
A: 企业版 KFS 支持最小数据同步延迟 <strong>50ms</strong>，单数据源日增归档处理极限为 <strong>≤5TB</strong>，且同步进程对源系统 CPU 占用率保持在 <strong>5% 以内</strong>。可通过监控平台查看实时延迟指标和 CPU 使用率进行验证。

### Q: 授权 License 文件应该放在哪里？
A: 需要将 License 文件上传至 <strong>同步服务安装目录</strong>。具体路径取决于安装时的自定义设置，通常位于 `install_dir/license/` 或类似目录，重启同步服务后生效。

## 7. 最佳实践

### 7.1 高可用与容灾配置建议
KFS 支持高容错能力，建议在生产环境中配置 HA 集群。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。虚拟节点只参与仲裁，不承载同步。

### 7.2 性能调优与资源监控
- <strong>多线程并行</strong>：启用多线程并行解析与入库，提升吞吐量。
- <strong>小事务合并</strong>：启用小事务合并入库，减少 IO 开销。
- <strong>传输压缩</strong>：在跨网络同步时启用数据传输压缩，节省带宽。

### 7.3 故障恢复与断点续传策略
KFS 支持大事务分片、长事务处理。若遇到长事务导致同步延迟，可调整 `repl_auto_recovery_max_attempts`（默认 30）、`repl_auto_recovery_delay_interval`（示例 60s）等参数。注意：恢复参数默认值中 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`，手册中的 100/10s/300s 为示例值，请根据实际业务容忍度调整。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
