# 金仓数据库生态｜Kingbase FlySync恢复演练操作卡：触发条件、回退次序与核验责任

![文章示意图](https://ewidget.top/media/f7028b205652897838e7b5ab.png)

在电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的生产环境中，运维工程师常面临同步中断、KUFL异常或归档数据堆积等挑战。当同步链路因故障停止时，盲目重启往往无法解决深层问题，甚至可能导致数据不一致。本文提供一份标准化的恢复演练操作卡，明确不同故障场景下的触发条件、回退次序及核验责任，帮助DBA和运维人员快速定位并恢复服务。

<strong>本操作卡适用于KFS版本</strong>，涵盖内存溢出、网络抖动、[KUFL](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)损坏及主机故障等典型场景。核心原则是：<strong>短期异常依靠自动恢复，长期异常需人工干预，数据不一致需先校验后处理</strong>。

## 1. 恢复演练前置准备与输入清单

在执行任何恢复操作前，必须确认环境状态并准备好必要的输入参数。错误的输入会导致恢复失败或数据丢失。

### 1.1 环境检查与依赖项

首先，检查KFS服务所在主机的资源状态。重点监控<strong>磁盘空间</strong>，特别是KUFL目录所在分区。若磁盘使用率过高，可能导致KUFL写入失败，进而触发同步暂停。其次，确认源数据库、KFS服务、目标数据库之间的网络连通性。最后，检查KFS授权文件`license.dat`是否过期，授权失效会直接导致服务无法启动或同步停止。

### 1.2 操作输入清单

恢复操作需要以下关键输入信息，请提前记录：
- <strong>服务名</strong>：同步服务的名称，如`mysql_master`或`kes_slave`。
- <strong>KUFL目录路径</strong>：通常为`/home/flysync/replicator/kufl/<service_name>/`，用于清理本地归档文件。
- <strong>配置文件路径</strong>：`flysync.ini`或`replicator.properties`，用于修改故障策略参数。
- <strong>数据库元数据表</strong>：目标端数据库中存储同步断点信息的表，如`flysync_<service_name>.trep_commit_seqno`。

⚠️ <strong>警告</strong>：在执行任何删除文件或修改数据库元数据的操作前，务必对当前配置文件和数据库状态进行备份。

## 2. 故障触发条件与回退次序决策树

根据故障现象，选择对应的恢复路径。错误的回退次序会延长停机时间或导致数据丢失。

### 2.1 场景一：短期异常与自动恢复（内存/网络抖动）

当出现内存溢出或网络短暂中断时，KFS具备自动恢复机制。此时<strong>无需人工干预</strong>，只需调整自动恢复参数即可。

在`flysync.ini`中配置以下参数，以应对网络抖动：
```ini
repl_auto_recovery_max_attempts=100
repl_auto_recovery_delay_interval=10s
repl_auto_recovery_reset_interval=300s
```
- `repl_auto_recovery_max_attempts`：最大重试次数，示例值为100。
- `repl_auto_recovery_delay_interval`：重试间隔，示例值为10秒。
- `repl_auto_recovery_reset_interval`：重置间隔，示例值为300秒。

若短期未运行，仅启动KFS继续工作，系统会自动尝试重连并恢复同步。

### 2.2 场景二：KUFL损坏与归档丢失（需人工干预）

当KUFL文件损坏或源端归档被清理时，自动恢复可能失败。此时需配置重试策略或清理本地KUFL。

源端和目标端的KUFL故障策略配置如下：
- <strong>源端</strong>：`replicator.store.kufl.server_failure_policy=retry`（默认`stop`）。
- <strong>目标端</strong>：`replicator.store.kufl.client_failure_policy=retry`（默认`stop`）。
- <strong>开启校验</strong>：`property=replicator.store.kufl.doChecksum=true`，确保KUFL数据完整性。

若目标端停机多日后启动，源端KUFL文件已被清理，导致无法启动，需执行归档故障恢复流程。

### 2.3 场景三：长期异常与数据推平（需重置）

若长时间未运行导致断点无法续传，或数据不一致严重，需重置KFS。此时需<strong>推平数据</strong>后重新部署或使用数据检验工具检验并推平数据后重置KFS。此操作风险较高，需DBA确认业务允许数据重置。

## 3. 恢复演练操作卡：标准执行步骤

以下针对KUFL归档丢失场景，提供标准化的恢复步骤。此流程适用于目标端KUFL文件丢失或损坏的情况。

### 3.1 KUFL清理与重试策略配置

在执行清理前，确保已配置重试策略。若源端KUFL已清理，需从源端当前第一条KUFL开始同步。

### 3.2 归档故障恢复：断点重置与KUFL清理

请严格按以下步骤操作：

1. <strong>查看源端同步服务第一个seqno、eventId、epoch值</strong>：
   ```bash
   kufl -service <service_name> list -first
   ```
   记录输出的`seqno`、`eventId`和`epoch_number`。

2. <strong>目标端服务下线</strong>：
   ```bash
   fsrepctl -service <service_name> offline
   ```

3. <strong>修改目标端数据库表数据</strong>：
   登录目标端数据库，更新`flysync_<service_name>.trep_commit_seqno`表，将断点重置为源端当前值：
   ```sql
   update flysync_<service_name>.trep_commit_seqno set seqno = <value>;
   update flysync_<service_name>.trep_commit_seqno set eventid = '<value>';
   update flysync_<service_name>.trep_commit_seqno set epoch_number = <value>;
   ```

4. <strong>删除目标端kufl目录下的kufl.data文件</strong>：
   ```bash
   rm -f /home/flysync/replicator/kufl/<service_name>/kufl.data
   ```

5. <strong>启动目标端服务</strong>：
   ```bash
   fsrepctl -service <service_name> online
   ```

6. <strong>查看服务状态</strong>：
   ```bash
   fsrepctl services
   ```

⚠️ <strong>警告</strong>：步骤3中的`<value>`必须替换为步骤1中查询到的实际值。错误的值会导致同步错位或数据丢失。

### 3.3 主机故障与HA切换流程

若源端KFS主机故障，执行HA切换：
```bash
./fsha stop
```
新主节点启动后，KFS会自动从HA配置中指定的源端恢复连接。需检查`ha.KVPrefix`在源端和目标端是否一致，确保HA上下文正确。

## 4. 恢复确认与核验责任

恢复操作完成后，必须进行严格的状态核验和数据一致性检查，确保同步链路正常且数据无误。

### 4.1 服务状态与链路连通性核验

首先检查服务状态：
```bash
fsrepctl services
```
确认输出中对应服务的`state`为`ONLINE`，且无`ERROR`状态。同时，检查日志文件`fsrepsvc.log`和`replicator-user.log`，确认无连接错误或权限错误。

### 4.2 数据一致性校验与责任界定

服务上线后，需进行数据一致性校验：
- <strong>人为写入不一致</strong>：联系客户确认，必要时调整同步策略。
- <strong>工具丢失/数据延迟</strong>：查看日志定位丢失环节，使用数据检验工具进行全量或增量比对。

<strong>核验责任界定</strong>：
- <strong>运维工程师</strong>：负责链路连通性、服务状态（`state: ONLINE`）及日志无报错。
- <strong>DBA</strong>：负责数据一致性最终验收，通过比对源端和目标端关键业务表的记录数及哈希值，确保数据完整。

💡 <strong>建议</strong>：在生产环境执行恢复操作前，建议在测试环境进行演练，熟悉操作流程和核验步骤，以减少生产故障时的停机时间。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
