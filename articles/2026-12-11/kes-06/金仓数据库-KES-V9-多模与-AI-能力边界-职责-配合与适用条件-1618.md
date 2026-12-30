# 金仓数据库 KES V9 多模与 AI 能力边界：职责、配合与适用条件

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c8a3cbe7-9b66-4c1a-8b1b-b86f1c5bc538.webp)

现代应用早已不只是处理关系型数据，还需要支撑 JSON、时序、向量、空间等多种数据类型。[金仓数据库 KingbaseES V9](https://www.kingbase.com.cn/product/details_549_476.html) 采用融合数据库架构，将多模数据模型引擎、原生向量引擎与库内 AI 计算能力集成在单一数据库引擎中。这种架构的核心价值在于通过单 SQL 实现跨模型联合查询，并通过共享事务日志保障数据一致性。然而，不同能力模块有其明确的职责边界与适用条件。本文旨在界定 KES 在一库多模、库内 AI 计算和向量检索各自负责什么，以及它们如何配合。

## 一库多模：跨模型联合查询的边界与适用条件

<strong>一库多模的定义与支持的模型类型</strong>

金仓数据库 KES V9 的多模能力并非简单的功能堆砌，而是基于融合架构的底层支持。根据产品资料，KES V9 的多模数据模型引擎原生支持文档模型、向量模型、OLAP 分析模型和时序模型，同时内置空间数据支持。这意味着在一个数据库实例中，用户可以同时存储关系型表、JSON 文档、时序指标、向量嵌入以及地理空间数据。

<strong>跨模型联合查询的能力与适用条件</strong>

跨模型联合查询是 KES 多模能力的核心体现。其适用条件与边界如下：

*   <strong>适用条件</strong>：适用于需要同时访问多种数据类型的业务场景。例如，在金融风控场景中，系统需要关联查询客户的关系型档案（关系数据）、交易流水（时序数据）以及客户画像标签（JSON/文档数据）。
*   <strong>能力边界</strong>：KES 通过统一的 SQL 引擎执行跨模型查询。资料指出，<strong>单条 SQL 语句可以执行复杂查询，涵盖关系、向量、JSON、时序、空间等多模数据集</strong>。这避免了在应用层拼接不同数据库的复杂性。
*   <strong>验证方法</strong>：可通过编写包含 `JOIN` 操作的 SQL 语句，关联关系表、JSON 字段和向量字段，验证查询执行计划是否由统一优化器生成。

<strong>最容易遗漏的需求项</strong>

在选型时，用户常误以为多模意味着所有模型都具备同等的高级分析能力。实际上，KES 的多模侧重于<strong>存储与查询的融合</strong>。对于极大规模的 OLAP 分析，KES 提供了列存技术与并行执行引擎支持，但复杂的机器学习训练仍需依赖外部组件。

## 库内 AI 计算：向量引擎与外部 AI 平台的集成边界

<strong>库内 AI 计算的职责边界（原生向量 vs 外部集成）</strong>

KES 在 AI 计算中的角色是“数据准备”与“轻量级推理”，而非“模型训练”或“复杂推理”。

*   <strong>原生向量处理</strong>：KES 通过 <strong>KES Vector 组件</strong>提供向量类型、向量索引（HNSW/IVFFlat/DiskANN）与相似度检索。向量嵌入与交易数据共存于同一内核，无需独立的向量数据库。
*   <strong>库内 ONNX 推理</strong>：KES 内核内置推理引擎，支持 <strong>库内 ONNX 推理</strong>。这意味着可以将训练好的 ONNX 模型部署在数据库中，对入库数据进行实时评分或分类，实现“数据不出库”的隐私保护计算。
*   <strong>外部 AI 平台集成</strong>：对于大语言模型（LLM）、视觉大模型等复杂 AI 任务，KES 负责提供<strong>数据新鲜度保障</strong>与<strong>外部集成接口</strong>。资料明确支持无缝集成多种外部 AI 平台，包括大语言模型、视觉大模型、大文本模型等。

<strong>数据新鲜度保障</strong>

AI 模型的效果高度依赖数据的新鲜度。KES 的设计哲学是：<strong>向量存储与运营数据库共享同一事务日志</strong>。这确保了 AI 模型查询到的向量数据与业务交易数据具有强一致性，消除了 ETL 延迟和双写问题。

<strong>验证方法</strong>

*   <strong>向量检索验证</strong>：插入向量数据后，使用 `KNN` 或相似度函数（如余弦相似度）进行检索，验证索引类型（HNSW/IVFFlat）对查询延迟的影响。
*   <strong>ONNX 推理验证</strong>：部署一个标准的 ONNX 模型文件，编写 SQL 调用推理函数，对比库内推理与外部 API 调用的延迟差异。

## 向量检索：存储、索引与检索机制的边界

<strong>向量检索的实现机制与数据新鲜度保障</strong>

KES 的向量检索不是外挂的，而是关系内核的延伸。

*   <strong>存储机制</strong>：向量数据作为独立的数据类型存储在表中，与关系数据共享存储引擎。
*   <strong>索引机制</strong>：支持 <strong>HNSW</strong>（Hierarchical Navigable Small World）、<strong>IVFFlat</strong> 和 <strong>DiskANN</strong> 三种主流索引算法。
    *   <strong>HNSW</strong>：适用于高并发、低延迟的近似最近邻搜索。
    *   <strong>IVFFlat</strong>：适用于数据量较大、对内存要求相对宽松的场景。
    *   <strong>DiskANN</strong>：适用于超大规模向量数据，利用磁盘空间换取内存效率。
*   <strong>检索边界</strong>：向量检索主要服务于语义搜索、推荐系统、RAG（检索增强生成）等场景。对于需要精确匹配的场景，仍应使用关系型索引。

<strong>与关系数据的共存方式</strong>

向量数据与关系数据在 KES 中是<strong>第一公民</strong>。用户可以像查询普通字段一样查询向量字段，并在 WHERE 子句中混合使用关系条件（如 `age > 30`）和向量条件（如 `vector_sim(vec_col, target_vec) > 0.8`）。

<strong>验证方法</strong>

*   <strong>索引选择验证</strong>：在不同数据规模（如 10 万、100 万、1000 万向量）下，分别创建 HNSW 和 IVFFlat 索引，对比查询延迟与内存占用。
*   <strong>混合查询验证</strong>：执行包含关系过滤和向量排序的混合查询，验证优化器是否有效利用索引减少扫描行数。

## 三者配合：数据流转与架构协同的边界

<strong>三者配合的架构逻辑（单 SQL、单事务日志）</strong>

KES 的一库多模、库内 AI 和向量检索并非独立运作，而是通过统一的架构协同工作。

1.  <strong>数据写入</strong>：业务数据（关系、JSON、时序）和 AI 数据（向量）通过同一事务日志写入，保证强一致性。
2.  <strong>数据查询</strong>：应用通过单条 SQL 发起查询，优化器统一解析关系谓词、向量相似度谓词和时序聚合谓词。
3.  <strong>AI 计算</strong>：如果需要实时 AI 评分，引擎在返回结果前调用库内 ONNX 模型；如果需要 RAG，引擎先检索向量，再将结果传递给外部 LLM。

<strong>适用场景</strong>

*   <strong>RAG 应用</strong>：KES 负责向量存储与检索，外部 LLM 负责生成。KES 保证检索到的知识片段是最新的。
*   <strong>实时风控</strong>：KES 存储用户行为时序数据、关系档案和向量画像。单 SQL 关联查询，库内 ONNX 模型实时计算风险分。
*   <strong>智能推荐</strong>：KES 存储物品向量与用户向量，通过向量检索快速召回候选集，再结合关系属性（如价格、地区）进行精排。

<strong>判断依据</strong>

*   <strong>数据一致性</strong>：如果业务强依赖数据实时性，KES 的共享事务日志架构是优势。
*   <strong>架构简化</strong>：如果企业希望减少数据库实例数量，降低运维复杂度，KES 的一库多模是合适选择。
*   <strong>隐私合规</strong>：如果数据涉及敏感信息，不允许出域，KES 的库内 ONNX 推理是必要能力。

<strong>验收评估维度表</strong>

| 维度 | 为什么重要 | 怎么验证 | 我方在该维度的具体取值 |
| :--- | :--- | :--- | :--- |
| <strong>多模联合查询</strong> | 避免应用层数据拼接，降低开发复杂度与延迟 | 编写跨关系、JSON、向量表的 JOIN 查询，检查执行计划 | <strong>KES V9</strong> 支持单 SQL 跨关系、向量、JSON、时序、空间数据联合查询，优化器统一生成计划 |
| <strong>向量检索性能</strong> | 影响 RAG 和推荐系统的响应时间 | 在不同数据规模下测试 HNSW/IVFFlat 索引的查询延迟与召回率 | 支持 <strong>HNSW/IVFFlat/DiskANN</strong> 索引；HNSW 适用于低延迟场景，DiskANN 适用于大规模数据 |
| <strong>AI 计算边界</strong> | 明确哪些计算在库内，哪些需外部，避免选型错误 | 部署 ONNX 模型进行评分测试；调用外部 LLM 接口测试集成 | <strong>库内</strong>：支持 ONNX 推理；<strong>外部</strong>：支持集成大语言模型、视觉模型等，提供数据接口 |
| <strong>数据一致性</strong> | 确保 AI 模型使用的是最新数据，避免“幻觉” | 对比事务提交后，向量检索结果与关系数据更新的一致性 | 向量存储与关系数据<strong>共享同一事务日志</strong>，无 ETL 延迟，保证强一致性 |

<strong>关键结论</strong>

金仓 KES V9 通过融合架构，将多模存储、向量检索和库内 AI 计算整合在单一引擎中。<strong>单 SQL 跨模型查询</strong>和<strong>共享事务日志</strong>是其核心优势，适用于对数据一致性和架构简化有高要求的场景。对于复杂的模型训练和超大规模的非结构化数据分析，仍需结合外部专业工具。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
