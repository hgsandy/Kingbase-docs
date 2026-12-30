# 金仓数据库生态｜Kingbase FlySync部署实操：基于KUFL的增量数据同步

本文旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的部署与配置，重点实现基于 KUFL（Kingbase Unified Format Log）或 xlogical 机制的实时增量数据同步。通过解析源端数据库的物理日志或逻辑日志，KFS 能够在存量数据搬迁完成后，持续识别并传输增量变化数据，实现端到端的实时同步。

**KFS 企业版支持最小数据同步延迟为 50ms，单个数据源日增归档量极限同步性能为 ≤5TB。** 本文档将详细阐述如何配置同步链路、指定同步范围，并通过验证方法确保同步链路的稳定性与性能达标。

## 操作目标与适用环境

本次操作的核心目标是建立一条稳定、低延迟的增量数据同步链路。适用环境包括运行在 Linux 操作系统上的源端与目标端数据库实例，以及独立部署的 KFS 软件环境。

**KFS 是数据同步工具，与 KingbaseES（KES）数据库是不同产品，禁止混淆。** KFS 不承载业务数据存储与查询，而是作为互补工具，通过解析源端日志实现数据的高效流转。

在开始部署前，请确保源端数据库已开启归档模式，并具备日志解析权限。同时，确认源端日志格式支持 KUFL 或 xlogical 解析机制，这是实现增量同步的前提条件。

## 安装部署流程

KFS 的安装遵循标准命令行形态，需严格按照顺序执行，以确保组件间依赖关系的正确建立。

### 步骤 1：解压与初始化

将 KFS 安装包解压至指定目录，并在安装用户 $HOME 下初始化配置文件 `flysync.ini`。

```bash
# 解压安装包
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install
```

**预期结果**：生成 `bin`, `conf`, `lib` 等标准目录结构，包含可执行文件 `fspm` 和 `fsrepctl`。

**验证方法**：执行 `ls -l bin/` 检查关键可执行文件是否存在。

### 步骤 2：配置校验与安装

使用 `fspm` 工具校验配置文件，并执行安装命令更新环境。

```bash
# 校验 flysync.ini 配置语法
fspm validate

# 执行安装，更新 profile 脚本
fspm install
```

⚠️ **警告**：`fspm validate` 仅校验 `flysync.ini` 语法，不带安装包或目录参数。若校验失败，请检查配置文件格式。

**预期结果**：校验通过无报错；安装完成后，环境变量及 profile 脚本已更新。

### 步骤 3：License 部署与服务启动

复制有效的 `license.dat` 文件至安装目录，并启动复制服务。

```bash
# 复制 License
cp license.dat /opt/kfs/install/

# 启动复制服务
replicator start

# 检查服务状态
fsrepctl services
```

**预期结果**：服务状态显示为 `state: ONLINE`。

**验证方法**：查看日志文件 `fsrepsvc.log`，确认无启动错误信息；执行 `fsrepctl -service <服务名> status` 确认状态。

## 配置增量同步链路

配置的核心在于定义源端抽取（Extract）与目标端投递（Replicator）的逻辑，并通过参数控制同步范围。

### 步骤 1：配置 Extract 进程

在 `flysync.ini` 中配置源端数据库连接及日志解析方式。KFS 支持基于 KUFL 文件的物理日志解析，也支持 Kingbase xlogical 形式的逻辑日志解析。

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
# 指定同步范围，此处示例为 flysync 库下所有表
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
```

**关键配置说明**：
- `property=replicator.filter.replicate.do`：用于指定同步表对象。默认解析所有表，通过此参数可精确控制同步范围（如 `flysync.*`）。
- `kufl-port`：KUFL 通信端口，默认为 3112。

### 步骤 2：配置 Replicator 进程

配置目标端数据库连接，指定 KUFL 文件读取路径及解析方式。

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

⚠️ **警告**：严禁在生产环境随意删除 KUFL 文件。KUFL 是增量数据的载体，删除可能导致同步断点丢失，需重新进行存量数据搬迁。

**预期结果**：配置文件语法检查通过，源端与目标端连接信息正确映射。

### 步骤 3：HA 集群配置（可选）

若需高可用部署，需在 `config.properties` 中配置集群信息，并在 `flysync.ini` 中启用 HA 模式。

```properties
# config.properties (HA 包 conf 目录)
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**关键约束**：
- `nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中。
- `flysync.ini` 中的 HA 键为 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`，分别对应目标端集群与源端集群，**两边不得互换**。
- HA 至少需 2 台机器加 1 个虚拟节点（端口写 -1，如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

## 验证测试与性能监控

部署完成后，需通过实际数据流转验证同步链路的正确性与性能指标。

### 步骤 1：启动进程并监控状态

依次启动 Extract 和 Replicator 进程，确保服务状态正常。

```bash
# 启动服务
replicator start

# 等待状态变为 ONLINE
fsrepctl wait -state ONLINE -limit 60
```

**预期结果**：服务状态显示为 `state: ONLINE`，日志中无报错。

**验证方法**：执行 `fsrepctl services`，观察 `state` 字段。同步状态仅使用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 监控。

### 步骤 2：执行增量数据同步验证

在源端执行 DML 操作（如插入测试数据），观察目标端数据同步情况。

**预期结果**：目标端应在 **50ms** 内（企业版最小延迟指标）出现相同数据。

**验证方法**：
1. 在源端插入测试记录，记录时间戳 `T1`。
2. 在目标端查询该记录，记录时间戳 `T2`。
3. 计算 `T2 - T1`，验证是否接近 50ms 阈值。

### 步骤 3：KUFL 文件流转验证

检查源端生成的 KUFL 文件是否被正确传输至目标端并解析。

**验证方法**：
1. 查看源端 `fsrepsvc.log`，确认 KUFL 文件生成与发送记录。
2. 查看目标端 `replicator-user.log`，确认文件接收与解析记录。
3. 检查 `appliedLastSeqno` 是否持续增长，证明增量数据被持续加载。

## 常见问题解答

### Q：同步延迟超过 50ms 阈值怎么办？
A：检查网络带宽、源端日志生成速度、目标端写入压力。若源端日志生成过快，可适当调整缓冲区大小；若目标端写入压力大，需优化目标端数据库性能。

### Q：如何只同步特定表的增量数据？
A：使用 `property=replicator.filter.replicate.do` 参数指定表名模式。例如 `flysync.*` 表示同步 `flysync` 库下的所有表，支持通配符过滤。

### Q：KUFL 文件损坏或丢失如何处理？
A：KUFL 文件是增量同步的断点依据。若文件损坏或丢失，需重新进行存量数据搬迁，并从新的 KUFL 断点开始增量同步。严禁手动删除正在使用的 KUFL 文件。

### Q：支持非 Kingbase 数据库的增量同步吗？
A：KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列的增量同步。对于 MySQL、Oracle 等数据库，KFS 通过解析其各自的物理日志（如 binlog、redo）实现增量同步。

### Q：日增数据量超过 5TB 时性能如何？
A：KFS 企业版标称极限同步性能为单个数据源日增归档量 ≤5TB。若超过此阈值，需评估硬件配置（CPU、内存、磁盘 IOPS）及网络带宽，并考虑分片策略。

## 最佳实践建议

💡 **建议**：针对高吞吐场景（如日增 TB 级数据），合理调整 Extract 和 Replicator 的线程数及缓冲区大小，以充分利用硬件资源。

💡 **建议**：建立对 KUFL 文件生成速度及同步延迟的实时监控。重点关注 `appliedLatency` 指标，确保延迟稳定在预期范围内。

💡 **建议**：理解 KUFL 的断点机制，避免因手动删除文件导致的全量重传风险。在生产环境中，建议对 KUFL 文件目录设置严格的权限控制，并定期备份关键元数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
