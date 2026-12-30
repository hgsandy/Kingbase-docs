# 金仓数据库生态｜Kingbase FlySync双轨并行：平滑迁移部署实操指南

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)企业版专为数据库平滑迁移与升级场景设计，其核心能力之一是支持“双轨并行”解决方案。该方案允许在迁移期间保持源端业务系统持续运行，同时通过变更数据捕获（CDC）技术实时同步数据至目标端，最终实现业务无缝切换。本指南面向已采购KFS的DBA和运维工程师，提供从环境准备、安装部署到验证测试的标准化操作流程，确保迁移过程可控、数据一致。

## 1. 操作目标

### 1.1 适用场景与环境

双轨并行模式主要适用于对可用性要求极高的核心业务系统迁移。在此模式下，<strong>源端数据库继续承载生产流量</strong>，而KFS在后台实时捕获源端的变更日志并传输至目标端。目标端数据库不仅接收同步数据，还需保持与源端结构的一致性，以便在切换窗口期快速接管业务。

适用环境包括多种主流关系型数据库、开源数据库、云数据库及消息队列之间的异构同步。需要注意的是，KFS作为数据同步工具，独立于数据库运行，不承载业务数据存储与查询，与[KingbaseES（KES）](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)是互补关系。在规划环境时，需确保源端与目标端网络互通，且KFS部署节点具备足够的I/O吞吐能力以处理实时数据流。

### 1.2 双轨并行核心逻辑

双轨并行的核心在于“同步”与“切换”的解耦。在同步阶段，KFS通过解析源端数据库的日志（如Redo Log、Binlog或WAL），将变更事件转换为中间格式，经过过滤、转换后写入目标端。此阶段目标端数据处于“只读同步”或“实时应用”状态，供数据校验使用。

在切换阶段，当目标端数据延迟控制在阈值内且数据一致性校验通过后，业务流量通过负载均衡或DNS切换至目标端。此时，KFS可配置为单向同步或双向同步，以处理切换后可能产生的反向数据更新需求。

## 2. 环境准备

### 2.1 系统要求与依赖项

部署KFS前，需确保操作系统内核版本满足要求，并关闭防火墙或配置相应端口白名单。KFS管控平台默认HTTP端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。此外，RMI/JMX通信端口（默认11000/11001）和KUFL端口（默认3112）也需开放。

<strong>关键提示</strong>：HA示例端口8081需根据实际集群规划调整。若使用高可用（HA）模式，至少需要2台物理机器加1个虚拟节点，虚拟节点仅参与仲裁，不承载同步任务。

### 2.2 前置检查清单（源端/目标端）

在启动同步前，必须完成以下检查：
1.  <strong>源端检查</strong>：确认源端数据库已开启归档模式（Archive Log）或二进制日志（Binlog），并创建具备只读权限的同步专用用户。
2.  <strong>目标端检查</strong>：确认目标端数据库实例已创建，且字符集、排序规则与源端兼容。若为异构同步，需确认目标端支持相应的数据类型映射。
3.  <strong>网络检查</strong>：确保KFS节点与源/目标端之间的网络延迟低于10ms，带宽满足峰值同步流量需求。
4.  <strong>权限检查</strong>：确保安装用户拥有写入`/opt/kfs/install`目录的权限，以及读取系统日志的权限。

## 3. 安装部署

### 3.1 KFS组件安装

以Linux环境为例，使用非root用户（如`kfsadmin`）进行安装。首先解压安装包，然后在安装用户`$HOME`目录下创建`flysync.ini`配置文件。

```bash
# 1. 解压安装包
tar -zxvf KFS_Enterprise_Linux_x86_64.tar.gz -C /opt/

# 2. 创建配置文件 (示例路径)
vi ~/flysync.ini
```

在`flysync.ini`中配置基本参数，包括安装目录、RMI端口及HA集群信息。配置完成后，执行校验命令：

```bash
# 3. 校验配置合法性
fspm validate
```

预期结果：若配置无误，命令应返回`Validation passed`。若失败，请根据报错信息修正`flysync.ini`。

接着执行安装命令：

```bash
# 4. 执行安装
fspm install
```

安装完成后，将`license.dat`文件复制到安装目录`/opt/kfs/install`下。

### 3.2 源端捕获配置

在`flysync.ini`的`[mysql_master]`（或对应源端类型）段中，配置源端连接信息及同步过滤器。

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
# 配置同步范围，例如只同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>注意</strong>：`replication-user`需具备`REPLICATION SLAVE`及读取日志的权限。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.3 目标端应用配置

在`[kes_slave]`段中配置目标端信息。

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

## 4. 配置步骤：双轨并行专项设置

### 4.1 关键配置文件与参数说明

对于高可用部署，需在HA包的`conf`目录下创建`config.properties`。该文件仅包含四个核心键：`dataPath`、`groupId`、`nodeId`和`nodeLists`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键约束</strong>：
- `nodeId`和`nodeLists`必须列出集群全部节点，且与`flysync.ini`中的HA配置保持一致。
- 虚拟节点端口应设为`-1`（如`DB_HOST:-1::0`），仅参与选主仲裁。
- 目标端`local`列表放目标集群成员，源端`master`列表放源集群成员，<strong>严禁混列</strong>。

### 4.2 数据一致性策略配置

KFS提供自动恢复机制以保障数据一致性。在`flysync.ini`中配置以下参数：

```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>说明</strong>：上述参数为默认值或示例值。`repl_auto_recovery_max_attempts`表示最大重试次数，`repl_auto_recovery_delay_interval`为重试间隔，`repl_auto_recovery_reset_interval`为重置间隔。生产环境建议根据网络稳定性调整这些参数。

### 4.3 版本适配性说明

KFS企业版支持多种异构数据源。通常，主流关系型数据库（如MySQL、Oracle、SQL Server等）及开源数据库均可作为源端或目标端。请查阅[KFS官方支持矩阵](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/migration_step)以获取最新兼容信息。

## 5. 验证测试

### 5.1 服务状态验证

启动KFS服务并检查状态。

```bash
# 启动服务
replicator start

# 检查服务状态
fsrepctl services
```

预期结果：所有服务状态应显示为`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志文件`fsrepsvc.log`和`failure_record_file.log`。

### 5.2 同步链路连通性测试

使用`fsrepctl wait`命令等待服务达到在线状态，并检查同步链路。

```bash
# 等待服务完全启动
fsrepctl wait -state ONLINE -limit 60
```

执行后应看到服务状态确认为`ONLINE`。随后，可通过比对服务（端口8091）查看数据比对结果，确认源端与目标端的数据块一致性。

### 5.3 双轨数据一致性校验

在双轨运行期间，定期执行数据比对。KFS的比对服务会自动计算源端与目标端的数据哈希值。

<strong>关键指标</strong>：
- <strong>appliedLastSeqno</strong>：应持续增长，表示已应用的日志序列号。
- <strong>appliedLatency</strong>：同步延迟，应保持在秒级或毫秒级（视网络而定）。

若发现`appliedLatency`持续升高，需检查网络带宽或源端日志生成速度。

## 6. 常见问题

### Q：双轨并行方案对源端数据库的性能影响具体指标是多少？
A：KFS通过读取数据库日志进行同步，对源端性能的影响主要取决于日志生成速度和网络带宽。通常，<strong>同步过程对源端CPU和IO的影响较小</strong>，但在高并发写入场景下，可能会增加少量日志I/O开销。具体影响需结合源端硬件配置和同步频率评估，建议在生产环境部署前进行小规模压测。

### Q：在双轨期间，如何确保源端和目的端的数据最终一致性？
A：KFS通过CDC技术实时捕获源端变更，并保证事务一致性。在双轨期间，<strong>目标端数据是源端数据的实时镜像</strong>。通过定期运行数据比对服务，可以检测并修复不一致的数据块。切换前，建议执行全量数据比对，确保哈希值一致。

### Q：如果切换过程中出现异常，是否有自动回滚或快速恢复机制？
A：KFS本身不提供业务层的自动回滚脚本，但提供数据同步的<strong>断点续传和自动恢复能力</strong>。若切换失败，可将业务流量切回源端，KFS可配置为反向同步，将目标端在切换期间产生的新数据同步回源端，实现数据对齐。具体切换策略需结合业务架构设计。

### Q：该方案支持哪些具体的源端和目标端数据库版本组合？
A：KFS企业版支持广泛的异构数据库组合。由于版本兼容性随版本更新而变化，<strong>具体支持的源/目标版本对需查阅KFS官方最新支持矩阵</strong>。常见组合包括MySQL到KingbaseES、Oracle到KingbaseES等。

### Q：如何监控双轨同步的延迟，并在延迟过高时触发告警？
A：通过`fsrepctl services`或监控平台查看`appliedLatency`指标。建议配置监控告警规则，当延迟超过阈值（如5秒）时触发告警。KFS管控平台（8089端口）提供可视化的监控界面，可设置自定义告警阈值。

## 7. 最佳实践

### 7.1 迁移窗口规划建议

<strong>建议在业务低峰期进行最终切换</strong>。双轨运行时间不宜过长，以减少数据不一致的风险和管理成本。通常，双轨运行时间应控制在24-48小时内，并完成全量数据比对。切换前，务必暂停源端写入或锁定业务，确保数据静止后再进行最终同步和切换。

### 7.2 监控与运维要点

- <strong>日志监控</strong>：定期检查`fsrepsvc.log`和`replicator-user.log`，排查同步错误。
- <strong>资源监控</strong>：监控KFS节点的CPU、内存和网络IO，确保同步进程不被资源瓶颈阻塞。
- <strong>HA状态监控</strong>：在高可用模式下，监控集群节点状态，确保半数以上节点在线，避免脑裂或选主失败。
- <strong>备份策略</strong>：在双轨期间，对目标端数据库进行定期备份，以防切换失败时可快速恢复。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
