# 金仓数据库｜验证方法与PoC设计：KES“一库多模”能力核验

在评估数据库是否具备真正的“一库多模”能力时，核心在于验证数据模型是否真正融合于单一引擎，而非通过外部中间件拼接。对于金仓数据库（KingbaseES / KES），评估的重点应聚焦于其底层存储架构、事务一致性保障以及AI向量检索的内核集成深度。以下提供一套可复用的验证方法与PoC设计框架，帮助技术团队缩小候选名单，确认目标系统是否满足混合负载需求。

## 概念辨析：一库多模与多模型集成的本质差异

“一库多模”在KES语境下，是指在同一数据库引擎（KingbaseES）中，原生支持关系、文档、时序、向量、GIS、文本等多种数据模型的统一存储与混合访问。其本质是<strong>单一引擎支持多种数据模型</strong>，通过“一套SQL + 一个事务日志 + 一个操作模型”实现数据底座的融合。

这与“多个AI大模型”或“多模型集成”有根本区别：
*   <strong>架构层级不同</strong>：“一库多模”是数据库底层的数据模型与存储架构概念，关注数据如何存储、索引和访问；“多个AI大模型”是应用层或算法层的智能组件，关注推理与生成。
*   <strong>评估对象不同</strong>：评估应聚焦于数据库如何为AI大模型提供多模数据底座（如向量检索、文档存储），而非评估大模型本身的准确率或性能。
*   <strong>价值主张不同</strong>：KES的“一库多模”旨在消除跨库数据集成，实现“一个团队”统一运维，降低TCO（总拥有成本）。

因此，在验证时，必须排除那些通过外部ETL工具或中间件将不同数据库产品“拼凑”在一起的方案，重点考察内核是否真正统一。

## 核验维度一：多模数据统一存储与混合访问能力

验证KES是否真能在同一实例中同时处理关系、文档、时序、向量、GIS等数据，而非通过外部ETL或中间件拼接。

<strong>验证假设</strong>：
1.  KES是否支持JSON、Time-series、Vector、Spatial等模型在同一实例中存储？
2.  是否支持跨模态数据的混合查询（如关系表与向量数据的Join）？

<strong>测试设计与数据准备</strong>：
*   <strong>环境</strong>：KES V9 集群环境，配置不低于 128C / 256GB 内存。
*   <strong>数据准备</strong>：
    *   创建关系表（Relational Table），插入百万级业务记录。
    *   创建向量表（Vector Table），使用KES Vector组件，生成1亿条768维向量数据（使用HNSW/IVFFlat索引）。
    *   创建时序表（Time-series Table），模拟500万设备、15秒采集间隔、每点20个指标的数据流。
*   <strong>测试用例</strong>：
    1.  <strong>混合查询测试</strong>：执行SQL，关联关系表与向量表，进行相似度检索过滤。
    2.  <strong>写入压力测试</strong>：同时向关系表、时序表写入数据，观察单实例吞吐量。
    3.  <strong>存储效率测试</strong>：对比多模数据在同一实例中的存储压缩比与索引构建时间。

<strong>通过标准</strong>：
*   <strong>混合查询</strong>：关系表与向量数据的Join查询延迟在可接受范围内（需结合具体业务基线）。
*   <strong>统一存储</strong>：所有模态数据均存储于同一KingbaseES实例，无外部数据源依赖。
*   <strong>性能指标</strong>：
    *   <strong>向量检索</strong>：1亿向量/768维/余弦相似度/98%召回率下，KES DiskANN查询延迟 <strong>40 ms</strong>，内存占用 <strong>30 GB</strong>。*（注：此为发布会测试口径，基于128C国产ARM/256GB/麒麟V10环境）*
    *   <strong>时序写入</strong>：实时数据写入 <strong>50 万条/秒</strong>，历史数据加载 <strong>460 万条/秒</strong>。*（注：基于500万设备/15秒采集/20指标/1年热+1年冷数据/x86 32C/128G/2T环境）*

<strong>常见陷阱</strong>：
*   混淆“支持多模”与“多模融合”：有些方案支持存储JSON，但查询时需调用外部API，这不属于内核级多模。
*   忽略索引效率：向量数据量大时，若索引构建时间过长或查询延迟高，则不具备实战价值。

## 核验维度二：统一语法兼容与事务一致性保障

验证多模数据在混合查询时是否共享同一事务日志（Transaction Log）和SQL解析器，确保ACID特性跨模态有效。

<strong>验证假设</strong>：
1.  KES是否提供统一的SQL解析器，支持跨模态数据的混合操作？
2.  多模混合操作（如同时更新关系表和向量表）是否保证事务一致性？

<strong>测试设计与数据准备</strong>：
*   <strong>数据准备</strong>：构建包含关系、文档、时序数据的混合业务场景。
*   <strong>测试用例</strong>：
    1.  <strong>混合事务测试</strong>：在一个事务中，同时执行关系表更新、向量插入、时序写入操作，然后回滚，验证所有数据是否一致回滚。
    2.  <strong>语法兼容性测试</strong>：验证KES是否兼容Oracle、MySQL、SQL Server等异构数据库的语法体系，确保应用代码无需大规模修改即可运行。
    3.  <strong>分析负载测试</strong>：执行复杂的多模态聚合查询，验证SQL解析器对多模数据的处理能力。

<strong>通过标准</strong>：
*   <strong>事务一致性</strong>：混合事务操作必须满足ACID特性，回滚时所有模态数据状态一致。
*   <strong>语法兼容</strong>：支持Oracle、MySQL、SQL Server、PostgreSQL等主流数据库语法，兼容覆盖率需达到行业基准。
    *   <strong>Oracle兼容</strong>：语法 <strong>100+</strong> 项 / 末梢增强 <strong>30+</strong> 项。
    *   <strong>MySQL兼容</strong>：语法 <strong>30+</strong> 项 / 末梢增强 <strong>10+</strong> 项。
    *   <strong>SQL Server兼容</strong>：语法 <strong>35+</strong> 项 / 末梢增强 <strong>10+</strong> 项。
    *   *（注：以上为项数统计，非性能倍数，基于兼容对象计项数）*
*   <strong>分析性能</strong>：在港务分析系统1 TB数据规模下，8类语句合计执行时间 <strong>412 秒</strong>。*（注：基于鲲鹏920 128核/1 TB内存/NVMe SSD/万兆网环境）*

<strong>常见陷阱</strong>：
*   事务边界不清：部分方案在多模混合操作时，仅保证单模态事务，跨模态事务依赖外部协调器，这增加了架构复杂度。
*   语法兼容假象：仅支持部分SQL语法，复杂存储过程或特定方言无法执行，导致迁移成本高昂。

## 核验维度三：AI向量检索与数据库内核的集成深度

验证向量数据是作为独立插件外挂，还是作为原生数据类型（Native Data Type）集成在存储引擎中，评估其查询性能与索引效率。

<strong>验证假设</strong>：
1.  KES的向量能力是否通过内核原生提供，而非外部插件？
2.  是否支持库内ONNX推理，实现数据不出库的AI处理？

<strong>测试设计与数据准备</strong>：
*   <strong>数据准备</strong>：准备大规模向量数据集（1亿条768维），并加载ONNX模型。
*   <strong>测试用例</strong>：
    1.  <strong>向量索引测试</strong>：测试HNSW、IVFFlat、DiskANN等索引的构建时间与查询延迟。
    2.  <strong>库内推理测试</strong>：在KES内部执行ONNX模型推理，验证推理延迟与资源消耗。
    3.  <strong>多模融合检索</strong>：结合关系过滤与向量相似度检索，验证混合查询性能。

<strong>通过标准</strong>：
*   <strong>原生支持</strong>：向量类型、索引（HNSW/IVFFlat/DiskANN）与相似度检索通过 <strong>KES Vector</strong> 组件提供，为内核原生能力。
*   <strong>库内推理</strong>：支持库内ONNX推理，无需将数据导出至外部AI服务。
*   <strong>性能指标</strong>：
    *   <strong>向量检索延迟</strong>：在1亿向量/768维/余弦相似度/98%召回率下，KES DiskANN查询延迟 <strong>40 ms</strong>，内存占用 <strong>30 GB</strong>。*（注：发布会测试口径）*
    *   <strong>文档兼容性</strong>：在同类产品文档模型兼容性测试中，CRUD <strong>9/9</strong>（100%）、聚合 <strong>202/210</strong>（96%）、操作符 <strong>56/56</strong>（100%）、索引 <strong>8/8</strong>（100%）。*（注：基于YCSB测试，3节点KES分片式 vs 3节点同类产品 7副本集，发布会测试口径）*

<strong>常见陷阱</strong>：
*   插件化陷阱：某些方案将向量能力作为外部插件，导致查询时需跨进程通信，增加延迟与复杂度。
*   忽略内存效率：向量索引对内存敏感，若内存占用过高，则无法支撑大规模数据。

## PoC测试设计与通过标准

基于上述核验维度，设计具体的PoC测试场景，提供量化通过标准。

<strong>测试场景</strong>：
1.  <strong>混合负载场景</strong>：模拟TP（事务处理）、AP（分析处理）、AI（向量检索）混合负载。
2.  <strong>数据准备</strong>：
    *   关系数据：1000万条业务记录。
    *   向量数据：1亿条768维向量。
    *   时序数据：500万设备，15秒采集，20指标/点。
    *   文档数据：100万条JSON文档。
3.  <strong>测试工具</strong>：YCSB（文档）、VectorDBBenchmark（向量）、TPC-C/TPC-H（关系/分析）、自定义时序负载生成器。

<strong>量化通过标准</strong>：
*   <strong>向量检索</strong>：查询延迟 <strong>≤ 40 ms</strong>（1亿向量，98%召回），内存占用 <strong>≤ 30 GB</strong>。
*   <strong>时序写入</strong>：实时写入 <strong>≥ 50 万条/秒</strong>，历史加载 <strong>≥ 460 万条/秒</strong>。
*   <strong>分析查询</strong>：1 TB数据下，复杂多模聚合查询时间 <strong>≤ 412 秒</strong>。
*   <strong>文档兼容</strong>：CRUD兼容性 <strong>100%</strong>，聚合兼容性 <strong>≥ 96%</strong>。
*   <strong>事务一致性</strong>：混合事务回滚成功率 <strong>100%</strong>。
*   <strong>TCO降低</strong>：相比多库拼接方案，TCO降低。

<strong>注意事项</strong>：
*   <strong>测试环境一致性</strong>：确保PoC测试环境与生产环境硬件配置（CPU、内存、存储）尽可能一致，否则数据仅具参考意义。
*   <strong>数据规模真实性</strong>：测试数据规模应接近生产环境，小数据量测试无法反映真实性能瓶颈。
*   <strong>版本确认</strong>：所有能力与性能数据基于 <strong>KingbaseES V9</strong>，需确认当前部署版本是否支持上述特性。
*   <strong>能力边界</strong>：图（第六模）能力仍在规划中，尚未交付，PoC中不涉及图数据模型的验证。大模型训练与LLM推理不在数据库内核内，PoC中不涉及大模型训练能力的验证。

通过上述PoC测试，可客观评估KES“一库多模”能力的真实水平，为选型决策提供可靠依据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
