# 金仓数据库生态｜Kingbase FlySync高可用故障恢复演练与回退操作指南

![文章示意图](https://ewidget.top/media/0866964df0dab8544f92424b.png)

本文旨在为已采购电科金仓异构[数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份<strong>故障恢复演练与回退操作指南</strong>。本指南聚焦于高可用（HA）环境下的应急处理，明确故障触发条件、标准恢复步骤及责任归属，确保在紧急情况下能快速执行，避免数据不一致或服务长时间中断。

## 1. 操作目标与适用环境

### 1.1 操作目标
本指南的核心目标是建立标准化的故障恢复流程。通过演练，确保运维团队在面对网络中断、主机宕机或数据库故障时，能够按照“先止损，后恢复，再验证”的原则进行操作，<strong>最大限度降低数据同步延迟和业务中断时间</strong>。

### 1.2 适用环境
本指南适用于基于 Kingbase FlySync HA 部署架构的异构数据同步场景，特别是源端与目标端存在主备或集群环境的复杂拓扑。

### 1.3 角色分工
- <strong>运维工程师</strong>：负责执行具体的恢复命令、网络配置修改及服务重启。
- <strong>DBA</strong>：负责恢复后的数据一致性校验、数据库状态确认及同步延迟评估。
- <strong>项目经理/技术负责人</strong>：负责在触发回退条件时做出“停止变更”的最终决策。

## 2. 触发条件：何时需要停止变更并回退

在故障发生时，盲目恢复可能导致数据污染或二次故障。以下场景需果断停止同步并启动回退或暂停流程：

### 2.1 故障监控阈值
- <strong>网络连通性</strong>：源端与目标端之间、KFS 与数据库之间网络中断超过 <strong>5 分钟</strong>。
- <strong>进程状态</strong>：KFS 的 Extractor（抽取）或 Replicator（投递）进程持续报错且无法自动重连。
- <strong>数据延迟</strong>：同步延迟（Latency）持续飙升，且伴随 `appliedLastSeqno` 不增长。

### 2.2 强制停止同步的场景
- <strong>源端数据库长时间宕机</strong>：预计恢复时间较长，继续尝试连接将产生大量无效日志。
- <strong>目标端写入阻塞</strong>：目标端磁盘空间不足或数据库锁表导致写入长时间阻塞。
- <strong>数据逻辑冲突</strong>：监控发现源端与目标端出现不可逆的主键冲突或数据逻辑不一致。

### 2.3 回退决策流程
发现故障 → <strong>暂停 KFS 进程</strong>（防止无效归档） → 排查根因 → 执行恢复 → <strong>DBA 校验数据一致性</strong> → 确认无误后启动同步。

## 3. 故障恢复演练操作卡

> ⚠️ <strong>警告</strong>：以下操作涉及服务重启和网络配置修改，请在低峰期或维护窗口执行，并提前备份关键配置文件（如 `flysync.ini`）。

### 3.1 网络故障恢复

<strong>场景描述</strong>：源/目标端 KFS 之间，或 KFS 与 DB 之间的网络连通性中断。

<strong>操作清单</strong>：

| 故障场景 | 输入/前置条件 | 操作步骤 | 输出/恢复确认 |
| :--- | :--- | :--- | :--- |
| <strong>目标端KFS到源端KFS网络故障</strong> | 目标端虚拟机_1 IP | 1. `iptables -I INPUT -s 源端虚拟机_1的IP -j DROP`；2. `sleep 300`；3. `iptables -D INPUT -s 源端虚拟机_1的IP -j DROP` | 网络连通性恢复 |
| <strong>源端KFS到目标端KFS网络故障</strong> | 目标端虚拟机_1 IP | 1. `iptables -I INPUT -s 目标端虚拟机_1的IP -j DROP`；2. `sleep 300`；3. `iptables -D INPUT -s 目标端虚拟机_1的IP -j DROP` | 网络连通性恢复 |
| <strong>目标端DB到目标端KFS网络故障</strong> | 目标端DB IP (如 DB_HOST) | 1. `iptables -I INPUT -s DB_HOST -j DROP`；2. `sleep 300`；3. `iptables -D INPUT -s DB_HOST -j DROP` | 网络连通性恢复 |
| <strong>源端DB到源端KFS网络故障</strong> | 源端虚拟机_2 IP | 1. `iptables -I INPUT -s 源端虚拟机_2的IP -j DROP`；2. `sleep 300`；3. `iptables -D INPUT -s 源端虚拟机_2的IP -j DROP` | 网络连通性恢复 |

<strong>核验责任</strong>：运维工程师执行命令，网络管理员验证连通性（Ping/Telnet 测试）。

### 3.2 数据库故障恢复

<strong>场景描述</strong>：源端或目标端数据库实例宕机，导致同步链路中断。

<strong>操作清单</strong>：

| 故障场景 | 输入/前置条件 | 操作步骤 | 输出/恢复确认 |
| :--- | :--- | :--- | :--- |
| <strong>源端DB故障</strong> | RAC数据库实例名 (如 rac12c) | 1. `srvctl stop database -d rac12c`；2. `sleep 300`；3. `srvctl start database -d rac12c` | 数据库服务重启成功 |
| <strong>目标端DB故障</strong> | 监控脚本路径 | 1. `sys_monitor.sh stop` (先停止监控)；2. 执行数据库重启操作；3. `sys_monitor.sh start` | 监控服务停止/重置，DB状态正常 |

<strong>核验责任</strong>：DBA 确认数据库可正常连接，运维确认 KFS 进程状态。

### 3.3 主机故障恢复

<strong>场景描述</strong>：运行 KFS 服务的主机宕机或进程僵死。

<strong>操作清单</strong>：

| 故障场景 | 输入/前置条件 | 操作步骤 | 输出/恢复确认 |
| :--- | :--- | :--- | :--- |
| <strong>源端KFS主机故障</strong> | KFS服务状态 | 1. `./fsha stop`；2. 排查主机硬件/系统故障；3. `./fsha start` | KFS服务停止，重启后状态正常 |
| <strong>目标端KFS主机故障</strong> | KFS服务状态 | 1. `./fsha stop`；2. 排查主机硬件/系统故障；3. `./fsha start` | KFS服务停止，重启后状态正常 |

<strong>核验责任</strong>：运维工程师确认进程存活，DBA 验证数据同步延迟归零。

## 4. 恢复后的验证与确认

恢复操作执行后，必须经过严格验证方可视为链路恢复正常。

### 4.1 链路连通性验证
- 检查 KFS 进程状态，确保 Extractor 和 Replicator 均处于 <strong>Running</strong> 状态。
- 查看日志文件（如 `fsrepsvc.log`、`replicator-user.log`），确认无报错日志。
- 使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看 `state: ONLINE`。

### 4.2 数据一致性验证
- 对比源端与目标端的记录数、最新时间戳。
- 使用 KFS 提供的数据比对工具进行抽样比对，确保无数据丢失或重复。
- <strong>关键指标</strong>：`appliedLastSeqno` 持续增长，`appliedLatency` 回落到正常水平（如 <1秒）。

### 4.3 性能基线确认
- 观察同步延迟时间是否稳定在基线范围内。
- 检查目标端数据库 CPU、IO 负载是否恢复正常，无异常锁表现象。

## 5. 常见问题与快速解决方案 (FAQ)

### Q：恢复网络后，KFS进程无法自动重启怎么办？
A：手动执行 `./fsha start`，检查日志中是否有 IP 冲突或配置错误。若配置无误，检查防火墙是否已放行相关端口（如 RMI 11000/11001，KUFL 3112 等）。

### Q：数据库恢复后，KFS提示“连接被拒绝”？
A：检查 KFS 配置文件中的 `replication-host` 和端口是否正确，确保防火墙已放行数据库端口。同时确认数据库监听器（Listener）已正常启动。

### Q：恢复过程中发现数据不一致，如何回退？
A：立即停止 KFS 进程，使用 KFS 提供的数据比对工具或手动补录缺失数据，<strong>严禁强行启动同步</strong>。需评估是否需重新初始化目标端数据。

### Q：主机故障恢复后，KFS服务启动失败？
A：检查主机资源（CPU/内存/磁盘）是否恢复正常，查看 KFS 日志文件定位具体错误码。常见原因包括端口占用、配置文件损坏或权限不足。

### Q：如何确认同步链路已完全正常？
A：连续观察 15-30 分钟，确保 `Process Status` 为 Running，且 `Lag Time`（延迟时间）持续为 0 或极小值，`appliedLastSeqno` 无停滞。

## 6. 最佳实践与注意事项

### 6.1 演练频率
建议每季度进行一次故障恢复演练，确保操作卡的有效性，并验证团队成员对恢复流程的熟悉程度。

### 6.2 日志保留
故障恢复过程中的所有操作命令和日志应保留至少 30 天，便于审计和问题回溯。重点关注 `fsrepsvc.log` 和 `failure_record_file.log`。

### 6.3 配置备份
在执行任何恢复操作前，务必备份 KFS 配置文件（如 `flysync.ini`、`config.properties`）。特别是 HA 配置中的 `nodeId`、`nodeLists` 和 `groupId`，确保与集群拓扑一致。

### 6.4 版本与兼容性
KFS 版本序列与数据库产品相互独立。在进行版本升级或补丁安装前，务必查阅官方发布的兼容性矩阵，<strong>避免将数据库产品的版本号直接套用于 KFS</strong>。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
