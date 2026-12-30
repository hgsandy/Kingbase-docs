# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南｜1. 操作目标与环境准备

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/90c9a529-5099-4d8f-a7cb-7b12e1d83403.webp)

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份标准化的部署与配置指南。KFS是一款基于物理日志解析技术的[异构数据同步工具](https://www.kingbase.com.cn/product/details_552_584.html)，支持丰富的异构数据源、多种同步拓扑结构及数据一致性保障。通过本指南，读者将掌握从环境准备、组件安装、链路配置到验证测试的全流程操作，确保在Linux环境下实现稳定、实时的数据同步。

## 1. 操作目标与环境准备

### 1.1 本文目标
本次操作的核心目标是完成KFS基础组件（服务中心、管控平台）的安装部署，并配置一条从源数据库到目标数据库的实时同步链路。操作完成后，应能实现亚秒级延迟的数据流转，并具备断点续传能力以应对网络或节点故障。

### 1.2 适用版本与操作系统要求
KFS版本序列与数据库产品相互独立，具体版本号请以实际采购的安装包为准。KFS支持多种主流操作系统，包括但不限于中标麒麟、银河麒麟及其他Linux发行版。在硬件架构方面，KFS兼容X86、龙芯、飞腾、鲲鹏等多种处理器体系，确保在不同基础设施下均可稳定运行。

### 1.3 前置检查清单
在开始安装前，请确保满足以下资源要求：
- **网络连通性**：源数据库、目标数据库与KFS服务器之间网络互通，特别是端口白名单需开放。关键端口包括：RMI/JMX端口（11000/11001）、KUFL端口（3112）、管控平台端口（8089）、服务中心端口（8090）及比对服务端口（8091）。
- **系统资源**：KFS同步进程对源系统的CPU占用率应控制在5%以内。请确保源数据库所在服务器有足够的剩余资源。
- **依赖项**：若采用分离部署模式，需提前在KFS服务器安装对应数据库的客户端驱动或JDBC/ODBC连接库。

## 2. 安装部署步骤

KFS主要组件包括服务中心（Manager）、管控平台（Console）、比对服务（Compare）和同步程序（Replicator）。以下以集中部署模式为例，介绍标准命令行安装链路。

### 2.1 上传与解压安装包
将KFS安装包上传至目标服务器，并在安装用户（如`kfs`）的 `$HOME` 目录下进行解压。

```bash
# 示例：解压安装包
tar -zxvf KFS_Install_Package.tar.gz
```

### 2.2 安装服务中心（Manager）
进入解压后的目录，执行安装脚本。安装过程中需在 `$HOME` 下生成 `flysync.ini` 配置文件。

⚠️ **警告**：安装前请备份现有的 `flysync.ini` 或其他配置文件，避免覆盖导致配置丢失。

执行 `fspm install` 命令完成安装。安装完成后，需将 `license.dat` 文件复制到安装目录（`install-directory`）下。

### 2.3 安装管控平台（Console）
管控平台通常与服务中心在同一套安装包中，或作为独立组件安装。请遵循安装包内的说明文档，执行相应的安装脚本。确保管控平台服务能够正常监听在配置的端口（默认示例为8089，具体以实际配置为准）。

### 2.4 服务启动与状态检查
安装完成后，启动同步程序。

```bash
# 启动同步程序
replicator start
```

**验证方法**：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，观察输出结果。
- **预期结果**：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log` 排查原因。

## 3. 配置同步链路

配置的核心在于 `flysync.ini` 文件。该文件定义了数据源连接、同步角色及HA集群信息。

### 3.1 配置数据库连接信息
在 `flysync.ini` 中，需分别配置源端（Master）和目标端（Slave）的连接参数。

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

### 3.2 配置同步任务与范围
通过 `property` 参数指定同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

```ini
# 示例：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

若需同步特定表，可修改为 `flysync.table_a`。

### 3.3 关键参数配置说明
- **恢复参数**：默认值为 `repl_auto_recovery_max_attempts=30`（示例值），`repl_auto_recovery_delay_interval=60s`（示例值），`repl_auto_recovery_reset_interval=300s`。这些参数确保在故障重启后能自动尝试恢复同步。
- **HA集群配置**：若启用高可用，需在 `[defaults]` 段配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。注意，目标端集群成员与源端集群成员不得混列。

💡 **建议**：在修改 `flysync.ini` 后，务必执行 `fspm validate` 命令（整行不带参数）校验配置文件语法，确保无格式错误后再启动服务。

## 4. 验证测试

### 4.1 服务健康检查
使用 `fsrepctl services` 检查所有服务组件状态。
- **预期结果**：所有关键服务（Manager, Console, Replicator）状态均为 `ONLINE`。

### 4.2 同步链路连通性验证
在管控平台（Console）界面中，查看同步任务的状态。
- **预期结果**：任务状态显示为 `Running`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

### 4.3 数据一致性验证
1. **初始搬迁**：在源端插入测试数据，观察目标端是否同步出现。
2. **增量同步**：在源端执行DML操作，检查目标端数据是否实时更新。
3. **一致性比对**：利用KFS提供的比对服务（Compare）功能，对源端和目标端的数据进行全量或增量比对，确保数据一致。

## 5. 常见问题与解决方案

### Q: KFS支持哪些具体的异构数据库版本？
A: KFS支持丰富的异构数据源，具体版本兼容性建议向厂商确认。通常需在KFS服务器安装对应数据库的客户端驱动。

### Q: 如何确认KFS服务是否启动成功？
A: 执行 `fsrepctl services`，查看输出中是否有 `state: ONLINE`。同时检查日志文件 `fsrepsvc.log` 末尾是否有启动成功的标识。

### Q: 默认情况下，KFS的管控平台和服务中心使用什么端口？
A: 管控平台默认端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。若发生冲突，请在配置文件中修改对应端口并重启服务。

### Q: 如何配置只同步特定表？
A: 在 `flysync.ini` 中修改 `property=replicator.filter.replicate.do` 的值，例如设置为 `flysync.table_a`。

### Q: 同步延迟高怎么办？
A: 检查源系统CPU占用率是否超过5%，网络带宽是否瓶颈，或归档日志生成速度。企业版支持最小50ms延迟，若未达标，建议启用多线程并行解析和小事务合并入库功能。

## 6. 最佳实践

### 6.1 性能调优
- **并行处理**：启用多处理器、多线程并行解析和入库功能，提升吞吐量。
- **压缩传输**：开启同步数据传输压缩和KUFL中间文件存储压缩，减少网络带宽占用。

### 6.2 监控与告警
利用管控平台（Console）实时监控同步状态，配置关键指标（如延迟、队列长度）的告警阈值，确保故障及时发现。

### 6.3 高可用部署
- **分离部署**：建议将KFS与数据库分离部署，减轻源库压力。
- **HA集群**：配置HA集群时，确保至少2台机器加1个虚拟节点（不参与选主，仅仲裁）。未达到半数节点在线时，HA不会切换主节点，请确保集群稳定性。

💡 **建议**：定期备份 `flysync.ini` 和 `license.dat`，并建立日志轮转机制，避免因日志文件过大影响磁盘空间。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
