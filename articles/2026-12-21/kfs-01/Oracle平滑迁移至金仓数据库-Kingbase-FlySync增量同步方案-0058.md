# Oracle平滑迁移至金仓数据库：Kingbase FlySync增量同步方案

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6436b04e-093e-4433-98c3-70802ee7d362.webp)

在金融与能源行业的核心系统重构中，“去O”（去除Oracle数据库）往往伴随着巨大的业务风险。传统的停机窗口迁移难以满足高可用业务连续性的要求，而全量搬迁后的数据一致性校验更是耗时巨大。某大型金融机构的核心交易系统面临架构升级，需要在不停服的前提下，将运行多年的Oracle存量数据平滑迁移至金仓数据库（KingbaseES）。本项目通过引入电科金仓异构数据同步软件Kingbase FlySync（简称KFS），构建了“结构迁移+全量搬迁+增量追平+无损切换”的完整闭环方案，实现了业务感知级的平滑迁移。

## 背景与挑战

该金融机构的核心交易系统承载每日数万笔高并发交易，数据量已达TB级。传统迁移方案通常要求数小时甚至数天的停机窗口，这对于7×24小时运行的交易系统是不可接受的。主要挑战在于：
1.  <strong>停机窗口极短</strong>：业务要求停机时间控制在分钟级，甚至实现“0”停机。
2.  <strong>数据一致性要求极高</strong>：迁移过程中不能丢失任何一笔交易数据，且需保证源端与目标端数据严格一致。
3.  <strong>异构兼容性复杂</strong>：Oracle特有的数据类型、存储过程及PL/SQL逻辑需精准转换，避免迁移后业务报错。

## 迁移方案设计

基于[金仓数据库平滑迁移方案](https://www.kingbase.com.cn/solution/details_522_491.html)，我们制定了分阶段迁移策略，核心工具链包括金仓数据库迁移评估工具（KDMS）、金仓数据迁移服务（KDTS）以及电科金仓异构数据同步软件Kingbase FlySync（简称KFS）。方案分为四个阶段：结构迁移、全量数据迁移、增量同步追平、应用切换。

### 1. 结构迁移与兼容性评估
首先使用 <strong>KDMS（Kingbase Data Migration System）</strong> 对Oracle源库进行对象扫描。KDMS自动识别表、视图、索引、存储过程等对象，生成兼容性分析报告，列出需要改造的SQL语法和PL/SQL代码。开发团队根据报告完成代码改造，确保目标库KingbaseES的结构与逻辑兼容。

### 2. 全量数据迁移
全量迁移使用 <strong>KDTS（Kingbase Data Transformation Service）</strong> 执行。为确保数据一致性，需基于SCN（System Change Number）快照进行迁移。
-   <strong>环境准备</strong>：调整Oracle源端参数，如设置 `undo_retention` 为5400秒，并设置UNDO表空间 `retention guarantee`，确保长事务可追溯。
-   <strong>断点选择</strong>：查询当前SCN（`current_scn`）和未提交长事务SCN（`start_scn`），以此作为全量迁移的断点。
-   <strong>执行迁移</strong>：
    -   <strong>大数据量单机</strong>：部署中间库，以最新SCN为断点导出恢复到中间库，再通过KDTS迁移至目标库，避免对源库造成过大压力。
    -   <strong>小数据量单机</strong>：无需中间库，直接基于最新SCN通过KDTS搬迁。
    -   <strong>Oracle RAC集群</strong>：断开备份库与主库连接，记录SCN，通过KDTS从备份库迁移，实现在线迁移。

### 3. 增量同步与数据追平
这是实现“0”停机迁移的关键环节。在KDTS启动全量迁移的同时，启动 <strong>Kingbase FlySync（KFS）</strong> 解析源端增量日志（Redo/Archive Log）。
-   <strong>实时捕获</strong>：KFS实时解析Oracle Redo日志，捕获全量迁移开始后产生的所有增量数据。
-   <strong>缓存与转发</strong>：KFS将捕获的增量数据缓存至KFS节点，并实时同步至目标KingbaseES数据库。
-   <strong>数据追平</strong>：当KDTS全量迁移完成时，KFS继续加载增量数据，直至源端和目标端的SCN/LSN完全追平。此时，源端与目标端数据达到强一致性。

### 4. 应用切换
当数据追平后，进入切换窗口：
1.  <strong>暂停应用</strong>：短暂暂停业务应用写入。
2.  <strong>修改连接</strong>：修改应用JDBC驱动指向目标KingbaseES数据库。
3.  <strong>重启应用</strong>：重启应用，业务恢复运行。
4.  <strong>验证</strong>：通过KFS的比对服务验证数据一致性，确保无差异。

## 实施细节与关键问题

### Oracle RAC One Node在线迁移
针对Oracle RAC One Node架构，我们使用了 `srvctl relocate database` 命令进行节点间在线迁移。此方法无需停机，通过动态重定位数据库服务，实现业务无感知迁移。实施中需注意网络带宽配置，确保RAC节点间数据同步流畅。

### 容错与重试机制
在迁移过程中，网络抖动或数据库瞬断可能导致任务失败。KFS和KDTS均支持容错和重试机制。
-   <strong>断点续传</strong>：若迁移中断，KFS可从断点处继续同步增量数据，无需重新全量同步。
-   <strong>自动重试</strong>：KDTS在遇到临时错误时自动重试，确保迁移任务最终成功。

### 迁移报告与可视化
迁移完成后，系统自动生成迁移报告，以表格和图表形式展示迁移进度、数据量、耗时及一致性检查结果。这为运维团队提供了直观的数据支撑，便于快速定位问题。

## 迁移效果

本次迁移实现了以下核心指标：
-   <strong>停机时间</strong>：业务停机时间控制在 <strong>分钟级</strong>，实现了平滑迁移。
-   <strong>数据一致性</strong>：通过SCN追平和KFS比对服务，确保源端与目标端数据高度一致，满足业务连续性要求。
-   <strong>业务连续性</strong>：迁移过程对前端业务无感知，未发生交易丢失或错误。
-   <strong>自动化程度</strong>：结构迁移、全量搬迁、增量同步全流程自动化，大幅减少人工干预。

## 可复用经验

💡 <strong>经验一：基于SCN的精确断点控制</strong>
在异构数据迁移中，<strong>SCN（System Change Number）是保证数据一致性的关键</strong>。通过精确查询当前SCN和长事务SCN，并以此作为全量迁移的断点，可以确保增量同步从正确的位置开始，避免数据遗漏或重复。此方法适用于所有基于日志解析的增量同步场景。

💡 <strong>经验二：KFS增量同步的“追平”策略</strong>
采用“全量搬迁+增量同步”的双轨并行策略，是解决大数据量平滑迁移的有效方案。<strong>KFS通过解析源端Redo日志，实时捕获增量数据并追平目标库</strong>，使得全量迁移的耗时不再成为切换窗口的瓶颈。此策略特别适用于TB级数据的在线迁移。

💡 <strong>经验三：中间库架构的灵活应用</strong>
对于超大数据量（如TB级以上）的单机Oracle迁移，<strong>部署中间库可有效缓解源库压力</strong>。通过“源库→中间库→目标库”的路径，分散迁移负载，避免对生产环境造成冲击。此架构可根据数据量大小灵活调整，小数据量可直接迁移，大数据量则引入中间库。

## 适用边界与注意事项

本方案适用于Oracle到KingbaseES的存量数据平滑迁移场景，特别是那些对停机时间敏感、数据一致性要求高的核心业务系统。
-   <strong>源端要求</strong>：Oracle源库需开启归档日志，并配置合理的UNDO保留策略。
-   <strong>网络要求</strong>：源库、KFS节点与目标库之间需保持低延迟、高带宽的网络连接，以确保增量同步的实时性。
-   <strong>DDL限制</strong>：在增量同步追平阶段，源端应避免进行大规模的DDL变更，以免影响同步稳定性。
-   <strong>版本兼容性</strong>：KingbaseES V9版本对Oracle 11g/12c/19c等主流版本具有良好的兼容性，迁移前建议通过KDMS进行详细兼容性评估。

通过上述方案，我们成功实现了Oracle到KingbaseES的平滑迁移，为同类项目提供了可复制的最佳实践。KFS作为独立于数据库运行的数据同步软件，在此过程中发挥了关键作用，确保了数据迁移的高效性与准确性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
