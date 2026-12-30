# 金仓数据库生态｜Kingbase FlySync源端配置：MySQL同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/96e9d304-1fe7-4d4e-abd8-d3402269f5d9.webp)

本文档旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，完成MySQL作为源端的数据同步配置。KFS通过模拟MySQL从库机制解析Binlog，实现实时数据捕获。本文聚焦于MySQL源端的配置、启动及验证流程。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作的目标是将MySQL数据库配置为KFS的源端（Master），使KFS能够伪装成MySQL从节点，读取Binlog日志并解析为数据流，最终同步至目标端。

### 1.2 环境要求与前置检查
- <strong>部署模式</strong>：KFS支持与数据库集中部署在同一台服务器，也支持分布式部署。
- <strong>网络连通性</strong>：确保KFS所在服务器能够访问MySQL源端的IP和端口。
- <strong>MySQL配置</strong>：MySQL源端需开启Binlog，并设置`server-id`（需与KFS配置的`serverId`区分，避免冲突）。
- <strong>用户权限</strong>：同步账号需具备`REPLICATION SLAVE`、`REPLICATION CLIENT`及`SELECT`权限。

## 2. 源端服务配置详解

### 2.1 基础连接与角色配置
在KFS的配置文件`flysync.ini`中，需定义源端服务段。角色必须设置为`master`，并指定数据源类型为`mysql`。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
datasource-type=mysql
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-mysql-conf=/etc/my.cnf
```

- <strong>`role=master`</strong>：标识该服务为源端。
- <strong>`replication-*`</strong>：填写MySQL源端的实际连接信息。
- <strong>`datasource-mysql-conf`</strong>：指向MySQL的配置文件路径，KFS可能依赖此文件解析部分连接参数。

### 2.2 关键参数调优（ServerId与乱码处理）
为避免KFS与MySQL源端自身的`server-id`冲突，以及解决异构环境下的字符集乱码问题，需配置以下关键参数：

```ini
enable-heterogeneous-master=true
property=replicator.extractor.dbms.serverId=1001
```

- <strong>`enable-heterogeneous-master=true`</strong>：<strong>关键参数</strong>。启用此选项可避免MySQL解析字符串时出现乱码，确保异构同步的稳定性。
- <strong>`property=replicator.extractor.dbms.serverId`</strong>：KFS作为逻辑从库的ID，必须唯一。建议设置为一个不与MySQL源端`server-id`冲突的值（如1001）。

### 2.3 数据过滤配置（可选）
若仅需同步特定模式或表，可使用过滤器配置：

```ini
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
```

- <strong>`svc-extractor-filters=replicate`</strong>：启用内置的复制过滤器。
- <strong>`property=replicator.filter.replicate.do`</strong>：指定需要同步的对象模式或表名，支持通配符。

## 3. 安装部署与服务启动

### 3.1 部署模式说明
KFS支持集中部署，即KFS服务与MySQL数据库运行在同一台物理机或虚拟机上。此种模式下，网络延迟最低，但需注意资源竞争。

### 3.2 服务初始化与状态重置
在首次配置或重新配置源端前，若之前运行过该服务，必须清除中间表和KUFL文件，防止状态残留。

⚠️ <strong>警告</strong>：执行重置命令将清除该服务相关的中间状态数据，请确保在维护窗口期操作。

```bash
# 重置指定服务的所有中间状态
fsrepctl -service mysql reset -all -y
```

### 3.3 启动源端服务
KFS源端启动分为两个阶段：先以`offline`状态启动服务，再指定Binlog位点`online`。

1. <strong>Offline启动</strong>：加载配置，建立连接，但不开始同步数据。
   ```bash
   replicator start offline
   ```
2. <strong>Online启动</strong>：指定从哪个Binlog文件和偏移量开始同步。
   ```bash
   # 示例：从 mysql-bin.000016 的 154 偏移量开始
   fsrepctl -service mysql online -from-event mysql-bin.000016:154
   ```

## 4. 验证测试与链路检查

### 4.1 状态验证方法
启动后，通过`fsrepctl`命令检查服务状态。

```bash
fsrepctl -service mysql status
```

<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 若状态为 `ERROR`，需检查日志文件 `fsrepsvc.log` 或 `replicator-user.log` 获取详细错误信息。
- 观察 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency` 是否在合理范围内。

### 4.2 数据同步验证
在MySQL源端插入测试数据，观察目标端是否实时出现。

1. 在MySQL源端执行：
   ```sql
   INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_kfs');
   ```
2. 检查目标端数据库，确认数据已同步。

## 5. 常见问题排查

### 5.1 连接失败或权限不足
- <strong>现象</strong>：服务启动后状态为 `OFFLINE` 或 `ERROR`，日志提示连接拒绝或权限不足。
- <strong>排查</strong>：
  1. 检查 `replication-host` 和 `replication-port` 是否正确。
  2. 确认同步用户具备 `REPLICATION SLAVE` 和 `REPLICATION CLIENT` 权限。
  3. 检查防火墙是否放行MySQL端口。

### 5.2 同步乱码或解析异常
- <strong>现象</strong>：同步数据出现乱码，或解析失败。
- <strong>排查</strong>：
  1. 确认 `enable-heterogeneous-master=true` 已配置。
  2. 检查MySQL源端字符集配置（如 `utf8mb4`）与KFS配置是否一致。
  3. 查看 `datasource-mysql-conf` 指向的配置文件是否有效。

### 5.3 服务启动报错
- <strong>现象</strong>：`replicator start` 命令执行失败。
- <strong>排查</strong>：
  1. 检查 `flysync.ini` 语法是否正确，特别是 `[mysql_master]` 段名是否全小写。
  2. 确认 `serverId` 是否与其他服务冲突。
  3. 检查日志文件 `fsrepsvc.log` 中的启动错误堆栈。

## 6. 最佳实践建议

💡 <strong>建议</strong>：
- <strong>唯一ServerId</strong>：务必确保每个KFS源端服务的 `serverId` 全局唯一，避免与MySQL源端或其他KFS实例冲突。
- <strong>定期重置</strong>：在长期运行后，若发现同步延迟异常或状态不一致，可执行 `fsrepctl -service <name> reset -all -y` 并重新 `online`，以清理潜在的状态脏数据。
- <strong>监控日志</strong>：将 `fsrepsvc.log` 和 `replicator-user.log` 纳入集中监控体系，重点关注 `ERROR` 级别日志和 `appliedLatency` 突增情况。

### FAQ

### Q：KFS 源端配置中，`serverId` 的作用是什么？如果不配置或重复会怎样？
A：`serverId` 是KFS作为逻辑从库的身份标识。如果不配置或与其他MySQL节点/实例冲突，可能导致Binlog解析混乱、主从复制断开或数据不一致。

### Q：为什么配置 MySQL 源端时需要设置 `enable-heterogeneous-master=true`？
A：该参数用于启用异构同步的乱码处理机制。MySQL与目标端字符集可能不同，启用此选项可确保字符串在解析和传输过程中不乱码，保证数据完整性。

### Q：在 `fsrepctl online` 命令中，`-from-event` 参数具体指代什么？如何获取正确的 binlog 位点？
A：`-from-event` 指定同步起始的Binlog文件名和偏移量（如 `mysql-bin.000016:154`）。可通过在MySQL源端执行 `SHOW MASTER STATUS;` 获取当前Binlog文件名和Position。

### Q：KFS 支持 MySQL 集群（如 MGR）作为源端吗？配置上与单机有何不同？
A：KFS支持MySQL集群场景，但具体集群（如MGR、InnoDB Cluster）的配置差异需结合具体版本和拓扑确认。一般需确保KFS连接到集群的虚拟IP或特定节点，并处理集群切换时的Binlog位点连续性。

### Q：如果 MySQL 源端开启了 GTID 模式，KFS 配置需要做哪些调整？
A：KFS对GTID模式的支持需结合具体版本确认。若支持，通常需在配置中启用GTID相关参数，并确保KFS能正确解析GTID事件流。建议联系厂商确认当前版本的GTID兼容性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
