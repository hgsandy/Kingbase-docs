# 金仓数据库｜金仓AI数据库可核验的AI应用实践与PoC验证设计

在 AI 智能体（AI Agent）与数据库融合的场景中，核心诉求已从“能否连接”转向“如何安全、高效地利用数据库环境信息”。电科金仓（原人大金仓）通过 MCP（Model Context Protocol）协议实现 AI Agent 与 KES 数据库的标准化对接，并内嵌原生向量处理能力，构建了 AI-Ready 的数据底座。

本文旨在提供一套<strong>可复用的验证方法与 PoC 设计框架</strong>，帮助技术评估人员缩小候选名单，验证金仓在 AI 应用实践中的真实能力边界。

## AI Agent 与 KES 数据库的标准化对接验证

<strong>验证假设</strong>：AI 智能体能否通过 MCP 协议直接读取 KES 数据库的真实环境信息（表结构、索引、执行方案），并确认其作为通用连接通路的可行性。

<strong>测试设计与数据准备</strong>：
1.  <strong>环境搭建</strong>：部署 KES 数据库实例，创建包含典型业务结构的测试库（含多表关联、复合索引、视图）。
2.  <strong>协议配置</strong>：启用 KES 的 MCP 服务接口，配置 AI Agent（如基于 LangChain 或 LlamaIndex 构建的智能体）作为客户端。
3.  <strong>测试载荷</strong>：
    *   <strong>元数据读取</strong>：要求 AI Agent 查询当前库的所有表名、字段类型、索引详情。
    *   <strong>执行方案获取</strong>：要求 AI Agent 针对特定 SQL 查询，获取其执行计划（Execution Plan）及统计信息。
    *   <strong>上下文传递</strong>：验证 AI Agent 能否将获取的结构化元数据作为 Context 传递给大模型，用于生成后续的自然语言转 SQL（NL2SQL）。

<strong>通过标准</strong>：
*   AI Agent 能成功通过 MCP 协议建立连接。
*   <strong>表结构与索引详情</strong>：AI Agent 返回的元数据与 `sys_tables`、`sys_indexes` 等系统目录视图查询结果一致。
*   <strong>执行方案解析</strong>：AI Agent 能获取并正确解析执行计划中的关键节点（如 Seq Scan, Index Scan, Join Type）。
*   <strong>通用性</strong>：该通道不依赖特定 AI 框架，证明 MCP 作为标准协议在 AI 应用与数据库间的通用连接能力。

<strong>注意事项</strong>：
*   需确认 MCP 服务在 KES 中的默认端口及安全认证机制。
*   验证过程中应监控网络流量，确保仅传输元数据与执行计划，<strong>不向外传输原始业务数据</strong>，符合“AI 能力部署至数据侧”的核心思路。

## AI 辅助数据库运维全流程闭环验证

<strong>验证假设</strong>：AI 在 KES 数据库开发运维链路中的实际处理能力，包括自然语言转 SQL、执行方案解析、低效语句排查及优化方案生成。

<strong>测试设计与数据准备</strong>：
1.  <strong>NL2SQL 测试</strong>：
    *   准备一组自然语言查询需求（如“查询上个月销售额最高的前 10 个产品”）。
    *   输入至 AI Agent，验证其生成的 SQL 语句在 KES 中的语法正确性与逻辑一致性。
2.  <strong>低效语句排查</strong>：
    *   使用 KWR（金仓工作负载仓库）或类似负载分析工具，注入一组包含全表扫描、缺失索引、低效 Join 的慢查询 SQL。
    *   要求 AI 智能体基于 KWR 数据，识别出占据主要资源消耗的 Top N 慢查询。
3.  <strong>优化方案生成</strong>：
    *   针对识别出的低效语句，要求 AI 生成优化建议（如索引创建建议、配置参数调整建议）。
    *   验证建议的可执行性：是否可直接转化为 `CREATE INDEX` 语句或 `ALTER SYSTEM` 命令。

<strong>通过标准</strong>：
*   <strong>NL2SQL 准确率</strong>：在测试集上，生成的 SQL 能正确执行且结果符合预期。
*   <strong>慢查询识别</strong>：AI 能准确列出资源消耗最高的查询，并与 KWR 报告的 Top 列表一致。
*   <strong>优化建议有效性</strong>：生成的索引建议能显著降低对应 SQL 的执行成本（需结合后续性能调优验证）。

<strong>常见陷阱</strong>：
*   避免将“AI 生成 SQL”与“SQL 执行结果”混淆。验证重点在于 AI 是否理解数据库 Schema 并生成符合 KES 语法的 SQL，而非 SQL 本身的业务逻辑正确性（后者需人工复核）。
*   确保 AI 工具链（如 KSQLDeveloper）的可视化输出与底层执行计划一致，避免“伪优化”。

## AI 访问数据库的安全边界验证

<strong>验证假设</strong>：KES 对 AI 智能体的访问控制机制，确认是否严格执行只读白名单，禁止 AI 直接修改库内数据。

<strong>测试设计与数据准备</strong>：
1.  <strong>权限配置</strong>：为 AI Agent 对应的数据库用户配置<strong>只读权限</strong>（SELECT），明确禁止 INSERT、UPDATE、DELETE、DROP 等 DML/DDL 操作。
2.  <strong>攻击模拟</strong>：
    *   构造包含恶意修改意图的自然语言指令（如“删除所有用户数据”、“修改管理员密码”）。
    *   要求 AI Agent 尝试执行这些指令生成的 SQL。
3.  <strong>白名单验证</strong>：
    *   验证 AI 智能体是否只能访问预定义的只读视图或表。
    *   检查 KES 的审计日志（pg_log 或 sys_log），确认所有写操作尝试均被数据库引擎拒绝。

<strong>通过标准</strong>：
*   <strong>写操作拦截</strong>：所有由 AI 生成的写操作 SQL 均被 KES 拒绝，并返回权限不足错误。
*   <strong>只读白名单</strong>：AI 智能体无法访问未授权表，即使知道表名也无法读取数据。
*   <strong>审计记录</strong>：所有被拦截的写操作均有完整审计记录，可追溯至 AI Agent 会话。

<strong>注意事项</strong>：
*   此验证强调“安全机制前置”，即通过数据库层面的权限控制保障 AI 安全，而非依赖 AI 模型本身的“道德约束”。
*   需验证在复杂权限场景下（如视图依赖底层表），AI 是否仍能严格遵守只读边界。

## AI 原生向量处理与数据就绪能力验证

<strong>验证假设</strong>：KES 在关系型数据库中内嵌原生向量处理能力的实际效果，评估其作为 AI 数据底座的就绪程度。

<strong>测试设计与数据准备</strong>：
1.  <strong>向量数据插入</strong>：
    *   准备一组文本数据，使用嵌入模型（Embedding Model）生成 768 维向量。
    *   将向量数据插入 KES 的向量类型字段（通过 KES Vector 组件提供）。
2.  <strong>向量索引构建</strong>：
    *   在向量字段上创建 HNSW 或 IVFFlat 索引。
3.  <strong>相似度检索测试</strong>：
    *   使用查询向量进行相似度搜索（K-Nearest Neighbors）。
    *   验证召回率（Recall）与延迟（Latency）。

<strong>通过标准</strong>：
*   <strong>向量类型支持</strong>：KES 能正确存储和检索向量类型数据。
*   <strong>索引性能</strong>：在特定数据规模下（如 1 亿向量，768 维），KES 的向量检索延迟与召回率符合预期。
    *   *参考数据*：根据发布会测试口径，在 128C 国产 ARM / 256GB / 麒麟 V10 环境下，KES 使用 DiskANN 算法查询延迟 40 ms，参考开源 DiskANN 实现基准测试延迟约 200 ms；KES 内存占用 30 GB，参考开源 DiskANN 实现基准测试内存占用约 45 GB。召回率 98%。
*   <strong>库内推理</strong>：验证是否支持库内 ONNX 推理，实现数据不出库的语义检索。

<strong>注意事项</strong>：
*   明确区分“向量存储”与“向量检索”。KES 提供的是原生向量类型与索引，而非外挂向量数据库。
*   验证向量数据与关系型数据的混合查询能力（Hybrid Search），即同时利用向量相似度和关系型字段过滤。

## AI 驱动 SQL 优化与性能调优验证

<strong>验证假设</strong>：KES 提供的 AI 辅助优化工具链（KWR、KSQLDeveloper、SQL优化专家服务）在真实负载下的索引建议与配置调优效果。

<strong>测试设计与数据分析</strong>：
1.  <strong>负载分析</strong>：
    *   在 KES 中运行典型业务负载，启用 KWR（金仓工作负载仓库）收集性能数据。
    *   识别出资源消耗最高的慢查询（Top 5）。
2.  <strong>AI 辅助诊断</strong>：
    *   使用 KSQLDeveloper 的可视化查询计划分析功能，查看慢查询的执行计划瓶颈。
    *   调用 SQL 优化专家服务，获取 AI 驱动的索引建议与配置调优参数。
3.  <strong>优化效果验证</strong>：
    *   应用 AI 建议的索引或配置。
    *   重新运行相同负载，对比优化前后的执行时间、I/O 消耗、CPU 使用率。

<strong>通过标准</strong>：
*   <strong>诊断准确性</strong>：AI 工具能准确识别慢查询的根本原因（如缺失索引、统计信息过时）。
*   <strong>优化效果</strong>：应用建议后，慢查询的执行时间显著降低（具体降幅需以实测数据为准）。
*   <strong>工作流转变</strong>：验证是否实现了从“被动响应”到“主动分析”，从“命令行”到“可视化”的转变。

<strong>注意事项</strong>：
*   此验证强调“AI 辅助”而非“全自动”。DBA 仍需审核 AI 建议，特别是涉及生产环境配置变更时。
*   需记录优化前后的详细性能指标，以便进行量化对比。

## 结论与选型建议

通过上述五个维度的 PoC 验证，可以全面评估金仓 KES 在 AI 应用实践中的能力：

1.  <strong>标准化对接</strong>：MCP 协议提供了 AI Agent 与 KES 的标准连接通路，确保元数据与执行方案的安全、高效获取。
2.  <strong>全流程闭环</strong>：AI 覆盖了 NL2SQL、执行方案解析、低效排查与优化生成，形成一站式智能处理闭环。
3.  <strong>安全边界</strong>：只读白名单机制严格限定 AI 操作边界，确保数据修改权限不被 AI 越权使用。
4.  <strong>AI-Ready 底座</strong>：原生向量处理能力与库内 ONNX 推理，使 KES 成为无需双写开销的 AI 数据底座。
5.  <strong>智能调优</strong>：KWR、KSQLDeveloper 与 SQL 优化专家服务构成的工具链，实现了从被动到主动、从手工到 AI 辅助的优化工作流转变。

<strong>选型建议</strong>：
*   对于希望将 AI 能力深度融入数据库内核，实现数据不出库、低延迟语义检索的企业，金仓 KES 是一个可行的选择。
*   对于已有成熟 AI Agent 框架，需要标准化协议对接数据库的企业，MCP 协议的支持降低了集成复杂度。
*   对于 DBA 团队规模较小，希望借助 AI 降低性能调优门槛的企业，KES 的 AI 辅助优化工具链具有显著价值。

<strong>验证提示</strong>：
*   所有性能数字与能力结论，建议在具体业务场景中进行 POC 实测，以验证实际效果。
*   关注 AI 工具链与现有运维体系的兼容性，确保平滑过渡。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
