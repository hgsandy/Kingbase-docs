# 金仓数据库生态｜Kingbase FlySync双机热备高可用自动切换配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d57c0a2f-794c-4d9b-b728-eca6d374c68a.webp)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的高可用（HA）架构部署与配置。通过本指南，您将掌握如何实现KFS的双机热备自动切换，确保在数据库主备切换或KFS节点故障场景下，同步链路能够自动恢复并支持断点续传，从而保障业务连续性。

## 1. 操作目标与环境准备

### 1.1 适用场景与目标

本配置适用于对数据同步连续性要求极高的生产环境。**核心目标是利用KFS企业版原生支持的双机热备高可用架构，实现故障场景下的自动切换与断点续传。** 当源端或目标端的数据库发生主备倒换，或者KFS同步节点发生宕机时，系统应能自动将同步任务迁移至健康节点，并从断点处继续同步，无需人工介入重置任务。

### 1.2 系统要求与前置检查

在开始部署前，请确保满足以下基础条件：
*   **节点规划**：HA集群至少需要 **2台** 物理或虚拟服务器，以及 **1个** 不参与选主但参与仲裁的虚拟节点（VIP）。
*   **网络连通性**：所有KFS节点之间、KFS节点与源/目标数据库之间必须保持低延迟、高稳定的网络连通。
*   **端口白名单**：确保防火墙开放以下关键端口，否则HA心跳与数据同步将失败：
    *   **11000/11001**：RMI/JMX管理端口
    *   **3112/3113**：KUFL（Kingbase Unified Fault Link）端口
    *   **8089/8090/8091**：管控平台、服务中心及比对服务端口

⚠️ **警告**：请严格核对端口配置，错误的端口映射会导致HA集群无法形成，进而导致自动切换功能失效。

## 2. KFS双机热备安装部署

### 2.1 节点规划与软件安装

KFS的HA部署依赖于标准化的命令行安装流程。请在所有参与HA的节点上执行以下操作。

1.  **解压安装包**：将KFS安装包解压至指定目录。
2.  **编写配置文件**：在安装用户 `$HOME` 目录下创建 `flysync.ini`。此文件是HA配置的核心，必须包含 `[defaults]` 及各个同步任务段落的HA参数。
3.  **校验配置**：执行 `fspm validate` 命令（整行不带参数）校验 `flysync.ini` 语法。
4.  **执行安装**：执行 `fspm install` 完成软件部署。
5.  **部署License**：将 `license.dat` 复制到安装目录的 `license` 文件夹中。
6.  **启动服务**：执行 `replicator start` 启动同步服务。

```bash
# 示例：校验配置
fspm validate

# 示例：安装服务
fspm install

# 示例：启动服务
replicator start
```

**预期结果**：`fspm validate` 无报错输出；`replicator start` 返回成功状态。

### 2.2 验证安装状态

安装完成后，需确认服务状态。

```bash
# 检查服务状态
fsrepctl services
```

**预期结果**：输出中应显示服务状态为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志排查启动失败原因。

## 3. 高可用配置步骤

### 3.1 HA模式关键参数配置

HA配置分为两部分：`flysync.ini` 中的逻辑HA配置和 `config.properties` 中的物理HA配置。两者必须严格对应，不得混淆源端与目标端的集群列表。

#### 3.1.1 flysync.ini 配置

在 `flysync.ini` 的 `[defaults]` 段及具体任务段中，必须配置以下HA相关键值。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 启用HA模式
repl_ha_cluster_mode=true
# 目标端本地集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端主集群配置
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
# 断点续传与自动恢复参数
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

**关键点说明**：
*   `repl_ha_local_cluster_*`：配置目标端集群成员。
*   `repl_ha_master_cluster_*`：配置源端集群成员。
*   **注意**：`members` 列表中的节点必须与HA集群成员完全一致。
*   恢复参数 `repl_auto_recovery_max_attempts=30` 等为默认值，`repl_auto_recovery_delay_interval=60s` 为示例值，可根据实际网络抖动情况调整。

### 3.2 源端与目标端HA链路配置

在HA包的 `conf` 目录下，创建或修改 `config.properties`。此文件仅包含四个关键键，用于定义HA集群的物理拓扑。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**配置约束**：
1.  **节点集合一致性**：`nodeLists` 必须列出同一集群的全部节点，且与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 成员集合完全一致。
2.  **虚拟节点配置**：若存在不参与选主的虚拟节点，其 `nodeId` 端口应写为 `-1`（例如 `DB_HOST:-1::0`），仅参与仲裁。
3.  **源/目标隔离**：目标端的 `local` 列表仅放目标集群成员，源端的 `master` 列表仅放源集群成员，**严禁混列**。

⚠️ **警告**：`nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中，不要将其与 `flysync.ini` 中的HA键混淆。源端和目标端的机器IP不得出现在同一个 `local` 列表中。

## 4. 验证测试：自动切换与断点续传

### 4.1 正常同步状态验证

在配置完成后，首先验证同步链路是否正常建立。

```bash
# 等待服务进入ONLINE状态
fsrepctl wait -state ONLINE -limit 60
```

**预期结果**：命令执行后，应看到服务状态变为 `state: ONLINE`。同时检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在合理范围内。

### 4.2 故障模拟与自动恢复验证

**步骤1：模拟主节点故障**
在源端或目标端主动停止KFS服务或重启服务器，模拟节点宕机。

**步骤2：观察自动切换**
观察剩余健康节点的日志（`fsrepsvc.log` 或 `failure_record_file.log`）。

**预期结果**：
*   未达到半数节点在线时，HA不会进行选主切换。
*   当剩余节点满足半数以上且在线时，**备用节点应自动接管同步任务**。
*   日志中应出现主节点切换的记录，且同步任务状态重新变为 `state: ONLINE`。

**步骤3：验证断点续传**
检查同步进度。

**预期结果**：
*   备用节点接管后，**同步应从故障发生前的最后确认提交点（断点）继续**，而非从头开始全量同步。
*   `appliedLastSeqno` 应在接管后迅速追平，证明断点续传机制生效。

💡 **建议**：在生产环境进行故障切换测试前，务必先在测试环境验证断点续传功能，确保数据一致性保障机制符合业务预期。

## 5. 常见问题 (FAQ)

### Q：KFS双机热备切换时，数据会丢失吗？
A：不会。KFS企业版支持断点续传机制。当主节点故障切换至备用节点时，备用节点会从最后已确认提交的事务点继续同步，确保数据一致性。

### Q：自动切换需要安装Keepalived等第三方软件吗？
A：KFS自身支持HA逻辑层面的高可用。具体是否依赖Keepalived等第三方软件进行VIP漂移或节点健康检查，取决于具体的部署架构设计。若仅配置KFS内部HA，需参考官方文档中关于独立HA模式的描述；若需操作系统级高可用，则需配合第三方集群软件。

### Q：数据库发生主备切换（如某主流数据库主备倒换），KFS能自动适应吗？
A：可以。KFS支持在数据库主备集群切换场景下，通过重新配置连接串或依赖HA代理，实现同步链路的自动重连和断点续传，无需手动重置同步任务。

### Q：如何确认KFS的HA状态是正常的？
A：通过查看KFS的日志文件（如 `fsrepsvc.log`、`failure_record_file.log`），寻找HA状态标识，或使用 `fsrepctl services` 检查当前活跃节点状态是否为 `ONLINE`。

### Q：切换耗时多久？对业务有影响吗？
A：自动切换耗时取决于心跳超时设置及网络状况，通常秒级完成。切换瞬间同步链路会短暂中断，但得益于断点续传，业务感知到的影响极小，仅需关注短暂的同步延迟恢复。

## 6. 最佳实践

### 6.1 监控与告警建议

*   **日志监控**：定期监控 `fsrepsvc.log` 和 `failure_record_file.log`，设置告警阈值，一旦检测到 `state: ERROR` 或频繁的切换日志，立即介入。
*   **延迟监控**：重点关注 `appliedLatency` 指标。在HA切换后，延迟可能会短暂升高，若长时间无法恢复，需检查网络带宽或磁盘IO。

### 6.2 维护注意事项

*   **节点数量核对**：在进行HA维护时，务必确保集群中在线节点数始终超过半数，否则HA将无法选主，导致同步停滞。
*   **配置一致性检查**：每次修改 `flysync.ini` 或 `config.properties` 后，必须执行 `fspm validate` 并重启服务，确保配置语法正确且集群成员列表一致。
*   **版本兼容性**：KFS版本序列与数据库产品相互独立，请确保HA各节点安装的KFS版本一致，避免因版本差异导致的协议不兼容问题。具体版本兼容性建议向厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
