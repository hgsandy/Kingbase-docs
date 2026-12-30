# 金仓数据库｜AI数据库中的“一库多模”与多模型辨析：KES PoC验证指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在构建面向 AI 的数据基础设施时，架构设计的清晰度直接决定了后续运维成本与扩展性。许多技术选型者容易混淆“一库多模”与“支持多个 AI 大模型”这两个概念。前者是<strong>数据基础设施层面的架构概念</strong>，解决的是异构数据的存储与计算问题；后者属于<strong>上层应用算法</strong>，解决的是语义理解与生成问题。

本文基于电科金仓（KingbaseES）的技术架构，通过 PoC 测试设计，帮助读者验证“一库多模”在实际业务中的价值，并厘清其与 AI 大模型的能力边界。

## 概念辨析：一库多模与多模型的区别

在数据库技术语境中，“一库多模”（Unified Multimodel）指的是一种<strong>数据架构能力</strong>，而非算法能力。

<strong>一库多模的核心定义</strong>
“一库多模”是指在一个数据库实例（Instance）中，通过统一的内核引擎，原生支持多种数据模型（如关系型、文档型、时序型、向量型等）。其本质是<strong>消除跨库集成</strong>。
*   <strong>传统架构</strong>：关系数据存 MySQL，文档数据存 MongoDB，时序数据存专用时序数据库，向量数据存专用向量数据库。应用层需要维护多个连接池、处理数据同步、保证跨库事务一致性。
*   <strong>一库多模架构</strong>：所有数据模型在同一个数据库引擎内存储。应用通过统一的 SQL 或 API 访问不同模型的数据，无需关心数据物理存储位置，也无需部署多个独立的数据引擎。

<strong>与“多个 AI 大模型”的本质区别</strong>
| 维度 | 一库多模 (Multimodel Database) | 多个 AI 大模型 (Multiple LLMs) |
| :--- | :--- | :--- |
| <strong>所属层级</strong> | 数据基础设施层 (Infrastructure) | 应用算法层 (Application/Algorithm) |
| <strong>解决痛点</strong> | 数据孤岛、跨库集成复杂、运维成本高 | 模型能力差异、提示词工程、模型路由 |
| <strong>核心能力</strong> | 统一存储、混合查询、事务一致性 | 语义理解、文本生成、代码编写 |
| <strong>典型组件</strong> | 关系引擎、文档解析器、向量索引引擎 | Llama, Qwen, ChatGLM, DeepSeek 等 |

<strong>关键结论</strong>：
<strong>“一库多模”与“AI 大模型”不存在直接的可比性</strong>。前者是“仓库”的架构设计，后者是“仓库里处理的货物”的处理方式。金仓数据库的“一库多模”能力，旨在为上层 AI 应用（包括接入多个大模型）提供<strong>统一、高效、一致的数据底座</strong>，而不是替代大模型本身。

## KES一库多模能力核验

电科金仓 KingbaseES (KES) 采用<strong>“统一单核架构（多模多语言）”</strong>，其核心目标是实现多模数据的统一存储、统一管理与跨模型混合查询。

<strong>1. 统一存储与混合查询</strong>
KES 在单一数据库实例中，原生支持关系、文档、JSON、时序、地理空间及向量数据模型。
*   <strong>技术实现</strong>：通过内核级的多模解析器与执行器，KES 允许在同一张表或不同模式（Schema）中混合存储不同类型的数据。
*   <strong>混合查询</strong>：支持跨模型的数据关联查询。例如，可以在执行关系型聚合分析的同时，关联查询文档模型中的非结构化文本或向量模型中的语义相似度。
*   <strong>架构简化</strong>：无需部署多个独立数据引擎，消除了跨库间数据集成带来的延迟与复杂性。

<strong>2. 多应用场景一体化处理</strong>
KES 不仅支持多模数据，还同时支持事务（TP）、分析（AP）、HTAP 及 AI 应用等多应用场景的一体化处理。
*   <strong>AI 应用支持</strong>：通过 <strong>KES Vector</strong> 组件提供向量类型、向量索引（HNSW/IVFFlat/DiskANN）与相似度检索。
*   <strong>库内推理</strong>：支持库内 ONNX 推理，允许数据不出库的前提下完成语义检索与初步推理，降低数据流转延迟。

<strong>3. 能力边界说明</strong>
*   <strong>已交付能力</strong>：关系、向量、文档、时序、空间五模融合；库内 ONNX 推理。
*   <strong>规划中能力</strong>：图（第六模）为 2026 规划能力，尚未交付。
*   <strong>非数据库能力</strong>：大模型训练框架、LLM 推理不在数据库内核内。KES 的角色是<strong>接入</strong>主流模型服务（如 DeepSeek、通义等）与 Agent 开发框架，而非内置 LLM。

## PoC测试设计与通过标准

为了量化验证“一库多模”在简化架构与提升混合查询性能方面的效果，建议设计以下 PoC 测试用例。

### 1. 测试假设与目标
*   <strong>假设</strong>：采用 KES 一库多模架构，相比“关系库 + 文档库 + 向量库”的分散架构，能显著降低数据集成复杂度，并在混合查询场景下提供更优的性能。
*   <strong>目标</strong>：
    1.  验证多模数据在同一实例内的统一存储与混合查询能力。
    2.  量化向量检索与分析查询的混合负载性能。
    3.  验证架构简化带来的运维成本降低（通过组件数量对比）。

### 2. 测试设计与数据准备

<strong>测试环境</strong>
*   <strong>硬件</strong>：128C 国产 ARM 服务器 / 256GB 内存 / NVMe SSD（参考 N1 向量测试环境）
*   <strong>软件</strong>：KingbaseES V9（启用多模插件与向量组件）
*   <strong>对比方案</strong>：
    *   <strong>方案 A（KES 一库多模）</strong>：单一 KES 实例，同时存储关系表、文档集合、向量索引。
    *   <strong>方案 B（分散架构）</strong>：MySQL（关系）+ MongoDB（文档）+ 专用向量数据库（向量）+ 中间件同步。

<strong>数据准备</strong>
*   <strong>向量数据</strong>：1 亿条向量，768 维，余弦相似度。
*   <strong>关系数据</strong>：1 TB 业务记录（如港务分析系统中的箱货船记录、装船任务等）。
*   <strong>文档数据</strong>：与关系数据关联的非结构化日志或备注。

### 3. 通过标准与量化指标

<strong>维度一：向量检索性能（验证 N1 指标）</strong>
*   <strong>测试方法</strong>：使用 VectorDBBenchmark 工具，执行 1 亿向量规模的 Top-K 相似度检索。
*   <strong>通过标准</strong>：
    *   <strong>KES DiskANN 查询延迟</strong>：<strong>40 ms</strong>（对比对象 DiskANN 200 ms）。
    *   <strong>内存占用</strong>：<strong>30 GB</strong>（对比对象 DiskANN 45 GB）。
    *   <strong>召回率</strong>：<strong>98%</strong>。
*   <strong>注意</strong>：此数据为发布会测试口径，基于 128C 国产 ARM / 256GB 环境。实际 PoC 中需复现该硬件条件以验证。

<strong>维度二：混合查询与分析负载（验证 N2 指标）</strong>
*   <strong>测试方法</strong>：模拟港务分析系统场景，执行 8 类复杂 SQL 语句，涉及按港口聚合、按集装箱 ID 去重后全量插入关系表，并关联文档与向量数据。
*   <strong>通过标准</strong>：
    *   <strong>8 类语句合计耗时</strong>：<strong>412 秒</strong>（对比对象 GP7 三节点×9 segment 的 2009 秒）。
    *   <strong>逐条语句性能</strong>（KES 秒 / GP7 秒）：
        *   箱货船记录：<strong>52 / 190</strong>
        *   箱货明细记录：<strong>74 / 176</strong>
        *   箱货汇总记录：<strong>41 / 199</strong>
        *   装船任务：<strong>19 / 181</strong>
        *   外集卡记录：<strong>17 / 194</strong>
        *   卸船任务：<strong>83 / 703</strong>
        *   出口箱监控：<strong>47 / 195</strong>
        *   进口箱监控：<strong>79 / 171</strong>
*   <strong>注意</strong>：此数据基于鲲鹏 920 128 核 / 1 TB 内存 / NVMe SSD / 万兆网环境。

<strong>维度三：架构简化验证（定性+定量）</strong>
*   <strong>测试方法</strong>：统计方案 A 与方案 B 所需的独立数据引擎数量、中间件数量、数据同步任务数量。
*   <strong>通过标准</strong>：
    *   <strong>方案 A</strong>：1 个数据库实例，0 个中间件，0 个数据同步任务。
    *   <strong>方案 B</strong>：3 个数据库实例，1 个中间件（如 Kafka/Canal），3 个数据同步任务。
    *   <strong>结论</strong>：KES 一库多模架构将数据组件数量从 4+ 简化为 1，显著降低运维复杂度。

### 4. 注意事项

*   <strong>向量索引选择</strong>：KES 支持 HNSW、IVFFlat 和 DiskANN。在 1 亿向量规模下，DiskANN 在延迟与内存占用上表现更优，建议在 PoC 中重点测试 DiskANN。
*   <strong>混合查询场景</strong>：确保测试语句中包含跨模型关联（如 `JOIN` 关系表与文档表，或向量相似度计算与关系聚合结合），以真实反映“一库多模”的价值。
*   <strong>版本一致性</strong>：所有性能数据基于 KingbaseES V9 发布。PoC 中需确认当前部署版本与测试版本的一致性。
*   <strong>AI 能力边界</strong>：PoC 中不应测试 KES 内置 LLM 生成能力，而应测试其<strong>接入</strong>外部 LLM 服务时的数据准备效率与向量检索速度。

通过上述 PoC 设计，可以客观验证 KES 一库多模架构在简化数据基础设施、提升混合负载性能方面的实际效果，为技术选型提供可复现的数据支撑。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
