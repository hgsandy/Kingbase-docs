# 金仓数据库生态｜Kingbase FlySync双向同步搭建：双轨并行实操指南

在数据库平滑升级、双活容灾或数据迁移过渡期，运维团队常面临<strong>双轨并行</strong>（即双向同步）的架构需求。本文旨在指导 DBA 和运维工程师利用<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>搭建双向同步链路，实现两个数据库节点间的实时数据流转。通过本指南，您将掌握 KFS 双向拓扑的配置方法、数据一致性保障机制及环路规避策略，确保在异构数据平台间实现安全、高效的实时增量同步。

## 1. 操作目标与适用环境

本指南的操作目标是部署 KFS 实现<strong>双向同步（Bidirectional Synchronization）</strong>。在此模式下，两个数据库节点分别搭建 KFS 实例，互相作为对方的源端和目标端，形成闭环数据流。该架构特别适用于以下场景：
*   <strong>平滑升级过渡</strong>：新旧数据库并行运行，数据实时双向同步，业务可随时切换。
*   <strong>双活数据中心</strong>：两地数据中心互为灾备，实现读写分流或故障快速切换。
*   <strong>异构数据整合</strong>：将不同版本的数据库或异构数据库（如 MySQL 与 KingbaseES）进行数据汇聚与分发。

<strong>适用环境</strong>：
*   <strong>操作系统</strong>：通用 Linux 发行版。
*   <strong>数据库</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
*   <strong>网络</strong>：节点间需保持低延迟、高带宽的网络连通性，支持跨网段及物理隔离网络同步。

## 2. 环境准备与前置检查

在开始安装前，请确保满足以下基础条件，以避免后续配置冲突。

1.  <strong>端口规划</strong>：确保以下端口未被占用，并在防火墙中放行。
    *   <strong>RMI/JMX 端口</strong>：11000/11001（用于服务间通信）。
    *   <strong>KUFL 端口</strong>：3112/3113（用于源端捕获日志）。
    *   <strong>管控/服务端口</strong>：8089（管控平台）、8090（服务中心）、8091（比对服务）。
    *   ⚠️ <strong>警告</strong>：严禁将 8088 误写为默认管控端口，务必以实际配置为准。

2.  <strong>用户与权限</strong>：
    *   创建专用安装用户（如 `kfs_user`）。
    *   确保该用户对安装目录拥有读写权限，且能访问源/目标数据库的同步账号。

3.  <strong>数据库账号准备</strong>：
    *   在源端和目标端数据库分别创建同步专用账号（如 `sync_user`），授予必要的读取权限（用于捕获日志）和写入权限（用于应用日志）。

## 3. 安装部署流程

KFS 采用命令行安装方式，需在每个节点上独立执行。

### 步骤 1：解压与初始化
将安装包解压至目标目录，并在安装用户 `$HOME` 下初始化基础配置。

```bash
# 1. 解压安装包
tar -zxvf KFS_Linux_x86_64.tar.gz -C /opt/kfs/

# 2. 进入安装目录
cd /opt/kfs/install

# 3. 生成基础配置文件 flysync.ini
# 注意：此时先不填写具体数据库连接信息，仅生成结构
./fspm init
```

<strong>预期结果</strong>：目录下生成 `flysync.ini` 配置文件及 `bin`、`lib` 等标准目录结构。

### 步骤 2：配置校验与安装
使用 `fspm` 工具校验配置并执行安装。

```bash
# 1. 校验配置语法
./fspm validate

# 2. 执行安装，更新系统环境变量
./fspm install
```

<strong>验证方法</strong>：
执行 `./fspm status`，若输出包含 `state: ONLINE` 或类似服务就绪信息，则安装成功。若校验失败，请检查 `flysync.ini` 语法错误。

⚠️ <strong>警告</strong>：`fspm validate` 仅校验 `flysync.ini` 格式，<strong>不得</strong>传入安装包路径或目录参数。

## 4. 双轨并行配置（核心步骤）

双向同步的核心在于<strong>互为源与目标</strong>。以节点 A（DB_HOST）和节点 B（DB_HOST）为例，需在两端分别配置 Extractor（抽取）和 Replicator（应用）服务。

### 步骤 1：配置节点 A（A -> B 与 B -> A）

在节点 A 的 `flysync.ini` 中，需定义两个服务段：一个作为<strong>源端</strong>抽取本地数据发给 B，一个作为<strong>目标端</strong>接收 B 发来的数据。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 配置示例（若启用高可用）
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

# 服务段 1：作为源端，将 A 的数据同步到 B
[extractor_a_to_b]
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
# 关键：指定同步范围，避免全表解析
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001

# 服务段 2：作为目标端，接收来自 B 的数据
[replicator_b_to_a]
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

<strong>关键配置解析</strong>：
*   <strong>同步范围过滤</strong>：`property=replicator.filter.replicate.do=flysync.*` 是<strong>避免数据环路和性能损耗的关键</strong>。它指定 KFS 仅解析 `flysync` 库下的表对象，过滤掉其他无关表的 DML，大幅降低 CPU 开销。
*   <strong>ServerId</strong>：确保每个节点的 Extractor 拥有唯一的 `serverId`，这是 KFS 识别数据源并避免环路的基础。

### 步骤 2：配置节点 B

在节点 B 上重复上述过程，但角色互换：
1.  节点 B 的 `extractor` 指向节点 A 的数据库。
2.  节点 B 的 `replicator` 接收来自节点 A 的数据。
3.  确保两端的 `serverId` 不同，且同步范围过滤规则逻辑一致（通常只同步业务表，排除系统表）。

### 步骤 3：高级参数与断点续传配置

为保证同步稳定性，建议在 `flysync.ini` 中配置自动恢复参数。

```ini
# 在 [defaults] 或对应服务段下添加
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>说明</strong>：
*   `repl_auto_recovery_max_attempts=30`：最大重试次数，默认值。
*   `repl_auto_recovery_delay_interval=60s`：重试间隔，示例值为 60 秒。
*   `repl_auto_recovery_reset_interval=300s`：重置间隔，示例值为 300 秒。
*   ⚠️ <strong>注意</strong>：这些参数确保节点故障重启后，KFS 能自动从断点处恢复同步，实现<strong>断点续传</strong>，无需人工干预。

## 5. 验证与测试

配置完成后，需通过以下步骤验证双轨并行链路的有效性。

### 步骤 1：启动服务
在节点 A 和节点 B 分别启动 KFS 服务。

```bash
# 启动 replicator 服务
./replicator start

# 查看服务状态
./fsrepctl services
```

<strong>验证方法</strong>：
执行 `./fsrepctl services`，检查所有服务状态是否为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

### 步骤 2：双向数据写入测试

1.  <strong>A -> B 测试</strong>：在节点 A 的数据库中插入一条测试记录。
    *   <strong>预期结果</strong>：在节点 B 的数据库中，<strong>秒级内</strong>（亚秒级延迟）应能查询到该记录。
2.  <strong>B -> A 测试</strong>：在节点 B 的数据库中插入一条测试记录。
    *   <strong>预期结果</strong>：在节点 A 的数据库中，应能实时查询到该记录。

### 步骤 3：一致性比对

KFS 提供数据一致性比对工具，用于验证双轨并行期间的数据差异。

```bash
# 执行一致性比对任务
./fsrepctl compare -source <源端配置名> -target <目标端配置名>
```

<strong>验证方法</strong>：
比对服务（端口 8091）应返回比对报告。若存在差异，KFS 提供修复手段，可查看具体数据差异并生成修复脚本。<strong>建议定期运行此任务</strong>，确保双活环境下的数据强一致性。

## 6. 常见问题

### Q: 双向同步导致数据环路怎么办？
<strong>A:</strong> KFS 通过 `serverId` 和过滤规则避免环路。确保：
1.  每个节点的 Extractor 拥有唯一的 `serverId`。
2.  使用 `property=replicator.filter.replicate.do` 精确过滤同步表，避免同步系统表或日志表。
3.  若出现环路，检查过滤规则是否过于宽泛，或是否存在未配置 `serverId` 的旧版本配置。

### Q: 如何过滤特定表的同步以减少负载？
<strong>A:</strong> 修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do`。例如，仅同步 `flysync.*` 或指定表名 `flysync.table1, flysync.table2`。未匹配的表 DML 将被忽略，不解析也不传输。

### Q: 同步中断后如何断点续传？
<strong>A:</strong> KFS 支持断点续传。节点故障重启后，Replicator 会自动从最后应用的 `Seqno` 处继续同步增量数据。配置 `repl_auto_recovery_max_attempts` 等参数可加速自动恢复过程。

### Q: DDL 操作在双向同步中是否支持？
<strong>A:</strong> 是的。KFS 支持丰富的数据类型及相关操作，包括 DDL（如 CREATE TABLE, ALTER TABLE）。这允许在同步过程中保持源端和目标端的结构一致，适用于结构变更频繁的场景。

### Q: 如何查看同步延迟和状态？
<strong>A:</strong> 使用 `fsrepctl services` 查看 `state: ONLINE` 状态，并关注 `appliedLastSeqno`（已应用序列号）的增长情况。若 `appliedLatency` 持续升高，说明存在同步延迟，需检查网络或目标端性能。

## 7. 最佳实践

💡 <strong>建议仅在特定业务场景下使用双向同步</strong>：日常生产环境推荐单向同步以降低复杂度。双向同步应主要用于平滑升级过渡期或双活容灾场景。

💡 <strong>利用一致性比对工具定期校验数据</strong>：即使有实时同步，也建议每天或每周运行一次数据一致性比对，及时发现并修复潜在的数据差异，确保业务切换时的数据准确性。

💡 <strong>合理配置过滤规则</strong>：避免使用 `flysync.*` 这种过于宽泛的过滤规则同步非业务表。明确指定需要同步的表对象，可显著降低 KFS 的 CPU 和内存占用，提升同步吞吐量。具体兼容性建议向厂商确认，以确保过滤语法符合当前数据库版本。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
