# 金仓数据库KingbaseES对象权限管理实战案例

在上一篇文章《深度解析用户、会话与连接控制》中，我们探讨了如何控制谁能进入数据库的大门。但进入之后呢？一个用户能否查询某张表？能否在某个模式下创建新表？这些<strong>进入数据库后的行为控制</strong>，正是本文要深度解析的<strong>对象访问权限管理</strong>。

权限管理是数据库安全的基石。如果说用户连接控制是数据库的“大门”，那么对象访问权限就是“每一间房门”的钥匙。本文将带您深入电科金仓（原人大金仓）金仓数据库 KingbaseES 的对象权限体系，从理论到实战，掌握权限的授予、查看、回收及默认权限管理的完整方法论，并重点剖析隐式角色 `PUBLIC` 的权限回收、`search_path` 参数配置以及<strong>系统命名规范</strong>这三个关键实践。

## 一、权限管理核心概念

金仓数据库的权限体系遵循“最小权限原则”。一个用户或角色连接到数据库后，默认情况下，除了拥有者（Owner）或超级用户，<strong>没有任何</strong>操作其他对象的权限。

对象权限的三层模型包括：
- <strong>数据库级权限</strong>：能否连接到数据库（`CONNECT`）、能否在库中创建临时表（`TEMP/TEMPORARY`）、能否在库中创建模式（`CREATE`）
- <strong>模式级权限</strong>：能否使用模式中的对象（`USAGE`）、能否在模式中创建对象（`CREATE`）
- <strong>对象级权限</strong>：对具体表、视图、函数等的操作权，如 `SELECT`、`INSERT`、`UPDATE`、`DELETE`、`EXECUTE` 等

## 二、实战准备：构建测试环境

我们将模拟一个名为 `edu_platform` 的在线教育平台数据库，进行完整的权限管理操作。

```sql
-- 以系统管理员SYSTEM连接数据库
[kingbase@node1 ~]$ ksql -Usystem -dtest
-- 1. 创建业务数据库edu_platform
CREATE DATABASE edu_platform;
-- 2. 切换到edu_platform数据库
\c edu_platform system
-- 3. 创建测试用户
CREATE USER instructor_li PASSWORD 'REDACTED';
-- 讲师李老师
CREATE USER student_zhang PASSWORD 'REDACTED';
-- 学生张同学
CREATE USER ta_wang PASSWORD 'REDACTED';
-- 助教王助教
-- 4. 创建业务模式与对象
GRANT CONNECT ON DATABASE edu_platform TO instructor_li;
--授予连接数据库的权限给instructor_li
CREATE SCHEMA course_schema;
-- 课程模式
ALTER SCHEMA course_schema OWNER TO instructor_li;
--将模式的拥有权转移给instructor_li
-- 创建课程表和选课记录表
CREATE TABLE course_schema.course_list (
course_id INT PRIMARY KEY,
course_name VARCHAR(100),
instructor VARCHAR(50)
);
CREATE TABLE course_schema.enrollment (
enrollment_id SERIAL PRIMARY KEY,
course_id INT REFERENCES course_schema.course_list(course_id),
student_id INT,
grade NUMERIC(4,2)
);
```

## 三、权限管理实战：分层授权与默认权限

在金仓数据库中，权限管理需要分层进行。数据库级、模式级、对象级，逐级授予必要权限。

### 1. 必做：回收PUBLIC默认权限

在金仓数据库中，`PUBLIC` 是一个隐式角色，代表所有用户。默认情况下，`PUBLIC` 拥有 `public` 模式的 `USAGE` 权限，以及数据库的 `CONNECT` 和 `TEMP` 权限。这可能导致任何新用户都能访问默认对象。

<strong>最佳实践</strong>：在创建业务数据库后，立即回收 `PUBLIC` 的默认权限。

```sql
-- 回收public模式的默认权限
REVOKE ALL ON SCHEMA public FROM PUBLIC;
-- 回收数据库的默认权限
REVOKE CONNECT, TEMP ON DATABASE edu_platform FROM PUBLIC;
```

### 2. 分层授权

为讲师李老师授予连接数据库和模式的使用权限，并允许其在模式中创建对象：

```sql
GRANT CONNECT ON DATABASE edu_platform TO instructor_li;
GRANT USAGE ON SCHEMA course_schema TO instructor_li;
GRANT CREATE ON SCHEMA course_schema TO instructor_li;
-- 授予表的操作权限
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA course_schema TO instructor_li;
```

### 3. 利用默认权限

使用 `ALTER DEFAULT PRIVILEGES` <strong>为未来对象自动授权</strong>，避免每次创建新表都手动授权。

```sql
-- 为course_schema模式设置默认权限
ALTER DEFAULT PRIVILEGES FOR SCHEMA course_schema
GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO instructor_li;
```

## 四、关键实践：search_path 与系统命名规范

### 1. search_path 配置要点

`search_path` 是金仓数据库中用于简化 SQL 书写的参数，它决定了当 SQL 语句中未指定模式名时，数据库搜索对象的顺序。

- 保持默认的 `"$user", public` 顺序
- 业务模式可追加在 `public` 之后：`"$user", public, business_schema`
- <strong>不要</strong>将 `sys_catalog` 显式加入 `search_path`
- 修改后需新建连接验证：`SHOW search_path;`、`SELECT current_schemas(true);`
- 牢记：`search_path` 只简化 SQL 书写，<strong>不替代权限授予</strong>

### 2. 理解系统目录模式 `sys_catalog` 的特殊性

默认情况下，`sys_catalog` <strong>优先级高于 `search_path` 中的用户模式</strong>。这意味着，如果用户模式中有与系统目录同名的对象，可能会产生歧义。

<strong>正确做法</strong>：显式指定模式名（`public.sys_users`）或<strong>避免使用 `sys_` 前缀的业务对象</strong>。

### 3. 命名规范

<strong>避免在业务对象中使用 `sys_`、`pg_` 等系统保留前缀</strong>。这可以避免与金仓数据库的系统目录产生冲突，确保权限管理和对象访问的清晰性。

## 五、权限诊断与最佳实践

### 1. 权限诊断

熟练使用 `has_*_privilege` 函数、`information_schema` 视图、`aclexplode` <strong>解码</strong>，可以快速诊断权限问题。

```sql
-- 检查用户是否有某表的SELECT权限
SELECT has_table_privilege('instructor_li', 'course_schema.course_list', 'SELECT');
```

### 2. 权限管理完整流程

权限管理应遵循“创建用户 -> 回收默认权限 -> 分层授权 -> 设置默认权限 -> 定期审计”的流程。

掌握这些权限管理技能，您就能从“谁能连接”深入到“谁能做什么”，构建更细粒度的数据库安全体系。

### 3. 过程权限管理

对于过程（包括存储过程和函数），`EXECUTE` 特权是唯一对象权限。只有需要调用过程的用户才应被授予此权限。

过程所有者在授予其他用户使用该过程的权限时，其自身对过程引用对象的权限也会随之传递。被授予 `EXECUTE` 的用户只需要该过程的执行权限，无需该过程访问的基础对象的特权。

## 结语

金仓数据库 KingbaseES 的对象权限管理，核心在于“最小权限”和“分层控制”。通过回收 `PUBLIC` 默认权限、合理配置 `search_path`、遵循系统命名规范，您可以有效降低数据库安全风险。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
