# 金仓数据库生态｜SQL Server到KES不停机迁移：Kingbase FlySync同步架构设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/28e590c6-3260-4efe-8880-db7572cdd97e.webp)


在金融核心系统升级或政企数据中台建设的场景中，<strong>业务连续性是最高优先级</strong>。传统的停机迁移方案往往意味着数小时甚至数天的业务中断，这对于7x24小时运行的核心交易系统是不可接受的。为了实现从 Microsoft SQL Server 到 金仓数据库 KingbaseES（KES）的<strong>不停机平滑迁移</strong>，我们需要构建一套基于“存量迁移+增量同步+实时切换”的复合架构。本方案以<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>为核心引擎，结合金仓数据迁移工具（KDTS）完成全量搬迁，确保在迁移过程中线上业务零感知。

## 架构全景：双轨并行的数据流转

本架构的核心逻辑在于将数据迁移拆解为“静态存量”与“动态增量”两条轨道，通过KFS将两者在目标端对齐，最终实现无缝切换。

<strong>第一阶段：存量数据的全量搬迁</strong>
全量数据的搬迁是迁移的基础。由于KFS专注于实时增量同步，对于GB至TB级别的初始历史数据，我们采用<strong>金仓数据迁移工具（KDTS）</strong>进行离线或在线全量抽取。KDTS支持从SQL Server直接抽取数据至KES，或者通过中间库进行中转。
*   <strong>选择理由</strong>：KDTS针对大批量数据的搬迁进行了底层优化，支持断点续传和错误重试，适合处理庞大的历史数据。若强行使用KFS进行全量同步，不仅效率低下，且占用过多的网络带宽和源端日志空间。
*   <strong>实施要点</strong>：在KDTS执行全量迁移时，需记录最终的<strong>事务日志偏移量（Offset）</strong>或<strong>事件ID（EventID）</strong>。这个偏移量是后续KFS启动增量同步的“起跑线”，必须确保其精确性。

<strong>第二阶段：基于日志的增量实时同步</strong>
当KDTS完成全量数据加载后，立即启动KFS进行增量同步。KFS通过解析SQL Server的事务日志（Transaction Log），捕获自“起跑线”之后的所有数据变更（INSERT/UPDATE/DELETE）。
*   <strong>架构优势</strong>：KFS采用<strong>无侵入式的日志解析技术</strong>，直接从SQL Server的日志流中读取变更数据。这意味着<strong>对线上业务无影响</strong>，不需要在源端安装代理，也不会产生额外的锁或性能开销。
*   <strong>同步拓扑</strong>：本场景采用<strong>一对一（Point-to-Point）</strong>拓扑结构，即从单个SQL Server源端同步至单个KES目标端。这种结构最简单、延迟最低，适合核心单体或微服务拆分后的单库迁移。

⚠️ <strong>注意</strong>：在增量同步启动前，必须确保KDTS全量迁移已完全结束，且KFS配置的起始偏移量与KDTS结束时的状态严格一致。若偏移量不匹配，KFS可能会重复同步数据或丢失数据。建议在KFS配置中开启<strong>数据一致性校验</strong>功能，在同步初期进行比对，确保源端与目标端的数据一致性。

## 关键组件设计与配置策略

### 1. KFS同步引擎配置
KFS作为独立于数据库运行的数据同步软件，其配置需紧密贴合SQL Server的特性。
*   <strong>源端连接</strong>：配置SQL Server的JDBC连接串，并指定正确的字符集（如UTF-8或GBK，需与SQL Server实际一致）。
*   <strong>增量解析策略</strong>：启用基于日志的解析模式。由于SQL Server的日志结构复杂，KFS内部需维护一个<strong>日志解析器</strong>，专门处理SQL Server特有的事务标记。
*   <strong>断点续传机制</strong>：KFS支持断点续传。若同步链路中断，重启KFS服务后，它会自动从上次记录的偏移量继续同步，无需重新扫描全量数据。这是保障长周期迁移稳定性的关键设计。

### 2. 数据转换与兼容性处理
SQL Server与KES在数据类型上存在差异，例如SQL Server的`NVARCHAR`对应KES的`VARCHAR`或`TEXT`，`DATETIME2`对应`TIMESTAMP`等。
*   <strong>DDL迁移</strong>：在数据同步前，使用KFS提供的`ddlscan`工具扫描SQL Server的表结构，生成KES兼容的DDL脚本。`ddlscan`基于数据类型匹配规则，自动处理大部分常见类型的转换。
*   <strong>自定义转换规则</strong>：对于特殊类型（如SQL Server的`UNIQUEIDENTIFIER`与KES的`UUID`），需在KFS中配置<strong>自定义映射规则</strong>。
*   <strong>选择理由</strong>：相比人工编写转换脚本，`ddlscan`工具能覆盖90%以上的标准场景，大幅降低人工错误率。对于剩余10%的特殊场景，再辅以人工干预，实现效率与准确性的平衡。

### 3. 数据校验与修复
同步完成后，数据一致性是用户最关心的问题。KFS内置了<strong>数据一致性校验模块</strong>。
*   <strong>校验策略</strong>：支持基于主键的逐行校验和基于分区的统计校验。
*   <strong>差异修复</strong>：当发现源端与目标端数据不一致时，KFS可提供差异报告，并支持<strong>自动修复</strong>或<strong>手动触发反向同步</strong>。
*   <strong>坑点预警</strong>：在校验期间，目标库KES需保持只读或低负载状态，避免校验过程中有新数据写入导致校验结果失真。建议在全量迁移结束、增量同步稳定运行至少24小时后，再执行全表校验。

## 实施路线与风险管控

### 阶段一：准备与评估（耗时：1-2周）
*   <strong>做什么</strong>：使用迁移评估工具扫描SQL Server对象，评估兼容性；配置KFS同步链路。
*   <strong>风险</strong>：SQL Server中可能存在KES不支持的存储过程或触发器。
*   <strong>验收标准</strong>：完成兼容性分析报告，确认所有业务表结构可转换。

### 阶段二：全量迁移与增量启动（耗时：视数据量而定，通常1-3天）
*   <strong>做什么</strong>：执行KDTS全量迁移；记录偏移量；启动KFS增量同步。
*   <strong>风险</strong>：全量迁移耗时过长导致源端日志膨胀。
*   <strong>验收标准</strong>：KDTS任务完成，KFS增量同步延迟低于<strong>亚秒级</strong>，且无报错。

### 阶段三：并行运行与校验（耗时：1-2周）
*   <strong>做什么</strong>：业务流量同时写入SQL Server和KES（通过应用层双写或数据库网关）；KFS持续同步增量数据；执行数据校验。
*   <strong>风险</strong>：双写逻辑复杂，可能引入应用层Bug。
*   <strong>验收标准</strong>：源端与目标端数据差异率为0，KFS同步延迟稳定。

### 阶段四：切换与割接（耗时：分钟级）
*   <strong>做什么</strong>：暂停业务写入；等待KFS追上最后几条日志；切换应用连接至KES；恢复业务。
*   <strong>风险</strong>：切换瞬间可能有少量数据未同步完成。
*   <strong>验收标准</strong>：业务恢复，数据一致性校验通过。

## 为什么选择KFS而非其他方案？

传统方案通常采用ETL工具进行T+1离线同步，或采用数据库自带的复制技术。
*   <strong>对比传统ETL</strong>：KFS提供<strong>实时同步</strong>，延迟从“天”级别降低到“秒”级别，极大缩短了迁移窗口期，降低了切换风险。
*   <strong>对比数据库自带复制</strong>：传统复制技术配置复杂，且对源库性能有一定影响。KFS作为独立同步软件，<strong>资源占用极少</strong>，且支持异构数据源，为未来可能的多源汇聚预留了架构弹性。

## FAQ

### Q：KFS同步SQL Server到KES时，对源库性能有影响吗？
A：<strong>无显著影响。</strong> KFS通过解析事务日志获取变更数据，不依赖SQL Server的触发器或代理，不产生额外的锁竞争，对线上业务的CPU和IO影响可忽略不计。

### Q：如果全量迁移和增量同步之间出现数据丢失怎么办？
A：<strong>KFS支持断点续传和偏移量校验。</strong> 在启动增量同步前，系统会校验起始偏移量。若发现数据缺失，KFS会报错并停止，防止数据错乱。此时需重新执行全量迁移并重新计算偏移量。

### Q：SQL Server中的特殊数据类型（如XML、JSON）如何迁移？
A：<strong>KFS支持多种主流数据类型转换。</strong> 对于XML和JSON，KFS通常将其转换为KES的`XML`或`JSON`类型，或统一转为`TEXT`类型。具体转换规则可在`ddlscan`工具中配置，建议在迁移前进行小样本测试。

### Q：KFS的同步延迟是多少？
A：<strong>亚秒级同步。</strong> 在正常网络环境和合理数据量下，KFS能够实现亚秒级的数据延迟，满足绝大多数实时业务场景的需求。

### Q：切换回SQL Server的方案是否支持？
A：<strong>支持反向同步。</strong> KFS支持双向同步或反向同步。若切换后需要回退，可配置KFS从KES向SQL Server同步增量数据，确保源端数据更新。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
