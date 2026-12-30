# 金仓数据库生态｜Kingbase FlySync异构数据同步实战：部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1fddceeb-b000-454d-8d4c-c561ac4eb5ef.webp)

本文档旨在为已采购 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师提供一套“跟着做就能跑通”的实操指南。KFS 是一款基于物理日志解析技术的异构数据同步软件，独立于数据库运行、不承载业务数据存储与查询，与 KingbaseES 互补。通过本文，您将掌握 KFS 的安装部署、核心配置、链路验证及故障排查方法，实现多种主流数据库及数据源间的高效实时同步。

## 操作目标与适用环境

本指南的操作目标是完成 KFS 基础环境的搭建与基础同步链路的配置。适用环境包括：
1. <strong>应用场景</strong>：同城/异地容灾、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设。
2. <strong>拓扑结构</strong>：支持一对一、一对多、多对一、级联、双向等多种拓扑结构，可任意组合延伸。
3. <strong>目标读者</strong>：负责数据集成与同步的 DBA 和运维工程师。

## 环境准备

在开始安装前，请确保满足以下系统要求并完成前置检查。

### 1. 系统与环境要求
- <strong>操作系统</strong>：支持主流 Linux 发行版（如 CentOS、RedHat、Ubuntu 等）。
- <strong>网络端口规划</strong>：确保防火墙放行以下默认端口，避免端口冲突。
  - <strong>RMI 端口</strong>：默认 `11000`（用于服务间通信）。
  - <strong>KUFL 端口</strong>：默认 `3112`（用于日志捕获）。
  - <strong>管控平台</strong>：默认 `8089`。
  - <strong>服务中心</strong>：默认 `8090`。
  - <strong>比对服务</strong>：默认 `8091`。

> 💡 建议：在部署前使用 `netstat -tlnp` 或 `ss -tlnp` 命令检查上述端口是否被其他进程占用，确保端口资源可用。

### 2. 前置检查清单
- <strong>源端数据库</strong>：
  - 开启归档模式（Archive Log）或 WAL 日志（针对 KingbaseES/PostgreSQL 兼容模式）。
  - 创建专用的同步用户，并赋予读取日志和查询字典表的权限。
  - 确保数据库处于 `ARCHIVELOG` 或等效的持续日志记录模式。
- <strong>目标端数据库</strong>：
  - 确保目标库版本在 KFS 支持列表内（如 KingbaseES V9，MySQL 5.7/8.0 等）。
  - 目标库无需开启特殊日志模式，但需确保同步用户具有写入权限。

## 安装部署

KFS 的安装过程相对标准化，主要包含解压、初始化配置、安装服务及启动组件。请严格按照以下步骤执行。

### 步骤一：解压安装包

将下载好的 KFS 安装包上传至服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 假设安装包名为 kfs-installer.tar.gz
tar -zxvf kfs-installer.tar.gz
cd kfs-install-dir
```

<strong>预期结果</strong>：目录下生成 KFS 的安装文件结构，包含 `fspm` 管理脚本及配置文件模板。

### 步骤二：编写基础配置文件

在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。这是 KFS 的核心配置文件，定义了安装路径、HA 集群信息及源/目标端连接参数。

⚠️ <strong>警告</strong>：配置文件中的密码字段若包含特殊字符，建议使用引号包裹或进行转义，避免解析错误。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式配置示例
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

# 源端配置示例 (以 MySQL 为例)
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=REDACTED
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围过滤：仅同步 flysync 库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

# 目标端配置示例 (以 KingbaseES 为例)
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=REDACTED
datasource-type=kingbase
```

<strong>预期结果</strong>：`flysync.ini` 文件生成，包含 `[defaults]`、源端 `[mysql_master]` 和目标端 `[kes_slave]` 等完整段落。

### 步骤三：验证与安装

使用 `fspm` 工具校验配置文件语法，并执行安装。

```bash
# 1. 校验配置文件语法
./fspm validate

# 2. 执行安装
./fspm install
```

<strong>预期结果</strong>：
- `validate` 命令执行后无报错输出，提示配置校验通过。
- `install` 命令执行后，提示服务安装成功，并在 `profile-script` 指定的路径（如 `~/.bash_profile`）中写入环境变量。

### 步骤四：部署 License 并启动服务

将授权文件 `license.dat` 复制到安装目录。

⚠️ <strong>警告</strong>：License 文件必须放置在 `install-directory` 下，否则服务将无法启动。

```bash
cp license.dat /opt/kfs/install/
```

启动同步服务：

```bash
# 启动 replicator 服务
./replicator start
```

<strong>验证方法</strong>：
执行以下命令检查服务状态，确认状态为 `ONLINE`。

```bash
./fsrepctl services
# 或检查特定服务
./fsrepctl -service replicator status
```

<strong>预期结果</strong>：输出中应包含 `state: ONLINE`，且 `appliedLastSeqno` 数值随时间增长，`appliedLatency` 保持在较低水平。

## 配置步骤详解

### 1. 配置同步范围过滤

KFS 默认解析所有表对象的 DML 语句。若需限制同步范围，必须配置 `property=replicator.filter.replicate.do`。

- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围严格由上述 filter 参数控制。

### 2. 高可用（HA）配置要点

若部署 HA 集群，需确保 `flysync.ini` 与 HA 包 `conf/config.properties` 中的集群成员列表完全一致。

- <strong>config.properties 示例</strong>：
  ```properties
  dataPath=../data
  groupId=kfsha_target
  nodeId=DB_HOST:8081::100
  nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
  ```
- <strong>约束</strong>：
  - `nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中。
  - `flysync.ini` 中的 HA 键为 `repl_ha_local_cluster_*`（目标端）和 `repl_ha_master_cluster_*`（源端）。
  - <strong>严禁</strong>将源端和目标端机器混入同一个 `local` 列表。
  - 虚拟节点（如 `DB_HOST:-1::0`）仅参与仲裁，不承载同步，端口写 `-1`。

## 验证测试

### 1. 链路连通性验证

通过管控平台（默认端口 8089）登录 Web UI，查看“同步链路”页面。

- <strong>检查项</strong>：链路状态应为绿色或显示 `ONLINE`。
- <strong>关键指标</strong>：观察 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否在可接受范围内（如亚秒级）。

### 2. 数据同步验证

在源端插入测试数据：

```sql
-- 源端 MySQL 操作
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
```

在目标端查询：

```sql
-- 目标端 KingbaseES 操作
SELECT * FROM flysync.test_table WHERE id = 1;
```

<strong>预期结果</strong>：目标端应立即或延迟极短时间后出现该条记录。

### 3. 数据一致性校验

KFS 内置比对服务（默认端口 8091），支持数据校验与修复。

1. 在管控平台发起“数据校验”任务。
2. 查看校验报告，确认源端与目标端数据差异为 0。
3. 若发现差异，使用内置修复工具进行修复，确保事务级一致性。

## 常见问题 (FAQ)

### Q: KFS 目前支持哪些具体的数据库版本作为源端或目标端？
A: KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括：
- <strong>Oracle</strong>: 10g/11g/12c/19c，支持 RAC、Data Guard 等。
- <strong>MySQL</strong>: 5.5.48/5.7/8.0，支持集群。
- <strong>KingbaseES</strong>: V9，支持读写分离集群及各种兼容模式。
- <strong>SQL Server</strong>: 2008 至 2022 版本。
- <strong>其他</strong>: MongoDB 等处于 POC 状态，具体兼容性建议联系厂商确认。

### Q: 安装 KFS 后，默认的端口号是多少？如何确认端口未被占用？
A: 默认 RMI 端口为 `11000`，KUFL 端口为 `3112`。管控平台默认 `8089`，服务中心默认 `8090`，比对服务默认 `8091`。安装前建议使用 `netstat -tlnp | grep <端口>` 检查占用情况。

### Q: 如何配置只同步特定表的 DML 操作，而不是所有表？
A: 修改 `flysync.ini` 中的 `[defaults]` 或源端配置段，添加参数：
`property=replicator.filter.replicate.do=database_name.table_pattern`
例如：`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下所有表。

### Q: 如何验证源端和目标端的数据一致性？
A: 使用 KFS 内置的比对服务。在管控平台创建校验任务，系统会自动扫描源和目标端数据并生成差异报告。若存在不一致，可利用修复功能进行数据修正，确保端到端的事务级一致性。

### Q: KFS 支持哪些同步拓扑结构？是否支持双向同步？
A: 支持 1 对 1、1 对 N、N 对 1、双向、级联等多种拓扑。双向同步可用于双活或双向容灾场景。级联场景下可控制中间节点是否同步。

## 最佳实践

### 1. 性能优化建议
- <strong>资源分配</strong>：请根据实际数据量评估服务器配置，避免资源瓶颈。
- <strong>网络带宽</strong>：确保源端与 KFS、KFS 与目标端之间的网络带宽充足，特别是大表全量同步时。

### 2. 高可用配置规范
- <strong>节点数量</strong>：HA 集群至少需要 2 台物理机器 + 1 个虚拟节点。
- <strong>选主机制</strong>：未达到半数节点在线时，HA 不会进行选主切换。请确保集群节点数量符合奇数要求，避免脑裂。
- <strong>日志保留</strong>：定期清理 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，避免磁盘写满。

### 3. 监控与告警
- <strong>关键指标</strong>：监控 `state: ONLINE/OFFLINE/ERROR` 状态变化。
- <strong>延迟监控</strong>：关注 `appliedLatency`，若延迟持续升高，需检查源端日志生成速度或目标端写入性能。
- <strong>断点续传</strong>：KFS 支持断点续传，网络中断恢复后，同步会自动从断点继续，无需人工干预，但需确保源端日志未过期。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
