# 金仓数据库生态｜KFS部署实操：KUFL文件配置与断点续传

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/95facae2-c664-4e0b-84bf-5b980e540edd.webp)

本文档面向已部署<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA与运维工程师，旨在指导完成KUFL（Kingbase Unified File Log）文件的关键参数配置、故障恢复策略设置及断点续传验证。KUFL是KFS用于存储异构数据库抽取数据操作信息的中间加密文件，作为实时同步和断点续传的核心数据载体，其正确配置直接决定同步链路的可靠性。

## 1. 操作目标

本实操的核心目标是确保KFS在异构数据同步过程中，能够利用KUFL机制实现<strong>最小数据损失</strong>与<strong>自动断点续传</strong>。具体操作包括：
1. 明确KUFL在源端抽取与目标端加载链路中的角色。
2. 完成KUFL数据完整性校验（Checksum）的配置，防止文件损坏。
3. 配置源端与目标端的KUFL故障恢复策略（Failure Policy），确保异常时自动重试而非中断。
4. 验证KUFL端口连通性及断点续传功能的有效性。

## 2. 环境准备

在修改KUFL相关配置前，请确保满足以下基础条件：
- <strong>KFS服务状态</strong>：源端和目标端的KFS服务进程需处于正常运行状态，或处于可配置状态（通常需停止服务后修改配置，再重启）。
- <strong>网络连通性</strong>：确认源端与目标端服务器之间，特别是KUFL通信端口（默认<strong>3112</strong>）及RMI端口（默认<strong>11000</strong>）的防火墙策略已放行。
- <strong>配置文件权限</strong>：确保执行配置修改的用户对`flysync.ini`文件拥有读写权限。

## 3. KUFL核心参数配置

KUFL的配置主要集中在`flysync.ini`文件中。请根据以下章节修改对应节点的配置。

### 3.1 启用KUFL数据完整性校验

KUFL文件采用加密格式存储，但为了进一步确保数据在磁盘写入过程中的完整性，建议开启校验功能。

<strong>操作步骤：</strong>
1. 打开源端和目标端的`flysync.ini`文件。
2. 在对应服务段（如`[mysql_master]`或`[kes_slave]`）中添加或修改以下配置：

```ini
# 开启KUFL写出时的校验值计算
property=replicator.store.kufl.doChecksum=true
```

<strong>预期结果：</strong>
KFS在将抽取的数据写入KUFL文件时，会同时计算并写入记录的校验值。读取时会自动校验，若校验失败则触发故障策略。

<strong>验证方法：</strong>
检查配置文件是否保存成功，并在KFS日志（如`fsrepsvc.log`）中观察是否有校验相关的日志输出。

### 3.2 配置KUFL故障恢复策略（断点续传关键）

当KUFL文件读取失败（如磁盘IO错误、文件损坏）或读取超时时，KFS的行为由`failure_policy`决定。<strong>默认策略为`stop`，即同步中断</strong>，这会导致业务数据同步延迟。为实现自动恢复，需配置为`retry`。

<strong>操作步骤：</strong>
1. <strong>源端配置</strong>：在源端`flysync.ini`的对应服务段中添加：

```ini
# 源端遇到KUFL读取失败时，清理本地损坏文件，重新从数据库解析
property=replicator.store.kufl.server_failure_policy=retry
```

2. <strong>目标端配置</strong>：在目标端`flysync.ini`的对应服务段中添加：

```ini
# 目标端遇到KUFL读取失败时，清理本地损坏文件，重新从源端读取
property=replicator.store.kufl.client_failure_policy=retry
```

⚠️ <strong>警告</strong>：
- 若配置为`stop`，一旦KUFL文件异常，同步将立即停止，需人工介入清理文件并重启服务。
- 配置为`retry`时，系统会自动清理本地损坏的KUFL文件，并从上游重新获取数据。此过程可能伴随短暂的性能抖动，但能保障<strong>断点续传</strong>的连续性。

<strong>预期结果：</strong>
当发生KUFL读取异常时，KFS会自动清理损坏文件并重新解析/读取，无需人工干预即可恢复同步。

### 3.3 配置KUFL网络端口

KUFL数据通过专用端口在源端和目标端的KFS实例间传输。

<strong>操作步骤：</strong>
1. <strong>源端配置</strong>：确保`flysync.ini`中`kufl-port`值正确（默认<strong>3112</strong>）。

```ini
[mysql_master]
# 源端KUFL服务端口，默认3112，可根据需要自定义
kufl-port=3112
```

2. <strong>目标端配置</strong>：在目标端`flysync.ini`中，`master-kufl-port`必须与源端的`kufl-port`保持一致。

```ini
[kes_slave]
# 指向源端KUFL端口，必须与源端kufl-port一致
master-kufl-port=3112
```

<strong>验证方法：</strong>
在源端和目标端服务器执行`netstat -tlnp | grep 3112`，确认端口处于`LISTEN`状态。

## 4. HA环境下的KUFL配置注意事项

在高可用（HA）架构中，KUFL的配置需与集群节点ID（nodeId）及序列化检查参数配合，避免通信冲突。

<strong>操作步骤：</strong>
1. <strong>配置nodeId</strong>：在HA集群的`config.properties`或`flysync.ini`中，确保`nodeId`格式为`IP:PORT::PRIORITY`。例如：

```ini
# 示例：IP:端口::优先级
nodeId=DB_HOST:8081::100
```

2. <strong>配置序列化检查与重试</strong>：在`flysync.ini`中配置远程KUFL读取的序列化检查及最大尝试次数，以增强稳定性。

```ini
# 关闭严格的序列化检查，提高兼容性
property=replicator.extractor.kufl-remote.checkSerialization=false
# 设置最大重试次数，示例值为2
property=replicator.extractor.kufl-remote.maxAttempts=2
```

<strong>预期结果：</strong>
HA集群节点间KUFL数据传输稳定，避免因序列化问题导致的同步中断，且具备有限的自动重试能力。

## 5. 验证测试

完成配置后，请按以下步骤验证KUFL功能：

1. <strong>验证KUFL文件生成</strong>：
   - 启动KFS服务，观察安装目录下的数据目录，确认存在加密的KUFL文件。
   - 检查日志`fsrepsvc.log`，确认无KUFL读写错误。

2. <strong>模拟中断验证断点续传</strong>：
   - 在同步过程中，强制停止KFS服务或模拟磁盘故障导致KUFL读取失败。
   - 修复故障后，重启KFS服务。
   - <strong>验证</strong>：检查同步状态是否从断点处继续，而非从头开始全量同步。执行`fsrepctl services`，确认状态为`state: ONLINE`且`appliedLastSeqno`持续增长。

3. <strong>验证故障策略</strong>：
   - 若配置了`retry`策略，模拟KUFL文件损坏，观察KFS是否自动清理文件并重新同步，而无需人工重启。

## 6. 常见问题

### Q：KUFL文件损坏或读取超时时，KFS会自动恢复同步吗？
A：取决于`failure_policy`配置。若配置为`retry`，源端会清理本地KUFL并重从数据库解析，目标端会清理本地KUFL并重从源端读取，从而实现自动恢复。若为`stop`，则同步中断。

### Q：如何确保KUFL文件中存储的数据是完整且未被篡改的？
A：在`flysync.ini`中配置`property=replicator.store.kufl.doChecksum=true`。KFS在写出KUFL时会计算并写入校验值，读取时进行校验，确保数据正确性。

### Q：在HA集群中，KUFL通信端口如何配置以避免冲突？
A：每个节点的`kufl-port`应唯一（默认3112）。目标节点通过`master-kufl-port`指向源节点的`kufl-port`。需确保防火墙放行这些端口。

### Q：KUFL文件的默认存储路径在哪里？有大小限制吗？
A：KUFL文件通常存储在KFS安装目录下的特定数据目录中。建议定期监控磁盘使用率，防止因磁盘满导致同步中断。

### Q：断点续传功能是否默认开启？如何验证？
A：断点续传是KFS基于KUFL机制的固有功能，无需额外开关，但依赖`failure_policy`为`retry`才能有效工作。验证方法：模拟进程中断，重启后检查是否从断点处继续同步，而非从头开始。

## 7. 最佳实践

💡 <strong>建议</strong>：
1. <strong>开启Checksum校验</strong>：在生产环境中，务必启用`property=replicator.store.kufl.doChecksum=true`，以防止因磁盘静默错误导致的数据不一致。
2. <strong>配置retry策略</strong>：将`server_failure_policy`和`client_failure_policy`设置为`retry`，以最大化同步链路的可用性，避免人工干预。
3. <strong>监控磁盘空间</strong>：KUFL文件会持续增长，建议定期监控磁盘使用率，防止因磁盘满导致同步中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
