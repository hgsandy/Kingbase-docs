# 金仓数据库生态｜Kingbase FlySync在DB2源端的CDC配置与部署

本文旨在指导运维工程师在 IBM DB2 数据库环境中，完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的源端部署与 CDC（变更数据捕获）配置。通过本指南，您将掌握从 DB2 到目标库进行实时增量同步的核心步骤，包括数据库层面的 CDC 启用、KFS Extractor 组件部署及 `flysync.ini` 关键参数配置。

## 操作目标与适用环境

本操作的目标是实现 <strong>DB2 作为源端</strong> 的实时数据同步。适用环境包括：
- <strong>源数据库</strong>：IBM DB2（需具备 CDC 支持能力）。
- <strong>目标数据库</strong>：多种主流数据库及数据源（如关系型数据库、开源数据库、云数据库等）。
- <strong>前置条件</strong>：已获取 KFS 安装包，且源端 DB2 实例运行正常。

## 环境准备与安装部署

在开始配置前，需确保系统满足基础依赖，并正确部署 KFS 组件。

### 1. 检查解压目录结构
KFS 安装包解压后，需确认源端节点存在对应的 CDC 支持目录。
- <strong>预期结果</strong>：在 KFS 解压目录下存在 `db2-cdc` 目录，且包含 CDC 配置相关文件（如 `setupCDC.conf`、`flysync.tables` 等）。

### 2. 部署 Extractor 组件
将 KFS 的 Extractor 组件部署至 DB2 所在服务器。
- <strong>步骤</strong>：
  1. 确认 DB2 客户端驱动及 Java 环境（若 Extractor 依赖）已安装。
  2. 将解压后的 `db2-cdc` 相关组件放置于指定安装目录。
- <strong>验证方法</strong>：检查进程是否存在，监听端口是否正常。

## 配置步骤

配置分为两部分：DB2 数据库层面的 CDC 参数调整，以及 KFS 软件层面的配置。

### 1. DB2 数据库 CDC 参数调整
在 DB2 中，需对需要同步的表开启 CDC 属性。

- <strong>步骤</strong>：
  1. 登录 DB2 数据库。
  2. 执行以下 SQL 语句，开启表的 CDC 捕获：
     ```sql
     ALTER TABLE "模式名"."表名" DATA CAPTURE CHANGES;
     ```
- <strong>⚠️ 警告</strong>：此操作可能会锁定表或影响数据库性能，建议在业务低峰期或维护窗口执行。

### 2. 执行 CDC 初始化脚本
执行 KFS 提供的初始化脚本，完成 CDC 环境的底层配置。

- <strong>步骤</strong>：
  1. 运行 `setupCDC.sh` 脚本。
  2. 脚本执行过程中，若当前用户 <strong>非 DBA 权限</strong>，需额外执行 `asnccmd` 命令授予相应权限。
  3. 脚本会自动生成并执行 `ALTER_CAPTURE_CHANGES.sql` 文件。
- <strong>验证方法</strong>：检查生成的 `ALTER_CAPTURE_CHANGES.sql` 是否成功执行，并确认 DB2 系统目录中 CDC 属性已更新。

### 3. KFS `flysync.ini` 配置
在 KFS 安装目录下编辑 `flysync.ini` 文件，配置公共参数及同步范围。

- <strong>步骤</strong>：
  1. 配置公共参数，包括 `user`、`install-directory`、`profile-script` 及 `rmi-port`（默认 11000）。
  2. 配置同步范围，设置 `property=replicator.filter.replicate.do` 为指定模式（如 `flysync.*`），默认解析所有表 DML。
  3. 根据用户权限差异，调整 `setupCDC.conf` 中的 `auto_setup` 参数：
     - <strong>DBA 用户</strong>：通常可设为自动配置。
     - <strong>非 DBA 用户</strong>：需根据实际权限情况调整，或手动执行权限授予命令。
  4. 执行 `fspm update` 命令更新同步配置。

## 验证测试

配置完成后，需验证 CDC 捕获链路及数据同步是否正常。

### 1. 链路验证
- <strong>步骤</strong>：启动 Extractor 服务，监控日志文件（如 `fsrepsvc.log`）。
- <strong>预期结果</strong>：日志中显示 Extractor 成功连接 DB2，并开始捕获日志变化。

### 2. 数据一致性验证
- <strong>步骤</strong>：
  1. 在 DB2 源端插入测试数据。
  2. 观察目标端数据库，检查数据是否实时出现。
- <strong>验证方法</strong>：对比源端与目标端的数据记录数及内容，确保一致。

## 常见问题

### Q: `setupCDC.sh` 执行报错，提示权限不足？
A: 如果当前用户不是 DBA 权限，需先执行 `asnccmd` 命令授予相应的 CDC 相关权限，然后再运行 `setupCDC.sh`。

### Q: 如何确认 DB2 表已成功开启 CDC 捕获？
A: 执行 `ALTER TABLE ... DATA CAPTURE CHANGES;` 后，运行 `setupCDC.sh` 脚本，该脚本会自动生成并执行 `ALTER_CAPTURE_CHANGES.sql`。可通过查询 DB2 系统目录或检查脚本执行日志确认状态。

### Q: `flysync.ini` 中 `replicator.filter.replicate.do` 参数配置错误会导致什么后果？
A: 该参数用于指定同步范围。如果配置错误（如通配符使用不当或模式名错误），可能导致需要同步的表未被识别，从而出现“同步列表中无数据”或“目标端无更新”的现象。

### Q: 非 DBA 用户在 `setupCDC.conf` 中的 `auto_setup` 参数应如何设置？
A: 根据权限差异，非 DBA 用户可能无法自动完成所有 CDC 准备工作，需根据实际权限情况调整 `auto_setup` 参数或手动执行 `asnccmd`。

### Q: KFS 支持哪些版本的 DB2 作为源端？
A: 建议参考 KFS 官方发布的技术资料或联系技术支持确认具体支持的 DB2 版本。

## 最佳实践

- <strong>测试环境验证</strong>：建议在生产环境变更前，先在测试环境验证 CDC 脚本对 DB2 性能的影响。
- <strong>日志空间监控</strong>：定期监控 DB2 日志空间，防止因日志满导致 CDC 中断，影响同步链路稳定性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
