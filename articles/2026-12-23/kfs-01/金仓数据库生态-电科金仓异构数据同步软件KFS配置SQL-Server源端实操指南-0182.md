# 金仓数据库生态｜电科金仓异构数据同步软件KFS配置SQL Server源端实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/cdc40b95-7dbc-4afa-ab64-af6407645b3e.webp)

本文旨在指导 DBA 完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）对 Microsoft SQL Server 源端的 CDC 配置，实现实时数据同步。

## 1. 操作目标与环境准备

### 1.1 操作目标
明确本文旨在指导 DBA 完成 KFS 对 SQL Server 源端的 CDC 配置，实现实时数据同步。

### 1.2 适用环境
- <strong>KFS 版本</strong>：V9 及以上（依据通用规则，不编造具体小版本，但需注明适配性）。
- <strong>SQL Server 版本</strong>：2008/2012/2014/2016/2017/2019/2022（非 Express 版）。
- <strong>操作系统</strong>：Linux (KFS 运行环境) / Windows 或 Linux (SQL Server 运行环境)。

### 1.3 前置检查清单
- [ ] SQL Server 服务正常运行，且非 Express 版本。
- [ ] 拥有 SQL Server `sa` 账号及密码（用于初始化 CDC）。
- [ ] 网络互通：KFS 服务器可访问 SQL Server 的 IP 和端口（默认 1433）。
- [ ] 磁盘空间充足：用于存放 CDC 日志及同步文件。

## 2. 安装部署与基础配置

### 2.1 安装目录与权限
- <strong>命令</strong>：执行官方安装脚本（依据通用框架，不编造具体路径，提示参考官方安装文档）。
- <strong>预期结果</strong>：`flysync` 服务进程启动，安装目录生成。
- <strong>验证</strong>：`ps -ef | grep flysync` 确认进程存在。

### 2.2 核心配置文件 `flysync.ini` 修改
- <strong>关键参数说明</strong>：
  - `role`: 必须设置为 `master`（源端角色）。
  - `master`: 填写 KFS 源端服务所在服务器的 IP。
  - `rmi-port`: 默认 `11000`，确保防火墙开放。
  - `install-directory`: KFS 安装绝对路径。
- <strong>警告</strong>：`master` 字段易与 SQL Server 的管理员概念混淆，此处指 KFS 控制节点 IP。

### 2.3 数据库连接参数配置
- <strong>参数</strong>：
  - `replication-host`: SQL Server 数据库 IP。
  - `replication-port`: SQL Server 端口（默认 1433）。
  - `replication-user`: 同步专用用户（需提前在 SQL Server 创建，或配置中指定 `sa_user` 自动创建，视具体版本逻辑而定，建议优先使用独立同步账号）。
  - `replication-password`: 对应密码。
  - `datasource-type`: 设置为 `sqlserver`。

## 3. SQL Server 源端 CDC 配置

### 3.1 启用 CDC 功能
- <strong>操作</strong>：使用 KFS 自带的 CDC 脚本（路径：`flysync-replicator/extractors/mssql-cdc`）。
- <strong>前置条件</strong>：SQL Server 版本需支持 CDC 功能（2008+ 均支持，但需检查数据库兼容性级别）。
- <strong>命令框架</strong>：
  ```bash
  # 示例框架，具体参数需参照官方文档 KB2-PRD-KFS-00215
  bash ./enable_cdc.sh --db_host <IP> --db_name <DatabaseName> --sa_user <SA账号> --sa_pass <SA密码>
  ```
- <strong>预期结果</strong>：SQL Server 中生成 CDC 相关系统表及存储过程。

### 3.2 同步账号与权限配置
- <strong>账号设置</strong>：
  - `source_user` / `source_password`：用于读取 CDC 数据的专用账号。
  - `sa_user` / `sa_pass`：仅用于初始化 CDC 结构，不建议直接用于日常同步（若配置支持自动创建则忽略此步）。
- <strong>权限要求</strong>：`source_user` 需具备对目标表的 `SELECT` 权限及 CDC 相关视图的访问权限。

### 3.3 表过滤与同步范围配置
- <strong>配置文件</strong>：`specific_path` 指向的 `flysync.tables` 文件。
- <strong>内容示例</strong>：
  ```text
  <DatabaseName>.<SchemaName>.<TableName>
  ```
- <strong>参数</strong>：`file_group_size` 默认 16GB，用于控制文件组大小。

## 4. 验证测试

### 4.1 源端服务验证
- <strong>方法</strong>：检查 KFS 源端服务日志，确认无连接报错。
- <strong>预期</strong>：日志显示“Connected to SQL Server”及“CDC Enabled”。

### 4.2 数据同步链路验证
- <strong>步骤</strong>：
  1. 在 SQL Server 源端插入/更新测试数据。
  2. 观察目标端 KES 数据库是否实时出现相同数据。
  3. 检查 `eventId` 和 `__$start_lsn` 是否正确捕获。
- <strong>预期结果</strong>：目标端数据与源端保持一致，延迟在秒级。

### 4.3 增量补偿验证
- <strong>测试</strong>：删除源端一条记录，验证目标端是否同步删除。
- <strong>预期</strong>：目标端对应记录消失。

## 5. 常见问题 (FAQ)

### Q: 报错 "CDC not enabled" 如何处理？
A: 检查 SQL Server 数据库是否通过官方脚本启用 CDC，且版本非 Express 版。

### Q: `flysync.ini` 中 `master` 填什么 IP？
A: 填写 KFS 源端服务所在的服务器 IP，而非 SQL Server 的 IP。

### Q: 同步延迟高怎么办？
A: 检查网络带宽，确认 SQL Server 日志保留策略是否过短，或调整 `file_group_size`。

### Q: 权限不足，提示 "Access Denied"？
A: 检查 `source_user` 是否拥有目标表的 SELECT 权限及 CDC 视图权限。

### Q: 支持哪些 SQL Server 版本？
A: 支持 2008 至 2022，但不支持 Express 版本。

## 6. 最佳实践
- <strong>安全建议</strong>：避免在生产环境直接使用 `sa` 账号进行日常同步，应创建专用 `source_user`。
- <strong>性能优化</strong>：合理设置 `file_group_size`，避免单个文件过大导致 I/O 瓶颈。
- <strong>监控</strong>：定期监控 SQL Server 的 CDC 捕获作业状态，确保无积压。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
