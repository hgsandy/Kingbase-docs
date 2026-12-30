# 金仓数据库｜业务人员自然语言查询企业数据：KES PoC 验证与架构设计

业务人员直接通过自然语言查询企业数据，本质上是希望降低数据获取门槛。但需要明确的是，<strong>KingbaseES（KES）作为关系型数据库，其核心能力在于 SQL 处理，而非自然语言理解</strong>。因此，业务人员无法直接在数据库内核中输入自然语言并获取结果。要实现这一目标，必须依赖外部组件（如 KES Studio、BI 工具或 AI 中间件）构建“自然语言转 SQL”的转换链路。

本文旨在为技术评估人员提供一套可复用的 PoC（概念验证）框架，帮助验证通过 KES 及其周边生态实现自然语言查询的可行性、准确性及性能边界。

## 自然语言转 SQL 的可行性验证假设

在启动 PoC 之前，必须明确技术边界，避免将“数据库能力”与“应用层能力”混淆。

<strong>核心假设：KES 不直接解析自然语言，而是作为执行引擎。</strong>
KES 的核心职责是高效执行标准的 SQL 语句。自然语言转 SQL 的过程通常发生在数据库之上。验证的重点不应是“KES 是否听得懂人话”，而是“KES 能否准确、高效地执行由外部组件生成的 SQL”。

<strong>验证路径确认：</strong>
1.  <strong>直接路径（不可行）</strong>：在 KES 命令行或标准 SQL 客户端中输入“查询上个月销售额最高的部门”，KES 会报错，因为它只接受 SQL 语法。
2.  <strong>间接路径（可行）</strong>：
    *   <strong>KES Studio 路径</strong>：利用金仓自带的开发工具 KES Studio 中的可视化查询或辅助功能，将业务逻辑转化为 SQL。
    *   <strong>BI 工具路径</strong>：通过集成 BI 工具（如 FineBI、Tableau 等），利用其内置的自然语言查询（NLQ）插件生成 SQL，再下发给 KES 执行。
    *   <strong>AI 中间件路径</strong>：引入 LLM（大语言模型）中间件，将自然语言转换为 SQL，再发送给 KES。

<strong>验收标准：</strong>
PoC 必须证明，当外部组件生成 SQL 后，KES 能够正确解析、优化并返回结果，且结果与业务预期一致。

## 验证场景与数据准备

为了验证语义解析的准确性，需要设计包含业务术语与 SQL 映射关系的测试数据集。数据准备应覆盖常见业务场景，确保测试具有代表性。

<strong>测试数据集设计：</strong>

| 业务术语 | 对应 SQL 逻辑 | 测试目的 |
| :--- | :--- | :--- |
| “上个月销售额” | `SELECT SUM(amount) FROM orders WHERE order_date BETWEEN '2023-09-01' AND '2023-09-30'` | 验证时间范围过滤与聚合函数 |
| “销售额最高的部门” | `SELECT dept_name, SUM(amount) FROM ... GROUP BY dept_name ORDER BY SUM(amount) DESC LIMIT 1` | 验证分组、排序与限制 |
| “未下单的客户” | `SELECT * FROM customers WHERE customer_id NOT IN (SELECT customer_id FROM orders)` | 验证子查询与逻辑非 |
| “连续三个月增长” | 复杂窗口函数或自连接 | 验证高级 SQL 特性支持 |

<strong>数据规模建议：</strong>
*   <strong>基础表</strong>：客户表、订单表、部门表等，每表插入 10 万 -100 万条记录，以模拟真实业务负载。
*   <strong>复杂场景</strong>：包含多级部门树形结构（验证递归 CTE 查询）、历史数据归档（验证分区表查询）。

<strong>注意事项：</strong>
*   数据应包含典型异常值（如 NULL、重复值），以测试 SQL 转换的鲁棒性。
*   业务术语的定义必须清晰，避免歧义（例如“销售额”是指含税还是不含税？）。

## PoC 测试设计与通过标准

PoC 的核心是量化验证自然语言查询的准确率、响应时间及 SQL 转换正确性。

<strong>1. 准确率验证：</strong>
*   <strong>测试方法</strong>：准备 50-100 个典型业务查询的自然语言描述，由外部组件（BI 或 AI 中间件）转换为 SQL，执行后与预期结果比对。
*   <strong>通过标准</strong>：
    *   <strong>SQL 语法正确率</strong>：100%（任何语法错误都意味着转换失败）。
    *   <strong>结果准确率</strong>：≥ 95%。剩余误差应源于业务逻辑歧义，而非数据库执行错误。
    *   <strong>EXPLAIN 分析</strong>：检查生成的 SQL 执行计划，确保没有全表扫描等低效操作（针对大数据量表）。

<strong>2. 性能与响应时间评估：</strong>
*   <strong>测试方法</strong>：使用 `EXPLAIN ANALYZE` 记录每条 SQL 的实际执行时间。同时，记录从用户输入自然语言到最终结果展示的端到端时间。
*   <strong>通过标准</strong>：
    *   <strong>简单查询</strong>：端到端响应时间 < 1 秒。
    *   <strong>复杂聚合查询</strong>：端到端响应时间 < 5 秒。
    *   <strong>注意</strong>：响应时间不仅取决于 KES，还取决于网络延迟和中间件处理时间。PoC 应隔离 KES 的执行时间，单独评估数据库性能。

<strong>3. SQL 转换正确性验证：</strong>
*   <strong>测试方法</strong>：人工审查生成的 SQL 语句，检查是否包含不必要的子查询、低效的连接方式等。
*   <strong>通过标准</strong>：生成的 SQL 符合 KES 的最佳实践，无明显的性能陷阱。

## 技术架构与集成验证

验证 KES 与上层自然语言查询引擎的集成方案及数据链路，是确保系统可落地的关键。

<strong>典型集成架构：</strong>

```mermaid
graph LR
    User[业务人员] --> NL[Natural Language]
    NL --> LLM[LLM / AI 中间件]
    LLM --> SQL[SQL 语句]
    SQL --> KES[KingbaseES]
    KES --> Result[查询结果]
    Result --> BI[BI 工具 / KStudio]
    BI --> User
```

<strong>集成验证要点：</strong>

1.  <strong>KES Studio 集成</strong>：
    *   验证 KES Studio 是否能直接连接 KES，并支持通过可视化界面生成 SQL。
    *   检查 KES Studio 是否支持 SQL 执行计划的可视化分析，以便优化查询。

2.  <strong>BI 工具集成</strong>：
    *   验证 BI 工具是否能通过 JDBC/ODBC 连接 KES。
    *   测试 BI 工具的自然语言查询插件是否能正确生成 KES 兼容的 SQL。
    *   注意：不同 BI 工具对 KES 的兼容性可能不同，需逐一验证。

3.  <strong>AI 中间件集成</strong>：
    *   验证 LLM 中间件是否能通过 API 调用 KES。
    *   测试中间件对 KES 特有 SQL 语法（如递归 CTE、窗口函数）的支持程度。
    *   <strong>安全与权限</strong>：验证中间件生成的 SQL 是否遵循 KES 的权限管理体系。例如，普通用户不应通过自然语言查询到敏感数据。可通过 KES 的 `LOCK TABLE` 及权限控制机制进行验证。

<strong>数据链路验证：</strong>
*   确保从自然语言到 SQL，再到 KES 执行，最后返回结果的整个链路是稳定、可靠的。
*   测试在网络波动或 KES 高负载情况下的系统表现。

<strong>结论：</strong>
业务人员直接使用自然语言查询企业数据，在技术上是通过“外部组件生成 SQL + KES 执行 SQL”的架构实现的。KES 本身不提供自然语言理解能力，但作为高性能的关系型数据库，它能高效执行由外部组件生成的标准 SQL。

PoC 验证的重点应放在<strong>SQL 转换的准确性</strong>、<strong>端到端响应时间</strong>以及<strong>集成方案的稳定性</strong>上。通过合理设计测试场景和验收标准，可以有效评估该方案是否满足业务需求。

<strong>建议：</strong>
*   在 PoC 阶段，优先验证 KES 对复杂 SQL（如递归 CTE、窗口函数）的执行性能，这是业务人员自然语言查询中常见的复杂场景。
*   关注 KES 的权限控制机制，确保自然语言查询不会绕过数据安全策略。
*   对于性能敏感的场景，建议结合 `EXPLAIN ANALYZE` 对生成的 SQL 进行预优化，以避免全表扫描等低效操作。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
