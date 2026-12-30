# 金仓数据库｜AI数据库能力验证方法与PoC设计

在AI技术快速迭代的背景下，<strong>“AI数据库”</strong>的概念逐渐从营销术语演变为明确的技术标准。对于企业而言，判断一个数据库是否具备“AI原生”能力，不能仅凭厂商宣传，而需要一套可量化、可复现的验证方法。本文旨在提供一套针对金仓数据库（KingbaseES）的验证框架，帮助技术团队在PoC（概念验证）阶段快速评估候选数据库是否满足AI负载需求。

## AI数据库的核心能力定义与核验维度

要验证一个数据库是否属于“AI数据库”，首先必须明确其核心能力边界。AI数据库并非单一维度的产品，而是<strong>关系型数据管理与AI计算能力的融合体</strong>。

根据行业通用标准，AI数据库的核心能力通常包含三个维度：
1.  <strong>向量检索能力</strong>：原生支持向量数据类型，并提供高效的向量索引（如HNSW、IVFFlat、DiskANN），以支持语义相似度检索。
2.  <strong>非结构化数据支持</strong>：能够存储和处理文档、时序、空间等多模态数据，打破传统关系型数据库仅处理二维表格的限制。
3.  <strong>库内AI推理能力</strong>：支持在数据库内核中直接运行AI模型推理（如ONNX格式），避免数据在数据库与外部AI服务间频繁传输，保障数据隐私与低延迟。

针对KingbaseES的核验，需重点关注其是否具备上述能力。根据官方资料，<strong>KingbaseES已通过[KES Vector组件](https://www.kingbase.com.cn/product/details_726_371139.html)提供向量类型、向量索引（HNSW/IVFFlat/DiskANN）与相似度检索</strong>，并具备库内ONNX推理引擎。这意味着KingbaseES在技术架构上已具备AI数据库的核心特征。

在PoC阶段，建议从以下四个维度进行核验：
*   <strong>数据类型支持</strong>：是否支持`VECTOR`类型及文档类型。
*   <strong>索引机制</strong>：是否提供向量索引及多模索引。
*   <strong>AI集成</strong>：是否支持ONNX模型加载与推理。
*   <strong>性能表现</strong>：在向量检索、分析负载、时序负载下的具体延迟与吞吐量。

## 向量检索与AI原生存储能力验证

向量检索是AI数据库最核心的能力之一。验证KingbaseES的向量能力，需重点测试其索引效率、召回率及资源消耗。

### 验证假设
KingbaseES在大规模向量数据场景下，能够提供亚秒级甚至毫秒级的检索延迟，且资源消耗低于传统专用向量数据库。

### 测试设计与数据准备
*   <strong>测试工具</strong>：VectorDBBenchmark
*   <strong>数据规模</strong>：1亿条向量，768维，余弦相似度
*   <strong>硬件环境</strong>：128核国产ARM处理器，256GB内存，麒麟V10操作系统
*   <strong>对比对象</strong>：DiskANN（开源向量检索引擎）

### 通过标准
根据发布会测试口径，KingbaseES在1亿向量、768维、余弦相似度场景下的表现如下：
*   <strong>查询延迟</strong>：KingbaseES为 <strong>40 ms</strong>，对比对象DiskANN为 <strong>200 ms</strong>。
*   <strong>内存消耗</strong>：KingbaseES为 <strong>30 GB</strong>，对比对象DiskANN为 <strong>45 GB</strong>。
*   <strong>召回率</strong>：KingbaseES达到 <strong>98%</strong>。

<strong>注意</strong>：上述数据为发布会测试口径，非本场景实测。若实际场景向量规模远小于1亿，或召回率要求不同，需注明“发布会测试口径，非本场景实测”，不得直接暗示为本场景测出。

### 注意事项
*   验证时需确保测试环境与上述条件一致，否则数据不可直接引用。
*   向量索引的选择（HNSW vs IVFFlat vs DiskANN）会影响性能，PoC中应分别测试不同索引类型的表现。
*   不得将向量检索性能与其他非向量场景（如事务处理）的性能混为一谈。

## AI模型训练与推理加速能力验证

AI数据库的另一核心能力是库内推理。验证KingbaseES的AI推理能力，需测试其加载ONNX模型、执行推理的延迟及资源占用。

### 验证假设
KingbaseES能够在数据库内核中直接运行ONNX模型，无需将数据导出至外部AI服务，从而降低延迟并保障数据安全。

### 测试设计与数据准备
*   <strong>测试工具</strong>：KingbaseES内置ONNX推理引擎
*   <strong>模型类型</strong>：主流ONNX格式模型（如ResNet、BERT等）
*   <strong>数据规模</strong>：根据实际业务数据量准备
*   <strong>对比对象</strong>：传统“数据库+外部AI服务”架构

### 通过标准
*   <strong>推理延迟</strong>：需实测数据库内推理与外部推理的延迟差异。
*   <strong>资源占用</strong>：数据库CPU与内存占用在推理过程中的增长情况。
*   <strong>数据不出库</strong>：验证推理过程中数据是否始终保留在数据库内部。

<strong>注意</strong>：KingbaseES的AI推理能力通过库内ONNX推理引擎提供。不得声称其具备“自研LLM训练框架”或“原生Agent编排已交付”等能力。图（第六模）能力仍在规划中，尚未交付，不得写成已发布能力。

### 注意事项
*   推理性能受模型复杂度、数据规模、硬件配置影响，PoC中应记录详细测试条件。
*   不得将推理性能与向量检索性能混为一谈，两者是独立的验证维度。
*   若实际场景对推理延迟要求极高（如毫秒级），需结合具体模型与硬件评估，不得直接引用通用结论。

## AI应用集成与开发工具链验证

AI数据库的价值最终体现在与AI应用生态的集成能力上。验证KingbaseES的集成能力，需测试其与主流AI框架、开发工具的兼容性。

### 验证假设
KingbaseES能够无缝集成主流AI开发框架（如LangChain、AutoGen等），并提供便捷的API与驱动，降低AI应用开发门槛。

### 测试设计与数据准备
*   <strong>测试框架</strong>：LangChain、AutoGen等主流AI开发框架
*   <strong>开发语言</strong>：Python、Java等
*   <strong>集成方式</strong>：通过KingbaseES提供的Python/Java驱动及向量检索接口

### 通过标准
*   <strong>兼容性</strong>：能否在框架中直接调用KingbaseES的向量检索与推理接口。
*   <strong>开发效率</strong>：集成KingbaseES后，AI应用开发的代码量与复杂度变化。
*   <strong>文档支持</strong>：官方是否提供与AI框架集成的示例代码与文档。

### 注意事项
*   集成能力验证侧重于API的易用性与稳定性，而非性能。
*   不得声称KingbaseES“内置LLM”或“自研训练框架”，其大模型能力以接入主流模型服务为主。
*   若实际使用的AI框架版本与测试时不同，需注明“需结合版本/组件确认”。

## AI场景下的性能表现验证方法

除了向量检索与推理，AI数据库在分析负载与时序负载下的表现同样重要。验证KingbaseES的综合性能，需覆盖多种典型AI场景。

### 验证假设
KingbaseES在AI相关的分析负载与时序负载下，能够提供优于传统数据库的性能表现。

### 测试设计与数据准备
*   <strong>分析场景</strong>：港务分析系统，1 TB数据，鲲鹏920 128核/1 TB内存/NVMe SSD/万兆网。
*   <strong>时序场景</strong>：某监控系统，500万设备，15秒采集，每采集点20个指标，1年热数据+1年冷数据，x86 32C/128G/2T。

### 通过标准
根据发布会测试口径，KingbaseES在以下场景的表现如下：

<strong>分析场景（港务分析系统）</strong>：
*   <strong>8类语句合计耗时</strong>：KingbaseES为 <strong>412 秒</strong>，对比对象GP7（三节点×9 segment）为 <strong>2009 秒</strong>。
*   <strong>逐条语句耗时（KES秒 / GP7秒）</strong>：
    *   箱货船记录：52 / 190
    *   箱货明细记录：74 / 176
    *   箱货汇总记录：41 / 199
    *   装船任务：19 / 181
    *   外集卡记录：17 / 194
    *   卸船任务：83 / 703
    *   出口箱监控：47 / 195
    *   进口箱监控：79 / 171

<strong>时序场景（某监控系统）</strong>：
*   <strong>单条随机点查</strong>：KingbaseES为 <strong>6 ms</strong>，对比对象为 <strong>60 ms</strong>。
*   <strong>一周范围查询</strong>：KingbaseES为 <strong>6 ms</strong>，对比对象为 <strong>114 ms</strong>。
*   <strong>半年范围查询</strong>：KingbaseES为 <strong>40 ms</strong>，对比对象为 <strong>170 ms</strong>。
*   <strong>多设备聚合（一周）</strong>：KingbaseES为 <strong>54 ms</strong>，对比对象为 <strong>75 ms</strong>。
*   <strong>多设备聚合（半年）</strong>：KingbaseES为 <strong>561 ms</strong>，对比对象为 <strong>610 ms</strong>。
*   <strong>历史数据加载</strong>：KingbaseES为 <strong>460 万条/秒</strong>，对比对象为 <strong>60 万条/秒</strong>。
*   <strong>实时数据写入</strong>：KingbaseES为 <strong>50 万条/秒</strong>，对比对象为 <strong>20 万条/秒</strong>。
*   <strong>压缩比</strong>：KingbaseES为 <strong>51:1</strong>，对比对象为 <strong>50:1</strong>。

<strong>注意</strong>：上述数据为发布会测试口径，非本场景实测。若实际场景与测试前提明显不同，需注明“发布会测试口径，非本场景实测”。

### 注意事项
*   性能验证需严格遵循测试条件，不得将特定场景数据外推为通用指标。
*   不得将性能提升幅度（如“提升95.4%”）作为唯一结论，必须同时给出原始数值。
*   若实际场景数据规模与测试前提不同，需重新评估，不得直接引用。

通过以上四个维度的验证，技术团队可以全面评估KingbaseES是否满足AI数据库的需求。PoC阶段应重点关注向量检索、推理加速、集成能力与综合性能，确保选型决策基于可量化、可复现的数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
