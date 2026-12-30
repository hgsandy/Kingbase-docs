# 金仓数据库关系型数据库 SQL Server 序列迁移指南

在数字化转型的深水区，数据库国产化替代已成为企业级应用演进的核心议题。对于大量长期依赖 SQL Server 构建核心业务系统的机构而言，迁移至自主可控的数据库平台不仅是合规要求，更是技术架构升级的关键契机。在这一过程中，数据对象的完整迁移是保障业务连续性的基石，而序列（Sequence）作为 SQL Server 中用于生成唯一标识符的重要对象，其迁移逻辑往往被忽视。然而，序列的迁移并非简单的结构复制，它涉及到底层语法兼容性、业务逻辑映射以及增量同步策略的多重考量。

本文旨在深入剖析从 SQL Server 迁移至金仓数据库（KingbaseES）时，序列对象的迁移挑战、技术实现路径及最佳实践。通过系统梳理迁移过程中的关键问题，为技术决策者和实施人员提供可落地的操作指引。

## 研究背景与方法论

在关系型数据库向国产数据库迁移的浪潮中，同构迁移（如 Oracle 到 Oracle）与异构迁移（如 SQL Server 到 KingbaseES）面临着截然不同的技术挑战。异构迁移的核心难点在于源数据库与目标数据库在方言（Dialect）、数据类型定义、系统对象实现机制上的差异。SQL Server 的序列对象（通常以 `IDENTITY` 属性或 `SEQUENCE` 对象形式存在）与 KingbaseES 的序列机制虽然功能相似，但在语法细节和调用方式上存在显著区别。

本研究采用“现状分析—核心发现—实施路径”的三段论方法。首先，通过对比 SQL Server 与 KingbaseES 在序列定义上的底层差异，明确迁移的技术边界；其次，基于金仓数据库迁移工具（KDTS）的能力边界，分析自动化迁移的适用场景与局限性；最后，结合异构数据同步软件 Kingbase FlySync（KFS）的特性，提出“离线迁移+在线同步”的割接方案，确保迁移过程的平滑过渡。

## SQL Server 与 KingbaseES 序列机制现状分析

理解源端与目标端的机制差异是制定迁移方案的前提。SQL Server 中的自增列通常通过 `IDENTITY` 属性实现，而较新版本也支持标准的 `SEQUENCE` 对象；KingbaseES 则严格遵循 SQL 标准，提供标准的 `SEQUENCE` 对象以及兼容 PostgreSQL 生态的序列语法。

### 语法与对象定义差异

在 SQL Server 中，开发人员习惯使用 `IDENTITY(1,1)` 来定义自增列，这通常嵌入在 `CREATE TABLE` 语句中。而在 KingbaseES V9 中，序列是一个独立的数据库对象，与表结构分离，通过 `CREATE SEQUENCE` 创建，并通过 `DEFAULT` 子句或应用层代码关联到表字段。

| 特性维度 | SQL Server | KingbaseES V9 |
| :--- | :--- | :--- |
| <strong>自增实现方式</strong> | `IDENTITY` 属性 / `SEQUENCE` 对象 | 标准 `SEQUENCE` 对象 |
| <strong>语法兼容性</strong> | T-SQL 特有语法 | 兼容 SQL 标准与 PostgreSQL 语法 |
| <strong>对象独立性</strong> | `IDENTITY` 绑定列，`SEQUENCE` 独立 | 完全独立的序列对象 |
| <strong>起始值设置</strong> | 在建表时指定 `IDENTITY(Start, Increment)` | `CREATE SEQUENCE START WITH N` |
| <strong>当前值获取</strong> | `SCOPE_IDENTITY()`, `IDENT_CURRENT()` | `currval('seq_name')`, `nextval('seq_name')` |

这种差异意味着，简单的 DDL 脚本直接执行往往会导致语法错误。例如，SQL Server 中的 `IDENTITY` 属性在 KingbaseES 中不被直接支持，必须转换为标准的序列定义和默认值绑定。金仓数据库通过其强大的兼容引擎，能够识别并转换大部分常见的自增模式，但复杂的逻辑仍需人工介入。

### 迁移工具的能力边界

金仓数据库迁移工具（KDTS，Kingbase Data Transformation Service）是执行此类迁移的核心组件。KDTS 支持异构数据库之间的对象迁移与数据搬迁，具备智能转换能力。在序列迁移场景下，KDTS 能够自动扫描 SQL Server 中的自增列和序列对象，并将其转换为 KingbaseES 兼容的 DDL 语句。

然而，自动化转换并非万能。对于涉及复杂业务逻辑的序列（如非连续分配、特定步长、依赖特定触发器的序列），KDTS 的转换结果可能需要经过验证。此外，迁移后的序列初始值（Current Value）必须与源库保持一致，否则可能导致主键冲突或数据逻辑错误。

## 核心发现：迁移中的关键挑战

在将 SQL Server 迁移至金仓数据库的过程中，序列迁移主要面临以下三个核心挑战：

1.  <strong>语法转换的准确性</strong>：SQL Server 的 `IDENTITY` 语法在 KingbaseES 中需转换为 `SEQUENCE` 对象。如果迁移工具未能正确识别 `IDENTITY` 与序列的关联，可能导致迁移后数据无法自增。
2.  <strong>初始值同步问题</strong>：迁移完成后，KingbaseES 中的序列当前值必须设置为源库中该序列的最大值加步长。若初始值设置错误，后续插入数据时将产生重复主键或从错误值开始自增，破坏数据完整性。
3.  <strong>增量同步的一致性</strong>：在割接窗口期，源库可能仍有少量写入。若仅依赖 KDTS 的全量迁移，无法保证增量数据的一致性。此时，需借助 Kingbase FlySync（KFS）进行增量同步，但 KFS 主要关注数据行级的同步，对 DDL（如序列变更）的同步需特定配置或手动处理。

## 实施路径与最佳实践

基于上述挑战，我们推荐采用“评估—转换—校验—割接”的四步实施路径。

### 第一阶段：迁移评估与对象梳理

在使用 KDTS 进行正式迁移前，建议先使用金仓数据迁移系统（KDMS，Kingbase Data Migration System）进行兼容性评估。KDMS 能够扫描 SQL Server 数据库，识别出所有使用 `IDENTITY` 的表和 `SEQUENCE` 对象，并生成兼容性分析报告。

<strong>操作建议</strong>：
-   导出 SQL Server 中所有包含 `IDENTITY` 列的表结构。
-   检查是否存在自定义步长、非连续序列或依赖序列的业务逻辑。
-   在 KingbaseES 测试环境中，预执行转换后的 DDL 脚本，验证语法正确性。

### 第二阶段：对象与数据迁移

使用 KDTS 执行对象与数据迁移。KDTS 支持断点续传和容错重试，对于大规模数据迁移具有较高的稳定性。

<strong>关键步骤</strong>：
1.  <strong>对象迁移</strong>：配置 KDTS 任务，选择“智能转换”模式。KDTS 会自动将 SQL Server 的 `IDENTITY` 转换为 KingbaseES 的 `SEQUENCE` 和 `DEFAULT nextval(...)` 语法。
2.  <strong>数据迁移</strong>：迁移表数据。注意，迁移过程中，KingbaseES 中的序列值不会自动更新为源库的最大值，因为 KDTS 主要关注数据内容的搬迁，而非对象状态的完全镜像。

### 第三阶段：序列初始值校正

这是迁移过程中最容易被忽视但最关键的一步。迁移完成后，必须确保 KingbaseES 中每个序列的当前值等于源库中对应表的最大主键值加步长。

<strong>校正脚本示例</strong>：
在 KingbaseES 中，可以通过以下逻辑动态校正序列值：

```sql
-- 假设表名为 my_table，序列名为 my_table_id_seq
SELECT setval('my_table_id_seq', (SELECT MAX(id) FROM my_table));
```

对于大量表，可以编写存储过程自动生成并执行校正脚本。金仓数据库的 PL/SQL 兼容层支持此类脚本的执行，确保迁移后的数据逻辑一致性。

### 第四阶段：增量同步与割接

对于业务连续性要求高的场景，需引入 Kingbase FlySync（KFS）进行增量数据同步。KFS 基于日志的实时同步能力，可以在割接窗口期捕获源库的增量变更。

<strong>注意事项</strong>：
-   KFS 主要同步 DML（数据操作）变更。对于 DDL 变更（如新增序列），需在割接前完成所有结构变更。
-   配置 KFS 的校验机制，确保源库与目标库的数据一致性。
-   割接时，先停止源库写入，等待 KFS 同步完成，再切换应用连接至 KingbaseES。

## 趋势预判与建议

随着金仓数据库兼容能力的不断提升，异构迁移的自动化程度将进一步提高。未来，迁移工具将更深入地理解源数据库的语义，减少人工干预。

<strong>给技术决策者的建议</strong>：
1.  <strong>重视序列迁移的验证</strong>：不要仅依赖迁移工具的默认转换，务必在测试环境中验证序列的初始值和自增逻辑。
2.  <strong>采用组合工具链</strong>：结合 KDMS 的评估能力、KDTS 的迁移能力和 KFS 的同步能力，构建完整的迁移闭环。
3.  <strong>应用层适配</strong>：检查应用程序中是否硬编码了 SQL Server 特有的序列调用函数（如 `SCOPE_IDENTITY()`），并在迁移后替换为 KingbaseES 兼容的函数（如 `currval()` 或标准 SQL 的 `RETURNING` 子句）。

## 结语

从 SQL Server 迁移至金仓数据库是一项系统工程，序列迁移作为其中的关键一环，其成功与否直接影响业务数据的完整性。通过深入理解源端与目标端的机制差异，合理利用金仓数据库迁移工具链（KDTS/KDMS/KFS），并严格执行初始值校正与增量同步策略，可以确保迁移过程的平滑与安全。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
