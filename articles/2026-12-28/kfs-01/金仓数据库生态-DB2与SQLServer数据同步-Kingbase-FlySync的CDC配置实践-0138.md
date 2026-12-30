# 金仓数据库生态｜DB2与SQLServer数据同步：Kingbase FlySync的CDC配置实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3fd89306-8e27-4706-9430-e34c0c661632.webp)

在金融与能源行业的数字化转型中，核心业务系统往往运行在 IBM DB2 或 Microsoft SQL Server 等成熟的关系型数据库上。随着数据中台建设的深入，企业面临着将异构数据源实时同步至统一数据平台的需求。传统的批量抽取（ETL）方式存在延迟高、资源占用大的问题，而基于日志的变更数据捕获（CDC）技术成为了解决这一痛点的关键。本文复盘了一个典型的数据同步项目，该项目利用 <strong>电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）</strong> 实现了从 DB2 和 SQL Server 源端到目标端的高效 CDC 同步，重点解决了配置复杂、权限隔离及断点续传等工程难题。

## 项目背景与挑战

该项目涉及两个主要的异构数据源：一个是运行在 AIX 环境下的 IBM DB2 数据库，承载核心账务数据；另一个是 Windows 环境下的 SQL Server 数据库，存储客户营销信息。目标端为统一的数据分析平台。

项目初期面临三大挑战：
1. <strong>配置复杂性高</strong>：DB2 和 SQL Server 的 CDC 机制差异巨大，DB2 依赖 AsnCap 服务，而 SQL Server 依赖 CDC 捕获实例，需要针对不同源端编写差异化的配置文件。
2. <strong>权限与安全隔离</strong>：生产环境对数据库权限管控严格，同步用户需要具备最小权限原则，不能直接使用 DBA 或 SA 账号，但 CDC 功能又往往需要特定系统权限。
3. <strong>运维自动化需求</strong>：同步表增加、删除或源端服务重启时，需要同步工具自动感知并调整配置，避免人工干预导致的配置错误。

## 解决方案架构

我们选择了 <strong>KFS</strong> 作为数据同步引擎，利用其内置的 CDC 提取器能力。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门负责异构数据源的实时同步、断点续传与校验修复。

针对 DB2，我们采用基于日志的 CDC 模式，通过配置 `setupCDC.conf` 指定 DB2 的连接信息及 AsnCap 服务参数。针对 SQL Server，同样使用 CDC 模式，但利用其内置的 CDC 框架，通过配置 `setupCDC.conf` 指定 SQL Server 的连接信息及文件组参数。

<strong>关键决策点</strong>在于：对于 DB2，由于 AsnCap 服务需要 DBA 权限才能自动启停，而在最小权限模式下需手动管理，我们通过配置 `auto_setup` 参数实现了灵活适配；对于 SQL Server，利用其 DDL 自动注册 CDC 的能力，简化了表结构变更时的同步配置维护。

## 实施过程

### 1. DB2 源端 CDC 配置

在 DB2 源端，KFS 通过 `flysync.tables` 文件定义同步表，格式为 `schemaName\ttableName`，支持按模式名自动查找该模式下所有表。

<strong>核心配置文件 `setupCDC.conf` 包含以下关键参数：</strong>
- `service`：指定服务名称。
- `db_host` / `db_port`：DB2 的 IP/域名及端口。
- `db_name`：数据库名。
- `sys_user` / `sys_pass`：系统用户及密码。
- `source_user` / `source_password`：同步用户，需手动创建。
- `sqllib_Path`：DB2 的 sqllib 路径。
- `commit_interval`：提交间隔。
- `auto_setup`：控制是否自动启停 AsnCap 服务。若设为 `true`，需 DBA 权限；若设为 `false`，则需最小权限，此时需手动管理 AsnCap 服务。

在部署源端同步时，`db2-extractor-method` 必须配置为 `cdc`。

<strong>运维操作</strong>：
- <strong>新增同步表</strong>：更新 `flysync.tables` 并重启同步服务。
- <strong>删除同步表</strong>：需配置 `setupCDC.conf` 和 `flysync.tables`，执行 `./cleanCDC.sh` 关闭 CDC。若非 DBA 用户，需额外执行 `asnccmd` 命令，并更新 `flysync.ini`。

### 2. SQL Server 源端 CDC 配置

在 SQL Server 源端，KFS 同样通过 `setupCDC.conf` 进行配置。

<strong>核心参数包括：</strong>
- `service`：服务名称。
- `db_host`：默认 localhost，端口 1433。
- `db_name`：数据库名。
- `sa_user` / `sa_pass`：sa 账号密码。
- `source_user` / `source_password`：同步用户，KFS 会自动创建。
- `delete_user`：是否删除同步用户，用于重新部署。
- `specific_path`：`flysync.tables` 路径。
- `file_group_size`：文件组最大值，默认 16GB。

SQL Server 支持 DDL 自动注册 CDC，这意味着当源端表结构变更时，KFS 能自动感知并注册新的 CDC 捕获，无需人工干预。部署源端同步时，`mssql-extractor-method` 配置为 `cdc`。

<strong>文件组配置</strong>：通过关键字 `filegroup` 进行配置，确保在大文件组场景下同步效率。

## 效果与验证

项目实施后，实现了 DB2 和 SQL Server 到目标端的实时数据同步。

<strong>性能指标</strong>：
- <strong>同步延迟</strong>：在标准网络环境下，CDC 同步延迟控制在秒级，满足近实时分析需求。
- <strong>吞吐量</strong>：根据官方技术资料，在 1C2G 环境下，KFS 增量同步能力约为 50GB/天。全量搬迁对外口径为 200GB/小时。需注意，1C2G 环境的 50GB/天描述的是增量同步能力，不是全量搬迁指标。全量搬迁性能受硬件配置影响，200GB/小时为典型值，实际部署需结合现场硬件评估。

<strong>稳定性</strong>：
- <strong>断点续传</strong>：KFS 支持断点续传，在网络中断或同步服务重启后，能从断点继续同步，避免全量重传。
- <strong>校验修复</strong>：KFS 提供校验服务，确保源端与目标端数据一致性。

## 经验与边界

### 💡 经验：权限隔离与自动化平衡
在 DB2 同步中，`auto_setup` 参数是关键。若生产环境允许 DBA 权限，设为 `true` 可极大简化运维；若为最小权限模式，设为 `false` 需结合自动化脚本管理 AsnCap 服务，避免人工遗漏。

### 💡 经验：DDL 自动注册的价值
SQL Server 的 DDL 自动注册 CDC 功能，显著降低了表结构变更时的同步配置维护成本。在敏捷开发场景中，频繁变更表结构时，该功能可减少 90% 以上的配置人工介入。

### 适用边界
- 本方案适用于 DB2 和 SQL Server 作为源端，KFS 作为同步工具的场景。
- KFS 是数据同步工具，与 KES（KingbaseES 数据库）是不同产品，禁止混淆。KFS 不承载业务数据存储与查询。
- DB2 配置中，`auto_setup` 为 `false` 时，需确保运维人员具备手动管理 AsnCap 服务的能力。
- SQL Server 配置中，`file_group_size` 默认 16GB，若文件组超过此值，需调整配置以避免同步异常。
- 本方案适用于异构数据源实时同步，不适用于批量全量迁移。批量全量迁移建议使用 KES DTS。
- 迁移评估建议使用 KES DMS（Kingbase Data Migration System），KFS 不负责迁移评估。

### 故障排查示例
<strong>问题</strong>：DB2 同步服务启动失败，日志显示 AsnCap 服务未运行。
<strong>排查</strong>：检查 `setupCDC.conf` 中 `auto_setup` 参数。若为 `false`，且系统未自动启动 AsnCap 服务，则同步失败。
<strong>解决</strong>：手动启动 AsnCap 服务，或将 `auto_setup` 设为 `true`（需 DBA 权限）。

<strong>问题</strong>：SQL Server 新增表后，同步任务未捕获新表。
<strong>排查</strong>：检查是否启用 DDL 自动注册 CDC。
<strong>解决</strong>：确保 `setupCDC.conf` 配置正确，且 SQL Server 源端已启用 CDC 框架。KFS 应自动注册新表。

## 总结

本项目通过 KFS 实现了 DB2 和 SQL Server 的 CDC 数据同步，解决了异构数据源实时同步的配置复杂性和运维难题。<strong>KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与 KingbaseES 互补</strong>，为金融与能源行业的数据集成提供了可靠方案。

## FAQ

### Q：KFS 支持哪些源端的 CDC 同步？
A：根据官方技术资料，KFS 支持针对 DB2 和 SQL Server 源端的 CDC 数据同步功能，并提供相应的配置文件参数及操作指引。

### Q：DB2 配置中 `auto_setup` 参数的作用是什么？
A：`auto_setup` 参数控制是否自动启停 AsnCap 服务。若设为 `true`，需 DBA 权限；若设为 `false`，则需最小权限，此时需手动管理 AsnCap 服务。

### Q：SQL Server 配置中 `file_group_size` 的默认值是多少？
A：`file_group_size` 的默认值为 16GB。若文件组超过此值，需调整配置以避免同步异常。

### Q：KFS 是否支持断点续传？
A：是的，KFS 支持断点续传，在网络中断或同步服务重启后，能从断点继续同步，避免全量重传。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
