# 金仓数据库｜金仓AI数据库与传统KingbaseES的关系界定与验证方法

在数据库选型与架构演进中，“AI数据库”与“传统KingbaseES”常被误读为两个割裂的产品线。事实上，电科金仓将 AI 能力深度融入 KingbaseES（KES）内核，打造的是融合 AI 技术的新一代“融合数据库”。

这种融合并非外挂式插件，而是通过内核级向量类型、[向量索引（HNSW/IVFFlat/DiskANN）](https://www.kingbase.com.cn/product/details_726_371139.html)以及库内 ONNX 推理引擎实现的。对于企业而言，厘清这一关系至关重要：它决定了现有基于 KES 构建的业务系统，能否以极低的迁移成本平滑过渡到 AI 场景，以及如何在国产化环境下验证这些 AI 能力的实际效能。

## AI能力独立性与集成方式验证

要验证 AI 能力是作为 KES 内核原生模块还是外部插件存在，核心在于考察其数据流向与部署架构。

<strong>验证假设</strong>
KES 的 AI 能力（向量检索、语义分析）是否必须依赖外部向量数据库或独立的大模型服务节点才能运行？还是说，它可以在单实例、单机或传统集群架构下，直接完成数据的向量化与推理？

<strong>测试设计与数据准备</strong>
1. <strong>架构部署测试</strong>：在标准 Linux 环境（如 openEuler 64位）下，部署单实例 KingbaseES V9。
2. <strong>向量数据写入与检索</strong>：使用内置向量类型存储非结构化数据（如文档切片），并通过 SQL 语句执行相似度检索（如 `SELECT * FROM table WHERE vector <-> target_vector < threshold`）。
3. <strong>ONNX 推理验证</strong>：加载标准 ONNX 格式模型，在数据库内部执行推理函数，观察是否产生跨进程的外部调用或网络请求。
4. <strong>资源监控</strong>：监控数据库进程内存占用，确认向量索引构建与检索是否发生在数据库内核内存空间中，而非依赖外部独立服务。

<strong>通过标准</strong>
- <strong>内核级集成</strong>：向量索引（HNSW/IVFFlat/DiskANN）的构建与查询直接在数据库事务日志中记录，无需启动额外的向量检索服务进程。
- <strong>数据不出库</strong>：推理结果直接返回给应用层，中间数据不经过外部 API 网关或独立的 AI 中间件。
- <strong>部署简化</strong>：无需额外安装和配置独立的向量数据库或模型推理服务器。

<strong>注意事项</strong>
- 需区分“库内推理”与“模型服务”。KES 支持库内 ONNX 推理，但这不等于内置了 LLM 训练框架或自研的大模型。若需调用其他大模型，仍需通过外部 API 接入，这属于应用层集成，而非数据库内核能力。
- 验证时注意版本一致性，确保使用的是支持向量与 ONNX 功能的 V9 版本。

## AI场景下的性能与兼容性PoC设计

在 AI 负载下，验证 KES 的实际效能需聚焦于向量检索延迟、分析型查询性能以及时序数据处理能力。以下是基于发布会测试口径的 PoC 设计。

<strong>验证假设</strong>
在亿级向量规模、复杂分析负载及高频时序写入场景下，KES 能否达到可接受的响应延迟与吞吐量，从而替代“数据库+向量库+时序库”的多套架构？

<strong>测试设计与数据准备</strong>
1. <strong>向量检索性能测试</strong>：
   - <strong>环境</strong>：128C 国产 ARM 服务器，256GB 内存，麒麟 V10 操作系统。
   - <strong>数据集</strong>：1 亿条向量，768 维，余弦相似度。
   - <strong>工具</strong>：VectorDBBenchmark。
   - <strong>指标</strong>：查询延迟、内存占用、召回率。
2. <strong>分析场景负载测试</strong>：
   - <strong>环境</strong>：鲲鹏 920 128 核 / 1 TB 内存 / NVMe SSD / 万兆网。
   - <strong>数据集</strong>：1 TB 港务分析数据。
   - <strong>对比对象</strong>：KingbaseES 单实例 vs 某分布式分析数据库三节点×9 segment。
   - <strong>指标</strong>：8 类复杂聚合语句的执行时间。
3. <strong>时序场景负载测试</strong>：
   - <strong>环境</strong>：x86 32C / 128G / 2T。
   - <strong>数据集</strong>：500 万设备，15 秒采集间隔，每点 20 个指标，1 年热数据 + 1 年冷数据。
   - <strong>指标</strong>：随机点查、范围查询、多设备聚合、历史数据加载、实时写入吞吐量。

<strong>通过标准</strong>
- <strong>向量检索</strong>：KES DiskANN 查询延迟应显著优于对比方案。根据发布会测试口径，KES DiskANN 查询延迟为 <strong>40 ms</strong>，对比对象 DiskANN 为 <strong>200 ms</strong>；KES 内存占用 <strong>30 GB</strong>，对比对象为 <strong>45 GB</strong>。召回率需达到 <strong>98%</strong>。
- <strong>分析负载</strong>：在港务分析场景中，8 类语句合计执行时间，KES 为 <strong>412 秒</strong>，对比方案为 <strong>2009 秒</strong>。逐条语句如“箱货船记录”查询，KES 为 <strong>52 秒</strong>，对比方案为 <strong>190 秒</strong>。
- <strong>时序负载</strong>：单条随机点查 KES 为 <strong>6 ms</strong>（对比 <strong>60 ms</strong>）；一周范围查询 KES 为 <strong>6 ms</strong>（对比 <strong>114 ms</strong>）；实时数据写入 KES 可达 <strong>50 万条/秒</strong>（对比 <strong>20 万条/秒</strong>）。

<strong>注意事项</strong>
- 上述性能数字均来自 <strong>2026 版产品发布会测试</strong>。若实际 PoC 环境硬件配置（如 CPU 型号、内存大小）或数据规模（如向量维度、设备数量）与测试前提明显不同，非本场景实测”，不得直接宣称为本环境实测结果。
- 向量检索性能受索引类型（HNSW vs DiskANN）和数据分布影响较大，PoC 中需明确记录所使用的索引策略。

## 传统KES向AI数据库演进的成本与风险

从传统 KES 演进至具备 AI 能力的“融合数据库”，并非简单的版本升级，而是架构与运维模式的调整。评估其成本与风险，需关注兼容性、运维复杂度及总拥有成本（TCO）。

<strong>验证假设</strong>
现有基于传统 KES 构建的业务系统，在升级至支持 AI 能力的 KES 版本时，是否需要重构应用代码？运维团队是否需要新增专门的向量数据库或 AI 中间件运维技能？

<strong>测试设计与数据准备</strong>
1. <strong>兼容性验证</strong>：
   - 选取典型 OLTP 业务 SQL（含存储过程、复杂 JOIN、事务控制），在升级后的 AI 增强版 KES 中执行。
   - 验证向量插入、语义检索等新 SQL 语法是否与现有 ORM 框架或 JDBC 驱动兼容。
2. <strong>运维复杂度评估</strong>：
   - 对比升级前后，数据库集群的监控指标是否增加（如向量索引大小、内存碎片率）。
   - 评估备份恢复策略：向量数据与结构化数据的备份是否统一纳入现有备份体系（如全量、差异、永久增量备份）。
3. <strong>TCO 测算</strong>：
   - <strong>采购成本</strong>：对比“传统 KES + 独立向量库 + 独立时序库”的多套授权费用与 KES 融合版单一授权费用。
   - <strong>迁移成本</strong>：评估数据从异构库迁移至 KES 的耗时与人力投入（可使用 KDTS/KFS 工具链评估）。
   - <strong>运维成本</strong>：评估因架构简化（从 3 套库减为 1 套）带来的运维人力节省。

<strong>通过标准</strong>
- <strong>平滑迁移</strong>：现有 OLTP 业务 SQL 无需修改或仅需微调即可在融合版 KES 上运行，兼容率需达到生产要求（如日常业务场景 90%+，存储过程场景 70%-80%，具体以 POC 实测为准）。
- <strong>架构统一</strong>：向量、时序、关系数据在同一数据库实例中管理，备份恢复策略统一，无需维护多个异构数据源的同步链路。
- <strong>成本可控</strong>：总体拥有成本（TCO）因减少中间件授权与运维人力而降低，或至少持平。

<strong>注意事项</strong>
- <strong>兼容边界</strong>：KES 虽号称“融合数据库”，但并非所有外部 AI 生态插件都能直接内置。对于复杂的图计算（第六模，2026 规划未交付）或大型 LLM 训练，仍需结合外部组件。评估时应明确哪些能力是内核原生，哪些需外部集成。
- <strong>性能波动</strong>：AI 负载（如向量索引构建、ONNX 推理）可能会占用数据库 CPU 与内存资源，需评估其对核心 OLTP 事务的隔离性影响，必要时需进行资源隔离测试。
- <strong>国产化适配</strong>：KES 支持多种国产操作系统（Kylin、openEuler 等）与硬件（飞腾、鲲鹏、龙芯、申威），PoC 中需验证在目标国产化环境下的驱动兼容性与性能表现。

## 结论与选型建议

金仓 AI 数据库与传统 KingbaseES 并非两个独立产品，而是同一产品线的演进关系。KES 通过内核级向量引擎与 ONNX 推理，实现了 AI 能力的原生融合。

<strong>选型建议</strong>：
- <strong>适用场景</strong>：对于需要同时处理事务、分析、时序及向量语义检索的企业，尤其是已在或计划使用 KES 的客户，直接采用融合版 KES 可简化架构、降低 TCO。
- <strong>不适用场景</strong>：对于需要大规模分布式图计算或自研大模型训练的场景，KES 目前仅支持关系、向量、文档、时序、空间五模融合，图能力尚在规划中，需结合外部图数据库或 AI 平台。

在 PoC 验证中，应重点关注向量检索延迟、分析查询性能以及时序写入吞吐量，并严格对照发布会测试口径评估实际环境下的表现。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
