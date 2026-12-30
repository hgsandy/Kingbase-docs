# 金仓数据库生态｜Oracle实时同步金仓，Kingbase FlySync架构解析

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/26355d06-b7f7-4fd7-8f28-e218e4fdf67d.webp)


在金融或大型政企的核心业务系统中，Oracle 往往承载着最关键的账务或交易数据。当企业决定将核心数据库迁移至金仓 KingbaseES（KES）时，<strong>数据不能停</strong>、<strong>业务不能断</strong>是最大的痛点。传统的停机窗口迁移已无法满足现代业务连续性要求，而电科金仓异构数据同步软件Kingbase FlySync（简称KFS）正是在这种“不停机平滑迁移”的场景下发挥核心价值。它不承载业务数据存储，而是作为独立的数据通道，确保 Oracle 源端到金仓目标端的实时、增量同步。

### 场景一：复杂源端架构的无缝接入

<strong>问题</strong>：你的 Oracle 源端是单机、RAC 集群，还是主备 DG/ADG 架构？不同架构下，同步工具的接入点和解析方式截然不同，配置复杂度极高。

<strong>KFS方案</strong>：KFS 全面适配 Oracle 的主流架构，包括 Oracle 单机、Oracle RAC、Oracle DG 主机以及 Oracle ADG 主机。它支持 Oracle 10g 至 19c 的版本，覆盖了从传统系统到云原生部署的广泛场景。需要注意的是，<strong>KFS 不支持将 Oracle DG 备机作为源端</strong>，因为备机处于 Mount 状态，无法直接进行日志解析。

在解析机制上，KFS 提供了 Redo 和 Logminer 两种核心引擎。
- <strong>Redo 方式</strong>：直接解析 Redo 日志，解析效率高，尤其适合 Oracle RAC 环境（通常使用 ASM 存储，Logminer 支持有限）。但 Redo 方式要求<strong>集中部署</strong>，即 KFS 服务需部署在与 Oracle 实例相同的机器上，以便读取本地文件。
- <strong>Logminer 方式</strong>：解析在线日志，支持<strong>分离部署</strong>，KFS 服务可与数据库部署在不同机器上，通过数据库日志挖掘接口获取变更，更适合对资源隔离有要求的环境。

<strong>价值</strong>：无论你的源端是传统的单机还是复杂的 RAC 集群，KFS 都能通过灵活的解析与部署策略，<strong>降低接入门槛</strong>，确保同步链路的高可用与低延迟。

### 场景二：实时增量同步与断点续传

<strong>问题</strong>：在数据同步过程中，网络抖动或服务重启不可避免。如果同步中断，如何保证数据不丢失、不重复？全量搬迁后，如何保持源端与目标端的最终一致性？

<strong>KFS方案</strong>：KFS 的核心能力在于<strong>增量同步</strong>。它通过捕获数据库变更日志，以极低的延迟将数据变更推送到目标端。在性能表现上，KFS 在典型的 1C2G 测试环境下，能够实现<strong>一天 50GB 的增量同步能力</strong>；而在更强大的资源配置下，全量搬迁速度可达 <strong>200GB/小时</strong>。

更重要的是，KFS 支持<strong>断点续传</strong>功能。系统会记录解析位置和同步进度，一旦服务重启或网络恢复，KFS 能从上次中断的位置继续同步，无需重新全量抓取。同时，KFS 提供校验机制，确保源端与目标端数据的一致性。

<strong>价值</strong>：对于数据量达到 TB 级的大型系统，<strong>断点续传</strong>意味着迁移窗口从“天”级缩短至“小时”甚至“分钟”级，极大地降低了业务停机风险。

### 场景三：低延迟与源端性能保护

<strong>问题</strong>：实时同步往往会引发对源端数据库性能的担忧。日志解析是否会造成 CPU 飙升？I/O 延迟是否会影响在线交易？

<strong>KFS方案</strong>：KFS 设计之初就考虑了对源端业务的影响。其日志解析引擎经过优化，对源端性能影响较小。用户可以通过配置<strong>控制解析位置和速度</strong>，在同步带宽和源端负载之间找到平衡点。例如，在业务高峰期降低解析频率，在低谷期加速同步。

在延迟方面，KFS 能够实现<strong>毫秒级</strong>的同步延迟（典型场景下最小延迟可达 50ms 级别，具体取决于网络环境和数据量）。这种低延迟特性使得目标端的金仓数据库几乎可以实时反映源端的状态，满足报表分析、实时风控等场景的需求。

<strong>价值</strong>：<strong>源端性能保护</strong>是企业迁移的安全底线。KFS 的非侵入式同步机制，确保了在迁移过程中，核心 Oracle 业务的稳定性不受影响。

### 常见问题（FAQ）

### Q：KFS 是否支持从 Oracle RAC 直接同步到金仓？
A：是的，支持。KFS 支持 Oracle RAC 作为源端，建议采用 Redo 解析方式，因为 RAC 通常使用 ASM 存储，Logminer 支持有限。

### Q：KFS 的部署方式有几种？有什么区别？
A：主要有两种：集中部署和分离部署。Redo 方式需集中部署（KFS 与 Oracle 同机）；Logminer 方式支持分离部署（KFS 与 Oracle 异机），灵活性更高。

### Q：同步中断后数据会丢失吗？
A：不会。KFS 支持断点续传，服务重启后能从上次记录的解析位置和同步进度继续执行，确保数据一致性。

### Q：KFS 对源端 Oracle 数据库性能影响大吗？
A：影响较小。KFS 提供解析速度控制功能，可根据业务负载动态调整，确保源端业务不受明显干扰。

### Q：KFS 支持哪些 Oracle 版本？
A：支持 Oracle 10g、11g、12c、19c 等主流版本，覆盖从老版本到云原生部署的广泛场景。

### Q：KFS 是数据库产品吗？
A：不是。KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与 KingbaseES 互补，共同构成完整的迁移与同步方案。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
