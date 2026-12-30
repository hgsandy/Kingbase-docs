# 金仓数据库生态｜FlinkCDC集成KingbaseES，Kingbase FlySync如何实现亚秒级数据同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/10527514-2656-4c33-a637-eed0fb8b5d84.webp)


在构建实时数据仓库或流处理平台时，架构师们常面临一个棘手的问题：<strong>如何以最小成本接入国产数据库（KingbaseES）的实时变更数据？</strong> 传统方案往往依赖复杂的日志解析工具或昂贵的商业软件，且配置繁琐，难以融入现有的 Apache Flink 生态。

当你需要实时追踪数据库变更，并将 KingbaseES（KES）数据无缝接入到已有的 FlinkCDC 或 Debezium 平台时，电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）提供了一条高效的国产化替代路径。KFS 并非替代 Flink，而是作为<strong>独立于数据库运行的数据同步软件</strong>，通过原生连接器插件，协助你实现亚秒级的数据捕获与同步，打通业务系统间的数据孤岛。

## 场景：国产化替代与现有Flink生态融合

许多企业在推进信创转型时，数据库从 Oracle/MySQL 迁移至 KingbaseES，但上游的实时计算平台（基于 Flink）早已搭建完成。此时，新增的 KES 数据库无法直接复用旧的连接配置，若重新开发连接器或购买昂贵的第三方组件，不仅周期长，还面临兼容性问题。

<strong>问题</strong>：如何在保留现有 FlinkCDC/Debezium 架构不变的前提下，实现对 KES 的实时数据捕获？

<strong>KFS 方案</strong>：KFS 提供了专为金仓数据库设计的原生 FlinkCDC 集成插件（`flink-sql-connector-kingbase-cdc`）。你无需重写 Flink 作业代码，只需在 KFS 中配置该插件，即可让新增的 KES 数据源像 MySQL 或 PostgreSQL 一样，被 Flink 识别并捕获。

<strong>价值</strong>：这意味着你的分析系统和生产库几乎无延迟地同步，同时实现了<strong>对传统商业方案的国产化替代</strong>，降低了授权成本并提升了数据自主可控性。

## 核心能力：原生集成与亚秒级同步

KFS 的定位是异构数据同步，它不承载业务数据存储，而是专注于数据流动的管道。在集成 FlinkCDC 的场景下，其核心优势在于“即插即用”的兼容性与高性能的日志捕获能力。

### 1. 原生连接器集成

KFS 支持使用原生 FlinkCDC 集成金仓连接器插件。当你需要在 Flink SQL 中读取 KES 数据时，KFS 提供的插件可以直接替换或增强传统的 PG 插件（如 wal2json）。

<strong>适用条件</strong>：
- <strong>License 配置</strong>：KES 数据库 License 需启用“逻辑复制”功能。
- <strong>参数配置</strong>：在 `kingbase.conf` 中，`wal_level` 配置需设置为 `logical` 级别，以确保数据库能输出足够详细的 WAL 日志供 CDC 解析。

这种集成方式避免了硬编码适配，使得 KFS 能够灵活地将新增的 KES 数据库接入到客户已有的 FlinkCDC、Debezium 等数据同步平台中。

### 2. 亚秒级同步时延

对于实时大屏、风控反欺诈或即时推荐等场景，数据延迟是致命伤。KFS 通过高效的日志捕获引擎，实现了<strong>亚秒级的同步时延</strong>。

在典型配置下，KFS 能够实时捕获数据的增加、更新和删除变化，并同步至 Flink 表。这种低延迟特性意味着你的数据仓库能够近乎实时地反映生产库的状态，为实时决策提供数据支撑。

> <strong>注意</strong>：同步性能受网络带宽、源端 WAL 生成速率及目标端消费能力影响。在 1C2G 测试环境下，增量同步能力约为 50GB/天；全量搬迁对外口径为 200GB/小时。具体性能需结合现场实际硬件与数据量评估。

## 实施步骤：从配置到同步

将 KFS 与 FlinkCDC 集成并非黑盒操作，而是一个标准化的配置过程。以下是基于 KFS 能力基线的实施逻辑：

### 第一步：环境准备与前置检查

在开始之前，请确保 KES 源端满足以下硬性条件：
1.  <strong>逻辑复制启用</strong>：确认数据库 License 已包含逻辑复制权限。
2.  <strong>WAL 配置</strong>：登录 KES，修改 `kingbase.conf`，将 `wal_level` 设为 `logical`，并重启数据库或重载配置。
3.  <strong>Flink 环境</strong>：准备 Apache Flink 环境（如版本 1.15.4 及以上），确保集群网络可达 KES 数据库端口。

### 第二步：KFS 插件配置与接入

在 KFS 管理控制台或通过 API 配置新的数据源：
1.  <strong>选择源类型</strong>：在 KFS 中选择支持 FlinkCDC 集成的模式。
2.  <strong>加载插件</strong>：指定 `flink-sql-connector-kingbase-cdc` 插件路径或依赖。
3.  <strong>连接参数</strong>：填入 KES 的 IP、端口、用户名、密码及数据库名。

此时，KFS 充当了 KES 与 Flink 之间的“翻译器”，屏蔽了底层 WAL 日志的复杂解析细节。

### 第三步：Flink SQL 建表与测试

在 Flink SQL 客户端中，使用 KFS 提供的连接器 DDL 创建源表。例如：

```sql
CREATE TABLE kingbase_source (
    id INT,
    name STRING,
    update_time TIMESTAMP
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'your-kes-ip',
    'port' = '54321',
    'username' = 'your_user',
    'password' = 'REDACTED',
    'database-name' = 'your_db',
    'schema-name' = 'your_schema',
    'table-name' = 'your_table'
);
```

执行查询验证数据是否实时流入。KFS 会实时捕获变更并推送至 Flink 作业。

## 边界与注意事项

KFS 是强大的同步工具，但并非万能钥匙。在规划架构时，需明确其适用边界：

*   <strong>异构支持广泛</strong>：KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。除了 KES，它也支持 PostgreSQL、MySQL、Oracle 等作为源端或目标端，支持日志捕获和逻辑同步。
*   <strong>非数据库内核</strong>：KFS 不负责数据库的查询优化、事务管理或存储引擎调优。它只关心“数据怎么从 A 流到 B”。
*   <strong>版本独立性</strong>：KFS 的版本序列与 KingbaseES 数据库产品相互独立。具体的兼容性矩阵（如 KFS 版本与 Flink 版本、KES 版本的对应关系）需参考官方最新文档，缺失时建议联系厂商确认。
*   <strong>故障排查</strong>：集成过程中若遇到连接超时或解析错误，首先检查 `wal_level` 是否为 `logical`，以及网络防火墙是否放行数据库端口。

## 总结

当你的企业正在经历数据库国产化转型，或需要构建低延迟的实时数据链路时，<strong>KFS 与 FlinkCDC 的集成提供了一条成熟、高效且自主可控的路径</strong>。它既保留了 Flink 生态的灵活性，又解决了 KES 数据实时接入的痛点，实现了亚秒级的数据同步价值。

### Q：KFS 集成 FlinkCDC 是否支持全量加增量同步？
A：支持。KFS 具备全量初始化和增量实时同步能力。在首次同步时，KFS 可读取历史数据进行全量搬迁（对外口径约 200GB/小时）；随后自动切换至增量同步模式，通过捕获 WAL 日志实现数据的实时更新，确保源端与目标端数据一致性。

### Q：KFS 能否替代 OGG 实现 KES 到异构数据库的同步？
A：可以。KFS 是异构数据同步软件，专门用于解决不同数据库之间的数据流动问题。它可以替代 OGG、Qlik、Shareplex 等国外商业同步工具，将 KES 或其他源库的数据同步至 MySQL、Oracle 或数仓中，且无需改变底层同步逻辑。

### Q：集成 FlinkCDC 对 KES 数据库性能有影响吗？
A：影响可控。KFS 通过逻辑复制（Logical Replication）捕获数据，属于读取操作，不会锁表或阻塞 DML 事务。但需确保 `wal_level` 设为 `logical` 后，WAL 日志生成量增加，建议监控磁盘 I/O 和网络带宽，避免因日志刷盘压力影响主业务性能。

### Q：KFS 支持哪些版本的 Flink 和 KingbaseES？
A：KFS 兼容主流版本的 Apache Flink（如 1.15.x 及以上）和 KingbaseES V9 系列。由于 KFS 版本与数据库版本独立，具体兼容性建议参考官方发布的版本兼容性矩阵。若使用较旧版本（如 V8），需确认插件是否已适配该内核版本。

### Q：KFS 的同步时延具体是多少？
A：在标准网络环境和常规数据量下，KFS 可实现亚秒级同步时延。实际延迟取决于源端事务提交频率、网络 RTT 及 Flink 消费速度。在 1C2G 测试环境中，增量同步吞吐量约为 50GB/天。对于极高吞吐场景，建议进行专项压测以确认具体延迟指标。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
