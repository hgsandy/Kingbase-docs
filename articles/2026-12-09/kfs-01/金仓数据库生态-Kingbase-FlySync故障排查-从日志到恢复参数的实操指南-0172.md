# 金仓数据库生态｜Kingbase FlySync故障排查：从日志到恢复参数的实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/75b799c7-139e-4ba1-af5b-f66127d8db8b.webp)

本文旨在为DBA和运维工程师提供一套标准化的故障排查与恢复实操指南。通过掌握[日志分析](https://bbs.kingbase.com.cn/knowledge/kes/运维与故障诊断/日志管理/用KingBase日志管理工具快速定位数据库故障并提升运维效率)、状态监控及恢复参数配置，确保<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>在复杂网络或硬件故障下的[高可用](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/troubleshooting/高可用)性。操作前请确认环境符合前置要求，并严格遵循验证步骤。

## 1. 操作目标

### 1.1 适用场景与目标
本指南适用于KFS企业版环境下的同步中断、延迟高及数据不一致问题排查。核心目标是利用内置监控定位故障根因，验证HA切换与断点续传机制，并配置关键恢复参数以保障业务连续性。

### 1.2 前置环境要求
确保源端与目标端网络互通，KFS服务进程处于正常状态。<strong>关键信息</strong>：排查前需确认已获取同步链路的日志下载权限，并掌握恢复参数（如最大尝试次数、重试间隔）的默认值与配置方法。

## 2. 故障监控与日志定位

### 2.1 查看同步链路健康状态与故障统计
KFS提供可视化的故障统计面板，支持查看总故障数、已处理/忽略故障个数及处理率。
1. 登录管控平台，进入“同步监控”页面。
2. 查看目标链路的实时状态，确认 `state` 字段。
3. 检查 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency` 是否在阈值内。
<strong>预期结果</strong>：状态显示为 `state: ONLINE`，且延迟数据正常波动。若显示 `ERROR` 或 `OFFLINE`，需进入下一步排查。

### 2.2 下载与分析同步链路日志
日志是定位具体错误码的唯一依据。KFS支持下载链路级别的详细日志。
1. 在管控平台选择目标链路，点击“下载日志”。
2. 重点分析 `fsrepsvc.log`（服务日志）与 `replicator-user.log`（同步业务日志）。
3. 搜索关键字 `ERROR`、`FAIL` 或 `Exception`。
<strong>预期结果</strong>：日志中应包含具体的错误堆栈或断点信息，如网络超时或数据格式异常。

### 2.3 常见错误码与日志关键字解读
- <strong>网络超时</strong>：日志中出现 `Connection timed out` 或 `Socket timeout`。
- <strong>权限不足</strong>：日志中出现 `Access denied` 或 `Authentication failed`。
- <strong>数据格式错误</strong>：日志中出现 `Data type mismatch` 或 `Parse error`。
<strong>验证方法</strong>：执行日志下载后，应能在文件中找到上述关键字对应的行，并关联到具体的时间戳。

## 3. 典型故障场景排查与恢复实操

### 3.1 场景一：网络闪断后的自动恢复验证
KFS支持网络中断（如iptables DROP）恢复后的自动重连。
1. 模拟网络闪断（如临时添加防火墙规则）。
2. 观察监控面板，状态应短暂变为 `OFFLINE` 或 `ERROR`。
3. 恢复网络后，观察 `appliedLastSeqno` 是否继续增长。
<strong>预期结果</strong>：网络恢复后，KFS应自动重连，无需人工干预，同步任务恢复至 `state: ONLINE`。

### 3.2 场景二：主机故障切换后的断点续传确认
在HA架构下，源端或目标端主机断电或进程被 `kill -9` 时，备用节点应接管服务。
1. 模拟主节点故障（如 `kill -9` 进程）。
2. 确认备用节点状态变为 `state: ONLINE`。
3. 检查同步进度，确认是否从断点处继续，而非从头开始。
<strong>关键信息</strong>：<strong>断点续传</strong>是KFS的核心能力，确保数据不丢失、不重复。验证时需对比故障前后的 `appliedLastSeqno`，确认其连续性。

### 3.3 场景三：同步任务异常停止的手动干预
若自动恢复失败，需手动触发重连。
1. 使用 `fsrepctl services` 查看服务状态。
2. 若状态为 `ERROR`，尝试重启相关服务：`replicator start`。
3. 使用 `fsrepctl wait -state ONLINE -limit 60` 等待服务恢复。
<strong>预期结果</strong>：服务重启后，状态应恢复为 `state: ONLINE`，并开始应用新的数据变更。

## 4. 关键恢复参数配置与验证

### 4.1 自动重启与断点续传参数说明
KFS的恢复能力依赖于 `flysync.ini` 中的HA配置。
- <strong>最大尝试次数</strong>：`repl_auto_recovery_max_attempts`，默认值为30（示例值，具体以配置为准）。
- <strong>重试间隔</strong>：`repl_auto_recovery_delay_interval`，默认值为60s。
- <strong>重置间隔</strong>：`repl_auto_recovery_reset_interval`，默认值为300s。
<strong>⚠️警告</strong>：修改这些参数会影响故障恢复的速度与频率，请根据实际网络稳定性调整。

### 4.2 配置修改后的服务重载与生效验证
1. 修改 `flysync.ini` 中的恢复参数。
2. 执行 `fspm validate` 校验配置合法性。
3. 重启服务使配置生效：`replicator restart`。
<strong>验证方法</strong>：执行 `fsrepctl services`，确认服务状态为 `state: ONLINE`，并观察日志中是否出现新的重试记录。

## 5. 常见问题 (FAQ)

### Q：KFS在源端数据库重启后，同步任务会自动恢复吗？如何确认断点续传已生效？
A：是的，KFS支持数据库重启后的断点续传。确认方法：检查 `appliedLastSeqno` 是否从故障前的值继续增长，而非重置为0。

### Q：当同步链路出现网络中断（如防火墙策略变更）恢复后，KFS多久能自动重连？
A：KFS会自动尝试重连，重连间隔由 `repl_auto_recovery_delay_interval` 控制（默认60s）。网络恢复后，通常在1-2个重试周期内恢复同步。

### Q：如何查看当前同步任务的故障处理率和忽略故障数量？
A：登录KFS管控平台，进入“同步监控”页面，查看故障统计面板中的“已处理故障数”、“忽略故障数”及“故障处理率”。

### Q：主机发生`kill -9`进程级故障后，备用节点接管需要哪些前置条件？
A：前置条件包括：1. HA架构已正确部署（至少2台机器+1个虚拟节点）；2. 备用节点资源充足；3. 网络互通正常。接管后需验证 `state: ONLINE`。

### Q：发现同步延迟突然升高，如何通过日志快速定位是源端归档慢还是目标端应用慢？
A：查看 `replicator-user.log`，若日志中频繁出现 `Wait for source log` 相关提示，则为源端归档慢；若出现 `Apply lag` 或目标端数据库响应超时，则为目标端应用慢。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
