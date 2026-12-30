# 金仓数据库生态｜Kingbase FlySync部署实操：从环境搭建到同步链路配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6f3a6eb9-5c2c-40cb-9bc7-a34656c8a05d.webp)

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)是一款面向异构数据平台间实现实时、增量数据同步的产品。基于物理日志解析技术，KFS 支持断点续传、数据一致性比对修复及可视化管控，广泛应用于同城/异地容灾、数据平滑升级替换、数据集中共享与分发等场景。本文旨在提供一份“跟着做就能跑通”的实操指南，帮助 DBA 和运维工程师快速完成从环境准备、安装部署到同步链路配置的全过程。

**核心目标**：在兼容的操作系统与硬件环境下，通过集中或分离部署模式，完成 KFS 的安装与配置，建立稳定的实时同步链路，并具备故障自动恢复与断点续传能力。

## 1. 操作目标

### 1.1 适用场景与目标
KFS 的核心价值在于通过解析数据库物理日志，实现异构数据源之间的任意方向按需流转。其目标不仅是数据的实时复制，更强调**数据不丢失、状态可监控、流转数据量可统计、数据一致性可保障**。

### 1.2 读者前置要求
- 读者需具备 Linux/Windows 基础操作能力。
- 需已获取 KFS 安装包及 License 文件。
- 源端与目标端数据库需已就绪，并具备相应的同步账号权限。

## 2. 环境准备

### 2.1 操作系统与硬件要求
KFS 具备广泛的硬件与操作系统兼容性，支持**中标麒麟、银河麒麟及其他主流 Linux 发行版**。在 CPU 架构方面，KFS 支持 X86 系列以及国产龙芯、飞腾、鲲鹏等 CPU 体系结构，并具备与这些版本服务器和管理工具之间的无缝互操作能力。

### 2.2 依赖项与前置检查清单
- **网络连通性**：确保源端、目标端及 KFS 部署节点之间的网络互通，特别是 RMI/JMX 端口及 KUFL 端口的防火墙策略。
- **磁盘空间**：预留足够的空间用于存放同步日志及中间文件。
- **时间同步**：建议所有节点配置 NTP 时间同步，避免时钟偏差导致同步异常。

## 3. 安装部署

### 3.1 安装包结构解析
KFS 提供图形化安装程序及手动部署包两种形式：
- **图形化安装包**：`KingbaseFlySync-V00XR00XC00XBYYYYMMDD-Linux-XXXX.tar.gz` (Linux) 或 `.zip` (Windows)。
- **手动部署包**：包含 `manager.tar.gz`（服务中心）、`console.tar.gz`（管控平台）、`compare.tar.gz`（比对服务）、`replicator.tar.gz`（同步程序）。

### 3.2 图形化安装步骤（Linux/Windows）
1. 解压安装包。
2. 执行图形化安装向导，按照提示选择安装路径。
3. 安装完成后，系统会自动生成基础配置文件。

### 3.3 手动部署关键组件
若选择手动部署，需按以下顺序操作：
1. 解压 `replicator.tar.gz` 至目标目录。
2. 解压 `manager.tar.gz`、`console.tar.gz`、`compare.tar.gz` 至对应服务目录。
3. 确保安装用户拥有相应目录的读写权限。

## 4. 配置步骤

### 4.1 部署模式选择：集中 vs 分离
KFS 支持两种部署模式：
- **集中部署**：KFS 与数据库部署在同一台机器上。适用于资源受限或测试环境。
- **分离部署**：KFS 与数据库分离部署。适用于生产环境，避免同步进程占用数据库服务器资源，提升稳定性。

### 4.2 关键配置文件与参数说明
**⚠️ 警告**：以下配置涉及核心同步逻辑，修改前请备份原文件。

在安装用户 `$HOME` 目录下创建 `flysync.ini`。以下为一个标准的配置模板，包含源端（MySQL）与目标端（KingbaseES）的配置示例：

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

**关键参数说明**：
- `repl_auto_recovery_max_attempts=30`：故障恢复最大尝试次数，**默认值为 30**（示例中可能为 100，请以默认值为准）。
- `repl_auto_recovery_delay_interval=60s`：恢复延迟间隔，**默认值为 60s**。
- `repl_auto_recovery_reset_interval=300s`：重置间隔，**默认值为 300s**。

### 4.3 同步范围与过滤配置
KFS 默认解析所有表对象的 DML 语句。若需指定同步范围，可通过 `property` 参数控制。例如，`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。

**💡 建议**：在生产环境中，建议通过 `ddlscan` 工具进行表结构迁移，该工具基于数据类型匹配实现默认转换，确保源端与目标端结构一致性。

## 5. 验证测试

### 5.1 组件状态检查
执行以下命令验证 KFS 服务是否正常运行：
```bash
fspm validate
fspm install
replicator start
```
**预期结果**：服务启动后，执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。

### 5.2 同步链路连通性测试
1. 在源端数据库执行简单的 DML 操作（如 `INSERT`）。
2. 在目标端数据库查询对应表，确认数据是否实时出现。
3. 检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`，确认无报错信息。

### 5.3 数据一致性验证
利用 KFS 内置的比对服务，对源端与目标端数据进行一致性校验。KFS 支持数据一致性比对和修复，确保在复杂网络或故障恢复后数据的一致性。

## 6. 常见问题

### Q: KFS 支持哪些具体的异构数据源？
A: KFS 面向异构数据平台，支持丰富的异构数据源及数据类型。具体支持的源数据库列表需查阅最新官方兼容性列表。

### Q: KFS 的管控平台和服务中心默认端口是多少？
A: 管控平台默认端口为 8089，服务中心默认端口为 8090，比对服务默认端口为 8091。

### Q: 在低配服务器（如 1C2G）上运行 KFS 性能如何？
A: KFS 企业版在源系统 CPU 占用率控制在 5% 以内，支持资源配额。但具体的全量搬迁速度和增量同步速度数值需结合实际环境压测。全量搬迁对外口径为 文档给出的全量搬迁口径，增量同步能力在 1C2G 环境下约为 文档给出的吞吐口径/天，**此为增量同步指标，非全量搬迁指标**。

### Q: KFS 与其他商业方案相比有哪些优势？
A: KFS 基于物理日志解析技术，支持断点续传、数据一致性比对修复及可视化管控。其特点包括对 Kingbase 日志（归档/xlog）的深度解析支持，以及针对国产硬件架构（龙芯、飞腾等）的无缝互操作。

### Q: 如果同步过程中出现数据冲突，KFS 如何处理？
A: KFS 企业版支持数据冲突处理机制及同步记录审计。具体策略（如忽略、覆盖或报错）需结合 `property` 参数配置及详细的管理控制台设置。建议开启审计功能以便追踪冲突记录。

## 7. 最佳实践

### 7.1 高可用架构建议
KFS 企业版支持高可用（HA）部署。建议配置至少 2 台机器加 1 个虚拟节点，虚拟节点仅参与仲裁，不承载同步。确保 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 成员集合完全一致。

### 7.2 性能优化参数调优
- **并行处理**：启用多处理器、多线程并行解析与入库，提升吞吐量。
- **压缩传输**：开启同步数据传输压缩及 KUFL 中间文件存储/传输压缩，降低带宽占用。
- **资源配额**：合理设置资源配额，避免同步进程影响源数据库性能。

### 7.3 监控与审计策略
- **状态监控**：通过管控平台实时监控 `state: ONLINE/OFFLINE/ERROR` 及 `appliedLastSeqno` 增长情况。
- **审计记录**：开启同步记录审计，定期分析同步延迟与异常记录，确保数据流转的可追溯性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
