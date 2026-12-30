# 金仓数据库生态｜Kingbase FlySync配置源端：从参数到部署

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e9ddb29d-edba-4ae4-b777-0807ba028d61.webp)

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）作为企业级异构数据同步工具，其核心能力在于打通不同数据库之间的数据链路。**源端配置的正确性直接决定了同步链路的稳定性与数据一致性**，因此必须严格区分“源端数据库层参数调整”与“KFS 软件层配置”。本指南基于 KFS 对多种主流关系型数据库（如 PostgreSQL、MySQL、MariaDB 及 KingbaseES 等）的支持能力，提供从环境准备、安装部署到参数配置的标准操作流程。

## 操作目标

本操作旨在指导运维工程师完成 KFS 源端节点的标准化配置。目标包括：
1. 完成 KFS 软件在源端服务器的安装与环境初始化。
2. 正确修改 `flysync.ini` 配置文件，建立 KFS 与源端数据库的连接通道。
3. 针对特定数据库类型（如 MySQL）进行异构同步特有的参数适配。
4. 验证源端链路状态，确保 KFS 能正常读取源端日志并启动同步服务。

### 适用环境说明

本指南适用于以下环境：
- **源端数据库**：支持多种主流关系型数据库、开源数据库及云数据库。根据技术资料，明确支持的源端包括 PostgreSQL、MySQL、MariaDB 和 KingbaseES V9 单机环境。
- **KFS 版本**：KFS 版本序列独立于数据库，具体版本请以实际安装包为准。
- **网络环境**：KFS 服务器需与源端数据库服务器网络互通，且需开放 KFS 内部通信端口（如 RMI、KUFL 端口）及源端数据库业务端口。

## 环境准备

在开始安装 KFS 之前，必须确保源端数据库已满足同步所需的底层条件，并准备好 KFS 软件的安装介质。

### 源端数据库前置检查清单

**⚠️ 警告**：不同数据库的参数调整命令差异巨大，严禁直接套用通用 SQL。以下仅为检查方向，具体参数修改需参考对应数据库官方文档。

1.  **日志模式检查**：确保源端数据库开启了必要的日志记录功能（如 MySQL 的 binlog，PostgreSQL 的 WAL，KingbaseES 的归档日志）。
2.  **权限检查**：创建专用的同步账号，授予其读取日志及元数据的权限。
3.  **参数调整**：
    -   **MySQL**：需确保 `server-id` 全局唯一，且开启 `binlog_format=ROW` 及 `binlog_row_image=FULL`。
    -   **KingbaseES/PostgreSQL**：需调整 `wal_level` 为 `logical` 或 `replica`，并配置 `max_replication_slots`。
    -   **其他数据库**：具体兼容性建议联系厂商确认，确保支持逻辑复制槽或日志解析。

### KFS 软件部署前提

-   **操作系统**：Linux（CentOS 7/8, Ubuntu 18.04/20.04 等主流发行版）。
-   **用户权限**：建议使用非 root 用户（如 `kfs_user`）进行安装，避免权限冲突。
-   **依赖检查**：确保系统已安装 Java 运行时环境（JRE/JDK），版本需符合 KFS 安装包要求。

## 安装部署

KFS 的安装采用命令行工具 `fspm` 进行标准化部署。请严格按照以下步骤执行，确保环境一致性。

### 步骤 1：KFS 软件基础安装

1.  解压安装包至目标目录。
2.  在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3.  执行校验命令，确保配置语法正确。

```bash
# 1. 解压安装包（示例）
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/

# 2. 创建配置文件 flysync.ini
# 注意：此处仅展示结构，具体参数见配置步骤
vi ~/flysync.ini

# 3. 执行整行校验（不带参数）
fspm validate
```

**预期结果**：`fspm validate` 执行后无报错输出，提示配置校验通过。

### 步骤 2：验证安装结果

1.  执行安装命令，完成软件组件的注册与初始化。
2.  复制 License 文件到安装目录。
3.  启动 KFS 服务。

```bash
# 1. 执行安装
fspm install

# 2. 复制 License 文件
cp license.dat /opt/kfs/install/

# 3. 启动服务
replicator start
```

**预期结果**：服务启动成功，无异常退出。

**验证方法**：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
**关键检查点**：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

## 配置步骤

KFS 的核心配置集中在 `flysync.ini` 文件中。该文件分为 `[defaults]` 公共配置段和具体的数据源配置段（如 `[mysql_master]`）。

### 关键配置文件：flysync.ini 结构解析

`flysync.ini` 是 KFS 运行的唯一配置文件入口。
-   `[defaults]`：定义全局默认参数，如安装路径、RMI 端口、HA 集群信息。
-   `[<source_name>]`：定义具体的源端或目标端节点，包含数据库连接信息及同步策略。

### 公共参数配置（user, install-directory 等）

在 `[defaults]` 段中，必须配置以下基础参数：

```ini
[defaults]
# 软件安装目录
install-directory=/opt/kfs/install
# 环境变量脚本路径
profile-script=~/.bash_profile
# RMI 远程访问端口，默认 11000
rmi-port=11000
# HA 集群模式开关
repl_ha_cluster_mode=true
```

**注意**：`rmi-port` 默认值为 11000。若环境中已有其他服务占用此端口，需修改为可用端口，并确保防火墙放行。

### 源端连接参数配置（replication-host, port, user 等）

在具体的源端配置段（例如 `[mysql_master]`）中，需填写源端数据库的连接信息。以下是关键参数说明：

```ini
[mysql_master]
role=master
# 源端数据库 IP
master=DB_HOST
# 源端数据库端口
replication-port=3306
# 同步账号
replication-user=sync_user
# 同步账号密码
replication-password=<占位符>
# 数据源类型
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# KUFL 端口，默认 3112
kufl-port=3112
```

**关键参数解析**：
-   `datasource-type`：指定源端数据库类型，KFS 据此加载对应的解析器。
-   `replication-host` / `replication-port`：源端数据库的实际地址。
-   `kufl-port`：KFS 服务间通信端口，默认 3112。

### 异构源端特有参数配置（以 MySQL 为例）

针对 MySQL 源端，KFS 需要额外的参数来处理异构同步中的特殊问题，如 `serverId` 冲突和字符集乱码。

```ini
[mysql_master]
# ... 上述连接参数 ...

# 避免 MySQL 解析字符串出现乱码
enable-heterogeneous-master=true

# 指定 MySQL 的 serverId，必须与 MySQL 原生 server-id 不冲突
# 建议设置为一个较大的唯一值，如 1001
property=replicator.extractor.dbms.serverId=1001
```

**⚠️ 警告**：`serverId` 必须全局唯一。如果 KFS 配置的 `serverId` 与 MySQL 主从复制中使用的 `server-id` 重复，会导致主从冲突或同步中断。

### 同步范围控制

默认情况下，KFS 可能尝试同步所有库表。为避免资源浪费，建议通过 Filter 参数明确同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。真正的范围控制依赖 `property=replicator.filter.replicate.do`。

## 验证测试

配置完成后，必须通过工具验证链路连通性，确保 KFS 能正确读取源端数据。

### 方法 1：通过 KFS 管理控制台检查源端状态

1.  访问 KFS 管控平台（默认 HTTP 端口 8089）。
2.  进入“同步管理”或“服务状态”页面。
3.  查看源端节点的状态。

**预期结果**：
-   源端状态显示为 **ONLINE**。
-   `appliedLastSeqno`（已应用序列号）持续增长。
-   `appliedLatency`（延迟时间）保持在合理范围（通常 < 1秒）。

**验证方法**：
若状态为 `ERROR`，请检查 `replicator-user.log`。常见错误包括：
-   `Connection refused`：源端数据库端口不通或账号密码错误。
-   `Binlog not found`：源端未开启日志或路径配置错误。

### 方法 2：日志验证同步链路连通性

在 KFS 服务器终端执行以下命令，实时查看同步日志：

```bash
# 查看同步服务日志
tail -f /opt/kfs/install/logs/replicator-user.log
```

**关键检查点**：
-   日志中出现 `Start replicating...` 表示开始同步。
-   无 `ERROR` 或 `Exception` 关键字。
-   对于 MySQL 源端，确认无乱码警告日志。

## 常见问题

### Q：KFS 支持哪些数据库作为源端？配置前需要做哪些数据库层面的参数修改？
**A**：KFS 支持多种主流关系型数据库、开源数据库及云数据库作为源端，包括 PostgreSQL、MySQL、MariaDB 和 KingbaseES V9 等。配置前需确保源端数据库开启了逻辑复制所需的日志模式（如 MySQL 的 binlog，PG/KES 的 WAL），并创建了具有读取权限的专用同步账号。具体数据库参数调整需参考对应数据库官方文档。

### Q：flysync.ini 中 rmi-port 和 kufl-port 的作用及默认值是多少？
**A**：`rmi-port` 用于 KFS 管控平台与服务间的远程调用通信，默认值为 **11000**；`kufl-port` 用于 KFS 服务间的数据传输与心跳检测，默认值为 **3112**。这两个端口需在防火墙中放行，且不得与系统其他服务冲突。

### Q：当源端为 MySQL 时，如何配置以避免字符串乱码并确保 serverId 唯一？
**A**：在 `flysync.ini` 的源端配置段中，设置 `enable-heterogeneous-master=true` 以启用异构处理，避免乱码。同时，必须设置 `property=replicator.extractor.dbms.serverId=<唯一值>`，确保该值与 MySQL 原生配置的 `server-id` 不重复，通常建议设置为大于 1000 的随机整数。

### Q：如何配置 flysync.ini 以实现仅同步特定数据库或表的数据？
**A**：使用 `property` 参数配置过滤器。例如，设置 `property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。若需同步多库，可使用逗号分隔或正则表达式（视具体版本支持情况而定）。
svc-extractor-filters=replicate

### Q：在 KFS-HA 部署场景中，源端集群节点配置的端口（8081）与管控平台端口（8089）有何区别，如何避免冲突？
**A**：**8089** 是 KFS 管控平台的默认 HTTP 访问端口，用于 Web 管理界面；**8081** 是 KFS-HA 集群内部节点间通信的示例端口（在 `config.properties` 和 `flysync.ini` 的 HA 配置中使用）。两者用途不同，互不冲突。但需确保 8081 端口在集群节点间互通，且未被其他服务占用。注意：8088 并非 KFS 默认端口，切勿误配。

## 最佳实践

### 生产环境参数调优建议

1.  **端口规划**：建议在生产环境中自定义 `rmi-port` 和 `kufl-port`，避免使用默认值，以减少潜在冲突风险。
2.  **HA 节点配置**：在 HA 模式下，`repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 必须列出同一集群的全部节点，且成员集合完全一致。未达半数节点在线时，HA 不会切换主节点，请确保集群节点数量至少为 2 台物理节点 + 1 个虚拟仲裁节点。
3.  **日志轮转**：定期清理 `fsrepsvc.log` 和 `replicator-user.log`，避免磁盘占满导致服务异常。

### 配置备份与版本管理

-   **配置备份**：每次修改 `flysync.ini` 前，务必备份原文件（如 `flysync.ini.bak`）。
-   **版本控制**：将 `flysync.ini` 纳入 Git 等版本控制系统管理，记录每次变更的负责人、时间及原因，便于故障回溯。

**💡 建议**：在进行大规模数据迁移或同步前，先在测试环境使用小样本数据验证 `flysync.ini` 配置，特别是 `replication-password` 和 `serverId` 等敏感或易错参数，确认无误后再应用于生产环境。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
