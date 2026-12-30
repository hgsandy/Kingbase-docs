# 金仓数据库生态｜Kingbase FlySync数据复制故障处理与断点续传指南

![文章示意图](https://ewidget.top/media/060e944c135158ea5ca86497.png)

本文旨在指导已采购 <strong>电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在同步链路中断、数据源不可用或节点故障等场景下，快速排查并恢复同步任务。本文基于 KFS 企业版及高可用（HA）部署模式，重点讲解如何验证<strong>断点续传</strong>机制、处理连接故障以及利用可视化平台进行故障审计，确保数据在复杂网络或硬件波动下不丢失。

## 1. 环境准备与前置检查

在开始故障处理前，必须确认基础环境的连通性。KFS 依赖稳定的源端与目标端数据库连接，任何网络闪断或数据库重启都可能导致同步任务暂停。

<strong>预期结果</strong>：源端数据库处于运行状态，KFS 服务进程正常，管控平台可访问。

1.  <strong>检查 KFS 服务状态</strong>
    登录 KFS 服务器，使用 `fsrepctl services` 命令查看各服务组件状态。
    ```bash
    # 查看服务状态，预期输出中关键服务 state 应为 ONLINE
    fsrepctl services
    ```
    ⚠️ <strong>注意</strong>：若发现服务状态为 `OFFLINE` 或 `ERROR`，请勿直接重启，先检查日志定位原因。

2.  <strong>检查源端数据库归档</strong>
    确认源端数据库（如多种主流关系型数据库）的归档日志（Archive Log/WAL）是否完整且可访问。若归档缺失，断点续传将无法定位起始位点。

3.  <strong>验证管控平台连接</strong>
    确保管控平台与服务中心之间的网络通畅。若使用自定义端口，请检查防火墙规则是否放行。

## 2. 常见故障场景与恢复操作

### 2.1 连接失败与自动重连机制

<strong>现象</strong>：同步任务报错“连接数据源失败”或“Network timeout”。

<strong>操作指南</strong>：
KFS 内置了连接容错机制。当检测到数据源连接断开时，<strong>无需人工干预</strong>，系统会自动尝试重连。

1.  <strong>确认重连配置</strong>
    在 `flysync.ini` 配置文件中，默认已启用自动重连机制，通常重试次数为 <strong>5次</strong>。
    ```ini
    [defaults]
    # 默认配置通常隐含自动重连逻辑，具体重试次数取决于版本默认值
    # 若需调整，可在对应数据源段配置 retry 相关参数
    ```

2.  <strong>验证重连结果</strong>
    查看同步日志（`replicator-user.log` 或 `fsrepsvc.log`），搜索 `Retry` 关键字。
    ```bash
    # 示例：查看日志中是否有重试记录
    grep -i "retry" /opt/kfs/logs/replicator-user.log
    ```
    <strong>预期结果</strong>：日志显示多次重试后成功建立连接，任务自动恢复，无需手动重启服务。

### 2.2 数据库重启或主备切换后的断点续传

<strong>现象</strong>：源端数据库重启、主备集群切换后，同步任务停滞，或目标端数据滞后。

<strong>操作指南</strong>：
KFS 企业版支持在数据库重启、主备切换等场景下的<strong>断点续传</strong>。系统会记录同步位点（如 LSN/SCN），并在源端恢复后从断点处继续读取日志。

1.  <strong>确认源端恢复</strong>
    确保源端数据库已完全启动，并开始产生新的归档日志。

2.  <strong>检查同步任务状态</strong>
    使用 `fsrepctl` 检查任务状态。若任务未自动恢复，可尝试重启同步进程。
    ```bash
    # 查看特定同步任务状态
    fsrepctl -service replicator status
    ```

3.  <strong>验证断点续传生效</strong>
    对比故障发生前的最后同步位点与恢复后的起始位点。
    <strong>预期结果</strong>：日志中出现 `Resume from sequence X` 或类似提示，且 `appliedLastSeqno` 从断点处持续增长，而非从头开始全量同步。

### 2.3 HA 节点故障切换与数据补传

<strong>现象</strong>：当前活跃的 KFS 节点因断电、进程被杀等原因宕机。

<strong>操作指南</strong>：
在 HA 部署模式下，KFS 支持节点故障切换。当主节点失效时，备用节点将接管同步任务。

1.  <strong>确认 HA 切换完成</strong>
    检查备用节点上的 KFS 服务状态。
    ```bash
    # 在备用节点执行
    fsrepctl services
    ```
    <strong>预期结果</strong>：备用节点上的服务状态变为 `ONLINE`，且 `state` 显示为正常运行。

2.  <strong>检查数据补传进度</strong>
    HA 切换后，新主节点会自动同步滞后数据。
    <strong>预期结果</strong>：在管控平台或日志中观察到 `appliedLatency`（同步延迟）逐渐降低至正常范围，表明滞后数据正在被快速补传。

⚠️ <strong>警告</strong>：HA 切换仅在主节点完全不可用时触发。若主节点仅网络抖动，KFS 会优先尝试重连而非切换，以避免脑裂风险。

## 3. 故障监控与审计（可视化管控）

KFS 提供可视化管控平台，用于集中监控故障信息和审计同步链路。

<strong>预期结果</strong>：清晰展示故障发生时间、类型、处理状态及处理率。

1.  <strong>登录管控平台</strong>
    访问管控平台地址。

2.  <strong>查看故障管理模块</strong>
    进入“故障管理”或“审计日志”页面。
    - <strong>总故障数</strong>：统计周期内的故障总数。
    - <strong>已处理/忽略数</strong>：显示已自动恢复或人工标记的故障。
    - <strong>处理率</strong>：反映系统自愈能力。

3.  <strong>下载日志分析</strong>
    针对具体故障记录，下载同步链路日志（`fsrepsvc.log` 等）进行详细分析。
    <strong>预期结果</strong>：通过日志可精确还原故障发生时的网络状态、数据库响应时间及 KFS 内部处理逻辑，便于定位根因。

## 4. 验证测试

故障恢复后，必须通过以下步骤验证数据一致性与同步正常性。

<strong>预期结果</strong>：同步链路状态正常，测试[数据实时同步](https://www.kingbase.com.cn/product/details_552_584.html)，无数据丢失或重复。

1.  <strong>同步链路状态验证</strong>
    在管控平台查看同步任务状态，或通过命令行确认。
    ```bash
    # 确认状态为 ONLINE
    fsrepctl -service replicator status
    ```
    <strong>预期结果</strong>：状态显示为 `ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在毫秒级或秒级正常范围。

2.  <strong>数据一致性验证</strong>
    - <strong>插入测试数据</strong>：在源端关键表中插入一条测试记录。
    - <strong>观察目标端</strong>：在目标端查询该记录，确认是否实时出现。
    - <strong>比对记录数</strong>：对核心表进行行数比对或哈希值比对，确保无数据丢失或重复插入。

## 5. 常见问题 FAQ

### Q: 同步任务报错“连接超时”，需要重启 KFS 服务吗？
A: 通常不需要。KFS 支持自动重连（默认重试 5 次）。若多次重试失败，请检查网络连通性及数据库监听状态，而非重启 KFS 服务。

### Q: 源端数据库重启后，同步数据会丢失吗？
A: 不会。KFS 企业版支持断点续传，重启后会自动从上次同步的 LSN/SCN 点继续读取归档日志，确保数据不丢失。

### Q: 如何在管控平台查看具体的故障原因？
A: 登录可视化管控平台，进入“故障审计”模块，查看“故障详情”及下载的日志文件，通常会包含具体的错误代码和堆栈信息。

### Q: HA 模式下，主节点挂了，备用节点能自动接管吗？
A: 是的，HA 部署支持节点故障切换。切换后，备用节点会接管同步任务，并在网络恢复后自动补传滞后数据。

### Q: 如何确认断点续传功能已生效？
A: 检查同步任务的配置参数中是否启用了断点续传相关选项（企业版默认支持），并通过对比故障前后同步位点（LSN/SCN）来验证。若位点连续增长且无全量同步日志，则说明断点续传生效。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
