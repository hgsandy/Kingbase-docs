# 金仓数据库生态｜Kingbase FlySync多通道配置：多服务实例实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2267ff23-5922-4f99-9754-1badf0d98a09.webp)

本文旨在指导运维工程师在单台服务器上配置并运行多个独立的同步通道，实现从不同异构数据源到目标端的并行同步。通过 `flysync.ini` 中的多服务实例配置，您可以构建复杂的同步拓扑（如一对多、多对一、级联等），而无需为每个通道安装独立的同步软件进程。

**核心优势在于资源复用与统一管理**：单节点多实例部署允许不同角色（Master/Slave）和不同数据源的通道共享底层运行环境，同时通过独立的监听端口和配置区块实现逻辑隔离。

## 1. 操作目标与适用环境

**操作目标**：掌握电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的多通道配置方法，确保多个同步任务在单节点上互不干扰地运行。

**适用环境**：
- **软件版本**：支持异构数据源同步的 KFS 企业版（涵盖多种主流数据库及数据源）。
- **硬件环境**：建议根据实际并发量配置足够的 CPU 与内存资源，以支撑多通道并行同步带来的开销。
- **网络环境**：确保 KFS 所在主机与所有源端、目标端数据库网络互通，防火墙已开放所需的 `kufl-port`（默认 3112，可自定义）及 RMI 端口。

## 2. 环境准备与前置检查

在修改配置之前，必须确保基础运行环境就绪，避免端口冲突或服务启动失败。

1.  **确认 KFS 安装状态**
    检查 KFS 是否已作为系统服务安装。
    ```bash
    # 预期结果：systemctl 能识别 kfs 服务，或安装目录结构完整
    systemctl status kfs
    ```
2.  **备份配置文件**
    修改 `flysync.ini` 前务必备份，防止配置错误导致服务无法启动。
    ```bash
    # 预期结果：备份文件存在且可读
    cp /opt/kfs/install/flysync.ini /opt/kfs/install/flysync.ini.bak
    ```
3.  **规划端口资源**
    每个 `[service_name]` 区块必须使用唯一的 `kufl-port`。请记录每个通道计划使用的端口号，确保不与系统其他服务冲突。

## 3. 多通道配置实操

KFS 通过 `flysync.ini` 中的 `[service_name]` 区块定义独立的同步服务实例。以下以“MySQL 源端到 KingbaseES 目标端”和“Oracle 源端到 MySQL 目标端”两个异构通道为例。

### 步骤 1：定义第一个服务实例（MySQL -> KingbaseES）

在 `flysync.ini` 中添加 `[channel_mysql_to_kes]` 区块。

```ini
[channel_mysql_to_kes]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=4754
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**关键参数说明**：
- `role`：设为 `master` 表示该实例负责捕获源端变更。
- `kufl-port`：指定为 **4754**，确保唯一性。
- `property=replicator.filter.replicate.do`：定义同步范围，此处示例为 `flysync.*` 模式。

**验证方法**：
检查配置文件中是否存在 `[channel_mysql_to_kes]` 区块，且 `kufl-port` 值为 4754。

### 步骤 2：定义第二个服务实例（Oracle -> MySQL）

在同一个 `flysync.ini` 文件中追加 `[channel_oracle_to_mysql]` 区块。

```ini
[channel_oracle_to_mysql]
role=slave
master=DB_HOST
members=DB_HOST
kufl-port=4755
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
```

**关键参数说明**：
- `role`：设为 `slave` 表示该实例负责应用目标端变更（若为双向同步需调整角色）。
- `kufl-port`：指定为 **4755**，与第一个通道区分。
- `datasource-type`：根据目标端数据库类型配置，此处为 MySQL。

**验证方法**：
确认两个通道的 `kufl-port` 分别为 4754 和 4755，无重复值。

## 4. 服务启动与状态验证

配置完成后，启动 KFS 服务，系统将读取所有 `[service_name]` 区块并初始化对应的内部线程。

### 步骤 1：启动服务

```bash
# 预期结果：服务启动成功，无端口冲突报错
systemctl start kfs
```

### 步骤 2：验证端口监听

使用 `netstat` 或 `ss` 命令检查指定端口是否处于监听状态。

```bash
# 预期结果：4754 和 4755 端口均显示 LISTEN 状态
netstat -anp | grep 4754
netstat -anp | grep 4755
```

### 步骤 3：验证同步链路

在源端写入测试数据，观察目标端数据是否同步。

```bash
# 预期结果：目标端数据库中出现测试数据，日志中显示 bytes/sec 流量
# 检查日志文件 fsrepsvc.log 或 replicator-user.log
tail -f /opt/kfs/install/logs/replicator-user.log
```

**关键验证点**：
- 日志中应包含 `channel_mysql_to_kes` 和 `channel_oracle_to_mysql` 的初始化信息。
- **同步状态**应显示为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长。

## 5. 常见问题 (FAQ)

### Q：启动 KFS 时报错端口冲突？
A：检查 `flysync.ini` 中不同 `[service_name]` 区块的 `kufl-port` 是否重复。每个通道必须使用唯一端口，且该端口未被操作系统其他进程占用。

### Q：异构数据源连接失败？
A：检查对应 `[service_name]` 区块下的数据库连接参数（IP, Port, User, Pass）是否正确。确保 KFS 所在主机安装了相应数据库的 JDBC/ODBC 驱动，且网络可达。

### Q：如何单独重启某个通道？
A：当前架构下，KFS 以单进程管理多通道配置。若需重启特定通道，可能需要重启整个 KFS 服务，或在配置中通过临时禁用非目标通道参数来实现。

### Q：多通道性能是否会相互影响？
A：多通道共享同一进程资源（CPU、内存、IO）。建议在高负载场景下监控资源使用率，必要时考虑物理隔离部署或调整各通道的线程参数（若版本支持）。

### Q：管控平台看不到所有通道？
A：确保管控平台已正确配置并连接到 KFS 管理端口。若平台显示不全，检查网络连通性及平台配置的 KFS 节点列表是否包含所有服务实例。

## 6. 最佳实践

💡 **端口规划建议**：为每个 `[service_name]` 分配独立的 `kufl-port`，避免冲突并便于防火墙策略管理。建议采用连续端口段（如 4754-4799）进行规划。

💡 **过滤前置建议**：在每个通道配置中尽早使用 `replicator.filter.replicate.do` 过滤不需要同步的表，减少网络传输和数据库负载。

💡 **异构适配建议**：Oracle 到 MySQL 等异构同步时，特别注意字符集和数据类型映射。建议在测试环境充分验证 DDL 兼容性，利用 KFS 的断点续传和一致性比对功能确保数据准确性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
