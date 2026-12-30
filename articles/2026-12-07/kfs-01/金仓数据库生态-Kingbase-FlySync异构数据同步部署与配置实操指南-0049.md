# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5aa1127c-01a6-46f0-9b1b-25634b616502.webp)

本文档旨在为DBA和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>从安装到跑通同步链路的实操指南。KFS 是一款面向异构数据平台间实现实时、增量数据同步的软件，核心能力涵盖变更数据捕获（CDC）、实时同步、数据迁移及集成。通过本指南，您将掌握环境兼容性检查、安装部署、关键配置、链路验证及故障排查的具体步骤，确保在异构数据库（如 Oracle/MySQL 到 KingbaseES）之间建立高可靠的数据同步链路。

## 1. 操作目标

本指南适用于以下典型场景：<strong>异构数据实时同步</strong>、<strong>存量数据迁移</strong>以及<strong>容灾环境搭建</strong>。目标读者为负责 KFS 部署与日常运维的 DBA 及系统工程师。

KFS 基于增量日志解析技术，支持丰富的软硬件平台和数据源，同步拓扑可任意组合延伸。其核心特性包括异构数据同步、实时同步（亚秒级延迟）、高可靠性（事务级一致性、断点续传、故障自动恢复）、数据校验（自动校验、差异查看、修复手段）及可视化监控看板。

## 2. 环境准备

在开始安装前，必须确认源端和目标端的兼容性，并检查前置条件。

### 2.1 数据源兼容性检查

KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为数据源。以下是企业版明确支持的版本范围：

*   <strong>源端支持</strong>：
    *   Oracle：10g, 11g, 12c, 19c
    *   MySQL：5.5.48, 5.7, 8.0
    *   MariaDB：5.x, 10
    *   SQL Server：2008, 2012, 2014, 2016, 2017, 2019, 2022
*   <strong>目标端支持</strong>：
    *   KingbaseES：V7, V8R2, V8R3, V8R6, V9R1
    *   支持 KingbaseES 的各种兼容模式（Oracle、MySQL、SQL 兼容模式等）。

<strong>⚠️ 警告</strong>：请确保源端数据库已开启必要的日志模式（如 Oracle 的 Archive Log，MySQL 的 Binlog），以便 KFS 进行日志解析。

### 2.2 前置检查清单

1.  <strong>网络连通性</strong>：确保 KFS 安装节点与源/目标数据库节点之间的网络互通，特别是 RMI/JMX 端口（默认 11000/11001）和 KUFL 端口（默认 3112）的防火墙策略。
2.  <strong>用户权限</strong>：同步用户需具备读取数据库日志及写入目标库的权限。
3.  <strong>系统资源</strong>：根据同步数据量规划 CPU 和内存。一般建议至少 2C4G 起步，具体性能指标需结合现场测试确认。

## 3. 安装部署

KFS 采用模块化架构，安装过程相对标准化。

### 3.1 安装包获取与环境解压

1.  从官方渠道获取 KFS 安装包。
2.  在 Linux/Unix 环境下解压安装包至指定目录。

```bash
# 示例：解压安装包
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
```

### 3.2 初始化安装与目录结构

1.  进入解压后的安装目录。
2.  执行初始化安装命令。此步骤会创建必要的目录结构和基础配置文件。

```bash
# 执行安装
./install.sh
```

<strong>预期结果</strong>：安装成功，目录结构生成，包括 `bin`（执行脚本）、`conf`（配置文件）、`lib`（依赖库）等。

### 3.3 服务启动与状态检查

安装完成后，启动 KFS 核心服务并检查状态。

```bash
# 启动服务
./start.sh

# 检查服务状态
./status.sh
```

<strong>预期结果</strong>：所有核心组件（管控平台、服务中心、同步引擎等）状态显示为 `RUNNING` 或 `ONLINE`。

<strong>验证方法</strong>：访问管控平台 Web 界面（默认端口通常为 8089，具体以实际配置为准），若能正常登录并看到集群节点信息，则安装成功。

## 4. 配置步骤

配置是 KFS 部署的核心，主要涉及 `flysync.ini` 和 `config.properties` 等关键文件。

### 4.1 基础配置

在 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了安装路径、RMI 端口、HA 集群模式及源/目标端连接信息。

<strong>关键配置项说明</strong>：
*   `install-directory`：安装目录。
*   `rmi-port`：RMI 通信端口，默认 11000。
*   `repl_ha_cluster_mode`：是否启用 HA 集群模式，设为 `true`。
*   `replication-host/port/user/password`：源端或目标端的连接信息。

### 4.2 源端（Source）配置

配置源端数据捕获参数。KFS 通过解析数据库日志（如 Oracle Redo Log, MySQL Binlog）转换为内部协议（KUFL）进行传输。

```ini
[source_db]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<password>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
```

<strong>预期结果</strong>：KFS 能够连接到源数据库，并开始捕获变更日志。

### 4.3 目标端（Target）配置

配置目标端数据加载参数。KFS 支持异构数据同步，即使源端和目标端数据库类型不同（如 MySQL 到 KingbaseES），也可通过映射规则进行同步。

```ini
[target_db]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<password>
datasource-type=kingbase
```

<strong>预期结果</strong>：KFS 能够连接到目标数据库，并准备接收数据。

### 4.4 同步链路创建

在管控平台或命令行中创建同步链路（Replication）。选择同步拓扑结构（一对一、一对多、级联等）。

<strong>验证方法</strong>：执行 `fsrepctl services`，应看到同步链路状态为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长。

## 5. 验证测试

部署完成后，需进行全面的验证测试，确保数据同步的实时性和一致性。

### 5.1 组件健康度检查

检查所有 KFS 组件的状态。

```bash
fsrepctl services
```

<strong>预期结果</strong>：所有服务状态为 `ONLINE`，无 `ERROR` 或 `OFFLINE` 状态。

### 5.2 全量数据迁移验证

使用 KFS 自带的表结构迁移工具进行存量数据迁移。该工具支持异构数据库之间、表结构不一致时的表或列名称映射、列过滤等转换。

<strong>⚠️ 警告</strong>：KFS 表结构迁移工具<strong>仅支持表结构迁移</strong>，不支持 PLSQL 对象（如存储过程、触发器）及外键信息。如需迁移这些对象，需另行处理。

<strong>验证方法</strong>：在目标端查询迁移后的表数据量，与源端比对，确保数量一致。

### 5.3 增量同步实时性验证

在源端插入测试数据，观察目标端数据到达的延迟。

<strong>预期结果</strong>：目标端应在亚秒级内看到新增数据，体现 KFS 的实时同步能力。

### 5.4 数据一致性校验与修复测试

KFS 支持数据一致性比对和修复。可手动触发一致性检查任务，查看是否存在数据差异。

<strong>验证方法</strong>：在管控平台查看一致性比对报告，确认无差异或差异已自动修复。

## 6. 常见问题

### Q：同步链路中断如何恢复？
A：KFS 支持高可靠特性，包括事务级一致性、<strong>断点续传</strong>和故障自动恢复。网络中断后，重新连接时 KFS 会从断点继续同步，无需全量重传，确保数据不丢失。

### Q：异构表结构不一致如何处理？
A：KFS 自带表结构迁移工具，支持异构数据库之间、表结构不一致时的表/列名称映射和列过滤转换。在配置同步链路时，可通过映射规则定义源表列与目标表列的对应关系。

### Q：DDL 同步失败原因排查？
A：KFS 支持 DDL 操作。若 DDL 同步失败，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`，确认是否因目标端权限不足、对象已存在或语法不兼容导致。

### Q：性能瓶颈如何优化？
A：性能优化需结合具体版本和测试条件。一般建议增加并行度、优化网络带宽、调整 `repl_auto_recovery` 相关参数（如 `repl_auto_recovery_max_attempts`）。具体参数调整建议参考官方文档或联系厂商确认。

### Q：可视化监控看板无数据显示？
A：请检查管控平台服务是否正常运行，以及同步链路是否处于 `ONLINE` 状态。确认源端日志捕获是否正常，目标端数据加载是否通畅。

## 7. 最佳实践

### 7.1 高可用拓扑规划建议

KFS 企业版支持多种容灾场景，包括单向主备、双活、多活、同构/异构实时容灾。建议根据业务重要性选择拓扑结构。对于核心业务，推荐采用<strong>双活或多活</strong>拓扑，以实现高可用和数据冗余。

<strong>💡 建议</strong>：在规划 HA 拓扑时，确保至少 2 台机器加 1 个可 ping 通的虚拟节点。虚拟节点只参与仲裁，不承载同步，以确保在节点故障时能正确选主。

### 7.2 数据一致性保障策略

KFS 提供数据一致性比对和修复功能。建议定期执行一致性校验任务，特别是在数据量较大或网络不稳定的环境下。

<strong>💡 建议</strong>：开启自动校验功能，并配置差异告警。一旦发现数据不一致，利用 KFS 的修复手段进行自动或手动修复，确保源端和目标端数据最终一致。

### 7.3 运维监控与告警配置建议

利用 KFS 统一的可视化管控平台，配置关键指标的监控和告警。

<strong>💡 建议</strong>：重点监控同步延迟（appliedLatency）、吞吐量（TPS）和错误率。设置阈值告警，如延迟超过 5 秒或错误率超过 1%，以便运维人员及时介入处理，保障数据同步链路的稳定运行。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
