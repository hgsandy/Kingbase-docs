# 金仓数据库生态｜异构数据集成实操：Kingbase FlySync部署与拓扑配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/44329c81-10f2-4796-b613-e89d4ca51649.webp)

本文旨在指导 DBA 和运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)在 Linux 环境下的基础部署，并配置一个典型的异构数据同步链路（例如：多种主流关系型数据库到多种主流关系型数据库），实现增量数据的实时同步。KFS 作为数据同步工具，与 KingbaseES 数据库本体相互独立，专注于 CDC（变更数据捕获）和[实时数据集成](https://www.kingbase.com.cn/solution/details_556_751.html)。

## 1. 操作目标与环境准备

### 1.1 操作目标
通过本文档的操作，您将掌握 KFS 的安装流程、HA 集群配置及同步链路搭建。KFS 支持一对一、一对多、多对一、级联等拓扑结构，适用于同城/异地灾备、数据集中共享与分发、应用上云迁移等场景。基于增量日志/物理日志解析技术，实现异构数据源之间大规模增量数据的任意方向流转和实时同步。

### 1.2 系统与环境要求
*   **操作系统**：推荐 CentOS 7/8, RedHat 7/8, Ubuntu 18.04/20.04。
*   **JDK 版本**：需安装 JDK 1.8 或更高版本（KFS 基于 Java 开发）。
*   **网络要求**：源库、目标库与 KFS 服务器之间网络互通。需开放相应数据库端口及 KFS 管控端口。
    *   管控平台默认端口：8089
    *   服务中心默认端口：8090
    *   比对服务默认端口：8091
    *   HA 示例端口：8081（示例值，实际配置需根据环境调整）
    *   RMI/JMX 端口：11000/11001
    *   KUFL 端口：3112
*   **磁盘空间**：预留足够的空间用于 KFS 软件安装及中间日志文件（KUFL）存储。

### 1.3 前置检查清单
*   确认源数据库已开启归档日志或 Binlog。
*   确认源数据库用户拥有读取日志的权限。
*   确认目标数据库用户拥有 DML 操作权限。

## 2. 安装部署

### 2.1 解压安装包
从官方渠道获取 KFS 安装包，解压至指定目录（如 `/opt/kfs/install`）。

**预期结果**：目录结构包含 `bin`, `conf`, `lib`, `logs` 等标准子目录。

```bash
# 假设安装包名为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/
```

**验证方法**：
```bash
ls -l /opt/kfs/install/bin
# 应看到 fspm, fsrepctl 等可执行文件
```

### 2.2 配置文件编写
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了 KFS 的运行参数、HA 集群信息及数据源连接信息。

**关键约束**：
*   `install-directory` 必须与解压目录一致。
*   HA 配置中，`repl_ha_local_cluster_*` 为目标端集群成员，`repl_ha_master_cluster_*` 为源端集群成员，两者不得混列。
*   虚拟节点（不参与选主）端口写 `-1`，形如 `DB_HOST:-1::0`。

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

**⚠️ 警告**：
*   `replication-password` 中的 `<占位符>` 需替换为实际密码。
*   `repl_auto_recovery_*` 参数默认值分别为 30、60s、300s，手册中的其他数值仅为示例，请根据实际业务容忍度调整。
*   确保 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 中的节点集合与 `config.properties` 中的 `nodeLists` 完全一致。

### 2.3 验证与安装
使用 `fspm` 工具校验配置并安装服务。

```bash
# 进入安装目录
cd /opt/kfs/install

# 校验 flysync.ini 配置
./fspm validate

# 安装 KFS 服务
./fspm install
```

**预期结果**：`fspm validate` 无错误输出；`fspm install` 成功更新 profile 脚本。

### 2.4 启动服务
复制 `license.dat` 到安装目录，并启动 replicator。

```bash
# 复制许可证文件
cp /path/to/license.dat /opt/kfs/install/

# 启动 replicator
./replicator start
```

**验证方法**：
```bash
# 检查服务状态
./fsrepctl services
# 或检查特定服务
./fsrepctl -service <服务名> status
```
**预期结果**：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。

## 3. HA 集群配置

### 3.1 配置 config.properties
在 HA 包的 `conf` 目录下创建 `config.properties`。此文件仅包含四个关键键值对，用于定义集群 ID 和节点信息。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**关键约束**：
*   `nodeId` 格式为 `IP:Port::NodeID`。虚拟节点（仅参与仲裁）端口写 `-1`，如 `DB_HOST:-1::0`。
*   `nodeLists` 必须列出同一集群的全部节点。
*   未达到半数节点在线时 HA 不会选主。

### 3.2 验证 HA 状态
启动 HA 服务后，检查集群状态。

```bash
./fsrepctl wait -state ONLINE -limit 60
```

**预期结果**：命令在 60 秒内返回成功，表示集群已达成一致并进入在线状态。

## 4. 同步任务配置与验证

### 4.1 配置同步范围
使用 `property=replicator.filter.replicate.do` 参数指定同步范围。例如 `flysync.*` 表示同步该库下所有表的 DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.2 启动同步进程
在管控平台或通过命令行启动 Extract 和 Replicat 进程。

**预期结果**：进程状态显示为 `state: ONLINE`。

### 4.3 数据一致性验证
1.  在源端插入测试数据。
2.  等待同步延迟（通常秒级）。
3.  在目标端查询对应数据。

**验证方法**：对比源端和目标端的数据行数及内容。KFS 具备数据校验和修复功能，支持图形化界面校验、命令行校验、精简模式（含自动 MD5 校验）、全量校验、基于快照比对等。

**💡 建议**：对于重要业务数据，建议配置每日或每周的全量/抽样校验任务，确保数据一致性。

## 5. 常见问题 (FAQ)

### Q：源端 Extract 进程启动失败，报错 "Cannot read archive log"？
A：检查源数据库归档日志是否开启，以及 KFS 连接用户是否有读取归档日志的权限。

### Q：目标端 Replicat 进程报错 "Table does not exist"？
A：确认目标库中是否已创建对应表结构，或检查同步任务配置中是否包含了建表语句（DDL 同步）。

### Q：同步延迟较高，如何排查？
A：检查网络带宽、源端日志生成速度、目标端写入性能。查看 KFS 监控面板中的延迟指标。

### Q：如何过滤不需要同步的表？
A：使用配置参数 `property=replicator.filter.replicate.do` 指定需要同步的对象，未指定的对象默认不同步（或反之，视具体过滤逻辑配置而定）。

### Q：KFS 管理页面无法访问？
A：检查防火墙是否开放了管理端口（如 8089、8090、8091），以及服务进程是否正常运行。具体端口配置需参考实际安装配置。

## 6. 最佳实践

1.  **权限最小化**：为 KFS 创建的数据库用户仅授予必要的 CDC 读取和 DML 写入权限，避免使用 DBA 账户。
2.  **定期校验**：对于重要业务数据，建议配置每日或每周的全量/抽样校验任务，确保数据一致性。
3.  **资源隔离**：在高并发场景下，建议将 KFS 部署在独立服务器或容器化环境中，避免与数据库争抢 CPU/IO 资源。
4.  **监控告警**：配置 KFS 进程状态和同步延迟的监控告警，及时发现断连或延迟过高的情况。
5.  **利用中间文件**：对于跨广域网同步，利用 KUFL 中间文件存储和传输加密功能，提高数据安全性与断点续传能力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
