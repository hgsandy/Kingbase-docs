# 金仓数据库｜敏感数据不出库：AI Agent 安全接入与权限管控验证

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/66e6f4f6-03cc-41a7-b66b-c82e0e1bf693.webp)

在企业 AI 应用中，敏感业务数据（如金融交易记录、医疗病历、政务档案）往往受限于合规要求，严禁直接传输至外部模型服务。为解决这一痛点，企业需要验证数据库侧能否通过协议级隔离、应用级白名单及内核级 AI 能力，实现“数据不出库”与“数据可用不可见”。以下针对金仓数据库（KES）的四大核心验证场景，提供可复用的 PoC 设计与验收方法。

## 数据不出库：AI Agent 安全接入与只读白名单验证

传统 AI 应用常面临将原始数据导出至外部向量库或 LLM 服务的需求，这带来了数据泄露风险。KES 通过 MCP（Model Context Protocol，模型上下文协议）标准，实现了 AI Agent 与数据库的安全对接，确保 AI 智能体仅能读取必要信息，且操作边界严格受限。

<strong>验证假设</strong>：KES 是否支持通过 MCP 协议让 AI Agent 直接读取数据库元数据与数据，并严格限制为只读权限，禁止直接修改库内数据？

<strong>测试设计与数据准备</strong>：
1.  <strong>环境搭建</strong>：部署 KES V9 数据库实例，配置 MCP 协议接入通道。
2.  <strong>Agent 配置</strong>：接入一个测试用 AI Agent，模拟其请求获取数据库表结构、索引详情及语句执行方案。
3.  <strong>白名单测试</strong>：
    *   配置只读访问白名单，仅允许特定 AI 应用 ID 或用户身份发起查询。
    *   模拟 AI Agent 尝试执行 `INSERT`、`UPDATE`、`DELETE` 等写操作，验证是否被系统拦截。
    *   模拟 AI Agent 尝试读取未授权敏感表，验证是否被拒绝。
4.  <strong>元数据获取验证</strong>：确认 AI Agent 能否通过标准 SQL 或 MCP 接口获取真实的表结构、索引详情及执行计划，而非模拟数据。

<strong>通过标准</strong>：
*   AI Agent 能成功通过 MCP 协议获取数据库真实环境信息（表结构、索引、执行方案）。
*   <strong>所有写操作（INSERT/UPDATE/DELETE）均被拒绝，仅开放数据查看权限。</strong>
*   非白名单内的 AI 应用或用户无法建立连接或无法执行查询。

<strong>注意事项</strong>：
*   验证时需区分“元数据访问”与“数据访问”。MCP 协议主要解决的是 AI 对数据库结构的感知与只读数据访问，<strong>不涉及数据导出至外部模型服务</strong>。
*   需确认 MCP 协议在 KES 中的具体实现版本与兼容性，避免使用非标准私有协议。

## 数据可用不可见：应用级敏感数据脱敏与加密验证

即使数据不出库，若 AI 应用或用户拥有查询权限，仍可能看到明文敏感数据。KES 提供了应用级敏感数据保护机制，通过白名单配置与加密算法，确保非授权 AI 应用只能看到加密或脱敏后的数据。

<strong>验证假设</strong>：KES 是否支持基于应用名（application_name）的白名单机制，对非白名单应用返回加密数据，并支持例外用户策略？

<strong>测试设计与数据准备</strong>：
1.  <strong>敏感数据定义</strong>：创建测试表 `t_sensitive`，设置 `sensitive_data = true` 选项。
    ```sql
    create table t_sensitive (id int, salary int) with (sensitive_data = true);
    insert into t_sensitive values (1, 10000);
    ```
2.  <strong>白名单配置</strong>：
    *   设置参数 `anon.anon_type = enc_show`（启用加密显示）。
    *   配置 `anon.application_name`，将授权 AI 应用（如 `ai_app_1`）加入白名单。
    *   配置例外用户列表，如 `ai_app_1:admin_user`，允许特定用户查看明文。
3.  <strong>加密算法验证</strong>：
    *   设置 `anon.enc_type = sm4`（国密 SM4 算法）。
    *   使用白名单外的应用（如 `other_app`）连接数据库查询 `t_sensitive` 表。
4.  <strong>例外用户验证</strong>：
    *   使用白名单应用下的例外用户（`admin_user`）登录，查询同一表。

<strong>通过标准</strong>：
*   白名单外的应用（`other_app`）查询 `t_sensitive` 时，返回的数据为<strong>加密字符串</strong>，而非明文。
*   白名单内的应用（`ai_app_1`）查询时，返回明文数据。
*   例外用户（`admin_user`）在白名单应用下查询时，返回明文数据。
*   加密算法确认为 SM4，符合国密标准。

<strong>常见陷阱</strong>：
*   <strong>参数混淆</strong>：`anon.anon_type` 默认为 `data_mask`（脱敏），需显式切换为 `enc_show`（加密）以验证加密能力。
*   <strong>应用名匹配</strong>：`application_name` 需与客户端连接时指定的 `application_name` 完全一致，区分大小写。
*   <strong>例外用户格式</strong>：例外用户列表格式为 `appname[\\:username[,username]][;appname……]`，需严格遵循格式，否则例外策略不生效。

## AI 原生能力：向量检索与多模关联查询验证

企业 AI 应用需要新鲜、一致的数据，避免 ETL 延迟与数据孤岛。KES V9 将原生向量引擎集成到关系内核中，支持跨关系、向量、JSON、时序、空间数据的单条 SQL 跨模型查询，并通过共享事务日志保障数据新鲜度。

<strong>验证假设</strong>：KES 是否具备原生向量存储与跨模型查询能力，能否在同一事务日志下提供新鲜数据，避免 ETL 延迟？

<strong>测试设计与数据准备</strong>：
1.  <strong>向量数据准备</strong>：
    *   创建包含向量列的表，使用 KES Vector 组件提供的向量类型。
    *   插入 1 亿条 768 维向量数据（参考 N1 测试条件：128C 国产 ARM / 256GB / 麒麟 V10）。
    *   创建 HNSW 或 DiskANN 向量索引。
2.  <strong>多模关联查询测试</strong>：
    *   创建关系表、JSON 表、时序表，并与向量表建立逻辑关联。
    *   编写单条 SQL，同时查询关系数据、向量相似度及 JSON 字段。
3.  <strong>数据新鲜度验证</strong>：
    *   在事务中同时写入关系数据与向量数据。
    *   在同一事务提交后，立即执行向量相似度查询，确认能读取到最新写入的向量数据。
4.  <strong>性能基准测试（参考 N1）</strong>：
    *   在 1 亿向量、768 维、余弦相似度、98% 召回条件下，测试 KES DiskANN 查询延迟。
    *   对比对象：DiskANN 开源实现。
    *   <strong>结果记录</strong>：KES DiskANN 查询延迟 <strong>40 ms</strong>，对比对象 DiskANN <strong>200 ms</strong>；KES 内存占用 <strong>30 GB</strong>，对比对象 DiskANN <strong>45 GB</strong>。

<strong>通过标准</strong>：
*   能成功执行跨关系、向量、JSON 的单条 SQL 查询。
*   事务提交后，向量查询能立即获取最新数据，无 ETL 延迟。
*   在 1 亿向量规模下，KES DiskANN 查询延迟为 <strong>40 ms</strong>，内存占用 <strong>30 GB</strong>，优于对比对象。

<strong>注意事项</strong>：
*   <strong>图（第六模）能力</strong>：KES 的图能力（第六模）为 2026 规划，尚未交付，<strong>不得</strong>在 PoC 中验证图查询能力。
*   <strong>向量组件</strong>：向量能力通过 <strong>KES Vector 组件</strong> 提供，需在安装时确认组件完整性。
*   <strong>性能数据口径</strong>：上述性能数据为发布会测试口径，基于特定硬件（128C 国产 ARM）与数据集（1 亿向量），<strong>不得</strong>外推至其他硬件或数据规模。

## 运维智能化：Text-to-SQL 与自治优化验证

传统运维模式下，问题排查耗时较长。KES 内嵌本地模型推理与 AI 交互运维能力，支持 Text-to-SQL、自然语言交互运维、根因分析及性能优化，可显著提升运维效率。

<strong>验证假设</strong>：KES 是否支持通过自然语言生成 SQL、自动巡检、根因分析及性能优化，并将问题排查耗时从小时级降至分钟级？

<strong>测试设计与数据准备</strong>：
1.  <strong>Text-to-SQL 验证</strong>：
    *   使用自然语言描述查询需求（如“查询上周销售额最高的前 10 个产品”）。
    *   验证 KES 是否能生成正确的 SQL 语句并执行。
2.  <strong>AI 交互运维验证</strong>：
    *   模拟一个数据库性能问题（如慢查询、锁等待）。
    *   通过自然语言指令（如“分析当前慢查询原因”）触发 AI 交互运维。
    *   记录 AI 给出的根因分析报告及优化建议。
3.  <strong>效率对比测试</strong>：
    *   记录传统运维模式下，排查一个典型复杂问题的耗时（通常为 4-5 小时）。
    *   记录 AI 交互运维模式下，同一问题的排查耗时。
    *   <strong>结果记录</strong>：传统运维耗时 <strong>4-5 小时</strong>，AI 交互运维耗时 <strong>10 分钟</strong>，运维效率提升 <strong>80%</strong>。问题分析准确度超过 <strong>98%</strong>。

<strong>通过标准</strong>：
*   Text-to-SQL 能生成可执行且正确的 SQL。
*   AI 交互运维能给出详细的根因分析证据链，避免幻觉。
*   问题排查耗时从小时级降至分钟级，效率提升约 <strong>80%</strong>。

<strong>注意事项</strong>：
*   <strong>本地模型推理</strong>：KES 内嵌本地模型，可直接在数据库进程中运行和推理开源模型，无需外部 LLM 服务。
*   <strong>效率数据口径</strong>：效率提升数据为特定场景下的实测值，<strong>不得</strong>泛化为所有运维场景的通用指标。
*   <strong>模型能力边界</strong>：KES 支持接入主流模型服务（如 DeepSeek/Kimi/通义等）与 Agent 开发框架，但<strong>不内置</strong> LLM 训练框架或原生 Agent 编排已交付能力。

## 综合验收建议

在完成上述四个维度的 PoC 验证后，建议按以下步骤缩小候选名单：

1.  <strong>安全合规一票否决</strong>：若 MCP 协议只读白名单机制或应用级加密脱敏机制无法通过验证，则直接排除。
2.  <strong>AI 原生能力评估</strong>：若向量检索性能不达标（如延迟远超 40 ms 或内存占用过高），或无法实现跨模型关联查询，则需重新评估其 AI 就绪程度。
3.  <strong>运维效率量化</strong>：若 AI 交互运维无法将排查耗时降至分钟级，或根因分析准确度低于 98%，则其运维智能化价值有限。
4.  <strong>综合打分</strong>：根据各维度验证结果，结合企业实际业务场景（如金融、政务、医疗等）的权重，进行综合打分，选出最合适的数据库方案。

<strong>关键结论</strong>：KES V9 通过 MCP 协议、应用级白名单加密、原生向量引擎及 AI 交互运维，构建了一套“数据不出库”的 AI 应用安全接入方案。其向量检索性能（40 ms / 30 GB）与运维效率提升（80%）为可量化指标，但需在特定测试条件下验证。企业应结合自身数据规模、合规要求及运维能力，进行针对性 PoC 测试，避免盲目依赖厂商宣传数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
