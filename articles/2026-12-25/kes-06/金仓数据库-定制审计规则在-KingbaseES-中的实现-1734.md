# 金仓数据库｜定制审计规则在 KingbaseES 中的实现

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否遇到过这样的困惑：当数据库被要求通过等保三级测评或密评时，审计日志里充斥着大量无关紧要的“心跳包”式登录记录，导致日志文件迅速膨胀，而真正关键的表结构变更或敏感数据访问却被淹没在海量的日志中，难以快速定位风险？或者，当安全合规团队提出“只审计对特定核心表的删除操作，但允许普通查询”这样精细化的需求时，传统的粗放式开启所有审计功能显然无法满足要求，甚至会影响业务性能？

这种“既要全面合规，又要精准控制”的矛盾，是许多数据库管理员（DBA）和安全审计员（SAO）日常面临的真实挑战。定制审计规则并非简单的开关切换，而是需要在数据库内核层面，通过精细化的策略配置，实现从“记录所有行为”到“按需记录关键行为”的跨越。在金仓数据库 KingbaseES 中，这一过程通过 `syslog` 插件与三员分立机制的协同工作得以实现，确保审计既合规又高效。

## 审计的“总开关”与底层架构

在深入定制规则之前，首先需要理解审计功能在 KingbaseES 中的运作基础。审计并不是数据库启动时默认开启的功能，而是一个需要显式激活的插件化模块。

KingbaseES 通过 `syslog` 插件来实现审计功能。这意味着，如果数据库管理员不主动加载该插件，数据库内核在执行 SQL 语句时，根本不会触发任何审计动作，也不会产生审计日志。这种设计将审计功能与核心业务逻辑解耦，确保在不需要审计的场景下（如某些高性能测试环境或内部开发库），数据库不会因审计开销而降低性能。

要启用审计，管理员首先需要在 `kingbase.conf` 配置文件中，将 `syslog` 添加到 `shared_preload_libraries` 参数中。这是审计功能的基石，必须在数据库启动前完成配置。

```sql
-- 在 kingbase.conf 中配置
shared_preload_libraries = 'syslog'
```

加载插件后，审计功能仍处于“待命”状态。KingbaseES 引入了一个全局审计总开关 `syslog.enable`，默认值为 `off`。只有当这个开关被打开时，数据库才会真正开始收集审计数据。

```sql
-- 以审计管理员 sao 登录，开启总开关
ALTER SYSTEM SET syslog.enable = on;
CALL pg_reload_conf();
```

这种“插件加载 + 总开关控制”的双层架构，为后续的精细化定制提供了基础。它允许管理员在不重启数据库的情况下（通过 `ALTER SYSTEM` 和 `pg_reload_conf()`），动态地开启或关闭整个审计体系，同时也为不同级别的审计规则配置预留了空间。

## 三员分立：审计权限的制衡机制

在 KingbaseES 中，定制审计规则的核心在于“三员分立”的安全架构。这一机制严格区分了系统管理员（SYSTEM）、安全管理员（SSO）和审计管理员（SAO）的职责，确保没有任何单一角色能够同时拥有系统控制权、安全策略配置权和审计监督权。

在这种架构下，定制审计规则的职责主要落在 SAO 和 SSO 身上：

*   <strong>SAO（审计管理员）</strong>：负责开启或关闭审计总开关，并配置对 SYSTEM 和 SSO 的审计策略。SAO 可以查看 SYSTEM 和 SSO 的操作记录，但不能创建业务表，也不能修改 SSO 的密码。
*   <strong>SSO（安全管理员）</strong>：负责配置对 SAO 和普通用户的审计策略。SSO 可以查看 SAO 和普通用户的操作记录，但同样不能创建业务表，也不能修改 SAO 的密码。
*   <strong>SYSTEM（系统管理员）</strong>：负责日常业务运维，但<strong>无法查看任何审计记录</strong>，其所有操作均受到 SAO 和 SSO 的监控。

这种制衡机制确保了审计数据的独立性和不可篡改性。即使系统管理员被黑客攻击或内部叛变，他们也无法删除或修改审计日志，因为审计数据的存储和查询权限被隔离在专门的 `security` 系统数据库中，且只有 SAO 和 SSO 拥有访问权限。

## 三层审计粒度：从服务器事件到对象级定制

KingbaseES 的定制审计规则支持三个层次的粒度，从粗放到精细，满足不同场景的合规需求。

### 1. 服务器事件审计

这是最基础的审计层级，主要记录数据库服务的生命周期事件和用户登录/登出事件。

*   <strong>服务器事件</strong>：包括服务器启动、停止、重载配置等。通过 `syslog.serverevent` 参数控制。
*   <strong>用户事件</strong>：包括客户端登录和退出。通过 `syslog.userevent` 参数控制。

开启这些开关后，数据库会自动记录所有相关的服务器事件和用户登录行为，无需额外配置具体规则。这对于追踪暴力破解尝试或非法重启数据库的行为非常有效。

```sql
-- 开启服务器事件和用户事件审计
ALTER SYSTEM SET syslog.serverevent = on;
ALTER SYSTEM SET syslog.userevent = on;
CALL pg_reload_conf();
```

### 2. 语句级别审计

语句级审计关注的是“谁执行了什么类型的 SQL 命令”，而不是“操作了哪个具体对象”。它可以监控 DDL（数据定义语言）、DML（数据操纵语言）、DQL（数据查询语言）、DCL（数据控制语言）和 TCL（事务控制语言）等语句。

例如，你可以配置审计所有对表结构的变更（如 `CREATE TABLE`、`ALTER TABLE`、`DROP TABLE`），以防止未经授权的表结构修改。

```sql
-- 以 sao 或 sso 登录，配置语句级审计策略
SELECT syslog.set_audit_stmt('create table', null, null, null);
SELECT syslog.set_audit_stmt('alter table', null, null, null);
SELECT syslog.set_audit_stmt('drop table', null, null, null);
```

这种审计方式适用于发现高危操作（如批量删除数据、修改表结构等），它提供了“有人在操作”的宏观视角，而不陷入具体数据内容的细节。

### 3. 模式对象级别审计

这是最精细的审计层级，针对特定的数据库对象（如表、视图、存储过程、函数、序列）进行监控。它回答的问题是：“谁在什么时候访问了哪张具体的表？”

例如，在金融场景中，你可能只需要审计对“客户账户表”的查询和修改，而忽略其他普通表的访问。通过对象级审计，你可以精确地指定哪些表需要被监控，从而大幅减少审计日志的体积，并提高安全分析的效率。

```sql
-- 配置对特定表的审计策略（示例）
SELECT syslog.set_audit_obj('table', 'public.customer_account', null, null);
```

这种精细化控制是满足等保三级或密评要求的关键，因为它确保了审计数据的相关性和可用性，避免了日志淹没问题。

## 审计日志的存储与性能优化

定制审计规则的另一个重要方面是审计日志的存储位置和性能影响。KingbaseES 允许将审计日志存储在独立的数据库中，实现业务数据与审计数据的物理隔离。

### 独立存储审计日志

默认情况下，审计日志存储在本地数据库中。但为了安全起见，建议将审计日志存储在一个独立的、受保护的数据库中，并配置专门的审计日志存储参数。

```sql
-- 配置审计日志存储的数据库信息
ALTER SYSTEM SET syslog.log_store_hostaddr = '127.0.0.1';
ALTER SYSTEM SET syslog.log_store_port = 54321;
ALTER SYSTEM SET syslog.log_store_user = 'sao';
ALTER SYSTEM SET syslog.log_store_password = 'secure_password';
```

通过这种方式，即使业务数据库被攻击或数据被误删，审计日志仍然安全地保存在独立的存储库中，确保了审计追溯能力的完整性。

### 性能影响可控

许多管理员担心开启审计会影响数据库性能。KingbaseES 通过以下机制将性能影响降至最低：

*   <strong>异步写入</strong>：审计日志的写入是异步进行的，不会阻塞业务 SQL 的执行。
*   <strong>共享内存缓冲</strong>：通过 `syslog.shared_cache` 参数配置共享内存大小，用于缓冲审计日志，减少磁盘 I/O。
*   <strong>后台进程</strong>：通过 `syslog.bgw_workers` 参数配置后台进程数，用于处理审计日志的写入和归档，进一步降低对前台业务的影响。

在合理配置审计规则（如仅开启关键表的对象级审计，而非全表审计）的情况下，KingbaseES 的审计功能对业务性能的影响可控。

## 实战配置：构建你的审计基线

在实际项目中，构建一个合理的审计基线通常包括以下步骤：

1.  <strong>评估需求</strong>：明确哪些操作需要审计（如表结构变更、敏感表访问、登录失败等）。
2.  <strong>配置插件</strong>：在 `kingbase.conf` 中加载 `syslog` 插件。
3.  <strong>开启开关</strong>：以 SAO 身份登录，开启 `syslog.enable`、`syslog.serverevent` 和 `syslog.userevent`。
4.  <strong>定制规则</strong>：根据需求，使用 `syslog.set_audit_stmt` 和 `syslog.set_audit_obj` 配置语句级和对象级审计规则。
5.  <strong>隔离存储</strong>：配置审计日志的独立存储地址，确保业务与审计数据分离。
6.  <strong>验证测试</strong>：执行测试操作，检查 `security` 数据库中的审计记录是否符合预期。

```sql
-- 完整配置示例
-- 1. 加载插件 (kingbase.conf)
-- shared_preload_libraries = 'syslog'

-- 2. 开启开关 (SAO 登录)
ALTER SYSTEM SET syslog.enable = on;
ALTER SYSTEM SET syslog.serverevent = on;
ALTER SYSTEM SET syslog.userevent = on;
CALL pg_reload_conf();

-- 3. 配置语句级审计 (SAO/SSO 登录)
SELECT syslog.set_audit_stmt('drop table', null, null, null);
SELECT syslog.set_audit_stmt('truncate table', null, null, null);

-- 4. 配置对象级审计 (SAO/SSO 登录)
SELECT syslog.set_audit_obj('table', 'public.sensitive_data', null, null);
```

通过这种方式，你可以构建一个既满足合规要求，又对业务性能影响最小的定制审计体系。

## 结语

定制审计规则在 KingbaseES 中的实现，本质上是通过 `syslog` 插件提供的三层粒度（服务器事件、语句、对象）和“三员分立”的权限制衡机制，将粗放的日志记录转化为精准的合规监控。掌握这一技术，不仅能帮助你顺利通过安全测评，更能提升数据库的安全运营效率。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
