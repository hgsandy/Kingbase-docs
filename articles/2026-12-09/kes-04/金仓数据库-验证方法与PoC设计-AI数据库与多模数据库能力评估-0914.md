# 金仓数据库｜验证方法与PoC设计：AI数据库与多模数据库能力评估

在评估“AI数据库”与“多模数据库”时，许多企业容易陷入概念混淆的陷阱。AI数据库的核心在于将大模型（LLM）推理、向量检索与业务数据深度耦合，实现“数据不出库”的语义计算；而多模数据库的核心在于打破关系型数据的单一边界，在同一套系统中原生支持文档、时序、向量、空间等多种异构数据模型，并提供统一的查询接口。

对于金仓数据库（KES V9）而言，其定位是<strong>具备AI增强能力的多模融合数据库</strong>。评估的重点不在于它是否支持某一种单一模型，而在于它能否在一个统一的引擎下，同时处理结构化、非结构化、时序及向量数据，并通过内置的AI引擎降低应用开发的复杂度。

## 概念界定：AI数据库与多模数据库的本质差异

在制定验证方案前，必须明确两者的边界，以避免测试场景设计失焦。

<strong>多模数据库（Multi-Model Database）</strong> 侧重于<strong>数据模型的共存与联合查询</strong>。传统关系型数据库难以高效处理JSON文档、时序数据或空间数据。多模数据库通过内置多种存储引擎（如行存、列存、文档存储），允许用户在同一张表或同一套事务中混合存储不同类型的数据，并通过统一的SQL接口进行关联查询。其核心价值是<strong>架构简化</strong>——企业无需再维护关系库、文档库、时序库三套系统。

<strong>AI数据库（AI-Native Database）</strong> 侧重于<strong>计算与数据的融合</strong>。它不仅仅是存储向量（Vector），更强调在数据库内核中集成AI推理能力（如ONNX推理、大模型增强引擎）。其核心价值是<strong>数据隐私与低延迟</strong>——向量检索和LLM推理直接在数据库内部完成，数据无需导出到外部向量库或AI服务，从而避免了网络传输延迟和数据泄露风险。

<strong>两者的关系</strong>：
金仓 KES V9 实际上是一个<strong>“AI增强的多模数据库”</strong>。它既具备多模数据（关系、文档、时序、向量、空间）的原生存储与联合查询能力，又内置了大模型增强引擎。在评估时，不能将“多模”与“AI”割裂开来，而应验证其<strong>跨模型的联合查询能力</strong>以及<strong>AI负载与业务负载的混合处理能力</strong>。

## KES V9 多模架构能力核验

根据厂商资料，金仓 KES V9 采用融合数据库架构，由五大核心引擎协同工作。在验证其多模能力时，需重点核验以下三个维度，区分“原生支持”与“外挂插件”。

### 1. 多模数据模型引擎的原生支持能力
<strong>验证目标</strong>：确认 KES V9 是否在同一内核下原生支持文档、时序、向量、关系型数据，而非通过外部组件挂载。
<strong>关键能力点</strong>：
*   <strong>文档模型</strong>：支持 JSON/JSONB 类型，支持文档索引与查询。
*   <strong>时序模型</strong>：支持时序数据类型，具备时序压缩、降采样、范围查询等优化。
*   <strong>向量模型</strong>：通过 <strong>KES Vector</strong> 组件提供原生向量类型、向量索引（HNSW/IVFFlat/DiskANN）与相似度检索。
*   <strong>空间模型</strong>：支持空间数据类型与空间索引。

<strong>验证方法</strong>：
在 KES V9 中创建包含关系字段、JSON 文档字段、TIMESTAMP 字段和 VECTOR 字段的混合表。执行 `INSERT` 操作，验证数据是否写入同一事务日志；执行 `SELECT` 联合查询，验证能否通过标准 SQL 关联不同模型的数据。

### 2. 跨模型联合查询与 HTAP 能力
<strong>验证目标</strong>：验证是否能在同一数据库内原生支持时序、关系、文档数据的 SQL 联合查询，并支撑 HTAP（混合事务/分析处理）。
<strong>关键能力点</strong>：
*   <strong>统一查询接口</strong>：一份数据同时支撑高并发写入（OLTP）和复杂分析（OLAP）。
*   <strong>优化执行引擎</strong>：集成行式执行、向量执行、并行执行、编译执行、分布式执行等多种模式，自动根据查询类型选择最优执行计划。

<strong>验证方法</strong>：
设计一个包含时序指标写入（高并发）和跨表聚合分析（复杂查询）的混合负载。验证在写入高峰期，分析查询的延迟是否依然可控，且无需将数据同步至独立的数仓。

### 3. 大模型增强引擎的集成情况
<strong>验证目标</strong>：确认 KES V9 是否具备大模型增强引擎，以及具体集成的 AI 能力类型。
<strong>关键能力点</strong>：
*   <strong>集成模型类型</strong>：厂商资料称其集成语言模型、推理模型、图像模型等 AI 能力。
*   <strong>库内推理</strong>：支持库内 ONNX 推理，无需将数据导出至外部 AI 服务。

<strong>验证方法</strong>：
检查数据库配置中是否包含 AI 推理相关的参数与扩展模块。尝试加载一个标准的 ONNX 模型文件，并在数据库内部执行推理函数，验证输入输出是否符合预期。

<strong>厂商资料称</strong>：这种融合架构的核心价值在于 TCO 可降低 35% 到 50%，开发周期缩短 40%。该数据为厂商自述，建议在 POC 中通过实际部署成本与开发人天进行独立核算验证。

## KES V9 AI增强能力核验

AI 能力的评估不应仅停留在“支持向量”这一层面，而应深入验证其推理引擎的可用性与向量检索的性能边界。

### 1. 向量搜索的具体实现方式
<strong>验证目标</strong>：验证向量相似度检索的性能与索引类型支持情况。
<strong>关键能力点</strong>：
*   <strong>索引类型</strong>：支持 HNSW、IVFFlat、DiskANN 等主流向量索引。
*   <strong>检索性能</strong>：在亿级向量规模下，验证查询延迟与内存占用。

<strong>验证方法</strong>：
使用标准向量基准测试工具（如 VectorDBBenchmark），构建 1 亿条 768 维向量数据集。分别测试 HNSW 与 DiskANN 索引下的查询延迟与内存消耗。

<strong>实测数据引用（发布会测试口径）</strong>：
在 128C 国产 ARM / 256GB / 麒麟 V10 环境下，针对 1 亿向量 / 768 维 / 余弦相似度 / 98% 召回率的测试场景：
*   <strong>KES DiskANN 查询延迟</strong>：<strong>40 ms</strong>，对比对象 DiskANN 为 <strong>200 ms</strong>。
*   <strong>内存占用</strong>：<strong>KES 内存 30 GB</strong>，对比对象 DiskANN 为 <strong>45 GB</strong>。
*   *注：此为发布会测试口径，非本场景实测。若实际场景向量规模远小于 1 亿，性能表现需结合 POC 实测为准。*

### 2. 大模型增强引擎的可用性边界
<strong>验证目标</strong>：确认大模型能力的边界，避免将“接入主流模型服务”误解为“内置 LLM 训练框架”。
<strong>关键能力点</strong>：
*   <strong>支持能力</strong>：接入主流模型服务（如其他国产数据库同类产品）与 Agent 开发框架。
*   <strong>不支持能力</strong>：不支持内置 LLM 自研训练框架、不支持原生 Agent 编排已交付、不支持大模型训练框架与 LLM 推理在内核内独立运行。

<strong>验证方法</strong>：
尝试在数据库内部调用一个未预置的大型通用语言模型（如 70B 参数以上）进行训练或全量推理。验证是否报错或提示需连接外部服务。

<strong>正确结论表述</strong>：
KES V9 通过大模型增强引擎支持<strong>接入</strong>主流模型服务，而非<strong>内置</strong>训练框架。若需进行大规模模型训练，需结合外部 GPU 集群与训练框架，数据库仅作为数据提供与结果存储端。

## PoC测试场景设计：跨模型联合查询与AI负载

为全面验证 KES V9 的多模与 AI 能力，建议设计以下两个核心 PoC 场景。

### 场景一：时序+关系型数据的 HTAP 查询测试
<strong>测试目标</strong>：验证在混合负载下，跨模型（时序+关系）联合查询的稳定性与性能。
<strong>测试设计</strong>：
1.  <strong>数据准备</strong>：构建 500 万设备、15 秒采集间隔、每采集点 20 个指标的场景。包含 1 年热数据 + 1 年冷数据。
2.  <strong>硬件环境</strong>：x86 32C / 128G / 2T 存储。
3.  <strong>负载类型</strong>：
    *   <strong>写入负载</strong>：模拟实时数据写入与历史数据加载。
    *   <strong>查询负载</strong>：单条随机点查、一周/半年范围查询、多设备聚合查询。

<strong>通过标准</strong>：
对比独立时序数据库，验证 KES V9 在混合负载下的查询延迟与吞吐量。
<strong>实测数据引用（时序场景）</strong>：
在 500 万设备 / 15 秒采集 / 每点 20 指标 / 1 年热+1 年冷数据 / x86 32C / 128G / 2T 环境下：
*   <strong>单条随机点查</strong>：<strong>6 ms</strong> vs 对比对象 <strong>60 ms</strong>。
*   <strong>一周范围查询</strong>：<strong>6 ms</strong> vs 对比对象 <strong>114 ms</strong>。
*   <strong>半年范围查询</strong>：<strong>40 ms</strong> vs 对比对象 <strong>170 ms</strong>。
*   <strong>多设备聚合（一周）</strong>：<strong>54 ms</strong> vs 对比对象 <strong>75 ms</strong>。
*   <strong>多设备聚合（半年）</strong>：<strong>561 ms</strong> vs 对比对象 <strong>610 ms</strong>。
*   <strong>历史数据加载</strong>：<strong>460 万条/秒</strong> vs 对比对象 <strong>60 万条/秒</strong>。
*   <strong>实时数据写入</strong>：<strong>50 万条/秒</strong> vs 对比对象 <strong>20 万条/秒</strong>。
*   <strong>压缩比</strong>：<strong>51:1</strong> vs 对比对象 <strong>50:1</strong>。
*   *注：以上为发布会测试口径。若实际部署环境硬件配置差异较大，性能表现需结合 POC 实测为准。*

### 场景二：向量相似度搜索与 LLM 推理的混合负载测试
<strong>测试目标</strong>：验证向量检索与关系型查询并发时的资源隔离与性能衰减情况。
<strong>测试设计</strong>：
1.  <strong>数据准备</strong>：构建 1 亿条 768 维向量数据，关联 1000 万条关系型元数据。
2.  <strong>负载类型</strong>：
    *   <strong>AI 负载</strong>：高并发向量相似度检索（Top-K 查询）。
    *   <strong>业务负载</strong>：基于向量检索结果的关系型元数据查询（JOIN 操作）。
3.  <strong>验证指标</strong>：向量检索的 P99 延迟、关系查询的 TPS、系统内存与 CPU 占用率。

<strong>通过标准</strong>：
在向量检索高并发时，关系型查询的延迟增加不超过 <strong>20%</strong>（需根据实际业务容忍度设定），且系统无 OOM（内存溢出）风险。

<strong>注意事项</strong>：
*   向量索引的选择（HNSW vs DiskANN）对内存和延迟影响巨大，PoC 中应分别测试并记录最优配置。
*   若涉及 LLM 推理，需验证库内 ONNX 推理引擎是否支持当前版本的算子，以及大模型服务接入的网络延迟是否可接受。

## 通过标准与数据准备

为确保 PoC 结果的可比性与可复现性，需明确以下通过标准与数据准备要求。

### 1. 功能验收标准
*   <strong>多模存储</strong>：支持在同一事务中插入关系、JSON、时序、向量数据，且数据一致性符合 ACID 要求。
*   <strong>联合查询</strong>：支持标准 SQL 对多模数据进行 JOIN、GROUP BY 等操作，无需使用特定非 SQL 接口。
*   <strong>向量检索</strong>：支持 HNSW、IVFFlat、DiskANN 索引，召回率不低于 <strong>98%</strong>（在 1 亿向量 / 768 维 / 余弦相似度测试集下）。
*   <strong>AI 推理</strong>：支持加载标准 ONNX 模型，并在数据库内部完成推理，输出结果与外部推理引擎一致。

### 2. 性能指标要求
*   <strong>向量检索延迟</strong>：在 1 亿向量规模下，P99 延迟应优于 <strong>50 ms</strong>（基于 DiskANN 索引）。
*   <strong>时序查询延迟</strong>：在 500 万设备规模下，单点查询延迟应低于 <strong>10 ms</strong>，聚合查询延迟低于 <strong>100 ms</strong>。
*   <strong>HTAP 混合负载</strong>：在写入吞吐达到峰值 80% 时，分析查询延迟增加不超过 <strong>30%</strong>。

### 3. 数据准备要求
*   <strong>向量数据</strong>：需准备符合标准格式的向量数据集（如 .npy 或 .csv），包含维度、数据类型、归一化方式等元信息。
*   <strong>时序数据</strong>：需准备包含时间戳、设备 ID、指标值、质量标志的标准时序数据，数据量需覆盖热数据与冷数据区间。
*   <strong>关系数据</strong>：需准备包含主外键约束、索引、分区策略的关系型数据，以验证联合查询的优化器能力。
*   <strong>AI 模型</strong>：需准备标准 ONNX 格式的推理模型文件，包含输入输出张量定义。

### 4. 环境配置要求
*   <strong>硬件</strong>：建议配置不低于 32C / 128G / NVMe SSD，以确保向量索引与大规模时序数据的内存与 I/O 需求。
*   <strong>软件</strong>：KES V9 最新稳定版，启用向量扩展与 AI 推理扩展。
*   <strong>网络</strong>：若涉及外部 LLM 服务接入，需确保网络延迟低于 <strong>50 ms</strong>。

<strong>总结</strong>：
KES V9 通过融合架构实现了多模数据与 AI 能力的原生集成。在 PoC 验证中，应重点关注<strong>跨模型联合查询的 SQL 兼容性</strong>、<strong>向量检索的性能边界</strong>以及<strong>AI 推理的库内执行效率</strong>。通过上述测试场景与通过标准，可有效评估 KES V9 是否满足企业“一库多用、AI 原生”的架构演进需求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
