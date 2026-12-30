# 金仓数据库生态｜Kingbase FlySync HA故障恢复演练操作卡

![文章示意图](https://ewidget.top/media/563aab0b4896026bc8458283.png)

## 1. 操作目标与适用范围

### 1.1 恢复演练目的
本操作卡旨在为电科金仓异构[数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)软件Kingbase FlySync（简称KFS）运维团队和DBA提供标准化的HA集群故障恢复演练流程。通过模拟真实故障场景，验证HA集群的自动恢复能力及人工介入的有效性，确保在真实故障发生时，团队能按照既定步骤快速恢复业务，最小化数据丢失和停机时间。

### 1.2 适用场景
- <strong>源端故障</strong>：源端KFS主机宕机、源端数据库实例异常、源端网络中断。
- <strong>目标端故障</strong>：目标端KFS主机宕机、目标端数据库实例异常、目标端网络中断。
- <strong>网络分区</strong>：源端与目标端之间网络连通性中断或严重延迟。

<strong>注意</strong>：本操作卡不适用于硬件底层故障（如磁盘物理损坏）的硬件更换流程，仅聚焦于软件层和服务层的恢复。

## 2. 环境准备与前置检查

### 2.1 故障模拟环境要求
- <strong>测试环境</strong>：建议先在非生产环境（Staging）进行演练，确保演练脚本和命令经过验证。
- <strong>监控工具</strong>：确保KFS监控面板（Dashboard）或命令行监控工具（如`sys_monitor.sh`）正常运行，能够实时显示同步延迟、队列长度等指标。
- <strong>权限准备</strong>：执行恢复操作的用户需具备KFS安装目录的读写权限及系统root权限（用于网络操作）。

### 2.2 监控指标基线
在演练前，需明确以下基线，作为判断是否触发“停止变更并回退”的依据：
- <strong>同步延迟阈值</strong>：建议设置为业务容忍的最大秒数（例如：60秒）。若延迟持续超过此值，视为异常。
- <strong>错误率阈值</strong>：若连续N次同步失败（如N=5），且错误类型为非网络类（如数据冲突），需立即介入。
- <strong>网络丢包率</strong>：若网络丢包率超过5%或延迟超过200ms，可能影响同步稳定性，需评估是否暂停。

## 3. 故障恢复演练操作卡

以下操作卡分为三个场景，请根据实际故障类型选择执行。<strong>所有操作前请务必确认当前KFS状态。</strong>

### 3.1 场景一：源端KFS主机/数据库故障恢复

| 步骤 | 操作内容 | 命令/操作示例 | 预期结果 | 责任人 | 核验方法 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>S1</strong> | <strong>停止变更</strong>；防止故障期间数据不一致扩散 | `./fsha stop` | KFS进程停止，日志显示"Stopped successfully" | 运维工程师 | 检查进程状态 `ps -ef | grep kfs` |
| <strong>S2</strong> | <strong>恢复源端数据库</strong>；确保数据源可用 | 执行数据库启动命令；*(注：依据实际数据库类型，如KingbaseES: `kes_ctl start`)* | 数据库实例状态为`Running`，可本地连接 | DBA | 执行 `kes_ctl status` 或SQL连接测试 |
| <strong>S3</strong> | <strong>恢复网络</strong>；若为网络故障，需恢复连通性 | 恢复iptables规则；`iptables -F` (谨慎使用) | 网络连通性测试通过 | 运维工程师 | `ping` 目标端IP，`telnet` 端口 |
| <strong>S4</strong> | <strong>重启KFS源端</strong> | `./fsha start` | KFS进程启动，日志显示"Started successfully" | 运维工程师 | 检查进程状态 |
| <strong>S5</strong> | <strong>检查同步状态</strong> | `sys_monitor.sh status` | 状态显示`Active`，延迟开始增长 | DBA | 观察监控面板延迟曲线 |

### 3.2 场景二：目标端KFS主机/数据库故障恢复

| 步骤 | 操作内容 | 命令/操作示例 | 预期结果 | 责任人 | 核验方法 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>S1</strong> | <strong>确认源端状态</strong>；源端通常会自动重试或暂停 | 检查源端日志 | 源端显示`Waiting`或`Retrying` | 运维工程师 | 查看源端KFS日志 |
| <strong>S2</strong> | <strong>恢复目标端数据库</strong>；确保数据接收方可用 | 执行数据库启动命令；*(注：依据实际数据库类型)* | 数据库实例状态为`Running` | DBA | 执行 `kes_ctl status` |
| <strong>S3</strong> | <strong>恢复网络</strong> | 恢复网络连通性 | 源端能ping通目标端 | 运维工程师 | `ping` 目标端IP |
| <strong>S4</strong> | <strong>重启KFS目标端</strong> | `./fsha start` | KFS进程启动，开始连接源端 | 运维工程师 | 检查进程状态 |
| <strong>S5</strong> | <strong>检查同步状态</strong> | `sys_monitor.sh status` | 状态显示`Active`，数据开始同步 | DBA | 观察监控面板延迟曲线 |

### 3.3 场景三：网络分区与中断恢复

| 步骤 | 操作内容 | 命令/操作示例 | 预期结果 | 责任人 | 核验方法 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>S1</strong> | <strong>模拟/确认网络故障</strong> | `iptables -A OUTPUT -p tcp --dport <KFS_PORT> -j DROP` | 两端无法通信 | 运维工程师 | `telnet` 端口不通 |
| <strong>S2</strong> | <strong>观察KFS反应</strong> | 查看KFS日志 | KFS显示`Connection Lost`，进入重试或暂停状态 | DBA | 查看日志 `tail -f kfs.log` |
| <strong>S3</strong> | <strong>恢复网络</strong> | 清除iptables规则；`iptables -D OUTPUT ...` | 两端恢复通信 | 运维工程师 | `ping` 和 `telnet` 通 |
| <strong>S4</strong> | <strong>检查自动恢复</strong> | `sys_monitor.sh status` | 若HA配置正确，KFS应自动重连并恢复同步 | DBA | 确认状态变为`Active` |
| <strong>S5</strong> | <strong>人工介入（若自动恢复失败）</strong> | 执行`./fsha stop`后`./fsha start` | 进程重启后成功连接 | 运维工程师 | 确认进程运行且日志无报错 |

## 4. 验证测试与责任核验

### 4.1 数据一致性校验方法
恢复完成后，必须验证源端和目标端数据的一致性，防止数据丢失或重复。
- <strong>方法一（监控工具）</strong>：使用KFS提供的监控脚本或界面，查看“Sync LSN”或“Checkpoint”是否一致。
- <strong>方法二（SQL比对）</strong>：
    1. 在源端和目标端分别执行关键表的计数查询：`SELECT COUNT(*) FROM critical_table;`
    2. 比对结果是否一致。
    3. 对于增量同步场景，比对故障时间点前后的数据差异。

### 4.2 业务连通性测试
- <strong>应用层测试</strong>：由业务方执行核心交易流程，确认数据能正常写入源端并实时反映在目标端（如报表系统）。
- <strong>延迟测试</strong>：在源端插入一条测试数据，记录插入时间，在目标端查询该数据出现的时间，计算实际同步延迟，确认是否在SLA范围内。

### 4.3 恢复确认签字项
演练或真实故障恢复后，需填写以下确认项，作为闭环依据：
- [ ] <strong>基础设施恢复</strong>：数据库、KFS进程、网络状态正常。（责任人：运维/DBA）
- [ ] <strong>数据一致性</strong>：关键表数据比对无误，无重复/丢失记录。（责任人：DBA）
- [ ] <strong>业务可用性</strong>：核心交易测试通过，延迟符合预期。（责任人：业务方/测试）
- [ ] <strong>监控告警</strong>：相关监控告警已清除，恢复正常监控。（责任人：运维）

## 5. 常见问题与注意事项

### 5.1 自动恢复失败的人工介入
KFS HA集群通常具备自动切换能力。若自动恢复失败（如脑裂、主从状态不一致）：
1. <strong>不要立即重启</strong>：先查看日志，确定失败原因（是网络问题还是数据冲突）。
2. <strong>强制停止</strong>：若进程僵死，使用`./fsha stop`后，再检查进程是否存在，若存在则使用`kill -9`。
3. <strong>手动切换</strong>：参考官方文档中的手动切换命令，确保主备角色正确。

### 5.2 数据冲突处理原则
- <strong>优先保证源端</strong>：在源端数据库故障时，以源端数据为准。
- <strong>目标端追平</strong>：目标端恢复后，KFS会自动重放日志追平数据。若出现冲突（如主键冲突），需检查是否因网络分区导致源端和目标端数据不一致，必要时需人工介入清理冲突数据。

### 5.3 注意事项
- <strong>备份先行</strong>：在进行任何恢复操作前，若条件允许，建议对当前数据库状态进行快照或备份。
- <strong>日志保留</strong>：恢复过程中的日志是排查问题的关键，务必保留故障期间的`kfs.log`和`alert.log`。
- <strong>版本适配</strong>：不同版本的KFS命令可能存在细微差异，操作前请核对当前部署版本的官方文档。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
