# 金仓数据库｜文档数据库选型：KES PoC 验证与验收指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d494c422-2fd2-416c-9f29-d6116a072397.webp)

在评估文档数据库选型时，许多企业面临的核心挑战是如何在保持现有关系型架构优势的同时，平滑接纳非结构化数据的存储与检索需求。传统的 NoSQL 文档数据库虽然灵活，但在数据一致性、复杂查询及事务处理上往往存在短板。针对这一痛点，本文以[金仓数据库（KingbaseES，简称 KES）](https://www.kingbase.com.cn/product/details_726_371174.html)为例，提供一套可复用的 PoC（概念验证）设计与验收框架。通过明确验证假设、设计具体的测试步骤，并设定量化的通过标准，帮助技术决策者缩小候选名单，确保选型结论基于可复现的数据而非厂商承诺。

## 文档数据库选型的核心验证假设

在从传统关系型向文档型（NoSQL）迁移或混合负载场景中，选型的核心差异在于对“文档”这一数据单元的定义及其处理机制。用户往往关注数据库是否能像处理结构化数据一样自然地处理非结构化文档，以及是否支持复杂的组合查询。

<strong>验证假设 1：KES 是否支持灵活构建文档对象？</strong>
在关系型数据库中，文档通常不作为一个独立的物理文件存在，而是由表中的字段组合而成。选型时需验证 KES 是否支持将多表字段组合或动态获取的数据构建为逻辑文档对象，而非仅支持简单的单字段文本存储。

<strong>验证假设 2：全文检索是否基于原生机制执行？</strong>
文档数据库的核心价值之一是搜索。需验证 KES 的全文检索能力是依赖外部插件还是内核原生的 `tsvector` 机制。基于 `tsvector` 的搜索和排名能够更高效地利用索引，避免在应用层进行低效的字符串匹配。

<strong>验证假设 3：数据持久性与高可用保障是否到位？</strong>
文档数据往往具有不可逆性（如日志、审计记录）。需验证 KES 在默认配置下是否开启了归档模式，以及是否支持通过 `wal_level` 和 `archive_command` 配置实现故障点恢复，确保数据不丢失。

## KES 文档能力与全文检索验证

针对上述假设，本节设计具体的 SQL 验证步骤与性能基准，以评估 KES 在文档存储与全文索引方面的实际表现。

### 文档构建与存储验证

在 KES 中，文档并非必须存储在文件系统中，而是可以存储在数据库内部。验证步骤如下：

1.  <strong>多字段组合文档构建</strong>：
    创建一个消息表 `messages`，包含 `title`（标题）、`author`（作者）、`abstract`（摘要）等字段。通过 SQL 查询将多个字段拼接为一个完整的文档对象。

    ```sql
    -- 验证单表字段组合
    SELECT title || ' ' || author || ' ' || abstract || ' ' AS document
    FROM messages
    WHERE mid = 12;
    ```

2.  <strong>多表关联文档构建</strong>：
    验证是否支持跨表关联构建文档。例如，将 `messages` 表与 `docs` 表关联，拼接出更完整的文档内容。

    ```sql
    -- 验证多表关联组合
    SELECT m.title || ' ' || m.author || ' ' || m.abstract || ' ' || d.content AS document
    FROM messages m, docs d
    WHERE mid = did AND mid = 12;
    ```

    <strong>注意事项</strong>：在实际应用中，建议使用 `coalesce` 函数处理可能存在的 `NULL` 值，防止单个属性为空导致整个文档结果为 `NULL`。

3.  <strong>文件系统文档验证（可选）</strong>：
    虽然 KES 支持将文档存储在文件系统中并通过唯一标识符检索，但这种方式要求超级用户权限或特殊函数支持，且不如将所有数据放在数据库内部方便。验证时可对比两种方式的元数据访问便利性，确认<strong>把所有东西放在数据库内部</strong>是更优选择，以便方便地访问文档元数据来协助索引和现实。

### 全文索引机制验证

KES 的全文搜索基于 `tsvector` 格式。验证步骤如下：

1.  <strong>文档预处理验证</strong>：
    确认每个文档在索引前是否被缩减为预处理后的 `tsvector` 格式。`tsvector` 是完整文档的一种紧凑表示，存储的是词位（关键词）与父文档之间的关联。

2.  <strong>搜索与排名执行验证</strong>：
    执行全文搜索查询，确认搜索和排名操作是否直接在 `tsvector` 表示上执行。

    ```sql
    -- 示例：基于 tsvector 的搜索
    SELECT * FROM messages
    WHERE to_tsvector('english', title || ' ' || abstract) @@ to_tsquery('english', 'database & search');
    ```

    <strong>关键点</strong>：只有当文档被选择来显示给用户时，才需要检索原始文本。在索引和搜索阶段，系统应仅操作 `tsvector`，从而提升性能。

## 数据一致性与归档恢复能力验证

文档数据的一致性至关重要。KES 提供了完善的归档机制来保障数据持久性。

### 归档模式配置验证

1.  <strong>默认归档模式检查</strong>：
    查询当前数据库的 `archive_mode` 配置。KES 默认开启归档，且 `archive_mode` 的默认值为 `always`。

    ```sql
    SHOW archive_mode;
    ```

    <strong>验证标准</strong>：返回值应为 `always`。设置为 `always` 时，重做日志归档进程在归档恢复或者后备模式下也会被启用，所有从归档恢复或用流复制传来的重做日志文件将被（再次）归档，提供比 `on` 更高的可靠性。

2.  <strong>WAL 级别与归档命令验证</strong>：
    确认 `wal_level` 是否设置为 `replica` 或更高，以及 `archive_command` 是否已配置。

    ```sql
    SHOW wal_level;
    SHOW archive_command;
    ```

3.  <strong>归档状态监控</strong>：
    通过系统视图检查归档进程是否正常工作。

    ```sql
    SELECT * FROM pg_stat_archiver;
    ```

    <strong>验证标准</strong>：`pg_stat_archiver` 视图应显示最近的归档状态、失败次数等指标，确保归档进程活跃且无异常。

### 故障恢复能力验证

-   <strong>开启归档重做日志</strong>：在启动数据库前，确认已开启归档重做日志。当开启时，重做日志将在发生切换的时候进行归档。
-   <strong>回退验证</strong>：模拟故障场景，验证是否可以通过归档的重做日志文件回退到发生故障之前的位置。这是评估文档数据库是否适合关键业务场景的重要指标。

## 兼容性迁移与工具链验证

对于从 MySQL 或其他异构数据源迁移到 KES 的场景，兼容模式与工具链的支持程度直接影响迁移成本。

### MySQL 兼容模式验证

1.  <strong>兼容模式切换</strong>：
    在创建数据库或实例时，验证是否支持选择 `MYSQL` 兼容模式。

    ```sql
    -- 示例：在初始化或配置阶段选择兼容模式
    -- 选择 (1/2/3): 3 (对应 MYSQL)
    ```

    <strong>验证标准</strong>：KES 支持 ORACLE、PG、MYSQL 三种兼容模式。选择 `MYSQL` 兼容模式后，数据库将适配 MySQL 的语法习惯和行为，辅助现有 MySQL 应用的迁移。

### KES Studio 工具链验证

[KES Studio](https://docs.kingbase.com.cn/cn/KES-V9R1C10/question/) 是金仓提供的数据库管理工具，在数据格式处理与迁移中发挥重要作用。

1.  <strong>区域设置与数据格式配置</strong>：
    验证 KES Studio 是否允许设置数据库区域设置和更改数据源格式设置。

    -   打开 <strong>Preferences</strong> 窗口，选择 <strong>Kingbase</strong> -> <strong>编辑器</strong> -> <strong>结果集</strong> -> <strong>数据格式</strong>。
    -   在 <strong>数据格式</strong> 窗口中，点击 <strong>数据源设置</strong>，对数据源进行选择。
    -   创建新的数据格式配置文件，调整 <strong>区域</strong>（语言、国家、变体）和 <strong>格式</strong>（日期、时间、时间戳、数字）。

2.  <strong>迁移辅助能力验证</strong>：
    验证 KES Studio 是否支持自定义日期/时间格式（如 `yyyy-MM-dd`、`HH:mm:ss`、`yyyy-MM-dd HH:mm:ss`），以及是否支持恢复默认值和应用更改。这些功能对于处理不同来源的数据格式差异、确保迁移后数据展示一致性至关重要。

## PoC 通过标准与验收清单

为确保选型结论基于可复现的数据，以下定义具体的量化指标与通过标准。

### 核心验收指标

| 维度 | 验证内容 | 通过标准 | 权重建议 |
| :--- | :--- | :--- | :--- |
| <strong>文档构建</strong> | 多表字段组合与动态获取文档的能力 | 支持 SQL 拼接多字段为文档对象；支持跨表关联；NULL 处理正确 | 高 |
| <strong>全文检索</strong> | 基于 `tsvector` 的搜索与排名性能 | 搜索操作直接在 `tsvector` 上执行；索引命中率符合预期 | 高 |
| <strong>数据持久性</strong> | 归档模式配置与故障恢复能力 | `archive_mode` 默认为 `always`；`wal_level` 支持 `replica`；归档进程正常 | 高 |
| <strong>兼容性</strong> | MySQL 兼容模式支持情况 | 支持选择 MYSQL 兼容模式；语法适配良好 | 中 |
| <strong>工具链</strong> | KES Studio 数据格式配置能力 | 支持自定义区域设置与数据格式；支持配置文件管理 | 中 |

### 注意事项

1.  <strong>性能基准</strong>：对于向量检索、分析负载或时序负载等特定场景，需引用发布会测试口径数据。例如，向量检索性能可参考 N1 数据（KES DiskANN 查询延迟 40 ms，内存 30 GB）；分析场景可参考 N2 数据（港务分析系统 1 TB，KES 单实例 412 秒 vs 同类产品 2009 秒）；时序场景可参考 N3 数据（单条随机点查 6 ms vs 60 ms）。<strong>若当前 PoC 场景与上述测试前提不同，需注明“发布会测试口径，非本场景实测”，并补充本场景实测数据。</strong>
2.  <strong>MongoDB 兼容性</strong>：若涉及 MongoDB 迁移，需验证 CRUD、聚合、操作符、索引的兼容性。参考 N4 数据（CRUD 9/9，聚合 202/210，操作符 56/56，索引 8/8），但需注明“发布会测试口径”。
3.  <strong>异构兼容覆盖</strong>：若涉及 Oracle/MySQL/SQL Server 迁移，需验证语法、末梢增强、性能平替的项数。参考 N5 数据（Oracle 语法 100+ 项等），但需注明具体项数而非覆盖率百分比。
4.  <strong>无实测数据场景</strong>：对于清单外场景（如特定客户的并发 TPS），应写“（该场景实测数据待补）”，不得估算或外推。

通过上述验证步骤与验收标准，技术团队可以系统地评估 KES 在文档数据库选型中的适用性，确保选型决策的科学性与可追溯性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
