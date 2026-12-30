# 金仓数据库生态｜Kingbase FlySync级联数据链路架构设计与实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/18c05463-c46b-4c36-b6b5-09429578bc50.webp)

本文档旨在指导已采购 <strong>电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，如何设计并实施基于KFS的级联（多跳）数据同步链路。通过本指南，读者将掌握从源端（如Oracle）经中间端（如KingbaseES）到目标端（如MySQL）的异构数据实时同步配置方法，包括环境准备、安装部署、级联链路配置、高可用（HA）集群搭建以及验证测试。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，适用于同城/异地容灾、平滑升级及数据共享分发等场景。

## 1. 操作目标

### 1.1 适用场景
KFS支持异构数据源间的实时/增量数据同步，具备数据级联（多跳）同步能力。级联同步架构指源端数据发送至中间端数据库，再由中间端作为新的源端发送至目标端数据库。这种架构通过多个一对一的数据链路实现，适用于需要跨多个节点进行数据分发或容灾的场景。

### 1.2 架构目标
本指南的操作目标是构建一个稳定、高效的数据级联链路。核心目标包括：
- <strong>异构兼容</strong>：实现多种主流数据库及数据源间的数据同步。
- <strong>高可用保障</strong>：通过HA集群配置，确保同步服务在节点故障时自动切换，保障业务连续性。
- <strong>数据一致性</strong>：利用KFS的数据一致性比对和修复能力，确保级联链路中数据的准确性。
- <strong>可视化管理</strong>：通过统一的可视化管控平台，实时监控同步状态、延迟及数据量变化。

## 2. 环境准备

### 2.1 系统与环境要求
KFS支持集中部署模式，可与数据库部署在同一台服务器上。部署前需确保操作系统满足KFS的系统要求，并准备好相应的安装包。建议参考官方《部署前评估指南》进行详细的资源评估。

### 2.2 前置检查清单
在开始部署前，请完成以下检查：
- <strong>网络连通性</strong>：确保源端、中间端、目标端以及KFS服务节点之间的网络互通。
- <strong>数据库权限</strong>：确保同步用户具备必要的读取权限，源端需开启归档或Redo日志解析权限。
- <strong>资源预留</strong>：根据预计的数据同步量，预留足够的CPU、内存和磁盘I/O资源。

### 2.3 网络与端口规划
KFS各组件使用特定端口进行通信，需在防火墙中开放相应端口。
- <strong>RMI/JMX端口</strong>：默认11000/11001，用于服务间通信。
- <strong>KUFL端口</strong>：默认3112，用于日志解析。
- <strong>管控平台端口</strong>：默认8089。
- <strong>服务中心端口</strong>：默认8090。
- <strong>比对服务端口</strong>：默认8091。
*注意：具体端口配置需根据实际环境调整，避免端口冲突。*

## 3. 安装部署

### 3.1 集中部署模式安装
1. <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2. <strong>配置flysync.ini</strong>：在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3. <strong>验证配置</strong>：执行 `fspm validate` 命令校验配置文件。
   ```bash
   fspm validate
   ```
4. <strong>安装服务</strong>：执行安装命令。
   ```bash
   fspm install
   ```
5. <strong>部署License</strong>：将 `license.dat` 复制到安装目录。
6. <strong>启动服务</strong>：启动Replicator服务。
   ```bash
   replicator start
   ```

### 3.2 管控平台与服务组件部署
KFS提供统一的可视化管控平台，支持服务管理、系统监控等功能。部署时需确保管控平台能访问各服务节点。

### 3.3 验证安装结果
执行以下命令检查服务状态，确认服务是否正常运行。
```bash
fsrepctl services
```
预期结果：看到服务状态为 `state: ONLINE`。
```bash
fsrepctl -service <服务名> status
```
预期结果：服务状态显示为 `ONLINE`。

⚠️ <strong>警告</strong>：请勿使用 `start.sh` 或 `<安装包解压目录>/tools` 等非标准路径启动服务，务必使用 `fspm` 和 `replicator` 标准命令。

## 4. 级联链路配置

### 4.1 第一跳配置：源端到中间端
在 `flysync.ini` 中配置源端（如Oracle）和中间端（如KingbaseES）的连接信息。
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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```
*注：以上为示例配置，实际源端可能为Oracle，需调整 `datasource-type` 及相关连接参数。*

### 4.2 第二跳配置：中间端到目标端
配置中间端作为源端，目标端（如MySQL）作为从库。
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

### 4.3 同步范围过滤配置
通过参数 `property=replicator.filter.replicate.do` 指定同步范围。默认解析所有表对象DML，可通过该参数指定特定表或库进行解析或过滤。例如，`flysync.*` 表示同步该库下所有表的DML操作。

### 4.4 HA 集群高可用配置
为确保级联链路的稳定性，建议配置HA集群。
1. <strong>配置HA参数</strong>：在 `flysync.ini` 中开启HA模式。
   ```ini
   [defaults]
   repl_ha_cluster_mode=true
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100
   ```
2. <strong>配置config.properties</strong>：在HA包conf目录下配置节点信息。
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```
*注意：`nodeId` 和 `nodeLists` 中的端口示例为8081，实际部署中需根据规划配置。HA至少需要2台机器加1个虚拟节点，虚拟节点端口写-1，只参与仲裁。*

## 5. 验证测试

### 5.1 链路连通性验证
启动同步任务后，通过管控平台查看链路状态。
- <strong>预期结果</strong>：管控平台显示链路连接成功，服务状态为 `ONLINE`。
- <strong>验证命令</strong>：
  ```bash
  fsrepctl wait -state ONLINE -limit 60
  ```

### 5.2 数据一致性比对
KFS支持数据一致性比对和修复。在同步过程中或同步完成后，可执行比对操作。
- <strong>操作</strong>：在管控平台或通过命令行触发比对任务。
- <strong>预期结果</strong>：比对结果显示数据一致，或发现不一致并自动/手动修复。

### 5.3 监控与延迟查看
通过KFS统一的可视化管控平台，实时监控同步状态。
- <strong>监控指标</strong>：查看历史/今日累计同步量、日环比、运行天数、启动时间、最大延迟时间及数据量、物理拓扑、故障信息、日志下载、实时同步速度、成功率、数据量变化趋势、表同步量排行、实时延迟时间及TOP10等。
- <strong>预期结果</strong>：同步速度稳定，延迟时间在可接受范围内，无频繁故障报警。

## 6. 常见问题

### Q: 级联链路中断如何恢复？
A: KFS支持断点续传。当链路中断时，KFS会记录同步位点。待节点恢复后，可从断点处继续同步，确保数据不丢失。同时，KFS支持连接数据源失败时自动重连（默认重试5次）。

### Q: 异构数据类型映射失败如何处理？
A: KFS支持丰富的数据类型映射。若遇到映射失败，请检查源端和目标端的数据类型兼容性，并参考官方《数据类型映射参考手册》进行调整。

### Q: 管控平台无法连接服务节点？
A: 请检查网络连通性、端口是否开放、服务是否正常运行。确保管控平台能访问服务节点的RMI端口和KUFL端口。

### Q: 同步延迟过高排查思路？
A: 1. 检查网络带宽和延迟；2. 检查源端数据库性能，特别是Redo日志生成速度；3. 检查目标端数据库写入性能；4. 调整KFS的批量提交大小和并发线程数。

### Q: 自定义过滤规则不生效？
A: 请检查 `property=replicator.filter.replicate.do` 参数配置是否正确，确保正则表达式语法无误，并重启同步任务使配置生效。

## 7. 最佳实践

### 7.1 级联链路拓扑设计建议
- <strong>节点规划</strong>：HA集群至少包含2台物理机器和1个虚拟节点，虚拟节点只参与仲裁，不承载同步任务。
- <strong>优先级设置</strong>：在HA配置中，通过 `::PRIORITY` 设置节点优先级，数字越大优先级越高，KFS-HA会自动选择优先级高的作为主机。

### 7.2 性能优化与监控策略
- <strong>批量提交</strong>：适当调整批量提交大小，平衡吞吐量和延迟。
- <strong>监控告警</strong>：配置关键指标（如延迟、成功率）的告警阈值，及时发现并处理异常。
- <strong>定期比对</strong>：定期执行数据一致性比对，确保数据准确性。

### 7.3 故障应急处理流程
- <strong>自动恢复</strong>：KFS支持自动重连和断点续传，大多数网络抖动或短暂故障可自动恢复。
- <strong>手动干预</strong>：对于严重故障，可通过管控平台进行跳过错误、重试上线、忽略故障等操作。
- <strong>日志分析</strong>：利用 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 等日志文件进行故障定位。

💡 <strong>建议</strong>：在生产环境中，务必启用HA集群配置，并定期备份同步配置和数据，以应对突发故障。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
