# 金仓数据库生态｜PostgreSQL至KingbaseES迁移：Kingbase FlySync增量同步架构设计

在金融核心系统升级或政务数据治理项目中，<strong>将 PostgreSQL 迁移至金仓数据库（KingbaseES）</strong> 往往面临“停机窗口极短”与“业务连续性要求极高”的双重挑战。传统的“停机全量搬迁”模式已无法满足现代互联网或高频交易场景的需求。为了实现平滑过渡，业界普遍采用“存量全量迁移 + 增量实时同步 + 快速切换”的架构模式。

在这种架构中，<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 并非唯一的工具，而是作为增量同步的核心组件，与迁移执行工具 KDTS-plus 协同工作。KFS 独立于数据库运行，不承载业务数据存储与查询，专门负责异构数据源之间的实时、增量数据同步、断点续传、数据一致性比对和修复。

本文将拆解这一混合架构的设计细节，明确各阶段的技术选型理由，并指出实施中的关键风险点。

## 架构全景：存量与增量的接力赛

在 PostgreSQL 迁移至 KingbaseES 的方案中，数据流动被划分为两个截然不同的阶段：<strong>存量数据搬迁</strong>与<strong>增量数据同步</strong>。

<strong>存量数据搬迁</strong>是基础。由于 PostgreSQL 与 KingbaseES 在底层存储引擎、系统表结构以及 PL/SQL 兼容性上存在差异，直接复制文件是不可行的。此时，应选用 <strong>KDTS-plus</strong>（金仓数据库数据迁移平台）作为主要执行工具。KDTS-plus 能够覆盖绝大多数数据库对象（表、索引、视图、存储过程等）的迁移。

<strong>增量数据同步</strong>是保障业务不停机的关键。在 KDTS-plus 完成全量搬迁后，PostgreSQL 源端仍在持续产生新的写入操作。此时，<strong>KFS</strong> 启动增量捕获机制，实时读取 PostgreSQL 的 WAL（Write-Ahead Log）或逻辑复制流，将新增数据实时同步至目标端 KingbaseES。

这种“接力”设计的核心价值在于：利用 KDTS-plus 处理复杂的对象转换和海量历史数据清洗，利用 KFS 处理高频、低延迟的增量数据流，两者各司其职，避免了单一工具在“全量+增量”混合负载下的性能瓶颈。

## 阶段一：存量数据迁移（KDTS-plus 主导）

### 1. 实施内容
- <strong>对象扫描与兼容性分析</strong>：使用 KDTS 进行对象扫描，识别 PostgreSQL 特有的语法或扩展功能。
- <strong>全量搬迁</strong>：通过 KDTS-plus 将 PostgreSQL 的存量数据搬迁至 KingbaseES。
- <strong>断点记录</strong>：在搬迁结束时，记录当前 PostgreSQL 的事务 SCN 或时间戳，作为增量同步的起点。

### 2. 耗时与风险
- <strong>耗时</strong>：取决于数据量。在标准服务器环境下，全量搬迁性能约为 <strong>200G/小时</strong>（基于200G/小时的标准测试条件，非1C2G极限环境）。
- <strong>风险</strong>：
    - <strong>对象兼容性</strong>：PostgreSQL 的某些高级特性（如特定的 JSONB 操作、自定义类型）可能在 KingbaseES 中需要适配。
    - <strong>数据一致性</strong>：全量搬迁期间，若源端无业务写入，则一致性较好；若有写入，需确保搬迁过程中的数据快照一致性。

### 3. 验收标准
- 所有表结构、索引、约束在 KingbaseES 中创建成功。
- 存量数据行数与源端一致，抽样校验通过。
- 记录最终的 SCN 或时间戳，用于后续 KFS 初始化。

> ⚠️ <strong>注意</strong>：此处最容易出问题的是<strong>对象兼容性</strong>。KDTS-plus 虽支持大部分对象，但对于复杂的 PL/SQL 逻辑或 PostgreSQL 特有的扩展，可能需要手动调整。建议在迁移前进行充分的兼容性扫描，并预留改造时间。

## 阶段二：增量同步架构设计（KFS 核心）

### 1. 架构组件
- <strong>源端捕获器（Source Capture）</strong>：连接 PostgreSQL，解析 WAL 日志或逻辑复制流，提取 DML 操作（Insert/Update/Delete）。
- <strong>传输通道（Transport）</strong>：将捕获的数据通过内部队列或网络传输至目标端。
- <strong>目标端应用器（Target Apply）</strong>：在 KingbaseES 端重放 DML 操作，确保数据一致性。
- <strong>监控与校验中心</strong>：实时监控同步延迟、吞吐量，并执行数据一致性比对。

### 2. 为什么选择 KFS 进行增量同步？
- <strong>断点续传能力</strong>：在长距离传输或网络波动场景下，KFS 支持断点续传，避免重复同步导致的数据膨胀或性能下降。
- <strong>异构适配</strong>：KFS 内置了针对 PostgreSQL 到 KingbaseES 的映射规则，自动处理类型转换（如 PostgreSQL 的 `TIMESTAMP` 到 KingbaseES 的 `TIMESTAMP`）。
- <strong>一致性保障</strong>：KFS 提供数据一致性比对和修复机制，确保在切换前，目标端数据与源端最终一致。

### 3. 配置关键点
- <strong>源端配置</strong>：启用 PostgreSQL 的逻辑复制槽（Logical Replication Slot），确保 WAL 日志不被过早清理。
- <strong>目标端配置</strong>：KingbaseES 端需开启相应的接收服务，并配置足够的 I/O 吞吐以应对实时写入。
- <strong>网络隔离</strong>：若源端与目标端处于不同网络区域，需配置安全传输通道（如 HTTPS 或专线），并确保端口（如默认 8089/8090/8091）在防火墙中开放。

> ⚠️ <strong>注意</strong>：<strong>WAL 日志保留策略</strong>是增量同步的“生死线”。若 PostgreSQL 配置了过短的 `wal_keep_size` 或自动清理策略，可能导致 KFS 捕获器无法找到所需的 WAL 日志，从而中断同步。务必在迁移前调整源端 WAL 保留策略。

## 阶段三：数据校验与快速切换

### 1. 实施内容
- <strong>全量校验</strong>：在增量同步稳定后，执行全量数据一致性比对。
- <strong>增量追赶</strong>：确保所有历史增量数据已应用完毕。
- <strong>业务切换</strong>：将应用连接从 PostgreSQL 切换至 KingbaseES。

### 2. 风险与验收
- <strong>风险</strong>：切换瞬间的“数据丢失”或“重复写入”。
- <strong>验收</strong>：
    - 同步延迟低于业务容忍阈值（如 < 1 秒）。
    - 数据一致性比对结果 100% 通过。
    - 应用切换后，业务功能正常，无报错。

### 3. 切换策略
- <strong>双写方案</strong>：在切换前，应用层同时写入 PostgreSQL 和 KingbaseES，由 KFS 负责将 PostgreSQL 的变更同步到 KingbaseES，确保目标端数据实时最新。
- <strong>快速切换</strong>：当 KFS 同步延迟极低时，可直接切换 DNS 或负载均衡器指向 KingbaseES，随后关闭对 PostgreSQL 的写入。

## 架构优势总结

KFS 的<strong>独立于数据库运行的数据同步软件</strong>特性，使得其在异构迁移场景中具有独特优势：
1. <strong>解耦</strong>：同步逻辑与业务逻辑解耦，不影响源端和目标的数据库性能。
2. <strong>灵活</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列，适应复杂的企业数据架构。
3. <strong>可靠</strong>：内置断点续传和一致性校验，确保数据不丢不重。

通过 KDTS-plus 与 KFS 的协同，PostgreSQL 迁移至 KingbaseES 不再是“一刀切”的停机操作，而是一次平滑、可控、可回滚的工程实践。

### Q：PostgreSQL 迁移到 KingbaseES 时，KDTS-plus 和 KFS 分别负责什么？
A：KDTS-plus 负责存量数据的全量搬迁和复杂对象（如存储过程、函数）的转换；KFS 负责迁移后的增量数据实时同步、断点续传和数据一致性校验。

### Q：KFS 支持哪些 PostgreSQL 到 KingbaseES 的同步方式？
A：KFS 支持基于日志（WAL/逻辑复制）的增量同步，可实现实时数据捕获和应用，确保目标端与源端数据最终一致。

### Q：迁移过程中如何保证数据一致性？
A：通过 KDTS-plus 进行全量搬迁后的抽样校验，以及 KFS 的实时增量同步和数据一致性比对机制，确保在切换前数据完全一致。

### Q：如果同步中断，KFS 能否恢复？
A：可以。KFS 支持断点续传功能，在中断后重新连接时，可从断点处继续同步，无需从头开始。

### Q：KFS 的性能瓶颈通常在哪里？
A：性能瓶颈通常出现在源端 WAL 日志解析、网络传输带宽以及目标端 KingbaseES 的写入吞吐能力上。需根据实际数据量调整 KFS 线程数和网络配置。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
