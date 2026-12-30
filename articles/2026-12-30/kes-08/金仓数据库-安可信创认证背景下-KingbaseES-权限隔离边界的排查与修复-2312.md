# 金仓数据库｜安可信创认证背景下 KingbaseES 权限隔离边界的排查与修复

安全团队在信创合规审计中经常遇到一类问题：业务系统已通过安可信创数据库认证流程接入金仓数据库，但在渗透测试或权限复核时发现，部分应用账号拥有超出设计意图的 DDL 权限，或者不同业务 Schema 之间的隔离边界被默认角色配置打通。本文以安全人员视角，围绕 KingbaseES 的授权与隔离边界评估，梳理常见故障场景、排查步骤和恢复路径。

## 典型故障场景与条件判定

安全人员评估授权边界时，最常见的三类问题如下：

**场景一：应用账号权限膨胀。** 业务开发阶段为了方便调试，DBA 临时授予了应用账号 `CREATE`、`ALTER`、`DROP` 等对象级权限，上线后未回收。安全扫描发现应用账号可执行 DDL 操作，判定为高危越权。KingbaseES 基于 PostgreSQL 体系，角色权限模型继承自 PG 的 GRANT/REVOKE 机制，但默认安装时超级用户 `system` 拥有全部权限，若应用直接使用该账号连接，隔离形同虚设。

**场景二：Schema 间横向越权。** 多租户或多业务模块共用一个数据库实例，各模块使用独立 Schema。但创建 Schema 时未显式设置 `USAGE` 限制，导致其他模块的账号可通过全限定名访问非授权 Schema 下的表。KingbaseES 的 Schema 隔离依赖 `GRANT USAGE ON SCHEMA` 与对象级权限的组合控制，仅创建 Schema 不等于自动隔离。

**场景三：迁移工具残留权限。** 使用金仓迁移工具（如 KingbaseES 数据迁移服务 KFS 或 KDTS）完成异构数据库迁移后，迁移工具账号未及时禁用或降权，该账号仍保留高权限且密码策略宽松，成为潜在攻击入口。需注意区分：KingbaseES 是数据库产品，迁移工具是独立交付组件，一体机则是软硬件集成方案，三者的安全基线配置各有差异，不能混用检查清单。

## 排查步骤清单

以下为安全人员针对上述场景的标准排查流程：

1. **确认当前连接账号与权限层级。** 执行 `\du` 或查询 `pg_roles` 视图，检查是否存在 `SUPERUSER`、`CREATEDB`、`CREATEROLE` 等高危属性被非管理员角色持有。在 KingbaseES 中，部分版本对系统视图名称和字段有适配调整，具体应以实际部署版本的官方手册为准进行查证。

2. **枚举应用账号的细粒度权限。** 查询 `information_schema.role_table_grants` 和 `information_schema.role_routine_grants`，筛选目标应用账号，确认其是否持有 `INSERT`、`UPDATE`、`DELETE` 之外的 `TRIGGER`、`REFERENCES`、`TRUNCATE` 等敏感权限。

3. **检查 Schema 级隔离配置。** 执行以下 SQL 确认各 Schema 的 ACL 设置：
   ```sql
   SELECT nspname, nspacl FROM pg_namespace WHERE nspacl IS NOT NULL;
   ```
   若 `nspacl` 为空，表示该 Schema 使用默认权限，所有用户均可 `USAGE`，隔离缺失。

4. **审计迁移工具账号状态。** 检查 `pg_user` 或 `sys_user`（视版本而定）中迁移工具专用账号的 `validentillive`、`lockdate` 等字段，确认是否已锁定或设置过期策略。

5. **验证默认角色与预设角色的继承链。** KingbaseES 可能存在预置角色（如只读角色、审计角色），需确认应用账号是否通过角色嵌套间接获得了不应有的权限。使用 `pg_roles` 中的 `rolmembers` 字段追溯继承关系。

## 常见误区与恢复操作

**误区一：只检查表级权限，忽略序列和函数。** 安全人员往往只关注表的 SELECT/INSERT 权限，但序列（SEQUENCE）的 `USAGE` 权限和存储函数的 `EXECUTE` 权限同样可被滥用。恢复时应同步执行：
```sql
REVOKE ALL ON ALL SEQUENCES IN SCHEMA public FROM app_user;
REVOKE EXECUTE ON ALL FUNCTIONS IN SCHEMA public FROM app_user;
```

**误区二：用 REVOKE 回收权限后未检查默认权限。** PostgreSQL 体系中 `ALTER DEFAULT PRIVILEGES` 会影响后续新建对象的权限分配。仅回收已有权限不够，还需清理默认权限配置，否则新建表会自动重新授权。

**误区三：混淆数据库级权限与 Schema 级权限。** 授予 `CONNECT ON DATABASE` 不等于授予 Schema 访问权，反之亦然。恢复隔离时需在两个层级分别控制。

**恢复操作的标准流程：**

- 第一步：备份当前权限快照，导出 `pg_authid`、`pg_class.relacl`、`pg_namespace.nspacl` 等关键表。
- 第二步：按最小权限原则重建应用账号的角色定义，仅授予业务必需的 DML 权限。
- 第三步：对每个业务 Schema 显式执行 `REVOKE ALL ON SCHEMA <name> FROM PUBLIC`，再按需 `GRANT USAGE`。
- 第四步：清理 `ALTER DEFAULT PRIVILEGES` 中的宽泛配置。
- 第五步：锁定或禁用迁移工具账号，重置密码并启用登录审计。
- 第六步：回归验证，使用目标应用账号重新执业务 SQL，确认功能正常且无越权路径。

安全团队在完成上述操作后，建议将权限基线固化为配置模板，纳入持续合规检查流程。金仓数据库在不同版本和部署形态下的安全特性存在差异，评估时应以实际环境的官方文档和安全配置指南为基准，避免套用通用模板导致遗漏或误判。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
