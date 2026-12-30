# 金仓数据库生态｜Kingbase FlySync KUFL故障恢复与回退实操指南

![文章示意图](https://ewidget.top/media/8cf4cfa783c13f1240e0ac5d.png)

在电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的异构数据同步环境中，KUFL（Kingbase Unified Format Log）文件是保障断点续传和数据一致性的核心组件。当发生源端KUFL清理、目标端文件损坏或HA网络长时间中断时，同步链路可能停滞。此时，运维人员需依据以下操作卡进行故障恢复与回退，以确保数据同步的连续性与准确性。

## 1. 恢复演练操作卡：触发条件与回退次序

在KFS同步过程中，[KUFL](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)机制通过存储抽取的数据操作信息，支持系统中断后的断点续传。当同步链路因异常中断时，需依据明确的触发条件启动回退流程。

### 1.1 停止变更与回退触发条件

当出现以下任一情况时，应立即停止业务变更并触发回退流程，以防止脏数据累积或数据丢失：
1.  <strong>同步停滞</strong>：目标端同步服务长时间处于`Offline`或`Error`状态，且自动恢复机制（`repl_auto_recovery_max_attempts`）耗尽，无法自行恢复。
2.  <strong>数据不一致风险</strong>：源端KUFL文件被意外清理，导致目标端无法解析最新数据，存在数据丢失或重复风险。
3.  <strong>硬件/网络故障</strong>：源端或目标端数据库主机故障，或网络连接中断超过自动恢复配置的时间阈值，导致同步链路无法重建。

### 1.2 故障恢复与回退标准次序

为确保数据安全，恢复操作必须严格遵循以下次序，避免操作顺序错误导致的状态混乱：
1.  <strong>停止采集</strong>：立即停止目标端KFS服务，防止在状态不一致时继续写入导致数据冲突。
2.  <strong>状态隔离</strong>：识别故障点，明确是源端KUFL丢失还是目标端KUFL损坏，以便采取针对性措施。
3.  <strong>序列重置</strong>：从源端获取最新的`seqno`、`eventId`和`epoch`，并同步至目标端数据库，确保同步起点一致。
4.  <strong>文件清理</strong>：删除目标端本地损坏或无效的KUFL文件，释放资源并避免读取错误。
5.  <strong>服务重启</strong>：启动目标端服务，观察日志确认同步链路重建成功。
6.  <strong>一致性验证</strong>：核对源端与目标端数据，确认同步正常且无延迟积压。

## 2. KUFL故障恢复实操步骤

### 2.1 源端KUFL清理后的目标端恢复

当目标端因源端KUFL被清理而无法启动时，需执行以下步骤重置状态，确保同步链路从正确的位置重新开始。

1.  <strong>获取源端序列号</strong>：
    在源端KFS主机执行以下命令，获取第一个事件的序列号、事件ID和纪元值：
    ```bash
    kufl -service <服务名> list -first
    ```
    *预期结果*：输出包含`seqno`、`eventId`和`epoch`的数值，记录这些值用于后续步骤。

2.  <strong>下线目标服务</strong>：
    在目标端KFS主机执行以下命令，停止同步服务，确保在进行状态修改时服务处于离线状态：
    ```bash
    fsrepctl -service <服务名> offline
    ```

3.  <strong>修改目标端数据库表</strong>：
    登录目标端数据库，更新`trep_commit_seqno`表，将`seqno`、`eventid`和`epoch_number`字段修改为步骤1中获取的源端值。
    ⚠️ <strong>警告</strong>：此操作会重置同步起点，务必确保源端值准确无误，否则可能导致数据重复或丢失。

4.  <strong>删除本地KUFL文件</strong>：
    删除目标端服务目录下的损坏KUFL文件，路径示例：
    ```bash
    rm -f /home/flysync/replicator/kufl/<服务名>/kufl.data*
    ```

5.  <strong>启动目标端服务</strong>：
    执行以下命令启动服务，尝试重新建立同步连接：
    ```bash
    fsrepctl -service <服务名> online
    ```

6.  <strong>检查服务状态</strong>：
    ```bash
    fsrepctl services
    ```
    *预期结果*：服务状态显示为`Running`，且无报错信息，同步链路开始重建。

### 2.2 HA网络故障自动恢复配置

对于HA网络故障，KFS支持自动重试恢复。可通过以下配置项调整恢复行为，以适应不同的网络环境：
- `repl_auto_recovery_max_attempts=100`：最大重试次数，默认值可根据实际网络稳定性调整。
- `repl_auto_recovery_delay_interval=10s`：重试间隔，默认值可根据网络恢复速度调整。
- `repl_auto_recovery_reset_interval=300s`：重置间隔，默认值可根据业务容忍度调整。

若需模拟网络故障进行演练，可使用`iptables`命令阻断特定IP流量，例如：
```bash
# 模拟目标端KFS到源端KFS网络故障
iptables -I INPUT -s <源端IP> -j DROP; sleep 300; iptables -D INPUT -s <源端IP> -j DROP
```
故障恢复后，观察服务是否自动重连。若主机级故障，需执行`./fsha stop`停止HA服务，待主机恢复后重新启动。

## 3. 验证测试与核验责任

### 3.1 服务状态与链路验证

恢复操作完成后，需执行以下验证，确保服务状态正常且链路畅通：
1.  <strong>服务状态检查</strong>：
    ```bash
    fsrepctl services
    ```
    *预期结果*：所有服务状态为`Running`，无`Error`或`Stopped`状态，且`appliedLastSeqno`持续增长。

2.  <strong>日志检查</strong>：
    查看KFS日志文件（如`fsrepsvc.log`），确认无`KUFL read error`或`connection refused`等持续报错。

### 3.2 数据一致性核验标准

- <strong>核验责任人</strong>：DBA或测试负责人。
- <strong>核验标准</strong>：
    1.  <strong>行数比对</strong>：关键业务表在源端和目标端的行数一致，确保无数据丢失。
    2.  <strong>校验和比对</strong>：对关键表进行哈希校验，确保内容一致，防止静默数据损坏导致的数据不一致。
    3.  <strong>延迟监控</strong>：同步延迟为0或稳定在可接受范围内，确保实时性达标。

## 4. 常见问题与最佳实践

### 4.1 高频故障快速排查

1.  <strong>KUFL读取失败</strong>：
    -   <strong>现象</strong>：目标端启动失败或同步中断。
    -   <strong>解决</strong>：检查`property=replicator.store.kufl.server_failure_policy`，若为`stop`，需清理KUFL并重置序列；若为`retry`，等待重试完成。

2.  <strong>HA网络超时</strong>：
    -   <strong>现象</strong>：同步延迟激增，服务频繁重启。
    -   <strong>解决</strong>：检查网络连通性，调整`repl_auto_recovery_max_attempts`参数，增加重试次数或间隔。

### 4.2 运维最佳实践建议

1.  <strong>开启校验策略</strong>：
    配置`property=replicator.store.kufl.doChecksum=true`，确保KUFL数据完整性，防止静默数据损坏导致的数据不一致。

2.  <strong>合理配置失败策略</strong>：
    -   源端读取失败策略默认`stop`，适用于对数据一致性要求极高的场景，避免脏数据同步。
    -   目标端读取失败策略默认`retry`，适用于网络波动频繁的场景，提高同步链路的自愈能力。

3.  <strong>定期备份KUFL配置</strong>：
    定期备份`property`配置文件和数据库序列号表，以便在故障时快速恢复，减少人工干预时间。

4.  <strong>监控KUFL文件状态</strong>：
    监控KUFL文件大小和更新频率，异常变化可能预示同步问题，需及时排查。

### Q: 源端KUFL文件被清理后，目标端启动报错怎么办？
A: 需手动重置目标端`trep_commit_seqno`序列号，清理目标端本地KUFL文件，并重启服务。

### Q: 如何判断KUFL文件是否损坏？
A: 开启`replicator.store.kufl.doChecksum=true`校验，若读取失败且重试无效，通常视为损坏。

### Q: HA网络故障时，KFS能否自动恢复？
A: 是的，可通过配置`repl_auto_recovery_max_attempts`和`repl_auto_recovery_delay_interval`实现自动重试恢复。

### Q: 恢复操作后，如何确认数据一致性？
A: 对比源端和目标端关键业务表的数据行数、校验和，并观察同步延迟是否归零。

### Q: 目标端KUFL读取失败策略`stop`和`retry`有什么区别？
A: `stop`会在读取失败时停止服务，等待人工干预；`retry`会持续重试，适用于短暂网络波动场景。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
