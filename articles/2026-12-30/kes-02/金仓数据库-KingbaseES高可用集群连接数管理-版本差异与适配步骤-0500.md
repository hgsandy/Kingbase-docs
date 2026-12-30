# 金仓数据库｜KingbaseES高可用集群连接数管理：版本差异与适配步骤

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c6eeb59c-12a0-4359-b8ef-95d5c8bd648a.webp)


你是否经历过这样的场景：业务高峰期，应用服务器疯狂报错“连接超时”或“连接数过多”，而数据库服务器却显示“CPU空闲、磁盘空闲”，仿佛一切正常，唯独业务连不上去？对于很多开发工程师来说，这就像开车时油表显示满格，但车就是动不了，排查半天才发现是油箱里的油嘴被堵住了。

在数据库高可用集群中，连接数管理就是那个“油嘴”。如果配置不当，即便集群架构再完美（比如[读写分离](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rwc/Database_Operation/Cluster_Monitoring)或共享存储集群），一旦连接数耗尽，新的业务请求就会被拒之门外，导致服务不可用。

本文将为你拆解 [KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rac/集群概述/01-概述) 高可用集群中连接数的管理逻辑。我们将重点聚焦于 <strong>KingbaseES V8</strong> 版本中的关键参数差异，解释如何根据业务场景调整配置，并提供具体的适配步骤。无论你是正在做信创迁移的开发者，还是负责系统运维的工程师，理解这些配置背后的原理，都能帮你避免“假死”困境，确保业务在高并发下依然流畅。

## 连接数管理的核心逻辑：为什么集群也需要限制连接？

在高可用集群（如读写分离集群 RWC 或共享存储集群 RAC）中，连接数管理并不是一个简单的开关，而是一个涉及“资源分配”与“防过载”的动态平衡过程。

<strong>什么是连接数？</strong>
你可以把数据库实例想象成一家餐厅的后厨。连接数就是同时进入后厨进行烹饪的厨师数量。如果厨师太多，厨房空间（内存、CPU缓存）不够用，大家就会互相撞墙，效率反而下降；如果厨师太少，高峰期订单（SQL请求）就会堆积，客户（用户）就会抱怨上菜慢。

<strong>高可用集群的特殊性</strong>
在金仓高可用集群中，通常包含一个主节点（Master）负责写入和核心读，以及多个备节点（Standby）负责分担读压力或灾备。
1.  <strong>主节点压力</strong>：如果所有应用都直连主节点，主节点的连接数容易瞬间打满，导致无法处理写入请求。
2.  <strong>备节点闲置</strong>：如果连接数配置不合理，备节点可能因为缺乏连接请求而无法有效分担负载，或者因为连接数上限过低，无法应对突发流量。

因此，管理连接数的核心目标不是“越多越好”，而是<strong>“按需分配，留有余量”</strong>。你需要确保主节点不被写请求压垮，同时备节点能灵活承接读流量。

## 关键参数解析：从 `max_connections` 到资源开销

在 KingbaseES V8 中，连接数管理主要依赖以下几个核心参数。理解它们，你就掌握了调整的钥匙。

### 1. `max_connections`：硬天花板
这是数据库实例允许的最大并发连接数。
*   <strong>默认值</strong>：通常为 100 或 600（取决于具体版本初始配置）。
*   <strong>影响</strong>：这是最直接的硬性限制。如果应用侧的连接池大小超过了这个值，新连接会被直接拒绝。
*   <strong>注意</strong>：增加这个值会增加数据库内存消耗，因为每个连接都需要分配独立的内存上下文。

### 2. `superuser_reserved_connections`：保留通道
这是为超级用户（如 `system` 或 `root`）预留的连接数。
*   <strong>默认值</strong>：通常为 3。
*   <strong>作用</strong>：当普通连接数耗尽时，超级用户仍然可以登录数据库进行故障排查、终止僵死连接或执行紧急维护。
*   <strong>建议</strong>：不要随意修改此值，除非你明确知道自己在做什么。如果此值设为 0，一旦连接池爆满，DBA 将无法登录数据库进行救火，后果严重。

### 3. 内存开销：`shared_buffers` 与 `work_mem`
连接数与内存紧密相关。每个连接在建立时，都会占用一定的共享内存和私有内存。
*   <strong>计算公式</strong>：总内存需求 ≈ `max_connections` × (单连接固定开销 + `work_mem` × 并发查询复杂度)。
*   <strong>风险</strong>：如果你盲目将 `max_connections` 从 100 提升到 1000，而服务器内存没有相应增加，可能导致数据库进程因内存不足被操作系统杀死（OOM），引发集群主备切换，造成业务中断。

## 版本差异与适配步骤：KingbaseES V8 实战

不同版本的 KingbaseES 在连接数管理的默认策略和参数行为上可能存在差异。以下是基于 <strong>KingbaseES V8</strong> 版本的通用适配步骤。

### 步骤一：现状评估与基线确认

在修改任何配置之前，先确认当前的连接使用情况。

1.  <strong>查看当前连接数</strong>：
    登录数据库，执行以下 SQL 查看当前已用连接数和最大限制：
    ```sql
    SELECT count(*) FROM pg_stat_activity;
    SHOW max_connections;
    ```
2.  <strong>分析活跃连接</strong>：
    检查是否有大量空闲连接（`state = 'idle'`）或长时间运行的查询（`state = 'active'`）。
    *   如果大量连接处于 `idle`，说明应用侧连接池配置过大，应优先调整应用侧连接池（如 HikariCP、Druid 等），而不是盲目增加数据库 `max_connections`。
    *   如果大量连接处于 `active` 且等待时间长，说明数据库处理能力不足，需优化 SQL 或增加硬件资源。

### 步骤二：调整 `kingbase.conf` 配置

编辑目标节点（主节点及备节点需分别确认）的 `kingbase.conf` 文件。

<strong>关键参数配置建议：</strong>

| 参数名 | 建议值 | 说明 |
| :--- | :--- | :--- |
| `max_connections` | 根据业务调整 | 建议值为 `(应用最大并发连接数总和) + 预留连接数`。例如，若应用连接池总和为 200，建议设置为 250-300。 |
| `superuser_reserved_connections` | 3 (默认) | 保持默认，确保紧急维护通道畅通。 |
| `idle_in_transaction_session_timeout` | 30000 (毫秒) | 防止事务空闲占用连接。建议设置为 30-60 秒，避免僵尸连接长期占用资源。 |

<strong>操作命令示例：</strong>
```sql
-- 动态修改 max_connections（需重启生效，或仅对新连接生效，具体视版本而定）
ALTER SYSTEM SET max_connections = 300;
-- 注意：max_connections 修改后通常需要重启数据库实例才能完全生效，或在重启前仅对新连接生效。
-- 更安全的做法是修改 kingbase.conf 后重启。
```

### 步骤三：应用侧连接池适配

数据库连接数的管理必须与应用侧配合。

1.  <strong>设置连接池上限</strong>：
    确保应用连接池的最大连接数（Max Pool Size）略小于数据库 `max_connections`。
    *   <strong>公式</strong>：`应用 Max Pool Size < max_connections - superuser_reserved_connections`
2.  <strong>启用连接泄漏检测</strong>：
    在应用配置中开启连接泄漏检测，确保连接在使用后能正确返回池中，避免连接耗尽。

## 版本适用范围对照表

不同版本的 KingbaseES 在连接数管理的默认行为和参数支持上可能有所不同。下表提供了 V8 版本的通用参考。

| 特性/参数 | KingbaseES V8 (通用) | 注意事项 |
| :--- | :--- | :--- |
| <strong>`max_connections` 默认值</strong> | 通常为 100 或 600 | 具体取决于安装时的初始化参数设置。 |
| <strong>`superuser_reserved_connections`</strong> | 支持，默认 3 | V8 版本中此参数行为稳定，建议保留默认值。 |
| <strong>动态修改生效方式</strong> | 部分参数需重启 | `max_connections` 修改后，通常需重启实例或等待所有旧连接断开。 |
| <strong>连接监控视图</strong> | `pg_stat_activity` | V8 版本中该视图信息完整，支持按用户、数据库、状态筛选。 |
| <strong>高可用集群影响</strong> | 主备需分别配置 | 在读写分离集群中，主节点和备节点的 `max_connections` 需根据负载分别评估。 |

> <strong>声明</strong>：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准。实际生产环境修改配置前，请在测试环境充分验证兼容性，并保留快速回退方案。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
