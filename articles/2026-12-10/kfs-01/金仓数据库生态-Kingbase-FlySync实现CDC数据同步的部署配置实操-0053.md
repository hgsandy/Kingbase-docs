# 金仓数据库生态｜Kingbase FlySync实现CDC数据同步的部署配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2ac3c1b9-6415-4dab-84b1-b38dfe6675bc.webp)

本文档旨在指导已采购 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)（简称KFS）</strong> 的DBA和运维工程师，完成基于CDC（变更数据捕获）技术的异构数据同步部署与配置。KFS基于数据库物理日志解析技术，面向异构数据平台间实现实时、增量数据同步，支持亚秒级延迟和事务级一致性。

<strong>适用环境</strong>：Linux操作系统环境，源端与目标端网络互通，且已安装支持CDC的异构数据库（如多种主流关系型数据库、开源数据库及云数据库等）。
<strong>操作目标</strong>：成功建立源端与目标端的同步链路，实现指定表数据的实时同步，并验证同步状态与延迟。

## 环境准备与前置检查

在正式安装KFS之前，必须确保源端数据库已开启必要的日志模式，这是CDC同步的基础。

1.  <strong>源端日志配置</strong>：
    *   <strong>Oracle</strong>：需开启归档模式（ArchiveLog）及补充日志（Supplemental Logging）。
    *   <strong>MySQL</strong>：需开启Binlog，并设置 `binlog_format=ROW` 及 `binlog_row_image=FULL`。
    *   <strong>KingbaseES</strong>：需开启WAL日志。
2.  <strong>账号权限准备</strong>：
    创建专用的同步账号，赋予读取归档日志/Redo Log及DDL权限。该账号仅用于KFS进程读取日志，遵循最小权限原则。
3.  <strong>网络与端口检查</strong>：
    确认源端、目标端及KFS管控节点间的网络连通性。
    <strong>关键端口</strong>：RMI端口（默认11000）、KUFL端口（默认3112）、管控平台端口（默认8089）、服务中心端口（默认8090）。
    ⚠️ <strong>警告</strong>：请确保防火墙已放行上述端口，特别是RMI和KUFL端口，否则KFS服务间通信及日志解析将失败。

## 安装部署流程

KFS的安装采用命令行工具 `fspm` 进行标准化部署。请确保在安装用户（如 `kfs`）的 `$HOME` 目录下操作。

### 步骤 1：解压安装包

将KFS安装包解压至指定目录。

```bash
# 示例：解压安装包
tar -zxvf kfs_install_package.tar.gz
```

<strong>预期结果</strong>：解压出包含 `bin`, `conf`, `lib` 等子目录的安装结构。

### 步骤 2：编写配置文件

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了KFS的核心行为及同步拓扑。

<strong>关键配置项说明</strong>：
*   `[defaults]`：定义安装路径、RMI端口及HA集群模式。
*   `[mysql_master]` / `[kes_slave]`：定义源端（Master）和目标端（Slave）的连接信息及同步角色。
*   <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 指定同步对象，如 `flysync.*`。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群模式配置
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
# 同步范围：同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 断点续传参数（示例值）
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

<strong>预期结果</strong>：配置文件语法正确，无冲突端口，同步范围正则表达式符合预期。

### 步骤 3：校验与安装

使用 `fspm` 工具校验配置并执行安装。

```bash
# 1. 校验 flysync.ini 配置
fspm validate

# 2. 执行安装
fspm install
```

<strong>验证方法</strong>：执行 `fspm validate` 后应无报错信息；`fspm install` 成功后，会在 `profile-script` 指定的路径（如 `~/.bash_profile`）生成环境变量脚本。

### 步骤 4：启动服务

复制有效的 `license.dat` 到安装目录，并启动同步服务。

```bash
# 1. 复制许可证
cp license.dat /opt/kfs/install/

# 2. 启动 Replicator 服务
replicator start

# 3. 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：`fsrepctl services` 输出中，各服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需查看日志排查。

<strong>验证方法</strong>：执行 `fsrepctl -service <服务名> status`，确认状态为 `ONLINE`。同时可执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务就绪。

## 高可用（HA）与高级配置

对于生产环境，建议启用高可用模式。KFS支持基于仲裁的HA机制，确保单点故障时同步不中断。

### HA 配置要点

1.  <strong>集群成员一致性</strong>：
    在 `flysync.ini` 的 `repl_ha_local_cluster_server_lists`（目标端集群）和 `repl_ha_master_cluster_server_lists`（源端集群）中，必须列出同一集群的全部节点。
    ⚠️ <strong>警告</strong>：源端和目标的集群列表不得混列。例如，目标端HA只配置目标机器，源端HA只配置源机器。

2.  <strong>config.properties 配置</strong>：
    在HA包的 `conf` 目录下，需配置 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键约束</strong>：
*   `nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的HA配置对应。
*   <strong>虚拟节点</strong>：HA至少需要2台物理机器加1个虚拟节点。虚拟节点的端口应设为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步数据。
*   <strong>选主逻辑</strong>：当未达到半数节点在线时，HA不会进行选主切换。

<strong>预期结果</strong>：HA集群中至少有一个节点处于 `ONLINE` 状态，且 `nodeId` 在集群中唯一。

### 同步范围与一致性

*   <strong>同步范围</strong>：通过 `property=replicator.filter.replicate.do` 控制。例如 `flysync.*` 表示同步 `flysync` 模式下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
*   <strong>一致性保障</strong>：KFS以事务为单位保证一致性。配置 `repl_auto_recovery_*` 参数控制断点续传行为。
    *   `repl_auto_recovery_max_attempts=30`：最大重试次数（默认值）。
    *   `repl_auto_recovery_delay_interval=60s`：重试间隔（示例值，实际需根据业务容忍度调整）。
    *   `repl_auto_recovery_reset_interval=300s`：重置间隔（默认值）。

## 验证与监控

部署完成后，必须通过以下步骤验证同步链路的正确性。

### 1. 进程状态验证

```bash
# 检查所有服务状态
fsrepctl services
```

<strong>预期结果</strong>：
*   Extractor（提取器）和 Replicator（应用器）状态均为 `state: ONLINE`。
*   查看日志文件 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确认无 `ERROR` 级别日志。

### 2. 数据同步验证

1.  在源端数据库插入测试数据。
2.  观察目标端数据库。
3.  <strong>预期结果</strong>：目标端应在 <strong>亚秒级</strong> 内出现相同数据。企业版环境下，最小同步延迟可控制在 <strong>50ms</strong> 以内。

### 3. 延迟监控

通过[管控平台](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rac/运维指南/01-监控)（默认端口8089）或命令行工具监控同步延迟。

```bash
# 查看同步应用序列号和延迟
fsrepctl status
```

<strong>预期结果</strong>：
*   `appliedLastSeqno` 持续增长。
*   `appliedLatency` 保持在较低水平（如 <100ms）。
*   若延迟过高，检查源端数据库负载及网络带宽。

## 常见问题排查

### Q1：同步进程启动失败，日志提示端口冲突？
<strong>A</strong>：检查 `flysync.ini` 中的 `rmi-port`（默认11000）和 `kufl-port`（默认3112）是否被其他进程占用。修改为空闲端口后，需重启服务。

### Q2：源端数据已更新，但目标端未同步？
<strong>A</strong>：
1.  检查源端补充日志（Supplemental Logging）是否开启。
2.  检查 `property=replicator.filter.replicate.do` 配置是否匹配目标表名（如 `flysync.*`）。
3.  查看 `replicator-user.log` 是否有解析错误。

### Q3：断点续传后数据不一致？
<strong>A</strong>：KFS支持数据一致性比对。若发现不一致，可使用KFS提供的一致性比对工具进行修复，或重新初始化同步点（需谨慎，可能导致短暂中断）。

### Q4：异构源同步性能瓶颈？
<strong>A</strong>：
1.  检查源端数据库CPU占用率，KFS进程应控制在 <strong>5%以内</strong>。
2.  优化日志解析参数，考虑增加Extractor进程数量。
3.  对于高吞吐场景，建议采用级联拓扑分担压力。

### Q5：管控平台无法连接？
<strong>A</strong>：检查防火墙是否放行管控平台默认端口（8089）及服务中心端口（8090）。确认服务进程是否存活，可通过 `fsrepctl services` 查看。

## 最佳实践

💡 <strong>建议</strong>：
1.  <strong>资源监控</strong>：定期监控同步进程CPU占用率，确保低于 <strong>5%</strong> 基准线，避免影响源端业务。
2.  <strong>版本兼容</strong>：严格遵循官方发布的源端/目标端版本兼容性矩阵。由于缺乏完整的公开矩阵，建议联系技术支持确认特定小版本的兼容性。
3.  <strong>安全配置</strong>：生产环境务必修改默认端口和密码，启用传输加密（若支持）。
4.  <strong>性能调优</strong>：对于极限同步性能场景（单个数据源日增归档量≤5TB），需评估硬件配置。注意，<strong>1C2G环境一天文档给出的吞吐口径</strong> 的描述仅针对增量同步能力，全量搬迁性能对外口径为 <strong>文档给出的全量搬迁口径</strong>。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
