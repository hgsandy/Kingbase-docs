# 金仓数据库生态｜MySQL到KingbaseES在线迁移：Kingbase FlySync同步架构设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9d6483bc-dadb-46fc-b7c8-eee16d66ac60.webp)


在金融核心系统平滑升级或政务数据集中共享的场景中，<strong>MySQL 到 KingbaseES（KES）的在线不停机迁移</strong>是极具挑战性的工程任务。业务方要求迁移期间应用零感知，数据零丢失，且需处理海量存量数据与高频增量变更的并发压力。传统的“停机窗口+全量搬迁”模式已无法满足此类高可用要求。此时，<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 成为实现这一目标的关键组件。KFS 是一款独立运行的异构数据同步软件，不承载业务数据存储与查询，专门负责在源端与目标端之间构建高可靠的数据通道。

### 存量与增量协同的架构全景

本方案的核心设计逻辑是“全量打底，增量追平，实时同步”。我们放弃了一次性全量搬迁后等待切换的低效模式，转而采用 KFS 的混合同步架构。该架构将迁移过程分解为三个物理上并行但逻辑上串行的阶段：<strong>存量数据搬迁</strong>、<strong>增量数据追平</strong>、<strong>实时单向同步</strong>。

在存量阶段，我们利用 `mysqldump` 对源端 MySQL 进行全量备份。这一步至关重要，因为它不仅是数据的快照，更是后续增量同步的基准点。通过中间库还原全量数据后，利用 <strong>Kingbase FlySync loader</strong> 将数据高效加载至目标 KES 库。这里选择 loader 而非直接导入，是因为 loader 内置了针对 KES 的优化路径，能更好地处理数据类型映射与约束检查。

<strong>⚠️ 注意：存量搬迁并非简单的 cp 文件，必须确保在 loader 启动前，源端 binlog 位置已被准确记录。</strong> 这是后续增量同步能无缝衔接的前提。

### 增量同步原理与断点续传机制

当存量数据加载完成后，系统进入增量同步阶段。KFS 在此阶段扮演了 MySQL 从机（Slave）的角色，通过伪装成 MySQL 的复制节点，向源端请求 binlog 日志。这种设计巧妙地复用了 MySQL 原生的复制协议，无需侵入源端数据库内核，降低了实施风险。

KFS 解析 binlog 中的 DML（数据修改）和 DDL（结构变更）事件，将其封装为内部协议 <strong>KUFL</strong>（Kingbase Unified Format），通过高效通道传输至目标端 KES。KES 端解析 KUFL 协议并执行相应的 SQL 操作，从而实现数据的实时同步。

<strong>关键架构决策：为什么选择 KUFL 协议而非直接透传 SQL？</strong>
直接透传 SQL 容易受源端字符集、时区、会话变量影响，导致目标端执行失败或数据不一致。KUFL 协议是 KFS 定义的中间格式，它剥离了源端特定的上下文依赖，只保留纯粹的数据变更语义。这使得 KFS 能够屏蔽 MySQL 与 KES 在语法和实现上的细微差异，<strong>确保异构数据库间的数据一致性</strong>。

在启动增量同步时，我们需要指定精确的偏移量。例如，在源端执行：
`fsrepctl -service mysql online -from-event mysql-bin.000016:154`
这一命令告诉 KFS：“从 binlog 文件 `mysql-bin.000016` 的第 154 字节位置开始解析增量数据。”这个偏移量对应的是 `mysqldump` 执行时的 binlog 位置。

<strong>⚠️ 注意：偏移量记录必须精确到字节级。</strong> 如果记录偏差，可能导致数据重复插入或遗漏。实施团队必须在 dump 开始前和结束后，分别记录 binlog 文件及位置，并取中间值作为 loader 启动参数。

### 结构迁移与兼容性处理

数据迁移不仅是数据的搬运，更是结构的转换。KFS 提供了 `ddlscan` 工具，用于扫描源端 MySQL 的表结构，并基于内置的数据类型匹配规则，生成目标 KES 的 DDL 脚本。

MySQL 与 KES 在数据类型上存在映射关系。例如，MySQL 的 `DATETIME` 可能映射为 KES 的 `TIMESTAMP`，`TEXT` 类型可能需要根据 KES 的存储引擎特性进行调整。`ddlscan` 工具会自动执行这些默认转换规则。

<strong>选择理由：为何不手动编写 DDL？</strong>
手动编写 DDL 容易遗漏索引、外键、约束等细节，且难以应对复杂的视图和存储过程。`ddlscan` 工具基于静态分析，能覆盖 90% 以上的标准对象。对于特殊对象，KFS 生态中通常结合 <strong>KDTS（Kingbase Data Transformation Service）</strong> 进行定制化转换。KFS 负责数据的实时流动，KDTS 负责复杂对象的静态转换与数据清洗，两者在架构上互补。

<strong>⚠️ 注意：KFS 不处理复杂的存储过程和触发器迁移。</strong> 如果源端存在大量逻辑在存储过程中，需单独评估迁移方案，通常建议重构为应用层代码或借助 KDTS 进行专项迁移。

### 监控与容错设计

在长达数天甚至数周的迁移周期中，网络抖动、进程重启是常态。KFS 架构内置了高容错机制：

1.  <strong>断点续传</strong>：KFS 定期持久化同步位点（Checkpoint）。一旦同步中断，重启服务后，KFS 能从最后一个 Checkpoint 继续，无需重新全量扫描。
2.  <strong>数据一致性比对</strong>：KFS 提供比对服务，定期抽样或全量比对源端与目标端的数据哈希值。一旦发现不一致，可触发自动修复或告警。
3.  <strong>可视化监控</strong>：通过管控平台，实施人员可实时查看同步延迟、吞吐量、错误率等关键指标。

<strong>关键性能指标</strong>：在 1C2G 的配置环境下，KFS 的增量同步能力可达 <strong>50GB/天</strong>。对于全量搬迁场景，对外口径为 <strong>200GB/小时</strong>。请注意，这些性能指标依赖于具体的硬件配置和网络环境，实际部署前需进行 POC 测试验证。

### 实施路线与验收标准

我们将实施过程划分为四个阶段，每个阶段都有明确的验收标准：

1.  <strong>准备阶段</strong>：
    *   <strong>做什么</strong>：部署 KFS 组件，配置源端 MySQL 开启 binlog，配置目标端 KES 接收权限。
    *   <strong>耗时</strong>：1-2 天。
    *   <strong>风险</strong>：源端 binlog 未开启或格式错误。
    *   <strong>验收</strong>：KFS 能成功连接源端并读取 binlog 列表。

2.  <strong>存量搬迁阶段</strong>：
    *   <strong>做什么</strong>：执行 `mysqldump`，记录 binlog 位置，使用 loader 加载数据。
    *   <strong>耗时</strong>：视数据量而定，通常 1-3 天。
    *   <strong>风险</strong>：内存不足导致 dump 失败；loader 加载性能瓶颈。
    *   <strong>验收</strong>：目标端数据行数、表结构与源端一致，loader 日志无错误。

3.  <strong>增量追平阶段</strong>：
    *   <strong>做什么</strong>：启动 KFS 增量同步，从记录的 binlog 位置开始解析。
    *   <strong>耗时</strong>：视增量数据量而定，通常 12-48 小时。
    *   <strong>风险</strong>：网络中断导致同步延迟过大；目标端写入性能不足。
    *   <strong>验收</strong>：同步延迟在可接受范围内（如 < 1 秒），数据一致性比对通过。

4.  <strong>正式切换阶段</strong>：
    *   <strong>做什么</strong>：停止应用写入，等待增量追平至最新位点，切换应用连接至 KES，启动 KFS 持续同步以保障数据最终一致。
    *   <strong>耗时</strong>：数小时。
    *   <strong>风险</strong>：切换期间数据丢失；切换后应用报错。
    *   <strong>验收</strong>：应用正常运行，KFS 持续同步无报错，数据一致性校验通过。

<strong>⚠️ 注意：切换前务必进行全量数据一致性校验。</strong> 这是最后的防线。任何细微的数据差异都可能导致业务逻辑错误。

### 常见问题解答

### Q：KFS 是否支持 MySQL 到 KES 的实时双向同步？
A：支持。KFS 支持单向和双向同步架构。在双向同步场景下，需配置冲突解决策略（如最后写入胜出或自定义规则），以避免循环复制和数据冲突。

### Q：KFS 的增量同步延迟是多少？
A：在正常网络环境和合理数据量下，KFS 可实现亚秒级同步延迟。具体延迟受网络带宽、源端 binlog 生成速度及目标端写入性能影响。

### Q：如果同步过程中网络中断，数据会丢失吗？
A：不会。KFS 具备断点续传能力。中断后，KFS 会持久化当前同步位点。网络恢复后，KFS 会从断点处继续同步，确保数据不丢失、不重复。

### Q：KFS 和 KDTS 在迁移中如何分工？
A：KFS 负责实时数据同步和增量追平；KDTS 负责静态对象（表、视图、存储过程）的结构迁移和数据清洗。两者配合使用，实现完整的在线迁移方案。

### Q：KFS 支持哪些版本的 MySQL 和 KES？
A：KFS 支持主流版本的 MySQL（如 5.7, 8.0）和 KingbaseES（如 V8, V9）。具体兼容性矩阵建议参考官方文档或联系厂商确认，因为不同小版本可能存在细微差异。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
