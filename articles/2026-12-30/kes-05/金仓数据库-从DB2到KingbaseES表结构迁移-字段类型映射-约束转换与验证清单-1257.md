# 金仓数据库｜从DB2到KingbaseES表结构迁移：字段类型映射、约束转换与验证清单

## 为什么DB2表结构迁移不是"导出再导入"那么简单

DB2数据库工程师在规划向KingbaseES迁移时，最常遇到的第一类故障是DDL不兼容。DB2的`DECLARE GLOBAL TEMPORARY TABLE`、`GENERATED ALWAYS AS IDENTITY`、`XML`列类型、`DISTRIBUTE BY HASH`分区语法，在KingbaseES中要么不存在，要么语义不同。直接用db2look导出的DDL在KingbaseES中执行，报错率极高。架构师在评估迁移边界时，需要把表结构迁移拆成三层来看：列类型与精度映射、约束与索引语法转换、存储过程与触发器的逻辑重写。金仓提供的迁移工具（如KDTS）能覆盖部分自动转换，但工具的输出仍需人工校验，尤其是涉及`LONG VARCHAR`到`TEXT`、`DB2 FOR BIT DATA`到`BYTEA`这类隐式映射时。KingbaseES作为数据库产品本身支持这些目标类型，但迁移工具对源端方言的解析深度决定了自动化率——这一点需要通过实际测试环境验证，而非依赖文档承诺。

## 字段类型映射：必须逐条确认的边界条件

下表列出DB2到KingbaseES迁移中最容易出错的类型对，架构师应要求迁移团队逐条签字确认：

| DB2 源类型 | KingbaseES 目标类型 | 常见故障与注意事项 |
|---|---|---|
| `INTEGER` / `SMALLINT` | `INTEGER` / `SMALLINT` | 通常无问题，但DB2的`SMALLINT`范围与KingbaseES一致，需确认无溢出逻辑依赖 |
| `DECIMAL(p,s)` | `NUMERIC(p,s)` | 精度超过38时KingbaseES行为需查证具体版本支持范围 |
| `VARCHAR(n)` | `VARCHAR(n)` | DB2的n是字节数，KingbaseES默认也是字节语义，但若切换为字符语义需显式设置 |
| `CLOB` / `LONG VARCHAR` | `TEXT` | 迁移工具可能映射为`CLOB`，KingbaseES中`TEXT`与`CLOB`等价但DDL写法需确认 |
| `BLOB` / `BINARY(n)` | `BYTEA` | DB2的LOB定位器机制与KingbaseES不同，应用层读写逻辑需适配 |
| `TIMESTAMP(n)` | `TIMESTAMP(n)` | 注意DB2的`TIMESTAMP`精度范围是0-12，KingbaseES支持范围需查证 |
| `XML` | `TEXT` 或 `XML` | KingbaseES对XML类型的支持程度因版本而异，必须实测 |
| `ROWID` | 无直接对应 | 需用`BIGSERIAL`或应用层UUID替代，属于架构级改动 |

一个典型的踩坑场景：某工程师将DB2的`CHAR(10)`迁移为KingbaseES的`CHAR(10)`，但DB2的`CHAR`会自动用空格填充到定长，而KingbaseES在比较时也会填充，但索引行为在特定排序规则下可能出现尾部空格敏感问题。这类差异不会在DDL执行时报错，只有在业务查询结果比对时才会暴露。

## 约束、索引与分区：分步操作清单

架构师评估迁移路径时，建议按以下顺序执行，每一步完成后做验证再进入下一步：

1. **基线采集**：在源端DB2上运行`db2 "SELECT TABNAME, COLNAME, TYPENAME, LENGTH, SCALE, NULLS FROM SYSCAT.COLUMNS WHERE TABSCHEMA='目标模式' ORDER BY TABNAME, COLNAME"`，导出完整列定义清单作为基线。
2. **类型映射表生成**：根据上表生成映射关系，对无法自动映射的类型（如`ROWID`、用户自定义类型`UDT`）标记为人工处理项。
3. **DDL转换与执行**：使用KingbaseES迁移工具将基线DDL转换为目标方言。转换完成后，先在KingbaseES测试实例上执行，记录所有报错。常见报错包括：`IDENTITY`列语法差异、`CHECK`约束中使用了DB2特有函数、外键引用了不存在的表。
4. **约束补建**：主键、唯一约束、外键、`CHECK`约束逐条比对。DB2的`ENFORCED`与`NOT ENFORCED`语义在KingbaseES中需要确认是否完整支持。
5. **索引重建**：DB2的`INCLUDE`列索引（覆盖索引）在KingbaseES中需确认语法支持情况；函数索引需改写为表达式索引。
6. **分区表验证**：DB2的`DISTRIBUTE BY`、`ORGANIZE BY RANGE`分区语法与KingbaseES的声明式分区语法差异显著，这部分几乎必须手工重写。
7. **数据抽样比对**：迁移数据后，对关键表按主键抽样，比对行数、校验和、边界值记录。

## 常见误区与恢复策略

**误区一：认为迁移工具输出的DDL可以直接用于生产。** KingbaseES迁移工具处理简单表结构时自动化率较高，但遇到存储过程、自定义函数、物化查询表（MQT）、多维聚类（MDC）表等复杂对象时，输出往往需要大量人工修正。正确做法是将工具输出视为"初稿"，由DBA逐条审查。

**误区二：忽略排序规则（Collation）差异。** DB2默认使用`SYSTEM`或指定codepage的排序规则，KingbaseES使用`en_US.UTF-8`或`C`等。排序规则不同会导致`ORDER BY`结果不一致、唯一索引判重逻辑变化。迁移前必须确认源端与目标端的排序规则映射关系。

**误区三：迁移失败后直接DROP重建。** 如果DDL执行到一半失败，部分表已创建、部分约束已生效，直接`DROP SCHEMA CASCADE`可能丢失已迁移的数据。恢复策略是：在执行DDL前对KingbaseES目标库做一次全量备份，失败后回滚到备份点重新执行，而不是在脏状态上修补。

架构师在规划KingbaseES迁移路径时，应将上述边界条件纳入评估矩阵，对每张表标注"自动迁移可行"、"需人工改写"或"需架构调整"三个等级。KingbaseES一体机环境下的迁移还需额外考虑底层存储参数与DB2缓冲池配置的差异，但这属于性能调优范畴，不在表结构迁移的核心流程中展开。所有版本相关的能力边界，建议通过官方文档和实际测试环境双重验证，避免依赖任何单一信息源。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
