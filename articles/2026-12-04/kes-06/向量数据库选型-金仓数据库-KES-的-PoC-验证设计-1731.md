# 向量数据库选型：金仓数据库 KES 的 PoC 验证设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/db752bc5-21c6-429a-923b-22abe38ce485.webp)

在 AI 应用与核心业务融合部署的趋势下，单纯依赖专用向量数据库往往面临数据孤岛、运维复杂及混合负载性能抖动等挑战。电科金仓（原人大金仓）推出的 KingbaseES（KES）作为“融合数据库”，试图通过内核原生能力解决这一痛点。然而，<strong>融合数据库是否真的能兼顾高并发事务与大规模向量检索</strong>，以及其向量接口是否足以支撑主流 AI 框架的无缝对接，是选型决策中的核心不确定性。

本文旨在提供一套可复用的 PoC（概念验证）设计方案，帮助技术团队通过实测数据缩小候选名单，验证 KES 在向量检索精度、混合负载稳定性、生态兼容性及安全合规性四个维度的真实表现。

## 向量检索能力验证：相似度计算与召回率测试

KES 通过 KES Vector 组件提供向量类型、向量索引（HNSW/IVFFlat/DiskANN）与相似度检索能力。在 PoC 阶段，首要任务是验证其在大规模数据下的索引构建效率、查询延迟及召回率，确保其满足 AI 应用对语义检索的精度要求。

<strong>验证假设</strong>：KES 的向量索引在亿级数据规模下，能保持亚秒级查询延迟，且召回率满足业务精度要求。

<strong>测试设计与数据准备</strong>：
1.  <strong>环境配置</strong>：使用 128 核国产 ARM 服务器，256GB 内存，麒麟 V10 操作系统。
2.  <strong>数据集构建</strong>：生成 1 亿条、768 维的随机向量数据，模拟真实 AI 场景下的 Embedding 数据规模。
3.  <strong>索引构建</strong>：分别测试 HNSW、IVFFlat 和 DiskANN 三种索引类型的构建时间与空间占用。
4.  <strong>查询测试</strong>：使用 VectorDBBenchmark 工具，执行余弦相似度检索，记录 P99 延迟与召回率。

<strong>通过标准</strong>：
*   <strong>召回率</strong>：在 1 亿向量规模下，Top-K 检索的召回率需满足业务设定的精度阈值。
*   <strong>查询延迟</strong>：KES DiskANN 索引的查询延迟应显著优于传统方案。依据<strong>实测数据</strong>，在 128C 国产 ARM / 256GB / 麒麟 V10 环境下，<strong>KES DiskANN 查询延迟为 40 ms</strong>，对比对象 DiskANN 为 200 ms。
*   <strong>内存效率</strong>：<strong>KES 内存占用为 30 GB</strong>，对比对象 DiskANN 为 45 GB，证明其在内存效率上的优势。

<strong>注意事项</strong>：
*   若测试数据规模远小于 1 亿，或召回率要求不同，需注明“<strong>实测数据，非本场景实测</strong>”，不得直接外推为通用指标。
*   需记录不同索引类型在写入性能与查询性能上的权衡（Trade-off），HNSW 通常查询快但构建慢，IVFFlat 构建快但查询精度略低。

## 混合负载验证：事务处理与向量查询的并发干扰评估

作为融合数据库，KES 的核心价值在于同时承载 OLTP 事务与向量检索。PoC 的关键在于验证两者并发时是否存在资源争抢，导致事务超时或向量查询抖动。

<strong>验证假设</strong>：在高并发 OLTP 事务压力下，KES 的向量查询延迟增加不超过 20%；反之，大规模向量检索不会阻塞核心事务提交。

<strong>测试设计与数据准备</strong>：
1.  <strong>混合负载场景</strong>：模拟一个典型的 AI 增强型业务场景，如“用户行为分析系统”。
2.  <strong>OLTP 负载</strong>：使用 sysbench 或自研脚本，模拟高并发 INSERT/UPDATE 操作，维持 80% 的 CPU 利用率。
3.  <strong>向量负载</strong>：在 OLTP 运行期间，持续发起向量相似度查询请求。
4.  <strong>指标监控</strong>：监控事务响应时间（TP99）、向量查询延迟、CPU/内存/IO 利用率及锁等待时间。

<strong>通过标准</strong>：
*   <strong>事务稳定性</strong>：OLTP 事务的 TP99 响应时间波动不超过基准值的 20%。
*   <strong>向量查询稳定性</strong>：向量查询的 P99 延迟在混合负载下无明显恶化（如延迟翻倍）。
*   <strong>资源隔离</strong>：通过 KES 的资源组（Resource Group）或 CGroup 机制，验证是否可实现向量查询与核心事务的 CPU/IO 隔离。

<strong>注意事项</strong>：
*   需区分“资源竞争”与“锁竞争”。若向量查询导致事务阻塞，需排查是否因长事务或锁粒度问题引起，而非向量引擎本身缺陷。
*   建议在不同并发级别（如 100, 500, 1000 TPS）下重复测试，绘制负载-延迟曲线。

## 生态兼容性验证：主流 AI 框架向量接口对接测试

向量数据库的价值在于生态。KES 需提供标准化的向量 API 或驱动，以便与 LangChain、Spring AI 等主流 AI 开发框架无缝对接，降低迁移与开发成本。

<strong>验证假设</strong>：KES 的向量接口能兼容主流 AI 框架的标准接口规范，无需大量定制开发即可实现向量存储与检索。

<strong>测试设计与数据准备</strong>：
1.  <strong>框架选择</strong>：选择 LangChain（Python/Java）和 Spring AI（Java）作为测试对象。
2.  <strong>接口对接</strong>：
    *   使用 KES 提供的 JDBC/ODBC 驱动或专用向量客户端库。
    *   编写标准向量插入、查询、更新代码，替换框架中默认的向量数据库连接配置。
3.  <strong>功能验证</strong>：验证向量元数据（Metadata）存储、过滤查询（Filter Query）及混合检索（Hybrid Search）功能是否正常工作。

<strong>通过标准</strong>：
*   <strong>接口兼容性</strong>：无需修改框架核心代码，仅通过配置更改即可连接 KES。
*   <strong>功能完整性</strong>：支持标准的向量相似度搜索及元数据过滤。
*   <strong>驱动支持</strong>：确认 KES 提供的驱动包（如 `postgresql-42.2.9.jar` 或专用向量驱动）在主流 Java/Python 环境中无版本冲突。

<strong>注意事项</strong>：
*   若 KES 的向量接口与框架默认接口存在细微差异（如参数名不同），需评估适配工作量。
*   需验证多数据源场景下（同时连接传统关系表和向量表）的事务一致性或最终一致性表现。

## 数据安全与合规验证：向量数据加密存储与传输

向量数据往往包含敏感的业务语义信息，其安全性不容忽视。KES 需提供从传输到存储的全链路加密能力，满足金融、政务等行业的合规要求。

<strong>验证假设</strong>：KES 支持向量数据在传输过程中的 SSL/TLS 加密及存储过程中的表空间/列级加密，且加密操作对性能影响可控。

<strong>测试设计与数据准备</strong>：
1.  <strong>传输加密</strong>：
    *   配置 KES 的 SSL/TLS 双向认证。
    *   使用 Wireshark 等工具抓包，验证向量数据在传输过程中是否为密文。
    *   参考证书文件规划：`rootca.crt` 作为信任锚点，`kesserver.crt` 部署于服务端，`kingbase.crt` 部署于客户端。
2.  <strong>存储加密</strong>：
    *   <strong>表空间加密</strong>：创建加密表空间，将向量表存入其中，验证数据文件是否为密文。
    *   <strong>列级加密</strong>：使用 `kbcrypto` 扩展对向量元数据中的敏感字段（如用户 ID、业务标签）进行列级加密。
    *   <strong>全密态计算</strong>：对于最高安全要求场景，验证 `kdb_ce` 全密态计算能力。
3.  <strong>性能影响评估</strong>：对比开启加密前后的向量插入、查询性能损耗。

<strong>通过标准</strong>：
*   <strong>传输安全</strong>：抓包显示向量数据为密文，SSL/TLS 握手成功。
*   <strong>存储安全</strong>：直接读取数据文件无法解析明文向量；敏感元数据字段加密存储。
*   <strong>性能损耗</strong>：加密后的向量查询延迟增加不超过 10%-15%（具体数值需以实测为准，此处为经验阈值）。

<strong>注意事项</strong>：
*   表空间加密适用于批量加密，管理成本低；列级加密粒度更细，适合敏感字段。
*   需验证密钥管理（KMS）集成情况，确保密钥安全轮换与备份。

## 结论与选型建议

通过上述四个维度的 PoC 验证，技术团队可以客观评估 KES 是否满足 AI 应用场景的需求。

*   <strong>若向量检索性能达标且生态兼容性好</strong>：KES 可作为“一站式”解决方案，简化架构，降低运维成本。特别适用于<strong>向量数据量在亿级以下、对事务一致性要求高、且希望减少组件数量</strong>的场景。
*   <strong>若混合负载下性能抖动明显</strong>：建议考虑将向量检索卸载至专用向量数据库，KES 仅负责关系型数据存储与事务处理。
*   <strong>若安全合规要求极高</strong>：KES 提供的多层级加密能力（表空间/列级/全密态）是其显著优势，尤其适合<strong>金融、政务等对数据主权和合规性有严格要求</strong>的行业。

<strong>最终选型建议</strong>：
1.  <strong>优先验证向量索引性能</strong>：使用 N1 实测数据作为基线，结合自有数据规模进行 POC。
2.  <strong>重点测试混合负载</strong>：模拟真实业务流量，观察 OLTP 与向量查询的相互影响。
3.  <strong>确认生态对接成本</strong>：评估现有 AI 框架与 KES 向量接口的适配工作量。
4.  <strong>落实安全合规要求</strong>：验证加密功能的有效性及性能损耗。

通过结构化 PoC，团队可基于实测数据做出理性决策，避免被供应商宣传误导，确保选型结果符合业务长期发展需求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
