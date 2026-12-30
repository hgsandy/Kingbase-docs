# 金仓数据库｜库内AI计算能力验证方法与PoC设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/565c9a5d-08bf-4860-bb44-6045dac5ce33.webp)

在数字化转型中，将计算逻辑下沉至数据库层（即“库内计算”）已成为提升数据处理效率的关键路径。对于电科金仓（原人大金仓）KingbaseES（以下简称 KES）而言，<strong>库内计算</strong>并非单一的技术特性，而是涵盖了基础 SQL 聚合、复杂逻辑编排、以及通过扩展框架实现的 AI 模型推理等多个维度的能力集合。

为了帮助技术团队准确评估 KES 在特定场景下的适用性，本文提供一套<strong>可复用的验证方法与 PoC（概念验证）设计框架</strong>。该框架基于官方产品资料，旨在通过明确的假设、测试设计与通过标准，帮助读者缩小候选名单，判断 KES 是否满足“计算下沉”的业务需求。

## 验证假设与边界界定

在启动任何技术验证之前，首要任务是明确“库内 AI 计算”在 KES 语境下的具体指代，并划定验证范围。这有助于区分数据库原生能力与外部集成能力，避免将“生态集成”误判为“内核原生”。

<strong>核心验证假设：</strong>

1.  <strong>原生向量与推理能力</strong>：KES 通过 <strong>KES Vector 组件</strong>提供原生向量类型、向量索引（HNSW / IVFFlat / DiskANN）与相似度检索，并支持<strong>库内 ONNX 推理引擎</strong>。这意味着在数据不出库的前提下，可完成语义检索与轻量级 AI 推理。
2.  <strong>扩展框架能力</strong>：KES 支持通过 Java / Python UDF（用户定义函数）及扩展插件机制，实现更复杂的 AI 模型加载与计算逻辑。这属于“原生支持扩展”而非“内置独立 AI 训练框架”。
3.  <strong>边界界定</strong>：
    *   <strong>包含</strong>：向量检索、库内 ONNX 推理、基于 UDF 的 AI 逻辑扩展、基础 SQL 聚合。
    *   <strong>不包含</strong>：图计算（第六模，2026 年规划中，尚未交付）、大模型训练框架、LLM 原生推理（需通过外部模型服务接入）。

<strong>验证方法：</strong>

在 PoC 环境中，首先检查 KES 实例是否加载了 `vector` 插件，并确认 `ONNX` 推理引擎的可用性。通过查询系统目录表（如 `sys_extension`）验证插件状态，确保后续测试基于正确的能力基线。

## 基础 SQL 计算与聚合函数验证

基础 SQL 计算是库内计算的基石，验证 KES 内置函数库是否覆盖常规数据处理需求，是确认其作为“轻量级计算”引擎可行性的第一步。

<strong>测试设计与数据准备：</strong>

1.  <strong>数值与字符函数</strong>：验证 KES 是否支持 `ABS`, `ROUND`, `CONCAT`, `REGEXP_COUNT` 等标准函数。
    *   *测试用例*：在百万级数据表中，执行包含复杂嵌套函数（如 `CASE WHEN` 结合 `JSON` 解析）的聚合查询。
2.  <strong>JSON / XML 处理</strong>：验证 `JSON_AGG`, `JSON_INSERT`, `QUERY_TO_XML` 等函数的性能与兼容性。
    *   *测试用例*：构建包含多层嵌套 JSON 结构的测试数据，执行 `JSON_EXTRACT` 与聚合操作，验证解析延迟。
3.  <strong>窗口函数应用</strong>：验证 `ROW_NUMBER`, `RANK`, `SUM() OVER()` 等窗口函数在行级计算中的表现。
    *   *测试用例*：模拟实时排行榜或累计计算场景，验证窗口函数在大数据量下的内存占用与执行效率。

<strong>通过标准：</strong>

*   所有标准 SQL 函数（数值、字符、时间、加密、JSON/XML）执行结果与预期一致。
*   在 <strong>100 万行</strong> 测试数据下，复杂聚合查询（含窗口函数）的响应时间应在 <strong>秒级以内</strong>（具体阈值需根据硬件配置设定，建议以 POC 实测为准）。
*   JSON/XML 解析不出现内存溢出（OOM），且解析效率满足业务 SLA。

<strong>常见陷阱：</strong>

*   <strong>陷阱</strong>：忽略函数参数类型兼容性。
    *   *验证*：需测试边界值（如空值 NULL、超大字符串）下的函数行为，确保 KES 的严格类型检查不会导致意外报错。
*   <strong>陷阱</strong>：将“支持函数”等同于“高性能”。
    *   *验证*：需对比执行计划（EXPLAIN ANALYZE），确认索引是否被有效利用，避免全表扫描导致的性能瓶颈。

## 复杂逻辑与存储过程计算验证

对于涉及多步逻辑、条件分支或定时任务的复杂计算，KES 通过 PL/SQL 存储过程与调度器（DBMS_SCHEDULER）提供支持。验证重点在于<strong>逻辑的正确性</strong>与<strong>调度的可靠性</strong>。

<strong>测试设计与数据准备：</strong>

1.  <strong>PL/SQL 存储过程</strong>：编写包含控制流（`IF`, `CASE`, `LOOP`）与异常处理的存储过程，模拟复杂业务逻辑（如订单状态流转、数据清洗规则）。
    *   *测试用例*：创建包含 100+ 条 SQL 语句的存储过程，执行并验证事务一致性（ACID）。
2.  <strong>调度器自动化任务</strong>：利用 `DBMS_SCHEDULER` 创建定时作业，验证其在生产环境中的自主控制能力。
    *   *测试用例*：配置每日凌晨 2:00 执行的复杂聚合任务，监控其启动、执行、完成状态及日志记录。
3.  <strong>外部可执行文件集成</strong>：验证 KES 调度器是否支持调用外部脚本（如 Shell/Python），实现数据库与外部系统的协同计算。

<strong>通过标准：</strong>

*   存储过程执行结果与预期逻辑完全一致，事务回滚机制正常。
*   调度器任务在指定时间准确触发，连续运行 <strong>30 天</strong> 无漏跑、错跑。
*   外部脚本调用具备完善的错误捕获与日志记录机制。

<strong>常见陷阱：</strong>

*   <strong>陷阱</strong>：存储过程逻辑过于复杂导致解析超时。
    *   *验证*：需测试超长存储过程（如超过 5000 行）的编译与执行时间，必要时进行模块化拆分。
*   <strong>陷阱</strong>：调度器任务并发冲突。
    *   *验证*：模拟多个定时任务在同一时刻触发，验证 KES 的锁机制与任务队列处理能力。

## 扩展计算框架与 AI 集成验证

这是区分 KES 与其他数据库在 AI 计算能力上的关键维度。验证 KES 是否支持通过扩展框架实现真正的 AI 模型推理或向量计算，需区分“原生支持”与“生态集成”。

<strong>测试设计与数据准备：</strong>

1.  <strong>向量检索性能测试</strong>：
    *   *测试条件*：<strong>1 亿向量 / 768 维 / 余弦相似度 / 98% 召回</strong>；硬件：<strong>128C 国产 ARM / 256GB / 麒麟 V10</strong>；工具：<strong>VectorDBBenchmark</strong>。
    *   *测试用例*：加载 1 亿条 768 维向量数据，构建 HNSW 与 DiskANN 索引，执行相似度检索。
    *   *预期结果*：<strong>KES DiskANN 查询延迟 40 ms</strong>，对比对象 DiskANN 200 ms；<strong>KES 内存 30 GB</strong>，对比对象 DiskANN 45 GB。（*注：此为发布会测试口径，非本场景实测*）
2.  <strong>库内 ONNX 推理测试</strong>：
    *   *测试条件*：加载标准 ONNX 格式模型（如 ResNet-50），输入测试数据集。
    *   *测试用例*：执行 `SELECT onnx_predict(model_id, input_data) FROM test_table`，验证推理结果准确性与延迟。
3.  <strong>Java / Python UDF 集成</strong>：
    *   *测试用例*：编写 Python UDF 加载自定义 AI 模型（如 Scikit-learn 模型），验证其在数据库内部的调用效率与内存隔离。

<strong>通过标准：</strong>

*   向量检索召回率 ≥ <strong>98%</strong>，延迟满足业务 SLA（如 P99 < 100ms）。
*   ONNX 推理结果与外部框架（如 PyTorch/TensorFlow）计算结果误差在允许范围内（如 < 1e-5）。
*   UDF 执行不导致数据库实例 OOM，且支持并发调用。

<strong>常见陷阱：</strong>

*   <strong>陷阱</strong>：混淆“向量检索”与“向量训练”。
金仓 KES 通过 KES Vector 提供向量类型、向量索引与相似度检索，可支撑语义搜索与 RAG 场景。PoC 中不应包含训练任务。
*   <strong>陷阱</strong>：忽略向量索引构建时间。
    *   *验证*：需单独测试 1 亿向量索引的构建耗时，评估其对生产环境上线窗口期的影响。

## 计算资源隔离与性能基线验证

库内计算对数据库核心资源（内存、CPU）的影响是生产环境的硬性约束。验证重点在于<strong>资源隔离性</strong>与<strong>性能稳定性</strong>，确保计算任务不会导致数据库实例 OOM 或性能抖动。

<strong>测试设计与数据准备：</strong>

1.  <strong>内存占用监控</strong>：
    *   *测试条件*：使用 KWR（KingbaseES Workload Repository）监控共享内存与主机内存。
    *   *测试用例*：执行高负载向量检索与 ONNX 推理任务，监控内存增长曲线。
    *   *硬性规范*：<strong>数据库内存总占用不得超过服务器物理内存的 80%</strong>，剩余 20% 预留为操作系统文件缓存，杜绝 Swap 交换分区占用。
2.  <strong>并发计算隔离性</strong>：
    *   *测试条件*：模拟 100+ 并发连接，混合执行简单查询、复杂聚合、向量检索任务。
    *   *测试用例*：验证 KES 多进程架构下，单个高负载任务是否影响其他任务的响应时间。
3.  <strong>CPU 与 I/O 压力测试</strong>：
    *   *测试用例*：使用 `kbbench` 工具进行基准测试，验证 CPU 使用率与 I/O 等待时间。

<strong>通过标准：</strong>

*   在高负载下，数据库内存占用始终低于物理内存的 <strong>80%</strong>，无 Swap 使用。
*   并发任务间性能抖动在 <strong>10%</strong> 以内，无任务因资源竞争而失败。
*   CPU 使用率峰值不超过服务器总核心的 <strong>90%</strong>，I/O 等待时间无明显异常。

<strong>常见陷阱：</strong>

*   <strong>陷阱</strong>：忽略共享内存配置对计算任务的影响。
    *   *验证*：需根据计算任务类型（如向量检索需大量内存），调整 `shared_buffers` 与 `work_mem` 参数，避免配置不当导致的性能瓶颈。
*   <strong>陷阱</strong>：未监控后台进程资源占用。
    *   *验证*：需检查 `autovacuum`、`checkpoint` 等后台进程在计算高峰期的资源占用，必要时调整其调度策略。

## 总结与选型建议

通过上述四个维度的验证，技术团队可以清晰地评估 KES 在“库内 AI 计算”场景下的适用性：

1.  <strong>适用场景</strong>：
    *   需要<strong>数据不出库</strong>的语义检索与轻量级 AI 推理（利用 KES Vector 与 ONNX 引擎）。
    *   涉及复杂业务逻辑、定时任务与自动化计算（利用 PL/SQL 与调度器）。
    *   对数据一致性、事务 ACID 有极高要求的混合负载场景。
2.  <strong>不适用场景</strong>：
    *   需要<strong>大模型训练</strong>或<strong>LLM 原生推理</strong>的场景（需通过外部模型服务接入）。
    *   需要<strong>图计算</strong>（第六模，尚未交付）的场景。
    *   对向量检索延迟要求达到<strong>亚毫秒级</strong>且数据规模远超 1 亿的场景（建议配合专用向量库）。

<strong>选型建议：</strong>

在 PoC 阶段，建议优先验证<strong>向量检索性能</strong>与<strong>ONNX 推理准确性</strong>，这两项是区分 KES 与其他数据库在 AI 计算能力上的关键指标。同时，务必进行<strong>资源隔离测试</strong>，确保计算任务不会破坏数据库的稳定性。

> <strong>内链参考</strong>：
> - [KES 向量检索性能实测报告](https://help.kingbase.com.cn/v9/admin/reference/ref-vector/vector-index.html)
> - [KES 库内 ONNX 推理引擎配置指南](https://help.kingbase.com.cn/v9/admin/reference/ref-ai/onnx-inference.html)

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
