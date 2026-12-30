# 金仓数据库生态｜Kingbase FlySync DB2 源端故障恢复实操指南

![文章示意图](https://ewidget.top/media/781f8c3312530a8b78550a9d.png)

本文档面向已采购 <strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，旨在提供一套标准化的故障恢复实操指南。KFS作为独立于数据库运行的数据同步软件，具备在源端数据库故障、网络中断等场景下的自动恢复与数据同步验证能力。本指南聚焦于<strong>停止变更机制、回退次序、恢复确认流程</strong>，通过明确的输入、步骤、输出和核验责任，确保在DB2源端发生故障时，运维人员能快速执行“故障恢复操作卡”，避免数据不一致或同步链路崩溃。

## 操作目标

在异构[数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)链路中，源端数据库（如DB2）或网络环境的稳定性直接决定同步链路的可靠性。本指南的操作目标是：
1. <strong>明确故障场景</strong>：覆盖源端DB2故障、源端DB到KFS网络故障、目标端DB故障等核心场景。
2. <strong>标准化恢复流程</strong>：提供可执行的“故障恢复操作卡”，明确每一步的输入、操作步骤、预期输出及核验责任人。
3. <strong>验证数据一致性</strong>：通过插入测试数据验证KFS在故障恢复后是否能自动重连并同步数据，确保业务连续性。

<strong>适用环境</strong>：
- 源端：DB2数据库（具体版本需结合现场实际确认）
- 同步软件：电科金仓异构数据同步软件[Kingbase](https://www.kingbase.com.cn/news/details_584_22155.html) FlySync（KFS）
- 目标端：金仓数据库KingbaseES或其他目标数据库

## 环境准备

在执行故障恢复操作前，需确保环境满足以下基础条件，并完成前置检查。

### 系统要求与依赖项
- <strong>操作系统</strong>：Linux发行版（如CentOS、RHEL、Ubuntu等），确保内核版本符合KFS安装要求。
- <strong>数据库</strong>：源端DB2实例正常运行，目标端数据库实例正常运行。
- <strong>KFS组件</strong>：KFS服务（Replicator、Extractor等）已安装并配置完成，`flysync.ini`配置文件正确。
- <strong>网络</strong>：源端DB2、源端KFS、目标端KFS、目标端DB之间的网络连通性正常，防火墙策略允许相关端口通信。

### 前置检查清单
1. <strong>网络连接</strong>：确认源端DB2与源端KFS之间、源端KFS与目标端KFS之间、目标端KFS与目标端DB之间的网络连通性。
2. <strong>权限检查</strong>：确认执行KFS恢复操作的用户（如`kfs_user`）具有足够的权限，包括执行数据库启停命令（如`srvctl`）、修改防火墙规则（如`iptables`）的权限。
3. <strong>进程状态</strong>：检查KFS各服务进程状态，确保无僵尸进程或异常占用资源的情况。
4. <strong>日志备份</strong>：建议在执行恢复操作前，备份当前KFS日志文件（如`fsrepsvc.log`、`replicator-user.log`），以便故障排查。

## 恢复演练操作卡

本章节提供三种典型故障场景的标准化恢复操作卡，明确输入、步骤、输出和核验责任。

### 场景一：源端 DB2 故障恢复

当源端DB2数据库发生故障（如宕机、实例崩溃）时，KFS需等待DB恢复后自动重连并同步数据。

| 项目 | 内容 |
| :--- | :--- |
| <strong>输入</strong> | 1. 源端DB2实例名（如`rac12c`）；2. 源端KFS主机信息（确认KFS为主节点）；3. 数据库启停命令（如`srvctl`） |
| <strong>步骤</strong> | 1. <strong>停止DB</strong>：在源端虚拟机执行 `srvctl stop database -d <实例名>`；2. <strong>等待恢复</strong>：执行 `sleep 300`（等待5分钟，模拟DB恢复时间，实际根据故障情况调整）；3. <strong>启动DB</strong>：执行 `srvctl start database -d <实例名>`；4. <strong>观察KFS</strong>：KFS在DB恢复后应自动尝试重连 |
| <strong>输出</strong> | 1. DB2实例成功启动；2. KFS自动连接数据库；3. 故障期间（若配置允许）或恢复后插入的数据同步至目标端 |
| <strong>核验责任</strong> | <strong>DBA</strong>：确认DB2实例状态为`OPEN`；<strong>运维工程师</strong>：检查KFS日志，确认`state: ONLINE` |

<strong>验证方法</strong>：
在源端DB2中插入1条测试数据，观察目标端是否同步成功。若目标端出现该数据，则验证通过。

### 场景二：源端 DB 到 KFS 网络故障恢复

当源端DB到源端KFS之间的网络中断时，KFS无法获取源端数据，需模拟网络阻断与恢复，验证链路连通性。

| 项目 | 内容 |
| :--- | :--- |
| <strong>输入</strong> | 1. 源端DB的IP地址（来自`flysync.ini`中`replication-host`）；2. 源端KFS主机信息（确认KFS为主节点）；3. 防火墙命令（如`iptables`） |
| <strong>步骤</strong> | 1. <strong>阻断网络</strong>：在源端虚拟机使用`root`执行 `iptables -I INPUT -s <源端DB IP> -j DROP`；2. <strong>等待中断</strong>：执行 `sleep 300`；3. <strong>恢复网络</strong>：执行 `iptables -D INPUT -s <源端DB IP> -j DROP`；4. <strong>观察KFS</strong>：KFS应检测到网络恢复并自动重连DB |
| <strong>输出</strong> | 1. 源端DB到KFS的网络连通性恢复；2. KFS自动连接源端DB；3. 同步链路继续运行 |
| <strong>核验责任</strong> | <strong>运维工程师</strong>：检查`iptables`规则是否清除；<strong>运维工程师</strong>：检查KFS日志，确认`state: ONLINE` |

<strong>验证方法</strong>：
在源端DB中插入1条测试数据，观察目标端是否同步成功。若目标端出现该数据，则验证通过。

### 场景三：目标端 DB 故障恢复

当目标端数据库发生故障时，KFS需等待目标端DB恢复后自动重连并同步数据。

| 项目 | 内容 |
| :--- | :--- |
| <strong>输入</strong> | 1. 目标端DB实例信息；2. 目标端KFS主机信息；3. 目标端DB启停命令 |
| <strong>步骤</strong> | 1. <strong>停止DB</strong>：在目标端执行目标端DB的停止命令；2. <strong>等待恢复</strong>：执行 `sleep 300`；3. <strong>启动DB</strong>：在目标端执行目标端DB的启动命令；4. <strong>观察KFS</strong>：KFS在目标端DB恢复后应自动重连 |
| <strong>输出</strong> | 1. 目标端DB实例成功启动；2. KFS自动连接目标端DB；3. 源端插入的数据同步至目标端 |
| <strong>核验责任</strong> | <strong>DBA</strong>：确认目标端DB实例状态为`OPEN`；<strong>运维工程师</strong>：检查KFS日志，确认`state: ONLINE` |

<strong>验证方法</strong>：
在源端插入1条测试数据，观察目标端是否同步成功。若目标端出现该数据，则验证通过。

## 停止变更与回退机制

在故障恢复过程中，<strong>停止变更</strong>与<strong>回退</strong>是防止数据脏读或重复的关键步骤。

### 触发停止变更的条件判定
当出现以下情况时，应立即触发停止变更机制：
1. <strong>源端DB宕机</strong>：源端数据库实例无法启动或处于崩溃状态。
2. <strong>源端DB到KFS网络中断</strong>：源端DB与KFS之间的网络连接断开，且无法在预期时间内恢复。
3. <strong>目标端DB故障</strong>：目标端数据库实例无法启动或处于崩溃状态。
4. <strong>KFS服务异常</strong>：KFS服务进程出现严重错误，无法自动恢复。

### 回退次序推演
正确的回退次序是：<strong>应用程序 -> KFS -> 数据库</strong>。
1. <strong>停止应用程序</strong>：首先停止所有向源端DB写入数据的应用程序，防止在故障恢复期间产生新的脏数据或重复数据。
2. <strong>停止KFS</strong>：在应用程序停止后，停止KFS服务，确保KFS不再尝试连接源端或目标端数据库。
3. <strong>修复故障</strong>：执行数据库启停或网络恢复操作。
4. <strong>启动KFS</strong>：在数据库和网络恢复正常后，启动KFS服务。
5. <strong>启动应用程序</strong>：确认KFS同步链路正常运行后，重新启动应用程序。

### 恢复确认标准
1. <strong>KFS状态</strong>：KFS服务状态为`state: ONLINE`，且`appliedLastSeqno`持续增长。
2. <strong>数据一致性</strong>：在源端插入测试数据后，目标端能同步到该数据，且数据内容一致。
3. <strong>日志无报错</strong>：KFS日志（`fsrepsvc.log`、`replicator-user.log`）中无严重错误日志。

## 验证测试

故障恢复后，必须通过验证测试确认同步链路恢复正常。

### 连接性验证
1. <strong>源端DB到KFS</strong>：在源端KFS主机上，使用`ping`或`telnet`命令测试与源端DB的网络连通性。
2. <strong>目标端DB到KFS</strong>：在目标端KFS主机上，使用`ping`或`telnet`命令测试与目标端DB的网络连通性。
3. <strong>KFS服务状态</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态为`state: ONLINE`。

### 数据一致性验证
1. <strong>插入测试数据</strong>：在源端DB中插入1条测试数据（如`INSERT INTO test_table VALUES (1, 'test');`）。
2. <strong>等待同步</strong>：等待KFS同步该数据（通常几秒到几分钟，取决于数据量和网络状况）。
3. <strong>检查目标端</strong>：在目标端DB中查询`test_table`，确认测试数据已同步。
4. <strong>检查日志</strong>：检查KFS日志，确认同步过程无报错。

## 常见问题

### Q：当源端 DB2 数据库宕机时，KFS 同步任务会自动停止吗？恢复 DB 后 KFS 能自动恢复同步吗？
A：当源端DB2宕机时，KFS的Extractor组件会因无法连接数据库而进入`OFFLINE`或`ERROR`状态。当DB2恢复后，KFS会根据配置的重试机制（如`repl_auto_recovery_max_attempts`）自动尝试重连。若重连成功，KFS状态将恢复为`state: ONLINE`，并继续同步数据。

### Q：在源端 DB 到 KFS 的网络中断期间，如何模拟和验证网络恢复后的链路连通性？
A：可以使用`iptables`命令模拟网络中断：`iptables -I INPUT -s <源端DB IP> -j DROP`。恢复网络后，执行`iptables -D INPUT -s <源端DB IP> -j DROP`。验证连通性可通过`ping`或`telnet`命令，并观察KFS日志中是否出现重连成功的记录。

### Q：故障恢复后，如何验证故障期间插入的数据是否已经同步到目标端？
A：在源端DB中插入一条测试数据（如`INSERT INTO test_table VALUES (1, 'test');`），等待KFS同步后，在目标端DB中查询该数据。若目标端存在该数据，则验证通过。同时，检查KFS日志中的`appliedLastSeqno`是否增长，确认数据已应用。

### Q：如果源端 KFS 主机发生故障，恢复主机后需要执行哪些命令来重启同步服务？
A：若源端KFS主机故障，恢复主机后，需先检查`flysync.ini`配置是否正确，然后执行 `fspm validate` 校验配置，再执行 `fspm install` 安装服务，最后执行 `replicator start` 启动同步服务。可通过 `fsrepctl services` 确认服务状态为`state: ONLINE`。

### Q：在回退操作中，应该先停止应用程序还是先停止 KFS 服务？为什么？
A：应先停止应用程序，再停止KFS服务。因为应用程序是数据的源头，先停止应用程序可以防止在故障恢复期间产生新的脏数据或重复数据。若先停止KFS，应用程序可能继续写入数据，导致数据不一致。

## 最佳实践

### 💡 建议：定期演练恢复流程
<strong>为什么这样做更好</strong>：定期演练故障恢复流程可以确保运维团队熟悉操作步骤，缩短故障恢复时间，减少人为错误。建议每季度至少进行一次故障恢复演练，包括源端DB故障、网络故障等场景。

### 💡 建议：监控告警配置建议
<strong>为什么这样做更好</strong>：配置KFS和数据库的监控告警，可以及时发现故障，缩短故障发现时间。建议监控KFS服务状态（`state: ONLINE/OFFLINE/ERROR`）、同步延迟（`appliedLatency`）、数据库实例状态等关键指标。当指标异常时，及时触发告警通知运维团队。

### 💡 建议：备份配置文件与日志
<strong>为什么这样做更好</strong>：备份`flysync.ini`配置文件和KFS日志文件，可以在故障恢复后快速定位问题，并用于故障复盘。建议定期备份配置文件，并在每次重大变更前后备份日志文件。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
