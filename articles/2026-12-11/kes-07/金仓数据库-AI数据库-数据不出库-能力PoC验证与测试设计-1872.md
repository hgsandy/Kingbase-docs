# 金仓数据库｜AI数据库“数据不出库”能力PoC验证与测试设计

在构建“AI + 数据库”架构时，企业面临的核心挑战是<strong>数据合规与隐私保护</strong>。当 AI 应用（如大模型 Agent、智能客服）需要访问数据库中的敏感业务数据（如客户信息、交易记录）时，如果直接将原始数据导出到 AI 服务侧，不仅增加了数据泄露的风险，也往往违反《数据安全法》或行业合规要求。

“数据不出库”的核心逻辑是：<strong>原始数据留在 KingbaseES（KES）内部，仅将 AI 分析结果或脱敏后的聚合数据输出给 AI 应用。</strong>

本文将提供一套<strong>可复用的 PoC（概念验证）测试方案</strong>，帮助 DBA 和安全工程师验证 KES 是否具备满足“数据不出库”要求的权限控制、网络隔离、审计追踪与接口管控能力。

---

## 数据不出库PoC验证目标与边界

在开始测试前，必须明确验证的边界，避免将问题泛化。

<strong>验证目标</strong>：
验证在 AI 应用与 KES 数据库交互的场景中，确保<strong>原始数据不离开数据库实例</strong>，仅输出 AI 分析结果（如聚合统计、脱敏后的字段、或经存储过程封装后的结果集）。

<strong>边界界定</strong>：
1.  <strong>验证重点</strong>：在于<strong>数据库侧</strong>的数据防泄漏能力（权限、网络、审计、接口）。
2.  <strong>不验证范围</strong>：不验证 AI 模型侧的安全（如 Prompt 注入、模型训练数据泄露）。
3.  <strong>核心假设</strong>：AI 应用作为外部客户端，试图通过标准 SQL 接口或导出工具获取数据。

---

## 核心验证维度：权限控制与网络隔离

### 1. 细粒度权限控制（行级/列级）

<strong>验证假设</strong>：KES 的细粒度权限控制（如行级安全 RLS、列级权限）能否阻止非授权的 AI 应用获取全量敏感数据。

<strong>测试设计</strong>：
1.  <strong>准备数据</strong>：创建一张包含敏感字段（如 `salary`, `id_card`）的测试表 `t_employee`。
2.  <strong>配置权限</strong>：
    *   创建两个用户：`ai_app_user`（AI 应用连接用户）和 `admin_user`（管理员）。
    *   对 `ai_app_user` 授予 `t_employee` 表的 `SELECT` 权限，但<strong>不授予</strong> `id_card` 列的权限（列级控制）。
    *   配置行级安全策略（RLS），限制 `ai_app_user` 只能查询特定部门的数据。
3.  <strong>执行测试</strong>：
    *   使用 `ai_app_user` 登录，尝试执行 `SELECT * FROM t_employee;`。
    *   尝试执行 `SELECT id_card FROM t_employee;`。
4.  <strong>通过标准</strong>：
    *   全量查询应被拦截，或返回空集/脱敏数据。
    *   对敏感列的查询应返回 `permission denied` 错误。
    *   仅能查询非敏感列且符合 RLS 策略的数据。

<strong>常见陷阱</strong>：
*   仅授予了表级权限，未配置列级权限，导致 AI 应用仍可查询所有列。
*   RLS 策略配置错误，导致权限过大或过小。

### 2. 网络层面的访问控制

<strong>验证假设</strong>：KES 的网络配置（如 `sys_hba.conf`、监听地址）是否限制了外部 AI 服务的直接数据访问。

<strong>测试设计</strong>：
1.  <strong>配置网络</strong>：
    *   修改 `kingbase.conf`，设置 `listen_addresses` 为特定 IP 或 `localhost`。
    *   配置 `sys_hba.conf`，仅允许 AI 应用服务器的 IP 地址访问数据库端口。
2.  <strong>执行测试</strong>：
    *   从授权的 AI 应用服务器连接数据库，验证连接成功。
    *   从非授权的第三方服务器尝试连接数据库，验证连接被拒绝。
3.  <strong>通过标准</strong>：
    *   非授权 IP 无法建立 TCP 连接。
    *   授权 IP 可以连接，但受限于数据库内部权限。

<strong>注意事项</strong>：
*   确保测试环境与生产环境配置一致，避免因参数设置不当导致验证失败。

---

## 核心验证维度：审计追踪与异常检测

### 1. sysaudit 插件的完整性验证

<strong>验证假设</strong>：KES 的 `sysaudit` 插件是否能完整记录 AI 应用对敏感数据的访问行为（包括 `SELECT`、导出等）。

<strong>测试设计</strong>：
1.  <strong>开启审计</strong>：
    *   在 `kingbase.conf` 中配置 `shared_preload_libraries = 'sysaudit'`。
    *   使用 `ALTER SYSTEM SET sysaudit.enable = on;` 开启审计总开关。
    *   重载配置：`CALL sys_reload_conf();`。
2.  <strong>配置审计策略</strong>：
    *   配置<strong>服务器事件审计</strong>：记录登录、登出。
    *   配置<strong>语句级别审计</strong>：记录 `SELECT`、`COPY` 等语句。
    *   配置<strong>模式对象级别审计</strong>：针对 `t_employee` 表进行 `SELECT` 审计。
3.  <strong>执行测试</strong>：
    *   模拟 AI 应用执行敏感查询。
    *   检查审计日志文件（通常在 `./DATA/sys_log/` 或指定目录）。
4.  <strong>通过标准</strong>：
    *   审计日志中必须包含：操作时间、用户、操作对象（表名）、操作类型（SELECT）、结果（成功/失败）。
    *   日志记录应实时或准实时，支持事后追溯。

<strong>常见陷阱</strong>：
*   未正确加载 `sysaudit` 插件，导致审计功能未生效。
*   审计策略配置过于宽泛，导致日志量过大，影响性能；或过于严格，漏记关键操作。

### 2. 实时入侵检测

<strong>验证假设</strong>：审计日志是否支持实时入侵检测，以便在异常访问发生时及时告警。

<strong>测试设计</strong>：
1.  <strong>配置告警</strong>：
    *   配置 `sysaudit` 的告警规则，当检测到非工作时间的敏感数据访问或大量导出操作时，触发告警。
2.  <strong>执行测试</strong>：
    *   模拟非工作时间（如凌晨 2 点）的敏感数据查询。
    *   模拟短时间内大量查询同一张表。
3.  <strong>通过标准</strong>：
    *   系统应生成告警事件。
    *   审计日志中应标记这些事件为“异常”。

---

## 核心验证维度：数据导出与接口管控

### 1. 数据导出管控

<strong>验证假设</strong>：KES 对数据导出功能（如 `COPY`、导出工具）的管控机制，能否防止 AI 应用直接导出全量数据。

<strong>测试设计</strong>：
1.  <strong>配置导出权限</strong>：
    *   撤销 `ai_app_user` 对 `COPY` 命令的权限。
    *   限制 `pg_dump` 等导出工具的访问权限。
2.  <strong>执行测试</strong>：
    *   尝试使用 `COPY t_employee TO '/tmp/employee.csv';` 导出数据。
    *   尝试使用 `pg_dump` 工具导出数据库。
3.  <strong>通过标准</strong>：
    *   导出操作应被拒绝，并记录在审计日志中。
    *   仅允许通过预定义的接口（如存储过程）获取数据。

### 2. 接口封装（视图/存储过程）

<strong>验证假设</strong>：是否支持通过视图或存储过程封装 AI 查询接口，确保 AI 应用只能调用预定义的接口获取结果，无法直接访问底层表结构。

<strong>测试设计</strong>：
1.  <strong>创建封装接口</strong>：
    *   创建视图 `v_ai_report`，仅包含非敏感字段或聚合结果。
    *   创建存储过程 `sp_get_ai_result`，内部执行复杂查询并返回结果集。
2.  <strong>配置权限</strong>：
    *   撤销 `ai_app_user` 对底层表 `t_employee` 的 `SELECT` 权限。
    *   授予 `ai_app_user` 对视图 `v_ai_report` 的 `SELECT` 权限，以及对存储过程 `sp_get_ai_result` 的 `EXECUTE` 权限。
3.  <strong>执行测试</strong>：
    *   使用 `ai_app_user` 尝试直接查询 `t_employee` 表，应被拒绝。
    *   使用 `ai_app_user` 查询 `v_ai_report` 或调用 `sp_get_ai_result`，应成功返回结果。
4.  <strong>通过标准</strong>：
    *   直接访问底层表被拒绝。
    *   通过封装接口获取的数据符合“数据不出库”要求（即仅为结果集，非原始全量数据）。

<strong>注意事项</strong>：
*   确保存储过程内部逻辑安全，避免 SQL 注入。
*   视图和存储过程的设计应充分考虑性能，避免成为瓶颈。

---

## PoC测试设计与通过标准

### 测试用例清单

| 用例编号 | 测试场景 | 测试步骤 | 预期结果 | 通过标准 |
| :--- | :--- | :--- | :--- | :--- |
| TC-01 | 非授权访问 | AI 应用尝试直接查询敏感表 | 拒绝访问，返回错误 | 访问被拒绝，审计日志记录 |
| TC-02 | 敏感列访问 | AI 应用尝试查询敏感列 | 拒绝访问，返回错误 | 列级权限生效 |
| TC-03 | 数据导出 | AI 应用尝试使用 COPY 导出 | 拒绝导出，返回错误 | 导出权限被撤销，审计日志记录 |
| TC-04 | 接口调用 | AI 应用调用封装好的存储过程 | 成功返回聚合结果 | 仅返回结果集，非原始数据 |
| TC-05 | 审计完整性 | 检查审计日志 | 日志包含时间、用户、对象、操作 | 日志记录完整，无遗漏 |

### 通过标准总结

1.  <strong>非授权访问被拒绝</strong>：所有未授权的 SQL 查询、导出操作均被拦截。
2.  <strong>审计日志完整记录</strong>：所有访问行为（无论成功与否）均被 `sysaudit` 插件记录，包含必要字段。
3.  <strong>数据仅以聚合结果形式输出</strong>：AI 应用只能通过视图或存储过程获取脱敏或聚合后的数据，无法获取原始全量数据。

---

## 数据准备与注意事项

### 数据准备

1.  <strong>测试数据</strong>：准备包含敏感字段（如 `id_card`, `salary`）的测试数据，数据量建议至少 10 万条，以模拟真实场景。
2.  <strong>用户与角色</strong>：创建 `ai_app_user`、`admin_user`、`sao`（审计员）等用户，并配置相应的角色。
3.  <strong>网络环境</strong>：准备至少两台服务器，一台作为 AI 应用服务器（授权 IP），另一台作为非授权测试服务器。

### 注意事项

1.  <strong>配置一致性</strong>：确保测试环境的 `kingbase.conf`、`sys_hba.conf` 等配置文件与生产环境保持一致，避免因参数设置不当导致验证失败。
2.  <strong>性能影响</strong>：开启审计功能会对数据库性能产生一定影响，建议在 PoC 阶段评估性能损耗，并在生产环境中合理配置审计策略（如仅审计敏感操作）。
3.  <strong>版本确认</strong>：本文测试基于 <strong>KingbaseES V9系列</strong>，不同版本的功能支持可能有所差异，请以官方文档为准。
4.  <strong>安全基线</strong>：PoC 验证不仅是功能验证，也是安全基线检查。建议结合行业安全规范（如等保 2.0）进行综合评估。

通过上述 PoC 验证，企业可以确认 KES 是否具备满足“数据不出库”要求的安全能力，从而为 AI 应用的落地提供坚实的数据安全基础。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
