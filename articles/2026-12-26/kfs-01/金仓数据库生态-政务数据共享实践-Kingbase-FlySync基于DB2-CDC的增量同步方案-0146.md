# 金仓数据库生态｜政务数据共享实践：Kingbase FlySync基于DB2 CDC的增量同步方案

## 摘要

在政务数据共享交换体系中，核心业务系统往往运行在历史悠久的数据库平台上，而数据中台或交换平台则需要实时汇聚这些分散的[数据孤岛](https://www.kingbase.com.cn/news/details_584_21758.html)。某省级政务数据共享项目面临的核心痛点是：如何在保障源端DB2数据库零侵入、低负载的前提下，实现核心业务数据的实时增量捕获与同步。本文复盘该项目中<strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong>基于DB2 CDC（Change Data Capture）技术的实施方案，重点解析配置自动化、权限最小化部署及故障排查流程，为同类异构数据同步项目提供可复用的工程经验。

## 背景

该项目旨在构建省级政务数据共享交换枢纽，需接入多个委办局的核心业务系统。经调研，部分关键业务系统（如社保、公积金底层数据）仍部署在IBM DB2数据库中。由于这些系统属于生产核心，业务部门严禁停机维护，且对性能开销极为敏感。传统的逻辑备份或全量抽取方式无法满足T+0实时共享的需求，而直接读取DB2日志文件又缺乏标准化的解析接口。因此，项目团队需要一种能够基于数据库原生CDC机制，实现<strong>无侵入、高保真、自动化运维</strong>[的数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)方案。

## 挑战

1.  <strong>源端保护与权限隔离</strong>：DB2数据库由独立的DBA团队管理，出于安全合规要求，同步工具部署账号不能拥有DBA权限，必须遵循最小权限原则。
2.  <strong>配置复杂性</strong>：DB2的CDC机制涉及复杂的表结构创建、UDF（用户定义函数）安装及服务启停。若每次同步任务都需人工编写SQL或手动操作，效率极低且易出错。
3.  <strong>故障定位困难</strong>：当同步延迟或中断时，难以快速区分是DB2侧未生成CDC数据，还是KFS侧未正确捕获或解析，需要清晰的排查路径。

## 方案

项目采用<strong>KFS</strong>作为数据同步引擎，利用DB2原生的CDC功能捕获增量数据。KFS不直接修改业务表结构，而是通过部署CDC捕获服务，将变更数据写入专用的CDC控制表，再由KFS读取并同步至目标库。

### 自动化部署与清理

为解决配置繁琐问题，KFS提供了配套的Shell脚本工具。通过`setupCDC.sh`脚本，读取`flysync.tables`配置表，自动完成CDC环境的初始化。该脚本支持`-c`参数指定配置文件路径，并支持`-cs`参数生成修改属性的SQL文件，实现了配置与执行的解耦。同步完成后，可通过`cleanCDC.sh`脚本进行清理，支持`-a`参数全量清理（含控制表和UDF jar），或仅清理配置表中的CDC表，确保环境整洁。

### 最小权限部署机制

针对DBA权限受限的场景，KFS在配置参数`setupCDC.conf`中引入了`auto_setup`机制。当`auto_setup`设为`true`时，脚本自动处理asncap服务的启停，需DBA权限；当设为`false`时，脚本仅负责配置生成，服务启停由运维人员手动执行，从而实现了<strong>最小权限部署</strong>，满足了安全合规要求。

## 实施

### 1. 配置文件标准化

在项目初期，团队统一了`setupCDC.conf`的配置规范。关键参数包括`db_host`（DB2 IP/域名）、`db_port`、`db_name`、`sys_user`/`sys_pass`（系统级账号）以及`source_user`/`source_password`（同步专用账号）。特别地，`sqllib_Path`需精确指向DB2的sqllib目录，以确保脚本能正确调用底层命令。`commit_interval`参数用于控制变更数据提交到CDC表的频率，根据业务写入压力进行调优。

### 2. CDC记录结构与数据解析

KFS深入理解DB2 CDC的数据包格式，确保解析的准确性。KFS的CDC记录包含Common header（含Header size、Payload size、Packet schema、Record number）和Record-specific header（含Sequence number、Transaction ID、start time/Commit time、User ID等）。这种结构定义（CDC_PKTSCHEME_LRECBINARY）使得KFS能够准确识别事务边界和提交时间，保障数据的<strong>事务一致性</strong>。

### 3. 故障排查标准化

为提升运维效率，项目建立了标准化的排查流程。当出现同步延迟时，首先通过`asnccmd`命令（如`/home/db2inst1/sqllib/bin/asnccmd capture_schema=asncdc capture_server=sample status`）检查DB2侧CDC服务的运行状态。其次，检查业务表在ASNCDC模式下对应的CDC表（命名规则：`CDC_模式名_表名`）是否有增量数据写入。若CDC表无数据，问题定位在DB2侧；若有数据但KFS未同步，则排查KFS的捕获服务与网络配置。

## 效果

1.  <strong>零侵入同步</strong>：通过CDC机制，业务表无锁、无触发器，对源端DB2性能影响微乎其微，实现了<strong>生产业务零中断</strong>。
2.  <strong>自动化运维</strong>：`setupCDC.sh`和`cleanCDC.sh`脚本的应用，将单个数据源的CDC环境搭建时间从小时级缩短至<strong>分钟级</strong>，大幅降低了实施成本。
3.  <strong>权限合规</strong>：通过`auto_setup=false`配置，成功在<strong>无DBA权限</strong>的受限环境下完成了部署，满足了政务系统的安全审计要求。

## 经验

💡 <strong>经验：CDC配置自动化是异构同步落地的关键</strong>
在涉及DB2、Oracle等复杂源库时，手动执行SQL和配置服务极易出错。KFS提供的`setupCDC.sh`等脚本工具，将复杂的CDC初始化过程封装为标准化流程，不仅提升了实施效率，还通过`flysync.tables`集中管理配置，便于版本控制和批量部署。这一经验可复用于所有需要频繁变更同步源的项目中。

💡 <strong>经验：分层故障排查模型提升运维效率</strong>
将故障排查分为“源端CDC状态”、“CDC表数据写入”、“KFS捕获链路”三个层级，配合`asnccmd`等原生工具，能快速隔离问题域。这种分层模型避免了盲目重启服务或重新同步全量数据，显著缩短了MTTR（平均修复时间）。

## 边界

本方案适用于源端为DB2数据库，且允许开启CDC功能的政务、金融等对数据一致性要求较高的场景。
*   <strong>适用条件</strong>：目标端需支持KFS同步的多种主流关系型数据库；源端DB2需具备相应的CDC许可证及足够的存储空间用于CDC表。
*   <strong>不适用场景</strong>：若源端DB2因安全策略严禁开启CDC或日志归档，或源端数据量极大且对同步延迟极其敏感（毫秒级），需结合具体性能测试评估是否采用KFS或其他更轻量级的采集方案。

## FAQ

### Q：KFS同步DB2数据时，如果`auto_setup`设置为`false`，具体操作流程是什么？
A：当`auto_setup`设置为`false`时，`setupCDC.sh`脚本仅负责生成CDC所需的配置表和SQL脚本，不会自动启动或停止asncap服务。实施人员需在脚本执行完毕后，手动使用DB2命令启动CDC捕获服务，并在同步任务结束后手动停止服务。这种方式适用于没有DBA权限，但拥有操作系统级或数据库实例级普通用户权限的场景。

### Q：如何确认DB2侧的CDC数据已成功生成并被KFS捕获？
A：首先，在DB2端使用`asnccmd`命令检查捕获服务器的状态，确保服务运行正常。其次，查询业务表对应的CDC表（格式为`CDC_模式名_表名`），确认是否有新增记录。最后，在KFS管控平台查看该同步任务的延迟指标和最近同步时间戳。若CDC表有数据但KFS未同步，通常需检查KFS的`setupCDC.conf`中的`db_host`、`db_port`及网络连通性配置。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
