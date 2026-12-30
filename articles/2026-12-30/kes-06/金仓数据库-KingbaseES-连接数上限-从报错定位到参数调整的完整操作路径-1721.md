# 金仓数据库｜KingbaseES 连接数上限：从报错定位到参数调整的完整操作路径

生产环境突然抛出 `FATAL: sorry, too many clients already`，或者应用连接池频繁报出获取连接超时，这类故障几乎都指向同一个瓶颈——数据库连接数触顶。本文以 KingbaseES（KES）为操作对象，从故障现场出发，梳理连接数相关的核心参数、调整步骤、边界条件和容易踩中的误区，帮助 DBA 和架构师在修改前做出准确判断。

## 故障现场：先确认连接数到底被谁占了

连接数告警出现时，不要急于改参数。第一步是确认当前连接的实际分布。KingbaseES 的系统视图 `sys_stat_activity`（部分早期版本对应 `pg_stat_activity`）记录了所有后端进程的状态，可以通过以下查询快速定位：

```sql
-- 按状态统计连接数
SELECT state, count(*) FROM sys_stat_activity GROUP BY state ORDER BY count DESC;

-- 按应用名和客户端IP统计
SELECT application_name, client_addr, count(*)
FROM sys_stat_activity
GROUP BY application_name, client_addr
ORDER BY count DESC
LIMIT 20;
```

常见场景有三种：应用连接池配置过大导致空闲连接堆积；某个服务异常退出后连接未释放，`state` 长期停留在 `idle in transaction`；业务高峰期的正常连接需求确实超过了当前上限。三种情况的处置路径完全不同，必须先区分。

## 核心参数与调整步骤

KingbaseES 中控制连接数的关键参数是 `max_connections`，它决定了数据库实例允许的最大并发连接总数。该参数属于 `postmaster` 级别，修改后必须重启实例才能生效。

**调整前的边界条件确认清单：**

| 检查项 | 说明 | 确认方法 |
|--------|------|----------|
| 操作系统文件描述符上限 | 每个连接至少消耗一个 fd，还需预留内部通信开销 | `ulimit -n` 及 `/proc/sys/fs/file-max` |
| 服务器内存余量 | 每个连接的后端进程有独立的 work_mem 等内存分配 | 评估 `max_connections × 单连接峰值内存` 是否超出物理内存 |
| 连接池中间件配置 | PgBouncer、KingbaseES 自带的连接池组件等是否已部署 | 检查中间件配置和后端连接映射关系 |
| 当前实际峰值连接数 | 历史最高值而非当前值 | 监控平台或 `sys_stat_activity` 定期采样 |

**操作步骤：**

1. **备份当前配置。** 记录 `sys_settings` 中 `max_connections` 的当前值，同时备份 `kingbase.conf` 文件。
2. **修改参数。** 编辑 `kingbase.conf`，将 `max_connections` 调整到目标值。该参数有编译期上限，具体数值需查阅当前部署版本的官方文档确认，不同版本的能力边界可能不同。
3. **同步调整操作系统限制。** 确保 `ulimit -n` 至少设置为 `max_connections` 的 2-3 倍，覆盖内部复制连接、自动清理进程等额外开销。修改 `/etc/security/limits.conf` 或 systemd 服务单元文件中的 `LimitNOFILE`。
4. **重启实例。** `max_connections` 不支持热加载，必须执行重启。在维护窗口内操作，并确保应用侧有重连机制。
5. **验证生效。** 重启后查询 `SHOW max_connections;` 确认新值，同时检查 `sys_stat_activity` 中连接数是否恢复正常分布。

## 容易被忽略的误区与替代路径

**误区一：只调大 max_connections 就万事大吉。** 连接数上限提高后，如果应用侧连接池仍然无限增长，内存压力会随之上升。每个活跃连接都会占用 `work_mem`、`maintenance_work_mem` 等内存资源，极端情况下可能触发 OOM，反而导致更大范围的故障。

**误区二：忽略 idle in transaction 的连接。** 这类连接持有事务锁但不活跃，既占用连接槽位又可能阻塞其他业务。应设置 `idle_in_transaction_session_timeout`（单位毫秒）来自动清理，KingbaseES 支持该参数，具体默认值因版本而异，建议通过 `SHOW idle_in_transaction_session_timeout;` 确认当前状态。

**替代路径：连接池中间件。** 如果业务确实需要大量并发连接，但数据库实例资源有限，引入连接池中间件是更稳健的架构选择。应用侧使用大量短连接接入中间件，中间件以少量长连接复用至数据库，从而在不修改 `max_connections` 的情况下支撑更高的业务并发。KingbaseES 生态中有配套的连接池方案，也可兼容通用的连接池工具，具体适配情况需根据部署版本进行验证。

**恢复办法：** 如果调整 `max_connections` 后实例无法正常启动（常见于操作系统资源不足），可在维护模式下直接编辑 `kingbase.conf` 将参数回退到修改前的值，或启动时通过 `-o '-c max_connections=原值'` 临时覆盖配置，启动成功后再修正配置文件。

无论选择哪条路径，修改连接数之前都应完成上述边界条件的逐项确认。参数本身只是一个数字，它背后的内存、文件描述符和应用连接行为才是决定系统稳定性的真正因素。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
