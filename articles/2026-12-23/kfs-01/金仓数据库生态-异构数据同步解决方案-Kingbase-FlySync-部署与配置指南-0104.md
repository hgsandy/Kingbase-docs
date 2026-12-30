# 金仓数据库生态｜异构数据同步解决方案：Kingbase FlySync 部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1bf72d37-0387-4894-bbfb-4aa0e22f35e9.webp)

本文档旨在为已采购 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师提供从安装到验证的完整实操指南。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过物理日志解析技术实现异构平台间的数据任意方向按需流转。本文以 Linux 环境为例，演示如何搭建源端（如 MySQL）至目标端（如 KingbaseES）的实时同步链路，确保数据不丢失、状态可监控、数据量可统计、一致性可保障。

## 1. 环境准备

在开始部署前，请确认操作环境满足以下基础要求，这是保障同步链路稳定性的前提。

### 1.1 系统依赖检查
KFS 服务端运行依赖 Java 环境。请确保目标服务器上已安装 JDK 1.8 或更高版本。
```bash
# 检查 Java 版本
java -version
```
<strong>预期结果</strong>：输出包含 `version "1.8.x"` 或更高版本的详细信息。

### 1.2 数据库前置配置
源端和目标端数据库需开启相应的日志模式，以便 KFS 进行 CDC（变更数据捕获）解析。
- <strong>源端（以 MySQL 为例）</strong>：需开启 `binlog`，格式建议为 `ROW`。
- <strong>目标端（以 KingbaseES 为例）</strong>：需确保目标库存在，且同步用户具备相应的写入权限。

<strong>预期结果</strong>：源端数据库日志模式已正确配置，网络端口对 KFS 部署节点开放。

## 2. 安装部署

KFS 采用解压即用的安装方式，无需复杂的编译过程。

### 2.1 解压安装包
将安装包上传至服务器，并在安装用户 `$HOME` 目录下进行解压。
```bash
# 假设安装包名为 kfs-installer.tar.gz
tar -zxvf kfs-installer.tar.gz
```
<strong>预期结果</strong>：当前目录下生成 `kfs` 或类似名称的安装目录。

### 2.2 目录结构说明
解压后的目录包含以下关键子目录，请熟悉其用途：
- `bin`：包含启动脚本、管理工具（如 `fsrepctl`）等可执行文件。
- `conf`：存放核心配置文件，如 `flysync.ini` 和 HA 配置。
- `lib`：存放 JDBC 驱动及 KFS 内部依赖库。

## 3. 配置步骤

配置是 KFS 部署的核心环节，主要涉及 `flysync.ini` 文件的编写。

### 3.1 初始化配置文件
在安装用户主目录下创建 `flysync.ini`。这是 KFS 的主控配置文件，所有服务参数均在此定义。

### 3.2 源端与目标端连接配置
在 `flysync.ini` 中分别定义源端（Master）和目标端（Slave）的连接信息。以下是一个典型的异构同步配置示例（MySQL 源 -> KingbaseES 目标）：

```ini
[defaults]
# 基础安装路径
install-directory=/opt/kfs/install
# RMI 端口，用于服务间通信
rmi-port=11000

[mysql_master]
# 角色定义
role=master
# 源端数据库连接信息
master=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<你的密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 启用异构主库支持
enable-heterogeneous-master=true

[kes_slave]
# 角色定义
role=slave
# 目标端数据库连接信息
master=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<你的密码>
datasource-type=kingbase
```

<strong>预期结果</strong>：配置文件语法正确，源端和目标端 IP、端口、用户名密码无误。

### 3.3 同步范围与过滤配置
通过 `property` 参数精确控制同步对象，支持基于正则表达式的过滤，避免全表同步带来的性能压力。

```ini
# 在 [mysql_master] 或全局配置段中添加
# 仅同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 设置服务器 ID，需唯一
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：KFS 将仅解析并同步符合正则表达式规则的数据对象。

## 4. 验证测试

配置完成后，需通过命令行工具验证链路连通性及同步状态。

### 4.1 服务启动与状态检查
使用 `fspm` 工具进行配置校验并启动服务。

```bash
# 1. 校验配置文件
fspm validate

# 2. 安装/更新配置到系统
fspm install

# 3. 启动 replicator 服务
replicator start
```

<strong>预期结果</strong>：`fspm validate` 无报错；`replicator start` 返回启动成功信息。

### 4.2 同步状态监控
使用 `fsrepctl` 命令查看服务运行状态及同步进度。

```bash
# 查看服务整体状态
fsrepctl services

# 查看特定服务状态，应显示 state: ONLINE
fsrepctl -service replicator status
```

<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 日志中应出现 `appliedLastSeqno` 持续增长，表明数据正在实时同步。
- <strong>关键指标</strong>：同步延迟应控制在亚秒级，企业版环境下最小延迟可达 <strong>50ms</strong>。

### 4.3 数据一致性校验
在源端插入测试数据，观察目标端是否实时写入。

```sql
-- 源端 MySQL
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_kfs');

-- 目标端 KingbaseES
SELECT * FROM flysync.test_table;
```

<strong>预期结果</strong>：目标端能立即查询到源端插入的数据，且数据格式一致。

## 5. 常见问题

### Q: KFS 支持哪些具体的异构数据库组合进行实时同步？
A: KFS 支持丰富的源/目标数据库类型，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。例如，源端可以是 Oracle、MySQL、PostgreSQL、KingbaseES 等，目标端同样支持这些类型以及集群架构（如 Oracle RAC、MySQL 集群）。具体兼容性建议联系厂商确认。

### Q: 如何配置 KFS 只同步特定的表和字段？
A: 使用配置参数 `property=replicator.filter.replicate.do`，并结合正则表达式进行数据对象过滤。例如 `property=replicator.filter.replicate.do=flysync.user_*` 可同步以 `user_` 开头的表。

### Q: KFS 安装后，默认端口是多少？如何确认服务启动成功？
A: 管控平台默认端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。确认服务启动成功的方法是执行 `fsrepctl services`，查看输出中是否包含 `state: ONLINE`，并检查上述端口是否处于监听状态。

### Q: 在低配环境（如 1C2G）下，KFS 的性能表现如何？
A: 在 1C2G 环境下，KFS 的增量同步能力约为一天 <strong>文档给出的吞吐口径B</strong>。请注意，这是增量同步指标，而非全量搬迁指标。全量搬迁对外口径通常为 200GB/小时，具体性能受硬件配置和网络影响，建议参考企业版资源配额控制功能进行调优。

### Q: 如果同步过程中发生中断，如何确保数据不丢失？
A: KFS 支持断点续传和数据校验修复功能。当网络波动或服务重启后，KFS 会自动从断点继续同步，并通过内部加密跟踪文件（KUFL）保证端到端传输的一致性。

## 6. 最佳实践

### 💡 建议：启用企业版资源配额控制
在生产环境中，建议开启 KFS 企业版的资源配额功能。通过配置多线程并行解析、小事务合并入库及数据传输压缩，可以将同步进程对源系统 CPU 的占用率控制在 <strong>5% 以内</strong>，从而避免同步任务对业务数据库造成性能冲击。

### 💡 建议：定期校验数据一致性
虽然 KFS 具备数据校验能力，但建议定期执行全量或增量校验任务，确保源端与目标端的数据一致性。对于关键业务，可配置校验失败时的告警通知，以便运维人员及时介入处理。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
