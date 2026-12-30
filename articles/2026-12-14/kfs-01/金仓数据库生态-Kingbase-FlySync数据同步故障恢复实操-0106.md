# 金仓数据库生态｜Kingbase FlySync数据同步故障恢复实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/fffe61eb-d5df-4ffa-8c80-9799fb5081d8.webp)

本文旨在解决电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)在同步过程中因网络抖动、主备切换或进程异常导致的链路中断问题。通过本文，运维工程师将掌握故障恢复的标准操作流程，确保在大多数常见故障场景下实现数据不丢失或可回溯的一致性保障。适用环境为已部署KFS企业版的生产或测试集群，涉及源端数据库、目标端数据库及KFS同步服务节点。

## 环境准备与前置检查

在开始故障恢复操作前，必须确认当前环境处于“可恢复”状态。这包括确认操作系统版本符合KFS部署手册要求（如CentOS 7/8或Ubuntu 20.04等），以及确保KFS服务依赖的Java环境和数据库驱动版本匹配。

<strong>步骤1：检查KFS进程状态</strong>
执行以下命令检查KFS相关进程是否存活：
```bash
ps -ef | grep kfs
```
预期结果：应看到`replicator`、`extractor`等核心进程处于运行状态。若进程消失，说明发生了软件故障，需进入后续恢复步骤。

<strong>步骤2：验证基础连接</strong>
使用数据库客户端工具分别测试源端和目标端数据库的连接连通性。确保网络策略（如防火墙、安全组）允许KFS节点与数据库节点之间的通信。

<strong>步骤3：检查网络连通性</strong>
特别是当怀疑网络闪断时，需从KFS节点ping通源端和目标端的数据库IP及端口。若网络已恢复，继续下一步；若仍不通，需先解决网络层问题。

## 核心配置回顾：故障恢复机制详解

KFS企业版内置了强大的故障恢复机制，包括断点续传、自动重连及故障监控。理解这些机制的配置是快速恢复的关键。

<strong>关键配置1：自动重连与容错</strong>
KFS支持连接数据源失败时自动重连，默认重试次数为5次。此机制在源端DB到源端KFS、目标端DB到目标端KFS等链路发生短暂中断时自动生效。

<strong>关键配置2：断点续传机制</strong>
KFS企业版支持数据库重启后的断点续传、主备集群切换后的断点续传，以及同步软件故障自动恢复后的断点续传。
- <strong>适用场景</strong>：源端DB重启、目标端DB重启、同步软件故障。
- <strong>前提条件</strong>：确保事务日志（Transaction Log）或归档日志保留完整，以支持断点定位。若日志被清理，可能导致无法续传。

<strong>关键配置3：故障监控配置</strong>
KFS支持查看系统故障信息，包括总故障数量、已处理/忽略故障个数及故障处理率。运维人员可通过KFS管理控制台或命令行工具查看这些统计信息，并下载同步链路的日志和故障记录进行详细分析。

## 故障恢复实操步骤

以下场景模拟了常见的故障恢复过程。请根据实际故障类型选择对应步骤。

### 场景1：网络故障恢复验证

网络闪断是常见故障。KFS具备在网络恢复后自动重连并继续同步的能力。

<strong>操作步骤：</strong>
1. <strong>模拟故障</strong>：在源KFS和目标KFS之间使用`iptables`阻断特定端口，模拟网络中断。
2. <strong>观察现象</strong>：同步暂停，KFS日志中应出现连接错误，故障监控界面显示连接错误。
3. <strong>恢复故障</strong>：移除`iptables`规则，恢复网络连通。
4. <strong>验证恢复</strong>：观察KFS是否自动重连并继续同步。

<strong>验证方法：</strong>
- 检查KFS日志（如`replicator-user.log`），确认出现“Reconnecting...”及“Connected successfully”字样。
- 对比源端和目标端的最新LSN/SCN/时间戳，确认同步进度正在追赶，`appliedLastSeqno`持续增长。

### 场景2：主备切换故障恢复验证

数据库主备切换时，KFS需自动感知新主库地址并重新建立连接。

<strong>操作步骤：</strong>
1. <strong>模拟切换</strong>：在源端数据库执行主备切换操作。
2. <strong>观察KFS反应</strong>：KFS应检测到原主库连接断开，并尝试重连。
3. <strong>配置更新</strong>：若KFS配置中使用了VIP或监听器，通常可自动指向新主库；若使用固定IP，需手动更新`flysync.ini`中的`replication-host`。

<strong>验证方法：</strong>
- 确认KFS连接信息已指向新的主库IP/端口。
- 检查同步链路状态，确保其恢复为“Running”或`state: ONLINE`。
- 对于SQLServer Always On故障切换，KFS支持解析不丢数，需确保KFS连接配置支持VIP或监听器切换。

### 场景3：进程异常恢复验证

当KFS进程因内存溢出或其他原因异常退出时，需手动重启服务。

<strong>操作步骤：</strong>
1. <strong>停止服务</strong>：若进程未完全退出，执行`replicator stop`或`fsrepctl services`停止相关服务。
2. <strong>重新启动</strong>：执行`replicator start`启动KFS服务。
3. <strong>检查状态</strong>：使用`fsrepctl services`或`fsrepctl -service <服务名> status`查看状态，确认`state: ONLINE`。

<strong>验证方法：</strong>
- 确认服务启动成功。
- 检查断点续传日志，确认从断点处继续同步，无数据丢失或重复。
- 观察`appliedLatency`，确认延迟逐渐降低至正常水平。

## 常见问题 (FAQ)

### Q：KFS同步中断后，多久能自动恢复？
A：取决于网络恢复时间和KFS的重试机制（默认5次）。若自动重连失败，需检查配置或手动干预。具体恢复时间受网络质量和重试间隔影响，无固定RTO数值。

### Q：断点续传是否保证数据绝对一致？
A：KFS支持断点续传，但在极端故障场景下，建议结合业务层校验或定期全量校验确保一致性。

### Q：网络闪断导致的数据重复如何处理？
A：KFS设计旨在避免重复，但若发生主备切换等复杂故障，需关注日志中的“Duplicate Key”错误，并根据业务幂等性设计处理。

### Q：如何查看具体的故障记录和日志？
A：通过KFS监控界面查看故障统计，或下载同步链路日志（如`fsrepsvc.log`、`failure_record_file.log`）和故障记录文件进行详细分析。

### Q：SQLServer Always On切换后，KFS是否需要额外配置？
A：KFS支持SQLServer Always On故障切换时解析不丢数，通常需确保KFS连接配置支持VIP或监听器切换，具体需参考SQLServer集成文档。

## 最佳实践

- <strong>定期演练</strong>：定期模拟网络中断和主备切换，验证KFS的自动恢复能力，确保运维团队熟悉恢复流程。
- <strong>日志监控</strong>：建立对KFS故障日志的监控告警，及时发现并处理潜在问题，避免故障累积。
- <strong>配置备份</strong>：定期备份KFS配置文件（如`flysync.ini`），以便在故障恢复后快速恢复配置，减少人工配置错误。
- <strong>数据校验</strong>：在重大故障恢复后，建议进行一次关键业务数据的全量校验，确保数据一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
