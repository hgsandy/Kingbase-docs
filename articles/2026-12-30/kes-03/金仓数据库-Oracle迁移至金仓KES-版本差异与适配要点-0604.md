# 金仓数据库｜Oracle迁移至金仓KES：版本差异与适配要点

在企业的IT架构演进中，将核心业务从 Oracle 数据库平滑迁移至金仓 [KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/best_practice/oracle_best_practice) 是一项既充满机遇又伴随挑战的任务。很多开发工程师在接到迁移任务时，第一反应往往是担忧：Oracle 中那些复杂的存储过程、特有的系统视图，甚至是一些隐式的参数行为，在迁移后还能正常工作吗？

实际上，这种担忧并非多余。Oracle 和 KingbaseES 虽然都遵循 SQL 标准，但在底层实现、对象命名习惯以及特定功能的支持范围上存在显著差异。如果不提前梳理清楚这些“版本差异”和“适配要点”，迁移过程可能会遭遇意想不到的阻碍。

本文将聚焦于开发工程师的核心关切，通过拆解迁移前的“源端盘点”工作，帮助你在动手之前就能识别出潜在的风险点。我们将明确不同 Oracle 版本的适用范围，以及 KingbaseES 在[兼容模式](https://www.kingbase.com.cn/solution/details_522_491.html)下需要重点关注的配置项，确保你的迁移路径清晰、可控。

## 为什么迁移前必须做“源端盘点”？

在开始任何数据库迁移之前，最关键的步骤不是直接安装目标数据库，而是对源端（即当前的 Oracle 数据库）进行彻底的“体检”。这被称为源端盘点。

对于开发工程师而言，源端盘点的核心价值在于识别“哪些东西需要改，哪些东西不用动”。Oracle 数据库经过几十年的发展，积累了大量特有的语法和对象。例如，Oracle 的 PL/SQL 过程化语言非常强大，但 KingbaseES 在兼容 Oracle 模式时，虽然支持大部分 PL/SQL，但在某些高级特性、系统包调用或特定数据类型映射上可能存在细微差别。

如果不进行盘点，直接进行数据搬迁，很可能在应用上线后才发现某些报表跑不通、某些定时任务失效。因此，源端盘点是迁移工程中不可或缺的第一步，它决定了后续迁移工具的选择和代码改造的工作量。

## 源端盘点 · 版本适用范围对照表

在迁移项目中，Oracle 源端的版本直接决定了迁移的可行性和复杂性。金仓 KingbaseES 提供了专门的兼容版本来应对不同代际的 Oracle 数据库。

KingbaseES 提供了专门的兼容版本来应对不同代际的 Oracle 数据库，其迁移工具支持广泛的 Oracle 版本。具体的兼容性细节（如特定版本支持）建议查阅对应 KingbaseES 版本的官方文档。

<strong>关键解读：</strong>
*   <strong>广泛兼容性</strong>：KingbaseES 的迁移工具支持从较老版本到最新主流版本的多个主要 Oracle 版本。无论是遗留的老系统还是较新的业务库，通常都在官方支持范围内。
*   <strong>工具分工</strong>：
    *   <strong>KDTS</strong>：主要用于<strong>离线迁移</strong>。它负责将 Oracle 中的表、视图、序列、函数、存储过程、程序包、同义词、触发器、用户自定义类型等对象，以及数据本身，搬迁到 KingbaseES 中。
    *   <strong>KFS</strong>：主要用于<strong>在线同步</strong>。在迁移的最后阶段，或者需要保持双写时，KFS 负责将 Oracle 产生的增量数据实时同步到 KingbaseES，实现业务无感切换。

<strong>注意</strong>：具体的兼容性细节（如特定 PL/SQL 块的支持程度）可能因 KingbaseES 的小版本而异。建议在迁移前，查阅对应 KingbaseES 版本的《应用开发指南》或《迁移工具手册》以获取最精确的语法支持列表。

## 迁移前的适配要点：配置与准备

确定了源端版本和迁移工具后，接下来的适配工作主要集中在目标端 KingbaseES 的配置和源端数据的预处理上。

### 1. 开启 Oracle 兼容模式

KingbaseES 并非原生 Oracle，它通过兼容层来实现对 Oracle 语法和行为的模拟。在迁移前，必须确保目标 KingbaseES 实例已正确开启 Oracle 兼容模式。

这通常涉及修改 KingbaseES 的配置文件。你需要设置兼容参数，以告诉数据库引擎：“请尽量模仿 Oracle 的行为”。例如，可能需要调整会话级别的兼容参数，以确保 SQL 解析器按照 Oracle 的规则工作。

<strong>操作建议</strong>：
*   使用 `sys_admin` 或 `system` 用户登录数据库。
*   检查 KingbaseES 配置文件（如 kingbase.conf，视版本而定）中的兼容相关参数（如 compatibility_level 或 compatibility_mode），具体参数名请参考对应版本的官方文档。
*   重启数据库服务使配置生效，或通过 `SET` 命令在会话级别临时调整。

### 2. 对象迁移的预处理

Oracle 中的数据库对象（如表、索引、约束）在迁移到 KingbaseES 时，可能会遇到命名规范或类型映射的问题。

*   <strong>数据类型映射</strong>：Oracle 的 `VARCHAR2`、`NUMBER` 等类型在 KingbaseES 中有对应的标准 SQL 类型（如 `VARCHAR`、`NUMERIC`）。KDTS 工具通常会自动处理大部分常见类型的映射，但自定义类型或复杂类型可能需要人工介入。
*   <strong>大小写敏感</strong>：Oracle 默认将未加双引号的标识符转为大写，而 KingbaseES 默认转为小写。这种差异可能导致应用代码中引用表名或字段名时出现“找不到对象”的错误。
    *   <strong>适配策略</strong>：在迁移前，建议对应用代码进行一次扫描，检查是否有硬编码的大小写标识符。如果有，需在代码中统一改为双引号包裹，或在 KingbaseES 配置中调整标识符处理策略。

### 3. 迁移工具的配置优化

KDTS 和 KFS 都提供了一些默认参数，但在处理大规模数据或复杂结构时，默认值可能不是最优的。

*   <strong>连接数限制</strong>：KDTS 提供连接数等性能参数的配置选项，在数据量巨大时，可能需要调整此参数以提高迁移效率。
*   <strong>批量提交大小</strong>：KDTS 支持配置批量写入的记录数和每次提交的大小。针对大表迁移，适当调整批量提交大小可以显著提升性能。
*   <strong>LOB 字段处理</strong>：如果源库中包含大量 `BLOB` 或 `CLOB` 数据，需关注 KDTS 的预读取大小配置，以避免内存溢出或迁移中断。

## 迁移路径选择：离线 vs 在线

根据业务对停机时间的容忍度，你可以选择两种主要的迁移路径。每种路径对版本差异的适配重点略有不同。

### 路径一：离线迁移（适合维护窗口充足）

<strong>适用场景</strong>：业务系统可以接受数小时甚至数天的停机时间；数据一次性搬迁。

<strong>核心工具</strong>：KDTS (Kingbase Data Transformation Service)

<strong>步骤概要</strong>：
1.  <strong>评估</strong>：使用迁移评估工具对 Oracle 源库进行扫描，生成兼容性报告，识别需要修改的 SQL 和对象。
2.  <strong>改造</strong>：根据评估报告，修改应用代码和存储过程。
3.  <strong>迁移</strong>：使用 KDTS 将结构（Schema）和数据（Data）从 Oracle 搬迁到 KingbaseES。
4.  <strong>验证</strong>：比对源端和目标端的数据一致性，运行应用测试用例。

<strong>适配要点</strong>：离线迁移重点在于<strong>对象和数据的完整搬迁</strong>。你需要确保所有 Oracle 特有的对象（如序列、触发器、包）都被正确转换。KDTS 支持迁移大部分 Oracle 对象，但复杂的过程化代码可能需要手动重写。

### 路径二：在线迁移（适合业务零停机）

<strong>适用场景</strong>：核心业务系统不能停机；需要平滑过渡，新旧库并行运行一段时间。

<strong>核心工具</strong>：KDTS + KFS (Kingbase FlySync)

<strong>步骤概要</strong>：
1.  <strong>初始同步</strong>：使用 KDTS 进行全量数据搬迁，将 Oracle 的历史数据复制到 KingbaseES。
2.  <strong>增量追平</strong>：启动 KFS，配置 Oracle 为源端，KingbaseES 为目标端。KFS 会实时捕获 Oracle 的 Redo Log 或采用其他方式，将增量变更同步到 KingbaseES。
3.  <strong>数据校验</strong>：在同步过程中，KFS 提供数据校验功能，确保两端数据一致。
4.  <strong>切换</strong>：当数据延迟趋近于 0 且校验通过后，将应用连接指向 KingbaseES，下线 Oracle。

<strong>适配要点</strong>：在线迁移重点在于<strong>实时同步的稳定性</strong>。KFS 作为独立的数据同步软件，不承载业务存储，它负责将 Oracle 的变更“追平”到 KingbaseES。你需要重点关注 KFS 的网络配置、断点续传能力以及数据过滤规则（如是否需要同步所有表，还是只同步特定业务表）。

## 开发工程师的实战 Checklist

为了帮助你更好地执行迁移，以下是一份针对开发工程师的适配检查清单：

*   [ ] <strong>版本确认</strong>：确认源端 Oracle 的具体版本号，并核对是否在 KingbaseES 支持的广泛版本范围内。
*   [ ] <strong>对象扫描</strong>：使用迁移评估工具扫描 Oracle 库，列出所有存储过程、函数、包、触发器的数量及类型。
*   [ ] <strong>语法差异</strong>：检查代码中是否使用了 Oracle 专有函数，并准备 KingbaseES 的替代方案。
*   [ ] <strong>数据类型映射</strong>：检查 `VARCHAR2`、`NUMBER`、`DATE` 等类型的映射，特别是涉及精度和长度的字段。
*   [ ] <strong>大小写规范</strong>：统一代码中标识符的大小写处理策略，避免迁移后因大小写敏感导致的问题。
*   [ ] <strong>依赖检查</strong>：确认应用是否依赖 Oracle 特有的系统包，这些在 KingbaseES 中可能有不同的实现或需要额外配置。
*   [ ] <strong>性能参数</strong>：根据数据量，调整 KDTS 的连接数和批量提交大小，以及 KFS 的同步线程数。

## 结语

从 [Oracle 迁移](https://bbs.kingbase.com.cn/forumDetail?articleId=2dfe300ced3542ff12b811565165a592)至金仓 KingbaseES，并非简单的数据搬运，而是一次对应用架构和代码质量的深度审视。通过前期的“源端盘点”，你能够清晰地识别出版本差异带来的适配挑战。

记住，KingbaseES 提供了强大的兼容能力和成熟的迁移工具链（KDTS 和 KFS），但成功的关键在于<strong>细致的评估</strong>和<strong>针对性的代码改造</strong>。不要试图“盲目迁移”，而应利用工具的科学评估功能，将风险控制在迁移之前。

对于开发工程师而言，掌握这些版本差异和适配要点，不仅能确保迁移项目的顺利交付，更能借此机会优化代码结构，提升系统在国产化环境下的运行效率和稳定性。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
