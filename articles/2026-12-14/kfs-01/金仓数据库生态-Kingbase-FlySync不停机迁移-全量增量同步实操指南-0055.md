# 金仓数据库生态｜Kingbase FlySync不停机迁移：全量增量同步实操指南

本文档面向已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，提供一套基于“存量数据快照搬迁 + 增量日志实时同步”的不停机迁移实操指南。通过该方案，您可以在不中断业务运行的情况下，将源端异构数据库的数据平滑迁移至目标端。本指南涵盖环境准备、KFS安装部署、全量与增量任务配置、一致性验证及故障处理等核心环节，确保迁移过程可控、可查、可恢复。

## 1. 操作目标

本操作的核心目标是实现异构数据源之间的<strong>业务无感知平滑迁移</strong>。KFS通过双阶段架构达成此目标：首先利用[存量数据搬迁工具](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/start_quickly_deploy)（如KDTS或Loader）完成历史数据的快照搬迁，随后启动KFS解析源端物理日志，捕获并实时同步增量数据。该方案支持一对一、一对多、多对一及级联等多种同步拓扑结构，具备强大的断点续传和数据一致性比对修复能力。

适用场景主要包括异构数据库间的不停机迁移、容灾切换及数据分发。在此过程中，KFS作为数据同步工具独立运行，与目标端数据库互补，不承载业务数据存储与查询。

## 2. 环境准备

在开始部署前，需完成以下环境检查与准备，确保同步链路的基础条件满足要求。

### 2.1 系统要求与依赖检查

确认服务器操作系统及依赖库符合KFS运行要求。由于KFS版本序列与数据库产品相互独立，具体版本兼容性建议向厂商确认。

### 2.2 前置检查

- <strong>源端日志开启</strong>：源端数据库必须开启归档日志（Archive Log）或Redo Log，以便KFS解析物理日志进行增量捕获。
- <strong>目标端空间预估</strong>：根据全量数据量及预估增量增长率，预留足够的磁盘空间。
- <strong>网络连通性</strong>：确保源端、目标端及KFS管控平台之间的网络互通，特别是RMI端口（默认11000/11001）和KUFL端口（默认3112）的白名单策略已配置。

### 2.3 版本适配确认

不同版本的KFS在存量数据搬迁环节可能依赖不同的辅助工具。部分版本需借助“中间库+KDTS”或“查询数据库SCN，KDTS指定断点”；另一部分版本需借助“中间库+Kingbase FlySync Loader”。请在实施前查阅当前版本的官方兼容性矩阵，确认适用的存量搬迁工具。

## 3. 安装部署

本节介绍KFS服务端的安装流程及基础配置验证。

### 3.1 安装KFS服务端

1. 解压安装包至目标目录。
2. 在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. 执行校验命令：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：命令执行无报错，提示配置校验通过。
4. 执行安装命令：
   ```bash
   fspm install
   ```
5. 将 `license.dat` 复制到安装目录。
6. 启动Replicator服务：
   ```bash
   replicator start
   ```

### 3.2 验证服务状态

使用以下命令检查服务运行状态：
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：输出中应看到 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

> ⚠️ <strong>警告</strong>：请勿臆造 `start.sh` 或 `<安装包解压目录>/tools` 等路径，KFS没有 `KFS_HOME`、`RMI_PORT` 等环境变量，配置均写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 自动更新 profile-script。

## 4. 配置步骤

配置分为存量数据同步任务（全量搬迁）和增量实时同步任务（CDC）两部分。

### 4.1 定义同步拓扑

在 `flysync.ini` 中定义源端和目标端的服务段。例如：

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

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

<strong>预期结果</strong>：配置保存后，KFS能正确识别源端为Master，目标端为Slave，并建立逻辑连接。

### 4.2 配置存量数据同步任务

存量数据搬迁需借助中间库。根据版本差异，使用KDTS或Loader工具执行全量搬迁。
- <strong>KDTS模式</strong>：需查询源数据库的SCN，并在KDTS中指定断点。
- <strong>Loader模式</strong>：配置Loader任务指向中间库及源/目标连接信息。

<strong>预期结果</strong>：全量搬迁任务完成，目标端中间库包含与源端一致的历史数据。

### 4.3 配置增量实时同步任务

在全量搬迁完成后，需启动KFS进行增量捕获。关键参数包括：
- <strong>SCN/LSN捕获起点</strong>：确保增量同步从全量搬迁结束的时刻开始，避免数据遗漏或重复。
- <strong>断点续传设置</strong>：配置 `repl_auto_recovery_max_attempts` 等参数以增强容错性。

<strong>预期结果</strong>：启动Replicator后，监控看板显示同步任务状态为“运行中”，`appliedLastSeqno` 持续增长。

## 5. 验证测试

迁移过程中及完成后，需进行多维度验证以确保数据一致性和同步链路健康。

### 5.1 数据一致性比对

利用KFS提供的数据一致性比对功能，对全量搬迁后的数据进行校验。
- <strong>预期结果</strong>：比对结果显示数据条目数、结果状态一致。若发现差异，KFS支持将出错数据单独保存进行二次搬迁，并支持修复。

### 5.2 增量同步延迟监控

通过KFS提供的<strong>可视化监控看板</strong>，轻松查看拓扑、同步状态、速率进度信息。
- <strong>预期结果</strong>：看板中 `appliedLatency` 保持在可接受范围内，无持续增长的延迟告警。

### 5.3 故障模拟与断点续传

模拟网络中断或服务重启，验证KFS的容错能力。
- <strong>预期结果</strong>：服务恢复后，KFS能自动从断点处继续同步，无需重新执行全量搬迁。日志中应记录恢复过程，且最终状态恢复为 `state: ONLINE`。

> 💡 <strong>建议</strong>：在正式切换前，建议先进行小范围业务割接测试，验证增量同步的实时性和一致性，确认无误后再进行全量业务切换。

## 6. 常见问题

### Q：KFS不停机迁移对源端数据库有什么特殊要求？
A：源端需开启归档日志（Archive Log）或Redo Log，以便KFS解析物理日志进行增量捕获。具体参数需参考对应数据库版本的文档。

### Q：存量数据搬迁时，如果数据量巨大导致任务中断，能否恢复？
A：可以。KFS支持断点续传，具备强大的历史数据搬迁容错处理能力，支持忽略错误继续搬迁，并将出错数据单独保存进行二次搬迁。

### Q：全量搬迁完成后，如何确保增量同步的起点准确，避免数据遗漏或重复？
A：在配置增量任务时，需指定准确的SCN（或LSN）断点。不同版本可能需借助KDTS工具查询数据库SCN或指定断点，确保增量同步从全量搬迁结束的时刻开始。

### Q：迁移过程中如何实时监控同步状态和延迟？
A：通过KFS提供的可视化监控看板，可轻松查看拓扑、同步状态、速率进度信息，并统计展现搬迁模式、表信息、数据条目数、结果状态及异常错误信息。

### Q：KFS支持哪些异构数据源之间的迁移？
A：KFS基于增量日志解析技术，支持异构数据源之间大规模增量数据的任意方向流转。具体支持的数据源列表（如多种主流关系型数据库、开源数据库、云数据库及消息队列）需查阅当前版本的官方兼容性矩阵，因知识库召回不足，此处不列举具体数据库名称，请参照产品兼容性说明。

## 7. 最佳实践

### 7.1 迁移前的数据预同步策略

在业务低峰期启动全量搬迁，并在搬迁过程中保持增量同步链路的监听。这样可以在全量完成后，仅需极短的停机时间进行最终数据校验和业务切换。

### 7.2 监控告警阈值设置建议

在可视化监控看板中，设置合理的延迟告警阈值。例如，当 `appliedLatency` 超过一定秒数时触发告警，以便运维人员及时介入排查网络或源端性能问题。

### 7.3 异构映射配置规范

对于异构数据源，建议在 `flysync.ini` 中明确指定 `datasource-type` 及相应的驱动配置文件路径。对于数据类型不匹配的情况，利用KFS的过滤和转换功能进行预处理，确保目标端数据结构的兼容性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
