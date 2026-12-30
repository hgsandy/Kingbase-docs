# 金仓数据库迁移工具怎么选？KDTS与KFS职责辨析

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/884a891d-ce2a-4971-98db-db55e2a500aa.webp)


深夜两点，盯着屏幕上滚动的迁移日志，手指悬在键盘上不敢离开，生怕哪条 SQL 报错就得从头再来。那种感觉，就像搬家搬到一半发现箱子全散了架，东西撒了一地，还得一件件重新打包。如果你正面临数据库迁移的“渡劫”，这种焦虑你一定不陌生。

很多人以为数据库迁移就是把数据“倒”到新库里，其实不然。迁移不仅是数据的搬运，更是业务逻辑的转换和同步机制的构建。选错工具，轻则迁移失败，重则导致业务中断。今天，我们就来彻底理清金仓数据库中两个容易混淆的核心工具：<strong>KDTS</strong>（Kingbase Data Transformation Service，金仓数据迁移服务）与 <strong>KFS</strong>（Kingbase FlySync，金仓异构数据同步软件），帮你找到最适合的技术落地方案。

## 迁移前的困惑：搬家还是同步？

在开始选型之前，我们需要先明确一个核心概念：<strong>你是要一次性“搬家”，还是要实时“同步”？</strong>

很多开发者在接到迁移任务时，第一反应是找一个能“一键搞定”的工具。这种想法没错，但不够精准。数据库迁移通常分为两个截然不同的阶段：
1.  <strong>存量迁移</strong>：将历史数据、表结构、存储过程从源数据库一次性或分批迁移到目标数据库。这就像搬家，虽然麻烦，但是一次性的。
2.  <strong>增量同步</strong>：在迁移完成后，或者在双写运行期间，保持源库和目标库的数据实时或准实时一致。这就像是在搬家期间，你每天发生的购物、收入支出都要实时记在两个账本上。

如果你只做了“搬家”，而没有“同步”，一旦源库还有新数据产生，或者迁移后需要回退，业务就会面临数据断层。反之，如果你只需要一次性迁移，却引入了复杂的实时同步链路，不仅架构冗余，还会增加运维成本。

<strong>电科金仓（原人大金仓）</strong> 针对这两个不同场景，提供了两套独立的工具：<strong>KDTS</strong> 负责“搬家”，<strong>KFS</strong> 负责“同步”。理解它们的职责边界，是成功迁移的第一步。

## 核心概念解析：KDTS 与 KFS 的身份定位

为了让你更直观地理解，我们可以用一个生活中的类比：

-   <strong>KDTS 是“智能搬家公司”</strong>：你告诉它从哪搬到哪，它负责打包（结构迁移）、运输（数据迁移）、拆箱（数据加载）和摆好（索引重建）。它关注的是<strong>结果的准确性</strong>和<strong>迁移的效率</strong>。
-   <strong>KFS 是“实时记账员”</strong>：它不搬箱子，它只关注“变化”。源库每产生一笔新数据，它就实时记录并同步到目标库。它关注的是<strong>数据的一致性</strong>和<strong>实时性</strong>。

### KDTS：全场景迁移的执行者

KDTS（Kingbase Data Transformation Service）是金仓官方提供的专业数据库迁移工具。它的核心定位是<strong>异构数据库之间的对象与数据迁移</strong>。

根据官方资料，KDTS 支持 Oracle、MySQL、SQL Server、PostgreSQL、国产数据库等多种主流数据库作为源端或目标端。它的核心能力包括：

1.  <strong>智能翻译</strong>：自动处理源库与目标库之间的数据类型映射和语法转换。比如，Oracle 的 `VARCHAR2` 到金仓的 `VARCHAR` 的自动适配，以及 PL/SQL 存储过程的语法转换。
2.  <strong>并行迁移</strong>：基于多线程异步处理机制，大幅提升迁移效率。
3.  <strong>完善容错</strong>：支持断点续传、二次迁移、出错继续/终止等策略。网络闪断了也不怕，可以从断点处继续，无需从头再来。
4.  <strong>双形态支持</strong>：提供 Web 界面（BS 版）和命令行（SHELL 版），满足不同操作习惯。

<strong>关键事实</strong>：KDTS 是一个<strong>执行型工具</strong>。它不负责持续的增量同步，它的使命是完成从源库到目标库的<strong>全量迁移</strong>和<strong>结构转换</strong>。

### KFS：实时同步的守护者

KFS（Kingbase FlySync）是金仓提供的<strong>异构数据同步软件</strong>。它的核心定位是<strong>基于日志的实时数据同步</strong>。

KFS 不同于 KDTS，它不关心表结构是否完全一致（虽然它也支持结构同步，但核心优势在于数据），它关心的是<strong>数据变更</strong>。它通过解析源数据库的 Redo Log、Archive Log 或 Binlog，捕获数据变更，并将其实时应用到目标数据库。

<strong>关键事实</strong>：KFS 是一个<strong>持续型工具</strong>。它可以在迁移完成后，保持源库和目标库的<strong>增量数据一致</strong>；也可以在双写期间，作为数据路由和同步的中枢。

## 深入分析：为什么不能混用？

很多开发者容易混淆 KDTS 和 KFS，认为“既然 KFS 能同步数据，那能不能用它来完成初始迁移？”或者“既然 KDTS 能迁移数据，那能不能用它来做实时同步？”

答案是否定的。虽然理论上可以通过某些手段绕过限制，但在生产环境中，这种混用会带来巨大的风险。

### 1. 技术原理的差异

<strong>KDTS 的原理是“全量抽取 + 转换 + 加载”</strong>。
它首先扫描源库的元数据，生成迁移脚本或中间文件，然后进行数据类型的映射转换，最后批量加载到目标库。这个过程是<strong>批处理</strong>的，适合处理 GB 到 TB 级别的历史数据。它的设计目标是<strong>一次性</strong>的准确性。

<strong>KFS 的原理是“日志解析 + 实时投递”</strong>。
它持续监听源库的日志流，解析出 INSERT、UPDATE、DELETE 操作，然后通过 TCP/IP 网络实时投递到目标库。这个过程是<strong>流处理</strong>的，适合处理毫秒级的数据变更。它的设计目标是<strong>持续</strong>的一致性。

### 2. 职责边界的清晰化

如果混淆两者，会导致以下问题：

-   <strong>用 KFS 做全量迁移</strong>：KFS 虽然支持结构同步和数据同步，但其初始全量加载效率远低于 KDTS。KDTS 针对大表迁移进行了多线程并行优化，而 KFS 的日志解析机制在海量历史数据面前会显得笨重且缓慢。
-   <strong>用 KDTS 做实时同步</strong>：KDTS 没有持续监听日志的能力。即使你通过脚本定时调用 KDTS，它也是“快照式”的，无法保证数据的实时一致性，且会产生巨大的网络 IO 和数据库负载。

<strong>以金仓数据库为例，其架构设计严格区分了这两种职责</strong>：
-   <strong>KingbaseES</strong> 提供强大的内核支持，包括对 Oracle、MySQL 等源库的兼容引擎。
-   <strong>KDTS</strong> 作为迁移执行层，利用金仓的兼容引擎进行语法转换。
-   <strong>KFS</strong> 作为同步链路层，利用金仓的高可用架构确保同步链路的稳定。

这种解耦设计，使得每个工具都能在其擅长的领域做到极致。

## 实践应用：如何选择你的迁移方案？

在实际项目中，你应该如何组合使用 KDTS 和 KFS？以下是一个典型的<strong>平滑迁移最佳实践</strong>流程：

### 场景一：一次性迁移（割接式）

<strong>适用场景</strong>：系统停机窗口允许，数据量不大，或者迁移后源库不再使用。

<strong>工具选择</strong>：<strong>KDTS</strong>

<strong>操作步骤</strong>：
1.  <strong>评估</strong>：使用 <strong>KDMS</strong>（Kingbase Data Migration System，金仓数据库迁移评估系统）对源库进行扫描，生成兼容性分析报告。
2.  <strong>迁移</strong>：使用 <strong>KDTS</strong> 进行全量结构和数据迁移。
    -   在 KingbaseES 中，你可以通过 Web 界面或命令行配置源端和目标端。
    -   例如，从 MySQL 迁移到 KingbaseES，需确保目标库兼容模式设置为 MySQL。
3.  <strong>验证</strong>：通过 KDTS 生成的迁移报告，对比对象数量和行数，确保迁移完整。

### 场景二：平滑迁移（双写+同步）

<strong>适用场景</strong>：业务不能停机，需要逐步切换流量，或者源库和目标库需要长期保持数据一致。

<strong>工具组合</strong>：<strong>KDTS + KFS</strong>

<strong>操作步骤</strong>：
1.  <strong>评估与改造</strong>：使用 <strong>KDMS</strong> 评估兼容性，修改应用代码中的 SQL 语法。
2.  <strong>全量迁移</strong>：使用 <strong>KDTS</strong> 将源库的历史数据全量迁移到金仓数据库。
3.  <strong>增量同步</strong>：启动 <strong>KFS</strong>，配置源库（如 Oracle/MySQL）和金仓数据库的同步链路。
    -   KFS 会自动解析源库的日志，并将增量变更实时同步到金仓。
4.  <strong>流量切换</strong>：逐步将应用流量切换到金仓数据库。
5.  <strong>监控与验证</strong>：通过 KFS 的监控平台，观察同步延迟和数据一致性。

<strong>以金仓数据库为例，其 KFS 实现方案是</strong>：
-   支持 Oracle 的 Redo Log、MySQL 的 Binlog、PostgreSQL 的 WAL 等多种日志格式。
-   提供断点续传和数据校验功能，确保同步链路的可靠性。

### 场景三：容灾与备份

<strong>适用场景</strong>：建立异地容灾中心，或者需要实时备份。

<strong>工具选择</strong>：<strong>KFS</strong>

<strong>操作步骤</strong>：
1.  配置 KFS 将主库的变更实时同步到备库。
2.  备库可以是只读状态，用于容灾切换或报表查询。

## 关键决策矩阵

为了帮助你快速决策，请参考下表：

| 维度 | KDTS (Kingbase Data Transformation Service) | KFS (Kingbase FlySync) |
| :--- | :--- | :--- |
| <strong>核心职责</strong> | 全量迁移、结构转换、数据搬迁 | 增量同步、实时数据一致、容灾 |
| <strong>数据范围</strong> | 历史全量数据 | 变更增量数据 |
| <strong>实时性</strong> | 非实时（一次性） | 实时/准实时 |
| <strong>主要场景</strong> | 割接迁移、离线数据仓库加载 | 平滑迁移、双活、容灾 |
| <strong>技术原理</strong> | ETL（抽取-转换-加载） | CDC（变更数据捕获） |
| <strong>典型工具</strong> | KDTS Web/CLI | KFS 同步引擎 |

## 常见误区澄清

1.  <strong>“KFS 可以替代 KDTS 吗？”</strong>
    不可以。KFS 擅长增量，不擅长全量。虽然 KFS 支持结构同步，但在处理 TB 级历史数据时，效率远低于 KDTS。

2.  <strong>“KDTS 可以实时同步吗？”</strong>
    不可以。KDTS 是批处理工具，没有日志监听能力。如果需要实时同步，必须使用 KFS。

3.  <strong>“迁移完成后，KFS 还需要运行吗？”</strong>
    这取决于你的架构。如果是割接迁移，迁移完成后 KFS 可以停止。如果是平滑迁移或容灾，KFS 需要长期运行以保持一致性。

## 结语

选择金仓数据库迁移工具，关键在于明确你的<strong>业务连续性要求</strong>和<strong>停机窗口</strong>。如果需要一次性搬家，选 <strong>KDTS</strong>；如果需要实时同步，选 <strong>KFS</strong>。两者互补，共同构成了金仓数据库平滑迁移的完整解决方案。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件、版本能力及实施细节，请以金仓数据库官方发布说明和对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
