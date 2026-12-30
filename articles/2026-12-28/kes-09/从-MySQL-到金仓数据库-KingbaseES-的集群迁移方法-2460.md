# 从 MySQL 到金仓数据库（KingbaseES）的集群迁移方法

将 MySQL 集群迁移至金仓数据库（KingbaseES）的核心结论是：必须采用“逻辑迁移+全量快照+增量追平+双写验证”的组合策略，而非简单的物理文件拷贝。由于 MySQL 与 KingbaseES 在存储引擎、事务隔离级别及 SQL 语法特性上存在底层差异，直接迁移会导致数据一致性风险或功能失效。成功的关键在于建立标准化的数据映射机制，通过 DTS（数据传输服务）或自研中间件实现实时同步，并在割接前完成严格的业务兼容性测试与回滚预案演练。

## 迁移前的架构评估与差异分析

在启动迁移项目前，首要任务是深入分析源端 MySQL 集群与目标端金仓数据库（KingbaseES）的技术差异。MySQL 默认使用 InnoDB 存储引擎，支持行级锁和 MVCC（多版本并发控制），而 KingbaseES 基于 PostgreSQL 内核开发，同样支持 MVCC，但在锁机制、事务日志结构（WAL vs Redo Log）以及字符集处理上存在显著不同。

具体而言，需重点评估以下技术点：
1.  **数据类型映射**：MySQL 中的 `TINYINT`、`BLOB` 等类型在 KingbaseES 中需映射为 `SMALLINT`、`BYTEA` 或 `TEXT`。需检查应用中是否存在对二进制数据或特定整型范围的强依赖。
2.  **SQL 语法兼容性**：MySQL 允许非标准 SQL 写法（如隐式类型转换、特定函数别名），而 KingbaseES 遵循更严格的 SQL 标准。需使用 KingbaseES 提供的兼容性工具或第三方扫描工具，对存量 SQL 语句进行预扫描，标记不兼容语法。
3.  **高可用架构差异**：MySQL 集群常基于 MGR 或主从复制，而 KingbaseES 提供基于流复制的高可用方案（如 KHA 或基于 Patroni 的定制方案）。需规划好新集群的节点角色（主备、只读副本）及负载均衡策略。

此阶段应输出《数据兼容性分析报告》，明确哪些功能需要代码改造，哪些可以直接迁移，从而确定迁移范围和工作量。

## 数据迁移实施步骤

数据迁移是核心环节，建议分为全量迁移和增量同步两个阶段执行，以确保业务连续性。

### 1. 全量数据迁移
利用 KingbaseES 提供的 `sys_dump` 或 `dts` 工具，将 MySQL 的历史数据导出并导入至 KingbaseES 集群。
*   **导出**：在 MySQL 端使用 `mysqldump` 或 `mydumper` 进行多线程逻辑备份，确保事务一致性。
*   **导入**：在 KingbaseES 端使用 `sys_restore` 或 `dts` 导入数据。若数据量较大，建议关闭 KingbaseES 的目标表索引，待数据导入完成后重建索引，以提升导入效率。
*   **校验**：导入后，立即执行行数比对（Row Count）和关键聚合值比对（如 SUM、AVG），确保数据零丢失。

### 2. 增量数据同步
全量迁移完成后，源端 MySQL 可能仍在产生新数据。需启动增量同步通道。
*   **配置 Binlog**：确保 MySQL 端开启 `binlog_format=ROW` 和 `binlog_row_image=FULL`，以捕获所有数据变更。
*   **建立同步链路**：使用支持 MySQL 到 KingbaseES 的数据同步工具（如 DTS 或开源的 Canal + Kafka + KingbaseES Writer），将 MySQL 的 Binlog 实时转换为 KingbaseES 可执行的 DML 语句。
*   **延迟监控**：实时监控同步延迟（Lag），确保在割接前，增量数据追平至秒级甚至毫秒级延迟。

## 应用改造与兼容性验证

数据迁移完成不代表业务可用，必须对应用层进行适配和验证。

### 1. 驱动与连接池配置
将应用中的 JDBC/ODBC 驱动由 MySQL Connector 替换为 KingbaseES 驱动。注意检查连接字符串参数，如字符集设置（`characterEncoding`）、时区配置（`serverTimezone`）等，确保与 KingbaseES 默认设置一致。

### 2. SQL 语句修正
针对迁移前扫描出的不兼容 SQL，进行代码级改造。
*   **函数替换**：如 MySQL 的 `IFNULL` 需改为 KingbaseES 的 `COALESCE`；`GROUP_CONCAT` 需改为 `STRING_AGG`。
*   **分页语法**：MySQL 使用 `LIMIT offset, size`，KingbaseES 同样支持，但需注意性能差异，建议在大数据量下使用游标或基于 ID 的分页。

### 3. 验证与验收方法
*   **功能测试**：在 KingbaseES 环境中部署应用，执行核心业务用例，对比输出结果与 MySQL 环境是否一致。
*   **性能测试**：进行基准压力测试，监控 KingbaseES 集群的 CPU、I/O、锁等待时间。若性能不达标，需调整 KingbaseES 的参数（如 `shared_buffers`、`work_mem`）或优化 SQL。
*   **一致性校验**：编写自动化脚本，随机抽取业务表数据进行哈希比对，确保数据最终一致性。

## 割接策略与风险控制

割接是迁移的最后一步，必须制定详尽的应急预案。

### 1. 割接窗口选择
选择业务低峰期（如凌晨）进行割接。提前发布维护公告，暂停非核心写操作。

### 2. 双写与流量切换
*   **方案 A（推荐）**：在割接前，应用层开启双写（同时写 MySQL 和 KingbaseES），确保 KingbaseES 数据实时最新。割接时，只需将读流量切换至 KingbaseES，并停止写 MySQL。
*   **方案 B（快速切换）**：若双写成本高，可在割接时刻，暂停 MySQL 写入，等待增量同步追平后，直接切换应用连接地址至 KingbaseES。

### 3. 回滚预案
若割接后出现严重故障，必须能在 15 分钟内回滚至 MySQL。
*   **准备**：保留 MySQL 集群在割接前的最终状态快照。
*   **执行**：一旦 KingbaseES 出现不可恢复错误，立即将应用连接切回 MySQL 地址，并确认 MySQL 数据未被新事务污染。

### 4. 风险提示
*   **数据丢失风险**：增量同步延迟可能导致少量数据丢失。需在割接前确认延迟为 0，或接受极小范围的数据差异并手动补偿。
*   **性能抖动风险**：KingbaseES 的查询优化器与 MySQL 不同，某些复杂查询可能变慢。需提前识别慢 SQL 并建立索引。
*   **事务隔离差异**：MySQL 默认隔离级别为 Repeatable Read，KingbaseES 默认为 Read Committed。若应用强依赖 Repeatable Read，需在 KingbaseES 中调整会话级或事务级隔离级别，否则可能出现幻读现象。

迁移是一项系统工程，需技术团队、业务团队和运维团队紧密协作。通过严谨的评估、分步实施和充分的验证，可确保从 MySQL 到金仓数据库（KingbaseES）的平滑过渡。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
