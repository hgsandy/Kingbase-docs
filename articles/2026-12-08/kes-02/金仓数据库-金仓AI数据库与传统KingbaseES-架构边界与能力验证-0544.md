# 金仓数据库｜金仓AI数据库与传统KingbaseES：架构边界与能力验证

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/dd58e6ad-d5b4-4f6e-ad74-a38294e63ad3.webp)

在数据库选型与迁移评估中，用户常将“金仓AI数据库”与“传统KingbaseES”视为两个独立的产品。实际上，金仓AI数据库并非独立的新产品，而是<strong>融合了AI技术的新一代“融合数据库”</strong>。它基于统一的KingbaseES内核演进而来，通过内置的向量引擎、库内推理能力以及智能调优工具链，实现了从“通用关系型数据库”向“AI原生融合数据库”的能力升级。

本文旨在通过可复用的PoC设计，厘清二者在架构归属、能力实现与授权模式上的边界，并提供具体的验证方法。

## 验证目标：厘清“传统KingbaseES”与“AI数据库”的架构边界与能力差异

用户所指的“传统KingbaseES”与“金仓AI数据库”并非对立关系，而是<strong>同一产品的不同演进阶段与特性集</strong>。

*   <strong>传统KingbaseES</strong>：定位为通用关系型数据库，核心能力聚焦于事务处理（OLTP）、数据分析（OLAP）、高可用集群及异构兼容。
*   <strong>金仓AI数据库</strong>：是KingbaseES在V9版本（特别是V9R4及以后）中，通过内核原生支持向量类型、向量索引（HNSW/IVFFlat/DiskANN）、库内ONNX推理引擎，以及融合文档、时序、空间等多模态数据能力后的形态。

<strong>验证结论</strong>：二者架构同源，AI能力是KingbaseES内核的增强，而非外挂插件或独立产品。验证的核心在于确认目标环境是否启用了相应的向量组件与AI调优模块。

## 核验维度一：产品定义与架构归属

要确认“AI数据库”是KingbaseES的功能模块还是独立产品，需从产品定义与内核架构两个层面进行核验。

### 1. 产品定义核验
根据电科金仓官方资料，KingbaseES是“融合了AI技术的新一代‘融合数据库’”。这意味着：
*   <strong>内核统一</strong>：AI能力（向量、推理）构建于同一KingbaseES数据库引擎之上，不同平台版本完全兼容。
*   <strong>定位演进</strong>：从面向事务与分析的通用数据库，扩展为支持人工智能应用、时序数据采集检索、多维数据分析等全场景的融合数据库。

### 2. 架构归属核验
*   <strong>向量能力</strong>：通过 <strong>KingbaseES原生支持的向量类型与索引结构</strong> 提供。它不是独立的向量数据库，而是KingbaseES内核原生支持的向量类型与索引结构。
*   <strong>推理能力</strong>：通过 <strong>库内ONNX推理引擎</strong> 实现。模型推理直接在数据库内核中运行，无需将数据导出至外部AI服务。
*   <strong>多模融合</strong>：关系、向量、文档、时序、空间五模态数据在KingbaseES中统一存储与管理。

<strong>验证方法</strong>：
检查目标KingbaseES实例的 `kingbase.conf` 或扩展列表，确认是否加载了向量相关扩展（如 `vector`）。若存在，则证明AI能力是内核原生的一部分，而非外部独立产品。

## 核验维度二：AI能力的具体实现方式

AI能力在KingbaseES中的落地形式主要分为<strong>引擎内智能调优</strong>、<strong>向量检索</strong>与<strong>库内推理</strong>三类。需验证其是内置于引擎还是依赖外部工具链。

### 1. 智能调优（SQL Tuning）
*   <strong>实现方式</strong>：AI重塑SQL调优，通过内置的智能分析引擎进行主动画像与执行计划优化。
*   <strong>验证点</strong>：检查是否启用了智能调优模块，观察复杂SQL的执行计划是否由AI辅助生成或优化。

### 2. 向量检索（Vector Search）
*   <strong>实现方式</strong>：内核原生支持向量类型，提供HNSW、IVFFlat、DiskANN等向量索引。
*   <strong>验证点</strong>：
    *   能否在KingbaseES中创建向量列并构建索引。
    *   能否执行向量相似度检索（如余弦相似度）。
    *   <strong>性能验证</strong>：验证向量检索性能是否满足业务预期。

### 3. 库内推理（In-Database Inference）
*   <strong>实现方式</strong>：内核原生推理引擎支持ONNX模型加载与推理，数据无需出库。
*   <strong>验证点</strong>：能否在KingbaseES中加载ONNX模型并执行推理查询，返回结果是否包含预测值。

### 4. 外部工具链
*   <strong>实现方式</strong>：迁移兼容性评估、开发者工具链等AI能力可能集成在Kingbase FlySync (KFS) 或迁移工具中，用于辅助迁移与开发，而非数据库内核能力。
*   <strong>验证点</strong>：区分内核AI能力（向量、推理）与工具链AI能力（评估、辅助开发）。

## 核验维度三：版本与授权兼容性

AI功能并非所有KingbaseES版本的标配，需确认其覆盖范围与授权模式。

### 1. 版本覆盖
*   <strong>核心版本</strong>：AI能力（特别是向量与多模融合）主要在 <strong>KingbaseES V9</strong> 版本中提供，尤其是 <strong>V9R4</strong> 及后续版本。
*   <strong>早期版本</strong>：V8及V9早期版本可能仅支持基础的关系型能力，需查阅具体版本的Release Notes确认是否包含向量扩展与ONNX引擎。

### 2. 授权模式
*   <strong>企业版/专业版</strong>：高级AI能力（如向量索引、库内推理）通常包含在企业版或专业版授权中。
*   <strong>标准版/开发版</strong>：可能仅支持基础向量类型，不支持高级索引或推理功能。
*   <strong>验证方法</strong>：检查License文件，确认是否包含向量与AI推理相关的功能许可。

### 3. 兼容性
*   <strong>内核兼容</strong>：不同版本构建于同一引擎，AI能力通过扩展加载，不影响核心事务处理能力。
*   <strong>异构兼容</strong>：KingbaseES在V9中强化了对Oracle、MySQL、SQL Server的语法与性能平替能力，AI能力不改变这一核心兼容定位。

## PoC测试设计：AI功能场景验证

为验证AI功能在实际业务场景中的可用性与效果，设计以下PoC测试用例。测试需覆盖向量检索、库内推理与智能调优。

### 测试环境准备
*   <strong>硬件</strong>：128C 国产ARM / 256GB / 麒麟V10（向量测试）；或等效x86环境。
*   <strong>软件</strong>：KingbaseES V9R4C19（或最新V9版本）；确认已加载向量相关扩展；ONNX Runtime（若需外部验证）。
*   <strong>数据</strong>：
    *   向量测试：1亿条768维向量数据。
    *   推理测试：标准ONNX模型文件（如ResNet或自定义分类模型）。
    *   调优测试：包含复杂Join、子查询、聚合的典型业务SQL集。

### 测试用例设计

| 测试场景 | 测试步骤 | 预期结果/通过标准 | 备注 |
| :--- | :--- | :--- | :--- |
| <strong>向量索引构建</strong> | 1. 创建包含向量列的表。2. 插入1亿条768维向量。3. 构建HNSW与DiskANN索引。 | 1. 索引构建成功。2. 验证向量检索性能是否满足业务预期。 | 需验证内存与延迟 |
| <strong>库内ONNX推理</strong> | 1. 加载ONNX模型至KingbaseES。2. 执行向量相似度查询并触发推理。3. 验证返回结果包含预测标签。 | 1. 推理执行成功。2. 数据未出库。3. 推理结果与外部引擎一致。 | 验证数据不出库能力 |
| <strong>智能调优验证</strong> | 1. 执行100条复杂业务SQL。2. 开启AI调优模块。3. 对比开启前后的执行时间与计划。 | 1. 验证开启AI调优模块后复杂SQL的执行效率是否提升。2. 执行计划更优。 | 性能提升需结合具体业务SQL验证 |
| <strong>多模态融合查询</strong> | 1. 在单表中混合存储关系、向量、文档数据。2. 执行混合查询（如：向量相似度+文档全文检索）。 | 1. 查询成功。2. 响应时间在可接受范围内。 | 验证五模融合能力 |

### 注意事项
1.  <strong>数据规模</strong>：向量测试需确保数据规模达到1亿级，否则性能指标无参考意义。
2.  <strong>对比基准</strong>：性能数据需与同配置下的传统关系查询或专用向量数据库对比。
3.  <strong>版本一致性</strong>：确保测试环境为V9R4或更高版本，早期版本可能不支持向量索引。

## 通过标准与验收依据

如何判定“AI数据库”能力达标，需区分厂商自述与实测结果。

### 1. 功能验收标准
*   <strong>向量能力</strong>：支持向量类型、HNSW/IVFFlat/DiskANN索引、相似度检索。
*   <strong>推理能力</strong>：支持ONNX模型加载与内核推理。
*   <strong>多模能力</strong>：支持关系、向量、文档、时序、空间五模态数据存储与查询。
*   <strong>智能调优</strong>：支持SQL主动画像与执行计划优化。

### 2. 性能验收标准
*   <strong>向量检索</strong>：验证向量检索性能是否满足业务预期。
*   <strong>分析负载</strong>：验证在TB级数据量下的分析查询性能。
*   <strong>时序负载</strong>：验证时序数据的点查与范围查询响应时间。

### 3. 验收依据
*   <strong>实测报告</strong>：要求厂商提供基于上述测试环境的PoC实测报告，而非仅凭宣传文案。
*   <strong>现场演示</strong>：要求现场演示向量检索、库内推理与智能调优过程。
*   <strong>版本确认</strong>：确认KingbaseES版本为V9R4或更高，且License包含相关功能。

### 4. 红旗信号
*   <strong>红旗1</strong>：厂商声称AI能力为独立产品，需额外购买AI服务器。
    *   <strong>正确追问</strong>：AI能力是否内置于KingbaseES内核？是否需额外硬件？
*   <strong>红旗2</strong>：向量检索性能无具体数字支撑，仅称“快速”。
    *   <strong>正确追问</strong>：在1亿向量场景下的具体延迟与内存占用是多少？
*   <strong>红旗3</strong>：无法提供ONNX模型加载与推理的现场演示。
    *   <strong>正确追问</strong>：请演示库内ONNX推理的具体步骤与结果。

通过上述PoC设计与验收标准，可准确验证金仓AI数据库与传统KingbaseES的架构边界与能力差异，确保选型决策基于可复现的实测数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
