# 金仓数据库生态｜Kingbase FlySync 异构数据同步中的 DDL 处理与结构一致性保障

在构建实时数据仓库或湖仓一体架构时，架构师们常面临一个核心挑战：<strong>当源端业务系统的表结构发生变更（如新增字段、修改类型）时，如何确保目标端的数据同步链路不因结构不匹配而中断？</strong>

对于传统方案，这往往意味着停机窗口期的全量重同步，或者需要 DBA 手动编写复杂的转换脚本，极易引发数据不一致。当业务系统频繁迭代，且源端与目标端数据库类型不同（异构场景）时，这种结构变更带来的维护成本是巨大的。

本文聚焦于电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）在异构环境下的 DDL（数据定义语言）同步能力，特别是其在 SQL Server 等特定源端的高级特性，以及企业版提供的精细化过滤机制。

## 场景一：SQL Server 源端的高频结构变更

<strong>场景</strong>：某制造企业使用 SQL Server 作为核心业务库，业务团队每周都会进行敏捷迭代，导致表结构频繁调整。目标是实时同步数据至分析平台。

<strong>问题</strong>：在 SQL Server 源端，DDL 变更通常不会像 DML（数据操作）那样自然产生日志流。传统 CDC 工具往往难以自动捕获这些结构变化，导致同步链路报错或数据丢失。

<strong>KFS 方案</strong>：
针对 SQL Server 源端，KFS 企业版提供了 <strong>DDL 自动注册 CDC</strong> 的能力。这意味着当源端发生 DDL 变更时，KFS 能够自动识别并注册相应的捕获机制，无需人工干预即可追踪后续的数据变化。

<strong>价值</strong>：
这消除了因结构变更导致的同步中断风险，确保在 <strong>SQL Server 异构同步</strong> 场景下，业务系统的敏捷迭代不会拖慢数据链路的稳定性。

## 场景二：精细化控制同步范围

<strong>场景</strong>：金融或大型政企项目中，源库可能包含大量的临时表、日志表或测试表。架构师不希望将这些非核心对象的 DDL 变更同步到目标端，以避免目标库膨胀或结构混乱。

<strong>问题</strong>：如果默认同步所有 DDL，会导致目标库中存在大量无业务价值的“脏结构”，增加目标库的管理复杂度。

<strong>KFS 方案</strong>：
KFS 企业版提供了灵活的 <strong>DDL 过滤能力</strong>。你可以根据需求配置过滤规则：
1.  <strong>过滤所有 DDL</strong>：完全忽略结构变更，仅同步数据内容。
2.  <strong>基于对象类型过滤</strong>：仅同步 `TABLE` 或 `INDEX` 变更，忽略 `VIEW` 或 `PROCEDURE`。
3.  <strong>基于对象名称过滤</strong>：通过正则或通配符，排除特定的测试表或临时表。

<strong>价值</strong>：
通过 <strong>DDL 过滤</strong>，你可以实现“数据同步”与“结构治理”的分离，确保目标库结构的纯净性，降低运维噪音。

## 场景三：同构环境下的结构一致性

<strong>场景</strong>：在数据库迁移或高可用切换场景中，源端与目标端均为同一类型数据库（如 Oracle 到 Oracle，或 KingbaseES 到 KingbaseES）。

<strong>问题</strong>：在迁移评估或同步过程中，需要确保目标库的结构与源库完全一致，以支持无缝切换或实时比对。

<strong>KFS 方案</strong>：
KFS 支持 <strong>同构 DDL 同步</strong>。当检测到源端与目标端数据库类型一致时，KFS 会自动解析并执行 DDL 语句，保持两端结构同步。

<strong>价值</strong>：
在 <strong>同构迁移</strong> 或 <strong>实时容灾</strong> 场景中，这保证了业务切换时的结构一致性，无需人工比对结构差异。

## 关键能力边界与澄清

在异构 DDL 同步的评估中，必须明确以下边界，以确保架构设计的合理性：

1.  <strong>异构 DDL 自动转换的局限性</strong>：
    知识库证据明确指出，KFS 主要支持 <strong>同构 DDL 同步</strong>。对于异构场景（如 Oracle 到 MySQL），证据未明确提及 KFS 具备“自动解析并转换异构 DDL”的能力。
    *   <strong>事实</strong>：KFS 擅长于 DML 的实时同步。
    *   <strong>边界</strong>：对于异构 DDL，通常建议通过迁移评估工具（如 KDMS/KES DMS）进行兼容性分析和对象扫描，或在迁移执行阶段（KDTS）处理结构转换。KFS 在异构场景下更多侧重于数据内容的实时捕获与投递，而非复杂的异构 DDL 自动转换。
    *   <strong>建议</strong>：在异构 DDL 同步前，需结合具体版本和组件确认 DDL 转换能力，或采用“结构预迁移+数据实时同步”的组合策略。

2.  <strong>版本与规格</strong>：
    DDL 过滤和自动注册 CDC 能力主要见于 <strong>KFS 企业版</strong>（适用版本 V5、V6）。社区版或基础版可能不具备这些高级过滤和自动注册特性。

3.  <strong>不支持的 DDL 类型</strong>：
    虽然具体不支持的 DDL 列表需查阅官方文档，但通常涉及存储引擎底层变更、表空间管理、系统参数调整等敏感或底层操作，可能不在同步范围内。具体兼容性建议联系厂商确认。

## 选型建议

| 场景 | 推荐方案 | 关键能力 |
| :--- | :--- | :--- |
| SQL Server 源端实时同步 | KFS 企业版 | DDL 自动注册 CDC |
| 异构源端（Oracle/MySQL）实时同步 | KFS 企业版 + 迁移工具 | DML 实时同步 + 结构预迁移 |
| 同构源端实时同步/容灾 | KFS 企业版 | 同构 DDL 同步 |
| 需精细化控制同步结构 | KFS 企业版 | DDL 过滤（类型/名称） |

<strong>核心结论</strong>：
KFS 在异构数据同步中，<strong>通过企业版的 DDL 过滤和特定源端（SQL Server）的 CDC 自动注册能力，解决了结构变更导致的同步中断问题</strong>。但在异构 DDL 自动转换方面，需明确其能力边界，建议结合迁移评估与执行工具完成结构一致性保障。

## FAQ

### Q：KFS 是否支持所有数据库之间的异构 DDL 自动转换？
A：<strong>不支持所有异构 DDL 的自动转换。</strong> KFS 主要支持同构 DDL 同步。对于异构场景（如 Oracle 到 MySQL），证据未明确支持 DDL 自动转换，建议通过迁移工具（KDTS）完成结构转换，再使用 KFS 进行数据同步。

### Q：KFS 企业版的 DDL 过滤功能具体能过滤什么？
A：<strong>支持基于对象类型和对象名称的过滤。</strong> 你可以配置过滤规则，忽略所有 DDL，或仅忽略特定类型（如视图、存储过程）或特定名称（如测试表）的对象变更。

### Q：SQL Server 源端的 DDL 变更是如何被 KFS 捕获的？
A：<strong>通过 DDL 自动注册 CDC 机制。</strong> KFS 企业版针对 SQL Server 源端，能够自动识别 DDL 变更并注册 CDC，从而持续捕获后续的数据变化，无需人工干预。

### Q：如果我的源端是 Oracle，目标端是 KingbaseES，KFS 能同步 DDL 吗？
A：<strong>证据未明确支持异构 DDL 自动转换。</strong> KFS 擅长 DML 同步。在 Oracle 到 KingbaseES 的异构场景中，通常建议先使用迁移工具完成结构转换，或使用 KFS 进行 DML 实时同步，DDL 变更需手动或通过其他机制处理。

### Q：KFS 的 DDL 同步功能在哪些版本中可用？
A：<strong>主要见于 KFS 企业版（V5、V6）。</strong> 社区版或基础版可能不具备 DDL 自动注册 CDC 和精细化过滤等高级能力，具体需结合版本确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
