# 金仓数据库生态｜Kingbase FlySync异构源端配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/efc5259b-ae28-4165-aa6a-16dcd6d0683c.webp)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)针对异构数据源端的配置与部署。通过本指南，您可以快速搭建从多种主流数据库及数据源到金仓数据库的数据同步链路。

**适用环境**：本指南适用于已采购KFS软件的企业DBA和运维工程师。操作环境需具备Linux操作系统权限，且源端数据库与目标端网络互通。

## 1. 操作目标

本操作的核心目标是配置KFS源端服务，使其能够稳定捕获源数据库的变更数据（CDC），并同步至目标端。

**操作目标**：完成KFS软件的安装、配置文件的编写、源端数据库特性的检查以及同步服务的启动验证。

**适用环境**：
- 操作系统：主流Linux发行版（如CentOS 7+、Ubuntu 18.04+）。
- 数据库源端：多种主流数据库及数据源（关系型数据库、开源数据库、云数据库、消息队列等）。
- 目标端：KingbaseES（KES）或其他兼容数据库。

## 2. 环境准备

在部署KFS之前，必须确保源端数据库满足CDC捕获的基础条件。

### 2.1 系统与环境要求

KFS对系统资源有一定要求，建议在 **1C2G及以上** 的服务器上进行测试与部署。虽然1C2G环境在增量同步场景下可支撑约文档给出的吞吐口径/天的数据量，但全量搬迁场景建议预留更高资源，官方参考口径为文档给出的全量搬迁口径。

### 2.2 关系型数据库源端前置检查（关键）

对于Oracle等关系型数据库，KFS依赖数据库日志进行变更捕获。请务必执行以下检查：

1.  **归档模式**：确保数据库处于 `ARCHIVELOG` 模式。
2.  **附加日志**：开启最小附加日志（Minimal Supplemental Logging），以支持基于主键或唯一键的更新与删除操作。
3.  **用户权限**：创建专用的同步用户，授予 `SELECT ANY TRANSACTION`、`SELECT ANY TABLE` 以及访问数据字典视图的权限。

⚠️ **警告**：若未开启归档或附加日志，KFS将无法捕获数据变更，导致同步链路中断或数据不一致。

### 2.3 依赖项准备

准备KFS安装包、有效的 `license.dat` 文件以及源数据库对应的JDBC驱动。

## 3. 安装部署

### 3.1 解压与目录结构

将KFS安装包上传至服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 示例命令，具体包名以实际版本为准
tar -zxvf kfs-install.tar.gz -C /opt/kfs/
```

### 3.2 驱动与环境配置

KFS通过JDBC连接源数据库。需将对应的JDBC驱动拷贝至KFS的lib目录。

```bash
# 示例：将Oracle JDBC驱动拷贝至lib目录
# 注意：具体驱动文件名（如 ojdbc8.jar）需根据Oracle版本确认
cp extensions/jdbc/oracle-jdbc.jar /opt/kfs/install/flysync-replicator/lib/
```

配置环境变量，确保KFS命令可用。在 `flysync.ini` 的 `[defaults]` 段中配置 `profile-script`，安装时会自动更新 shell 配置文件。

### 3.3 授权文件部署

将获取的 `license.dat` 文件复制到KFS的安装目录。

```bash
cp license.dat /opt/kfs/install/
```

## 4. 配置步骤

### 4.1 源端服务配置文件 (flysync.ini)

KFS的核心配置位于 `flysync.ini`。源端服务角色必须配置为 `master`。

以下是一个标准的异构源端配置模板，请根据实际IP和端口修改：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA集群配置示例，需根据实际集群节点修改
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[oracle_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 若需指定Oracle特定的配置文件路径，可在此处添加
enable-heterogeneous-master=true
# 同步范围控制：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 唯一ServerId，避免与目标端或其他源端冲突
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数示例值
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

### 4.2 关键参数详解 (Oracle 适配)

- **`datasource-type`**：必须设置为 `oracle` 以适配Oracle源端。
- **`replication-host/port`**：填写Oracle数据库的监听地址和端口（默认1521）。
- **`enable-heterogeneous-master=true`**：此参数用于避免异构数据库（如Oracle到KES）在解析字符串时出现乱码，**建议始终开启**。
- **`property=replicator.filter.replicate.do`**：控制同步范围。默认解析所有表，建议明确指定如 `schema.table` 以优化性能。
- **`property=replicator.extractor.dbms.serverId`**：**必须唯一**。若同一网络中存在多个KFS实例，ServerId不能重复。

### 4.3 角色与端口配置

- **`role=master`**：标识该服务为源端，负责读取源数据库日志。
- **`kufl-port=3112`**：KFS内部通信端口，默认3112。
- **`rmi-port=11000`**：RMI/JMX管理端口，默认11000。

⚠️ **警告**：若默认端口（11000, 3112, 8089, 8090, 8091）被占用，请在 `flysync.ini` 中修改对应端口，并确保防火墙放行新端口。

## 5. 验证测试

### 5.1 服务启动与状态检查

执行安装命令并启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 安装配置
fspm install

# 3. 启动服务
replicator start
```

启动后，使用以下命令检查服务状态：

```bash
fsrepctl services
```

**预期结果**：在输出列表中，找到 `[oracle_source]` 服务，其 `state` 字段应显示为 **`ONLINE`**。若显示 `ERROR`，请查看日志排查。

### 5.2 同步链路连通性测试

执行等待命令，确认服务进入稳定在线状态：

```bash
fsrepctl wait -state ONLINE -limit 60
```

**验证方法**：命令执行成功且无超时错误，表示服务已就绪。

### 5.3 数据变更捕获验证

在Oracle源端执行一条DML操作（如 `INSERT`），观察KFS日志。

```bash
# 查看同步日志
tail -f /opt/kfs/install/logs/replicator-user.log
```

**预期结果**：日志中应出现对应的SQL解析记录，且目标端数据库能实时看到数据变更。

## 6. 常见问题

### Q: KFS 源端服务启动后，如何确认它已成功连接并监听 Oracle 数据库？
A: 执行 `fsrepctl services`，若 `state` 显示 `ONLINE` 且日志中无 JDBC 连接错误，即表示连接成功。需检查 `datasource-type` 是否正确指向 `oracle`。

### Q: 在 Oracle 源端配置中，`replication-user` 需要什么样的权限？
A: 该用户需具备 CDC 读取权限（如 `SELECT ANY TRANSACTION`, `SELECT ANY TABLE` 等），具体权限视 Oracle 版本和 KFS 捕获模式而定。

### Q: 同步过程中出现中文乱码或字符集不一致，如何配置？
A: 在 KFS 源端配置文件中设置 `enable-heterogeneous-master=true`，并确保 Oracle 数据库字符集与 KFS 目标端或传输编码一致。

### Q: 如何指定只同步 Oracle 中的特定库或特定表？
A: 修改 `property=replicator.filter.replicate.do` 参数，例如设置为 `schema_name.table_name` 或 `schema_name.*` 来过滤 DML 语句。

### Q: KFS 源端的默认 kufl 端口和 rmi 端口是多少？如果被占用怎么办？
A: 默认 kufl 端口为 3112，rmi 端口为 11000。可在 `flysync.ini` 中修改 `kufl-port` 和 `rmi-port` 为其他可用端口，并确保防火墙放行。

## 7. 最佳实践

### 7.1 性能优化建议

- **精准过滤**：不要同步全库。通过 `replicator.filter.replicate.do` 精确指定需要同步的表，减少 CPU 和 I/O 开销。
- **ServerId 规划**：提前规划 `serverId`，避免后续扩容时冲突。

### 7.2 高可用配置建议

- **HA 集群**：生产环境建议配置 HA 集群。确保 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 中的节点列表一致。
- **节点数量**：HA 至少需要 2 台机器 + 1 个虚拟节点（不参与选主，仅仲裁）。未达到半数节点在线时，HA 不会进行主备切换。

💡 **建议**：在修改 `flysync.ini` 后，务必先执行 `fspm validate` 检查语法，再执行 `fspm install` 生效，避免因配置错误导致服务无法启动。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
