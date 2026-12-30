# 金仓数据库模式指定指南：KingbaseES 中数据库与模式的最佳实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8c6a9908-96f5-425c-9746-1b1a5dfc7af5.webp)


在数字化转型的深水区，企业级数据库的选型与部署往往不仅仅是技术架构的替换，更是对原有数据资产治理逻辑的重构。许多技术决策者在面对从 MySQL、Oracle 等异构数据源向金仓数据库（KingbaseES）迁移时，常陷入一个看似基础却极具隐蔽性的技术陷阱：<strong>数据库（Database）与模式（Schema）的映射关系处理不当</strong>。

这一问题的核心在于，不同数据库对“模式”的定义与层级结构存在本质差异。MySQL 中模式通常等同于数据库实例，而 Oracle 中模式往往对应特定的用户（User）或逻辑容器。若在金仓环境中未进行严谨的模式指定与隔离设计，极易导致对象命名冲突、权限管理混乱以及后续多租户隔离失效。本指南基于电科金仓 KingbaseES 的技术特性，深入剖析模式指定的底层逻辑、兼容模式下的行为差异以及高可用集群中的部署规范，为技术团队提供一套可落地的实施框架。

## 一、 研究背景：异构迁移中的“模式”认知偏差

在数据库迁移项目中，<strong>“模式”（Schema）</strong> 是逻辑架构的核心单元，它定义了命名空间、对象归属以及权限控制的边界。然而，在从传统关系型数据库迁移至金仓数据库的过程中，由于源端与目标端对“模式”语义理解的偏差，往往导致迁移后的应用出现连接异常或对象找不到等问题。

### 1.1 模式定义的异构性差异

不同数据库产品对模式的实现机制截然不同，这是导致迁移复杂性的根本原因。

| 数据库类型 | 模式（Schema）定义 | 与数据库/用户的关系 | 迁移至 KingbaseES 的常见误区 |
| :--- | :--- | :--- | :--- |
| <strong>MySQL</strong> | 模式即数据库（Database） | 模式与实例直接绑定，无独立用户概念 | 误以为可以直接迁移 `mysql.user` 表结构 |
| <strong>Oracle</strong> | 模式即用户（User） | 每个用户拥有独立的默认模式，对象归属用户 | 忽略 Oracle 中用户与模式的强绑定关系 |
| <strong>PostgreSQL</strong> | 模式是数据库内的逻辑容器 | 一个数据库可包含多个模式，用户可跨模式访问 | 未正确配置 `search_path` 导致对象查找失败 |
| <strong>KingbaseES</strong> | 模式是数据库内的逻辑容器 | 支持多模式，兼容 PostgreSQL 生态，支持 MySQL 模式 | <strong>需明确指定 `search_path` 及兼容模式</strong> |

*表1：主流数据库模式定义差异对比*

在 MySQL 模式下，`show databases` 和 `use db` 是标准操作。金仓数据库提供了 <strong>MySQL 兼容模式</strong>，使得从 MySQL 迁移的应用能够直接使用这些习惯性 SQL 语句，从而大幅降低学习成本。然而，这种兼容性并非无条件的“透明映射”，而是需要管理员在初始化阶段明确指定模式类型，并在运行时正确配置模式路径。

### 1.2 研究目的与方法

本研究旨在解决以下核心问题：
1.  <strong>明确规范</strong>：厘清 KingbaseES 中数据库、用户与模式三者之间的逻辑层级关系。
2.  <strong>规避风险</strong>：识别在 MySQL 兼容模式与 PostgreSQL 兼容模式下，模式指定不当引发的潜在故障（如大小写敏感问题、对象冲突）。
3.  <strong>提供路径</strong>：基于实测环境，提供从源库迁移至金仓时的模式规划与初始化指南。

研究方法基于电科金仓官方社区的技术文档、KingbaseES 的产品手册以及实际迁移案例中的故障复盘。所有结论均基于 KingbaseES 版本的技术事实，不涉及任何虚构的性能指标或客户数据。

## 二、 现状分析：KingbaseES 中的模式架构机制

金仓数据库（KingbaseES）作为企业级大型通用关系型数据库，其内核兼容 PostgreSQL 生态与语法，同时通过兼容层支持 MySQL 等主流数据库的平滑迁移。理解其模式机制，是进行正确模式指定的前提。

### 2.1 逻辑层级：实例 > 数据库 > 模式

在金仓架构中，逻辑层级是严格的树状结构：

1.  <strong>实例（Instance）</strong>：物理进程集合，绑定特定端口和数据目录。
2.  <strong>数据库（Database）</strong>：逻辑上的数据隔离单元，一个实例可包含多个数据库。
3.  <strong>模式（Schema）</strong>：数据库内的命名空间，用于组织表、视图、函数等对象。

```sql
-- 标准 SQL 层级示意
CREATE DATABASE mydb; -- 创建数据库
\c mydb;              -- 切换至目标数据库
CREATE SCHEMA myschema; -- 在数据库中创建模式
```

*代码1：KingbaseES 标准模式创建流程*

值得注意的是，金仓数据库系统预留了 `SYS_` 前缀的模式，用于存放系统内部对象。<strong>管理员不得以 `SYS_` 为前缀创建自定义模式</strong>，否则将导致系统对象冲突或权限校验失败。

### 2.2 兼容模式下的行为差异

金仓数据库支持多种兼容模式，其中 <strong>MySQL 模式</strong> 与 <strong>PostgreSQL 模式</strong> 在模式指定上存在显著差异：

#### MySQL 模式特性
当金仓数据库配置为 MySQL 兼容模式时：
- <strong>大小写敏感</strong>：默认情况下，表名和模式名<strong>不区分大小写</strong>，但需在安装或初始化时明确选择“大小写敏感=NO”。若配置错误，可能导致应用查询失败。
- <strong>默认模式</strong>：通常映射为 `public` 或特定的 `mysql` 系统模式，用户无需显式切换即可访问。
- <strong>自增主键</strong>：支持 `auto_increment` 语法，迁移时需注意与金仓原生 `SERIAL` 类型的映射。

#### PostgreSQL 模式特性
当金仓数据库配置为 PostgreSQL 兼容模式时：
- <strong>大小写敏感</strong>：默认区分大小写，除非标识符用双引号包裹。
- <strong>搜索路径（Search Path）</strong>：这是模式指定的核心机制。金仓基于自主可控内核的 `search_path` 参数，用于确定未限定对象名的查找顺序。
- <strong>用户与模式分离</strong>：用户（User）与模式（Schema）是独立概念。创建用户后，需显式创建模式或授权访问，否则用户无法直接操作对象。

### 2.3 模式指定的常见故障场景

在实际运维与迁移中，以下三种场景最易因模式指定不当引发故障：

1.  <strong>权限拒绝（Permission Denied）</strong>：
    应用连接金仓后，尝试访问 `table1`，但报错 `permission denied for schema public`。这通常是因为金仓的 `search_path` 未包含 `public`，或目标模式未被授权给当前登录用户。

2.  <strong>对象名冲突（Object Collision）</strong>：
    从 Oracle 迁移数据时，Oracle 中多个用户可能拥有同名的表（如 `user1.tableA`, `user2.tableA`）。若在金仓中未通过不同模式进行隔离，直接导入会导致对象覆盖或创建失败。

3.  <strong>大小写不一致（Case Sensitivity）</strong>：
    MySQL 源端表名为 `User`（大写 U），应用代码中查询为 `user`（小写 u）。在 MySQL 模式下这可以正常工作，但若金仓初始化时误选“大小写敏感=YES”，或在 PostgreSQL 模式下运行，将导致查询返回空结果。

## 三、 核心发现：模式指定的实施规范与最佳实践

基于电科金仓的技术文档与实测数据，我们总结出金仓数据库模式指定的三大核心规范。这些规范直接决定了迁移后的系统稳定性与可维护性。

### 3.1 初始化阶段的模式类型选择

金仓数据库的安装与初始化是模式指定的“第一道关卡”。在基于 UOS Server 20 或 openEuler 等操作系统安装 KingbaseES 时，必须明确选择兼容模式。

#### 图形化安装中的关键配置
在使用 Console 或图形化工具初始化数据库时：
- <strong>模式选择</strong>：若源端为 MySQL，建议根据源端类型选择 <strong>MySQL 兼容模式</strong>。
- <strong>大小写敏感</strong>：对于 MySQL 迁移场景，务必将大小写敏感设置为 <strong>NO</strong>。这是避免后续应用代码因大小写差异报错的关键。
- <strong>用户权限</strong>：初始化时必须使用<strong>普通用户</strong>执行安装与授权，而非 root 用户，以符合最小权限原则。

#### 命令行初始化参数
对于服务器环境，命令行初始化是更常见的选择。在使用 `ksql` 或 `sys_ctl` 相关工具时，需通过配置文件 `kingbase.conf` 或初始化参数指定兼容模式。

```bash
# 示例：初始化数据库实例并指定兼容模式
sys_ctl init -D /data/kingbase -E utf8 -X 8 --encoding=UTF8 --locale=C --compatibility=mysql
```
*注意：具体初始化参数需参考 KingbaseES 官方安装手册，不同版本可能略有差异。*

### 3.2 运行时模式路径（Search Path）的配置

在 PostgreSQL 兼容模式下，`search_path` 是模式指定的核心。它定义了数据库在解析未限定对象名（如 `SELECT * FROM table1`）时的搜索顺序。

#### 配置方法
1.  <strong>会话级设置</strong>：
    ```sql
    SET search_path = myschema, public;
    ```
    此设置仅对当前会话有效，适合临时调试或特定应用连接。

2.  <strong>全局级设置</strong>：
    在 `kingbase.conf` 或 `kingbase.conf` 中配置：
    ```ini
    search_path = myschema, public
    ```
    此设置对所有新建连接生效，推荐用于生产环境的标准配置。

3.  <strong>用户级默认设置</strong>：
    为特定用户设置默认搜索路径：
    ```sql
    ALTER USER test_user SET search_path = myschema, public;
    ```

#### 最佳实践建议
- <strong>显式限定对象名</strong>：在应用代码中，强烈建议使用 `schema.table_name` 的形式访问对象，而非依赖 `search_path`。这能消除因路径配置错误导致的不可预知行为。
- <strong>避免依赖公共模式</strong>：不要将所有业务表都放在 `public` 模式中。应为每个业务模块或租户创建独立的模式（如 `sales_schema`, `hr_schema`），并通过 `search_path` 或应用层前缀进行隔离。

### 3.3 迁移工具中的模式映射策略

在使用金仓数据迁移工具（KDTS/KES DTS）或异构数据同步软件（KFS/Kingbase FlySync）时，模式映射是迁移成功的关键。

#### KDTS 模式映射规则
- <strong>源模式到目标模式</strong>：在 KDTS 任务配置中，需明确指定“源模式”与“目标模式”的对应关系。
- <strong>同名映射</strong>：默认情况下，KDTS 倾向于将源数据库名或模式名直接映射为金仓中的目标模式名。若源端为 Oracle，需将不同用户的表映射到金仓的不同模式中，以实现逻辑隔离。
- <strong>系统模式过滤</strong>：务必关闭“包含系统模式”选项，避免迁移无关的系统对象，减少目标库的冗余。

#### KFS 实时同步中的模式处理
KFS（Kingbase FlySync）作为独立于数据库运行的数据同步软件，其同步粒度可精确到模式级别。
- <strong>对象范围</strong>：在 KFS 任务配置中，可指定同步特定的 Schema。例如，仅同步 `db1.sales_schema` 下的表，忽略其他无关模式。
- <strong>断点续传与校验</strong>：KFS 支持基于日志的增量同步，并具备校验与修复能力。在模式级同步中，需确保源端与目标端的模式结构一致，否则可能导致同步中断。

## 四、 趋势预判：多模融合下的模式演进

随着金仓数据库向多模融合（关系、向量、文档、时序、空间）演进，模式的定义与应用场景正在发生深刻变化。

### 4.1 多模数据下的模式隔离

金仓数据库通过 <strong>扩展模块</strong>，支持在同一个数据库中存储多种数据类型。

- <strong>逻辑隔离</strong>：不同数据模型的对象（如向量表、文档集合）可置于不同的模式中，通过模式名进行逻辑区分。
- <strong>性能优化</strong>：将不同业务负载（如 OLTP 交易与 OLAP 分析）隔离到不同模式中，有助于后续的资源分组与性能调优。

### 4.2 云原生与多租户模式

在云数据库一体机及云数据库架构中，多租户隔离成为刚需。

- <strong>模式即租户</strong>：在 SaaS 场景中，常采用“一个租户一个模式”的架构。金仓支持通过 RLS（行级安全）与模式权限结合，实现细粒度的多租户数据隔离。
- <strong>动态模式创建</strong>：未来，随着 Serverless 架构的普及，金仓可能支持更动态的模式创建与销毁机制，以适配弹性伸缩的需求。

### 4.3 AI 赋能下的模式管理

金仓数据库已支持库内推理及主流模型服务接入。

- <strong>向量模式</strong>：扩展模块提供的向量类型与索引（HNSW/IVFFlat）可视为一种特殊的“数据模式”。未来的模式管理工具将可能包含对向量索引的自动维护与优化建议。
- <strong>智能迁移</strong>：借助 AI 能力，迁移工具（KDTS）可能具备更智能的模式映射推荐功能，自动分析源库结构并推荐最优的目标模式布局。

## 五、 建议框架：企业级模式指定操作清单

为确保迁移项目的顺利实施，技术团队应遵循以下操作清单，逐项核对模式指定细节。

### 5.1 迁移前评估（Pre-Migration）

1.  <strong>源库模式盘点</strong>：
    -   列出源数据库（MySQL/Oracle）中的所有数据库、模式、用户及其权限关系。
    -   识别是否存在同模式不同对象名、或同名不同模式的情况。

2.  <strong>目标模式规划</strong>：
    -   确定金仓的兼容模式类型（MySQL 兼容 vs PostgreSQL 兼容）。
    -   规划目标模式结构：是沿用源库结构，还是按业务域重新划分模式？
    -   <strong>关键决策</strong>：若源端为 MySQL，金仓初始化时务必选择 <strong>MySQL 兼容模式</strong> 并设置 <strong>大小写敏感=NO</strong>。

3.  <strong>兼容性分析</strong>：
    -   使用 <strong>金仓数据迁移评估工具</strong> 进行迁移评估。
    -   重点关注模式相关的兼容性检查项：如系统保留字冲突、`SYS_` 前缀使用、大小写敏感差异等。

### 5.2 迁移实施（Migration）

1.  <strong>对象迁移配置</strong>：
    -   使用 <strong>KDTS（Kingbase Data Transformation Service）</strong> 执行迁移。
    -   在任务配置中，明确指定源模式到目标模式的映射规则。
    -   勾选“包含系统模式”需谨慎，建议仅迁移业务相关对象。

2.  <strong>同步链路搭建</strong>：
    -   若需实时同步，配置 <strong>KFS（Kingbase FlySync）</strong> 任务。
    -   指定同步的模式范围，确保源端模式结构变更能实时反映到目标端。

### 5.3 迁移后验证（Post-Migration）

1.  <strong>连接测试</strong>：
    -   使用 `ksql` 工具测试各模式下的连接与访问。
    -   验证 `search_path` 配置是否正确，确保应用无需修改代码即可访问默认模式对象。

2.  <strong>权限校验</strong>：
    -   检查各模式下的对象权限是否按预期分配。
    -   特别验证 `public` 模式的权限，防止未授权访问。

3.  <strong>应用回归测试</strong>：
    -   重点测试涉及模式切换、动态 SQL 构建的应用功能。
    -   对于 MySQL 迁移场景，验证 `auto_increment` 及大小写混合查询的正确性。

## 结语

金仓数据库模式指定并非简单的技术配置，而是涉及架构兼容、权限治理与数据隔离的系统工程。通过明确 KingbaseES 中数据库、用户与模式的层级关系，合理选择兼容模式，并规范使用迁移工具（KDTS/KFS/金仓数据迁移工具），技术决策者可以有效规避迁移风险，确保业务平滑过渡。

在未来，随着多模融合与 AI 能力的深入，金仓数据库的模式管理将更加智能化与自动化。但无论技术如何演进，<strong>“明确边界、规范映射、显式访问”</strong> 始终是模式指定与管理的核心原则。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件、版本能力及迁移工具功能请以电科金仓官方发布的最新文档为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
