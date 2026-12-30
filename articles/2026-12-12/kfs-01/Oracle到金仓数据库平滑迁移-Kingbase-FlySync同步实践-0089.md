# Oracle到金仓数据库平滑迁移：Kingbase FlySync同步实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

<strong>单案例</strong>复盘。

### 摘要
某金融机构核心交易系统面临底层数据库架构升级，需将Oracle存量数据平滑迁移至金仓数据库。项目采用<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>结合KDTS构建“0”停机迁移方案，通过结构迁移、全量搬迁、增量追平三步走策略，实现了TB级数据的高效搬迁与业务无缝切换。

### 背景
随着该机构业务规模扩张，原有Oracle架构在并发处理与扩展性上遭遇瓶颈。为提升系统自主可控能力与运维效率，IT部门决定实施数据库替换，将核心业务迁移至金仓数据库（KingbaseES）。由于核心系统对数据一致性要求极高，且需保证业务连续性，传统停机迁移方案不可行，必须采用平滑迁移技术。

### 挑战
项目面临三大核心挑战：
1. <strong>异构数据兼容</strong>：Oracle与KingbaseES在数据类型、SQL语法及存储过程实现上存在差异，需确保对象与数据无损迁移。
2. <strong>不停机要求</strong>：业务系统需7×24小时运行，迁移过程不能中断服务，要求实现<strong>增量数据实时同步与秒级追平</strong>。
3. <strong>长事务处理</strong>：源端存在未提交的长事务，需在迁移过程中妥善处理，避免数据丢失或状态不一致。

### 方案
项目采用“结构迁移+全量数据+增量同步”的分阶段平滑迁移架构：
1. <strong>结构迁移</strong>：使用KDMS进行对象扫描与兼容性分析，完成表、视图、序列等结构迁移。
2. <strong>全量搬迁</strong>：利用KDTS基于SCN快照机制，将存量数据迁移至目标端，支持处理长事务。
3. <strong>增量同步</strong>：部署<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>，解析Oracle Redo日志，缓存并实时同步增量数据至KingbaseES。
4. <strong>追平与切换</strong>：当KFS同步延迟趋近于零时，切换JDBC驱动重启应用，完成业务割接。

### 实施
<strong>1. 结构迁移与兼容性适配</strong>
首先使用KDMS对Oracle源端进行全量对象扫描，识别出需改造的SQL语句与存储过程。开发人员根据兼容性报告完成代码改造，并通过KDTS进行结构迁移，确保目标端KingbaseES对象结构完整。

<strong>2. 全量数据搬迁</strong>
查询Oracle源端当前SCN号，使用KDTS指定SCN进行全量数据迁移。KDTS支持WEB UI与CLI两种形态，便于自动化运维。针对未提交的长事务，KDTS采用快照隔离机制，确保迁移数据的一致性。

<strong>3. 增量同步与追平</strong>
部署KFS进行增量数据同步。KFS解析Oracle Redo日志，将变更数据实时同步至KingbaseES。在同步过程中，KFS提供断点续传与数据校验功能，确保数据完整性。随着增量数据逐步追平，同步延迟从分钟级降至秒级，最终实现<strong>数据实时同步与秒级追平</strong>。

<strong>4. 业务切换</strong>
当KFS同步延迟稳定在极低水平时，执行业务切换。修改应用JDBC驱动指向KingbaseES，重启应用。整个过程无需调整原有应用逻辑，实现<strong>“0”停机迁移</strong>。

### 效果
项目成功实现Oracle到KingbaseES的平滑迁移，达成以下关键指标：
- <strong>迁移性能</strong>：全量数据迁移效率达到<strong>200G/小时</strong>的理想性能，满足TB级数据迁移需求。
- <strong>业务连续性</strong>：实现<strong>“0”停机迁移</strong>，业务中断时间为零，用户无感知。
- <strong>数据一致性</strong>：通过KFS增量同步与校验机制，确保迁移前后数据完全一致。

### 经验
💡 <strong>经验：增量同步是平滑迁移的核心</strong>
KFS通过解析Redo日志实现增量同步，避免了全量搬迁后的数据不一致风险。通过断点续传与校验机制，确保同步过程的高可靠性，是<strong>“0”停机迁移</strong>的关键支撑。

💡 <strong>经验：全量与增量解耦</strong>
KDTS负责全量数据搬迁，KFS负责增量同步，两者职责分离。全量搬迁可并行执行，增量同步实时进行，两者解耦提升了整体迁移效率与灵活性。

### 边界
本方案适用于对数据一致性要求高、需保证业务连续性的异构数据库迁移场景。
- <strong>适用条件</strong>：源端为Oracle等商业数据库，目标端为KingbaseES；需具备Redo日志解析能力。
- <strong>限制说明</strong>：在不停机迁移过程中，不支持DDL变更，需在迁移前或完成后进行结构调整。
- <strong>性能参考</strong>：200G/小时为理想性能指标，实际性能受网络、硬件及数据分布影响，需结合具体环境评估。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
