# 金仓数据库生态｜Kingbase FlySync不停机迁移实操：存量搬迁与增量同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9cb47d9a-abd4-44ec-a0dd-fc97330c259c.webp)

本文旨在为DBA和运维工程师提供一套基于电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的不停机迁移实操指南。通过“存量初始搬迁 + 增量实时同步”的双阶段机制，实现业务不中断的数据平滑迁移。本指南适用于异构数据平台间的平滑迁移、升级及应用上云场景，重点解决存量数据快速加载、增量日志捕获及断点续传等核心问题。

## 1. 操作目标与环境准备

### 1.1 迁移场景与目标
本操作的核心目标是利用KFS的物理日志解析技术，在源端业务持续运行的情况下，完成数据从源数据库到目标数据库的迁移。迁移过程分为两个阶段：首先通过工具完成存量数据的快照与加载，随后启动KFS捕获进程，从指定位点开始实时同步增量数据，最终实现数据零丢失和平滑切换。

### 1.2 系统环境与前置检查清单
在开始操作前，请确保源端与目标端网络互通，且防火墙已开放KFS所需的端口白名单。
<strong>关键端口要求</strong>：
- <strong>RMI/JMX通信</strong>：11000/11001
- <strong>KUFL协议端口</strong>：3112（示例值，需确保源端与目标端端口不冲突）
- <strong>管控平台</strong>：8089
- <strong>服务中心</strong>：8090
- <strong>比对服务</strong>：8091
⚠️ <strong>警告</strong>：这些端口在官方标准配置中无依据或仅作为HA示例端口。若需自定义端口，请在配置文件中单独指定，不要全局替换数字。

## 2. 存量数据搬迁实操

### 2.1 工具选型：KDTS vs Flysync Loader
存量数据搬迁是迁移的第一步。根据技术资料，<strong>存量数据搬迁可配合KDTS工具或Kingbase Flysync Loader完成</strong>。
- <strong>KDTS</strong>：适用于需要详细兼容性分析、对象扫描及复杂转换的场景。
- <strong>Flysync Loader</strong>：适用于专注于数据加载的场景。
由于具体版本适用差异存在文档冲突且缺乏明确证据，<strong>建议根据现有环境已部署的工具链进行选择</strong>。若需进行详细的兼容性评估，优先使用KDTS；若仅需快速加载数据，可使用Loader。两者均支持在不中断业务的情况下，对源库数据做快照并整体传输。

### 2.2 存量数据快照与加载步骤
1. <strong>执行快照</strong>：在源端业务低峰期，使用选定的工具（KDTS或Loader）对源库进行一致性快照。
2. <strong>数据传输</strong>：将快照数据块传输至目标端。
3. <strong>数据加载</strong>：在目标端执行加载操作。

```bash
# 示例：使用Loader进行存量加载（具体命令依工具版本而定）
loader --source <source_db_url> --target <target_db_url> --mode full
```
<strong>预期结果</strong>：工具输出显示已处理的表数量、条目数及耗时。

### 2.3 异常处理与二次搬迁验证
KFS配合迁移工具具备强大的容错处理能力。
⚠️ <strong>警告</strong>：若搬迁过程中出现数据错误，默认配置可能中断任务。需配置为“忽略错误继续执行”。
出错的数据将被单独保存，后续可通过二次搬迁机制进行补录。

<strong>验证方法</strong>：
检查迁移报告中的“异常信息”列表，确认所有报错记录已归档，并针对报错表执行二次搬迁脚本。

## 3. 增量同步配置与启动

### 3.1 捕获源端增量日志配置
存量搬迁完成后，需启动KFS捕获进程。KFS从指定位置（如日志偏移量或SCN）开始捕获增量数据。
在`flysync.ini`中配置源端（Master）信息：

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
# 关键配置：指定从何处开始同步，需与存量搬迁结束位点对齐
# 具体位点参数需根据源库类型（如MySQL的binlog位置或Oracle的SCN）配置
enable-heterogeneous-master=true
```

### 3.2 目标端加载与序列化配置
配置目标端（Slave）接收数据，并指定序列化协议为KUFL。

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

### 3.3 启动同步任务与断点续传机制
配置完成后，需进行校验并启动服务。

```bash
# 1. 校验配置文件
fspm validate

# 2. 安装服务
fspm install

# 3. 复制License文件到安装目录
cp license.dat /opt/kfs/install/

# 4. 启动Replicator
replicator start
```
<strong>断点续传机制</strong>：KFS支持断点续传。若节点故障重启，同步进程可自动从上次中断的位置（日志偏移量）继续捕获，<strong>保证数据不丢失</strong>。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 4. 验证测试与数据一致性检查

### 4.1 存量数据比对验证
使用KFS内置的比对服务或第三方工具，对存量迁移后的数据进行抽样或全量比对。
<strong>关键指标</strong>：关注比对服务（默认端口8091）输出的差异行数。若差异行数为0，则存量迁移成功。

### 4.2 增量同步延迟与链路监控
启动增量同步后，需持续监控同步状态。
- <strong>状态检查</strong>：同步状态应为 `state: ONLINE`。
- <strong>延迟监控</strong>：关注 `appliedLatency` 字段，确保延迟在可接受范围内。
- <strong>序列号增长</strong>：确认 `appliedLastSeqno` 随时间持续增长，证明增量数据正在被捕获和加载。

## 5. 常见问题与故障排查

### Q: 存量数据搬迁时，如果某张表数据量极大导致超时或报错，系统会自动跳过还是中断任务？如何配置忽略错误并继续？
A: 默认情况下，错误可能导致任务中断。需配置迁移工具或KFS的容错参数，设置为“忽略错误继续执行”。出错数据会被单独保存，后续通过二次搬迁机制处理。具体配置项需参考所选工具（KDTS或Loader）的文档。

### Q: KDTS工具和Kingbase Flysync Loader在存量迁移中具体区别是什么？我应该根据什么标准选择其中一个？
A: KDTS侧重于迁移评估、兼容性分析及复杂转换，适合需要详细报告的场景；Flysync Loader侧重于数据加载效率。若环境已部署KDTS且需兼容性分析，选KDTS；若仅需快速加载，选Loader。因版本差异证据不足，建议结合现有组件选择。

### Q: 增量同步启动时，如何确定准确的“起始位点”或“日志偏移量”以确保与存量数据无缝衔接？
A: 起始位点必须与存量搬迁结束时的位点严格一致。例如，若存量搬迁在MySQL binlog位置 `binlog.000123:12345` 结束，则KFS配置中需指定从该位置开始捕获。需根据源库类型（SCN、LSN或binlog pos）进行精确对齐。

### Q: 在同步过程中，如果源端数据库发生日志归档清理，已捕获但未发送的增量数据会丢失吗？
A: 不会丢失。KFS基于物理日志解析，只要日志未被覆盖，即可捕获。若日志被清理，需确保清理发生在已捕获位点之后。若发生日志丢失，同步将报错。建议配置合理的日志保留策略，并监控日志空间。

### Q: 如何快速验证存量迁移后的数据与源端是否完全一致？是否有自动比对工具或命令？
A: 可使用KFS内置的比对服务（端口8091）进行数据比对。执行比对任务后，查看比对报告中的差异记录。若差异为0，则数据一致。

## 6. 最佳实践建议

### 6.1 搬迁期间的性能优化
<strong>💡 建议</strong>：在存量搬迁期间，尽量避开业务高峰时段，以减少对源端数据库的性能冲击。同时，调整KFS的批量载入参数，根据网络带宽和目标端IO能力，优化每次批量传输的大小，避免内存溢出或网络拥塞。

### 6.2 高可用架构下的容灾建议
若部署了KFS的高可用（HA）集群，请确保：
1. <strong>节点数量</strong>：HA集群至少包含2台物理机器和1个虚拟节点（参与仲裁，不承载同步）。
2. <strong>配置一致性</strong>：`flysync.ini`中的HA集群列表与`config.properties`中的`nodeLists`必须完全一致，且源端与目标端集群成员不得混列。
3. <strong>选主条件</strong>：未达到半数节点在线时，HA不会进行选主切换。请确保集群节点健康状态稳定。

<strong>验证方法</strong>：
定期检查 `fsrepctl services` 输出，确保所有节点状态为 `ONLINE`，且 `appliedLatency` 保持在低水平。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
