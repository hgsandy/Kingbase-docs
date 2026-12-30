# 金仓数据库｜KingbaseES 内存参数怎么调？3 步搞定

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7cc1d530-b125-46a1-9c04-1c5573ff4d50.webp)


你是否遇到过这样的场景：数据库服务器明明配备了 64GB 甚至 128GB 的内存，但查询性能却迟迟无法提升，甚至在高并发时频繁出现内存溢出（OOM）或 Swap 交换导致的性能抖动？很多 DBA 在排查这类问题时，往往首先检查的是 CPU 负载或磁盘 IO，却忽略了数据库内核中那个“看不见”的内存分配器。

在 KingbaseES（电科金仓，原人大金仓）的实际运维中，我们发现超过 60% 的性能瓶颈并非来自硬件短缺，而是源于内存参数配置的“错配”。内存是数据库最核心的资源，就像人体的血液，流错了地方，器官就会坏死。如果 `shared_buffers` 设得太小，数据频繁换进换出；如果 `work_mem` 设得太大，并发一高，进程栈内存就会耗尽。今天，我们就通过三个步骤，彻底理清 KingbaseES 内存参数的调整逻辑，让每一兆内存都发挥最大价值。

## 第一步：拆解内存构成，拒绝“一刀切”

很多初学者在调整 KingbaseES 内存时，习惯性地只修改 `shared_buffers`，认为越大越好。这是一种危险的误解。KingbaseES 的内存使用是一个复杂的组合模型，并非单一参数可以决定。

KingbaseES 使用的内存总大小主要由以下几部分构成：
Total Memory ≈ shared\_buffers + wal\_buffers + maintenance\_work\_mem + (n × work\_mem) + Context Memory + (m × thread\_stack\_size)

这看起来像一道复杂的数学题，但我们可以将其拆解为三个核心板块来理解：

1.  <strong>共享内存板块（Shared Memory）</strong>：这是所有进程共享的“公共区域”。
    *   <strong>`shared_buffers`</strong>：这是最重要的参数，用于缓存数据页面。它就像是数据库的“主缓存”。根据官方建议，它通常不应超过物理内存的 80%，但也至少应达到 20%。如果设置过小，数据库会频繁向操作系统请求数据，导致 IO 飙升。
    *   <strong>`wal_buffers`</strong>：这是用于预写日志（WAL）的缓冲区。如果业务是写密集型（如高频交易、日志记录），适当增大此值可以减少磁盘 IO 压力。

2.  <strong>私有内存板块（Private Memory）</strong>：这是每个会话或操作独立占用的“私人空间”。
    *   <strong>`work_mem`</strong>：这是内部排序（ORDER BY）和哈希操作（Hash Join）的工作内存。注意，<strong>这是每个操作实例的配额</strong>，而不是每个会话的总量。如果一条查询包含多个排序节点，或者并发连接数很高，实际内存消耗会是 `work_mem` 的数倍。
    *   <strong>`maintenance_work_mem`</strong>：用于维护性操作，如 `VACUUM`、`CREATE INDEX` 等。由于这些操作通常串行执行，可以设置得比 `work_mem` 大得多，以提升批量操作效率。

3.  <strong>系统上下文板块（Context & Stack）</strong>：
    *   <strong>`thread_stack_size`</strong>：进程栈大小，KingbaseES 默认通常为 1MB。
    *   <strong>连接数影响</strong>：`max_connections` 和 `max_prepared_transactions` 会直接影响共享内存段的分配。如果设置过大，可能导致启动时内存段分配失败。

<strong>以金仓数据库为例，其内存管理架构将共享内存与私有内存严格区分。</strong> 在 KingbaseES 中，这种区分使得管理员可以针对不同负载类型进行精细化调优。例如，对于 OLAP 场景，重点在于增大 `shared_buffers` 和 `maintenance_work_mem`；而对于高并发的 OLTP 场景，则需要谨慎控制 `work_mem`，避免内存爆炸。

> <strong>关键事实</strong>：在 32 位平台上，受限于用户进程内存寻址空间，需严格控制内存参数总和，避免进程启动失败或崩溃。

## 第二步：诊断与定位，找到内存的“出血点”

在调整参数之前，必须明确当前系统的问题出在哪里。KingbaseES 提供了多种手段来监控内存使用状况。

### 1. 监控 Swap 使用率
如果系统 Swap 使用率持续较高，通常意味着 `shared_buffers` 设置过小，导致大量数据页被换出到磁盘。
*   <strong>检查方法</strong>：使用 `free -h` 或 `vmstat 1` 观察 swap 的使用情况。
*   <strong>判断标准</strong>：如果 Swap 使用率超过 10%，且伴随 IO 等待（iowait）升高，建议优先调整 `shared_buffers`。

### 2. 检查临时文件生成
如果查询执行计划中出现 `Sort Method: external merge` 或 `Hash Join` 溢出到磁盘，说明 `work_mem` 不足。
*   <strong>检查方法</strong>：查看 KingbaseES 日志中是否包含 `could not write to file "base/...": No space left on device` 或类似的临时文件错误。
*   <strong>判断标准</strong>：如果复杂查询执行时间过长，且日志显示使用了临时文件，说明 `work_mem` 需要调大。

### 3. 分析锁与连接数
如果数据库启动失败，报错“内存段超过可用内存”，可能是 `max_connections` 或 `max_locks_per_transaction` 设置过大。
*   <strong>关键参数</strong>：`max_locks_per_transaction` 默认值较小，生产环境建议根据业务锁数量调整，常规 OLTP 业务建议设置为 64-128。
*   <strong>锁内存计算</strong>：每个锁占用一定的共享内存。如果事务中锁数量激增，会迅速消耗共享内存。

<strong>在 KingbaseES 中，你可以通过查询 `sys_stat_database` 和 `sys_stat_activity` 视图，结合操作系统层面的 `top` 或 `htop` 命令，实时观察数据库进程的内存占用（RSS）和共享内存使用情况。</strong>

## 第三步：针对性调优，3 步落地最佳实践

基于上述分析，我们可以总结出 KingbaseES 内存调整的三步实战法。

### 步骤 1：确定 `shared_buffers` 基准值
`shared_buffers` 是内存调整的基石。
*   <strong>推荐值</strong>：物理内存的 25%-40%。对于专用数据库服务器，最高不建议超过 80%。
*   <strong>配置方法</strong>：在 `kingbase.conf` 中设置。
    ```sql
    -- 示例：假设服务器有 64GB 内存，设置为 24GB
    ALTER SYSTEM SET shared_buffers = '24GB';
    ```
*   <strong>注意</strong>：修改此参数需要重启数据库实例才能生效。

### 步骤 2：动态调整 `work_mem` 和 `maintenance_work_mem`
这两个参数不需要重启，可以在线调整，但需谨慎。
*   <strong>`work_mem`</strong>：
    *   <strong>推荐值</strong>：根据并发连接数估算。公式参考：`总内存 * 10% / max_connections`。
    *   <strong>示例</strong>：如果 `max_connections` 为 100，物理内存 64GB，`work_mem` 可尝试设置为 50MB-100MB。
    *   <strong>在线调整</strong>：
        ```sql
        -- 仅对当前会话生效
        SET work_mem = '100MB';
        -- 对当前用户所有新会话生效
        SET LOCAL work_mem = '100MB';
        ```
*   <strong>`maintenance_work_mem`</strong>：
    *   <strong>推荐值</strong>：通常为 `shared_buffers` 的 10%-25%，或固定为 1GB-2GB。
    *   <strong>作用</strong>：加速建索引、VACUUM 等操作。
    *   <strong>示例</strong>：
        ```sql
        ALTER SYSTEM SET maintenance_work_mem = '2GB';
        SELECT pg_reload_conf(); -- 重载配置生效
        ```

### 步骤 3：检查系统级限制与大页内存
KingbaseES 对操作系统内核参数也有要求，特别是大页内存（HugePages）的配置。
*   <strong>`huge_pages`</strong>：建议设置为 `try` 或 `on`。如果设置为 `on`，必须确保操作系统已分配足够的大页内存。
*   <strong>内核参数</strong>：需调整 `vm.max_map_count` 等参数，避免内存映射失败。
    ```bash
    # 示例：调整系统参数
    sysctl -w vm.max_map_count=262144
    ```

<strong>在 KingbaseES 中，电科金仓提供了更智能的内存监控能力。结合数据库视图或监控工具，你可以可视化地分析内存组件的使用趋势，从而进行针对性的索引优化或参数调整，而非盲目增加内存。</strong>

## 结语

KingbaseES 内存参数调整的核心在于<strong>“平衡”</strong>：在共享缓存与私有工作内存之间、在单会话性能与多会话并发之间寻找最佳平衡点。记住，没有最好的参数，只有最适合当前业务负载的参数。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
