# 金仓数据库生态｜Kingbase FlySync 数据同步范围隔离与集群通信配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/41ffb686-1e8f-4c73-b495-0e74f44db0f6.webp)

本文档旨在指导运维工程师配置 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的数据同步范围隔离与集群通信安全。在 KFS 架构中，并不存在名为“反向隔离”的独立功能开关，所谓的“反向隔离”通常指通过配置过滤规则实现<strong>数据层面的反向隔离</strong>（即排除非目标数据，仅同步特定对象），或通过配置 HA 集群端口实现<strong>网络层面的隔离与通信</strong>。

<strong>操作目标</strong>：
1.  配置 `property=replicator.filter.replicate.do` 参数，实现数据同步范围的精确控制。
2.  确认并配置 KFS 服务实例的 RMI 端口（默认 11000）与 KUFL 端口（默认 3112）。
3.  配置 HA 集群节点间通信端口（默认 8081），确保集群高可用通信安全。
4.  验证数据过滤规则与集群连通性。

<strong>适用环境</strong>：
-   操作系统：Linux（CentOS 7/8, Ubuntu 20.04+）
-   软件版本：Kingbase FlySync（KFS）
-   角色：DBA、运维工程师

## 1. 环境准备

### 1.1 系统与环境要求
在开始配置前，请确保目标服务器满足以下基础要求：
-   <strong>资源要求</strong>：根据同步数据量规划 CPU 和内存。对于增量同步场景，<strong>1C2G 环境可支撑约 文档给出的吞吐口径B/天的增量同步处理能力</strong>；全量搬迁能力对外口径为 200GB/小时，具体性能需结合现场硬件评估。
-   <strong>网络要求</strong>：源端与目标端数据库之间、KFS 各服务节点之间网络互通。

### 1.2 前置检查清单
在修改配置前，请确认以下端口未被占用：
-   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于 KFS 实例间的远程管理接口。
-   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于源端捕获服务与目标端应用服务之间的元数据与数据交换。
-   <strong>HA 集群通信端口</strong>：默认 <strong>8081</strong>，用于 HA 集群节点间的状态同步与心跳检测。

⚠️ <strong>警告</strong>：若上述端口被其他服务占用，请在配置前停止冲突服务或修改 KFS 配置为其他可用端口，否则服务将无法启动或集群无法形成。

## 2. 安装部署基础

### 2.1 服务实例端口确认
KFS 的核心服务依赖 RMI 和 KUFL 端口进行通信。请在 `flysync.ini` 的 `[defaults]` 段中确认以下配置：

```ini
[defaults]
# RMI 端口，默认为 11000，用于 KFS 实例管理通信
rmi-port=11000
# 其他默认配置...
```

### 2.2 HA 集群节点通信配置
若部署高可用（HA）集群，节点间通信默认使用端口 <strong>8081</strong>。在 `flysync.ini` 中，需配置集群成员列表，格式为 `IP:PORT::PRIORITY`。

```ini
[defaults]
# HA 集群模式开关
repl_ha_cluster_mode=true
# 目标端本地集群配置（示例）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端主集群配置（示例）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>预期结果</strong>：
配置完成后，集群节点应能通过 8081 端口互相发现并建立连接。

## 3. 配置步骤：数据同步范围隔离

### 3.1 数据同步范围隔离配置（核心）
KFS 默认解析所有表对象。要实现“反向隔离”（即排除非目标数据，仅同步特定库或表），需使用 `property=replicator.filter.replicate.do` 参数。

该参数位于源端（Master）的 `flysync.ini` 配置文件中。例如，若只需同步 `flysync` 库下的所有表，配置如下：

```ini
[mysql_master]
role=master
master=DB_HOST
# ... 其他基础配置 ...

# 关键隔离配置：指定同步范围
# 语法：property=replicator.filter.replicate.do=<库名>.<表名>
svc-extractor-filters=replicate
# 示例：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
```

<strong>配置说明</strong>：
-   `flysync.*` 表示同步 `flysync` 数据库下的所有表。
-   若需指定具体表，可写为 `flysync.table_a`。
-   若未配置此参数，KFS 将尝试同步源端所有库和表，可能导致非目标数据被误同步。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
-   修改过滤规则后，<strong>必须重启</strong>对应的 Extractor 或 Replicator 服务才能生效。

## 4. 验证测试

### 4.1 同步链路连通性验证
配置完成后，启动服务并检查状态。

```bash
# 启动 replicator 服务
replicator start

# 检查服务状态，应显示 state: ONLINE
fsrepctl services
```

<strong>预期结果</strong>：
执行 `fsrepctl services` 后，输出中应包含 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查端口占用及网络连通性。

### 4.2 数据过滤规则生效验证
1.  在源端 `flysync` 库中创建测试表 `test_isolation` 并插入数据。
2.  在目标端对应库中检查该表是否存在。
3.  若配置了 `flysync.*`，目标端应出现该表及数据。
4.  若源端存在其他未配置同步的库（如 `other_db`），目标端不应出现该库的数据，从而实现<strong>数据反向隔离</strong>。

<strong>验证命令</strong>：
```sql
-- 在目标端查询
SELECT count(*) FROM flysync.test_isolation;
```

## 5. 常见问题

### Q：KFS 中是否有名为“反向隔离”的专用配置项？
A：KFS 中没有名为“反向隔离”的独立功能开关。数据隔离是通过 `property=replicator.filter.replicate.do` 参数指定同步范围来实现的，即通过“白名单”机制排除非目标数据。

### Q：如何配置 KFS 仅同步特定数据库或表的数据？
A：在源端服务配置段（如 `[mysql_master]`）中添加 `property=replicator.filter.replicate.do=<db_name>.<table_name>`。例如 `property=replicator.filter.replicate.do=mydb.mytable`。

### Q：KFS HA 集群节点间通信默认端口是多少？
A：KFS HA 集群节点间通信默认使用端口 <strong>8081</strong>。在 `config.properties` 和 `flysync.ini` 的 HA 配置中需保持一致。

### Q：修改 `replicator.filter.replicate.do` 后需要重启服务吗？
A：是的。过滤规则属于运行时配置，修改后必须重启对应的 Extractor 或 Replicator 服务才能生效。

### Q：KFS 服务启动时提示 RMI 或 KUFL 端口被占用怎么办？
A：请检查 `flysync.ini` 中的 `rmi-port`（默认 11000）和 `kufl-port`（默认 3112）。若端口冲突，请修改为其他可用端口，并确保防火墙允许该端口通信。

## 6. 最佳实践

### 💡 建议：最小权限与最小同步范围原则
-   <strong>最小同步范围</strong>：始终使用 `property=replicator.filter.replicate.do` 明确指定需要同步的库和表，避免同步全量数据带来的性能开销和数据安全风险。
-   <strong>端口隔离</strong>：确保 RMI（11000）、KUFL（3112）和 HA 通信（8081）端口在防火墙中仅对可信 IP 开放，防止未授权访问。
-   <strong>HA 节点配置</strong>：HA 集群至少需要 2 台物理机器加 1 个虚拟节点。虚拟节点的端口应设置为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁不承载同步，确保集群高可用。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
