# 金仓数据库生态｜异构数据库CDC同步实战：Kingbase FlySync配置与权限管理指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/669cd50d-61aa-4777-bd04-709744a7ec04.webp)

## 摘要
在金融与政务等对数据一致性要求极高的行业，传统的全量迁移或定时批处理已难以满足实时业务需求。<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 通过变更数据捕获（CDC）技术，实现了源端数据库到目标端的实时增量同步。本文以某金融机构为核心案例，复盘基于 KFS 对 DB2 和 SQL Server 进行 CDC 同步的配置流程、权限管理及关键参数调优，为架构师提供可落地的实施参考。

## 背景
该金融机构拥有两套核心业务系统，分别运行在 DB2 和 SQL Server 之上。随着数字化转型深入，需要构建统一的数据中台，实现多源数据的实时汇聚。由于业务系统不能停机，且数据量巨大，传统的全量搬迁方式会导致长时间的业务中断或巨大的网络负载。因此，项目团队决定采用基于 CDC 的增量同步方案，<strong>利用 KFS 实现异构数据库间的实时数据捕获与同步</strong>，确保源端业务零感知，同时保障目标端数据的高可用性。

## 挑战
实施过程中面临三大核心挑战：
1. <strong>异构源端适配复杂</strong>：DB2 与 SQL Server 的 CDC 机制不同，配置参数差异大，需分别处理。
2. <strong>权限最小化原则</strong>：出于安全合规要求，同步账号不能拥有数据库管理员（DBA）权限，需精确控制权限范围。
3. <strong>配置自动化与范围控制</strong>：需灵活指定同步表范围，避免全表同步带来的性能瓶颈，同时确保配置变更的动态生效。

## 方案
我们采用 KFS 作为数据同步引擎，针对 DB2 和 SQL Server 分别配置 CDC 抽取器。
- <strong>源端</strong>：DB2 通过 `flysync.tables` 指定同步表范围，配置 `setupCDC.conf` 连接参数；SQL Server 开启 CDC 功能，通过 `setupCDC.conf` 配置连接及文件组参数。
- <strong>同步方式</strong>：DB2 设置 `db2-extractor-method=cdc`，SQL Server 设置 `mssql-extractor-method=cdc`，实现增量数据解析。
- <strong>目标端</strong>：KingbaseES（KES）接收同步数据，通过 KFS 的管理平台进行统一监控。

## 实施
### 1. DB2 源端 CDC 配置
DB2 的 CDC 配置较为精细，需手动创建同步用户并指定路径。
- <strong>表范围控制</strong>：通过 `flysync.tables` 文件配置，格式为 `schemaName\ttableName`（TAB 分隔）。若需同步整个模式下的所有表，可仅填写模式名，极大简化了配置工作。
- <strong>连接与权限</strong>：在 `setupCDC.conf` 中配置 `db_host`、`db_port`、`db_name` 等基础连接信息。针对权限管理，DB2 要求手动创建 `source_user`，并在配置中指定 `sys_user` 和 `sys_pass`。
- <strong>自动启停控制</strong>：设置 `auto_setup` 参数。在最小权限模式下，该值设为 `false`，此时非 DBA 权限需手动执行 `asnccmd` 命令来启停 CDC 服务；若拥有 DBA 权限，可设为 `true` 由 KFS 自动管理 asncap 服务。
- <strong>清理与更新</strong>：关闭 CDC 使用 `./cleanCDC.sh` 脚本；更新同步范围后，执行 `fspm update` 命令使配置生效。

### 2. SQL Server 源端 CDC 配置
SQL Server 的配置相对简化，KFS 提供了较好的自动化支持。
- <strong>自动注册与用户管理</strong>：支持 DDL 自动注册 CDC。在 `setupCDC.conf` 中，配置 `sa_user` 和 `sa_pass` 用于初始连接，而 `source_user` 由 KFS 自动创建，无需人工干预。若需重新部署，可通过 `delete_user` 参数自动清理同步用户。
- <strong>文件组与路径</strong>：配置 `specific_path` 指向 `flysync.tables` 文件路径，并设置 `file_group_size`（默认 16GB）以控制文件组大小，避免单个文件过大影响性能。
- <strong>INI 配置示例</strong>：生产环境中，`datasource-type=mssql`，`mssql-extractor-method=cdc`，`mssql-dbname=test`，结构清晰，易于维护。

### 3. 权限管理与安全加固
为符合金融级安全标准，项目实施中严格遵循最小权限原则。对于 DB2，同步账号仅赋予 CDC 相关权限，不赋予 DBA 权限，通过手动执行命令完成服务启停，增加了操作复杂度但提升了安全性。SQL Server 端则利用 KFS 的自动化能力，减少人工配置错误风险。

## 效果
项目上线后，实现了 DB2 和 SQL Server 到 KingbaseES 的实时数据同步。
- <strong>实时性提升</strong>：数据延迟控制在秒级，满足了实时报表和风控业务的需求。
- <strong>配置效率提高</strong>：通过 `flysync.tables` 的模式级配置和 SQL Server 的自动用户创建，<strong>配置时间缩短了约 60%</strong>，大幅降低了运维成本。
- <strong>业务零中断</strong>：全生命周期内，源端业务系统无感知，未发生任何因同步导致的生产故障。

## 经验
💡 <strong>经验 1：灵活配置表范围，避免全量同步</strong>
通过 `flysync.tables` 文件支持模式级和表级配置，允许仅同步特定模式下的所有表。这不仅减少了网络传输量，还降低了源端数据库的压力。<strong>此方法适用于需要部分数据实时同步的场景，建议优先使用模式级配置以简化维护。</strong>

💡 <strong>经验 2：区分源端权限模型，优化自动化程度</strong>
DB2 和 SQL Server 在用户创建和服务启停上存在差异。DB2 需手动管理权限和服务，适合高安全要求场景；SQL Server 支持自动创建用户和 DDL 注册，适合快速部署。<strong>在实际项目中，应根据源端数据库类型选择合适的自动化策略，平衡安全与效率。</strong>

💡 <strong>经验 3：利用 `fspm update` 实现配置动态生效</strong>
在 DB2 场景中，修改 `flysync.tables` 后，必须执行 `fspm update` 命令才能生效。这一机制确保了配置变更的可控性，避免了静默失败。<strong>建议在配置变更脚本中加入此命令，确保变更立即应用，减少人工排查时间。</strong>

## 边界
本方案适用于需要实时同步 DB2 和 SQL Server 数据至 KingbaseES 的场景。
- <strong>适用场景</strong>：对数据实时性要求高、源端业务不能停机的异构数据库同步项目。
- <strong>配置要求</strong>：需确保源端已开启 CDC 功能，并根据数据库类型正确配置 `setupCDC.conf` 和 `flysync.tables`。
- <strong>权限要求</strong>：DB2 场景下，若使用最小权限模式，需具备手动执行 `asnccmd` 的能力；SQL Server 场景下，需确保 KFS 具备创建同步用户的权限。

### Q：DB2 配置中 `auto_setup` 参数如何影响权限管理？
A：`auto_setup` 参数决定了 KFS 是否能自动管理 asncap 服务。若设为 `true`，需 DBA 权限，KFS 自动启停服务；若设为 `false`（最小权限模式），需手动执行 `asnccmd` 命令，适用于高安全要求环境。

### Q：SQL Server 的 `file_group_size` 默认值是多少？
A：默认值为 16GB。该参数用于控制文件组的最大值，可根据实际数据量进行调整，以避免单个文件过大影响性能。

### Q：如何确保 DB2 表范围配置变更后立即生效？
A：修改 `flysync.tables` 文件后，必须执行 `fspm update` 命令。该命令会重新加载配置，确保同步范围更新立即应用。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
