# 数据不出域：金仓数据库AI应用PoC验证框架

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3184a79f-a2da-4ef7-b2a6-dc0d833a3287.webp)

在金融、政务等敏感业务场景中，企业构建AI应用时面临的核心约束是<strong>数据不出域</strong>。将原始敏感数据传出数据库实例以换取外部模型服务，不仅增加合规风险，也违背了数据主权原则。

金仓数据库（KingbaseES）通过<strong>AI能力内嵌</strong>与<strong>数据隔离机制</strong>，提供了“AI能力部署至数据侧”的解决方案。本文旨在提供一套<strong>可复用的PoC验证框架</strong>，帮助技术评估人员验证金仓数据库是否能在不导出原始数据的前提下，安全、高效地支持AI应用（如Agent、RAG、Text-to-SQL）。

## 验证假设：数据不出域与AI能力内嵌的可行性

在开始测试前，需明确验证目标：确认金仓数据库能否在不将敏感数据传出数据库实例的前提下，通过内置能力或标准协议支持AI应用。

核心假设包括：
1.  <strong>安全隔离</strong>：AI Agent或外部应用访问数据时，原始敏感数据不流出，仅授权应用可见明文，其他应用（含AI Agent）仅见加密或脱敏数据。
2.  <strong>AI Ready</strong>：数据库具备“AI Ready”特性，支持在数据库进程内直接运行本地模型（如向量生成Embedding）或调用外部模型进行Text-to-SQL等处理，而非依赖外部数据导出。
3.  <strong>标准化连接</strong>：支持通过标准协议（如MCP）对接AI Agent，并具备严格的只读白名单机制，确保AI智能体仅能读取数据结构和执行查询，禁止修改数据。

## 核验维度一：数据不出域的安全隔离机制

验证在AI Agent或应用访问数据时，如何通过数据库侧能力确保原始敏感数据不流出。重点核验<strong>应用级敏感数据保护</strong>与<strong>动态脱敏</strong>功能。

### 1. 应用级敏感数据保护（白名单机制）

金仓数据库支持应用级敏感数据保护，通过配置应用白名单，控制真实数据的可见性。

*   <strong>验证方法</strong>：
    1.  创建测试表并标记为敏感数据：
        ```sql
        create table sensitive_table (id int, salary int) with (sensitive_data = true);
        ```
    2.  配置白名单参数，指定允许查看明文的应用：
        ```sql
        -- 设置会话级参数，指定应用名
        set anon.application_name = 'authorized_app;admin_user';
        ```
    3.  切换保护模式为加密显示：
        ```sql
        set anon.anon_type = 'enc_show';
        ```
    4.  使用白名单内的应用连接并查询，确认返回明文。
    5.  使用白名单外的应用（或普通用户）连接并查询同一数据，确认返回加密数据。

*   <strong>关键参数</strong>：`anon.anon_type`（枚举类型，支持 `data_mask` 或 `enc_show`）、`anon.application_name`（字符串类型，支持配置例外用户列表，格式为 `appname[:username[,username]][;appname……]`）。

*   <strong>通过标准</strong>：白名单外的应用查询敏感数据时，<strong>数据被加密或脱敏</strong>，无法获取明文；白名单内的应用可正常获取明文。

### 2. 动态数据脱敏功能

金仓数据库支持对全部用户级对象进行动态脱敏，支持SM4等算法，并支持配置例外用户/应用。

*   <strong>验证方法</strong>：
    1.  确认脱敏功能已启用：
        ```sql
        SELECT * FROM kingbase.sys_settings WHERE name LIKE '%mask%';
        ```
    2.  配置脱敏策略，指定加密算法（如SM4）及例外用户。
    3.  模拟非授权用户查询敏感字段，验证返回结果是否符合脱敏规则（如掩码、哈希等）。

*   <strong>通过标准</strong>：非授权用户查询敏感字段时，返回结果经过脱敏处理，<strong>原始数据未明文外传</strong>。

## 核验维度二：AI能力内嵌与本地推理验证

验证金仓数据库是否具备“AI Ready”特性，即是否支持在数据库进程内直接运行本地模型或调用外部模型，而非依赖外部数据导出。

### 1. 原生向量引擎与多模关联查询

金仓数据库KES V9将[原生向量引擎](https://www.kingbase.com.cn/product/details_726_371139.html)集成到关系内核中，支持跨模型（关系、向量、JSON等）单条SQL查询。

*   <strong>验证方法</strong>：
    1.  创建包含向量数据的表，并建立向量索引（如HNSW/IVFFlat/DiskANN）。
    2.  执行跨模型查询，例如将关系数据与向量相似度结合：
        ```sql
        SELECT * FROM documents
        WHERE similarity(embedding, query_vector) > 0.8
        AND category = 'finance';
        ```
    3.  验证查询结果是否同时包含关系过滤和向量相似度排序，且无需应用层拼接。

*   <strong>通过标准</strong>：支持<strong>单条SQL</strong>完成跨模型查询，向量存储与运营数据库共享同一事务日志，保障数据新鲜度，无ETL延迟。

### 2. 库内本地推理与AI应用编排

金仓数据库KES V9支持内嵌本地模型进行推理和向量生成（Embedding），支持AI应用编排及Text-to-SQL。

*   <strong>验证方法</strong>：
    1.  验证本地向量生成：调用数据库内置函数，将文本转换为向量并存储，确认计算在数据库进程内完成。
    2.  验证Text-to-SQL：通过自然语言接口输入查询意图，验证数据库是否能直接生成并执行SQL，返回结果。
    3.  验证库内ONNX推理：加载本地ONNX模型，通过数据库函数执行推理，确认无需将数据导出至外部推理服务。

*   <strong>通过标准</strong>：<strong>本地推理可用</strong>，向量生成和推理过程在数据库内部完成，<strong>无需导出原始数据</strong>。

## 核验维度三：标准化连接与只读访问控制

验证AI Agent接入数据库的标准协议支持及安全边界。重点核验是否支持通过标准化通道对接，并具备严格的只读白名单机制。

### 1. MCP协议支持与AI Agent对接

金仓数据库支持依托MCP（Model Context Protocol）标准协议，实现AI Agent直接对接数据库。

*   <strong>验证方法</strong>：
    1.  配置MCP协议连接通道。
    2.  模拟AI Agent通过MCP协议发起查询请求。
    3.  验证Agent能否获取数据表结构、索引详情及语句执行方案。

*   <strong>通过标准</strong>：AI Agent可通过<strong>标准化通道</strong>（MCP协议）获取数据库元数据及执行查询，无需自定义驱动或中间件。

### 2. 安全机制前置与只读管控

AI智能体访问采用只读访问白名单，严格限定操作边界，禁止直接修改数据。

*   <strong>验证方法</strong>：
    1.  为AI Agent账户配置只读权限（如 `SELECT` 权限）。
    2.  模拟AI Agent尝试执行 `INSERT`、`UPDATE`、`DELETE` 或 `DROP` 操作。
    3.  验证操作是否被拒绝。

*   <strong>通过标准</strong>：AI智能体<strong>仅能读取数据结构和执行查询</strong>，<strong>禁止修改数据</strong>。所有写操作被数据库拒绝，确保数据安全性。

## PoC测试设计与通过标准

提供具体的测试场景设计，以验证上述假设。

### 测试场景1：模拟AI Agent通过MCP协议发起查询，验证数据脱敏

*   <strong>测试步骤</strong>：
    1.  部署金仓数据库，配置MCP协议连接。
    2.  创建敏感数据表，标记为敏感，并配置应用级敏感数据保护白名单（不包含AI Agent应用名）。
    3.  配置AI Agent通过MCP协议连接数据库。
    4.  AI Agent发起查询请求，获取敏感字段数据。
    5.  检查返回数据是否为加密或脱敏状态。

*   <strong>通过标准</strong>：<strong>数据未明文外传</strong>，AI Agent获取的数据为脱敏或加密形式。

### 测试场景2：验证数据库内本地向量生成能力

*   <strong>测试步骤</strong>：
    1.  准备一批文本数据。
    2.  调用金仓数据库内置的向量生成函数，将文本转换为向量并存储。
    3.  验证向量生成过程是否在数据库进程内完成，无需调用外部API。
    4.  执行向量相似度检索，验证结果准确性。

*   <strong>通过标准</strong>：<strong>本地推理可用</strong>，向量生成和检索均在数据库内部完成，<strong>无需导出原始数据</strong>。

### 测试场景3：验证只读权限管控

*   <strong>测试步骤</strong>：
    1.  为AI Agent账户授予只读权限。
    2.  模拟AI Agent尝试执行写操作（如 `INSERT`）。
    3.  验证操作是否被拒绝，并检查数据库日志记录。

*   <strong>通过标准</strong>：<strong>只读策略生效</strong>，AI Agent无法执行任何写操作，确保数据安全性。

## 数据准备与注意事项

### 数据准备

1.  <strong>敏感字段表</strong>：创建包含敏感字段（如姓名、薪资、身份证号）的测试表，并标记为敏感数据。
2.  <strong>向量索引表</strong>：创建包含向量数据的表，并建立向量索引（如HNSW/IVFFlat/DiskANN）。
3.  <strong>AI Agent账户</strong>：创建用于模拟AI Agent连接的数据库账户，配置相应的权限（只读）。
4.  <strong>MCP协议配置</strong>：确保金仓数据库已配置MCP协议支持，并准备好相应的连接参数。

### 注意事项

1.  <strong>确认授权版本</strong>：验证应用级敏感数据保护、动态脱敏、向量引擎等能力，需确认金仓数据库版本已包含相应功能模块（如KES V9）。
2.  <strong>配置白名单</strong>：在验证应用级敏感数据保护时，需正确配置白名单，确保测试场景符合预期。
3.  <strong>验证性能损耗</strong>：动态脱敏和向量计算可能带来一定的性能开销，建议在PoC中验证性能损耗是否在可接受范围内。
4.  <strong>安全合规</strong>：确保PoC测试环境符合企业安全合规要求，敏感数据不得泄露。

通过上述PoC验证，企业可以评估金仓数据库在数据不出域场景下的AI应用能力，为选型提供实证依据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
