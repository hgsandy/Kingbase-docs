# 金仓数据库生态｜Kingbase FlySync基于PostgreSQL源端配置实操指南

![文章示意图](https://ewidget.top/media/c8953cd1c62c8c9a5563abee.png)

本文档旨在为 DBA 和运维工程师提供 <strong>电科金仓异构[数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)软件Kingbase FlySync（简称KFS）</strong> 基于 PostgreSQL 作为源端进行数据同步的详细配置指南。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与 KingbaseES 互补。通过本指南，您可以完成从 PostgreSQL 源端数据库配置、KFS 服务安装、参数调优到链路验证的全流程操作，确保异构数据同步链路的稳定运行。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作的核心目标是建立 [KFS](https://www.kingbase.com.cn/product/details_552_584.html) 与 PostgreSQL 源端之间的稳定连接，并开启增量数据捕获（CDC）能力。KFS 通过解析采集增量变化数据，利用 KUFL 文件进行端到端传输，实现实时数据同步。我们将配置 KFS 源端服务角色为 `master`，并指定具体的同步对象范围。

### 1.2 环境要求与兼容性说明
KFS 支持多种异构数据库作为源端，包括 <strong>多种主流关系型数据库、开源数据库、云数据库及消息队列</strong>。对于 PostgreSQL 源端，建议确保数据库版本为当前主流 LTS 版本，具体兼容性矩阵需参照官方最新技术资料。

<strong>前置检查清单：</strong>
- [ ] 确认 PostgreSQL 数据库服务正常运行，网络可达。
- [ ] 确认 KFS 安装包已解压至目标服务器。
- [ ] 确认目标服务器操作系统满足 KFS 运行依赖。
- [ ] 确认已有具备数据库管理权限的账号，用于创建同步用户。

## 2. PostgreSQL 源端数据库配置

在配置 KFS 之前，必须在 PostgreSQL 数据库层面开启逻辑复制支持，这是 KFS 采集增量数据的基础。

### 2.1 开启逻辑复制支持
KFS 依赖 PostgreSQL 的逻辑复制功能来捕获 WAL 日志中的变更。需修改 `kingbase.conf` 配置文件：

```ini
# 修改 kingbase.conf
wal_level = logical
max_replication_slots = 10  # 建议根据同步任务数量适当调整
max_wal_senders = 10
```

⚠️ <strong>警告</strong>：修改 `wal_level` 需要重启 PostgreSQL 服务才能生效。请确保在业务低峰期进行操作。

### 2.2 创建同步用户与权限
创建一个专门用于 KFS 同步的数据库用户，并授予必要的权限。具体权限要求需参考 PostgreSQL 官方文档关于逻辑复制用户的定义。

```sql
-- 创建同步用户
CREATE USER sync_user WITH PASSWORD 'REDACTED';

-- 授予登录权限
GRANT CONNECT ON DATABASE <your_database> TO sync_user;

-- 授予复制权限
GRANT REPLICATION TO sync_user;
```

## 3. KFS 源端服务安装与基础配置

KFS 的配置主要通过 `flysync.ini` 文件完成。所有服务段的配置均写入此文件，由 `fspm` 工具进行管理。

### 3.1 安装 KFS 源端组件
在执行安装前，需确保安装用户 `$HOME` 目录下存在正确的 `flysync.ini` 配置文件。

1. <strong>校验配置</strong>：
   执行以下命令校验 `flysync.ini` 的语法正确性：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：若无错误输出，则配置语法正确。

2. <strong>安装服务</strong>：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：服务安装成功，配置文件被复制到安装目录。

3. <strong>启动服务</strong>：
   将 `license.dat` 复制到安装目录后，启动 replicator 服务：
   ```bash
   replicator start
   ```

### 3.2 关键配置文件详解
源端服务的核心配置位于 `flysync.ini` 中。以下是基于 PostgreSQL 源端的关键配置示例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置示例，实际部署需根据集群拓扑调整
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[postgres_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=5432
replication-user=sync_user
replication-password=<占位符>
datasource-type=postgresql
# 其他数据库特有配置，如 MySQL 需指定 my.cnf 路径
# datasource-postgresql-conf=/etc/postgresql/14/main/kingbase.conf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明：</strong>
- `role=master`：标识该服务为源端。
- `kufl-port=3112`：KFS 默认的 KUFL 通信端口。
- `replication-host/port/user/password`：指向 PostgreSQL 源库的连接信息。
- `property=replicator.filter.replicate.do`：控制同步范围，支持通配符。

### 3.3 配置同步范围与过滤规则
通过 `property=replicator.filter.replicate.do` 参数可以精确控制需要同步的表或 Schema。例如，`flysync.*` 表示同步 `flysync` 模式下的所有对象。若需同步特定表，可设置为 `db.table1,db.table2`。

## 4. 验证测试与链路连通性检查

配置完成后，必须验证 KFS 服务状态及与 PostgreSQL 的连通性。

### 4.1 服务状态验证
使用 `fsrepctl` 工具检查服务状态：

```bash
fsrepctl services
```

<strong>预期结果</strong>：
- 服务状态应显示为 `state: ONLINE`。
- 若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

### 4.2 同步链路连通性测试
1. <strong>检查 KUFL 端口连通性</strong>：
   确保 KFS 源端与目标端之间的 KUFL 端口（默认 3112）及 RMI 端口（默认 11000）网络通畅。

2. <strong>观察日志输出</strong>：
   查看 `replicator-user.log` 和 `fsrepsvc.log`。
   - 成功连接 PostgreSQL 后，应看到类似 `Connected to source database` 的日志。
   - 开始采集数据后，应看到 `Applied Last Seqno` 持续增长。

3. <strong>端到端验证</strong>：
   在 PostgreSQL 源端插入测试数据，观察目标端（如 KingbaseES）是否在预期延迟内同步该数据。

## 5. 常见问题排查 (FAQ)

### Q：KFS 对 PostgreSQL 的具体版本有哪些兼容性要求？
A：具体版本兼容性建议查阅官方最新技术资料。通常支持主流 LTS 版本。

### Q：在 PostgreSQL 中，KFS 需要开启什么功能才能进行增量同步？
A：需要开启逻辑复制（Logical Replication）。具体包括修改 `kingbase.conf` 中的 `wal_level = logical`，并重启数据库。

### Q：KFS 源端服务的默认端口是多少？如果冲突怎么办？
A：KFS 源端 RMI 端口默认为 <strong>11000</strong>，KUFL 端口默认为 <strong>3112</strong>。若端口被占用，需在 `flysync.ini` 的 `[defaults]` 或对应服务段中修改 `rmi-port` 或 `kufl-port` 并重启服务。

### Q：如何指定只同步特定的表或 Schema？
A：通过配置 `property=replicator.filter.replicate.do` 参数，例如设置为 `flysync.*` 或指定具体表名 `db.table1`。

### Q：配置完成后，如何确认 KFS 已经成功连接到 PostgreSQL 并开始采集数据？
A：检查 KFS 源端服务日志（通常位于 `logs` 目录），查看是否有连接成功及开始读取 WAL 日志的记录；同时检查目标端是否有数据写入。

## 6. 最佳实践与注意事项

### 6.1 性能优化建议
- <strong>合理设置恢复参数</strong>：`repl_auto_recovery_max_attempts`、`repl_auto_recovery_delay_interval` 等参数可根据网络稳定性调整。默认值为 30 次、60s、300s，可根据实际场景优化。
- <strong>同步范围最小化</strong>：仅同步业务必需的表和字段，避免全库同步带来的性能损耗。

### 6.2 安全配置建议
- <strong>密码管理</strong>：`replication-password` 建议使用强密码，并定期轮换。
- <strong>网络隔离</strong>：确保 KFS 管理的端口（11000, 3112, 8089 等）仅对可信网络开放。
- <strong>权限最小化</strong>：同步用户仅授予必要的 `REPLICATION` 和 `CONNECT` 权限，避免授予 `SUPERUSER` 权限。

💡 <strong>建议</strong>：在生产环境部署前，务必在测试环境中完整演练配置、故障切换及数据恢复流程，确保对 KFS 的运行机制有充分理解。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
