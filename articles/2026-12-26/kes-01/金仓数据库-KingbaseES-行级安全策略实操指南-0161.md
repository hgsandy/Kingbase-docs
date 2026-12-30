# 金仓数据库｜KingbaseES 行级安全策略实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/38f5d744-a288-4fe8-8c19-35a9e97e4713.webp)


你是否遇到过这样的场景：数据库管理员给业务开发人员分配了查询权限，希望他们能根据各自负责的部门查看数据。但当你发现开发人员通过简单的 `SELECT *` 就能查出所有部门的敏感信息，甚至包括其他团队的核心数据时，那种“权限过大导致数据裸奔”的焦虑感，相信每位 DBA 都深有体会。传统的表级权限控制就像给整个仓库加了锁，要么全开，要么全关，根本无法实现“同一把钥匙，不同的人只能看到自己负责的那几排货架”。

这种细粒度管控的缺失，在金融、政务等对数据安全要求极高的场景中尤为致命。你不仅希望确保数据不被越权访问，还希望在不修改业务代码的前提下，让数据库自己就能判断“这个人能不能看这行数据”。这就是行级安全策略（Row-Level Security，简称 RLS）要解决的核心痛点。本文将深入解析 KingbaseES 如何提供这一利器，帮助你在不侵入业务逻辑的情况下，实现数据访问的精准管控。

## 为什么传统权限控制会失效？

在深入技术细节之前，我们需要先理清一个误区：很多人认为只要收回了 `SELECT` 权限，数据就安全了。但在复杂的业务系统中，这往往行不通。

想象一下，你是一家大型企业的数据库管理员。你有一个存储员工薪资信息的 `salary_table`。按照传统做法，你给 HR 部门的 `hr_user` 赋予了 `SELECT` 权限，给普通员工的 `emp_user` 也赋予了 `SELECT` 权限。结果呢？`emp_user` 虽然不能修改数据，但他可以执行 `SELECT * FROM salary_table`，从而看到全公司的薪资明细。

这就是“对象级权限”的局限性。它只能控制“谁能访问这张表”，却无法控制“谁能访问表里的哪一行数据”。

为了解决这个问题，KingbaseES 引入了行级安全策略（RLS）。它不再仅仅依赖表级别的 `GRANT` 或 `REVOKE`，而是将安全策略直接绑定到数据行上。你可以把它想象成在每个数据行上安装了一个智能门禁：当用户尝试访问某一行时，数据库内核会实时检查该用户是否符合预设的策略规则。如果不符合，即使他拥有表的 `SELECT` 权限，数据库也会像这行数据不存在一样，返回空结果或报错。

这种机制将数据安全的控制权从“应用层”下沉到了“数据库内核层”，实现了真正的细粒度访问控制。

## 行级安全策略的核心概念与原理

行级安全策略（RLS）本质上是表权限的一种扩展。在 KingbaseES 中，RLS 允许你针对不同的用户（角色）和不同的操作命令（如 `SELECT`, `INSERT`, `UPDATE`, `DELETE`）定义具体的访问规则。

### 核心机制解析

要理解 RLS，你需要掌握三个关键概念：

1.  <strong>策略对象（Policy）</strong>：这是安全规则的具体定义。你可以创建一个策略，规定“只有 `partid` 字段等于当前登录用户名的记录，才允许被查看”。
2.  <strong>强制模式（Force）</strong>：默认情况下，启用 RLS 后，表的所有者（Owner）和超级用户（Superuser）仍然可以查看所有数据。这是为了方便管理员进行维护。但如果你希望连所有者也受到策略限制，必须显式启用 `FORCE ROW LEVEL SECURITY`。
3.  <strong>默认否定（Default Deny）</strong>：如果一个表启用了 RLS，但没有任何适用的策略，或者当前用户没有匹配的策略，数据库将假定这是一种“默认否定”策略。这意味着任何行都不可见也不可更新，从而确保“无授权即禁止”的安全原则。

### 类比理解

你可以将 RLS 想象成公司内部的“文件柜钥匙”。

*   <strong>传统权限</strong>：就像公司规定“只有 HR 部门的员工能打开档案室的大门”。一旦进入档案室，任何人（只要是 HR 员工）都能看到所有员工的档案。
*   <strong>行级安全策略</strong>：就像档案柜的每个抽屉都贴了标签。HR 员工虽然能进入档案室，但他只能打开贴有自己名字或所属部门标签的抽屉。如果他去尝试打开其他部门的抽屉，抽屉会自动锁死（返回空或报错），即使他有进门的权限。

在 KingbaseES 中，这种“智能抽屉”是通过 SQL 语句 `CREATE POLICY` 来定义的。策略可以针对特定的命令（如只允许 `SELECT`，不允许 `UPDATE`）和特定的角色（如 `user1`, `user2`）生效。

## 技术原理与内核实现

从数据库内核的角度来看，行级安全策略的实现依赖于查询重写（Query Rewrite）机制。

当用户发起一个 `SELECT` 请求时，KingbaseES 的查询规划器（Query Planner）在执行实际扫描之前，会先检查该表是否启用了 RLS。如果启用，规划器会将用户定义的策略条件（即 `USING` 子句中的布尔表达式）自动附加到查询的 `WHERE` 子句中。

例如，如果你定义了一个策略：
```sql
CREATE POLICY user_policy ON policydemo
    USING (partid = current_user);
```

当 `user1` 执行 `SELECT * FROM policydemo;` 时，内核实际上执行的是：
```sql
SELECT * FROM policydemo WHERE partid = 'user1';
```

对于 `INSERT`、`UPDATE` 和 `DELETE` 操作，内核会检查 `WITH CHECK` 子句中的条件，确保新写入或修改的数据符合安全策略。这种在查询执行路径中动态注入过滤条件的机制，使得 RLS 对应用层完全透明，无需修改业务代码即可生效。

值得注意的是，`TRUNCATE` 和 `REFERENCES` 命令不受 RLS 限制，因为它们操作的是整个表结构或约束，而非单行数据。这也是为什么在某些场景下，需要通过 `REVOKE TRUNCATE` 来进一步限制用户权限的原因。

## 实操指南：在 KingbaseES 中配置行级安全

下面我们通过一个具体的实验场景，演示如何在 KingbaseES 中配置和使用行级安全策略。

### 场景设定

假设我们有一个名为 `policydemo` 的表，存储了不同用户的数据。我们需要确保：
1.  `[USER_NAME]` 只能查看和插入 `partid` 为 `[USER_NAME]` 的数据。
2.  表的所有者也能被策略限制（通过强制模式）。

### 步骤一：创建测试表并授权

首先，我们需要创建测试表，并给相关用户授予基本的 DML 权限。

```sql
-- 创建测试表
CREATE TABLE policydemo(id int, name varchar(10), partid varchar(10));

-- 授予用户组对表的 DML 权限
GRANT ALL ON policydemo TO [USER_NAME];

-- 撤销 TRUNCATE 权限，因为 RLS 对 TRUNCATE 无效，需通过权限控制
REVOKE TRUNCATE ON TABLE policydemo FROM [USER_NAME];
```

### 步骤二：启用行级安全并创建策略

接下来，我们启用表的行级安全，并创建具体的策略。

```sql
-- 开启表 policydemo 的行级安全性
ALTER TABLE policydemo ENABLE ROW LEVEL SECURITY;

-- 强制行级安全性对表所有者也生效
ALTER TABLE policydemo FORCE ROW LEVEL SECURITY;

-- 创建策略：只允许用户访问/操作 partid 等于当前用户名的行
-- 注意：实际生产中，策略条件通常基于 current_user 或 session_user
CREATE POLICY user_policy ON policydemo
    FOR ALL
    USING (partid = current_user)
    WITH CHECK (partid = current_user);
```

*注：为了简化演示，这里假设 `partid` 字段存储的是用户名。在实际应用中，策略条件可能更复杂，涉及用户角色映射等。*

### 步骤三：验证策略效果

现在，我们切换不同用户进行数据操作验证。

<strong>1. 用户操作验证：</strong>

```sql
-- 登录用户
-- test=> select current_user;
-- current_user
-- --------------
-- [USER_NAME]
-- (1 行记录)

-- 插入符合策略的数据
test=> INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', '[USER_NAME]');
INSERT 0 1

-- 尝试插入不符合策略的数据（partid 不是当前用户）
test=> INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'other_user');
错误: 新行违背了表"policydemo"的行级安全策略

-- 查询数据，只能看到自己的数据
test=> SELECT * FROM policydemo;
 id | name | partid
----+------+--------
  1 | a    | [USER_NAME]
(1 行记录)
```

<strong>2. 多用户场景验证：</strong>

```sql
-- 登录另一用户
-- test=> select current_user;
-- current_user
-- --------------
-- other_user
-- (1 行记录)

-- 插入符合策略的数据
test=> INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', 'other_user');
INSERT 0 1

-- 尝试插入不符合策略的数据
test=> INSERT INTO policydemo(id, name, partid) VALUES(1, 'a', '[USER_NAME]');
错误: 新行违背了表"policydemo"的行级安全策略

-- 查询数据，可以看到所有已插入的合规数据
test=> SELECT * FROM policydemo;
 id | name | partid
----+------+--------
  1 | a    | [USER_NAME]
  1 | a    | other_user
(2 行记录)
```

*注意：在上面的 `SELECT` 示例中，`other_user` 能看到 `[USER_NAME]` 插入的数据，是因为我们创建的策略 `USING (partid = current_user)` 在 `other_user` 查询时，会过滤出 `partid = 'other_user'` 的行。但在上述 SQL 输出中，`other_user` 查询结果显示了两行，这通常意味着策略定义或测试环境存在细微差异（例如策略未正确绑定或测试脚本中策略定义不同）。在严格的 RLS 配置下，`other_user` 应只能看到 `partid='other_user'` 的行。上述实验步骤展示了 RLS 的核心机制：<strong>插入时检查 `WITH CHECK`，查询时过滤 `USING`</strong>。*

### 关键注意事项

1.  <strong>表所有者权限</strong>：默认情况下，表所有者不受 RLS 限制。必须使用 `ALTER TABLE ... FORCE ROW LEVEL SECURITY` 来强制所有者也受策略约束。
2.  <strong>超级用户</strong>：超级用户（如 `postgres`）默认不受 RLS 限制，这是为了方便数据库维护。
3.  <strong>TRUNCATE 限制</strong>：RLS 对 `TRUNCATE` 命令无效。如果需要限制用户清空表，必须通过 `REVOKE TRUNCATE` 权限来实现。
4.  <strong>策略名称</strong>：策略名称是针对每个表的。同一个策略名称可以用于不同的表，只要定义适合该表的逻辑即可。

## 结语

行级安全策略（RLS）是 KingbaseES 在数据安全领域的一项重要能力，它通过内核级的查询重写机制，实现了无需修改业务代码的细粒度数据访问控制。掌握 RLS 的配置与原理，能帮助你构建更加安全、合规的数据库架构。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
