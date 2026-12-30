# 金仓数据库生态｜Kingbase FlySync PostgreSQL 源端配置与部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/49eff4b9-8504-466d-b771-a48ad7b5a704.webp)

本文档旨在指导运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>在 PostgreSQL 源端的部署与参数配置。KFS 作为独立的数据同步工具，支持将 PostgreSQL 作为源端进行实时数据捕获与同步。通过本指南，您将掌握从环境准备、服务安装到核心参数配置的标准流程，确保源端链路畅通，实现稳定可靠的数据同步。

## 1. 操作目标

### 1.1 适用场景
本指南适用于已采购 KFS 软件，且数据源为 PostgreSQL（包括单机或主备架构）的 DBA 和运维工程师。操作环境需满足 KFS 运行所需的操作系统要求，并确保源端 PostgreSQL 服务正常运行。

### 1.2 预期成果
完成 KFS 源端组件的安装与启动，配置正确的连接参数与同步范围，<strong>成功建立从 PostgreSQL 到目标端的实时数据同步链路</strong>，并通过状态检查确认服务处于 `ONLINE` 状态。

## 2. 环境准备

### 2.1 系统与依赖要求
确保运行 KFS 源端服务的服务器具备足够的 CPU、内存及磁盘空间。KFS 运行依赖 Java 环境，请提前确认 Java 版本兼容性。

### 2.2 PostgreSQL 源端前置检查清单
在配置 KFS 之前，必须完成以下 PostgreSQL 侧的检查：
1. <strong>WAL 日志配置</strong>：PostgreSQL 需开启 WAL（Write-Ahead Logging）日志以支持 CDC（Change Data Capture）。具体参数（如 `wal_level`、`max_wal_senders` 等）需根据 PostgreSQL 版本调整，建议参考 PostgreSQL 官方文档进行设置。
2. <strong>权限配置</strong>：在 `sys_hba.conf` 中允许 KFS 服务 IP 访问 PostgreSQL 数据库，并创建具有复制权限的专用同步用户。
3. <strong>网络连通性</strong>：确保 KFS 服务器能够访问 PostgreSQL 的监听端口。

## 3. 安装部署

### 3.1 KFS 源端组件安装
1. <strong>解压安装包</strong>：将 KFS 安装包解压至目标目录。
2. <strong>创建配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。
3. <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
   - <strong>预期结果</strong>：校验通过，无语法错误提示。
4. <strong>执行安装</strong>：执行 `fspm install` 命令完成组件安装。
5. <strong>部署 License</strong>：将 `license.dat` 文件复制到 KFS 的安装目录 `install-directory` 下。

### 3.2 服务启动与状态检查
1. <strong>启动服务</strong>：执行 `replicator start` 命令启动同步服务。
2. <strong>检查状态</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
   - <strong>预期结果</strong>：输出中包含 `state: ONLINE`，表示服务正常运行。
   - <strong>验证方法</strong>：观察 `appliedLastSeqno` 是否随源端数据变化而增长，`appliedLatency` 保持在较低水平。

## 4. 配置步骤

### 4.1 核心配置文件解析
KFS 的核心配置位于 `flysync.ini` 文件中。源端配置需明确指定角色、连接信息及同步参数。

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

[pg_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=5432
replication-user=sync_user
replication-password=<占位符>
datasource-type=postgresql
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键配置说明</strong>：
- <strong>rmi-port</strong>：KFS 实例的 RMI 端口号默认为 <strong>11000</strong>。
- <strong>kufl-port</strong>：源端 KFS 服务的 KUFL 端口号默认为 <strong>3112</strong>。
- <strong>datasource-type</strong>：指定数据源类型为 `postgresql`。
- <strong>HA 配置</strong>：`repl_ha_local_cluster_*` 用于目标端集群配置，`repl_ha_master_cluster_*` 用于源端集群配置。节点地址格式为 `IP:PORT::PRIORITY`，示例中使用的端口 <strong>8081</strong> 仅为示例值，非全局默认端口，具体端口需根据实际规划配置。

### 4.2 PostgreSQL 连接参数配置
在 `[pg_source]` 段中，必须准确填写以下连接信息：
- `replication-host`：PostgreSQL 源端的 IP 地址。
- `replication-port`：PostgreSQL 的监听端口，默认通常为 <strong>5432</strong>。
- `replication-user`：具有复制权限的同步用户。
- `replication-password`：同步用户的密码。

⚠️ <strong>警告</strong>：密码配置涉及敏感信息，请确保配置文件权限设置为仅安装用户可读（如 `chmod 600 flysync.ini`）。

### 4.3 同步范围与过滤配置
KFS 默认解析所有表对象的 DML 语句。若需指定同步范围，需修改以下参数：
- `property=replicator.filter.replicate.do`：指定需要解析或过滤的表对象。例如，`flysync.*` 表示同步 `flysync` 模式下的所有表。
- `property=replicator.extractor.dbms.serverId`：设置服务器 ID，用于标识源端，避免 ID 冲突。

<strong>示例参数</strong>：
- 恢复参数默认值：`repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些为默认值，可根据实际网络稳定性调整。

## 5. 验证测试

### 5.1 连通性验证
1. 在源端 PostgreSQL 服务器上，使用 KFS 配置的 `replication-user` 进行连接测试。
2. 执行 `psql -h <replication-host> -p <replication-port> -U <replication-user> -d <database>`。
   - <strong>预期结果</strong>：成功连接至数据库，无认证错误。

### 5.2 CDC 捕获与同步验证
1. 在源端 PostgreSQL 执行 DML 操作（如 `INSERT`、`UPDATE`、`DELETE`）。
2. 在 KFS 源端执行 `fsrepctl services` 查看状态。
   - <strong>预期结果</strong>：服务状态保持 `state: ONLINE`，且 `appliedLastSeqno` 数值增加，`appliedLatency` 显示延迟在秒级以内。
3. 检查目标端数据库，确认数据已同步。

## 6. 常见问题

### Q：KFS 源端连接 PostgreSQL 时，默认的 RMI 端口和 KFS 服务端口是多少？
A：根据技术资料，KFS 实例的 RMI 端口号默认为 <strong>11000</strong>；源端 KFS 服务的 KUFL 端口号默认为 <strong>3112</strong>。请注意，HA 配置示例中出现的 8081 端口仅为示例值，非全局默认端口，具体请以实际部署文档为准。

### Q：如何配置 KFS 仅同步特定表，而不是所有表？
A：使用参数 `property=replicator.filter.replicate.do`。默认情况下，KFS 解析 DML 时会解析所有表对象的 DML 语句。通过修改此参数，可以指定需要解析或过滤的表对象，例如 `property=replicator.filter.replicate.do=schema1.table1,schema2.table2`。

### Q：配置源端时，必须填写哪些数据库连接信息？
A：必须配置源端数据库的 <strong>IP 地址</strong>、<strong>端口号</strong>、<strong>用户</strong>、<strong>密码</strong> 以及 <strong>源端数据库类型</strong>。这些是建立连接的基础参数，缺失任一信息均会导致连接失败。

### Q：HA 部署中，节点地址的配置格式是什么？
A：节点地址格式为 `IP:PORT::PRIORITY`。例如：`DB_HOST:8081::100`。请确保 IP 和端口配置正确，且优先级数值符合集群规划。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点，未达半数节点在线不切换。

### Q：KFS 对 PostgreSQL 的 CDC 支持是否有特殊的版本要求或参数？
A：建议参考 PostgreSQL 官方文档开启 WAL 日志，并查阅 KFS 最新版本的兼容性矩阵。<strong>具体版本兼容性建议向厂商确认</strong>。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
