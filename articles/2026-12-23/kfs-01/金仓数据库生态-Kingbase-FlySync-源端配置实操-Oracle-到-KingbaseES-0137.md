# 金仓数据库生态｜Kingbase FlySync 源端配置实操：Oracle 到 KingbaseES

本文旨在指导运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>针对 Oracle 源端的配置，实现从 Oracle 到 KingbaseES 的实时数据同步。适用环境为 KFS 企业版，源端 Oracle 版本涵盖 10g/11g/12c/19c（支持 RAC、DataGuard 等架构），目标端为 KingbaseES。

## 1. 操作目标与适用环境

本指南的核心目标是配置 KFS 源端服务（Master 角色），使其能够连接 Oracle 数据库并捕获变更数据（CDC）。配置完成后，KFS 将解析 Oracle 的 DML 语句并同步至目标端。

<strong>适用环境要求：</strong>
- <strong>源端数据库</strong>：Oracle 10g/11g/12c/19c。
- <strong>目标端数据库</strong>：KingbaseES V9。
- <strong>网络环境</strong>：KFS 服务器需具备访问 Oracle 数据库端口（默认 1521）的网络连通性。

## 2. 环境准备

在部署 KFS 之前，必须确保源端 Oracle 数据库满足 CDC 捕获的基本条件，并准备好 KFS 运行环境。

### 2.1 Oracle 端前置检查

Oracle 数据库需开启归档模式和补充日志，以支持 KFS 通过日志解析捕获数据变更。虽然具体 SQL 命令因 Oracle 版本和架构略有差异，但核心原则如下：
- <strong>归档模式</strong>：数据库必须处于 Archive Log 模式。
- <strong>补充日志</strong>：需开启最小补充日志（Minimal Supplemental Log Data），确保捕获行标识符（Row ID）和主键信息。
- <strong>用户权限</strong>：同步用户需具备 `SELECT_CATALOG_ROLE` 等相关权限，以便读取数据字典和日志。

### 2.2 KFS 服务端准备

- <strong>操作系统</strong>：确认 KFS 服务器操作系统与 KFS 版本兼容。
- <strong>JDK 环境</strong>：确保服务器已安装符合 KFS 要求的 JDK 版本。
- <strong>端口规划</strong>：
  - <strong>RMI 端口</strong>：默认 11000，用于服务间通信。
  - <strong>KUFL 端口</strong>：默认 3112，用于捕获日志流。
  - <strong>管控平台端口</strong>：默认 8089。
  - <strong>服务中心端口</strong>：默认 8090。
  - <strong>比对服务端口</strong>：默认 8091。
  - ⚠️ <strong>注意</strong>：请确保这些端口未被其他服务占用。若需自定义端口，需在 `flysync.ini` 中明确指定，并保证源端配置中的端口值与服务实际监听端口一致。

## 3. 安装部署

KFS 的安装与部署遵循标准链路，需先解压安装包，再配置服务角色。

### 步骤 1：解压与基础配置

1. 将 KFS 安装包解压至指定目录。
2. 在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3. 在 `[defaults]` 段中配置基础路径和端口：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

### 步骤 2：配置源端服务角色

在 `flysync.ini` 中新增源端服务段，角色必须标记为 `master`，并指定源端服务器 IP。

```ini
[oracle_source]
role=master
master=DB_HOST  # 替换为 Oracle 源端所在服务器 IP
members=DB_HOST
kufl-port=3112     # KUFL 端口，需与 Oracle 端配置及 KFS 监听端口一致
replication-host=DB_HOST # Oracle 数据库 IP
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle # 标识数据源类型
```

<strong>预期结果</strong>：`flysync.ini` 中源端服务角色配置为 `master`，且 `master` 字段指向源端服务器 IP。

### 步骤 3：验证与安装

1. 执行校验命令，检查配置文件语法：
   ```bash
   fspm validate
   ```
2. 执行安装命令，生成必要的配置文件和环境脚本：
   ```bash
   fspm install
   ```
3. 复制 `license.dat` 到安装目录。

<strong>验证方法</strong>：执行 `fspm validate` 后应无报错信息。

## 4. 配置步骤

配置的核心在于建立 JDBC 连接、指定同步范围以及确保端口一致性。

### 4.1 JDBC 连接与数据源配置

在源端服务段中，通过 `datasource-type` 和连接参数指定 Oracle 数据库。KFS 内部通过 JDBC 驱动连接 Oracle。

```ini
[oracle_source]
# ... 上述配置 ...
datasource-type=oracle
# 注意：具体的 JDBC URL 和驱动配置通常由 KFS 内部根据 datasource-type 自动生成，
# 用户主要关注 replication-host, replication-port, replication-user, replication-password
```

### 4.2 同步范围过滤

KFS 默认解析所有表对象的 DML 语句。若需指定同步特定库或表，需使用 `property` 参数。

- <strong>指定库下所有表</strong>：
  ```ini
  property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
  ```
  上述配置表示仅同步 `flysync` 库下的所有表。

- <strong>指定特定表</strong>：
  可配置为 `flysync.table_a, flysync.table_b` 等形式。

<strong>⚠️ 警告</strong>：若 `property` 配置错误，可能导致同步链路中断或数据遗漏。请确保配置的表对象在源端存在且用户有权限访问。

### 4.3 端口一致性检查

确保 `flysync.ini` 中 `kufl-port` 的值与 KFS 源端服务实际监听的 KUFL 端口一致。若自定义了端口，请同步修改源端配置和服务启动参数。

## 5. 启动与验证

### 步骤 1：启动服务

启动 KFS 源端服务：
```bash
replicator start
```

### 步骤 2：验证服务状态

使用 `fsrepctl` 命令检查服务状态。

```bash
fsrepctl services
```

<strong>预期结果</strong>：
- 源端服务状态显示为 `state: ONLINE`。
- 若配置了 HA，需确认主备节点状态。

### 步骤 3：功能验证

1. <strong>链路连通性</strong>：检查 KFS 日志（`fsrepsvc.log`），确认无 JDBC 连接错误。
2. <strong>数据同步测试</strong>：
   - 在 Oracle 源端执行 DML 操作（INSERT/UPDATE/DELETE）。
   - 观察目标端 KingbaseES 数据是否实时变更。
   - 检查 KFS 日志中的 `appliedLastSeqno` 是否增长，`appliedLatency` 是否处于合理范围。

<strong>验证方法</strong>：执行 `fsrepctl -service oracle_source status`，应看到 `state: ONLINE` 且日志中无报错。

## 6. 常见问题

### Q：Oracle 归档日志未开启导致 CDC 失败？
A：请检查 Oracle 数据库是否处于归档模式。若未开启，需按 Oracle 规范开启归档日志，并重启数据库或切换日志文件以触发 KFS 捕获。

### Q：KFS 无法连接 Oracle 数据库？
A：检查防火墙是否放行 Oracle 端口（默认 1521）；确认 `replication-user` 权限是否足够；核对 JDBC 驱动版本是否与 Oracle 版本兼容。

### Q：同步数据不全或遗漏？
A：检查 Oracle 补充日志（Supplemental Log）是否开启；确认 `property=replicator.filter.replicate.do` 配置的范围是否覆盖了目标表。

### Q：端口冲突如何排查？
A：使用 `netstat` 或 `lsof` 检查 `kufl-port`、`rmi-port` 等端口是否被占用。确保 `flysync.ini` 中的端口配置与服务实际监听端口一致。

### Q：JDBC 连接串格式错误？
A：KFS 通常自动组装 JDBC 连接串。若需自定义，请确保遵循 Oracle JDBC URL 标准格式，并包含必要的参数（如 `oracle.jdbc.timezoneAsRegion=false` 等）。

## 7. 最佳实践

💡 <strong>建议</strong>：定期监控 Oracle 归档日志空间，避免因日志满导致同步中断。对于大表同步，建议配置合理的过滤规则（如仅同步增量更新的表），以减少无效数据传输和源端负载。具体性能调优参数（如线程数、缓冲区大小）需参考 [KFS 官方性能调优文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/best_practice/oracle_best_practice)，结合现场硬件资源进行调整。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
