# 金仓数据库 KingbaseES 行级安全策略：如何精准控制每一行数据的可见性

![文章示意图](https://ewidget.top/media/4dc9896a4ffbc08e8dc8a177.png)

你是否遇到过这样的尴尬场景：数据库管理员在应用层做了复杂的权限控制，确保员工只能看到自己的数据，但业务上线后却发现，某些拥有“表级查询权限”的普通账号，竟然能一次性拉取到全表所有数据？更棘手的是，当业务逻辑迁移或重构时，如果代码中硬编码了过滤条件，若逻辑遗漏，可能导致数据泄露风险增加。对于开发者而言，在 SQL 语句中嵌入 WHERE 条件固然简单，但当表结构复杂、用户角色繁多时，这种“应用层防御”不仅维护成本高昂，还极易成为安全盲区。

在传统数据库权限体系中，`GRANT SELECT ON TABLE` 通常被视为一道坚固的防线。然而，这道防线的粒度往往过于粗糙——它控制的是“谁能看表”，却无法精细到“谁能看表中的哪一行”。想象一下，你是一位共享数据中心的运维专家，既要保证数据的高效流转，又要确保每位租户只能访问属于自己的那部分数据。如果缺乏一种机制，让数据库内核本身具备“按需过滤”的能力，那么任何试图通过代码逻辑来弥补权限漏洞的做法，都像是应用层防御往往难以覆盖所有边缘场景，维护成本较高且易存在安全盲区。本文将深入剖析金仓数据库（KingbaseES）中的行级安全策略（Row Level Security, RLS），探讨其如何在内核层面实现细粒度的数据隔离。

## 什么是行级安全策略？

行级安全策略（RLS）并非简单的“权限控制”，它是表权限的一种深度扩展。在传统关系中，一旦你被授予了表的 `SELECT` 权限，你就看到了表中的“所有行”，这些行在查询视角下是平等的。而 RLS 的核心价值在于：<strong>它打破了这种平等性，让不同用户看到的同一张表，呈现出完全不同的数据视图。</strong>

为了让你更直观地理解，我们可以做一个类比：传统的表权限就像是一栋大楼的“总门禁”，刷卡进去后，你可以看到所有楼层、所有房间的情况。而行级安全策略则像是每个房间门口的“访客登记册”和“内部指引”，它规定只有特定身份的人才能进入特定房间，或者进入后只能看到特定区域。

在 KingbaseES 中，行级安全策略通过 `CREATE POLICY` 命令定义。它允许数据库管理员针对特定的命令（如 `SELECT`, `INSERT`, `UPDATE`, `DELETE`）和特定的角色（用户组），定义数据可见性和可修改性的规则。

这里有一个关键的技术细节需要注意：<strong>默认情况下，表没有任何安全策略限制。</strong> 这意味着，如果你没有显式启用 RLS，数据库的行为与传统数据库完全一致。只有当你在表上显式执行了 `ENABLE ROW LEVEL SECURITY` 后，所有的 DML 操作才会受到策略的约束。

此外，RLS 还有一个“默认否定”机制。如果一张表启用了行级安全性，但当前用户没有匹配到任何适用的策略，数据库将假定这是一种“默认否定”策略，导致该用户无法看到或更新任何行。这就像是你进入了一个需要通行证的大楼，但你既没有黑名单记录，也没有白名单记录，结果就是——门不开，你哪儿也去不了。

## 内核原理：策略如何生效？

要真正理解行级安全策略的威力，我们需要从数据库内核的执行计划层面进行拆解。当一条 SQL 语句到达数据库引擎时，如果目标表开启了行级安全，查询优化器会在执行计划中动态注入过滤条件。

这个过程对应用层是透明的。你不需要在代码中修改 SQL，也不需要关心具体的过滤逻辑是如何拼接的。数据库内核会自动根据当前会话的用户身份（`CURRENT_USER`），将策略中定义的 `USING` 或 `WITH CHECK` 表达式转换为标准的 `WHERE` 子句，附加到原有的查询逻辑之后。

以 KingbaseES 为例，其实现方案采用了声明式策略模型。当你使用 `CREATE POLICY` 创建策略时，你实际上是在定义一组布尔逻辑表达式。例如，你可以定义一条策略：`USING ((partid = CURRENT_USER))`。这意味着，对于当前会话中的用户，只有当数据行中的 `partid` 列值与当前会话用户标识匹配时，该行数据才是可见的。

在深入分析这一机制时，我们必须关注几个关键的内核行为特征，这些特征决定了 RLS 在实际生产中的表现：

1.  <strong>策略的适用范围</strong>：策略可以针对特定的命令（如仅限制 `SELECT`）或特定的角色。如果未特别指定，新创建的策略默认适用于所有命令和角色。这种灵活性使得管理员可以针对审计、备份或特定业务角色制定精细的规则。
2.  <strong>默认否定的安全性</strong>：如前所述，启用 RLS 后若无匹配策略，则所有行不可见。这是一种“安全默认”（Secure by Default）的设计哲学，防止因配置遗漏导致的数据大面积泄露。
3.  <strong>权限的独立性</strong>：行级安全策略与传统的表权限（如 `GRANT SELECT`）是正交的。你依然需要授予用户表的访问权限，但即使拥有权限，用户也只能看到策略允许的那部分数据。

值得注意的是，<strong>表的所有者、超级用户（如 `postgres` 或 `system`）以及带有 `BYPASSRLS` 属性的角色，默认不受行级安全策略的限制。</strong> 这是为了确保数据库维护和紧急救援不会因为安全策略而被阻塞。然而，在某些极端安全场景下，管理员甚至可以通过 `FORCE ROW LEVEL SECURITY` 命令，强制让表所有者也受策略约束，从而实现最高级别的数据隔离。

## 实践应用：KingbaseES 中的 RLS 配置与验证

理论再完美，也需要落地的实践来验证。在 KingbaseES 生产环境中，配置行级安全策略通常遵循“定义策略 -> 启用策略 -> 验证效果”的流程。

### 1. 创建表与用户

首先，我们需要一个测试表和几个不同权限的用户。假设我们有一张存储业务数据的表 `policydemo`，包含 `id`、`name` 和 `partid`（代表所属部门或用户ID）。

```sql
-- 创建测试表
CREATE TABLE policydemo(id int, name varchar(10), partid varchar(10));

-- 创建测试用户
CREATE USER user1;
CREATE USER user2;
CREATE USER user3;

-- 授予用户表的 DML 权限
GRANT ALL ON policydemo TO user1;
GRANT ALL ON policydemo TO user2;
GRANT ALL ON policydemo TO user3;
```

### 2. 定义行级安全策略

接下来，我们为 `policydemo` 表创建一条策略，规定每个用户只能插入和查询 `partid` 等于自己用户名的数据。

```sql
-- 创建策略：允许用户插入和查询匹配自己用户名的数据
CREATE POLICY user_policy ON policydemo
FOR ALL
TO user1, user2, user3
USING (partid = CURRENT_USER)
WITH CHECK (partid = CURRENT_USER);
```

这里，`FOR ALL` 表示策略适用于所有命令（SELECT, INSERT, UPDATE, DELETE）。`USING` 子句定义了查询时的可见性过滤，`WITH CHECK` 子句定义了写入时的有效性校验。

### 3. 启用策略并验证

策略创建后，必须显式启用才能生效。

```sql
-- 启用行级安全
ALTER TABLE policydemo ENABLE ROW LEVEL SECURITY;
-- 可选：强制表所有者也受策略限制
-- ALTER TABLE policydemo FORCE ROW LEVEL SECURITY;
```

现在，让我们模拟 `user1` 的操作：

```sql
-- user1 登录
test=> SELECT current_user;
 current_user
--------------
 user1

-- user1 尝试插入属于 user1 的数据
test=> INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'user1');
INSERT 0 1  -- 成功

-- user1 尝试插入属于 user2 的数据
test=> INSERT INTO policydemo(id, name, partid) VALUES(2, 'b', 'user2');
ERROR:  new row violates row-level security policy for table "policydemo"
-- 失败：违背了行级安全策略
```

从内核执行的角度看，当 `user1` 执行 `SELECT * FROM policydemo` 时，KingbaseES 内核会自动将查询转换为类似 `SELECT * FROM policydemo WHERE partid = 'user1'` 的逻辑。因此，`user1` 只能看到 `partid` 为 `user1` 的行，即使 `user1` 拥有 `SELECT` 权限，也无法窥探其他用户的数据。

### 4. 特殊场景处理：TRUNCATE 与超级用户

在实际运维中，有两个常见的“陷阱”需要注意：

*   <strong>TRUNCATE 操作不受 RLS 限制</strong>：`TRUNCATE` 命令会清空整个表，这在逻辑上违背了行级安全的初衷。因此，KingbaseES 默认不对 `TRUNCATE` 应用行级安全策略。为了弥补这一漏洞，最佳实践是<strong>撤销普通用户的 `TRUNCATE` 权限</strong>。

    ```sql
    REVOKE TRUNCATE ON TABLE policydemo FROM user1;
    REVOKE TRUNCATE ON TABLE policydemo FROM user2;
    ```

*   <strong>超级用户的特权</strong>：超级用户（如 `system`）默认不受 RLS 限制。如果业务要求即使是管理员也只能看到特定数据，则需要通过 `FORCE ROW LEVEL SECURITY` 来强制生效，或者在应用层进行额外的权限控制。

## 结语

金仓 KingbaseES 的行级安全策略（RLS）通过内核层面的动态过滤机制，实现了从“表级权限”到“行级权限”的跨越。它不仅提升了数据隔离的精细度，还通过“默认否定”和“强制生效”等机制，构建了纵深防御体系中的关键一环。对于追求数据合规与安全的企业而言，掌握 RLS 的原理与配置，是构建可信数据库环境的重要一步。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
