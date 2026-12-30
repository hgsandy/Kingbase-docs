# mysql 历史数据迁移至金仓数据库（KingbaseES）实战指南

将 MySQL 历史数据迁移至金仓数据库（KingbaseES）的核心结论是：迁移成功的关键在于“结构预检+分批同步+一致性校验”的闭环流程。建议采用全量逻辑导出配合增量 Binlog 同步的方式，利用 KingbaseES 对 MySQL 协议的兼容性特性，实现平滑过渡。实施前必须完成字段类型映射与字符集统一，验收阶段需通过行级数据比对与业务查询耗时测试，确保数据零丢失且性能达标。

## 迁移前评估与兼容性映射

在进行任何物理或逻辑迁移之前，首要任务是厘清源端 MySQL 与目标端金仓数据库（KingbaseES）之间的技术差异。MySQL 与 KingbaseES 虽然都遵循 SQL 标准，但在底层实现、数据类型支持及存储引擎机制上存在显著区别。MySQL 默认使用 InnoDB 引擎，而 KingbaseES 基于 PostgreSQL 内核开发，其兼容性层旨在降低从 Oracle、MySQL 等数据库迁移的门槛，但并非完全透明。

首先，需重点评估数据类型映射。MySQL 中的 `TINYINT`、`SMALLINT`、`INT` 在 KingbaseES 中通常对应 `smallint`、`int`、`bigint`，但需注意 MySQL 的 `BIT` 类型在 KingbaseES 中可能需要转换为 `bytea` 或 `boolean`，具体取决于业务语义。日期时间类型方面，MySQL 的 `DATETIME` 与 `TIMESTAMP` 在 KingbaseES 中均映射为 `timestamp`，但需注意时区处理逻辑的差异，建议在迁移前统一设置为 UTC 或应用层明确时区。

其次，字符集与排序规则（Collation）是高频痛点。MySQL 5.7/8.0 默认使用 `utf8mb4`，而 KingbaseES 默认字符集为 `UTF8`。虽然两者在编码层面兼容，但排序规则（如 `utf8mb4_general_ci`）在 KingbaseES 中需映射为相应的 `C` 或 `zh_CN` 排序规则，否则可能导致 `ORDER BY` 或 `LIKE` 查询结果不一致。

此外，需检查 MySQL 特有的语法特性，如 `LIMIT` 偏移量、`IF EXISTS` 语法、以及 MySQL 特有的函数（如 `DATE_FORMAT`）。KingbaseES 提供了 `compatibility_mode` 参数，开启后可模拟 MySQL 行为，但建议在迁移脚本中尽量使用标准 SQL，以减少对兼容模式的依赖，确保长期可维护性。

## 迁移方案设计与实施步骤

针对历史数据迁移，推荐采用“全量初始化 + 增量追平”的两阶段方案。该方案风险可控，且能最大程度减少业务停机时间。

**第一阶段：全量数据导出与导入**

1.  **结构迁移**：使用 `mysqldump --no-data` 或专门的 DDL 转换工具生成 KingbaseES 兼容的建表语句。需手动修正 MySQL 特有的语法，如将 `ENGINE=InnoDB` 移除，将 `AUTO_INCREMENT` 转换为 KingbaseES 的序列（Sequence）或 `SERIAL` 类型。
2.  **数据导出**：使用 `mysqldump --single-transaction --routines --triggers --events` 导出全量数据。`--single-transaction` 确保在 InnoDB 引擎下获得一致性快照，避免锁表。
3.  **数据导入**：将 SQL 文件导入 KingbaseES。对于大数据量，建议使用 KingbaseES 的 `ksql` 或 `kbmc` 工具，并调整 `maintenance_work_mem` 和 `work_mem` 参数以提升导入性能。若数据量极大（TB 级），可考虑使用 KingbaseES 的 `dblink` 或外部表（Foreign Table）功能，直接从 MySQL 读取数据并插入本地表，减少中间文件开销。

**第二阶段：增量同步与追平**

1.  **开启 Binlog**：确保 MySQL 开启 `binlog_format=ROW` 和 `binlog_row_image=FULL`，以支持基于行的增量同步。
2.  **部署同步工具**：使用成熟的 CDC（Change Data Capture）工具，如 Canal、Debezium 或金仓提供的数据同步组件。配置源端为 MySQL，目标端为 KingbaseES。
3.  **启动同步**：在全量导入完成后，配置同步工具从 MySQL 的指定 Binlog 位置开始同步增量数据。此时，业务可短暂停写或允许少量数据延迟，直至增量追平。
4.  **切换流量**：当同步延迟低于阈值（如 <1秒）且数据比对一致后，将应用连接指向 KingbaseES。

## 数据一致性验证与验收方法

迁移完成并非终点，数据一致性是验收的核心。必须建立多层级的验证机制，确保业务数据在迁移后准确无误。

**1. 行数与统计校验**
在迁移前后，分别对每张表执行 `SELECT COUNT(*)` 和 `SUM()`、`AVG()` 等聚合操作。对比 KingbaseES 与 MySQL 的统计结果。注意，由于浮点数精度差异，`SUM` 和 `AVG` 可能存在微小误差，建议使用 `ROUND` 函数或整数类型进行比对。

**2. 抽样数据比对**
对于关键业务表，采用抽样比对法。使用 `CHECKSUM` 或 `MD5` 对每行数据的关键字段进行哈希计算，比对两端哈希值是否一致。对于大字段（CLOB/BLOB），需单独比对文件内容或哈希值。

**3. 业务查询回归测试**
选取 Top 50 高频 SQL 语句，在 KingbaseES 中执行，对比执行计划（EXPLAIN）与结果集。重点关注涉及复杂 JOIN、子查询、窗口函数的 SQL，确保逻辑正确且执行效率可接受。若发现性能劣化，需分析执行计划，必要时调整索引或重写 SQL。

**4. 事务一致性验证**
模拟并发写入场景，验证 KingbaseES 的事务隔离级别（默认 RC 或 RR）是否满足业务需求。检查是否存在死锁或锁等待时间过长的问题。

## 风险提示与运维建议

在迁移过程中，需警惕以下风险并采取相应措施：

*   **字符集乱码风险**：尽管 UTF8 兼容，但若 MySQL 表中存在非标准字符或历史遗留的 GBK 数据，迁移后可能出现乱码。建议在迁移前对 MySQL 数据进行清洗，统一转换为 UTF8。
*   **自增主键冲突**：KingbaseES 的序列起始值可能与 MySQL 的最大 ID 不一致，导致新插入数据主键冲突。迁移完成后，务必重置 KingbaseES 中相关表的序列值为当前最大 ID + 1。
*   **时区问题**：MySQL 默认时区可能与 KingbaseES 服务器时区不同，导致时间字段偏移。建议在 KingbaseES 会话级别或全局设置 `SET timezone = 'Asia/Shanghai'`，并确保应用层时区配置一致。
*   **性能调优**：KingbaseES 的默认参数针对通用场景优化，针对 MySQL 迁移场景，可能需要调整 `shared_buffers`、`effective_cache_size` 等参数以匹配硬件资源。建议在生产环境部署前进行压力测试，以实际环境测试为准调整参数。

综上所述，mysql 历史数据迁移至金仓数据库（KingbaseES）是一项系统工程，需严谨规划、精细实施、严格验证。通过上述步骤，可实现安全、平滑的数据迁移，保障业务连续性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
