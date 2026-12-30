# 金仓数据库（KingbaseES）长事务连接排查与强制断开实战指南

在金仓数据库（KingbaseES）生产环境中，审计发现的“异常长事务占用连接池”通常表现为连接数飙升、锁等待队列积压以及系统响应延迟。核心结论是：通过查询 `sys_stat_activity` 视图定位 `state` 为 `active` 且 `query_start` 时间戳异常的会话，利用 `sys_backend_pid()` 获取进程 ID，并执行 `pg_terminate_backend()` 函数强制断开连接，同时结合 `idle_in_transaction_session_timeout` 参数从机制上预防此类问题复发。该方法适用于所有基于 PostgreSQL 内核兼容的金仓版本，实施时需确保具备 `superuser` 或 `sysadmin` 权限，并在低峰期执行以避免业务中断风险。

## 长事务引发的连接池耗尽机制分析

连接池耗尽的根本原因在于事务未正常提交或回滚，导致数据库会话长期持有资源。在金仓数据库（KingbaseES）中，每个活跃连接都会占用服务器内存、锁资源以及连接池中的槽位。当应用层出现代码缺陷（如未关闭 Result Set、事务未提交）或网络抖动导致心跳丢失时，数据库侧的会话状态可能长时间维持在 `active` 或 `idle in transaction`。

金仓数据库的连接管理器会监控这些会话的生命周期。如果会话处于“空闲且持有事务”状态，它依然被视为活跃连接，不会立即被回收。随着时间推移，这类会话会累积并占满连接池的最大连接数（max_connections）。后续的新建请求因无法获取连接而阻塞，最终导致应用抛出“Connection Pool Exhausted”异常。理解这一机制是快速定位问题的前提：我们需要寻找的不仅是“连接数多”，而是“持有事务时间长”的特定会话。

## 利用系统视图快速识别异常会话

金仓数据库提供了丰富的动态性能视图，其中 `sys_stat_activity` 是诊断长事务的核心工具。该视图记录了当前所有后端进程的详细信息，包括进程 ID、用户、数据库、状态、开始查询时间等。

要识别异常长事务，需执行以下 SQL 查询。首先，过滤出状态为 `active`（正在执行查询）或 `idle in transaction`（空闲但持有事务）的会话。其次，计算会话持续时间。在金仓数据库中，可以使用 `now() - query_start` 来获取查询已执行的时间，或使用 `now() - state_change` 获取会话状态改变的时间。

```sql
SELECT
    pid,
    usename,
    datname,
    state,
    query_start,
    now() - query_start AS duration,
    query
FROM sys_stat_activity
WHERE state IN ('active', 'idle in transaction')
  AND pid != pg_backend_pid()
  AND (now() - query_start) > interval '10 minutes'
ORDER BY duration DESC;
```

上述查询中，`pid != pg_backend_pid()` 用于排除当前诊断会话本身。`interval '10 minutes'` 是一个阈值，可根据业务容忍度调整。重点关注 `query` 字段，若显示为 `<insufficient privilege>` 或空值，可能意味着权限不足或查询已终止但状态未更新。若 `query` 显示为具体的 SQL 语句，结合 `usename` 和 `datname` 可定位到具体的应用账号和数据库实例。此步骤的关键在于准确设定时间阈值，避免将正常长查询误判为异常长事务。

## 强制断开无效连接的操作步骤

一旦通过视图锁定了异常会话，下一步是安全地强制断开连接。金仓数据库提供了 `pg_terminate_backend(pid)` 函数，该函数向指定的后端进程发送 SIGTERM 信号，使其立即终止当前事务并断开连接。

实施步骤如下：

1.  **备份与确认**：在执行断开操作前，务必确认该会话确实属于异常应用或测试环境，避免误杀生产业务连接。记录 PID 和对应的应用信息。
2.  **执行断开命令**：在数据库客户端执行以下 SQL，将 `<target_pid>` 替换为第一步中查到的异常进程 ID。

```sql
SELECT pg_terminate_backend(<target_pid>);
```

3.  **验证断开结果**：再次执行 `sys_stat_activity` 查询，确认该 PID 已不再出现在结果集中。如果返回结果为空，说明连接已成功断开。

需要注意的是，`pg_terminate_backend()` 是强制终止，不会优雅地等待事务完成。如果事务涉及大量数据修改，强制断开会导致事务回滚，这可能产生额外的 I/O 开销并短暂增加系统负载。因此，建议在确认该事务无重要业务价值或已确认应用层无响应后再执行此操作。对于非超级用户，可能需要授予 `pg_signal_backend` 权限才能执行此函数，具体权限模型需依据金仓数据库的安全配置而定。

## 预防机制与验收验证

仅靠手动断开无法根治问题，必须建立预防机制。金仓数据库支持配置 `idle_in_transaction_session_timeout` 参数，该参数用于自动终止处于“空闲且持有事务”状态超过指定时间的会话。

**实施建议：**
1.  **设置超时阈值**：在 `kingbase.conf` 或会话级别设置 `idle_in_transaction_session_timeout = '5min'`。这意味着如果应用打开事务后 5 分钟内未执行任何操作（提交或回滚），数据库将自动断开该连接。此值应根据业务最长事务时间设定，通常 5-10 分钟较为合理。
2.  **应用层优化**：协同开发团队检查代码，确保所有数据库操作都在 try-finally 块中正确关闭连接和提交事务。使用连接池（如 HikariCP、Druid）时，配置 `maxLifetime` 和 `idleTimeout`，确保连接池能定期回收和验证连接有效性。

**验收方法：**
1.  **压力测试**：在测试环境中模拟长事务场景，验证 `idle_in_transaction_session_timeout` 是否按预期生效。
2.  **监控告警**：在金仓数据库监控平台或第三方监控工具中，设置对 `sys_stat_activity` 中长会话数量的告警。当长事务数量超过阈值时，触发通知以便 DBA 及时介入。
3.  **连接池健康检查**：验证应用重启后，连接池是否能正常建立新连接，且不再出现因旧连接未释放导致的耗尽现象。

**风险提示：**
自动断开连接可能导致应用端出现“Connection reset by peer”异常。应用层必须实现重连机制（Retry Mechanism），并在日志中记录此类异常以便追踪。此外，频繁的连接断开与重建会增加 CPU 和网络开销，因此超时阈值的设定需权衡用户体验与资源利用率。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
