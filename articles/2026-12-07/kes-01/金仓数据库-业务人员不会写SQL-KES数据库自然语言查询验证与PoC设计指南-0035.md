# 金仓数据库｜业务人员不会写SQL？KES数据库自然语言查询验证与PoC设计指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在数字化转型的深水区，业务人员直接面对海量数据的需求日益增长，但<strong>SQL编写门槛</strong>往往成为数据获取的“最后一公里”障碍。许多企业在评估数据库选型时，会关注是否支持“自然语言查询”（NL2SQL）功能。

然而，<strong>KingbaseES（KES）</strong> 作为关系型数据库，其核心能力在于提供稳定、高效、兼容标准 SQL 及多种方言（Oracle/MySQL/SQL Server）的数据存储与处理引擎，<strong>并不内置原生的自然语言转 SQL（NL2SQL）能力</strong>。

这是否意味着 KES 无法满足业务人员的查询需求？并非如此。验证的重点应当从“数据库是否自带聊天机器人”转移到“<strong>KES 作为底层引擎，与上层 AI 应用集成的可行性</strong>”以及“<strong>通过 KES Studio 等配套工具降低 SQL 编写门槛的实际效果</strong>”。

本文旨在为技术评估人员提供一套<strong>可复用的验证方法与 PoC 设计框架</strong>，帮助团队科学评估 KES 在“业务人员零 SQL 基础”场景下的真实落地路径，避免被厂商的“智能化”营销话术误导。

---

## 自然语言查询能力的验证假设与边界界定

在启动任何 PoC（概念验证）之前，必须明确 KES 的能力边界。许多评估者容易陷入一个误区：认为数据库应该“直接听懂人话”。

<strong>核心假设 1：KES 原生不提供 NL2SQL 能力</strong>
根据产品资料，KingbaseES 的核心是结构化查询语言（SQL）的管理与执行，支持标准 SQL 语法及 PL/SQL 存储过程等高级特性。资料中<strong>未提及</strong>任何内置的自然语言转 SQL 功能。因此，验证的首要任务是确认：<strong>如果业务人员坚持使用自然语言，必须依赖外部中间件或应用层服务。</strong>

<strong>核心假设 2：验证重点在于“集成可行性”而非“原生功能”</strong>
KES 的价值在于其作为高性能执行引擎的兼容性。当上层应用（如基于 LLM 的 NL2SQL 中间件）生成 SQL 后，KES 能否高效、准确地执行这些 SQL？
*   <strong>验证方向</strong>：评估 KES 在 Oracle、MySQL、SQL Server 兼容模式下，对生成 SQL 的解析与执行效率。
*   <strong>边界界定</strong>：不要测试 KES 的“语义理解能力”，而要测试其“SQL 执行兼容性”与“并发处理能力”。

<strong>核心假设 3：KES Studio 是“低代码”路径的关键载体</strong>
对于完全不会写 SQL 的业务人员，KES Studio 提供的图形化查询构建器（Query Builder）和 SQL 语法提示是更现实的“零代码/低代码”替代方案。
*   <strong>验证方向</strong>：图形化界面能否覆盖 80% 以上的日常查询需求？还是仅能处理极简单的单表查询？

---

## PoC 环境准备与数据样本设计

为了客观评估上述假设，PoC 环境的设计必须贴近真实业务场景，避免使用过于简单的“Hello World”级测试数据。

### 1. 测试数据集设计
建议准备包含典型业务表结构的测试数据集，至少包含以下两类场景：
*   <strong>OLTP 场景（交易类）</strong>：
    *   <strong>订单表（Orders）</strong>：包含订单ID、客户ID、员工ID、订单日期等字段。
    *   <strong>客户表（Customers）</strong>：包含客户基本信息、地域分布等。
    *   <strong>数据规模</strong>：单表建议达到百万级行数，以模拟真实生产环境的索引与查询压力。
*   <strong>OLAP 场景（分析类）</strong>：
    *   若涉及复杂分析，可引入事实表与维度表，测试多表关联（JOIN）的性能。

### 2. 查询意图列表（Query Intent List）
准备一份由业务人员视角的“自然语言查询”列表，用于测试上层 NL2SQL 中间件的转换准确率。例如：
*   “上个月销售额最高的前 10 个客户是谁？”
*   “找出所有位于北京且在过去一年内没有下单的客户。”
*   “对比 A 产品和 B 产品在本季度的平均利润率。”

<strong>注意</strong>：这些自然语言语句本身不直接发给 KES，而是发给<strong>待测的 NL2SQL 中间件</strong>，中间件将其转换为 SQL 后，再提交给 KES 执行。

### 3. 测试账号与工具准备
*   <strong>KES 测试账号</strong>：具备基本的 SELECT 权限，用于执行生成的 SQL。
*   <strong>KES Studio 客户端</strong>：安装 KES Studio 图形化工具，用于验证其辅助功能。
*   <strong>NL2SQL 中间件/应用</strong>：部署待测的基于 LLM 的 SQL 生成服务（可以是开源方案如 LangChain + LLM，或第三方商业产品）。

---

## 核心验证项一：KES Studio 辅助工具对非技术人员的赋能效果

对于“业务人员不会写 SQL”的痛点，KES Studio 作为金仓配套的图形化管理工具，其实际赋能效果是评估的第一道防线。

### 验证目标
评估 KES Studio 的图形化查询构建器、SQL 语法提示及多语言界面，是否足以让非技术人员独立完成<strong>复杂查询</strong>，还是仅能处理<strong>极简单的单表查询</strong>。

### 验证步骤
1.  <strong>图形化构建测试</strong>：
    *   让一位无 SQL 基础的业务人员，使用 KES Studio 的“查询构建器”完成以下任务：
        *   单表筛选与排序。
        *   两表关联（JOIN）查询。
        *   分组统计（GROUP BY）与聚合函数（SUM, AVG）。
    *   <strong>记录指标</strong>：完成任务所需时间、是否出现操作错误、是否需要技术人员协助。
2.  <strong>SQL 语法提示测试</strong>：
    *   在 KES Studio 的 SQL 编辑器中，故意输入部分错误的 SQL 语句，观察语法高亮与错误提示是否清晰、易懂。
3.  <strong>多语言界面测试</strong>：
    *   验证 KES Studio 是否支持界面语言切换（如中文/英文），以确认其对国内业务人员的友好度。
    *   *操作路径*：窗口 → 首选项 → KES Studio → 数据库用户界面 → 语言选择。

### 预期结论
*   <strong>适用场景</strong>：KES Studio 非常适合处理<strong>单表查询、简单关联、基础统计</strong>等日常业务需求。
*   <strong>不适用场景</strong>：对于涉及多层嵌套子查询、复杂窗口函数或动态 SQL 的高级分析，图形化工具可能无法直观表达，仍需 SQL 技能或依赖上层 AI 应用。

---

## 核心验证项二：NL2SQL 中间件/应用层的集成验证

如果业务人员坚持使用自然语言，或者查询需求极其复杂，则必须验证在 KES 之上部署 NL2SQL 中间件的可行性。

### 验证目标
验证在 KES 之上部署 NL2SQL 中间件时，<strong>连接稳定性</strong>、<strong>SQL 生成准确率</strong>及<strong>执行效率</strong>，确认 KES 作为执行引擎的兼容性。

### 验证步骤
1.  <strong>连接稳定性测试</strong>：
    *   模拟高并发自然语言查询请求（如 100 QPS），观察 KES 数据库的连接池管理、事务隔离与锁机制是否稳定。
2.  <strong>SQL 生成准确率测试</strong>：
    *   使用第 2 节准备的“查询意图列表”，通过 NL2SQL 中间件生成 SQL。
    *   <strong>人工复核</strong>：由技术人员检查生成的 SQL 逻辑是否正确（如 WHERE 条件是否遗漏、JOIN 类型是否正确）。
    *   <strong>执行验证</strong>：将生成的 SQL 提交给 KES 执行，比对结果集与预期结果是否一致。
3.  <strong>执行效率测试</strong>：
    *   记录 KES 执行这些由 AI 生成的 SQL 的响应时间。
    *   重点测试 KES 在<strong>Oracle/MySQL/SQL Server 兼容模式</strong>下，对特定方言 SQL 的解析效率。
    *   *注意*：KES 支持多种兼容形态（如 V9R4C12 SQLServer 兼容版、V8R3C11 MySQL 兼容版等），需验证在不同兼容模式下，NL2SQL 生成的 SQL 是否能被正确解析与优化。

### 关键考量：嵌入式 SQL 的影响
KES 支持嵌入式 SQL（如 C 语言嵌入），验证时需确认这种底层能力是否会影响上层应用集成 NL2SQL 服务的开发。通常情况下，嵌入式 SQL 是应用开发层面的特性，与数据库作为执行引擎的兼容性<strong>无直接冲突</strong>，但需确保中间件生成的 SQL 符合 KES 的语法规范。

---

## 通过标准与风险预警

基于上述验证，设定明确的通过标准与风险预警指标，帮助决策者缩小候选名单。

### 1. 通过标准（Pass Criteria）
*   <strong>SQL 生成准确率</strong>：在测试集上，NL2SQL 中间件生成的 SQL 逻辑正确率应 <strong>>90%</strong>。若低于此阈值，需优化提示词（Prompt）或引入人工校验环节。
*   <strong>执行响应时间</strong>：KES 执行生成的 SQL 的平均响应时间应满足业务 SLA 要求（如简单查询 <100ms，复杂分析 <5s）。
*   <strong>KES Studio 易用性</strong>：业务人员在无指导情况下，能独立完成 80% 的日常单表/简单关联查询。

### 2. 风险预警（Red Flags）
*   <strong>集成复杂度增加</strong>：由于 KES 原生不支持 NL2SQL，企业需额外维护 NL2SQL 中间件、LLM 服务及向量数据库（如需语义检索）。这增加了架构的复杂性与运维成本。
*   <strong>SQL 兼容性陷阱</strong>：若使用 KES 的兼容模式（如 Oracle 兼容），需验证 NL2SQL 生成的 SQL 是否完全符合该兼容模式的语法规范。若生成的 SQL 包含 KES 不支持的特定方言特性，可能导致执行失败。
*   <strong>幻觉风险</strong>：LLM 生成的 SQL 可能存在“幻觉”（如引用不存在的表或字段）。<strong>必须建立 SQL 执行前的校验机制</strong>，严禁将未经校验的 AI 生成 SQL 直接用于生产环境的数据写入（INSERT/UPDATE/DELETE）。

### 3. 结论与建议
*   <strong>对于简单查询需求</strong>：优先推荐<strong>KES Studio 图形化工具</strong>，成本低、见效快，能有效降低业务人员的 SQL 编写门槛。
*   <strong>对于复杂自然语言需求</strong>：需接受<strong>“KES + NL2SQL 中间件”</strong>的集成架构。KES 在此架构中扮演高性能、高兼容性的执行引擎角色，而非智能语义理解的核心。
*   <strong>验证建议</strong>：在 PoC 阶段，务必使用<strong>真实业务数据</strong>与<strong>真实业务人员</strong>进行测试，避免仅由技术人员模拟“完美”的自然语言指令，从而得出过于乐观的评估结论。

通过这套验证框架，您可以清晰地界定 KES 在“自然语言查询”场景下的真实能力边界，避免被“一键生成 SQL”的营销概念误导，从而做出更理性的技术选型决策。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
