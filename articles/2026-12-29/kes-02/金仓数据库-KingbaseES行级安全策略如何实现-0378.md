# 金仓数据库｜KingbaseES行级安全策略如何实现

![文章示意图](https://ewidget.top/media/b125ea4fafa2addffed55724.png)

假设你是在一个多租户系统中，负责管理数据库权限的数据库管理员。在你的系统中，存储着大量敏感数据。

按照传统的数据库权限管理，只要数据库管理员给某个用户账号赋予了“查询用户表”的权限，该用户登录后，就能查看表里的<strong>所有</strong>记录。哪怕这些记录属于其他用户。

这种“要么全有，要么全无”的粗粒度权限，在实际业务中往往无法满足合规要求。

本文将以电科金仓 KingbaseES 为例，为你通俗解释什么是“行级安全策略”（Row Level Security，简称 RLS），它是如何工作的，以及在实际业务中该如何配置。

## 什么是行级安全策略？

简单来说，行级安全策略（RLS）是数据库权限控制的一种“细粒度”扩展。

传统的表权限（Table Level Permission）解决的是“谁能访问这张表”的问题。而行级安全策略解决的是“谁能看到这张表里的哪几行数据”的问题。

在 KingbaseES 中，默认情况下，表内的所有行对拥有查询权限的用户来说都是平等的。只要用户有权限访问表，他就能看到表里的所有记录。

启用行级安全策略后，数据库会像一个严格的“安检员”，在用户查询或修改数据时，根据你预先定义好的规则（策略），自动过滤掉当前用户无权查看的行。

<strong>只有被策略允许的行，才会出现在查询结果中；只有符合策略条件的行，才能被修改或删除。</strong>

这种机制让数据库具备了根据当前登录用户、业务属性（如部门、院区、数据归属）动态隔离数据的能力。

## 行级安全策略的工作原理

在 KingbaseES 中实现行级安全，主要包含三个关键概念：策略定义、表级启用、以及特殊的例外处理。

### 1. 策略定义（CREATE POLICY）

策略是针对特定表定义的规则。你可以为一张表创建多条策略，每条策略可以绑定特定的用户角色（Role）或特定的操作命令（SELECT, INSERT, UPDATE, DELETE）。

例如，你可以定义一条策略：
“当用户是‘用户A’时，只允许他查看 `partid`（归属人）为‘A’的记录。”

如果一条记录不符合任何适用的策略，KingbaseES 默认会采用“默认否定”机制，即认为该用户无权访问该行数据。

### 2. 表级启用（ENABLE ROW LEVEL SECURITY）

仅仅定义了策略是不够的。在 KingbaseES 中，行级安全策略默认是关闭的。

你需要显式地在目标表上执行 `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;` 命令来开启它。

开启后，该表上的所有常规操作（如 SELECT、INSERT）都会受到策略的检查。如果表上开启了行级安全，但没有为当前用户定义任何适用的策略，那么该用户将<strong>看不到任何数据</strong>（因为默认否定）。

### 3. 表所有者与超级用户的例外

在 KingbaseES 的安全模型中，为了保障系统维护的便利性，<strong>表的所有者</strong>和<strong>超级用户（如 system 或 postgres）</strong>默认不受行级安全策略的限制。

这意味着，即使开启了行级安全，表的所有者依然可以看到表里的所有数据，也可以直接执行 `TRUNCATE` 清空全表。这在某些需要“超级管理员拥有最终控制权”的场景下非常重要。

## 如何配置行级安全策略？

在 KingbaseES 中，配置行级安全策略通常分为以下几个步骤。这里以“不同用户只能操作自己创建的数据”为例，展示具体的操作流程。

### 第一步：创建测试表与用户

首先，我们需要一个包含“归属人”字段的表，以及几个不同的测试用户。

```sql
-- 创建一个测试表，包含 id, 名称, 以及归属人 partid
CREATE TABLE policydemo(id int, name varchar(10), partid varchar(10));

-- 创建三个测试用户：user1, user2, user3
-- 假设他们分别属于不同的业务组
CREATE USER user1;
CREATE USER user2;
CREATE USER user3;
```

### 第二步：赋予表操作权限

为了让这些用户能操作表，必须显式授予权限。

```sql
-- 授予所有用户对该表的 DML（增删改查）权限
GRANT ALL ON policydemo TO user1;
GRANT ALL ON policydemo TO user2;
GRANT ALL ON policydemo TO user3;
```

### 第三步：开启行级安全并强制生效

这是最关键的一步。我们需要开启表的行级安全功能。

```sql
-- 开启行级安全
ALTER TABLE policydemo ENABLE ROW LEVEL SECURITY;

-- 【重要】默认情况下，表所有者不受限制。
-- 如果希望表所有者也受策略约束，需执行此命令强制生效：
ALTER TABLE policydemo FORCE ROW LEVEL SECURITY;
```

### 第四步：创建具体的安全策略

策略的具体逻辑由 SQL 表达式决定。假设我们定义一条策略，要求 `partid` 必须等于当前登录用户的用户名。

*注意：具体的 SQL 策略表达式需根据实际业务字段编写，此处仅展示逻辑概念。*

```sql
-- 创建一条策略，绑定到 user1, user2, user3
-- 策略逻辑：当前用户的 partid 必须等于表的 partid 字段
CREATE POLICY user_policy ON policydemo
    FOR ALL
    USING (partid = current_user);
```

### 第五步：验证效果

现在我们分别登录不同用户进行验证。

<strong>场景 A：user1 登录</strong>
user1 尝试插入一条 `partid='user1'` 的数据：
`INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'user1');`
<strong>结果</strong>：成功。因为 `partid` 匹配当前用户。

user1 尝试插入一条 `partid='user2'` 的数据：
`INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'user2');`
<strong>结果</strong>：报错“新行违背了表的行级安全策略”。因为 user1 无权插入属于 user2 的数据。

user1 查询表数据：
`SELECT * FROM policydemo;`
<strong>结果</strong>：只能看到 `partid='user1'` 的记录。

<strong>场景 B：user3 登录</strong>
同理，user3 只能插入和查看 `partid='user3'` 的数据。

通过这种配置，KingbaseES 实现了<strong>“数据隔离”</strong>：即使多个用户拥有相同的表权限，他们也只能在自己的数据范围内活动。

## 实际应用中的注意事项

在实际生产环境中部署行级安全策略时，有几个关键点需要特别注意，这往往决定了方案的成败。

### 1. TRUNCATE 操作的例外

行级安全策略对 `TRUNCATE`（清空全表）命令是无效的。

这意味着，如果用户拥有 `TRUNCATE` 权限，即使开启了行级安全，该用户依然可以清空整张表，无视策略限制。

<strong>应对方案</strong>：在 KingbaseES 中，可以通过撤销用户的 `TRUNCATE` 权限来弥补这一漏洞。

```sql
-- 撤销 user1 的 TRUNCATE 权限
REVOKE TRUNCATE ON TABLE policydemo FROM user1;
```

### 2. 性能影响

行级安全策略在每次查询时都会执行策略表达式。如果策略逻辑非常复杂（例如涉及复杂的子查询或外部函数），可能会对查询性能产生一定影响。

<strong>建议</strong>：
*   尽量使用简单的字段比对（如 `partid = current_user`）。
*   在数据量极大的场景下，建议对策略涉及的字段建立索引，或在应用层配合使用分区表技术。

### 3. 策略的适用范围

策略是针对<strong>表</strong>定义的，但可以通过参数指定适用于<strong>特定命令</strong>（SELECT/INSERT/UPDATE/DELETE）和<strong>特定角色</strong>。

*   <strong>针对命令</strong>：你可以定义一条策略只限制 `SELECT`，而不限制 `INSERT`。
*   <strong>针对角色</strong>：你可以为 `admin` 角色创建一条宽泛的策略，而为 `guest` 角色创建一条严格的策略。

### 4. 默认否定机制

如果表上开启了行级安全，但当前用户<strong>没有任何适用的策略</strong>，KingbaseES 会返回“空结果集”，而不是报错。

这有时会导致业务逻辑混淆（用户以为没数据，其实是权限没配好）。因此，在开启行级安全前，务必确保所有合法用户都有对应的策略定义。

## 结语

KingbaseES 的行级安全策略（RLS）提供了一种在数据库内核层面实现数据隔离的优雅方案。

它不需要在应用层编写复杂的 SQL 过滤代码，而是将安全规则下沉到数据库引擎中。通过 `CREATE POLICY` 定义规则，`ENABLE ROW LEVEL SECURITY` 开启开关，即可实现不同用户对同一张表的不同行数据的精细控制。

对于医疗、金融等对数据隐私和合规性要求极高的行业，行级安全策略是构建“纵深防御”安全体系的重要一环。它确保了即使用户拥有表的访问权限，也只能看到自己“有权看”的那一行数据。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

### FAQ

### Q：行级安全策略会影响数据库的性能吗？
A：会有一定影响。因为每次查询或修改数据时，数据库都需要评估策略表达式。如果策略逻辑过于复杂，建议在应用层或数据库层面配合使用索引优化，或评估性能影响后再大规模启用。

### Q：超级用户（如 system）受行级安全策略限制吗？
A：默认情况下，超级用户和表所有者不受行级安全策略限制，可以直接查看或修改所有数据。如果需要强制超级用户也受策略约束，可以使用 `ALTER TABLE ... FORCE ROW LEVEL SECURITY` 命令。

### Q：行级安全策略对 TRUNCATE 命令有效吗？
A：无效。行级安全策略主要针对 SELECT, INSERT, UPDATE, DELETE 等行级操作。对于全表操作如 TRUNCATE，需要通过权限控制（REVOKE TRUNCATE）来弥补。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
