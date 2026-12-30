# 金仓数据库（KingbaseES）细粒度审计（FGA）配置与实施指南

金仓数据库（KingbaseES）的细粒度审计（FGA）通过 `DBMS_FGA` 包实现，其核心机制是在 SQL 执行前动态注册策略，并在满足特定条件时自动将审计记录写入系统表 `sys_fga_audit_trail`。配置 FGA 的关键在于准确定义策略名称、关联对象、审计条件及审计列，实施步骤包括创建策略、启用策略、验证审计日志生成及定期清理归档。该功能适用于金融、政务等高合规要求场景，旨在满足等保三级及以上对数据访问行为的精细化追溯需求。

## 技术机制与原理

金仓数据库的细粒度审计不同于传统的语句级或对象级审计，它允许 DBA 针对特定列或特定行进行监控。其底层依赖于数据库的触发器机制和内部审计框架。当客户端发起 SQL 请求时，金仓数据库会检查是否存在与该 SQL 模式匹配的活动 FGA 策略。如果匹配成功，且满足策略中定义的 `audit_condition`（如 `sal > 10000`），数据库不仅记录审计日志，还可以根据配置决定是否返回结果集。

审计日志默认存储在系统表 `sys_fga_audit_trail` 中，该表包含会话 ID、用户 ID、对象所有者、对象名称、SQL 文本、SQL 绑定变量、审计时间戳以及是否成功执行等关键字段。这种机制的优势在于无需修改应用代码即可实现透明审计，且性能开销相对可控，因为审计逻辑仅在命中策略时触发。需要注意的是，FGA 主要监控 `SELECT`、`INSERT`、`UPDATE` 和 `DELETE` 操作，对于 `DDL` 操作通常由对象审计（Standard Auditing）覆盖，二者结合可构成完整的审计体系。

## 配置实施步骤

配置 FGA 主要分为策略定义、启用与监控三个阶段。首先，需使用具有 `SYSDBA` 或 `AUDIT_ADMIN` 权限的用户登录数据库。

第一步是创建审计策略。使用 `DBMS_FGA.ADD_POLICY` 过程。例如，若要审计 `hr` 模式下 `employees` 表中 `salary` 列的查询，且仅当 `salary` 大于 5000 时记录日志，SQL 如下：

```sql
EXEC DBMS_FGA.ADD_POLICY(
    object_schema    => 'hr',
    object_name      => 'employees',
    policy_name      => 'high_salary_audit',
    audit_condition  => 'salary > 5000',
    audit_column     => 'salary',
    handler_schema   => NULL,
    handler_module   => NULL,
    enable           => TRUE,
    statement_types  => 'SELECT'
);
```

参数解析：`object_schema` 和 `object_name` 指定目标表；`policy_name` 为策略唯一标识；`audit_condition` 是可选的布尔表达式，用于过滤审计记录；`audit_column` 指定监控的具体列，若为空则监控所有列；`statement_types` 定义监控的操作类型。

第二步是验证策略状态。查询 `sys_audit_policies` 视图，确认 `enabled` 字段为 `TRUE`。

```sql
SELECT policy_name, enabled FROM sys_audit_policies WHERE policy_name = 'high_salary_audit';
```

第三步是执行测试查询。以 `hr` 用户身份执行 `SELECT salary FROM hr.employees WHERE employee_id = 101;`。若该员工薪资大于 5000，审计记录将生成。

## 验证与验收方法

验收 FGA 配置是否生效，需通过“正向验证”和“反向验证”两个维度进行。

正向验证：执行命中 `audit_condition` 的 SQL。例如，查询薪资为 8000 的记录。随后查询 `sys_fga_audit_trail` 表：

```sql
SELECT db_user, sql_text, timestamp FROM sys_fga_audit_trail
WHERE sql_text LIKE '%employees%' AND timestamp > SYSDATE - 1/1440;
```

若返回记录，且 `sql_text` 包含完整的 SQL 语句及绑定变量值（如有），则配置成功。注意，`sys_fga_audit_trail` 是全局视图，所有用户创建的 FGA 记录均可见，便于集中审计。

反向验证：执行未命中条件的 SQL。例如，查询薪资为 3000 的记录。再次查询审计表，应无新增记录。这证明 `audit_condition` 过滤逻辑正常工作，避免了无效数据的审计风暴。

性能验收：在高并发场景下，需监控 `sys_fga_audit_trail` 表的写入延迟。若审计导致查询响应时间显著增加（如超过 10%），需评估是否优化 `audit_condition` 的复杂度，或考虑将高频审计策略拆分。

## 运维管理与风险提示

FGA 配置完成后，运维重点在于日志管理和策略生命周期管理。

日志管理：`sys_fga_audit_trail` 会持续增长。建议配置定期归档任务，将历史数据迁移至归档表，并删除原表记录。可使用 `DBMS_FGA.DROP_POLICY` 删除不再需要的策略，释放内存开销。

```sql
EXEC DBMS_FGA.DROP_POLICY(object_schema => 'hr', object_name => 'employees', policy_name => 'high_salary_audit');
```

风险提示：
1. **性能影响**：复杂的 `audit_condition`（如包含子查询或函数调用）会显著降低查询性能。应避免在 `audit_condition` 中使用非确定性函数。
2. **审计盲区**：FGA 不审计 `DDL` 操作。若需审计表结构变更，必须配合 `AUDIT TABLE` 语句使用。
3. **权限隔离**：默认情况下，只有 `SYSDBA` 或拥有 `AUDIT_ADMIN` 角色的用户能查看 `sys_fga_audit_trail`。普通用户即使被审计，也无法查看其他用户的审计日志，这符合最小权限原则。
4. **绑定变量**：若 SQL 使用绑定变量，审计日志中会记录变量的实际值。确保审计日志的存储空间足够，且日志传输通道安全，防止敏感数据泄露。

通过上述配置与运维，金仓数据库（KingbaseES）可实现满足合规要求的精细化数据访问审计。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
