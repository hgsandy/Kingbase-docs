# 金仓数据库生态｜DB2 SQLServer CDC同步实录：金仓异构数据同步软件Kingbase FlySync配置实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e30e92c6-00ea-43fe-942c-c4502650901c.webp)

<strong>摘要</strong>
本文复盘某金融机构异构数据同步项目，重点解析金仓异构数据同步软件Kingbase FlySync（简称KFS）针对DB2与SQLServer源端的CDC（Change Data Capture）配置实践。通过梳理`setupCDC.conf`、`flysync.tables`等核心配置文件参数，以及源端部署逻辑与INI配置，总结高可用同步架构下的关键经验，为类似场景提供参考。

## 项目背景与挑战

该金融机构核心交易系统运行在DB2与SQLServer之上，随着业务数字化进程加速，需要将源端实时数据变更同步至目标分析平台，以支持实时风控与经营分析。传统批量同步存在延迟高、数据不一致等问题，无法满足实时性要求。

项目面临的主要挑战包括：
1. <strong>异构源端兼容</strong>：需同时支持DB2和SQLServer两种不同架构的源数据库，且需保持配置逻辑的一致性。
2. <strong>CDC配置复杂性</strong>：CDC配置涉及源端数据库权限、同步用户管理、增量数据解析方式等多维度参数，配置错误易导致同步中断。
3. <strong>运维自动化需求</strong>：需支持DDL自动注册、断点续传等能力，减少人工干预。

## 方案设计与配置实践

KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过配置源端CDC捕获机制实现实时数据同步。

### DB2源端CDC配置

DB2源端配置主要通过`setupCDC.conf`和`flysync.tables`两个文件实现。

<strong>1. `flysync.tables`配置表</strong>
该文件采用TAB分隔格式，定义同步对象：
- <strong>格式</strong>：`schemaName\ttableName`
- <strong>模式级同步</strong>：支持仅写模式名以同步该模式下所有表，简化配置。
- <strong>删除同步表操作</strong>：需在`flysync.tables`中仅配置待删除的表，执行`./cleanCDC.sh`脚本。若非DBA用户，需额外执行`asnccmd`命令，并更新`flysync.ini`。

<strong>2. `setupCDC.conf`关键参数</strong>
- `service`：服务名称，需与同步工具部署时一致。
- `db_host`：DB2所在机器IP或域名。
- `db_port`：DB2端口。
- `db_name`：同步表所在的数据库。
- `sys_user`/`sys_pass`：系统用户名及密码。
- `source_user`/`source_password`：同步用户名称（需手动创建）及密码。
- `sqllib_Path`：DB2 sqllib目录全路径。
- `commit_interval`：变更数据提交到CD表的间隔时间。
- `auto_setup`：控制asncap服务启停。`true`表示DBA权限下自动启停；`false`表示最小权限下需手动启停。

### SQLServer源端CDC配置

SQLServer源端配置相对简化，主要依赖`setupCDC.conf`文件。

<strong>1. 关键参数配置</strong>
- `service`：服务名称。
- `db_host`：SQLServer地址和端口，默认`localhost,1433`。
- `db_name`：同步表所在的数据库。
- `sa_user`/`sa_pass`：sa用户账号及密码。
- `source_user`/`source_password`：同步用户名称（会自动创建）及密码。
- `delete_user`：是否删除同步用户（用于重新部署），设为1时若存在用户则强制删除。
- `specific_path`：`flysync.tables`文件所在路径。
- `file_group_size`：创建文件组最大值，默认16GB，参照增量数据储备大小设定。

<strong>2. 高级功能支持</strong>
- <strong>DDL自动注册</strong>：源端SQLServer支持DDL自动注册CDC，减少人工维护成本。
- <strong>文件组配置</strong>：支持文件组配置，优化存储管理。

### 源端部署与INI配置

源端部署需指定连接参数与[增量数据解析方式](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)。

<strong>1. 部署参数</strong>
- `db2-dbname`：DB2连接数据库。
- `db2-extractor-method`：增量数据解析方式，现仅支持`cdc`。

<strong>2. INI文件配置示例</strong>
INI文件包含全局同步参数，关键配置项包括：
- `master`：主节点配置。
- `members`：成员节点配置。
- `kufl-port`：KFS统一接口端口。
- `replication-host/port`：复制主机与端口。
- `datasource-type`：数据源类型（如`mssql`）。
- `mssql-dbname`：SQLServer数据库名。
- `mssql-extractor-method=cdc`：指定使用CDC方式抽取增量数据。

## 实施过程与问题解决

在实施过程中，我们遇到了权限管理与服务启停的问题。

<strong>问题描述</strong>
在最小权限模式下，DB2源端CDC服务（asncap）无法自动启停，导致同步任务失败。

<strong>排查过程</strong>
检查`setupCDC.conf`配置文件，发现`auto_setup`参数设置为`false`。在最小权限模式下，KFS无DBA权限，无法直接控制数据库服务。

<strong>解决方案</strong>
1. <strong>手动启停</strong>：在`auto_setup=false`时，需由运维人员手动启动/停止asncap服务。
2. <strong>权限优化</strong>：评估是否可为KFS同步用户授予必要权限，将`auto_setup`设置为`true`，实现自动化管理。

<strong>经验教训</strong>
<strong>权限规划是CDC配置的关键前置条件</strong>。不同权限场景下，`auto_setup`参数的行为差异显著，需在项目初期明确运维权限模型，避免后期因权限不足导致同步中断。

## 效果与收益

通过配置KFS CDC同步，项目实现了以下收益：
1. <strong>实时性提升</strong>：数据延迟从小时级降低到秒级，满足实时分析需求。
2. <strong>运维自动化</strong>：DDL自动注册、断点续传等功能减少了人工干预。
3. <strong>异构兼容</strong>：成功打通DB2与SQLServer两种异构源端，统一了同步管理界面。

## 💡 经验总结

<strong>💡 经验：配置表与脚本协同管理</strong>
DB2源端删除同步表时，需严格遵循`flysync.tables`配置→`./cleanCDC.sh`执行→`asnccmd`更新→`flysync.ini`同步的流程。<strong>该流程确保了源端数据库与KFS元数据的一致性</strong>，避免因配置不同步导致的同步异常。

<strong>💡 经验：权限与服务启停策略</strong>
根据运维权限模型选择`auto_setup`策略。<strong>DBA权限下启用自动启停可简化运维，最小权限下需制定手动启停SOP</strong>，确保服务生命周期管理可控。

## 适用边界

本方案适用于以下场景：
- <strong>源端类型</strong>：DB2、SQLServer等多种主流关系型数据库。
- <strong>同步模式</strong>：基于CDC的实时增量同步。
- <strong>目标端</strong>：KingbaseES等支持实时接收数据的目标数据库。

本方案不推荐用于以下场景：
- 非关系型数据库的CDC同步。
- 全量数据搬迁（建议使用KFS全量同步功能或KDTS迁移工具）。
- 对延迟要求极高的微秒级同步场景。

## FAQ

### Q：DB2源端CDC配置中，`flysync.tables`文件是否支持通配符？
A：不支持通配符。需显式列出同步的表名，或使用模式名同步该模式下所有表。

### Q：SQLServer源端CDC配置中，`file_group_size`参数的默认值是多少？
A：默认值为16GB，可根据增量数据储备大小进行调整。

### Q：KFS CDC同步是否支持断点续传？
A：是，KFS支持断点续传功能，确保网络中断后同步任务可从断点继续执行。

### Q：DB2源端CDC配置中，`auto_setup`参数在最小权限模式下的行为是什么？
A：在最小权限模式下，`auto_setup=false`，需手动启停asncap服务，KFS无法自动管理。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
