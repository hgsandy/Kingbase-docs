# 金仓数据库生态｜Kingbase FlySync级联同步链路搭建与参数配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8b77e5c0-adb5-4efb-a1c6-8a4ed742a4c6.webp)

本文旨在指导DBA和运维工程师在复杂网络环境下，利用电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)搭建级联同步链路。通过配置多个一对一数据链路，实现源端数据经中间端转发至目标端的流转。本指南涵盖环境准备、安装部署、核心参数配置及链路验证，确保数据在异构环境下的实时性与一致性。

## 1. 操作目标

本方案适用于需要跨网段、跨物理隔离网络或经过单向通信光闸的数据同步场景。KFS支持多种同步拓扑结构，明确包含“级联同步”。在级联场景中，数据从源端发送至中间端数据库，再由中间端数据库发送到目标端数据库。这种拓扑允许无限拓展，支持1对1、1对多、多对1等任意组合。

**核心目标**：通过配置中间节点，实现数据的分段传输与过滤控制，确保端到端的事务级完整性和一致性保护。

## 2. 环境准备

在部署前，需确保源端、中间端和目标端服务器满足基础环境要求。KFS通过解析数据库物理日志实现数据同步，因此需确保各节点网络互通（或符合光闸单向通信规则），并准备好相应的数据库账号权限。

### 2.1 系统与环境要求

*   **操作系统**：主流Linux发行版（如CentOS、Ubuntu等）。
*   **网络环境**：确保节点间RMI端口（默认11000）及KUFL端口（默认3112）通信正常。若涉及跨网段或光闸，需提前规划端口白名单。
*   **数据库权限**：
    *   源端：需具备读取物理日志（如Redo/Archive Log）的权限。
    *   目标端：需具备DML/DDL执行权限，以及创建同步所需Schema的权限。

### 2.2 前置检查清单

1.  确认源端、中间端、目标端IP地址及端口。
2.  确认各节点数据库类型（如多种主流关系型数据库、开源数据库等）及版本。
3.  准备同步账号密码，建议创建专用同步用户以最小化权限原则。

## 3. 安装部署

KFS的安装链路遵循标准命令行形态。需在源端、中间端、目标端分别解压安装包并配置`flysync.ini`。

### 3.1 源端KFS部署

1.  解压安装包至指定目录。
2.  在安装用户 `$HOME` 下编写 `flysync.ini`，定义源端角色。
3.  执行校验与安装：
    ```bash
    fspm validate
    fspm install
    ```
4.  复制 `license.dat` 到安装目录。
5.  启动服务：
    ```bash
    replicator start
    ```

### 3.2 中间端KFS部署

中间端需部署两个KFS实例或配置双角色：
1.  **作为目标端接收**：配置`role=slave`，指向源端IP。
2.  **作为源端发送**：配置`role=master`，指向最终目标端IP。
*注意：中间端需同时具备解析源端日志和向目标端写入的能力。*

### 3.3 目标端KFS部署

1.  解压安装包。
2.  编写 `flysync.ini`，定义`role=slave`，指向中间端的KFS服务地址。
3.  执行 `fspm validate` 和 `fspm install`。
4.  启动服务并验证状态。

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。

## 4. 配置步骤

配置的核心在于 `flysync.ini` 文件。该文件定义了角色、连接参数、HA集群信息及同步过滤规则。

### 4.1 关键配置文件 `flysync.ini` 详解

以下配置片段展示了源端（Master）和目标端（Slave）的关键参数结构。

**源端配置示例（MySQL源）：**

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
```

**目标端配置示例（KingbaseES目标）：**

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

**关键点说明**：
*   `role`：决定节点是源（master）还是目标（slave）。
*   `replication-host/port/user/password`：指定最终数据写入的数据库地址。
*   `master`：指定上游KFS服务的IP地址。
*   `kufl-port`：KFS服务间通信端口，默认3112。

### 4.2 级联链路参数配置实操

在级联场景中，**中间节点**需同时配置接收和发送链路。

1.  **配置接收链路**：在中间端配置一个`role=slave`的服务段，`master`指向源端KFS IP，`replication-host`指向中间端本地数据库。
2.  **配置发送链路**：在中间端配置一个`role=master`的服务段，`master`指向中间端本地数据库（或自身IP），`replication-host`指向最终目标端KFS IP。
3.  **HA集群配置**：若启用HA，需在`[defaults]`中配置 `repl_ha_local_cluster_server_lists`（目标集群成员）和 `repl_ha_master_cluster_server_lists`（源集群成员）。**注意**：目标端local列表放目标集群成员，master列表放源集群成员，两者不得混列。

### 4.3 高级过滤与性能参数配置

为优化性能和控制同步范围，可配置以下参数：

*   **同步范围控制**：使用 `property=replicator.filter.replicate.do` 指定同步的表对象。例如 `flysync.*` 表示同步flysync库下的所有表。
*   **并行化类型**：`svc-parallelization-type` 可调整并行处理策略。
*   **批量大小**：`property=replicator.applier.dbms.maxRowBatchSize` 控制应用端的批量插入大小，适当增大可提升写入性能。
*   **自动恢复**：`repl_auto_recovery_max_attempts`（默认30）、`repl_auto_recovery_delay_interval`（默认60s）、`repl_auto_recovery_reset_interval`（默认300s）控制链路中断后的自动重试行为。

**💡 建议**：在生产环境中，建议先使用较小的 `maxRowBatchSize` 进行测试，逐步调整至最佳性能，避免对目标数据库造成瞬时压力。

## 5. 验证测试

配置完成后，需进行多维度验证，确保链路健康且数据一致。

### 5.1 基础连通性验证

1.  检查服务状态：
    ```bash
    fsrepctl services
    ```
    预期结果：所有服务 `state` 均为 `ONLINE`。

2.  检查日志文件：
    查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确保无报错信息。

### 5.2 数据同步链路验证

1.  在源端插入测试数据。
2.  观察中间端和目标端数据库是否实时出现该数据。
3.  检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在合理范围。

### 5.3 一致性比对验证

KFS支持数据一致性比对和修复功能。

1.  使用KFS提供的比对工具或脚本，对源端和目标端的关键表进行抽样比对。
2.  若发现不一致，使用修复功能进行同步。
3.  **验证方法**：确认比对工具输出显示“一致”或修复后再次比对通过。

## 6. 常见问题

### Q: 链路中断后，KFS是否支持断点续传？
A: 是的。KFS支持高容错能力和断点续传。当链路恢复后，服务会自动从断点处继续同步，无需全量搬迁。可通过 `repl_auto_recovery_max_attempts` 等参数调整重试策略。

### Q: 如何控制中间节点的数据是否继续同步到最终目标端？
A: 在企业版中，支持在级联场景下控制中间节点的数据是否同步。可通过配置 `property=replicator.filter.replicate.do` 在中间端的发送链路中设置过滤规则，仅同步需要的表或库，实现数据过滤。

### Q: 源端Oracle数据库在KFS级联中采用何种解析方式？
A: 在KFS数据级联场景部署示例中，源端Oracle采用redo方式解析。需确保Oracle数据库开启归档日志，并配置相应的解析参数。

### Q: 如何验证级联同步后的数据一致性？
A: KFS支持数据一致性比对和修复。可通过内置比对工具对源端和目标端数据进行比对，发现不一致时可执行修复操作。

## 7. 最佳实践

### 7.1 拓扑规划建议

*   **HA集群设计**：HA至少需要2台机器加1个虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
*   **节点在线状态**：未达到半数节点在线时，HA不会选主。在切换步骤前，务必核对节点数量与在线状态。
*   **网络隔离**：若经过光闸或防火墙，需确保端口白名单包含 `11000/11001`（RMI/JMX）、`3112`（KUFL）以及管控平台默认端口 `8089`、服务中心 `8090`、比对服务 `8091`。

### 7.2 性能调优建议

*   **并行处理**：根据服务器CPU核心数调整 `svc-parallelization-type` 和相关并行参数。
*   **批量写入**：适当增大 `property=replicator.applier.dbms.maxRowBatchSize` 以减少网络交互次数，提升吞吐量。
*   **资源隔离**：建议将KFS服务部署在独立服务器上，避免与业务数据库争抢资源，确保同步链路的稳定性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
