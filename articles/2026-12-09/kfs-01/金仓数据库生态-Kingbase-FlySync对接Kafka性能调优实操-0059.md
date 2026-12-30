# 金仓数据库生态｜Kingbase FlySync对接Kafka性能调优实操

本文档旨在为运维工程师提供电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)对接Kafka作为目标端时的性能调优指南。通过调整传输层缓冲区与入库层确认机制，解决同步过程中的高延迟与低吞吐问题，确保数据实时同步的稳定性。

## 1. 操作目标与环境准备

### 1.1 操作目标
在异构数据同步场景中，KFS企业版支持将Kafka作为目标端数据源。KFS官方明确验证支持的Kafka版本为2.1.0和2.4.0。本操作的目标是通过精细调整KFS内部参数，优化从源端经KFS中间件到Kafka目标端的传输效率，以及KFS消费数据写入Kafka的性能，从而降低同步延迟并提升系统吞吐量。

### 1.2 环境准备与版本兼容性
在开始调优前，请确认当前环境满足以下基础条件：
1.  <strong>KFS版本</strong>：确保使用的是KFS企业版，因为部分高级性能参数（如KUFL压缩、并行解析）主要在企业版中默认开启或支持深度配置。
2.  <strong>Kafka版本</strong>：严格核对Kafka集群版本。目前仅2.1.0和2.4.0经过官方充分验证。
3.  <strong>资源评估</strong>：KFS同步进程对源系统的CPU占用率应控制在5%以内。若调优后CPU占用异常升高，需检查源端负载情况。

💡 <strong>建议</strong>：在进行任何参数修改前，务必备份当前的`flysync.ini`配置文件，并记录当前的同步延迟基线数据，以便后续对比调优效果。

## 2. 传输层性能调优（源端到Kafka）

传输层瓶颈通常表现为KUFL中间文件生成缓慢或网络传输阻塞。KFS通过KUFL（Kingbase Unified Format Log）机制进行数据交换，调整缓冲区大小是解决此问题的关键。

### 2.1 大KUFL数据场景调优
当同步的数据量较大，导致单个KUFL文件体积庞大时，默认缓冲区可能导致频繁的I/O操作和内存交换。

<strong>预期结果</strong>：减少KUFL文件写入次数，降低磁盘I/O压力，提升源端到KFS中间件的传输速度。

请在`flysync.ini`的对应服务段（如`[mysql_master]`或`[kafka_target]`）中添加或修改以下参数：

```ini
# 调整KUFL缓冲区大小，默认131072，建议调整为1310720（约1.25MB）
replicator.store.kufl.bufferSize=1310720

# 调整KUFL协议缓冲区，默认10，建议调整为1以优化小数据包处理
replicator.kufl.protocol.buffer_size=1
```

### 2.2 小KUFL数据场景调优
若同步场景涉及大量小事务或高频小数据更新，单个KUFL文件较小，此时应关注全局缓冲区配置。

<strong>预期结果</strong>：优化内存使用效率，避免频繁的小文件创建开销。

根据服务器内存情况，调整全局缓冲区大小：

```ini
# 示例值为100，请根据实际内存大小调整
replicator.global.buffer.size=100
```

<strong>验证方法</strong>：
执行`fsrepctl services`查看同步状态，观察`appliedLatency`（应用延迟）是否下降。同时监控源端服务器的磁盘I/O等待时间（iowait），若显著降低，说明传输层优化生效。

## 3. 入库层性能调优（Kafka消费端）

入库层瓶颈表现为KFS已接收数据但写入Kafka的速度跟不上，导致内部队列堆积。这通常与Kafka的确认机制、压缩策略及批量提交频率有关。

### 3.1 确认机制与延迟优化
Kafka默认的`acks=all`机制要求所有副本确认后才返回成功，这会显著增加网络往返时间（RTT），导致KFS入库线程阻塞。

<strong>预期结果</strong>：降低单次写入的确认等待时间，提升写入吞吐量。

⚠️ <strong>警告</strong>：修改确认机制可能影响数据持久性保证。请根据业务对数据丢失的容忍度谨慎选择。

在`flysync.ini`中配置以下参数：

```ini
# 默认all，建议改为0（不等待确认）或1（主机确认即成功）
# 若对数据安全性要求极高，可保留1；若追求极致性能且容忍少量数据风险，可选0
replicator.applier.dbms.requireacks=1

# 默认1ms，建议改为0，立即发送无需等待batch填满
# 注意：此参数只能修改static配置，不能在ini文件中修改
# 需在KFS安装目录下的static配置文件中查找并修改
replicator.applier.dbms.lingerMs=0
```

### 3.2 压缩与批量入库优化
网络带宽往往是另一大瓶颈。启用压缩可以大幅减少网络I/O开销。同时，对于大量Insert场景，批量提交能显著提升性能。

<strong>预期结果</strong>：降低网络带宽占用，通过合并小事务减少Kafka的元数据操作开销。

```ini
# 默认none，建议改为lz4以平衡CPU与网络I/O
# lz4压缩解压速度极快，适合实时同步场景
replicator.applier.dbms.compressionType=lz4
```

对于大量Insert场景，启用行事件优化和批量大小控制：

```ini
# 启用行事件优化，配合批量大小使用
replicator.applier.dbms.optimizeRowEvents=true

# 设置批量大小，范围500-4000，根据实际数据行大小调整
# 示例值为20，若数据行较小可适当调大至500-1000
replicator.applier.dbms.maxRowBatchSize=20
```

💡 <strong>建议</strong>：`maxRowBatchSize`并非越大越好。过大的批量可能导致单次请求超时或内存溢出。建议从500开始测试，逐步增加直至达到性能拐点。

<strong>验证方法</strong>：
1.  使用`fsrepctl -service <服务名> status`检查服务状态是否为`state: ONLINE`。
2.  监控Kafka Broker的`BytesInPerSec`和`BytesOutPerSec`指标，若启用lz4后网络流量显著下降且同步延迟降低，则优化成功。

## 4. 验证测试与最佳实践

### 4.1 性能验证方法
调优后，需通过以下指标验证效果：
1.  <strong>同步延迟</strong>：KFS最小数据同步延迟应控制在<strong>50ms</strong>以内。通过监控`appliedLatency`字段确认。
2.  <strong>吞吐量</strong>：在1C2G环境下，增量同步能力约为<strong>一天文档给出的吞吐口径</strong>。若需全量搬迁，对外口径性能指标为<strong>文档给出的全量搬迁口径</strong>。
3.  <strong>资源占用</strong>：确保KFS同步进程对源系统的CPU占用率保持在<strong>5%以内</strong>。

执行以下命令等待服务稳定：
```bash
# 等待服务状态变为ONLINE，超时时间设为300秒
fsrepctl wait -state ONLINE -limit 300
```

### 4.2 项目最佳实践
1.  <strong>参数生效逻辑</strong>：`flysync.ini`中的参数修改后，需重启对应服务生效。而`replicator.applier.dbms.lingerMs`等static参数需修改配置文件并重启KFS实例。
2.  <strong>版本兼容性</strong>：始终使用官方验证的Kafka版本（2.1.0/2.4.0）。
3.  <strong>监控告警</strong>：建立对`appliedLatency`和`appliedLastSeqno`的监控。若`appliedLatency`持续升高，优先检查网络带宽和Kafka Broker负载。
4.  <strong>避免过度调优</strong>：不要盲目追求极致参数。例如，将`requireacks`设为0虽能提升性能，但可能带来数据丢失风险。请根据业务SLA平衡性能与可靠性。

通过上述步骤，您可以有效解决KFS对接Kafka时的性能瓶颈，确保数据同步的高效与稳定。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
