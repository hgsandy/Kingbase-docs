# 金仓数据库生态｜Kingbase FlySync异构数据同步：从零部署与参数配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ccba4001-86bc-4ce6-bf0a-3d409390e074.webp)

本文档旨在为 DBA 和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操部署指南。KFS 是一款面向异构数据平台间实时、增量数据同步的工具，支持多种同步拓扑、断点续传、数据校验及可视化监控，广泛应用于同城/异地容灾、数据集中共享及云迁移场景。

通过本指南，读者将掌握 KFS 的基础安装链路、核心端口配置、同步链路搭建及故障排查方法。操作目标是在标准 Linux 环境下，完成 KFS 服务的部署，建立源端到目标端的单链路同步，并验证数据一致性与同步状态。

## 1. 环境准备

在开始部署前，需确保目标服务器满足基础运行环境要求，并规划好网络端口。

### 1.1 系统与环境要求
KFS 运行依赖于 Java 运行环境及标准的 Linux 系统库。请确保安装用户（如 `kfs` 或 `admin`）具备对安装目录的读写权限，且该用户拥有 `.bash_profile` 的写入权限，以便安装脚本自动配置环境变量。

### 1.2 前置检查清单
- **网络连通性**：源数据库、目标数据库及 KFS 服务器之间需保持低延迟互通。
- **端口规划**：需开放以下关键端口，确保防火墙策略允许通信。
  - **RMI 端口**：默认 **11000**，用于服务间通信。
  - **KUFL 端口**：源端和目标端默认均为 **3112**，用于捕获日志流。
- **数据库权限**：源端数据库用户需具备读取归档日志/Redo Log 的权限；目标端数据库用户需具备 DML 写入及表结构创建权限。

## 2. 安装部署

KFS 采用命令行工具 `fspm` 进行生命周期管理，安装过程标准化且具备高容错性。

### 2.1 安装前置准备
解压安装包至目标目录，并在安装用户的 `$HOME` 目录下创建配置文件 `flysync.ini`。该文件是 KFS 的核心配置载体，定义了服务角色、数据库连接信息及集群参数。

### 2.2 执行安装命令及预期结果
使用 `fspm` 工具进行校验和安装。请确保 `flysync.ini` 路径正确。

```bash
# 1. 校验配置文件的语法正确性
# 预期结果：无报错输出，提示校验通过
fspm validate

# 2. 执行安装
# 预期结果：提示安装成功，并生成相应的服务脚本
fspm install
```

⚠️ **警告**：`fspm validate` 仅校验 `flysync.ini` 的格式，不检查数据库连通性。安装前请确保配置文件中的 IP、端口、用户名密码准确无误。

### 2.3 关键组件启动验证
安装完成后，需复制 `license.dat` 至安装目录，并启动同步服务。

```bash
# 复制许可证文件
cp license.dat /opt/kfs/install/

# 启动 replicator 服务
replicator start

# 验证服务状态
# 预期结果：看到 state: ONLINE，表示服务已就绪
fsrepctl services
```

若需等待服务完全上线，可使用以下命令阻塞等待，直至状态变为 ONLINE：
```bash
# 等待最多 60 秒，直到状态为 ONLINE
fsrepctl wait -state ONLINE -limit 60
```

## 3. 配置步骤

KFS 的配置集中在 `flysync.ini` 文件中。以下以 MySQL 源端（Master）到 KingbaseES 目标端（Slave）的异构同步为例，展示关键配置项。

### 3.1 核心端口与服务配置
在 `[defaults]` 段中，需配置 RMI 端口及 HA（高可用）集群相关参数。若无需 HA，可简化配置，但生产环境建议启用。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 相关配置示例，若不使用 HA 可注释
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

### 3.2 同步链路（Source/Sink）配置
定义源端（Master）和目标端（Slave）的具体连接信息。

**源端配置示例：**
```ini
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
```

**目标端配置示例：**
```ini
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

### 3.3 过滤与转换规则配置
通过 `property` 参数控制同步范围和数据转换。

- **同步范围控制**：`property=replicator.filter.replicate.do` 用于指定同步的表或模式。例如 `flysync.*` 表示同步 flysync 模式下的所有对象。
- **数据转换**：支持将 UPDATE/DELETE 转换为带标记的 INSERT，或进行表/列名映射。

```ini
# 指定同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

# 设置服务器 ID，需全局唯一
property=replicator.extractor.dbms.serverId=1001

# 自动恢复参数（示例值，需根据实际环境调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

💡 **建议**：`repl_auto_recovery_max_attempts` 等恢复参数默认值通常为 30、60s、300s，文档中的其他数值仅为示例，请根据业务容忍度配置，避免无效重试消耗资源。

## 4. 验证测试

部署完成后，需通过多维度指标验证同步链路的健康状态。

### 4.1 基础连通性验证
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
- **预期结果**：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 或 `failure_record_file.log` 中的错误信息。

### 4.2 同步链路状态监控
登录 KFS 可视化管控平台，查看以下核心指标：
- **实时同步速度**：以“条/分钟”为单位，确认数据流转正常。
- **延迟指标**：查看 `appliedLatency`，**KFS 最小数据同步延迟可达 50ms**，确保满足实时性要求。
- **成功率**：确认同步任务的成功率接近 100%。
- **拓扑视图**：检查物理拓扑中源端与目标端的连接状态是否为绿色/在线。

### 4.3 数据一致性校验
在源端插入测试数据，观察目标端是否在秒级内同步成功。同时，检查 `replicator-user.log` 确认无解析错误。

## 5. 常见问题

### Q: 端口冲突或服务启动失败？
**A:** 检查 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）是否被占用。查看 `fsrepsvc.log` 确认绑定失败原因。确保防火墙已放行相关端口。

### Q: 同步延迟高或 CPU 占用过高？
**A:** KFS 设计为对源系统 CPU 占用率在 **5% 以内**。若占用过高，检查是否同步了大事务或未加索引的宽表。KFS 支持大事务分片处理，可优化事务粒度。

### Q: 数据库重启或主备切换后，同步会中断吗？
**A:** **KFS 支持断点续传**。当数据库重启或发生主备切换后，KFS 会自动检测日志位置变化，并从断点处继续同步，无需人工干预重置链路。

### Q: 过滤规则未生效？
**A:** 检查 `property=replicator.filter.replicate.do` 的配置格式。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围严格由 `replicate.do` 参数决定。

### Q: 连接异常与自动重连机制？
**A:** KFS 具备连接失败自动重连机制，默认重试 5 次。若重试后仍失败，请检查网络策略及数据库用户密码是否正确。

## 6. 最佳实践

### 6.1 性能调优建议
- **资源隔离**：建议将 KFS 部署在独立服务器或容器化环境中，避免与业务数据库争抢 CPU 和 IO 资源。
- **事务分片**：对于大事务，KFS 支持自动分片，无需手动拆分 SQL，但建议业务层避免超长事务，以保持低延迟。

### 6.2 高可用与容灾配置
- **HA 集群**：生产环境建议启用 HA 模式，配置至少 2 台机器加 1 个虚拟节点（仲裁节点）。确保 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 成员集合完全一致。
- **SSL 加密**：对于 Oracle 等敏感数据源，建议启用 SSL 加密连接校验，确保数据传输安全。

通过遵循上述步骤与配置规范，您可以快速搭建稳定、高效的异构数据同步链路，实现数据在异构平台间的无缝流转与一致性保障。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
