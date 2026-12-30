# 金仓数据库生态｜SQL Server 作为源端时 KingbaseES 的 CDC 开启条件与验证方法

在数据库异构迁移与实时同步场景中，SQL Server 常作为源端，KingbaseES（金仓数据库管理系统）作为目标端承载业务。若要在这一链路中启用变更数据捕获（Change Data Capture，CDC），源端 SQL Server 本身需要满足一系列前置条件，而目标端 KingbaseES 侧的表结构与同步工具的配置也必须与之匹配。本文从测试工程师视角出发，梳理 CDC 开启的硬性要求，设计对照组与反例，帮助读者自行搭建验证环境。

CDC 的核心机制是：SQL Server 将 INSERT、UPDATE、DELETE 等 DML 操作记录到一组变更表中，下游消费端通过轮询或订阅方式读取这些变更表，再写入目标库。KingbaseES 作为目标端时，同步工具（如金仓的迁移工具 KDTS 或基于逻辑复制的链路）负责将变更事件回放至目标表。因此，CDC 能否正常工作，取决于源端开启是否合规、变更表是否可被正确读取、目标端表结构是否兼容三个环节。

## SQL Server 源端开启 CDC 的前置条件

SQL Server 启用 CDC 并非一条命令即可完成，它依赖数据库级别的配置、代理作业的运行以及系统表的就绪。以下为必须逐项确认的条件：

| 序号 | 条件 | 说明 |
|------|------|------|
| 1 | SQL Server 版本与版本类型 | CDC 功能从 SQL Server 2008 起引入，但仅企业版（Enterprise）和开发版（Developer）支持；标准版（Standard）和 Web 版不支持。需确认实际部署版本的许可类型。 |
| 2 | 数据库恢复模式 | 目标数据库的恢复模式必须为"完整"（FULL）或"大容量日志"（BULK_LOGGED），简单恢复模式（SIMPLE）下 CDC 无法捕获事务日志。 |
| 3 | SQL Server Agent 服务运行中 | 启用 CDC 后，系统会自动创建捕获作业（capture job）和清理作业（cleanup job），这两个作业依赖 SQL Server Agent。若 Agent 未启动，变更表不会有数据写入。 |
| 4 | 数据库所有者权限 | 执行 `sys.sp_cdc_enable_db` 需要 db_owner 或更高级别权限；对具体表启用 CDC 同样需要相应权限。 |
| 5 | 目标表必须有主键或唯一索引 | 若表没有主键，启用 CDC 时需显式指定 `@track_columns_updated = 1` 并确认更新追踪行为，否则 UPDATE 和 DELETE 的变更可能无法被完整捕获。 |
| 6 | tempdb 空间充足 | 捕获作业在读取事务日志时会使用 tempdb，若 tempdb 空间不足，作业会失败并停止写入变更表。 |

以上条件中，任何一项不满足都会导致 CDC 链路在某个环节断裂。测试工程师在设计验证方案时，应将这些条件逐一作为对照组或反例的检查点。

## 对照组设计：CDC 正常工作的最小验证路径

对照组的目标是建立一条"所有条件均满足"的基线链路，后续反例在此基础上逐项破坏。验证步骤如下：

1. **确认版本与许可**：在源端 SQL Server 执行 `SELECT SERVERPROPERTY('Edition')` 和 `SELECT SERVERPROPERTY('ProductVersion')`，确认版本为企业版或开发版，且版本号不低于 2008。
2. **设置恢复模式**：执行 `ALTER DATABASE [目标库] SET RECOVERY FULL`。
3. **启用数据库级 CDC**：执行 `USE [目标库]; EXEC sys.sp_cdc_enable_db`，然后查询 `SELECT is_cdc_enabled FROM sys.databases WHERE name = '[目标库]'` 确认返回 1。
4. **启用表级 CDC**：对需要捕获的表执行 `EXEC sys.sp_cdc_enable_table @source_schema = 'dbo', @source_name = '表名', @role_name = NULL`。
5. **确认捕获作业运行**：查询 `SELECT * FROM msdb.dbo.cdc_jobs` 确认 capture 和 cleanup 作业存在，并在 SQL Server Agent 作业活动中确认最近一次执行状态为"成功"。
6. **执行 DML 并检查变更表**：对源表执行 INSERT、UPDATE、DELETE 各一条，等待捕获作业运行周期（默认 5 秒）后，查询 `SELECT * FROM cdc.dbo_表名_CT`，确认三类变更均被记录。
7. **在目标端 KingbaseES 验证落地**：通过同步工具将变更回放至 KingbaseES 目标表，比对源端与目标端数据一致性。具体同步工具的配置方式，建议查阅金仓官方文档中对应版本的迁移工具手册，不同版本的能力范围可能存在差异，不宜一概而论。

## 反例设计：逐项破坏条件观察故障表现

反例的核心思路是：在对照组基线上，每次仅破坏一个条件，观察 CDC 链路的断裂点。以下为推荐的反例清单：

**反例 A — 标准版无 CDC 能力**：将源端替换为 SQL Server Standard 版，尝试执行 `sp_cdc_enable_db`，预期返回错误，提示当前版本不支持。此反例验证的是版本边界的硬性约束。

**反例 B — 恢复模式为 SIMPLE**：在对照组基础上，将数据库恢复模式改为 SIMPLE，然后对源表执行 UPDATE。观察变更表 `cdc.dbo_表名_CT` 是否有新增记录。预期结果是：已有的变更表仍然存在，但新的 DML 不会被捕获，因为事务日志被截断，捕获作业无法读取。

**反例 C — 停止 SQL Server Agent**：在对照组基础上，停止 Agent 服务。执行 DML 后观察变更表。预期结果是：DML 正常执行，但变更表无新增记录，因为捕获作业未被调度。恢复 Agent 后，积压的日志可能在下一次捕获作业运行时被处理，也可能因日志已被截断而丢失，这取决于事务日志备份策略。

**反例 D — 无主键表未指定更新追踪**：创建一张无主键的表，启用 CDC 时不设置 `@track_columns_updated = 1`。对该表执行 UPDATE 操作，观察变更表。预期结果是：UPDATE 可能仅被记录为 DELETE + INSERT 对，或者更新列的变化无法被完整捕获，具体行为取决于 SQL Server 版本和参数配置。

**反例 E — 目标端 KingbaseES 表结构不兼容**：源端表含有 SQL Server 特有的数据类型（如 `geometry`、`sql_variant`），而 KingbaseES 目标表中未做对应的类型映射。同步工具在回放时可能报类型转换错误，导致该条变更丢失。此反例提醒测试工程师：CDC 链路不仅是源端的事，目标端的类型兼容性同样需要纳入验证范围。

每个反例执行后，应记录故障现象、错误日志和时间线，形成可追溯的测试报告。若在验证过程中涉及 KingbaseES 一体机部署环境，还需额外确认一体机内部的网络策略和权限配置是否对 CDC 同步链路有额外限制，这部分内容建议参考金仓一体机的运维手册进行核实。

## 边界与查证建议

本文所述 CDC 开启条件基于 SQL Server 通用机制和 KingbaseES 作为目标端的一般场景。需要明确以下边界：第一，SQL Server 各版本对 CDC 的支持细节存在差异，例如 Azure SQL Database 的 CDC 启用方式与本地部署不同，具体行为应以微软官方文档为准。第二，KingbaseES 不同版本对同步工具的 CDC 消费能力、类型映射范围、冲突处理策略可能有所不同，测试工程师应在目标环境的实际版本上验证，而非依赖通用描述。第三，同步工具本身的配置参数（如轮询间隔、批量大小、冲突解决策略）会直接影响 CDC 链路的端到端表现，这些参数不在本文讨论范围内，但应在测试计划中单独覆盖。

建议读者在搭建验证环境前，先通过 KingbaseES 官方渠道确认当前使用版本对 CDC 同步场景的支持范围，再结合上述对照组与反例设计，形成完整的测试矩阵。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
