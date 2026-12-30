# 金仓数据库｜库内AI计算能力验证假设与PoC设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ff780ae0-e4a2-41ce-9bb1-db2d4ae95e0a.webp)

在数字化转型的深水区，企业级数据库正从“数据仓库”向“数据智能中枢”演进。库内AI计算（In-Database AI）并非简单的API调用，而是指在数据库进程内部直接执行模型推理与向量生成，消除网络IO与外部依赖。对于电科金仓（KingbaseES）而言，验证其AI Ready能力不仅是技术选型的关键，更是评估其能否承载核心业务智能化转型的底线。

本文聚焦于<strong>验证方法与PoC设计</strong>，通过明确的假设、测试设计与验收标准，帮助读者在候选名单中精准筛选出具备真正库内AI能力的数据库产品。

## 库内AI计算能力验证假设

库内AI计算的核心定义在于<strong>“进程内直接执行”</strong>。传统架构中，AI推理通常依赖外部微服务（如Python Flask/FastAPI服务）通过REST API与数据库交互，这引入了显著的网络延迟与数据序列化开销。

<strong>验证假设：</strong>
KES V9 具备内置的 AI Ready 平台能力，支持在数据库进程中直接运行和推理开源模型，实现本地向量生成（Embedding）。这意味着向量计算不再需要启动独立的AI服务进程，而是作为数据库内核的一部分直接响应SQL查询。

<strong>为什么重要：</strong>
- <strong>数据不出库</strong>：敏感数据无需导出至外部AI服务，满足金融、政务等行业的严格合规要求。
- <strong>低延迟</strong>：消除网络往返（RTT）与序列化/反序列化开销，提升实时推理效率。
- <strong>架构简化</strong>：减少运维组件（如模型服务、向量库中间件），降低系统复杂度。

<strong>怎么验证：</strong>
1. <strong>架构观察</strong>：检查数据库进程列表（`ps -aux`），确认是否存在独立的AI推理进程（如 `python`, `java` 等）。若向量生成由数据库后端进程（如 `kingbase` 或 `postmaster` 衍生进程）直接完成，则符合库内定义。
2. <strong>功能调用</strong>：通过SQL函数调用向量生成接口，观察是否能直接返回结果，无需连接外部IP或端口。
3. <strong>性能对比</strong>：对比“库内生成”与“外部API生成”在同一数据量下的耗时差异，重点观察网络IO占比。

<strong>常见陷阱：</strong>
- <strong>伪库内</strong>：某些方案声称“库内支持”，实则底层仍调用外部gRPC服务，仅通过数据库插件封装接口。需通过进程监控确认执行主体。
- <strong>资源隔离缺失</strong>：AI计算占用大量CPU/内存，若未与核心事务隔离，可能导致数据库主进程阻塞。

## AI向量生成与Embedding本地化验证

向量检索是AI应用的核心场景。验证重点在于KES是否具备<strong>内置模型调用能力</strong>，能否在数据库内部直接生成向量。

<strong>测试设计与数据准备：</strong>
- <strong>数据集</strong>：准备 10,000 条文本数据（如产品描述、新闻摘要）。
- <strong>模型</strong>：使用标准开源Embedding模型（如 BERT-base，768维）。
- <strong>测试步骤</strong>：
  1. 在KES V9中创建向量表，插入文本数据。
  2. 调用内置向量生成函数（如 `vector_embed(text)`），生成向量并存储。
  3. 执行相似度检索查询（`SELECT ... ORDER BY vector_distance`）。
  4. 监控数据库服务器内存与CPU使用率。

<strong>通过标准：</strong>
- <strong>功能完整性</strong>：100% 文本数据成功生成向量，无报错。
- <strong>本地化验证</strong>：数据库进程内存占用显著增加，但无外部网络请求日志。
- <strong>性能基准</strong>：参考<strong>发布会测试口径</strong>，在1亿向量/768维/余弦相似度/98%召回条件下，KES DiskANN 查询延迟为 <strong>40 ms</strong>，对比对象 DiskANN 为 <strong>200 ms</strong>；KES 内存占用 <strong>30 GB</strong>，对比对象为 <strong>45 GB</strong>。*(注：此为发布会测试数据，非本场景实测，需结合版本确认)*

<strong>注意事项：</strong>
- 向量索引类型（HNSW/IVFFlat/DiskANN）需明确指定，不同索引对内存与查询延迟影响巨大。
- 确保KES已启用向量组件（KES Vector），否则可能退化为外部调用或报错。

## AI交互式运维与Text-to-SQL验证

AI不仅用于业务推理，还可用于数据库自身的运维优化。验证重点在于<strong>自然语言转SQL及AI辅助运维的准确度与效率</strong>。

<strong>测试设计与数据准备：</strong>
- <strong>场景1：Text-to-SQL</strong>
  - <strong>输入</strong>：自然语言查询（如“查询上个月销售额最高的前10个产品”）。
  - <strong>验证</strong>：生成的SQL语句是否语法正确、逻辑等价于预期查询。
- <strong>场景2：AI交互式运维</strong>
  - <strong>输入</strong>：自然语言指令（如“分析过去24小时CPU使用率峰值的原因”）。
  - <strong>验证</strong>：AI是否能自动巡检、定位根因，并提供优化建议。

<strong>通过标准：</strong>
- <strong>Text-to-SQL准确率</strong>：在标准测试集上，SQL生成准确率需达到 <strong>95%+</strong>（具体以厂商提供测试报告为准）。
- <strong>运维效率提升</strong>：参考<strong>资料#14</strong>，传统运维模式下耗时 <strong>4-5小时</strong> 的问题排查，AI交互运维模式下仅需 <strong>10分钟</strong>，效率提升 <strong>80%</strong>。问题分析准确度超过 <strong>98%</strong>。*(注：此为资料引述数据，需结合具体版本确认)*
- <strong>可解释性</strong>：AI需提供详细证据链，避免“幻觉”，确保建议可落地。

<strong>常见陷阱：</strong>
- <strong>幻觉风险</strong>：AI生成的SQL可能看似合理但逻辑错误，需通过执行计划验证。
- <strong>上下文丢失</strong>：AI可能忽略数据库特定的约束（如外键、索引），导致建议无效。

## AI计算资源隔离与性能影响评估

AI计算是CPU/内存密集型任务，必须验证其对数据库核心资源的影响，确保<strong>AI任务不干扰核心事务处理</strong>。

<strong>测试设计与数据准备：</strong>
- <strong>监控指标</strong>：
  - <strong>内存</strong>：`shared_buffers`、`work_mem`、`maintenance_work_mem`、`temp_buffers` 等参数的实际占用。
  - <strong>CPU</strong>：AI推理进程与事务进程的CPU使用率分布。
  - <strong>IO</strong>：AI向量生成过程中的磁盘读写延迟。
- <strong>测试步骤</strong>：
  1. 在数据库运行标准TPC-C负载（模拟核心事务）。
  2. 同时启动大规模向量生成任务（如10万条文本Embedding）。
  3. 监控TPC-C的TPS（每秒事务数）与P99延迟变化。
  4. 检查是否触发Swap交换分区。

<strong>通过标准：</strong>
- <strong>资源隔离</strong>：AI任务不应导致核心事务TPS下降超过 <strong>10%</strong>（具体阈值需根据业务SLA确定）。
- <strong>内存规范</strong>：数据库内存总占用不得超过服务器物理内存的 <strong>80%</strong>，剩余20%预留为操作系统文件缓存，杜绝Swap交换分区占用，避免整机性能卡顿。*(注：此为生产硬性规范)*
- <strong>作业调度</strong>：利用 `DBMS_SCHEDULER` 将AI任务调度至低峰期，验证调度器能否有效管理此类任务。

<strong>常见陷阱：</strong>
- <strong>内存溢出</strong>：未合理配置 `work_mem` 与 `shared_buffers`，导致AI任务与事务共享内存池竞争，引发OOM。
- <strong>CPU饥饿</strong>：AI任务占用100% CPU，导致事务进程调度延迟，响应时间飙升。

## PoC测试通过标准与数据准备

为确保PoC（概念验证）的可操作性，需设定具体的量化验收指标。

<strong>量化验收指标：</strong>
1. <strong>响应时间</strong>：
   - 向量生成：单条文本Embedding生成时间 < <strong>50 ms</strong>（1000维以下模型）。
   - 相似度检索：1亿向量规模下，P99延迟 < <strong>100 ms</strong>。
2. <strong>准确率</strong>：
   - Text-to-SQL：标准测试集准确率 > <strong>95%</strong>。
   - 运维根因分析：准确度 > <strong>98%</strong>。
3. <strong>资源占用</strong>：
   - 内存：AI任务期间，数据库进程内存增长不超过 <strong>20%</strong>。
   - CPU：AI任务期间，核心事务TPS下降不超过 <strong>10%</strong>。

<strong>数据准备清单：</strong>
- <strong>文本数据</strong>：10,000 - 100,000 条真实业务文本（脱敏）。
- <strong>向量模型</strong>：标准开源模型（如 BERT-base, 768维）。
- <strong>负载脚本</strong>：TPC-C 负载生成器（如 sysbench 或厂商自带工具）。
- <strong>监控工具</strong>：`top`, `vmstat`, `pg_stat_activity` (或KES等效视图), `KWR` (Kingbase Workload Report)。

<strong>注意事项：</strong>
- <strong>环境一致性</strong>：PoC环境需与生产环境硬件配置、OS版本保持一致。
- <strong>版本确认</strong>：确保使用KES V9的最新稳定版，因为AI能力可能随版本迭代。
- <strong>数据脱敏</strong>：所有测试数据需经过脱敏处理，符合数据安全规范。

<strong>结论：</strong>
通过上述PoC设计，可全面评估KES V9在库内AI计算、向量生成、交互式运维及资源隔离方面的能力。建议在实际选型中，结合具体业务场景（如实时推荐、智能客服、自动化运维）进行针对性测试，并参考<strong>发布会测试口径</strong>中的性能数据作为基准。对于超出清单范围的场景，应标注“（该场景实测数据待补）”，避免无依据推断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
