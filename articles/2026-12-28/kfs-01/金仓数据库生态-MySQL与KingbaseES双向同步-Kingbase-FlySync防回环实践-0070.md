# 金仓数据库生态｜MySQL与KingbaseES双向同步：Kingbase FlySync防回环实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/be2a2e5d-54eb-4fe8-a2f5-654a4991a455.webp)


在构建高可用数据中心或实现跨地域容灾时，架构师常常面临一个棘手的场景：如何让 MySQL 生产库与 KingbaseES 分析库之间保持实时数据一致，且数据流向是双向的？

传统的单向同步容易解决，但一旦涉及双向数据流，<strong>数据回环（Loop）</strong> 就成了最大的技术陷阱。如果 A 库的变更同步到 B 库，B 库又将其视为新变更同步回 A 库，数据将无限循环复制，最终导致主键冲突、死锁甚至数据库崩溃。

当你需要建立 MySQL 与 KingbaseES 之间的双向同步链路时，电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）提供了一套成熟的防回环机制。它允许你在两个异构数据库之间建立互为源端和目标端的数据链路，同时通过特定参数控制复制进程，确保数据只向前流动，不产生自我循环。这不仅是为了解决同步问题，更是为了在双活容灾场景中保障业务数据的一致性。

## 双向同步的核心挑战：为什么防回环至关重要？

在大多数企业架构中，双向同步通常用于以下场景：一是<strong>双活容灾</strong>，两地数据中心同时对外提供服务，任何一方均可写入；二是<strong>异构数据集成</strong>，例如将 MySQL 的业务数据实时同步至 KES 进行复杂分析，同时将 KES 的清洗后结果或用户画像反馈回 MySQL 供前端应用使用。

然而，这种架构天然存在“回环”风险。以 MySQL 到 KES 的同步为例，当 KFS 捕获 MySQL 的 DDL（如 `CREATE`）或 DML（如 `INSERT`）并写入 KES 时，KES 作为目标库接收了数据。如果 KFS 在 KES 端也启动了监听并开启了复制进程（Replicator），KES 中新增的这条记录会被视为“本地变更”，进而被同步回 MySQL。

<strong>如果不加以控制，这种 A->B->A 的循环会在几秒内耗尽数据库资源。</strong>

许多初学者试图通过物理隔离或防火墙规则来阻断回环，但这往往导致同步链路断裂或配置极其复杂。KFS 的方案优势在于，它不依赖网络层隔离，而是通过<strong>逻辑层面的参数控制</strong>，在复制引擎内部直接拦截回环数据。这意味着你可以放心地建立双向链路，而无需担心数据自我繁殖。

## KFS 方案：建立双向链路并阻断回环

要实现 MySQL 与 KingbaseES 的双向同步，你需要在两端分别部署 KFS 实例，并配置互为源端和目标端的一对一数据链路。

### 1. 拓扑结构与链路建立

KFS 支持多种同步拓扑，包括 1 对 1、1 对多、多对 1 及级联同步。在双向同步场景下，本质上是建立两条独立的 1 对 1 链路：

- <strong>链路 1</strong>：MySQL 作为源端，KingbaseES 作为目标端。
- <strong>链路 2</strong>：KingbaseES 作为源端，MySQL 作为目标端。

这种对称结构允许数据在两个异构数据库间自由流动。由于 MySQL 和 KingbaseES 在语法和存储引擎上存在差异，KFS 的异构转换引擎负责处理 DDL 和 DML 的语法转换（例如 MySQL 的自增主键策略与 KingbaseES 的序列机制转换）。

### 2. 关键防回环配置

防止回环的核心在于控制目标端数据库是否将“来自 KFS 的写入”再次触发同步。在 MySQL 中，这通常通过 `binlog` 和过滤机制配合 KFS 的捕获逻辑来实现；而在 KingbaseES 端，KFS 通过特定的运行时参数来禁用复制进程对特定事件的响应。

<strong>在 KingbaseES 端（作为双向链路中的目标端时），必须配置参数 `property=replicator.log.slave.updates=false`。</strong>

这一配置的含义是：当 KFS 将数据写入 KingbaseES 时，KingbaseES 内部的复制日志进程（Replicator）将忽略这些由“从库（slave）”身份写入的更新操作，不再将其记录为需要向外同步的变更。

| 配置项 | 值 | 作用机制 | 适用节点 |
| :--- | :--- | :--- | :--- |
| `replicator.log.slave.updates` | `false` | 禁止复制进程记录由同步导入的数据更新 | KingbaseES 端（作为目标时） |
| `replicator.log.slave.updates` | `true` | 允许复制进程记录更新（默认行为，易导致回环） | KingbaseES 端（需手动修改） |

> <strong>注意</strong>：在 MySQL 端，KFS 通过捕获 binlog 并过滤掉由 KFS 自身写入的 binlog 事件来实现防回环。通常 KFS 会在写入 MySQL 时标记特定的 binlog 格式或使用 `binlog_do_db` 配合过滤规则，确保只有源端业务产生的变更被捕获，而 KFS 同步过来的数据不被二次捕获。虽然 MySQL 侧的 binlog 过滤较为复杂，但 KFS 的部署向导会自动处理这一逻辑，用户只需确保在双向同步中，<strong>两端均正确配置了防回环逻辑</strong>。

### 3. 部署流程简述

1.  <strong>安装 KFS</strong>：在 MySQL 服务器和 KingbaseES 服务器上分别安装 Kingbase FlySync 软件。
2.  <strong>配置源端</strong>：
    -   在 MySQL 端配置 KFS 连接池，指向本地 MySQL 实例，设置捕获 Binlog。
    -   在 KingbaseES 端配置 KFS 连接池，指向本地 KingbaseES 实例，设置捕获日志。
3.  <strong>配置目标端</strong>：
    -   在 MySQL 端配置 KFS 连接器，指向远程 KingbaseES 实例。
    -   在 KingbaseES 端配置 KFS 连接器，指向远程 MySQL 实例。
4.  <strong>应用防回环参数</strong>：
    -   在 KingbaseES 端的 KFS 服务配置中，添加 `property=replicator.log.slave.updates=false`。
    -   验证 MySQL 端的 binlog 过滤规则是否生效（通常 KFS 自动处理，无需手动干预 binlog 参数，但需确认同步数据未被重复捕获）。
5.  <strong>启动与校验</strong>：启动两端同步任务，观察日志确认无重复插入错误。

## 价值与边界：何时使用，有何限制？

### 业务价值

-   <strong>实时双活容灾</strong>：通过双向同步，企业可以在两地数据中心同时写入数据。当一地发生故障时，另一地可立即接管业务，无需数据迁移或延迟同步等待。
-   <strong>异构数据实时集成</strong>：无需等待 T+1 的离线 ETL 任务。MySQL 中的交易数据实时进入 KingbaseES，支持实时风控、实时报表，提升业务响应速度。
-   <strong>解耦源库压力</strong>：复杂的分析查询可在 KingbaseES 上执行，避免对 MySQL 生产库造成性能冲击，同时通过同步保持 KingbaseES 数据的最新性。

### 适用条件与限制

-   <strong>版本要求</strong>：双向同步功能在 Kingbase FlySync V001R006C003B20220107 及后续版本中经过验证。请确保两端 KFS 版本一致或兼容。
-   <strong>性能瓶颈</strong>：双向同步会增加两端数据库的负载。源端需处理 binlog 捕获，目标端需处理数据写入和防回环过滤。<strong>建议在 1C2G 环境下，增量同步能力约为 50G/天</strong>；若需更高吞吐量，需评估服务器资源并考虑并行同步策略。全量搬迁场景下，KFS 对外口径约为 200G/小时，但双向同步主要关注增量，性能指标需结合实际网络带宽和数据库 IO 能力评估。
-   <strong>冲突解决</strong>：双向同步中，若两端同时对同一行数据进行更新，会产生数据冲突。KFS 支持基于时间戳的“最后写入胜出”或“自定义冲突处理策略”，但<strong>用户需在应用层或 KFS 配置中明确冲突解决规则</strong>，否则可能导致数据不一致。
-   <strong>不支持核心交易的双向实时写入</strong>：虽然技术上行得通，但在高并发核心交易系统中，双向同步可能导致主键冲突或锁竞争。通常建议采用<strong>单向同步（主从）+ 读写分离</strong>，或仅在非核心数据、分析数据、用户画像等非冲突密集型场景使用双向同步。

## FAQ

### Q：双向同步中，如何确保 MySQL 和 KingbaseES 之间的数据不会无限循环？
A：通过配置防回环参数实现。在 KingbaseES 端设置 `property=replicator.log.slave.updates=false`，禁止复制进程记录由同步导入的数据；在 MySQL 端，KFS 通过过滤 binlog 中由自身写入的事件，确保只有源端业务数据被捕获，从而阻断 A->B->A 的循环。

### Q：KFS 双向同步支持哪些数据类型和语法转换？
A：KFS 支持 MySQL 和 KingbaseES 之间的 DDL（如 `CREATE`, `ALTER`）和 DML（如 `INSERT`, `UPDATE`, `DELETE`）同步。它会自动处理异构语法差异，例如 MySQL 的自增主键与 KingbaseES 序列的映射，以及字符集转换。但复杂存储过程或触发器可能需手动适配。

### Q：双向同步对数据库性能有何影响？
A：双向同步会增加两端数据库的 CPU 和 IO 负载。源端需实时解析 binlog/日志，目标端需执行写入并触发防回环过滤。在 1C2G 测试环境下，增量同步约为 50G/天。生产环境建议根据数据量评估资源，必要时启用并行同步或优化网络带宽。

### Q：如果两端同时修改同一数据行，KFS 如何处理？
A：KFS 支持冲突检测与解决机制。默认情况下，可配置基于时间戳的“最后写入胜出”策略。用户也可在 KFS 中配置自定义冲突处理逻辑，如忽略更新、记录冲突日志或触发告警。需提前规划冲突处理策略，避免数据静默丢失。

### Q：KFS 双向同步是否支持跨隔离网闸？
A：支持。KFS 支持跨网段及跨隔离装置同步。通过配置适当的网络端口（如 HTTP 8089/8088，HTTPS 8088/8089，Manager HTTP 8090）和防火墙规则，KFS 可穿透网闸进行数据交换，确保在安全隔离环境中仍可实现双向同步。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
