# 金仓数据库生态｜MySQL到KES实时同步：Kingbase FlySync避坑指南

在金融核心系统重构或传统业务云化迁移的场景中，架构师常面临一个棘手问题：<strong>如何在保证业务零中断的前提下，将MySQL中的实时交易数据平滑迁移至金仓数据库（KingbaseES，简称KES）</strong>？

许多团队曾尝试直接停机迁移，但业务连续性要求极高的场景下，停机窗口往往无法满足。如果采用传统ETL工具，数据延迟高且难以处理并发写入冲突；如果自行开发同步程序，则面临日志解析复杂、断点续传难实现、异构类型映射出错等深坑。

此时，<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 提供了基于Binlog解析的实时同步方案。它不直接侵入业务代码，而是通过“伪装从库”机制捕获MySQL的增量变更，并将其转化为标准数据流，最终无损写入KES。

本文将从真实部署视角，拆解KFS在MySQL到KES同步中的核心链路、关键配置与避坑指南。

## 场景一：实时追踪数据库变更，实现秒级增量同步

<strong>问题</strong>：传统全量备份无法解决数据时效性问题，而日志解析不当会导致数据丢失或重复。

<strong>KFS方案</strong>：当你需要实时追踪MySQL数据库变更时，KFS的CDC引擎通过伪装成MySQL从库，读取Binlog日志进行事件解析。它能将主库的写操作封装为DBMSEvent，通过KUFL（Kingbase Unified Data Flow Language）传递至目标端。

这一过程分为三个阶段，确保数据流的稳定与有序：
1. <strong>binlog-to-q</strong>：KFS从源端日志抽取增量数据，经Extractor模块解析后暂存于内存队列。
2. <strong>q-to-kufl</strong>：队列中的DBMSEvent被封装为KUFLEvent，序列化后持久化至外存文件。
3. <strong>kufl-to-q</strong>：数据从外存加载至内存，准备传输至目标端。

<strong>价值</strong>：这意味着你的分析系统或新业务库与生产库几乎无延迟，且<strong>基于增量日志的同步本身对线上业务无影响</strong>，无需停机即可捕获最新数据。

## 场景二：规避配置陷阱，确保Binlog解析正常

<strong>问题</strong>：MySQL的Binlog配置若不符合KFS默认规范，同步程序将无法启动或报错。例如，默认前缀名不匹配或Server ID冲突。

<strong>KFS方案</strong>：在配置源端时，必须确保MySQL主库的`log-bin`参数设置为`on`，且<strong>binlog文件前缀名必须为`mysql-bin`</strong>。若前缀名被修改为其他名称（如`on`），KFS默认以`mysql-bin`查找文件时会因找不到日志而报错。

此外，源端MySQL与KFS实例的`serverId`必须唯一。若遇到冲突，可通过修改配置参数解决：
```properties
property=replicator.extractor.dbms.serverId
```

同时，为解决异构数据库间字符集差异导致的乱码问题，建议启用以下参数：
```properties
enable-heterogeneous-master=true
```

<strong>价值</strong>：通过标准化的配置规范，KFS能自动适配MySQL 5.5/5.7/8.0等版本，<strong>避免因底层日志格式差异导致的同步中断</strong>，减少运维排错时间。

## 场景三：精准控制同步范围，降低网络与计算开销

<strong>问题</strong>：全库同步不仅消耗大量带宽，还会增加目标端KES的写入压力，尤其当源端存在大量日志表或临时表时。

<strong>KFS方案</strong>：当你只需要同步特定业务表时，KFS允许通过过滤参数精确控制同步范围。默认情况下，KFS解析所有表对象的DML语句，但你可以通过指定库或表来过滤：
```properties
property=replicator.filter.replicate.do=flysync.*
```
上述配置表示仅同步`flysync`库下的所有表。

<strong>价值</strong>：这种细粒度的控制能力，<strong>使KFS能够适应高并发下的增量数据补偿场景</strong>，确保核心交易数据优先同步，非核心数据按需同步，优化整体资源利用率。

## 场景四：断点续传与数据追平，保障迁移一致性

<strong>问题</strong>：在大规模数据迁移中，网络抖动或服务重启可能导致同步中断。如何确保从中断点恢复后，数据不丢失、不重复？

<strong>KFS方案</strong>：KFS支持断点续传机制。当需要指定从特定的Binlog日志点开始同步时，可使用`online`命令并指定`-from-event`参数：
```bash
fsrepctl -service XXX online -from-event mgr-binlog.004323:190:-1
```
参数值`mgr-binlog.004323:190`即为之前记录的日志文件及偏移量。

若KFS之前已运行，需先执行重置命令清除中间表和KUFL文件，再启动至offline状态，最后执行online命令：
1. 重置源端：`fsrepctl -service mysql reset -all -y`
2. 启动至offline：`replicator start offline`
3. 启动至online并指定偏移量：`fsrepctl -service XXX online -from-event ...`

在目标端，KFS通过TCP连接主动访问源端监听，反序列化KUFLEvent并应用SQL。数据追平的判断标准为：源端和目标端`appliedLastSeqno`相同，且`appliedLatency`为0。

<strong>价值</strong>：这种机制<strong>确保了在复杂网络环境或计划内维护窗口下，数据迁移的一致性</strong>，避免了因人工干预失误导致的数据错乱。

## 场景五：存量数据迁移与读写分离兼容性

<strong>问题</strong>：在使用主从模式的MySQL集群中，若直接从从库迁移存量数据，需暂停主从同步，这可能导致业务获取数据不及时，尤其在读写分离架构中影响显著。

<strong>KFS方案</strong>：KFS支持从中间库迁移存量数据。在此过程中，需临时暂停MySQL主从集群的同步，直到从库数据迁移完成。迁移完成后，KFS从指定的偏移量开始连续同步增量数据，实现无缝衔接。

<strong>价值</strong>：虽然暂停主从同步会带来短暂的查询延迟风险，但<strong>KFS的增量捕获机制能在极短时间内追平数据</strong>，将业务感知降至最低。对于非核心查询，可暂时引导至其他只读节点，确保核心交易不受影响。

## 总结与选型建议

KFS并非简单的数据搬运工，而是基于Binlog解析的<strong>异构数据实时同步软件</strong>。它独立于数据库运行，不承载业务数据存储与查询，与KES形成互补。

在选型时，请重点关注以下边界：
*   <strong>适用版本</strong>：支持MySQL 5.5/5.7/8.0及KingbaseES V9。
*   <strong>核心能力</strong>：实时增量同步、断点续传、校验修复。
*   <strong>非适用场景</strong>：KFS不负责迁移前的兼容性评估（此任务由其他数据迁移工具承担），也不负责最终的执行切换（此任务由其他数据切换工具承担）。

通过合理配置源端Binlog路径、过滤规则及偏移量参数，KFS能有效解决MySQL到KES迁移中的<strong>数据一致性、实时性与业务连续性</strong>难题。

### Q：KFS同步MySQL到KES的性能指标是多少？
A：具体性能取决于硬件配置与网络环境。在1C2G环境下，增量同步能力约为一天50G；全量搬迁对外口径为200G/小时。请注意，此为特定环境下的参考值，不能线性外推至所有现场，实际性能需结合具体版本与测试条件确认。

### Q：KFS如何解决MySQL到KES的字符乱码问题？
A：KFS提供了`enable-heterogeneous-master=true`参数，用于避免MySQL解析字符串时出现乱码。建议在配置源端时显式启用此参数，以确保异构数据类型的正确映射。

### Q：如果同步过程中网络中断，KFS如何恢复？
A：KFS支持断点续传。中断后，可通过记录的最后一次Binlog偏移量（如`mgr-binlog.004323:190`），使用`fsrepctl -service XXX online -from-event`命令指定从该点恢复同步，确保数据不丢失、不重复。

### Q：KFS对MySQL主库的性能有影响吗？
A：KFS基于数据库增量日志（Binlog）同步，通过伪装从库方式读取日志，<strong>本身对线上业务无影响</strong>。它不直接写入业务表，因此不会增加主库的写入压力，适合高并发场景下的实时同步。

### Q：如何确定KFS同步是否已追平数据？
A：可通过监控源端和目标端的`appliedLastSeqno`与`appliedLatency`指标判断。当两者`appliedLastSeqno`相同，且`appliedLatency`为0时，表明目标端已追平源端数据，同步完成。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
