# 金仓数据库｜KES前面要不要挂连接池（pgbouncer类）？推荐什么配置？

在部署金仓数据库（KingbaseES）时，是否在前端挂载 pgbouncer 类连接池，核心结论取决于应用架构的连接模式。对于高并发、短连接、事务粒度细的互联网型或微服务架构，强烈建议挂载连接池以缓解数据库连接资源消耗；对于长连接、大事务、复杂查询的桌面型或传统单体应用，直接连接往往性能更优且延迟更低。pgbouncer 作为轻量级代理，通过连接复用机制显著降低 KingbaseES 后端进程创建开销，但需严格配置事务模式以保障数据一致性。

## 连接池的技术机制与适用场景分析

金仓数据库（KingbaseES）基于多进程架构，每个客户端连接对应一个后端服务进程。当并发连接数激增时，频繁创建和销毁进程会消耗大量 CPU 和内存资源，并引发上下文切换开销。pgbouncer 类连接池工作在应用与数据库之间，作为 TCP 代理层，它维护一个固定的连接池集合。当应用发起连接请求时，pgbouncer 从池中分配一个已建立的 KingbaseES 连接；若池为空，则根据配置新建连接或等待。

适用场景主要分为两类。第一类是高并发短连接场景，如 Web 应用、微服务网关、批量数据处理任务。此类场景下，应用生命周期内可能发起数百次短事务，若直接连接 KingbaseES，连接建立和销毁的开销远超 SQL 执行时间。挂载 pgbouncer 可将连接复用率提升至数十倍，显著降低数据库负载。第二类是长连接或大事务场景，如桌面客户端、后台批处理脚本、复杂报表生成。此类场景下，连接保持时间长，事务跨度大，若使用 pgbouncer 的事务模式，可能导致连接在事务期间被锁定，无法服务其他请求，反而降低吞吐量。此时建议应用层直接连接 KingbaseES，或使用 pgbouncer 的会话模式（Session Mode），但这会失去连接复用的优势。

此外，需注意 pgbouncer 仅代理 TCP 连接，不解析 SQL 语义。它无法优化 SQL 执行计划，也不能替代 KingbaseES 内部的查询优化器。若应用存在严重的 SQL 性能问题，首要任务是优化 KingbaseES 索引和查询语句，而非依赖连接池解决。

## 推荐配置策略与实施步骤

针对金仓数据库（KingbaseES）的 pgbouncer 配置，推荐采用“事务模式”为主，“会话模式”为辅的策略。事务模式（Transaction Mode）是 pgbouncer 的核心优势所在，它允许同一个物理连接在事务结束后立即释放给其他客户端使用。

实施步骤如下：

1. **部署 pgbouncer 服务**：在应用服务器与 KingbaseES 服务器之间部署 pgbouncer。确保 pgbouncer 用户拥有足够的权限，通常只需连接权限，无需超级用户权限。
2. **配置 pgbouncer.ini**：
   - 设置 `pool_mode = transaction`。这是推荐配置，能最大化连接复用。
   - 设置 `max_client_conn`。根据应用最大并发连接数设置，建议预留 20% 缓冲，例如应用预估 1000 并发，可设为 1200。
   - 设置 `default_pool_size`。根据 KingbaseES 的 `max_connections` 和连接池模式计算。在事务模式下，一个物理连接同时只能服务于一个事务。若应用有 N 个微服务，每个服务最大并发 M，则总池大小需覆盖所有服务的峰值总和。
   - 设置 `reserve_pool_size` 和 `reserve_pool_timeout`。用于处理连接池耗尽时的紧急请求，避免应用直接报错。
3. **配置 KingbaseES 参数**：
   - 调整 `max_connections`。若使用 pgbouncer，KingbaseES 的 `max_connections` 可适当降低，因为连接数由 pgbouncer 控制。但需保留足够的连接给 pgbouncer 本身的管理连接和后台进程。
   - 确保 `log_connections` 和 `log_disconnections` 开启，以便在 KingbaseES 端审计连接行为。
4. **应用侧修改**：修改应用数据库连接字符串，指向 pgbouncer 的监听地址和端口，而非 KingbaseES 的直接地址。确保应用使用支持连接池的驱动（如 JDBC、Go-SQL-Driver 等），并配置合理的驱动层连接池参数，避免应用层和 pgbouncer 层双重池化导致的连接风暴。

## 验证方法与验收标准

部署完成后，需通过以下步骤验证配置有效性：

1. **连接复用验证**：在 pgbouncer 中启用 `stats` 功能，查询 `SHOW POOLS;`。观察 `total`（总连接数）与 `active`（活跃连接数）的比例。在事务模式下，`total` 应远小于 `max_client_conn`，表明连接被有效复用。若 `total` 接近 `max_client_conn`，说明复用率低，需检查应用是否未正确关闭连接或事务未提交。
2. **事务隔离验证**：执行跨多个短连接的事务测试。在事务模式下，pgbouncer 会在事务开始时将连接从池中移除，事务结束后归还。需确保在事务执行期间，其他客户端无法使用该物理连接，以验证隔离性。可通过 KingbaseES 的 `pg_stat_activity` 视图观察后端进程是否被正确复用。
3. **性能基准测试**：使用工具如 `sysbench` 或 `pgbench`（适配 KingbaseES 语法）进行并发测试。对比挂载 pgbouncer 前后的 TPS（每秒事务数）和 Latency（延迟）。通常，在高并发下，挂载 pgbouncer 应显著提升 TPS 并降低平均延迟。若延迟增加，需检查网络 hop 和 pgbouncer 的 `query_timeout` 设置。
4. **故障转移测试**：模拟 KingbaseES 主节点宕机或网络中断。验证 pgbouncer 是否能正确标记连接为不可用，并在 KingbaseES 恢复后自动重建连接。确保应用侧有重试机制，避免因短暂连接中断导致业务失败。

## 风险提示与运维建议

使用 pgbouncer 连接金仓数据库（KingbaseES）存在若干风险，需提前规避：

1. **事务模式下的长事务阻塞**：在事务模式下，若某个客户端持有连接进行长事务（如超过数秒），该物理连接将被锁定，无法服务其他请求。这可能导致 pgbouncer 池迅速耗尽，引发后续请求等待或超时。建议应用侧设置合理的 SQL 执行超时时间，并监控长事务。
2. **连接泄漏与资源耗尽**：若应用代码未正确关闭数据库连接，pgbouncer 会将这些“僵尸连接”保留在池中。随着时间推移，池中被无效连接占据，导致新请求无法获取连接。需定期重启 pgbouncer 或配置 `server_idle_timeout` 自动清理空闲连接。
3. **SSL 与认证兼容性**：确保 pgbouncer 与 KingbaseES 之间的认证机制一致。若 KingbaseES 使用 scram-sha-256 等复杂认证，需配置 pgbouncer 的 `auth_file` 正确映射用户。避免在 pgbouncer 层使用明文密码，确保传输安全。
4. **元数据变更同步**：KingbaseES 中的表结构变更（如 ALTER TABLE）通常即时生效。但 pgbouncer 缓存的连接可能持有旧的元数据锁或计划。建议在执行 DDL 操作时，先暂停 pgbouncer 或等待所有现有事务结束，以避免元数据不一致错误。
5. **监控缺失风险**：pgbouncer 和 KingbaseES 需分别监控。仅监控 KingbaseES 无法发现 pgbouncer 层的连接瓶颈。需部署统一监控，关注 pgbouncer 的 `waiting` 连接数、`active` 连接数、以及 KingbaseES 的 `bgwriter` 和 `checkpoint` 延迟。

综上，为金仓数据库（KingbaseES）挂载 pgbouncer 是提升高并发场景稳定性的有效手段，但需精细配置事务模式，并建立完善的监控和故障处理机制。对于非高并发场景，直接连接可能是更简单且低延迟的选择。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
