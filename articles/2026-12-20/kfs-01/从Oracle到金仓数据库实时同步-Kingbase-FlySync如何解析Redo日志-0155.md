# 从Oracle到金仓数据库实时同步，Kingbase FlySync如何解析Redo日志

当企业需要将核心业务从 Oracle 迁移至金仓数据库（KingbaseES），并构建实时数据同步链路时，<strong>源端 Oracle 数据库的性能稳定性</strong>往往成为技术决策的首要考量。传统的基于查询（Query-based）或 LogMiner 的同步方案，往往需要在源库执行大量解析操作，导致 CPU 飙升或 IO 瓶颈，甚至影响在线业务。

在这种场景下，架构师通常面临一个两难选择：要么牺牲源端性能以换取同步的实时性，要么接受较高的数据延迟。

电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）提供了基于 <strong>Redo 日志解析</strong> 的独立同步能力。它允许 KFS 通过解析 Oracle 的 Redo 日志来捕获数据变更，从而实现对源端业务影响的隔离。本文将深入探讨 KFS 在不同 Oracle 部署架构（单机、RAC、DG/ADG）下的 Redo 解析策略、部署约束及最佳实践。

## 为什么选择 Redo 解析而非 LogMiner？

在 Oracle 环境下，KFS 支持两种主要的日志解析方式：<strong>Redo 解析</strong> 和 <strong>LogMiner 解析</strong>。对于大多数追求高性能和低影响的场景，Redo 解析是更优的选择。

当你需要实时追踪数据库变更，且希望将对源端性能的影响降至最低时，KFS 的 Redo 解析机制能通过直接读取本地 Redo 日志文件来实现。这种方式具有以下核心优势：

1.  <strong>源端性能影响小</strong>：Redo 解析由 KFS 进程独立在本地完成，不需要在 Oracle 数据库内部创建复杂的解析视图或执行高负载的 SQL 查询。这意味着源端的 CPU 和 IO 资源几乎不受同步任务的影响。
2.  <strong>解析效率高</strong>：直接解析底层日志文件，避免了 LogMiner 在大型事务或高并发场景下的解析开销。
3.  <strong>支持断点续传</strong>：KFS 可以精确控制解析位置和速度。如果同步链路中断，KFS 可以从断点处继续读取日志，确保数据不丢失、不重复，便于运维管理。

相比之下，LogMiner 解析虽然也支持分离部署，但需要依赖 Oracle 内部的 LogMiner 组件，配置相对复杂，且在某些高负载场景下可能引入额外的数据库内部开销。因此，<strong>在大多数情况下，除非有特殊合规或架构限制，否则建议优先采用 Redo 解析方式</strong>。

## 单机与 RAC 环境的部署差异

KFS 的部署架构直接取决于所选的日志解析方式。这是一个常见的技术陷阱：很多团队误以为所有同步场景都可以将 KFS 与数据库分离部署，但实际上，<strong>Redo 解析对部署位置有严格限制</strong>。

### 1. Oracle 单机环境：必须集中部署

在 Oracle 单机（Single Instance）环境下，如果你选择 Redo 解析方式，<strong>KFS 必须与 Oracle 数据库部署在同一台机器上</strong>。

这是因为 Redo 日志是物理文件，KFS 需要直接读取这些文件。如果 KFS 部署在远程机器，它无法直接访问源库本地的 Redo 文件路径。因此，在单机场景中，集中部署是硬性要求。

### 2. Oracle RAC 环境：支持分离部署

对于 Oracle RAC（Real Application Clusters）环境，情况则有所不同。由于 RAC 使用 ASM（Automatic Storage Management）存储 Redo 日志，KFS 可以通过配置 ASM 相关参数，在远程机器上访问 ASM 中的日志文件。

因此，<strong>在 Oracle RAC 场景中，KFS 支持与数据库的分离部署</strong>。这不仅简化了网络架构，还提高了 KFS 集群的可扩展性。一般建议在 RAC 场景下继续使用 Redo 解析方式，因为它在性能上优于 LogMiner。

> <strong>注意</strong>：在 RAC 中使用 LogMiner 解析时，不需要配置 ASM 相关参数，因为 LogMiner 是通过数据库接口而非文件系统接口获取日志的。

## DG/ADG 架构下的同步挑战

在容灾或读写分离架构中，Oracle DG（Data Guard）或 ADG（Active Data Guard）常被用作源端。这里存在一个关键的事实边界：<strong>KFS 不能以 Oracle DG 备机（Standby）作为源端进行同步</strong>，因为备机处于 Mount 状态，无法打开进行数据读取。

因此，同步任务必须指向 <strong>Oracle DG/ADG 主机（Primary）</strong>。

当以 DG/ADG 主机作为源端时，Redo 解析的配置逻辑与 Oracle 单机基本一致。你只需要将 KFS 连接数据库的 IP 地址配置为 DG/ADG 主机的 IP 即可。KFS 会直接从主机的 Redo 日志中捕获变更数据。

### Oracle RAC One Node 的特殊配置

Oracle RAC One Node 是一种特殊的部署形态，它在一个 RAC 集群中只运行一个数据库实例，但该实例可以在节点间漂移。由于它同时使用 ASM 存储且只有一个活跃节点，<strong>KFS 支持分离部署</strong>。

在配置 RAC One Node 时，有一个必须遵守的技术细节：<strong>必须使用 Oracle 的 SCAN IP 进行连接</strong>，并且需要在 Oracle 端配置 `remote_listener` 参数，其值设为 SCAN IP。这是为了确保 KFS 能够正确解析集群中的日志路由信息。

## 实施建议与边界

在实际项目中，选择合适的解析方式和部署架构，需要结合具体的业务约束。以下是基于 KFS 能力的客观建议：

| 场景 | 推荐解析方式 | 部署方式 | 关键配置要求 |
| :--- | :--- | :--- | :--- |
| <strong>Oracle 单机</strong> | <strong>Redo 解析</strong> | 集中部署 | KFS 需安装在数据库服务器本地 |
| <strong>Oracle RAC</strong> | <strong>Redo 解析</strong> | 分离部署 | 配置 ASM 参数；LogMiner 无需 ASM 参数 |
| <strong>RAC One Node</strong> | <strong>Redo 解析</strong> | 分离部署 | 连接使用 SCAN IP；配置 `remote_listener` |
| <strong>DG/ADG 主机</strong> | <strong>Redo 解析</strong> | 分离部署 | 连接 IP 指向 DG/ADG 主机 |
| <strong>禁止场景</strong> | 无 | 无 | <strong>不可使用 DG 备机作为源端</strong> |

### 性能与资源消耗

虽然 Redo 解析对源端业务性能影响较小，但它依然会消耗解析服务器（即 KFS 所在服务器）的资源。在 <strong>1C2G 环境</strong>下，KFS 的增量同步能力约为 <strong>50G/天</strong>。需要注意的是，这是增量同步的指标，而非全量搬迁指标。

对于全量搬迁场景，KFS 的对外口径性能约为 <strong>200G/小时</strong>。这一性能指标受限于解析服务器的硬件配置和网络带宽，<strong>不能简单地线性外推</strong>，也不能承诺在任何现场均达到此数值。具体性能需结合实际的 IOPS 和网络延迟进行评估。

### 兼容性确认

KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列的同步。针对 Oracle 源端，KFS 支持 Oracle 单机、RAC、RAC One Node、DG 及 ADG 主机等多种形态。具体的 Oracle 版本号兼容性列表，<strong>需结合具体版本/组件确认</strong>，建议在项目实施前联系厂商获取最新的兼容性矩阵。

## 总结

从 Oracle 迁移至金仓数据库并构建实时同步链路时，<strong>Kingbase FlySync 的 Redo 日志解析能力提供了高性能、低影响的同步方案</strong>。

- 对于 <strong>单机环境</strong>，接受集中部署以换取最低的源端开销。
- 对于 <strong>RAC 和 RAC One Node 环境</strong>，利用 ASM 支持实现分离部署，提升架构灵活性。
- 对于 <strong>DG/ADG 架构</strong>，明确源端必须是主机，避免配置错误。

通过合理选择解析方式和部署架构，企业可以在保障源端业务稳定的前提下，实现高效、可靠的数据同步。

### Q：KFS 解析 Oracle Redo 日志时，对源端数据库的性能影响有多大？
A：对源端性能影响极小。KFS 的 Redo 解析是在 KFS 进程本地进行的，不依赖 Oracle 内部的 LogMiner 视图或高负载查询，因此不会显著增加源端 CPU 或 IO 负担。

### Q：如果我的 Oracle 是 RAC 架构，KFS 可以部署在远程吗？
A：可以。Oracle RAC 使用 ASM 存储 Redo 日志，KFS 可以通过配置 ASM 参数在远程机器上访问日志，支持分离部署。

### Q：Redo 解析和 LogMiner 解析，我该选哪一个？
A：一般建议使用 Redo 解析。它解析效率高、对源端影响小且支持断点续传。只有在特定架构限制下（如某些分离部署且不想配置 ASM 的 RAC 场景），才考虑 LogMiner。

### Q：我可以从 Oracle DG 备机同步数据到金仓吗？
A：不可以。KFS 不支持以 Oracle DG 备机（Standby）作为源端，因为备机处于 Mount 状态。必须以 DG/ADG 主机（Primary）作为源端。

### Q：KFS 全量搬迁 Oracle 数据到金仓的速度是多少？
A：KFS 全量搬迁的对外口径性能约为 200G/小时。具体性能受硬件和网络影响，需结合现场环境评估，不可简单线性外推。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
