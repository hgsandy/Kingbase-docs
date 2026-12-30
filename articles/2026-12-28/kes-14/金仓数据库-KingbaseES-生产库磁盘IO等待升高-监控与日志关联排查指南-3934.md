# 金仓数据库（KingbaseES）生产库磁盘IO等待升高：监控与日志关联排查指南

当金仓数据库（KingbaseES）生产环境出现磁盘IO等待时间持续升高时，核心结论是：必须通过关联系统级IO统计指标（如iowait、await）与数据库内部等待事件（如`latch free`、`buffer busy`、`direct path write`）及OS层I/O监控数据，定位瓶颈是源于底层存储硬件故障（如延迟抖动、坏道、控制器拥塞），还是数据库并发写入压力过大（如大量日志刷盘、检查点冲击、临时表空间争用）。若日志显示大量`IO Error`或`Timeout`且伴随系统`iowait`飙升，多为存储层故障；若数据库日志显示高频`checkpoint`或`wal writer`等待且系统`iowait`平稳但`await`极高，则多为写入压力过大。

## 监控指标采集与日志关联机制

排查的第一步是建立系统层与数据库层的指标关联视图。在金仓数据库运维中，需同时监控操作系统层面的`iostat`指标和KingbaseES内部的`pg_stat_activity`及等待事件统计。

首先，在OS层，重点监控`iowait`（CPU等待IO的时间比例）、`await`（平均IO请求等待时间）和`svctm`（服务时间）。若`iowait`持续高于10%-20%，且`await`值显著高于基线（例如超过50ms），表明系统层面存在IO瓶颈。其次，在KingbaseES内部，需关注`pg_stat_database`中的`blks_read`、`blks_hit`比率，以及`pg_stat_activity`中`state`为`active`且`wait_event`类型非空的会话。特别需要注意的是`direct path write`和`buffer busy`事件，前者通常指向大对象或临时表的直接写入，后者指向数据块争用。

关联机制的核心在于时间戳对齐。将OS层的`iostat`采样时间点（如每5秒一次）与KingbaseES的`pg_stat_activity`快照时间点进行比对。如果两者在时间轴上呈现同步峰值，即OS `iowait`升高时，KingbaseES中大量会话处于`waiting`状态，且`wait_event`多为文件IO相关，则初步判定为IO瓶颈。此时，需结合KingbaseES的日志文件（`pg_log`），查看同一时间段内是否有大量的`checkpoint`完成记录或`WAL`归档延迟警告。这种“系统IO高+数据库等待高+日志频繁刷盘”的组合，是典型的写入压力过大特征。反之，若系统`iowait`正常，但`await`极高且伴随少量`IO Error`日志，则指向存储硬件异常。

## 实施步骤：存储层故障诊断

若怀疑是存储层故障，实施步骤应侧重于硬件健康度与I/O路径的隔离测试。

第一步，执行操作系统级的磁盘健康检查。使用`smartctl -a /dev/sdX`查看磁盘SMART信息，重点关注`Reallocated_Sector_Ct`（重映射扇区计数）、`Current_Pending_Sector`（当前待映射扇区）和`Offline_Uncorrectable`（离线不可校正错误）。若这些指标非零或持续增长，直接证明存储介质存在物理坏道或隐患，需立即更换磁盘或阵列盘。

第二步，分析I/O延迟的稳定性。使用`iostat -x 1`持续观察`%util`（利用率）和`await`。如果`%util`接近100%但`await`波动剧烈（如从10ms跳变至500ms），这通常是存储控制器拥塞、光纤链路丢包或RAID卡故障的表现，而非单纯的负载过高。此时，检查OS日志`dmesg`和`/var/log/messages`，查找是否有`I/O error`、`reset SCSI bus`或`path fail`等内核报错。金仓数据库在遇到底层IO错误时，会在日志中抛出`could not write to file`或`could not read from file`的错误信息，这些错误通常伴随具体的LBA（逻辑块地址）信息，有助于定位具体故障扇区。

第三步，隔离测试。如果条件允许，将KingbaseES的数据目录迁移至另一块独立磁盘或临时挂载的SSD上，重启实例并施加相同负载。若IO等待时间恢复正常，则确认为原存储路径的硬件或配置问题。此步骤需以实际环境测试为准，确保迁移过程中数据一致性。

## 实施步骤：数据库并发写入压力诊断

若排除硬件故障，需深入分析KingbaseES内部的写入机制是否过载。

第一步，检查检查点（Checkpoint）配置与频率。KingbaseES的`postgresql.conf`中，`checkpoint_completion_target`和`max_wal_size`参数直接影响刷盘行为。如果`checkpoint_completion_target`设置过低（如默认值0.5），或`max_wal_size`设置过小，会导致频繁的检查点触发，引发瞬时大量WAL（预写日志）刷盘，造成IO等待飙升。查看KingbaseES日志，若发现大量`LOG: checkpoint starting: time`和`LOG: checkpoint complete`记录密集出现，且伴随`WAL writer`进程的`wait_event`为`WALWrite`，则确认为检查点压力过大。

第二步，分析大事务与临时对象。使用`pg_stat_statements`或`pg_stat_activity`查找执行时间长、读取/写入块数多（`shared_blks_read`/`shared_blks_written`高）的会话。特别关注包含大量`INSERT`、`UPDATE`或临时表操作的SQL。如果存在未优化的全表扫描或大事务未提交，会导致Undo/Redo日志堆积，进而引发`buffer busy`等待。在金仓数据库中，可通过`sys_stat_activity`视图监控长事务，若发现事务持续时间超过阈值（如5分钟），且伴随大量IO等待，需考虑优化SQL或调整事务粒度。

第三步，评估归档与备份压力。如果数据库开启了WAL归档，且归档目标为慢速网络存储，归档进程`wal sender`可能会阻塞WAL写入，导致主进程等待。检查KingbaseES日志中是否有`LOG: archive command failed with exit code 1`或`LOG: could not send data to client: Connection reset by peer`等错误。同时，监控`pg_stat_archiver`视图，查看`last_archived_wal`和`last_archived_time`，判断归档是否滞后。

## 验证方法与风险提示

验证排查结果需采用对比测试法。对于存储故障，更换磁盘或调整RAID策略后，观察`iostat`的`await`是否恢复至基线水平（如<10ms），并确认KingbaseES日志中不再出现IO错误。对于写入压力，调整`checkpoint_completion_target`至0.9，增加`max_wal_size`，或优化慢SQL后，观察`pg_stat_activity`中的等待事件是否从`WALWrite`/`buffer busy`转变为`client_read`或`idle`，且整体响应时间下降。

风险提示方面，首先，严禁在生产高峰期直接重启KingbaseES实例以“刷新”IO状态，这可能导致数据丢失或长时间不可用。其次，调整WAL相关参数时，需评估磁盘空间是否足够容纳增大的`max_wal_size`，避免磁盘写满导致数据库挂起。最后，若确认为存储硬件故障，应立即启用高可用架构（如KingbaseES HA集群）进行主备切换，确保业务连续性，切勿在故障磁盘上继续写入，以免数据损坏扩散。所有变更操作需提前备份配置文件和数据，并经过预生产环境验证。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
