# 金仓数据库（KingbaseES）行级安全策略（RLS）实现指南

金仓数据库（KingbaseES）通过内置的行级安全（Row Level Security, RLS）机制，在数据库内核层面实现了细粒度的数据访问控制。其核心结论是：启用 RLS 后，所有对目标表的查询和修改操作（SELECT, INSERT, UPDATE, DELETE）均会强制经过策略引擎校验，只有满足预定义策略条件的行才会被返回或操作，从而在不修改应用代码的前提下，实现基于用户角色、会话属性或数据列值的多租户数据隔离。该机制主要依赖于 `CREATE POLICY` 语法定义规则，并结合 `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` 语句生效，适用于多租户 SaaS 架构、敏感数据保护及合规性审计场景。

## 技术机制与核心概念

金仓数据库（KingbaseES）的 RLS 机制建立在 SQL 标准兼容的基础上，其工作原理类似于 Oracle 的 Virtual Private Database (VPD) 或 PostgreSQL 的 native RLS，但针对国产化环境和企业级需求进行了优化。RLS 的核心在于“策略”（Policy）与“安全策略”（Security Policy）的结合。

策略是具体的访问规则，定义了谁（Role/User）、在什么条件下（Using/With Check 表达式）、对哪些操作（SELECT/INSERT/UPDATE/DELETE）生效。金仓数据库支持四种操作类型的策略：`FOR SELECT` 用于限制读取可见性，`FOR INSERT` 用于限制插入数据的合法性，`FOR UPDATE` 用于限制更新时的可见性及更新条件，`FOR DELETE` 用于限制删除操作的权限。

关键概念包括：
1. **策略所有者**：默认情况下，只有表的所有者或超级用户可以创建策略，普通用户即使拥有表权限也无法绕过 RLS。
2. **策略作用域**：策略可以针对特定角色（`TO role_name`）或所有用户（`TO PUBLIC`）生效。
3. **表达式引擎**：策略条件使用 SQL 表达式，支持引用会话变量（如 `current_user`, `session_user`）或表中的列值。
4. **强制模式**：RLS 是强制执行的，任何绕过策略的尝试（如直接查询底层数据页）在逻辑层均被拦截，确保数据一致性。

## 实施步骤与配置方法

在金仓数据库（KingbaseES）中实施 RLS 需遵循严格的配置顺序，以确保策略正确加载且不导致性能灾难。

第一步：创建目标表并授予基础权限。
```sql
CREATE TABLE sales_data (
    id SERIAL PRIMARY KEY,
    region VARCHAR(50),
    amount DECIMAL(10, 2),
    salesperson_id INT
);
GRANT SELECT, INSERT, UPDATE, DELETE ON sales_data TO sales_role;
```

第二步：创建行级安全策略。
假设需要实现“销售专员只能查看自己负责区域的数据”，需创建 `SELECT` 策略：
```sql
CREATE POLICY region_filter_policy ON sales_data
    FOR SELECT
    TO sales_role
    USING (region = current_setting('app.current_region'));
```
此处利用会话变量 `app.current_region` 动态获取当前用户所属区域，实现动态数据隔离。若需限制插入数据必须符合当前区域，可添加 `INSERT` 策略：
```sql
CREATE POLICY region_insert_policy ON sales_data
    FOR INSERT
    TO sales_role
    WITH CHECK (region = current_setting('app.current_region'));
```

第三步：启用行级安全。
仅创建策略不生效，必须显式在表级别启用 RLS：
```sql
ALTER TABLE sales_data ENABLE ROW LEVEL SECURITY;
```
此时，所有连接该表的用户（除非是表所有者或超级用户）都将受策略约束。

第四步：验证策略生效。
使用不同角色的会话进行测试，确保非授权用户无法查询到非本区域数据。

## 适用条件与性能考量

RLS 并非适用于所有场景，其适用条件与性能影响需仔细评估。

**适用场景：**
1. **多租户 SaaS 应用**：不同租户数据在同一张表中，通过 RLS 实现逻辑隔离，避免物理分库带来的运维复杂度。
2. **敏感数据保护**：HR 系统中，普通员工只能查看自己部门薪资，经理可查看本部门，HR 管理员可查看所有。
3. **合规性要求**：满足 GDPR 或国内数据安全法对数据最小权限原则的要求，实现数据访问的细粒度控制。

**性能考量：**
RLS 在每次查询时都会评估策略表达式，这会增加 CPU 开销。若策略表达式复杂或涉及子查询，可能导致全表扫描，无法有效利用索引。
*   **优化建议**：尽量使用简单的列值比较或会话变量匹配。避免在策略中使用复杂的函数或跨表关联。
*   **索引利用**：金仓数据库（KingbaseES）的优化器能够识别部分 RLS 谓词，若策略条件与索引列匹配，仍可利用索引。但动态会话变量（如 `current_setting`）可能导致优化器无法提前确定常量，从而放弃索引使用。
*   **测试验证**：在生产环境部署前，必须使用 `EXPLAIN ANALYZE` 分析查询计划，确认是否发生全表扫描。若性能不达标，需考虑结合分区表或物化视图进行架构调整。

## 验证、验收与风险提示

为确保 RLS 策略的正确性与安全性，需执行严格的验收流程。

**验证方法：**
1. **功能验证**：使用不同角色登录，执行标准 SQL 查询，比对结果集是否符合预期。例如，区域 A 的用户查询应仅返回 `region='A'` 的记录。
2. **边界测试**：测试无匹配策略的情况，确认是否默认拒绝访问（默认行为为拒绝）。
3. **权限提升测试**：尝试使用 `SUPERUSER` 或表所有者身份访问，确认其不受 RLS 限制（这是设计特性，需确保应用层不以超级用户连接）。
4. **性能基准测试**：在高并发场景下，对比启用 RLS 前后的 QPS 和响应时间，确保性能损耗在可接受范围内（通常建议损耗低于 10-20%，具体需以实际环境测试为准）。

**风险提示：**
1. **策略冲突**：多个策略可能产生冲突，金仓数据库（KingbaseES）默认采用“允许优先”还是“拒绝优先”取决于配置，需明确策略合并逻辑。通常，若任一策略拒绝，则访问被拒。
2. **配置错误**：错误启用 RLS 可能导致合法用户无法访问数据，引发业务中断。建议在测试环境充分验证后再在生产环境启用。
3. **审计盲区**：RLS 仅控制数据访问，不记录谁访问了哪些行。若需审计数据访问行为，需结合金仓数据库的审计插件或应用层日志。
4. **兼容性**：若从 Oracle 或 PostgreSQL 迁移，需注意 RLS 语法差异。Oracle 使用 `DBMS_RLS`，PostgreSQL 使用 `CREATE POLICY`，金仓数据库兼容 PostgreSQL 语法，迁移时需重写策略脚本。

通过上述步骤，金仓数据库（KingbaseES）用户可实现安全、高效的数据隔离，满足企业级数据安全需求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
