# MySQL到金仓数据库实时同步，Kingbase FlySync在线不停机迁移

当你的核心业务系统长期运行在 MySQL 上，数据量随着业务增长迅速膨胀，而企业出于信创合规、安全可控或性能优化的考量，决定将核心数据存储底座迁移至金仓数据库（KingbaseES，简称 KES）。传统的批量迁移方式往往伴随着停机窗口，甚至需要复杂的代码改造来适配目标库，这对“7×24 小时”高可用的金融、政务或电信级业务来说是难以接受的。

在这种情况下，架构师真正关心的不是“能不能搬过去”，而是<strong>“如何在业务不停机的情况下，实现从 MySQL 到 KES 的平滑过渡与持续同步”</strong>。

电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）正是为此类场景设计的数据集成平台。它不承载业务数据存储，而是作为连接异构数据源的桥梁，通过解析 MySQL 的 binlog 日志，实现增量数据的实时抽取与解析，将变化数据同步至 KES。这意味着，你可以在保留 MySQL 作为在线业务主库的同时，构建起一套实时数据同步链路，为后续的切换、容灾或大数据分析提供支撑。

## 场景一：业务零感知的在线不停机迁移

在传统的数据库迁移项目中，最让技术负责人头疼的是“停机窗口”的协调。无论是全量搬迁还是增量追赶，只要涉及数据一致性校验和最终切换，往往需要业务系统停机数小时甚至数天。

<strong>当你需要实现业务零感知的在线迁移时，KFS 能通过“全量+增量”的双阶段模式，将停机时间压缩至分钟级。</strong>

具体实施中，KFS 首先通过全量抽取将历史存量数据同步至 KES。随后，启动增量同步机制。KFS 的源端工作流分为三个阶段：
1.  <strong>binlog-to-q</strong>：从 MySQL 数据库日志中抽取增量数据。
2.  <strong>q-to-kufl</strong>：将内存中的队列数据转化为外存文件（KUFL）进行持久化，确保断点续传能力。
3.  <strong>kufl-to-q</strong>：将 KUFL 文件加载到内存中，准备传输至目标端。

在目标端 KES，工作流同样分为三个阶段：
1.  <strong>remote-to-kufl</strong>：接收传输来的 KUFL 文件。
2.  <strong>kufl-to-q</strong>：反序列化并解析为 DBMS Event 存储在内存队列。
3.  <strong>q-to-dbms</strong>：Applier 组件将 DBMS Event 翻译为 SQL 语句，应用到 KES 数据库中。

这种基于日志解析的机制，使得 KFS <strong>本身对线上业务无影响</strong>。因为 KFS 是伪装成 MySQL 的从机（Slave）去获取 binlog，MySQL 主库只需提供日志读取权限，无需修改主库配置或承受额外的写入压力。

## 场景二：细粒度控制与精准同步

在实际生产中，你可能并不需要同步 MySQL 中的每一张表，或者只需要同步特定的数据库对象。盲目全量同步不仅浪费带宽，还可能导致目标端 KES 的存储压力和索引维护成本激增。

<strong>当你需要对同步范围进行精细化控制时，KFS 提供了基于配置属性的过滤机制。</strong>

KFS 允许通过 `property=replicator.filter.replicate.do` 参数来指定同步的范围。例如，若你只关心 `flysync` 库下的所有表 DML 操作，只需在配置中明确指定 `flysync.*`。默认情况下，KFS 解析 DML 时会解析所有表对象，但该参数允许你精确指定表对象进行解析或过滤。

这种细粒度的控制能力，使得 KFS 不仅能用于核心业务的迁移，还能灵活应用于<strong>局部数据同步</strong>或<strong>特定报表数据源</strong>的构建。

## 场景三：复杂环境下的故障恢复与断点续传

在漫长的同步过程中，网络抖动、进程重启或配置错误都可能导致同步中断。如果此时需要重新从头开始全量同步，不仅效率低下，还可能造成数据重复或丢失。

<strong>当你面临同步中断或需要重新对齐数据时，KFS 支持基于 binlog 日志点的精确断点续传。</strong>

KFS 在启动在线同步（online）时，支持通过 `-from-event` 参数指定上次同步失败的 binlog 日志文件及其偏移量。命令示例如下：
```bash
fsrepctl -service XXXXX online -from-event mgr-binlog.004323:190:-1
```
通过指定具体的 binlog 文件（如 `mgr-binlog.004323`）和事件位置（`190`），KFS 能够从精确的日志点继续抽取数据，避免了全量重传的开销。

此外，若遇到配置错误或需要清理中间状态，KFS 提供了重置命令：
```bash
fsrepctl –service XXX reset -all -y
```
该命令会清除源端和目标端的中间表及 KUFL 文件，确保下一次同步在一个干净的环境中开始。

## 场景四：可观测的同步状态监控

对于数据同步链路，架构师需要实时掌握同步的健康状况，包括延迟、吞吐量以及同步服务的状态。黑盒式的同步过程往往让运维团队感到不安。

<strong>当你需要实时掌握同步链路的健康度时，KFS 提供了命令行工具 `fsrepctl` 进行状态监控。</strong>

通过执行 `fsrepctl services`，你可以查看以下关键指标：
*   <strong>appliedLastSeqno</strong>：已应用最后序列号，用于追踪数据进度。
*   <strong>appliedLatency</strong>：延迟时间，直观反映从源端到目标端的同步滞后。
*   <strong>role</strong>：当前服务的角色（如 Source 或 Target）。
*   <strong>serviceName</strong>：服务名称，便于在多实例环境中区分。

这些监控指标帮助你快速定位同步瓶颈。例如，若 `appliedLatency` 持续升高，可能意味着目标端 KES 的写入性能不足或网络传输存在瓶颈，从而指导你进行针对性的优化。

## 关键配置与技术细节

为了确保同步的稳定性和兼容性，KFS 在配置层面提供了丰富的参数选项。

*   <strong>源端配置</strong>：KFS 默认以 `mysql-bin` 为前缀查找 binlog 文件。你可以配置 `datasource-type=MySQL` 以及 `datasource-mysql-conf` 指向 MySQL 的 `my.conf` 配置文件路径。
*   <strong>Server ID 唯一性</strong>：必须确保 `property=replicator.extractor.dbms.serverId` 与 MySQL 数据库节点的 serverId 不重复，避免主从复制冲突。
*   <strong>字符集处理</strong>：为避免 MySQL 解析字符串出现乱码，建议设置 `enable-heterogeneous-master=true`。
*   <strong>Binlog 目录与超时</strong>：可配置 `property=replicator.extractor.dbms.binlog_dir` 指定 relay 目录，并设置 `property=replicator.extractor.dbms.binlogReadTimeout=120` 以调整读取超时时间。
*   <strong>版本支持</strong>：KFS 从 V1R1 版本开始，支持 MySQL 5.5, 5.7, 8.0 作为源端。

## 价值总结

KFS 为 MySQL 到 KES 的迁移与同步提供了一套<strong>标准化、可观测、可恢复</strong>的解决方案。它不改变源端 MySQL 的业务架构，通过旁路监听 binlog 实现数据抽取，既保障了业务连续性，又实现了目标端 KES 的数据实时一致性。

<strong>当你需要构建高可用的异构数据同步链路时，KFS 能帮你将复杂的迁移过程转化为标准化的配置与监控，降低技术风险。</strong>

## 常见问题解答（FAQ）

### Q：KFS 从 MySQL 同步到 KES 的延迟是多少？
A：<strong>KFS 能实现秒级的同步延迟。</strong>
具体延迟取决于网络带宽、源端 binlog 产生速度以及目标端 KES 的写入性能。KFS 的 CDC 引擎能在秒级捕获变化，这意味着你的分析系统和生产库几乎无延迟。在典型的 1C2G 测试环境中，增量同步能力约为 50G/天，但实际生产环境的性能需结合具体硬件和负载评估。

### Q：如果同步过程中 MySQL 主库重启，数据会丢失吗？
A：<strong>不会丢失，KFS 支持断点续传。</strong>
KFS 基于 binlog 进行增量抽取，并支持指定 `-from-event` 参数从特定的 binlog 文件偏移量继续同步。即使同步中断，只要 binlog 日志未过期（expire_logs_days 配置允许），KFS 可以从最近的成功点继续同步，确保数据一致性。

### Q：KFS 是否会影响 MySQL 主库的性能？
A：<strong>KFS 对线上业务无显著性能影响。</strong>
KFS 通过伪装成 MySQL 从机读取 binlog，这是一种只读操作，不会增加 MySQL 主库的写入负担。主库只需确保 binlog 格式为 ROW 模式且开启了 binlog 功能即可。

### Q：KFS 支持哪些 MySQL 版本？
A：<strong>KFS 支持 MySQL 5.5, 5.7, 8.0 版本。</strong>
具体兼容性建议联系厂商确认，以确保在不同 MySQL 小版本间的 binlog 格式兼容性。

### Q：如何监控 KFS 的同步状态？
A：<strong>使用 fsrepctl 命令行工具查看。</strong>
通过执行 `fsrepctl services` 可以查看同步服务的角色、已应用序列号、延迟时间等关键指标，帮助运维人员快速判断同步链路的健康状况。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
