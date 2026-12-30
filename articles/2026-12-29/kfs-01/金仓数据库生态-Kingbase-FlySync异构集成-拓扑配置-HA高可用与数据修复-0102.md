# 金仓数据库生态｜Kingbase FlySync异构集成：拓扑配置、HA高可用与数据修复

本文档旨在为运维工程师提供一份<strong>[电科金仓](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong>的实操指南。我们将重点讲解如何从零开始搭建一条稳定的异构数据同步链路，涵盖安装部署、配置验证及日常运维排查。KFS独立于数据库运行，不承载业务数据存储与查询，专注于解决[异构数据源](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)间的实时同步、数据一致性校验与修复、断点续传及多种同步拓扑需求，是数据库平滑迁移、容灾备份及数据共享的理想工具。

## 1. 操作目标与环境准备

### 1.1 本文目标
本指南的目标是帮助DBA和运维工程师快速掌握KFS的核心部署流程。通过本文，读者将能够独立完成KFS的安装、配置异构同步链路，并利用可视化监控看板验证同步状态。我们将重点演示如何配置特定库/表的同步范围，以优化资源消耗，并介绍如何利用KFS的校验修复功能保障数据一致性。

### 1.2 适用版本与系统要求
KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。例如，源端可支持Oracle、MySQL、SQL Server、KingbaseES等，目标端同样具备广泛的兼容性，包括KingbaseES、Oracle、MySQL、Greenplum、Kafka等。由于KFS版本序列与数据库产品相互独立，具体兼容性建议向厂商确认。

### 1.3 前置检查清单
在开始安装前，请确保满足以下条件：
- <strong>网络连通性</strong>：源端与目标端数据库之间网络互通，且KFS服务器能访问双方数据库端口。
- <strong>权限准备</strong>：源端需具备CDC读取权限（如Oracle的LogMiner权限、MySQL的REPLICATION SLAVE权限）；目标端需具备DML写入权限。
- <strong>资源评估</strong>：根据数据量级规划服务器资源。对于增量同步场景，1C2G环境可支持约文档给出的吞吐口径/天的同步能力；全量搬迁对外口径通常为文档给出的全量搬迁口径，但具体性能需结合实际硬件配置测试。

## 2. 安装部署（以Linux为例）

### 2.1 解压与目录规划
首先，获取KFS安装包并解压至指定目录。建议将安装目录规划在独立磁盘，避免与系统盘混用。

```bash
# 示例：解压安装包至 /opt/kfs/install
tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/install
```

### 2.2 服务组件启动
KFS的服务配置主要依赖 `flysync.ini` 文件。在安装用户 `$HOME` 目录下编写该配置文件，定义源端和目标端的连接信息及HA集群参数。

<strong>⚠️ 警告</strong>：配置文件中涉及数据库密码等敏感信息，请确保文件权限设置为仅安装用户可读写（如 `chmod 600 flysync.ini`）。

配置完成后，使用 `fspm` 工具进行校验和安装：

```bash
# 进入安装目录
cd /opt/kfs/install

# 校验配置文件语法
./fspm validate

# 执行安装，此步骤会更新环境变量
./fspm install
```

安装成功后，需复制 `license.dat` 到安装目录，并启动核心服务：

```bash
# 复制许可证文件
cp /path/to/license.dat /opt/kfs/install/

# 启动复制器服务
./replicator start
```

### 2.3 安装验证
启动服务后，通过命令行工具检查服务状态。

```bash
# 检查服务状态，预期应看到 state: ONLINE
./fsrepctl services
```

<strong>预期结果</strong>：在输出列表中，核心服务（如 `replicator`）的 `state` 字段应显示为 `ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 和 `replicator-user.log` 日志文件排查错误。

## 3. 配置异构同步链路

### 3.1 连接源端与目标端
在 `flysync.ini` 中，需分别定义源端（Master）和目标端（Slave）的连接信息。以Oracle到KingbaseES的异构同步为例：

```ini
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
```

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

### 3.2 定义同步拓扑与对象过滤
默认情况下，KFS会解析所有表对象的DML操作。为减少网络开销和目标端压力，<strong>建议通过参数精确指定同步范围</strong>。

使用 `property=replicator.filter.replicate.do` 参数，例如配置 `flysync.*` 表示仅同步 `flysync` 库下的所有表。

```ini
[mysql_master]
# ... 其他配置 ...
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 3.3 关键参数配置示例
在HA集群部署中，需配置 `config.properties` 文件，仅包含 `dataPath`、`groupId`、`nodeId`、`nodeLists` 四个键。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>💡 建议</strong>：HA集群至少需要2台机器加1个虚拟节点。虚拟节点的端口应设为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步任务，以确保高可用切换的稳定性。

## 4. 验证测试与监控

### 4.1 连通性测试
在启动同步前，确保源端数据库的CDC日志开启，且目标端数据库实例正常运行。

### 4.2 同步链路启动与状态检查
启动同步任务后，使用 `fsrepctl` 命令等待服务进入稳定状态：

```bash
# 等待服务进入 ONLINE 状态，最多等待60秒
./fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：命令执行后，若服务状态变为 `ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平，则表明同步链路已打通。

### 4.3 可视化监控看板使用
KFS提供统一的可视化管控平台，运维人员可通过浏览器访问管控平台地址（默认端口需查阅具体版本文档）。在监控看板上，可以直观查看：
- <strong>拓扑结构</strong>：源端与目标端的连接关系。
- <strong>同步状态</strong>：各节点的 `state`（ONLINE/OFFLINE/ERROR）。
- <strong>速率进度</strong>：实时吞吐量及延迟信息。

## 5. 常见问题与排查

### 5.1 同步延迟高或中断
<strong>Q: 同步过程中发现延迟较高或链路中断，如何排查？</strong>
A: 首先检查 `fsrepsvc.log` 和 `failure_record_file.log`。若因网络波动导致中断，KFS支持<strong>断点续传</strong>，网络恢复后会自动从断点处继续同步，无需重新全量同步。若延迟持续较高，检查源端数据库负载及网络带宽。

### 5.2 异构字段类型映射错误
<strong>Q: 异构同步中遇到字段类型不兼容怎么办？</strong>
A: KFS内置了异构数据类型的映射机制。若遇到特定类型映射失败，请检查源端与目标端的字段定义。建议在测试环境中先进行小规模数据验证，确认映射规则符合预期后再全量开启。

### 5.3 数据一致性校验失败处理
<strong>Q: 同步后发现目标端数据与源端不一致，KFS能自动修复吗？</strong>
A: 是的。KFS支持数据一致性校验与修复。它支持同构、异构数据库的数据一致性校验，提供图形化界面、命令工具、精简模式、MD5模式等多种校验方式。校验发现差异后，支持自动修复差异数据，确保数据最终一致性。

## 6. 最佳实践

### 6.1 性能调优建议
- <strong>同步范围过滤</strong>：生产环境中务必使用 `property=replicator.filter.replicate.do` 过滤无关库表，避免全量同步带来的性能瓶颈。
- <strong>批量提交</strong>：调整源端数据库的批量提交大小，减少网络交互次数，提升同步吞吐量。

### 6.2 容灾与高可用部署建议
KFS支持多种同步拓扑（一对一、一对多、多对一、级联等），非常适合用于<strong>同城/异地容灾</strong>和<strong>数据库平滑迁移</strong>。
- <strong>HA部署</strong>：建议采用至少2节点+1仲裁节点的HA架构，确保单点故障时同步服务不中断。
- <strong>DDL同步</strong>：KFS支持DDL操作同步，在进行数据库结构变更时，需确保源端和目标端的DDL语句兼容，或在管控平台中确认DDL同步状态。
- <strong>定期校验</strong>：建议定期执行数据一致性校验，利用KFS的自动修复功能，及时发现并纠正潜在的数据偏差，保障业务数据的准确性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
