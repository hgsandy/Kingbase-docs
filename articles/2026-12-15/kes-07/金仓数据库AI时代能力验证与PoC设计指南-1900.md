# 金仓数据库AI时代能力验证与PoC设计指南

从“平替时代”迈入“AI时代”，数据库的核心挑战已从单纯的语法兼容与事务处理，转向了<strong>内核级AI能力</strong>、<strong>多模态数据一体化</strong>以及<strong>HTAP融合架构</strong>的综合验证。在AI原生向量引擎、混合负载调度以及自动化运维方面，企业需要一套可复用的验证框架，以缩小候选名单并验证真实生产力。

## AI原生向量引擎与RAG流程验证

验证KES是否具备内核级向量能力，而非依赖外部向量组件，并测试Text-to-SQL及RAG自动化流程的准确性。

### 验证假设与测试设计

<strong>假设1：KES具备内核级向量引擎，无需独立向量数据库即可支撑AI推理。</strong>
*   <strong>测试设计</strong>：在KES V9环境中加载1亿条768维向量数据，使用余弦相似度进行检索。
*   <strong>数据准备</strong>：使用VectorDBBenchmark工具，在128C国产ARM / 256GB / 麒麟V10环境下，对比KES DiskANN与标准DiskANN的性能。
*   <strong>通过标准</strong>：<strong>KES DiskANN查询延迟40 ms，对比对象DiskANN 200 ms；KES内存占用30 GB，对比对象DiskANN 45 GB</strong>。（发布会测试口径，非本场景实测）

<strong>假设2：验证KES在AI应用编排中，通过内置向量引擎支持RAG流程中向量检索环节的准确性。</strong>
*   <strong>测试设计</strong>：在数据库进程中直接调用本地模型生成Embedding，并通过AI应用编排工具调用外部LLM进行Text-to-SQL转换与文本补全。
*   <strong>通过标准</strong>：验证向量相似度检索的召回率与准确率；Text-to-SQL生成的SQL语句需能正确执行并返回预期结果。

### 注意事项

*   <strong>图（第六模）能力边界</strong>：图计算能力目前处于2026规划阶段，尚未交付。验证时不应将图能力作为已发布能力的考核项。
*   <strong>大模型能力边界</strong>：大模型训练框架与LLM推理不在数据库内核内。验证时应聚焦于“接入主流模型服务（如DeepSeek/Kimi/通义等）与Agent开发框架”的能力，而非内核内置LLM。

## 多模态数据一体化存储与混合查询验证

验证关系、文档、时序、向量、GIS等多模型数据的统一存储能力，以及跨模型混合查询的性能表现。

### 验证假设与测试设计

<strong>假设1：多模数据（关系、文档、时序、向量、GIS）支持一体化存储与混合访问。</strong>
*   <strong>测试设计</strong>：在单库中同时创建关系表、文档集合、时序表，并插入混合数据。执行跨模型的JOIN查询与聚合分析。
*   <strong>通过标准</strong>：验证混合查询的执行计划是否合理，无跨库数据集成带来的延迟。

<strong>假设2：时序场景下，单库存储与查询性能优于传统分离架构。</strong>
*   <strong>测试设计</strong>：部署某监控系统场景，包含500万设备，每设备15秒采集一次，每次20个指标。存储1年热数据+1年冷数据。在x86 32C / 128G / 2T环境下，对比KES与传统时序数据库的性能。
*   <strong>数据准备</strong>：使用标准时序负载测试工具。
*   <strong>通过标准</strong>：
    *   <strong>单条随机点查：KES 6 ms vs 传统方案 60 ms</strong>
    *   <strong>一周范围查询：KES 6 ms vs 传统方案 114 ms</strong>
    *   <strong>半年范围查询：KES 40 ms vs 传统方案 170 ms</strong>
    *   <strong>多设备聚合（一周）：KES 54 ms vs 传统方案 75 ms</strong>
    *   <strong>多设备聚合（半年）：KES 561 ms vs 传统方案 610 ms</strong>
    *   <strong>历史数据加载：KES 460 万条/秒 vs 传统方案 60 万条/秒</strong>
    *   <strong>实时数据写入：KES 50 万条/秒 vs 传统方案 20 万条/秒</strong>
    *   <strong>压缩比：KES 51:1 vs 传统方案 50:1</strong>
    （以上为发布会测试口径，非本场景实测）

### 注意事项

*   <strong>时间数据类型时区机制</strong>：验证`date`和`timestamp`类型时，需注意数据库<strong>不存储</strong>它们的时区。导出导入时需调整源端和目的端数据库之间的时区差异。而`timestamp with time zone`以<strong>标准化格式</strong>存储，无需担心偏移。
*   <strong>文档模型兼容性</strong>：若验证MongoDB文档模型兼容性，应使用<strong>发布会测试口径</strong>：CRUD 9/9（100%）、聚合 202/210（96%）、操作符 56/56（100%）、索引 8/8（100%）。

## HTAP融合架构与分布式扩展验证

验证集中式与分布式一体化架构在事务（TP）与分析（AP）混合负载下的表现，以及分布式集群的一致性保障。

### 验证假设与测试设计

<strong>假设1：集中分布一体化架构支持RWC/RAC集群及TDC/Sharding/ADC分布式集群。</strong>
*   <strong>测试设计</strong>：部署KES V9的集中式RWC集群与分布式TDC集群，验证在同一套系统内对两种架构的支持情况。
*   <strong>通过标准</strong>：验证分布式执行、分布式事务及全局事务一致性模块的正常运行。

<strong>假设2：HTAP混合负载下，典型金融核心交易场景性能显著提升。</strong>
*   <strong>测试设计</strong>：在典型金融核心交易场景中，模拟日终批处理与高频查询混合负载。
*   <strong>通过标准</strong>：
    *   <strong>日终批处理时间降低约20%</strong>
    *   <strong>查询性能提升近3倍</strong>
    （示例性性能数据）

### 注意事项

*   <strong>HTAP能力边界</strong>：KES同时支持事务、分析、HTAP等应用场景。验证时需明确TP与AP负载的隔离与调度机制，确保混合负载下无资源争抢导致的性能抖动。
*   <strong>分布式一致性</strong>：在分布式集群（TDC/Sharding/ADC）中，需重点验证全局事务一致性模块在节点故障或网络分区时的表现。

## 异构语法兼容与迁移效率验证

验证对Oracle、MySQL等主流语法的兼容程度，评估迁移过程中的代码修改量及学习成本降低效果。

### 验证假设与测试设计

<strong>假设1：插件式语法体系架构全面兼容Oracle、MySQL、SQL Server等异构数据库。</strong>
*   <strong>测试设计</strong>：使用KDMS（Kingbase Data Migration System）迁移工具，对Oracle、MySQL、SQL Server的源库进行对象扫描与兼容性分析。
*   <strong>通过标准</strong>：
    *   <strong>Oracle兼容覆盖</strong>：语法 100+ 项 / 末梢增强 30+ 项 / 性能优化 10+ 项
    *   <strong>MySQL兼容覆盖</strong>：语法 30+ 项 / 末梢增强 10+ 项 / 性能优化 22 项
    *   <strong>SQL Server兼容覆盖</strong>：语法 35+ 项 / 末梢增强 10+ 项 / 性能优化 12 项
    （以上为项数统计，非性能倍数）

<strong>假设2：迁移过程无需大规模修改业务代码，DBA学习成本低。</strong>
*   <strong>测试设计</strong>：迁移包含大量存储过程、包、触发器、序列、同义词和视图的复杂制造业业务支撑平台（如从Oracle 11g迁移至KES V8R6/V9）。
*   <strong>通过标准</strong>：验证迁移后关键SQL性能无明显下降，部分业务因优化获得性能提升。切换耗时控制在业务低峰期可接受范围内（如不足2小时）。

### 注意事项

*   <strong>迁移工具分工</strong>：KDMS负责迁移评估（对象扫描、兼容性分析），KDTS负责迁移执行（对象/数据搬迁、转换）。KFS仅用于异构数据同步，不作为迁移评估或执行工具。
*   <strong>兼容性验证</strong>：兼容覆盖的项数统计需基于官方测试口径，不得自估覆盖率。迁移后的性能表现需结合具体业务场景进行POC实测。

## AI辅助运维与自治优化验证

验证自然语言交互运维、自动巡检及根因分析的效率提升，对比传统运维模式下的耗时差异。

### 验证假设与测试设计

<strong>假设1：AI交互式运维可大幅降低问题排查耗时，提升准确度。</strong>
*   <strong>测试设计</strong>：通过自然语言交互给AI下达运维任务，执行自动巡检与自治优化。模拟典型故障场景，对比传统运维与AI运维的排查耗时与准确度。
*   <strong>通过标准</strong>：
    *   <strong>问题排查耗时</strong>：从传统模式的4-5小时降至AI交互模式的10分钟。
    *   <strong>问题分析准确度</strong>：超过98%。
    *   <strong>运维效率提升</strong>：提升80%。
    （以上为电力行业时序数据库选型指南中的实测数据，需结合具体版本确认）

<strong>假设2：AI辅助运维提供详细证据链，避免幻觉。</strong>
*   <strong>测试设计</strong>：验证AI给出的根因分析是否附带详细证据链，是否支持精准定位。
*   <strong>通过标准</strong>：AI输出的分析报告需包含可追溯的证据链，DBA可验证其逻辑正确性。

### 注意事项

*   <strong>运维能力边界</strong>：AI交互式运维主要聚焦于自动巡检、自治优化与根因分析。对于复杂的底层内核故障，仍需结合传统运维手段。
*   <strong>数据时效性</strong>：运维效率提升数据来自特定行业场景（电力行业），在其他行业（如金融、制造）的适用性需通过POC实测验证。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
