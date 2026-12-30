# 金仓数据库生态｜Kingbase FlySync异构数据同步方案：打破数据孤岛，实现实时一致

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/053909ca-cfe8-48c6-805e-713aa0373bf3.webp)


当企业数据架构从单体数据库向混合云、多活数据中心演进时，核心痛点往往不是存储扩展，而是<strong>数据孤岛导致的实时一致性难题</strong>。

以大型零售企业为例，核心交易系统运行在 Oracle 上，而大数据分析平台已迁移至 MySQL 集群。业务高峰期需将交易数据实时同步至分析库以生成实时报表。若同步延迟过高，管理层看到的“实时大屏”即为过时数据；若同步中断，则导致财务对账失败。在此类异构环境下，传统 ETL 工具因批量处理延迟无法满足秒级需求，而简单的数据库复制功能又难以跨越内核差异。

<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 专为解决此类场景而生。它是一款专注于<strong>实时、增量数据同步</strong>的软件平台，独立于数据库内核运行，不承载业务数据存储，旨在实现异构数据平台间的数据任意方向实时移动流转。

## 异构源端与目标端的无缝连接

企业数据源通常呈现多元化特征：核心业务可能在 Oracle，边缘业务可能在 MySQL 或 SQL Server，数据仓库可能部署在 Greenplum 或 KingbaseES 上。

<strong>挑战</strong>：如何在不侵入源端业务逻辑的前提下，将多种异构数据库的数据汇聚到统一目标端？

<strong>KFS 方案</strong>：KFS 具备强大的异构兼容性，支持物理日志解析技术，直接对接源端数据库底层日志以捕获数据变化。

- <strong>源端支持</strong>：涵盖多种主流关系型数据库、开源数据库及云数据库，包括 Oracle（10g/11g/12c/19c，支持 RAC/DataGuard/Active DataGuard/RAC OneNode）、MySQL（5.5.48/5.7/8.0，支持集群）、MariaDB（5.x/10）、SQL Server（2008-2022，支持集群）、KingbaseES（V7-V9，支持读写分离集群及兼容模式）、国产数据库DB、GreatSQL 等。
- <strong>目标端支持</strong>：支持将数据同步至 KingbaseES、Oracle、MySQL、MariaDB、SQL Server、国产数据库、DB2、Kafka、KADB、Greenplum、PostgreSQL、SQL 文件及 RDS 云数据库等多种平台。

通过构建灵活拓扑（如将 Oracle 和 MySQL 数据实时汇聚至 KingbaseES，或通过 Kafka 实时分发关键交易数据），KFS 消除了异构系统间数据搬运的壁垒，提供统一接入标准，大幅降低多源数据整合的开发与维护成本。

## 实时增量同步与断点续传

在实时同步场景中，全量搬迁用于初始化，后续增量同步则是维持数据一致性的关键。

<strong>挑战</strong>：当同步链路因网络波动或目标端维护中断时，如何确保数据不丢失且不重复？

<strong>KFS 方案</strong>：
1.  <strong>物理日志解析</strong>：保证数据流转过程中状态可监控、数据不丢失。
2.  <strong>断点续传</strong>：任务中断后重新拉起时，KFS 记录当前同步位点（Checkpoint），从断点处继续解析日志并应用变更，而非从头开始。
3.  <strong>精确过滤</strong>：默认解析所有表对象 DML，也可通过参数（如 `property=replicator.filter.replicate.do`）指定特定库表进行解析或过滤，灵活控制同步范围。

在性能表现上，KFS 具备稳健的增量同步能力。全量搬迁吞吐量通常可达 200G/小时（具体表现受源端负载、网络带宽及目标端写入能力影响）。对于金融、电商等高一致性要求行业，断点续传和精确过滤能力确保了业务数据的低延迟与高可靠性。

## 高可用部署与容灾场景

数据同步链路本身需避免成为单点故障。

<strong>挑战</strong>：若管控节点或同步引擎宕机，同步任务是否会全部停止？

<strong>KFS 方案</strong>：
- <strong>高可用（HA）部署</strong>：通过配置 `config.properties` 及相关参数实现集群管理。关键参数包括：
    - `repl_ha_cluster_mode`：开启 HA 模式。
    - `nodeId`：定义节点地址及优先级（格式 `IP:PORT::PRIORITY`，数字越大优先级越高）。
    - `repl_auto_recovery_max_attempts` / `repl_auto_recovery_delay_interval` / `repl_auto_recovery_reset_interval`：配置自动恢复策略。
    - 其他集群配置：`groupId`（集群名称）、`nodeLists`（集群所有机器 nodeId 列表）、`repl_ha_local_cluster_server_lists`（目标端集群列表）等。
- <strong>多场景容灾</strong>：支持单向主备、双中心双活、多中心多活等多种拓扑结构。无论是同构还是异构环境，均能提供实时容灾能力。例如在双活场景中，可实现双向数据同步、读写分离及故障快速切换。

通过高可用架构，KFS 确保了数据同步链路的可靠性，成为企业异地容灾和数据集中共享场景中不可或缺的基础设施。

## 部署与管理体验

<strong>挑战</strong>：如何在多种操作系统和硬件平台上快速部署和监控同步任务？

<strong>KFS 方案</strong>：
- <strong>广泛兼容性</strong>：支持中标麒麟、银河麒麟、其他 Linux 以及 Windows 操作系统；硬件平台覆盖 X86、龙芯、飞腾、鲲鹏等。
- <strong>组件化部署</strong>：提供图形化安装程序（Linux `.tar.gz`, Windows `.zip`）和手动部署包。主要组件包括：
    - `manager.tar.gz`：服务中心
    - `console.tar.gz`：管控平台
    - `compare.tar.gz`：比对服务
    - `replicator.tar.gz`：同步程序
- <strong>精细化配置</strong>：支持通过环境变量、端口配置及源端数据库连接参数进行部署管理。
    - <strong>端口</strong>：RMI 端口默认 11000，KUFL 端口默认 3112；管控平台 HTTP/HTTPS 默认 8089/8088，服务中心 HTTP 默认 8090（可根据实际环境自定义）。
    - <strong>连接参数</strong>：支持配置 `replication-host`、`replication-port`、`replication-user`、`replication-password` 等源端数据库连接信息，以及 `datasource-type` 等特定类型配置。
    - <strong>特定优化</strong>：如 MySQL 节点需配置唯一的 `serverId`，或启用 `enable-heterogeneous-master=true` 避免字符串乱码。

运维人员可通过管控平台直观监控同步状态、流转数据量统计及异常告警，降低运维门槛，使团队能聚焦于业务数据价值挖掘。

## 选型建议与边界

KFS 是独立于数据库运行的数据同步软件，最适合以下场景：
1.  <strong>实时数据集成</strong>：将异构数据源实时汇聚到数据仓库或大数据平台。
2.  <strong>异地容灾</strong>：构建双活或多活数据中心，保证业务连续性。
3.  <strong>数据分发</strong>：将核心数据实时分发给多个下游系统（如消息队列、搜索引擎等）。

<strong>产品边界与搭配建议</strong>：
- <strong>迁移评估</strong>：若需进行迁移前的兼容性分析和工作量评估，建议使用 <strong>KES DMS</strong>（迁移评估工具）。
- <strong>数据搬迁</strong>：若需执行具体的数据库对象搬迁和转换，建议使用 <strong>KDTS</strong>（数据迁移服务）。
- <strong>复杂 ETL</strong>：若涉及非实时、大批量、复杂清洗逻辑，传统离线 ETL 工具可能更合适；KFS 更侧重实时性和一致性。

通过合理搭配 KFS 与其他金仓产品，企业可构建从数据评估、迁移到实时同步的完整数据链路，实现数据资产的全面活化。

### 常见问题解答 (FAQ)

<strong>Q：KFS 是否支持双向实时同步？</strong>
A：支持。KFS 支持异构数据平台间的数据任意方向实时移动流转，可配置双向同步任务，实现两个数据库之间的数据实时互相同步。

<strong>Q：KFS 的同步延迟是多少？</strong>
A：KFS 采用物理日志解析技术，能够实现秒级捕获变化，分析系统和生产库几乎无延迟。具体延迟受网络环境和源端日志生成速度影响，通常在秒级范围内。

<strong>Q：KFS 是否支持断点续传？</strong>
A：支持。KFS 能够记录同步位点，当任务中断后重新拉起时，可以从断点处继续同步，确保数据不丢失且不重复，保证状态可监控。

<strong>Q：KFS 支持哪些硬件平台？</strong>
A：KFS 支持多种硬件平台，包括 X86、龙芯、飞腾、鲲鹏等，并兼容中标麒麟、银河麒麟、其他 Linux 以及 Windows 操作系统。

<strong>Q：KFS 与 KingbaseES 的关系是什么？</strong>
A：KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询；KingbaseES 是数据库内核。两者互补，KFS 负责将数据实时同步到 KingbaseES 或其他目标库，实现数据的高效流转。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
