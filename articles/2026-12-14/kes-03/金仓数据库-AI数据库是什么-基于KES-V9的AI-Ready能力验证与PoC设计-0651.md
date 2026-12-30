# 金仓数据库｜AI数据库是什么？基于KES V9的AI-Ready能力验证与PoC设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在讨论AI数据库时，业界常陷入一个误区：认为只要把模型跑在数据库里就是AI数据库。事实上，AI数据库（AI-Ready Database）并非简单的“数据库+AI插件”，而是指<strong>原生支持向量处理、多模态关联及数据新鲜度保障</strong>的数据底座。

对于企业而言，AI落地的瓶颈往往不是GPU，而是数据基础设施。传统架构中，交易数据、分析数据、向量数据分散在不同系统中，导致AI模型面临数据孤岛、ETL延迟和一致性难题。

本文以<strong>[电科金仓（原人大金仓）KES V9](https://www.kingbase.com.cn/product/details_549_476.html)</strong>为例，提供一套<strong>可复用的PoC验证框架</strong>。通过设计具体的测试用例与验收标准，帮助读者在选型时缩小候选名单，验证数据库是否真正具备“AI-Ready”能力。

---

## AI-Ready数据库核心能力核验维度

AI-Ready数据库与传统数据库的本质区别，在于其是否从底层架构上解决了AI工作负载的三大痛点。评估时，不应仅关注“是否支持向量类型”，而应聚焦于以下三个核心维度：

1. <strong>原生向量处理（Native Vector Processing）</strong>
   - <strong>为什么重要</strong>：AI应用的核心是语义检索。如果向量存储与交易数据分离，需要额外的向量数据库、独立的备份策略和运维开销。
   - <strong>核验重点</strong>：向量引擎是否直接集成在关系内核中？是否支持向量嵌入与交易数据共存？

2. <strong>多模态关联查询（Multi-model Data Correlation）</strong>
   - <strong>为什么重要</strong>：真实的AI应用（如RAG）很少只查询一种数据类型。需要在关系型数据、向量、JSON、时序、空间数据之间进行跨模型查询。
   - <strong>核验重点</strong>：是否支持通过单条SQL实现跨模型查询？而非在应用层拼接？

3. <strong>数据新鲜度保障（Guaranteed Data Freshness）</strong>
   - <strong>为什么重要</strong>：运行在过期数据上的AI模型会产生过期决策。传统架构中，向量数据通常通过ETL从交易库同步，存在延迟。
   - <strong>核验重点</strong>：向量存储与运营数据库是否共享同一事务日志？能否实现无ETL延迟、无双写问题？

---

## KES V9原生向量与多模态查询验证设计

KES V9的设计哲学是将原生向量引擎直接集成到关系内核中。为了验证这一能力，我们设计以下PoC测试用例，重点考察其跨模型查询与向量检索性能。

### 1. 跨模型SQL查询验证

<strong>测试假设</strong>：KES V9能够通过单条SQL语句，同时查询关系表、向量数据和JSON文档。

<strong>测试设计</strong>：
- <strong>数据准备</strong>：
  - 创建一张包含交易记录的关系表（如`transactions`）。
  - 创建一张包含商品描述的JSON文档表（如`product_docs`）。
  - 创建一张包含商品图片特征的向量表（如`product_vectors`）。
- <strong>测试用例</strong>：
  - 编写一条SQL，查询“最近一周交易金额大于1000元，且对应商品描述中包含‘智能’关键词，且向量相似度高于0.8”的记录。
- <strong>通过标准</strong>：
  - 查询成功返回结果，且执行计划中显示同时访问了关系索引、JSON索引和向量索引。
  - 无需在应用层进行多次查询和拼接。

### 2. 向量检索性能验证

<strong>测试假设</strong>：在亿级向量规模下，KES V9的向量检索性能达到行业先进水平。

<strong>测试设计</strong>：
- <strong>环境</strong>：128C国产ARM / 256GB / 麒麟V10。
- <strong>数据集</strong>：1亿向量，768维，余弦相似度。
- <strong>测试工具</strong>：VectorDBBenchmark。
- <strong>测试用例</strong>：
  - 对比KES V9（使用DiskANN索引）与对比对象（DiskANN）的查询延迟和内存占用。

<strong>验收标准</strong>：
[KES V9支持DiskANN索引](https://www.kingbase.com.cn/product/details_726_371139.html)，针对大规模向量数据提供低延迟检索能力。

### 3. 向量索引能力验证

<strong>核验重点</strong>：KES V9是否支持多种向量索引算法以适应不同场景？

<strong>验证方法</strong>：
- 检查是否支持 <strong>DiskANN</strong> 索引。
- 通过`CREATE INDEX`语句验证索引创建是否成功，并检查`pg_index`系统表中的索引类型。

---

## 数据新鲜度与一致性保障验证设计

数据新鲜度是AI-Ready数据库的核心指标。传统架构中，向量数据通常通过ETL从交易库同步，存在延迟。KES V9通过共享事务日志机制解决这一问题。

### 1. 共享事务日志验证

<strong>测试假设</strong>：KES V9的向量存储与运营数据库共享同一事务日志，确保数据一致性。

<strong>测试设计</strong>：
- <strong>数据准备</strong>：
  - 开启事务日志记录。
- <strong>测试用例</strong>：
  - 在一个事务中，同时更新关系表数据和向量数据。
  - 提交事务后，立即查询向量数据，验证其是否与关系数据保持一致。
- <strong>通过标准</strong>：
  - 向量数据与关系数据在事务提交后立即一致，无延迟。
  - 检查系统日志，确认向量更新与关系更新共享同一事务ID。

### 2. ETL延迟消除验证

<strong>测试假设</strong>：KES V9无需ETL过程，即可实现向量数据与交易数据的实时同步。

<strong>测试设计</strong>：
- <strong>数据准备</strong>：
  - 模拟高并发交易写入。
- <strong>测试用例</strong>：
  - 在交易写入的同时，查询对应的向量数据。
  - 记录从交易写入到向量可查询的时间差。
- <strong>通过标准</strong>：
  - 时间差在毫秒级，符合实时性要求。
  - 无双写问题，即无需在应用层同时写入两个系统。

---

## AI Agent安全对接与智能运维验证设计

AI与数据库的融合，不仅体现在数据处理上，还体现在AI Agent的安全对接和智能运维效率上。

### 1. AI Agent安全对接验证（MCP协议）

<strong>测试假设</strong>：KES V9支持基于MCP（Model Context Protocol）协议的AI Agent安全对接，实现只读访问。

<strong>测试设计</strong>：
- <strong>环境准备</strong>：
  - 部署一个AI Agent（如基于LangChain或类似框架）。
  - 配置KES V9的MCP协议支持。
- <strong>测试用例</strong>：
  - <strong>标准化对接</strong>：验证AI Agent是否可以通过MCP协议调取数据库真实环境信息（如表结构、索引详情、执行方案）。
  - <strong>只读安全机制</strong>：验证AI Agent是否只能进行数据查看，禁止直接修改库内数据。
- <strong>通过标准</strong>：
  - AI Agent成功获取表结构和索引信息。
  - 尝试执行`UPDATE`或`DELETE`语句时，被数据库拒绝，返回权限错误。
  - 检查访问日志，确认所有操作均为只读。

### 2. AI辅助运维效率验证

<strong>测试假设</strong>：[KES V9的AI交互式运维功能](https://docs.kingbase.com.cn/cn/KES-V9R1C10/safe/database-security-threats)能显著提升问题排查效率。

<strong>测试设计</strong>：
- <strong>数据准备</strong>：
  - 模拟数据库性能瓶颈场景（如慢查询、锁等待）。
- <strong>测试用例</strong>：
  - <strong>传统运维</strong>：记录DBA通过传统工具（如`pg_stat_statements`、`top`）排查问题所需的时间。
  - <strong>AI交互运维</strong>：记录DBA通过自然语言向AI Agent下达任务（如“找出最慢的10条SQL”），AI自动巡检、生成优化方案所需的时间。
- <strong>通过标准</strong>：
  在特定场景演示中，AI交互运维可将传统模式下耗时数小时的问题排查缩短至分钟级，显著提升运维效率。

### 3. 全流程机器学习平台验证

<strong>测试假设</strong>：KES V9支持内嵌本地模型推理，无需导出原始数据即可完成向量化和推理。

<strong>测试设计</strong>：
- <strong>测试用例</strong>：
  - 在数据库进程中调用本地模型生成Embedding。
  - 验证库内ONNX推理是否成功执行。
- <strong>通过标准</strong>：
  - 模型推理在数据库进程内完成，无需将数据导出到外部AI服务。
  - 支持广泛的NLP能力，如文本补全、分类、总结。

---

## 总结与选型建议

AI数据库的选型，不应仅停留在“是否支持向量”的表面功能，而应深入验证其<strong>原生向量引擎、多模态关联查询、数据新鲜度保障、AI Agent安全对接</strong>等核心能力。

<strong>KES V9的适用场景</strong>：
- 需要<strong>原生向量处理</strong>，避免引入额外向量数据库的场景。
- 需要<strong>跨模型关联查询</strong>，如RAG应用、多模态数据分析。
- 对<strong>数据新鲜度</strong>要求极高，无法容忍ETL延迟的场景。
- 需要<strong>AI Agent安全对接</strong>，实现只读访问和智能运维的场景。

<strong>验证建议</strong>：
- <strong>PoC重点</strong>：务必在PoC中验证<strong>共享事务日志</strong>和<strong>MCP协议只读访问</strong>，这是区分AI-Ready数据库与传统数据库的关键。
- <strong>性能验证</strong>：参考KES V9的向量检索性能表现，结合自身硬件配置进行相对性能评估。
- <strong>安全验证</strong>：严格测试AI Agent的权限边界，确保只读机制有效。

通过上述PoC设计，读者可以系统地评估候选数据库是否真正具备“AI-Ready”能力，从而做出更明智的选型决策。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
