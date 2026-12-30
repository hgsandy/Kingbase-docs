# 金仓数据库生态｜数据集成故障自愈：Kingbase FlySync企业版实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8c664c5b-6ba0-42ac-ad03-c1bd8d48afa0.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，如何在生产环境中配置和验证KFS企业版的故障自愈能力。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，其核心价值在于确保异构数据源到目标端的数据实时、准确同步。本指南将聚焦于同步链路中常见的进程宕机、网络中断及数据库主备切换等场景，演示KFS如何实现自动恢复与断点续传，确保数据零丢失。

适用环境：Kingbase FlySync企业版，部署于Linux操作系统，源端与目标端为异构关系型数据库。

## 1. 操作目标

在数据同步链路中，网络抖动、主机故障或数据库重启是不可避免的运维常态。本操作的目标是确认KFS企业版具备以下核心自愈能力：

1.  <strong>同步软件故障自动恢复</strong>：当KFS进程异常退出（如被kill -9或OOM）时，服务能自动重启并恢复同步任务。
2.  <strong>断点续传机制</strong>：在软件重启、数据库重启或主备切换后，KFS能从断点位置继续同步，而非全量重传，确保数据一致性。
3.  <strong>HA高可用切换</strong>：在HA部署场景下，源端或目标端主机故障时，KFS能自动切换至备用节点继续运行。
4.  <strong>网络与数据库故障自愈</strong>：网络链路恢复或数据库重启后，KFS能自动重连并补传故障期间产生的数据。

## 2. 环境准备与前置检查

在执行故障自愈验证前，需确保KFS服务已正确安装并运行。

1.  <strong>安装与初始化</strong>：
    解压安装包，配置 `flysync.ini`，执行 `fspm validate` 校验配置，随后执行 `fspm install` 安装服务。复制 `license.dat` 至安装目录。

    ```bash
    # 示例：启动KFS服务
    replicator start
    ```

2.  <strong>状态检查</strong>：
    使用 `fsrepctl` 命令检查服务状态，确保所有服务处于 `ONLINE` 状态。

    ```bash
    fsrepctl services
    # 预期输出：state: ONLINE
    ```

    ⚠️ <strong>警告</strong>：在生产环境执行任何服务停止或重启操作前，请确保已通知业务方，并确认有备份策略。

3.  <strong>前置检查清单</strong>：
    - 确认源端与目标端数据库连通性正常。
    - 确认KFS服务进程运行正常，端口（如RMI端口11000、KUFL端口3112等）未被占用。
    - 确认HA集群节点在线数量满足半数以上要求（至少2台机器+1个虚拟节点）。

## 3. 故障自愈机制原理与关键配置

KFS企业版的故障自愈依赖于连接重试机制、断点续传日志以及HA集群的仲裁机制。

### 3.1 连接重试与断点续传机制

KFS在连接数据源失败时，支持自动重连。<strong>默认重试次数为5次</strong>。这一机制确保了在网络短暂抖动或数据库瞬间不可用时，同步任务不会立即失败。

在 `flysync.ini` 配置文件中，通过 `repl_auto_recovery_max_attempts` 等参数控制恢复行为。

```ini
[defaults]
# 示例配置，具体数值需根据实际版本确认
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

-   <strong>断点续传原理</strong>：KFS通过记录同步位点（Sequence Number）实现断点续传。当服务恢复时，它会读取最新的位点，从该位置继续拉取数据，避免重复同步。
-   <strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务恢复至在线状态，观察日志中是否有位点接续的记录。

### 3.2 HA高可用环境下的自动切换

在HA部署场景下，KFS支持源端和目标端的自动切换。当源端KFS主机发生故障（如进程被kill -9、主机断电）时，KFS会自动切换至备用虚拟机继续运行。

<strong>HA配置关键项</strong>：
-   `repl_ha_local_cluster_server_lists`：目标端集群成员列表。
-   `repl_ha_master_cluster_server_lists`：源端集群成员列表。
-   `nodeId` 和 `nodeLists`：在 `config.properties` 中配置，需与 `flysync.ini` 中的HA列表保持一致。

⚠️ <strong>警告</strong>：HA切换时，需确保未达到半数节点在线时不会发生切换，避免脑裂。配置时需严格核对节点数量与在线状态。

## 4. 故障场景模拟与自愈验证

以下场景模拟旨在验证KFS在不同故障下的自愈能力。

### 4.1 进程/服务故障自愈验证

1.  <strong>模拟故障</strong>：在源端KFS服务器上，强制杀死KFS进程。
    ```bash
    kill -9 <pid>
    ```
2.  <strong>观察恢复</strong>：
    -   若配置了守护进程或自启动脚本，KFS进程应自动重启。
    -   执行 `fsrepctl services`，观察状态是否从 `OFFLINE` 变为 `ONLINE`。
3.  <strong>验证数据一致性</strong>：
    -   检查同步日志，确认是否有断点续传的记录。
    -   比对源端与目标端的数据行数，确认无丢失或重复。

### 4.2 网络中断恢复验证

1.  <strong>模拟故障</strong>：在源端DB到源端KFS、目标端DB到目标端KFS等网络链路上模拟中断（如iptables DROP规则）。
2.  <strong>恢复网络</strong>：移除阻断规则，恢复网络连通性。
3.  <strong>观察恢复</strong>：
    -   KFS应自动检测到网络恢复，并重新建立与数据库的连接。
    -   <strong>关键验证</strong>：检查故障期间插入的数据是否被同步至目标端。KFS能自动连接数据库并将故障期间插入的数据同步至目标端，确保数据不丢失。

### 4.3 数据库主备切换验证

1.  <strong>模拟故障</strong>：在源端数据库执行主备切换操作。
2.  <strong>观察恢复</strong>：
    -   KFS检测到数据库连接断开，触发重试机制。
    -   连接新主库后，KFS应自动恢复同步。
3.  <strong>验证数据一致性</strong>：
    -   确认同步位点在新主库上正确接续。
    -   检查目标端数据是否与源端新主库数据一致。

## 5. 常见问题与排查

### Q：KFS在数据库重启后，同步任务会自动恢复吗？需要手动干预吗？
A：是的，KFS支持数据库重启后的断点续传。重启后，KFS会自动重连数据库并从断点继续同步，无需手动干预。

### Q：网络中断恢复后，KFS会重复发送数据还是从断点继续？
A：KFS会从断点继续同步，不会重复发送数据。这是通过记录同步位点实现的。

### Q：在HA集群中，如果主节点KFS进程被强制杀死，备用节点多久能接管？
A：接管时间取决于HA配置的检测间隔和重试次数。通常会在几秒到几十秒内完成切换，具体取决于网络状况和节点响应速度。

### Q：连接数据库失败时，KFS的重试策略是怎样的？
A：默认重试次数为5次。可通过配置 `repl_auto_recovery_max_attempts` 等参数调整重试行为。

### Q：标准版是否支持企业版那样的故障自动恢复和断点续传功能？
A：故障自愈和断点续传是KFS企业版的特性。标准版的功能可能有所限制，具体差异建议联系厂商确认。

## 6. 最佳实践建议

💡 <strong>建议</strong>：在生产环境中，建议启用HA部署以增强KFS的高可用性。HA至少需要2台机器加1个可ping通的虚拟节点，未达半数节点在线不切换，这能有效避免脑裂和数据不一致。

💡 <strong>建议</strong>：定期监控KFS的同步延迟（`appliedLatency`）和位点增长（`appliedLastSeqno`）。在故障恢复过程中，关注同步延迟是否迅速回落至正常水平，以评估自愈效果。

💡 <strong>建议</strong>：在配置HA时，确保 `flysync.ini` 中的HA列表与 `config.properties` 中的 `nodeLists` 完全一致，避免因配置不一致导致的切换失败。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
