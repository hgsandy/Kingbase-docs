# 金仓数据库生态｜电科金仓异构数据同步软件 Kingbase FlySync 部署与实时增量同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7908b1bf-2a5d-4713-9a86-02d7002b9161.webp)

本文旨在指导 DBA 和运维工程师，在异构数据源（以 MySQL/Oracle 至 KingbaseES 为例）之间完成 <strong>[电科金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）</strong> 的安装部署、配置实时增量同步链路，并进行有效性验证。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析源库增量日志实现低延迟同步，支持全量搬迁后无缝切换至增量同步。

## 操作目标与适用环境

本指南的操作目标是建立一条从源数据库到目标 KingbaseES 的实时增量同步链路。适用场景包括异地容灾、数据集中共享、云迁移及业务连续性保障。

<strong>适用环境要求：</strong>
- <strong>操作系统</strong>：Linux 操作系统（如 CentOS 7+ 或 Ubuntu 18.04+）。
- <strong>硬件资源</strong>：建议 CPU 4 核及以上，内存 8GB 及以上，磁盘空间需根据同步数据量预留。
- <strong>网络环境</strong>：源库与目标库网络互通，防火墙需开放 KFS 所需端口。
- <strong>数据库版本</strong>：
    - 源端支持多种主流关系型数据库、开源数据库及消息队列（如 Oracle 10g-19c、MySQL 5.7/8.0、PostgreSQL、SQL Server 等）。
    - 目标端支持 KingbaseES V7 至 V9 版本。
    - <strong>注意</strong>：具体兼容性建议联系厂商确认，确保源端版本在支持列表内。

## 环境准备

在开始安装前，必须完成以下前置检查，以确保同步链路的稳定性。

1.  <strong>检查源库归档/增量日志</strong>：
    -   Oracle 需开启 Redo Log 归档。
    -   MySQL 需开启 Binlog 并设置 `binlog_format=ROW`。
    -   KingbaseES 需确保 KUFL 日志生成正常。
2.  <strong>检查端口可用性</strong>：
    -   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
    -   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志解析。
    -   ⚠️ <strong>警告</strong>：若端口被其他进程占用，必须在启动前修改配置或释放端口，否则服务将无法启动。
3.  <strong>检查目标库权限</strong>：
    -   创建专用的同步账号（如 `sync_user`），赋予其 DDL/DML 权限及读取系统视图的权限。

## 安装部署

请按照以下步骤在目标服务器上进行 KFS 的安装。

### 步骤 1：解压安装包

将安装包解压至指定目录，例如 `/opt/kfs/install`。

```bash
# 假设安装包位于当前目录，解压至 /opt/kfs/install
tar -zxvf KFS_V9.tar.gz -C /opt/kfs/install
```

<strong>预期结果</strong>：生成 `install` 目录，包含 `bin`, `conf`, `lib` 等子目录。

### 步骤 2：配置环境变量

KFS 的配置信息（如安装路径、端口）主要写在 `flysync.ini` 中，由安装脚本自动更新 shell 环境。无需手动 `export` 复杂的 KFS 环境变量。

```bash
# 编辑用户 profile 文件
vi ~/.bash_profile

# 添加以下内容（假设安装目录为 /opt/kfs/install）
export PATH=<install-directory>/bin:$PATH
```

<strong>验证方法</strong>：
执行 `source ~/.bash_profile` 后，运行 `echo <install-directory>`，应输出 `/opt/kfs/install`。

### 步骤 3：初始化与安装

使用 `fspm` 工具进行校验和安装。

```bash
# 1. 校验 flysync.ini 配置（整行不带参数）
fspm validate

# 2. 执行安装
fspm install
```

<strong>预期结果</strong>：
- `fspm validate` 返回校验通过。
- `fspm install` 完成服务注册，并在 `~/.bash_profile` 中写入必要的路径配置。

### 步骤 4：部署 License

将获取的 `license.dat` 文件复制到安装目录的 `conf` 或指定目录。

```bash
cp license.dat /opt/kfs/install/conf/
```

### 步骤 5：启动服务

```bash
# 启动 replicator 服务
replicator start
```

<strong>验证方法</strong>：
执行以下命令查看服务状态，应看到 `state: ONLINE`。

```bash
fsrepctl services
# 或针对特定服务
fsrepctl -service replicator status
```

<strong>注意</strong>：同步状态字段应显示为 `state: ONLINE` 或 `OFFLINE`，<strong>严禁</strong>使用 `running`、`active` 或 `UP` 等非标准状态描述。

## 配置实时增量同步链路

KFS 的核心配置集中在 `flysync.ini` 文件中。以下以 <strong>MySQL 源端</strong> 到 <strong>KingbaseES 目标端</strong> 的异构同步为例。

### 1. 配置 `flysync.ini`

请在 `<install-directory>/conf/flysync.ini` 中配置源端和目标端信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群配置（若部署 HA）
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
# 同步范围过滤：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 提取器配置
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，实际请根据业务容忍度调整）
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

<strong>关键配置说明：</strong>
- <strong>同步范围</strong>：通过 `property=replicator.filter.replicate.do` 控制。例如 `flysync.*` 表示同步 `flysync` 库下的所有对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。**
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 默认为 <strong>30</strong>，`repl_auto_recovery_delay_interval` 默认为 <strong>60s</strong>，`repl_auto_recovery_reset_interval` 默认为 <strong>300s</strong>。手册中的其他数值（如 100/10s）仅为示例，请以实际配置为准。
- <strong>HA 配置</strong>：`repl_ha_local_cluster_*` 用于目标端集群，`repl_ha_master_cluster_*` 用于源端集群。两者不得混列。

### 2. 配置 HA 参数（可选）

若部署高可用集群，需在 HA 包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>⚠️ 警告</strong>：
- `nodeId` 和 `nodeLists` 中的端口若为虚拟节点（仅参与仲裁），请使用 `-1`，如 `DB_HOST:-1::0`。
- 源端和目标端的集群成员列表必须完全一致，不得一处 1 台、另一处 2 台。
- 未达到半数节点在线时，HA 不会进行选主切换。

## 验证测试

配置完成后，需分阶段验证同步链路的有效性。

### 1. 启动同步任务

```bash
# 启动 replicator 服务（若之前已启动则跳过）
replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services`，确认 `state: ONLINE`。

### 2. 全量搬迁验证

KFS 支持在不中断业务的情况下进行存量数据全量搬迁（快照+整体传输）。

- <strong>操作</strong>：在管控平台或命令行发起全量同步任务。
- <strong>预期结果</strong>：监控平台显示全量进度条完成。
- <strong>数据一致性校验</strong>：
    使用 KFS 自带的校验工具或 SQL 比对关键表数据行数及哈希值。
    ```sql
    -- 示例：比对源端和目标端表行数
    SELECT COUNT(*) FROM flysync.test_table;
    ```

### 3. 增量同步验证

全量搬迁完成后，KFS 自动切换至增量同步模式，通过解析 KUFL 加密跟踪文件实现实时同步。

- <strong>操作</strong>：在源库 MySQL 中执行插入、更新或删除操作。
    ```sql
    INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_data');
    ```
- <strong>预期结果</strong>：
    - 目标库 KingbaseES 在毫秒级内同步变更。
    - <strong>企业版</strong>支持最小数据同步延迟 <strong>50ms</strong>（具体延迟受网络、源库负载影响，需结合实际环境确认）。
- <strong>监控验证</strong>：
    在管控平台查看 `appliedLatency` 指标，应显示低延迟状态。同时观察 `appliedLastSeqno` 是否持续增长。

### 4. 高可用容错验证

- <strong>操作</strong>：模拟 KFS 节点故障或源库重启。
- <strong>预期结果</strong>：
    - 服务自动恢复，支持断点续传。
    - 同步状态从 `OFFLINE` 恢复至 `ONLINE`。
    - 数据无丢失，校验通过。

## 常见问题

### Q: 同步任务启动失败，报错端口占用？
<strong>A:</strong> 检查 `flysync.ini` 中的 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）是否被其他进程占用。修改端口或停止冲突进程后重试。

### Q: 增量同步延迟过高（超过 50ms）？
<strong>A:</strong> 检查源库日志生成速度、网络带宽、KFS 服务器 CPU 负载（同步进程对源系统 CPU 占用率应控制在 <strong>5%</strong> 以内）。考虑增加多线程并行解析数量或优化源库性能。

### Q: 全量搬迁后，增量同步出现数据不一致？
<strong>A:</strong> 检查全量搬迁完成标志，确认源库在搬迁期间无新写入或已正确捕获搬迁期间的增量日志。KFS 支持忽略错误继续搬迁，出错数据会单独保存，需人工介入处理。

### Q: 如何忽略特定表的同步错误？
<strong>A:</strong> 配置 `ignore error` 参数，并将出错数据单独保存至指定目录，便于后续人工干预。

### Q: 异构数据源字段类型映射错误？
<strong>A:</strong> 在配置文件中检查字段映射规则，确保源库与目标库类型兼容。必要时使用转换函数或在目标库创建兼容视图。

## 最佳实践

💡 <strong>建议</strong>：

1.  <strong>监控先行</strong>：部署后立即启用可视化监控平台，关注延迟、吞吐量及错误率指标。KFS 具备可视化监控及数据流转统计能力，便于运维排查。
2.  <strong>最小化同步范围</strong>：初期配置仅同步必要 Schema 和表，避免全库同步带来的性能损耗。使用 `property=replicator.filter.replicate.do` 精确控制同步对象。
3.  <strong>定期校验</strong>：建立定期数据校验机制，确保长期同步的数据一致性。KFS 提供数据校验能力，可定期比对源端与目标端数据。
4.  <strong>日志保留策略</strong>：合理配置源库归档日志保留时间，避免日志堆积导致源库性能下降。KFS 依赖增量日志进行同步，日志清理需与同步进度协调。
5.  <strong>高可用部署</strong>：生产环境建议采用主备或集群模式部署 KFS，利用其断点续传和故障自动恢复能力，保障数据同步的高可用性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
