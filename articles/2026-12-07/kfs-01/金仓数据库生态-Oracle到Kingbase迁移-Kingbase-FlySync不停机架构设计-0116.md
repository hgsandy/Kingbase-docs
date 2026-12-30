# 金仓数据库生态｜Oracle到Kingbase迁移：Kingbase FlySync不停机架构设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8fc8188d-9e0a-4b1b-80e8-d2c4d27b2725.webp)


在金融核心系统重构或政务数据治理项目中，<strong>Oracle 到 KingbaseES 的在线不停机迁移</strong>往往是业务部门最关注的“深水区”。传统的全量停机迁移虽然简单，但面对海量数据和 7×24 小时业务连续性要求时，任何分钟级的停机都可能导致巨大的经济损失或合规风险。为了解决这一痛点，我们引入 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 作为核心数据底座。KFS 是独立于 KingbaseES 运行的实时数据同步工具，它通过解析 Oracle 物理日志，实现从 Oracle 到 KingbaseES 的零停机平滑迁移与持续增量同步。

## 架构全貌：基于日志解析的“双写”与“追平”机制

KFS 的核心设计哲学是“无侵入式”与“高保真”。在 Oracle 源端，KFS 不修改业务代码，也不依赖应用层双写，而是直接对接 Oracle 的归档日志（Archive Log）或 Redo Log。

<strong>KFS 的架构优势在于其基于物理日志解析技术，能够以极低资源消耗捕获源端变化数据。</strong> 具体而言，KFS 通过 KUFL 文件将采集到的增量数据从源端传输至目标端。这种机制使得同步进程对源系统 Oracle 的 CPU 占用率控制在 <strong>5% 以内</strong>，确保了业务高峰期的稳定性。在目标端，KingbaseES 接收数据并应用变更，最终实现数据一致。

选择这种基于日志的架构，而非传统的 CDC（变更数据捕获）应用层方案，主要因为：应用层改造成本高、侵入性强，且难以保证事务一致性；而基于物理日志的方案直接深入存储层，<strong>最小数据同步延迟可达 50ms</strong>，能够满足绝大多数实时性要求极高的场景。

## 实施路线：四阶段迁移作战地图

迁移不是“一键切换”，而是一场精密的战役。我们将实施过程划分为四个阶段，每个阶段都有明确的验收标准。

### 第一阶段：存量数据全量搬迁

<strong>全量搬迁是迁移的基石，对外标准性能为 200G/小时。</strong> 在此阶段，KFS 负责将 Oracle 中的历史数据完整迁移至 KingbaseES。

- <strong>做什么</strong>：配置全量抽取任务，建立初始基线。
- <strong>耗时</strong>：取决于数据总量，按 200G/小时估算。
- <strong>风险</strong>：网络带宽瓶颈；KingbaseES 初始加载时的索引维护开销。
- <strong>验收标准</strong>：KingbaseES 中数据量、关键表行数与 Oracle 完全一致；MD5 校验通过。

⚠️ <strong>注意</strong>：在 1C2G 测试环境下，KFS 一天处理 50G 增量同步能力，但这<strong>不是</strong>全量搬迁的指标。严禁将 1C2G 环境下的增量能力线性外推至全量搬迁场景，全量搬迁需依据 200G/小时的官方口径规划资源。

### 第二阶段：增量同步与追平

全量完成后，Oracle 业务继续产生新数据。KFS 开始解析 Oracle 不断产生的增量日志，通过 KUFL 文件传输至 KingbaseES 进行应用。

- <strong>做什么</strong>：开启增量同步任务，监控延迟。
- <strong>耗时</strong>：持续进行，直至追平全量结束时的 SCN（系统变更号）。
- <strong>风险</strong>：网络中断导致的数据积压；源端日志保留策略不足导致日志覆盖。
- <strong>验收标准</strong>：同步延迟稳定在 <strong>50ms</strong> 以内；日增归档量极限 <strong>≤5TB</strong> 场景下无丢失。

### 第三阶段：业务割接（切换）

当增量数据完全追平，且经过充分验证后，执行业务切换。

- <strong>做什么</strong>：暂停 Oracle 写入（或切换至只读），确认最终 SCN，切换应用连接串指向 KingbaseES。
- <strong>耗时</strong>：通常控制在分钟级。
- <strong>风险</strong>：切换瞬间的数据差异；应用层连接池刷新延迟。
- <strong>验收标准</strong>：切换后业务查询结果与切换前一致；无报错。

### 第四阶段：反向同步与应急回退

为防止切换后出现不可预见问题，需建立从 KingbaseES 到 Oracle 的反向同步通道（如需）或保持 Oracle 只读备用。

- <strong>做什么</strong>：验证反向同步链路（如需要）；监控 KingbaseES 运行状态。
- <strong>耗时</strong>：持续监控。
- <strong>风险</strong>：反向同步逻辑冲突。
- <strong>验收标准</strong>：反向同步延迟正常；业务运行稳定 72 小时以上。

## 关键节点预警：Oracle RAC 与 DG 环境的特殊坑点

在 Oracle 复杂架构下，实施团队最容易在以下环节踩坑：

⚠️ <strong>注意</strong>：在 Oracle RAC 环境中，若使用 DataGuard（DG）从库作为中间库迁移存量数据，<strong>需临时暂停 DG 同步</strong>。这一操作可能导致读写分离模式下，其他依赖 DG 从库的查询业务出现数据不及时的问题。实施前必须评估影响范围，并制定详细的 DG 同步恢复计划。

此外，KFS 支持 Oracle 10g/11g/12c/19c 以及 RAC、Active DataGuard 等多种形态。但在配置时，<strong>源端 Oracle 必须开启归档模式（Archive Log Mode）并启用补充日志（Supplemental Log）</strong>，这是物理日志解析的前提。虽然 KFS 支持无侵入式远程日志解析，但源端的基础配置必须由 DBA 提前完成。

## 高可用设计：断点续传与自动恢复

数据同步最怕“中断即重来”。KFS 内置了强大的高可用机制，确保在故障发生时数据不丢失、进度不重置。

<strong>KFS 支持节点故障重启自动恢复、数据库重启后断点续传、主备集群切换后断点续传。</strong> 这意味着，即使同步过程中 KingbaseES 或 Oracle 发生重启，KFS 也能通过记录 SCN 和位点信息，从断点处继续同步，无需重新全量搬迁。

这种设计极大地降低了运维复杂度。在传统方案中，一次数据库重启可能导致数小时的全量重传，而在 KFS 架构下，<strong>恢复时间目标（RTO）被压缩至分钟级</strong>，仅需重传重启期间产生的增量数据。

## 为什么选择 KFS 而不是其他方案？

在异构数据同步领域，市场上存在多种商业方案或开源工具。我们选择 KFS 基于以下考量：

1.  <strong>原生兼容性与性能</strong>：KFS 针对 KingbaseES 进行了深度优化，相比通用 ETL 工具，其在 KingbaseES 端的写入性能更高，资源占用更低。
2.  <strong>实时性保障</strong>：基于物理日志的同步机制，保证了 <strong>50ms</strong> 级别的低延迟，这是许多基于查询快照的开源工具难以企及的。
3.  <strong>无缝集成</strong>：KFS 与 KingbaseES 同属一家生态，配置参数（如 `kingbase.conf` 相关优化）和监控体系更统一，减少了跨厂商排查问题的成本。

<strong>KFS 的 KUFL 文件传输机制使得异构环境下的数据一致性校验更简单</strong>，无需复杂的哈希比对，直接基于日志位点即可实现精确同步。

## FAQ

### Q：KFS 是否支持 Oracle RAC 环境的不停机迁移？
A：支持。KFS 支持 Oracle RAC 环境，通过解析 RAC 节点的归档日志或 Redo 日志实现同步，对业务无侵入。

### Q：同步延迟是多少？是否受数据量影响？
A：最小数据同步延迟为 <strong>50ms</strong>。在日增归档量 <strong>≤5TB</strong> 的极限场景下，KFS 仍能保持稳定同步，延迟波动在可接受范围内。

### Q：如果同步过程中 KingbaseES 重启，数据会丢失吗？
A：不会。KFS 支持数据库重启后断点续传，会自动从上次同步的 SCN 或位点继续执行，确保数据不丢失。

### Q：KFS 对 Oracle 源端的性能影响有多大？
A：同步进程对源系统 Oracle 的 CPU 占用率在 <strong>5% 以内</strong>，属于极低资源消耗，不会显著影响业务性能。

### Q：全量搬迁的性能指标是多少？
A：官方标准性能为 <strong>200G/小时</strong>。请注意，这与 1C2G 环境下的增量同步能力（如一天 50G）不同，全量搬迁需按此标准规划资源。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
