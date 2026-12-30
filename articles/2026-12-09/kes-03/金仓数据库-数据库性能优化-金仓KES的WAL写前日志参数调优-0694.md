# 金仓数据库｜数据库性能优化：金仓KES的WAL写前日志参数调优

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否曾盯着监控大屏，看着磁盘 IOPS 飙升至红线，却查不出具体是哪个 SQL 在“搞鬼”？或者在备份窗口期，发现 WAL 日志文件像失控的洪水一样填满了整个磁盘，导致业务被迫暂停？

很多 DBA 在面对这类问题时，第一反应往往是增加磁盘空间或调整网络带宽。但作为内核开发者，我们知道真正的症结往往藏在那些被默认值“锁死”的参数里。今天，我们就来聊聊数据库内核中最核心的性能调节器之一：WAL（Write-Ahead Log，预写日志）参数调优。

## 问题引出：当 WAL 日志成为性能瓶颈

在数据库的日常运维中，WAL 日志是保障数据持久性和一致性的基石。然而，随着业务量的增长，WAL 日志的生成速度往往超出预期。

在典型的高并发 OLTP 场景中，WAL 日志每天生成量可能高达数十 GB。经过排查，我们发现罪魁祸首竟是默认参数 `checkpoint_timeout`。这个默认值为 5 分钟的参数，导致检查点过于频繁，且每次检查点后的第一次写入都会触发全页写（Full Page Write），极大地增加了 WAL 日志量。

如果你也遇到了磁盘空间告急、备份时间过长或主备同步延迟的问题，那么调整 WAL 相关参数可能是你最先该做的优化动作。

## 概念解释：什么是 WAL 及其核心机制

<strong>WAL（Write-Ahead Log，预写日志）</strong> 是数据库内核中用于保证事务原子性和持久性的标准机制。

简单来说，WAL 的核心思想是：<strong>“先写日志，再写数据”</strong>。

你可以把 WAL 想象成一本“日记本”。在数据库内核开发中，当我们要修改数据文件（如表或索引）时，并不会立即将修改后的数据页刷写到磁盘。相反，我们首先将“我修改了哪一页数据”这一操作记录到 WAL 日志中。只有当这条日志被安全地写入持久存储后，数据库才认为这个修改是安全的。

这样做的好处是什么？

1.  <strong>减少磁盘 I/O</strong>：日志文件是顺序写入的，而数据文件是随机写入的。顺序写入的效率远高于随机写入。
2.  <strong>崩溃恢复</strong>：如果数据库在修改数据后、刷写磁盘前崩溃，重启时只需重放 WAL 日志，即可恢复未完成的事务，保证数据一致性。

在 Kingbase 中，WAL 文件以 16MB 为单位分段存储在 WAL 数据目录中。理解了这个机制，我们才能理解为什么参数调优如此重要。

## 深入分析：关键参数对性能的影响

WAL 的性能优化，本质上是平衡“写入频率”与“恢复时间”的过程。以下是几个关键参数的深入解析：

### 1. checkpoint_timeout：检查点的时间间隔

这是影响 WAL 日志量最显著的参数之一。

*   <strong>定义</strong>：自动触发检查点的最长时间间隔。
*   <strong>默认值</strong>：5 分钟。
*   <strong>影响分析</strong>：
    *   <strong>默认值过小</strong>：如前文所述，检查点过于频繁。在开启 `full_page_writes`（默认开启）的情况下，每次检查点后的第一次写入必然发生一次全页写（即把整个数据页的内容写入 WAL）。这会导致 WAL 日志量激增。
    *   <strong>调优建议</strong>：对于 OLTP 业务，建议调整为 <strong>30-60 分钟</strong>。这能显著减少检查点频率，从而降低 WAL 日志生成量。
    *   <strong>代价</strong>：增加此参数会增加崩溃恢复所需的时间，因为需要重放的日志变多了。

### 2. max_wal_size 与 min_wal_size：磁盘空间的调节阀

这两个参数控制 WAL 文件在磁盘上的保留策略。

*   <strong>max_wal_size</strong>：
    *   <strong>定义</strong>：在检查点之间允许重做日志增长到的最大尺寸。
    *   <strong>默认值</strong>：1 GB。
    *   <strong>影响分析</strong>：这是一个软限制。当 WAL 大小超过此值时，系统会触发更频繁的检查点，以加速旧 WAL 的回收。
    *   <strong>调优建议</strong>：如果磁盘空间充足，且希望减少检查点频率，可以适当增加此值（如 4GB）。但需注意，这同样会增加崩溃恢复的时间。

*   <strong>min_wal_size</strong>：
    *   <strong>定义</strong>：系统会尽量维持至少这么多 WAL 段，避免频繁创建新文件。
    *   <strong>默认值</strong>：80 MB。
    *   <strong>影响分析</strong>：确保有足够的重做日志空间来应付高峰期的批处理任务。

### 3. checkpoint_completion_target：检查点的平滑度

*   <strong>定义</strong>：指定检查点完成的目标，作为检查点之间总时间的一部分。
*   <strong>默认值</strong>：0.5。
*   <strong>影响分析</strong>：该值越高，检查点操作越平滑，对业务 I/O 的影响越小，但检查点完成所需时间越长。在高并发场景下，适当调高此值有助于削峰填谷，避免 I/O 抖动。

## 实践应用：Kingbase 中的调优步骤

在实际项目中，如何安全地应用这些调优策略？以下以 Kingbase 为例，提供一套标准的操作指南。

### 第一步：现状评估

在修改任何参数之前，先了解当前的 WAL 状态。

```sql
-- 查看当前 WAL 相关参数
SHOW wal_segment_size;
SHOW max_wal_size;
SHOW min_wal_size;
SHOW checkpoint_timeout;
SHOW wal_keep_size;
```

同时，可以通过文件系统命令查看 WAL 数据目录的大小：

```bash
du -sh $KINGBASE_DATA/pg_wal/
ls -lh $KINGBASE_DATA/pg_wal/
```

### 第二步：参数调整

假设你的业务是典型的 OLTP 场景，且磁盘空间紧张，建议进行如下调整：

1.  编辑 `kingbase.conf` 文件：

    ```ini
    # 将检查点间隔调整为 1 小时（3600秒），减少全页写频率
    checkpoint_timeout = 3600

    # 增加 WAL 最大尺寸，减少检查点触发频率
    max_wal_size = 4GB

    # 根据实际需求调整最小保留量
    min_wal_size = 800MB
    ```

    > <strong>注意</strong>：`checkpoint_timeout` 的合理范围在 30 秒到 1 天之间，默认是 5 分钟。增加此参数会减少 WAL 日志量，但会增加崩溃恢复时间。请根据业务对 RTO（恢复时间目标）的要求谨慎调整。

2.  重启数据库使配置生效（部分参数需重启）：

    ```bash
    systemctl restart kingbase
    ```

### 第三步：监控与验证

调整后，密切监控 WAL 日志的生成速度和磁盘使用情况。

在 Kingbase 中，你可以使用以下函数获取当前 WAL 位置：

```sql
SELECT pg_current_wal_lsn();
SELECT pg_walfile_name();
SELECT pg_ls_waldir();
```

如果开启归档（`archive_mode = on`），请务必配置归档目录的清理策略，否则归档日志会无限增长，最终耗尽磁盘空间。

### 金仓的架构优势

在 Kingbase 中，WAL 管理不仅限于参数调整。其架构设计充分考虑了高性能场景下的日志处理需求：

*   <strong>灵活的日志压缩</strong>：Kingbase 支持使用 `pglz`、`lz4` 或 `zstd` 等压缩方法。其中 `lz4` 或 `zstd` 可用于 WAL 日志文件本身的压缩，而 `pglz` 可用于全页映像（Full Page Image）的压缩。这进一步减少了 WAL 日志的磁盘占用和网络传输开销，尤其在主备同步场景中效果显著。
*   <strong>一致性校验</strong>：通过开启 `wal_consistency_checking` 参数，系统会在 WAL 记录中加入修改缓冲区的全页映像及其校验和。在重放日志时，系统会验证修改后的缓冲区是否符合存储的映像。这为数据一致性提供了额外的保障，尤其适用于对数据完整性要求极高的金融、电信等场景。

## 结语

WAL 参数调优不是简单的“越大越好”或“越小越好”，而是在 I/O 开销、磁盘空间和恢复时间之间寻找最佳平衡点。理解其底层机制，结合业务特征进行微调，是每一位数据库内核专家必备的基本功。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
