# 金仓数据库生态｜MySQL 分库分表实时入仓：Kingbase FlySync 同步架构设计

在金融级实时数仓构建中，<strong>源端 MySQL 分库分表</strong>带来的数据孤岛效应是核心痛点。业务系统按用户 ID 或订单号进行水平拆分，导致无法直接通过单点查询获取全局视图。为了打破这一壁垒，我们需要构建一条高吞吐、低延迟的数据同步链路，将分散在多个 MySQL 实例中的数据实时汇聚至目标分析库。本文将以电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）为核心，详细拆解从分库分表源端到目标端的实时入仓架构设计，重点解决路由合并、断点续传及配置兼容性等实施难题。

## 架构全景：从分散到汇聚的链路设计

在分库分表场景下，KFS 并非简单的点对点复制，而是扮演着“数据汇聚器”的角色。架构上，我们采用 <strong>多源并行抽取、统一目标写入</strong> 的模式。源端由多个 MySQL 节点组成，每个节点独立产生 Binlog 日志；目标端通常为 KingbaseES 或其他支持实时写入的分析型数据库。

<strong>为什么选择基于 Binlog 的 CDC 机制？</strong>
相比于基于查询的增量同步，基于 Binlog 的 CDC（Change Data Capture）对源库业务影响最小。KFS 通过伪装成 MySQL 从机（Slave），向源端 MySQL 发起主从同步请求。MySQL 主库将写入操作记录到 Binlog 中，KFS 作为从库接收这些日志流。这种机制不占用源库的查询资源（CPU/IO），确保了业务系统的稳定性。

在此架构中，KFS 的核心组件包括 Extractor（抽取器）和 Loader（加载器）。Extractor 负责解析 Binlog 事件，Loader 负责将解析后的数据流传输至目标端。两者通过 KUFL（Kingbase Unified Flow Library）进行高效数据交换，确保在大数据量下的传输稳定性。

## 核心难点一：分库分表的路由与合并

分库分表场景最大的挑战在于“逻辑表”与“物理表”的映射关系。在源端，一个逻辑表可能被拆分为多个物理表（如 `order_00` 到 `order_99`）。如果 KFS 逐表同步，不仅配置繁琐，且目标端难以形成统一的业务视图。

<strong>KFS 的解决方案：逻辑层屏蔽与合并策略</strong>
KFS 支持在同步配置中定义 <strong>逻辑表映射规则</strong>。实施时，我们建议在 Extractor 配置中指定同步范围，通过 `property=replicator.filter.replicate.do` 参数精确控制同步的库或表。对于分库分表场景，更高级的做法是利用 KFS 的路由合并能力，将分散的物理表数据在传输层或目标端进行逻辑聚合。

<strong>这里最容易出问题：</strong>
许多实施团队误以为 KFS 能自动识别所有分片。实际上，<strong>必须明确指定同步的对象范围</strong>。如果源端有多个库，每个库有多张表，未配置过滤规则会导致 KFS 尝试同步所有表，引发性能瓶颈甚至内存溢出。务必在 `replicator.extractor` 阶段就通过正则或白名单锁定需要入仓的核心业务表，过滤掉日志表、中间表等非核心数据。

## 核心难点二：Binlog 配置与兼容性陷阱

基于 Binlog 的同步对 MySQL 源端的配置极其敏感。在实施过程中，<strong>Binlog 前缀配置错误</strong>是导致同步中断的高频原因。

KFS 同步程序默认以 `mysql-bin` 为前缀查找 Binlog 文件。然而，部分 MySQL 实例在配置 `log-bin` 参数时，若配置不当（例如某些特定版本或定制脚本导致前缀变化），KFS 可能因查找不到预期的文件前缀而报错。

<strong>⚠️ 注意：</strong>
在部署前，必须检查源端 MySQL 的 `my.cnf` 或 `my.ini` 配置，确认 `log_bin_basename` 的实际值。如果前缀不是默认的 `mysql-bin`，需要在 KFS 的 `replicator.extractor.dbms.binlog_dir` 参数中明确指定 Binlog 存放目录，或者在 KFS 配置中调整前缀匹配规则（视具体版本支持情况而定）。

此外，针对集中部署且不使用 Relay Log 功能的场景，<strong>必须显式配置 `replicator.extractor.dbms.binlog_dir` 指向 MySQL 服务器的 Binlog 目录</strong>。若遗漏此配置，KFS 将无法定位日志文件，导致同步启动失败。

## 核心难点三：高可用与断点续传机制

实时入仓对数据一致性要求极高，网络抖动或服务重启是常态。KFS 内置了强大的 <strong>断点续传机制</strong>，确保在异常恢复后能从断点继续同步，而非全量重跑。

<strong>工作机制：</strong>
KFS 会定期记录同步进度（Checkpoint）。当因网络超时、源库压力过大或 KFS 服务重启导致获取表结构或数据失败时，KFS 会自动回滚至上一次成功提交的断点位置。

<strong>⚠️ 注意：</strong>
断点续传并非万能。<strong>若断点未及时更新且期间拉取的日志量过大</strong>（例如源端发生了大量写入，而 KFS 长时间未同步），再次尝试拉取时可能因日志过大导致超时，形成“死循环”。因此，<strong>建议配置合理的超时时间与重试策略</strong>，并在监控中关注 Binlog 的延迟情况。对于极端大事务，建议在业务低峰期进行初始全量同步，避免 Binlog 积压。

## 实施路线与验收标准

基于上述架构，实施团队应遵循以下分阶段路线：

<strong>第一阶段：源端评估与配置修正</strong>
*   <strong>做什么</strong>：确认 MySQL 版本（支持 5.5.48、5.7、8.0）、开启 Binlog、配置 `binlog_format=ROW`、检查 Binlog 前缀与目录。
*   <strong>耗时</strong>：1-2 天。
*   <strong>风险</strong>：Binlog 格式错误导致同步数据不完整；前缀不匹配导致启动失败。
*   <strong>验收标准</strong>：KFS 能成功连接源库并读取 Binlog 头部信息。

<strong>第二阶段：KFS 部署与映射配置</strong>
*   <strong>做什么</strong>：部署 KFS 集群，配置 Extractor 的 `dbms.binlog_dir` 及过滤规则 `replicate.do`，配置目标端连接信息。
*   <strong>耗时</strong>：2-3 天。
*   <strong>风险</strong>：过滤规则错误导致漏同步或同步过多无用数据；目标端连接失败。
*   <strong>验收标准</strong>：KFS 服务启动正常，监控显示 Binlog 读取位点持续前进。

<strong>第三阶段：全量同步与增量追赶</strong>
*   <strong>做什么</strong>：执行初始全量数据搬迁（注意：全量搬迁能力受硬件影响，1C2G 环境下约 50G/天，非全量搬迁指标），随后进入增量同步。
*   <strong>耗时</strong>：视数据量而定，通常数小时至数天。
*   <strong>风险</strong>：全量期间源库压力大；增量追赶期间出现大事务导致延迟。
*   <strong>验收标准</strong>：全量数据校验通过，增量延迟保持在秒级以内。

<strong>第四阶段：监控与调优</strong>
*   <strong>做什么</strong>：配置告警阈值，监控同步延迟、吞吐量及资源使用率。
*   <strong>耗时</strong>：持续进行。
*   <strong>风险</strong>：资源不足导致同步中断。
*   <strong>验收标准</strong>：连续 7 天无重大同步故障，数据一致性校验通过率 100%。

## 架构优势总结

KFS 的设计使得分库分表场景下的实时入仓变得简单可控。<strong>通过伪装从机获取 Binlog</strong>，KFS 实现了对源库的零侵入；<strong>基于 KUFL 的传输机制</strong>，保证了高吞吐下的数据稳定性；<strong>灵活的过滤与断点续传</strong>，则解决了复杂网络环境下的可靠性问题。对于需要构建实时数仓的团队，KFS 是连接分散业务库与集中分析库的理想桥梁。

### Q：KFS 支持哪些 MySQL 版本作为源端？
A：KFS 明确支持 MySQL 5.5.48、5.7 以及 8.0 版本。

### Q：分库分表场景下，KFS 如何处理大量物理表的同步？
A：KFS 不自动发现所有分片，而是通过配置 `property=replicator.filter.replicate.do` 参数来指定同步的范围。实施时需根据业务逻辑，将分散的物理表映射为逻辑表，或通过正则表达式批量匹配需要同步的表前缀，避免逐表配置的繁琐。

### Q：如果 MySQL 的 Binlog 前缀不是默认的 `mysql-bin`，KFS 能同步吗？
A：可以，但需要显式配置。KFS 默认查找 `mysql-bin` 前缀的文件。如果源端配置了自定义前缀，必须通过 `replicator.extractor.dbms.binlog_dir` 参数指定 Binlog 的实际存放目录，并确保 KFS 有权限读取该目录下的文件。

### Q：断点续传失败时，KFS 会如何表现？
A：若因网络超时或日志过大导致获取失败，KFS 会回滚至上一次成功提交的断点。但若断点更新不及时且日志积压严重，再次拉取可能再次超时。此时需检查源库写入压力，调整 KFS 的超时参数，或在业务低峰期重新触发同步。

### Q：KFS 同步 MySQL 数据到目标端时，对目标端有什么要求？
A：KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储。目标端可以是 KingbaseES 或其他关系型数据库。关键在于目标端需具备足够的写入吞吐量和存储空间，以应对实时入仓的高并发写入需求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
