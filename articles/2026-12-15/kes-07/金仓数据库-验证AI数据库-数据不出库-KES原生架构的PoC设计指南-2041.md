# 金仓数据库｜验证AI数据库“数据不出库”：KES原生架构的PoC设计指南

在构建企业级AI应用时，“数据不出库”不仅是合规要求，更是架构设计的核心原则。传统模式下，AI模型往往需要将数据导出至外部向量库或训练集群，这不仅增加了数据泄露的风险，还导致了数据一致性与实时性的断裂。

对于金仓数据库（KingbaseES，简称KES）而言，实现“数据不出库”的关键在于<strong>将AI能力原生嵌入数据库内核</strong>，而非依赖外部数据搬运。本文将基于验证方法与PoC设计文体，提供一套可复用的评估框架，帮助技术负责人验证KES在向量检索、Agent安全访问及实时性保障方面的实际能力。

## 数据不出库的验证假设与边界

在开始技术验证前，必须明确“数据不出库”的具体技术含义，避免概念混淆。

<strong>验证假设：</strong>
1.  <strong>向量检索不出库</strong>：用户查询语义时，向量相似度计算在数据库内核内完成，无需将向量数据导出至外部向量数据库。
2.  <strong>模型训练不出库</strong>：预训练模型的推理（Inference）在数据库内部完成，原始敏感数据无需离开数据库实例。
3.  <strong>边界界定</strong>：“数据不出库”指的是<strong>原始业务数据</strong>不导出。元数据（Metadata）、模型参数（Model Parameters）及经过脱敏/聚合后的计算结果可以在安全策略允许下流出，但这不属于“原始数据泄露”。

<strong>为什么重要：</strong>
如果边界不清，PoC测试可能误将“模型参数同步”或“日志审计数据导出”判定为违规，导致误判架构安全性。

<strong>怎么验证：</strong>
-   检查数据流向图：确认向量数据是否仅在内部存储中流转。
-   检查网络抓包：确认在向量检索请求期间，数据库服务器是否向外部向量库IP发送了原始行数据。

<strong>常见陷阱：</strong>
-   混淆“模型导出”与“数据导出”：将模型文件的加载误认为是数据外流。
-   忽略中间件缓存：某些Agent框架可能在本地缓存向量，需验证缓存是否持久化到外部存储。

<strong>权重建议：</strong> 高（基础架构安全的核心）

## AI能力原生嵌入的架构验证

KES V9 通过<strong>原生向量引擎</strong>提供向量类型、向量索引（HNSW/IVFFlat/DiskANN）与相似度检索，并通过内置AI推理引擎支持预训练模型推理。验证的核心是确认这些能力是否真正“内置”，而非通过外部插件调用。

<strong>验证假设：</strong>
-   KES 的关系内核中直接集成了向量计算引擎，无需启动独立的向量服务进程。
-   多模态数据（关系、向量、文档、时序、空间）在统一存储引擎中混合访问，消除跨库集成延迟。

<strong>测试设计与数据准备：</strong>
1.  <strong>环境准备</strong>：部署 KES V9 集群，确保已启用向量插件。
2.  <strong>数据加载</strong>：插入 1 亿条、768 维的向量数据（模拟真实业务向量）。
3.  <strong>索引构建</strong>：使用 `HNSW` 或 `DiskANN` 索引构建命令，观察构建过程是否依赖外部存储。
4.  <strong>查询测试</strong>：执行向量相似度检索 SQL，监控数据库内部 CPU/内存占用，确认计算发生在 DB 进程内。

<strong>通过标准：</strong>
-   <strong>无外部依赖</strong>：在 `netstat` 或 `lsof` 中，数据库进程未向外部向量库端口发起连接。
-   <strong>性能基准</strong>：在特定硬件环境下，KES DiskANN 查询延迟及内存占用表现优异，具体数值需结合业务场景进行POC实测。

<strong>注意事项：</strong>
-   确认向量索引类型是否与业务场景匹配（HNSW 适合高召回，DiskANN 适合大规模低延迟）。
-   验证库内推理时，模型文件是否存储在数据库可控目录，而非外部 NFS。

## AI Agent安全访问的PoC设计

AI Agent（智能体）是数据访问的新入口。传统模式下，Agent 往往拥有数据库的宽泛权限，甚至直接连接数据库执行任意 SQL。KES 基于开源 <strong>MCP（Model Context Protocol）</strong> 标准，实现了 AI 与数据库的无缝集成与安全访问。

<strong>验证假设：</strong>
-   AI Agent 通过 MCP 标准协议连接 KES，无需暴露数据库原生端口给外部 AI 服务。
-   数据库内部提供“只读安全护栏”，限制 Agent 只能获取计算所需的必要数据，无法批量导出原始敏感数据。

<strong>测试设计与数据准备：</strong>
1.  <strong>MCP 连接测试</strong>：部署支持 MCP 的 AI Agent 框架，配置连接 KES 的 MCP Server。
2.  <strong>权限隔离测试</strong>：
    -   创建测试用户，授予 `SELECT` 权限，但限制 `COPY TO` 或 `pg_dump` 等导出命令。
    -   启用行级安全（RLS）策略，确保 Agent 只能查询其授权范围内的数据。
3.  <strong>中间件检查</strong>：检查 KES 配置中是否禁用了不必要的远程文件读取函数（如 `pg_read_file`），防止通过 SQL 注入读取服务器敏感文件。

<strong>通过标准：</strong>
-   <strong>协议合规</strong>：连接日志显示使用 MCP 标准握手，而非原生 JDBC/ODBC 直连。
-   <strong>权限最小化</strong>：尝试执行批量导出命令（如 `COPY (SELECT * FROM sensitive_table) TO '/tmp/data.csv'`），系统应返回权限拒绝错误。
-   <strong>无临时文件</strong>：在数据库服务器文件系统（如 `/tmp` 或 `/var/lib/kingbase`）中，未生成包含原始业务数据的临时导出文件。

<strong>常见陷阱：</strong>
-   误将 MCP 协议配置为开放所有 IP，导致外部不可信 Agent 直接连接。
-   忽略数据库内部函数权限：即使限制了 SQL 查询，若 `COPY` 命令未禁用，仍可通过 SQL 将数据写入服务器本地文件，造成“逻辑不出库，物理已泄露”。

<strong>权重建议：</strong> 极高（直接决定 AI 应用的数据主权）

## 权限管控与只读安全护栏测试

“数据不出库”的最后一道防线是细粒度的权限控制。KES 提供列级、行级权限控制及只读安全护栏，确保 AI Agent 仅能获取计算所需的必要数据。

<strong>验证假设：</strong>
-   KES 支持基于属性的访问控制（ABAC）或行级安全（RLS），可动态过滤 AI 查询结果。
-   只读安全护栏可防止 AI Agent 执行写入或修改操作，确保数据一致性。

<strong>测试设计与数据验证：</strong>
1.  <strong>行级安全测试</strong>：
    -   创建表 `employee`，包含 `salary` 列。
    -   设置 RLS 策略：`CREATE POLICY ... USING (department = current_setting('app.department'))`。
    -   AI Agent 以不同部门身份查询，验证返回结果是否被自动过滤。
2.  <strong>列级权限测试</strong>：
    -   授予 Agent 对 `employee` 表的 `SELECT` 权限，但排除 `salary` 列。
    -   验证 Agent 查询时，`salary` 列是否返回 `NULL` 或报错。
3.  <strong>只读护栏测试</strong>：
    -   配置数据库角色为 `READONLY`。
    -   尝试执行 `INSERT`、`UPDATE`、`DELETE` 或 `DROP TABLE`，确认被拒绝。

<strong>通过标准：</strong>
-   <strong>数据隔离</strong>：不同部门 Agent 查询同一表，结果集严格隔离，无越权数据。
-   <strong>操作受限</strong>：所有非查询类 SQL 均被拒绝，日志中记录安全事件。
-   <strong>性能影响可控</strong>：启用 RLS 后，查询延迟增加在可接受范围内（需结合具体业务 SQL 验证）。

<strong>注意事项：</strong>
-   验证 RLS 策略是否在所有会话中生效（包括后台进程）。
-   检查数据库参数 `row_security` 是否设置为 `on`。

## 数据新鲜度与实时性验证

AI 应用对数据的实时性（Freshness）要求极高。传统 ETL 模式存在小时级延迟，而 KES 通过统一存储引擎，保证 AI 查询的是最新数据。

<strong>验证假设：</strong>
-   KES 支持事务型数据与向量数据的实时同步，无需离线批处理。
-   在 AI 推理过程中，数据一致性得到保证，无脏读或幻读。

<strong>测试设计与数据准备：</strong>
1.  <strong>实时写入测试</strong>：
    -   使用高并发写入工具（如 `sysbench` 或自定义脚本），向 KES 插入业务数据。
    -   同时，在另一会话中执行向量检索或 AI 推理查询。
2.  <strong>一致性验证</strong>：
    -   检查查询结果是否包含刚刚插入的数据。
    -   验证在事务提交前，查询是否阻塞或返回旧数据（取决于隔离级别）。
3.  <strong>时序数据场景</strong>（可选）：
    -   若涉及时序数据，验证采集点写入与查询的延迟。
    -   在处理大规模时序数据时，单条随机点查延迟保持在较低水平，具体数值需结合业务场景进行POC实测。

<strong>通过标准：</strong>
-   <strong>零延迟同步</strong>：业务数据写入后，AI 查询立即可见（强一致性要求下）。
-   <strong>无数据滞后</strong>：对比传统 ETL 方案，AI 决策基于的数据版本与业务系统最新状态一致。

<strong>常见陷阱：</strong>
-   混淆“最终一致性”与“强一致性”：AI 应用通常要求强一致性，需确认数据库隔离级别配置。
-   忽略向量索引更新延迟：数据写入后，向量索引可能需要短暂重建，需验证索引刷新机制。

<strong>权重建议：</strong> 高（决定 AI 决策的时效性）

## PoC通过标准与举证要求

为确保评估结果可复现、可核查，需定义明确的通过标准与举证要求。

<strong>通过标准清单：</strong>
1.  <strong>网络抓包</strong>：Wireshark 抓包显示，在向量检索或 AI 推理期间，数据库服务器 IP 未向外部向量库 IP 发送包含原始业务数据（如身份证号、金额、文本内容）的 TCP 数据包。
2.  <strong>日志审计</strong>：数据库审计日志中，无 `COPY TO`、`pg_dump`、`export` 等导出命令执行记录。
3.  <strong>性能指标</strong>：向量检索延迟、AI 推理延迟符合预期（参考 POC 实测基线）。
4.  <strong>权限验证</strong>：AI Agent 无法执行数据导出操作，行级安全策略生效。

<strong>举证要求：</strong>
-   <strong>网络抓包文件</strong>：提供 `.pcap` 文件，标注关键时间戳与数据流向。
-   <strong>数据库审计日志</strong>：导出相关时间段的审计日志，证明无导出操作。
-   <strong>PoC 测试报告</strong>：包含测试环境配置、测试脚本、执行结果截图及性能数据。
-   <strong>架构拓扑图</strong>：清晰展示 AI Agent、KES 数据库、外部向量库（如有）之间的连接关系，证明数据流路径。

<strong>注意事项：</strong>
-   举证材料需由第三方或独立测试人员生成，避免厂商自述。
-   测试环境需与生产环境配置一致（CPU、内存、网络带宽）。
-   所有性能数据需注明测试条件（数据规模、并发数、硬件配置）。

<strong>权重建议：</strong> 高（确保评估结果的可信度）

---

<strong>总结：</strong>
验证 AI 数据库“数据不出库”能力，核心在于确认 <strong>AI 能力是否原生嵌入数据库内核</strong>，以及 <strong>权限管控是否足够细粒度</strong>。KES V9 通过原生向量引擎、内置AI推理引擎及基于 MCP 标准的 Agent 集成，提供了“数据不出库”的技术基础。

在实际 PoC 中，建议重点验证 <strong>网络数据流向</strong> 与 <strong>权限最小化原则</strong>。对于向量检索性能，可参考 POC 实测基线作为参考，但需结合具体业务场景进行实测。对于时序数据场景，可参考 POC 实测基线作为参考。

<strong>最终建议：</strong>
-   <strong>适用场景</strong>：对数据安全要求极高、需要实时 AI 决策、希望简化架构（消除外部向量库）的企业。
-   <strong>不适用场景</strong>：已有成熟外部向量库生态、且对向量检索性能有极致要求（远超 KES 能力边界）的场景，建议评估是否需要补充专用向量库。

通过上述 PoC 设计，技术团队可客观评估 KES 在“数据不出库”方面的实际能力，为选型提供可靠依据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
