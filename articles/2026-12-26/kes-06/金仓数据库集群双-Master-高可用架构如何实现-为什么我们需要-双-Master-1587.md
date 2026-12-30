# 金仓数据库集群双 Master：高可用架构如何实现：为什么我们需要“双 Master”？

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6ae53167-0cc1-4eea-aa69-4f564abdf6a8.webp)


你是否经历过这种令人窒息的时刻：业务高峰期，数据库主节点突然宕机，应用端疯狂报错“连接被拒绝”，运维团队在黑暗中手忙脚乱地切换备库，而业务中断时间长达半小时甚至更久。对于许多开发者而言，这种“单点故障”的恐惧是悬在头顶的达摩克利斯之剑。传统的主备架构虽然简单，但在高可用要求极高的场景中，主库一旦“独木难支”，整个业务链条就会瞬间瘫痪。

为了解决这个痛点，业界开始探索更健壮的架构模式，其中“双 Master”或“多主”架构因其高并发处理能力和无单点故障的特性，成为了许多大型系统的首选。然而，真正的“双 Master”不仅仅是两个数据库实例的简单并列，它背后涉及到复杂的数据一致性协议、冲突解决机制以及应用层的无感切换逻辑。在电科金仓的 KingbaseES 高可用架构体系中，这种高可用不仅仅是理论概念，而是通过具体的集群组件落地的工程实践。

## 为什么我们需要“双 Master”？

在传统的数据库高可用方案中，最常见的是“一主一备”或“一主多备”模式。在这种模式下，主库（Primary）承担所有的读写请求，备库（Standby）仅通过日志或物理流复制同步数据，处于待命状态。

这种架构的致命弱点在于：
1.  <strong>资源闲置</strong>：备库在大部分时间处于空闲状态，计算资源浪费严重。
2.  <strong>性能瓶颈</strong>：所有写入压力集中在主库，一旦写入成为瓶颈，备库无法分担。
3.  <strong>切换风险</strong>：虽然自动故障转移（Failover）技术已经成熟，但在切换过程中，仍可能存在短暂的服务不可用或数据一致性问题。

“双 Master”架构的核心价值在于<strong>“并发写入”</strong>与<strong>“无缝容灾”</strong>。想象一下，如果两个节点都能同时接受写入请求，那么系统的吞吐量理论上可以翻倍；同时，如果其中一个节点宕机，另一个节点可以立即接管全部流量，实现真正的业务连续性。

## 概念解析：什么是真正的双 Master？

在深入技术细节之前，我们需要澄清一个概念误区。在数据库领域，“双 Master”通常有两种实现路径：

1.  <strong>多主集群（Multi-Master Cluster）</strong>：如 KingbaseES RAC。多个节点共享同一份存储，通过缓存一致性协议保证数据强一致性。所有节点都可以读写，应用通过连接池或驱动配置可实现透明访问。这是最接近“真正双 Master”的实现。
2.  <strong>读写分离集群（Read/Write Cluster）</strong>：如 Kingbase RWC。虽然从应用角度看，备库也可以提供查询服务，但在传统定义中，备库通常只读。然而，通过特定的配置和中间件，部分场景下可实现主备互备或主主同步。

电科金仓提供的双 Master 高可用方案，主要依托于 <strong>KingbaseES RAC</strong> 和 <strong>Kingbase RWC</strong> 两种核心技术栈。前者适合高并发、强一致性的场景；后者适合读多写少、需要负载均衡的场景。

## 技术原理：双 Master 如何实现高可用？

要实现真正的高可用双 Master，必须解决三个核心问题：<strong>数据同步</strong>、<strong>故障检测</strong>、<strong>仲裁与切换</strong>。

### 1. 数据同步与一致性

在 KingbaseES RAC 架构中，实现双 Master 的核心是<strong>共享存储</strong>与<strong>缓存交换技术</strong>。

-   <strong>共享存储</strong>：所有节点访问同一份物理数据文件。这意味着不存在“主库写，备库同步”的延迟问题，所有节点看到的数据是实时一致的。
-   <strong>缓存一致性协议</strong>：当节点 A 修改了数据块，节点 B 必须立即失效其缓存中的该数据块，并从节点 A 或共享存储中获取最新数据。这种机制通过缓存一致性协议确保了多节点并发写入时的数据强一致性。

而在 Kingbase RWC 架构中，实现高可用的基础是<strong>物理流复制</strong>。主库将 WAL（Write-Ahead Log）日志实时发送给备库。虽然传统上备库只读，但在高可用集群中，通过守护进程（Guardian）的监控，一旦主库宕机，备库可以迅速提升为主库，从而实现“逻辑上的双 Master”互备。

### 2. 故障检测与仲裁

双 Master 架构最怕的是“脑裂”（Split-Brain），即两个节点都认为自己是对的，导致数据冲突。

-   <strong>集群资源管理</strong>：在 Kingbase RWC 中，通过集群管理软件（如 Watchdog 或 Clusterware）进行节点状态监控和仲裁，防止脑裂。当主备节点对心跳状态不一致时，集群管理器拥有最终裁决权。
-   <strong>集群资源管理</strong>：KingbaseES Clusterware 负责管理集群成员状态，自动处置故障。它通过底层资源管理器（如 Pacemaker）实现服务的自动漂移和切换。

### 3. 应用层透明接入

高可用不仅是数据库的事，应用层必须能够无感接入。

KingbaseES 的 JDBC 驱动支持<strong>多主机地址连接</strong>。在双 Master 配置中，应用连接字符串中会包含所有可用节点的地址。驱动会根据配置策略（如 `targetServerType=master`）自动选择主节点进行写入，或在主节点故障时自动切换到备节点（若配置为互备）。

以 KingbaseES RAC 为例，其架构设计如下：

| 组件 | 角色 | 功能描述 |
| :--- | :--- | :--- |
| <strong>Node 1</strong> | RAC 节点 | 提供读写服务，共享存储访问 |
| <strong>Node 2</strong> | RAC 节点 | 提供读写服务，共享存储访问 |
| <strong>Clusterware</strong> | 资源管理 | 监控节点状态，故障自动切换 |
| <strong>Shared Storage</strong> | 数据存储 | 所有节点共享的物理数据文件 |

## 实践应用：KingbaseES 中的高可用落地

在实际项目中，如何构建一个高可用的双 Master 集群？我们以电科金仓的两种主流方案为例。

### 方案一：KingbaseES RAC —— 共享存储多主架构

<strong>适用场景</strong>：高并发交易、强一致性要求极高的核心业务系统。

<strong>实现步骤</strong>：
1.  <strong>部署共享存储</strong>：配置 SAN 或分布式文件系统，确保所有 RAC 节点挂载同一份数据目录。
2.  <strong>安装 RAC 软件</strong>：在多个节点安装 KingbaseES，并配置 RAC 组件。
3.  <strong>配置缓存一致性</strong>：调整 `cache_size` 等参数，优化节点间数据交换效率。
4.  <strong>应用接入</strong>：使用 JDBC 多主机 URL 连接集群，如 `jdbc:kingbase8://node1:54321,node2:54321/db?targetServerType=master`。

<strong>优势</strong>：
-   <strong>真正的多写</strong>：所有节点均可写入，吞吐量线性扩展。
-   <strong>无数据同步延迟</strong>：基于共享存储，无需日志复制，数据强一致。
-   <strong>高扩展性</strong>：支持增加节点以提升性能。

### 方案二：Kingbase RWC —— 读写分离与互备架构

<strong>适用场景</strong>：读多写少、需要负载均衡、对一致性要求稍低但要求高可用的场景。

<strong>实现步骤</strong>：
1.  <strong>部署主备集群</strong>：配置一个主节点（Primary）和一个或多个备节点（Standby）。
2.  <strong>配置流复制</strong>：确保备节点通过物理流复制实时同步主节点数据。
3.  <strong>配置读写分离</strong>：通过中间件或驱动配置，将读请求分发到备节点，写请求路由到主节点。
4.  <strong>配置自动故障切换</strong>：部署守护进程，监控主备状态。一旦主节点宕机，自动提升备节点为主节点。

<strong>优势</strong>：
-   <strong>读负载均衡</strong>：多个备节点分担读压力，提升查询性能。
-   <strong>成本低</strong>：无需共享存储，使用普通磁盘即可。
-   <strong>灵活切换</strong>：支持手动和自动切换，适应不同灾备需求。

## 关键挑战与应对

尽管双 Master 架构优势明显，但在实践中仍面临挑战：

1.  <strong>冲突解决</strong>：在多主写入场景下，不同节点可能同时修改同一行数据。KingbaseES RAC 通过<strong>乐观锁</strong>和<strong>冲突检测</strong>机制处理此类问题。当检测到冲突时，后提交的事务会回滚，应用需具备重试机制。
2.  <strong>网络分区</strong>：在分布式环境下，网络抖动可能导致节点间通信中断。KingbaseES Clusterware 通过<strong>心跳超时机制</strong>和<strong>仲裁节点</strong>快速识别并隔离故障节点，确保集群整体可用性。
3.  <strong>数据备份</strong>：高可用不等于备份。在双 Master 架构中，仍需定期备份数据。KingbaseES 提供 <strong>sys_rman</strong> 备份恢复工具，支持在线备份和增量备份，确保数据可恢复。

## 结语

金仓数据库集群双 Master 高可用架构的实现，本质上是<strong>共享存储一致性</strong>与<strong>故障自动转移</strong>技术的深度融合。无论是通过 KingbaseES RAC 实现真正的多主并发，还是通过 Kingbase RWC 实现读写分离与主备互备，其核心目标都是消除单点故障，保障业务连续性。对于开发者而言，理解这些底层架构原理，有助于在系统设计时做出更合理的技术选型。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
