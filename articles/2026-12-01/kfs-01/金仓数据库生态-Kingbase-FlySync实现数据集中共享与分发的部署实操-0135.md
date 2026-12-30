# 金仓数据库生态｜Kingbase FlySync实现数据集中共享与分发的部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3170e349-ec20-4ed6-911d-3b9d4925b2f3.webp)

本文旨在指导运维工程师与DBA在Linux生产环境中，快速部署**电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）**，实现异构数据源间的集中共享与分发。通过本指南，您将掌握从环境准备、安装部署到链路验证的标准操作流程，确保数据在源端与目标端之间的任意方向按需流转。

## 1. 操作目标

### 1.1 适用场景与目标
KFS定位为面向数据集中共享与分发场景的异构数据同步产品，基于数据库物理日志解析技术，支持大规模增量数据在不同平台间的任意方向实时同步。本实操的目标是帮助用户打破数据孤岛，轻松共享和分发数据。

**适用环境**：
- **操作系统**：主流Linux发行版（如CentOS、Ubuntu等）。
- **数据库源端/目标端**：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- **网络环境**：源端与目标端网络互通，端口白名单已配置。

## 2. 环境准备

在开始安装前，请确保运行KFS的服务器满足以下基础条件。由于KFS通过JDBC连接数据库，需确保JDK版本兼容，并安装对应数据库的JDBC驱动。

### 2.1 系统与环境要求检查清单
1.  **磁盘空间**：确保安装目录及数据目录有足够的空间，建议预留至少10GB以上用于日志和临时文件。
2.  **网络连通性**：
    -   管控平台默认HTTP端口 **8089**，服务中心默认端口 **8090**，比对服务默认端口 **8091**。
    -   RMI/JMX端口默认 **11000/11001**，KUFL端口默认 **3112**。
    -   确保防火墙已放行上述端口，且源/目标数据库端口可达。
3.  **用户权限**：使用非root用户（如`kfs`）进行安装，该用户需对安装目录拥有读写执行权限。

## 3. 安装部署

### 3.1 解压与初始化
将安装包上传至服务器，解压至指定目录。

```bash
# 假设安装包为 kfs.tar.gz，解压至当前目录
tar -zxvf kfs.tar.gz
cd kfs-install
```

**预期结果**：目录结构完整，包含`bin`、`conf`、`lib`等子目录。

### 3.2 编写配置文件
在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件。这是KFS的核心配置，需根据实际拓扑填写。

**⚠️ 警告**：配置文件中的密码等敏感信息需妥善保管，建议限制文件权限（如 `chmod 600 flysync.ini`）。

以下为一个典型的异构同步配置示例（源端MySQL，目标端KingbaseES）：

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

**注意**：
-   `repl_auto_recovery_*` 参数默认值为 `30`、`60s`、`300s`，示例中的数值为参考值。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.3 安装服务
使用 `fspm` 工具进行校验和安装。

```bash
# 1. 校验配置
./fspm validate

# 2. 安装服务
./fspm install
```

**预期结果**：`fspm validate` 无报错；`fspm install` 成功生成 profile-script。

### 3.4 启动服务
复制 `license.dat` 到安装目录，然后启动服务。

```bash
# 复制许可证文件
cp license.dat /opt/kfs/install/

# 启动同步服务
./replicator start

# 验证服务状态
./fsrepctl services
```

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log` 日志文件。

## 4. 配置步骤

### 4.1 高可用（HA）配置
若需部署高可用集群，需在HA包的 `conf` 目录下配置 `config.properties`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**关键点**：
-   `nodeId` 和 `nodeLists` 必须列出集群全部节点。
-   虚拟节点（如 `-1::0`）只参与仲裁，不承载同步。
-   目标端 `local_cluster` 列表与源端 `master_cluster` 列表不得混用。

### 4.2 同步规则配置
在 `flysync.ini` 的 `[mysql_master]` 段中，通过 `property` 定义同步对象。例如：
`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 模式下的所有对象。

**💡 建议**：在生产环境中，建议明确指定需要同步的表名，避免使用 `*` 通配符，以减少不必要的日志解析开销并提高安全性。

## 5. 验证测试

### 5.1 链路连通性验证
在启动服务前，确保源端数据库已创建同步用户 `sync_user` 并赋予相应权限（如读取归档日志或Redo日志的权限）。

### 5.2 数据分发功能验证
1.  **源端操作**：在MySQL源端执行插入操作。
    ```sql
    INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_data');
    ```
2.  **状态检查**：观察目标端KingbaseES数据库。
3.  **日志检查**：查看 `replicator-user.log`，确认捕获到变更。

**预期结果**：目标端表 `test_table` 中应出现新插入的记录。同步状态应保持 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在秒级或毫秒级。

## 6. 常见问题

### Q：同步状态显示 OFFLINE 或 ERROR 怎么办？
A：检查 `fsrepsvc.log` 和 `failure_record_file.log`。常见原因包括：源端数据库连接失败、JDBC驱动版本不兼容、端口被防火墙拦截、或许可证过期。

### Q：如何确认KFS已经成功捕获了源端的变更？
A：查看 `replicator-user.log`，搜索 "Extracted" 或 "Applied" 关键字。同时，对比源端和目标端的数据一致性。若延迟较高，检查网络带宽及源端日志保留策略。

### Q：异构类型转换错误如何处理？
A：检查 `flysync.ini` 中的字段映射配置。若源端与目标端类型不兼容（如Oracle的NUMBER与MySQL的INT），需在配置中指定转换函数或调整目标端字段类型。具体兼容性建议向厂商确认。

## 7. 最佳实践

### 7.1 监控与维护
**💡 建议**：部署KFS监控组件，重点关注队列积压情况和同步延迟指标。定期清理过期的归档日志，避免磁盘占满导致同步中断。

### 7.2 高可用配置
**💡 建议**：对于关键业务，建议配置KFS管理节点的高可用集群。源端和目标端数据库均建议配置主备或集群模式，以确保数据源的持续可用性。

### 7.3 性能优化
**💡 建议**：在 `flysync.ini` 中，根据实际数据量调整 `repl_auto_recovery_*` 参数。默认值适用于大多数场景，但在高并发场景下，可适当增加 `repl_auto_recovery_max_attempts` 和 `repl_auto_recovery_delay_interval` 以提高恢复稳定性。

---

**💡 建议**：在生产环境部署前，务必在测试环境中进行全量与增量同步的压力测试，以验证网络带宽和服务器资源是否满足数据分发需求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
