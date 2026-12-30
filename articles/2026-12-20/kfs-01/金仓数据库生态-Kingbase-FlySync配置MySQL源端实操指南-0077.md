# 金仓数据库生态｜Kingbase FlySync配置MySQL源端实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6dc75aff-430e-4d94-8b42-eb8093a20b44.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，完成将 MySQL 数据库配置为 KFS 源端的实操步骤。KFS 作为独立于数据库运行的数据同步软件，通过伪装成 MySQL 从节点，利用 MySQL 主从同步机制获取 binlog 日志进行增量解析。本指南基于 KFS 产品手册整理，适用于基于 MySQL 单机或主从架构的实时数据同步场景。

## 操作目标与环境准备

在开始配置前，请确保目标环境满足以下前置条件。KFS 通过读取 MySQL 的 binlog 日志实现数据捕获，因此源端 MySQL 必须开启 Binlog 功能，且推荐采用 Row 格式以确保数据变更的精确性。

1.  <strong>权限准备</strong>：创建用于同步的 MySQL 用户，并授予 `REPLICATION SLAVE` 权限。出于安全考虑，建议遵循最小权限原则，仅授予同步所需权限，不授予 DDL 操作权限。
2.  <strong>网络连通性</strong>：确保 KFS 服务器能够访问 MySQL 源端的数据库端口（默认 3306）以及 KFS 自身的 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）。
3.  <strong>版本兼容性</strong>：KFS 支持多种主流关系型数据库作为源端。具体兼容性矩阵建议查阅官方技术资料，以确保所选 MySQL 版本与当前 KFS 版本完全兼容。

## 安装部署与角色分配

KFS 的安装部署需遵循标准链路。在 MySQL 作为源端的场景中，KFS 服务角色被定义为 `master`。

1.  <strong>解压与初始化</strong>：将 KFS 安装包解压至指定目录，在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
2.  <strong>校验与安装</strong>：执行 `fspm validate` 校验配置文件完整性，随后执行 `fspm install` 完成安装。
3.  <strong>License 部署</strong>：将 `license.dat` 文件复制到 KFS 安装目录。
4.  <strong>端口确认</strong>：
    *   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
    *   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于源端日志解析服务。
    *   ⚠️ <strong>注意</strong>：请勿将 8088 误写为默认管控端口，管控平台默认端口为 8089，服务中心为 8090，比对服务为 8091。

## 关键配置步骤

配置的核心在于 `flysync.ini` 文件。对于 MySQL 源端，需在配置文件中定义 `mysql_master` 段，并设置关键参数以确保同步链路的稳定与数据的正确性。

### 1. 基础连接配置

在 `flysync.ini` 中配置 MySQL 源端的基本连接信息：

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
```

*   `role=master`：标识该服务为源端。
*   `replication-host` / `replication-port`：指向 MySQL 数据库的实际 IP 和端口。
*   `datasource-type=mysql`：明确数据源类型为 MySQL。
datasource-mysql-conf=<my.cnf 路径>

### 2. 异构同步与唯一性配置

为避免异构数据库同步时的字符集乱码问题，并确保 KFS 在 MySQL 主从拓扑中的唯一性，必须配置以下参数：

```ini
enable-heterogeneous-master=true
property=replicator.extractor.dbms.serverId=1001
```

*   <strong>`enable-heterogeneous-master=true`</strong>：<strong>建议开启</strong>。此参数用于启用异构数据库间的字符集转换处理机制，有效防止同步过程中出现字符串乱码。
*   <strong>`serverId`</strong>：<strong>必须唯一</strong>。KFS 配置中的 `serverId` 必须设置为一个唯一值，且不能与 MySQL 源端现有的其他从库（Slave）的 `serverId` 冲突。建议建立统一的 `serverId` 分配机制，例如使用 KFS 实例的 IP 后段或特定序列号。

### 3. 恢复与过滤配置

配置自动恢复参数，以应对网络抖动或服务重启：

```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

*   这些参数定义了 KFS 在连接断开后的重试策略。`repl_auto_recovery_max_attempts` 默认为 30 次，`repl_auto_recovery_delay_interval` 默认为 60 秒，`repl_auto_recovery_reset_interval` 默认为 300 秒。这些是官方推荐的默认值，可根据现场网络稳定性调整。

## 服务启动与验证

配置完成后，需按顺序启动服务并验证同步链路状态。

### 1. 启动与重置

首次启动或配置修改后，需执行初始化命令：

```bash
replicator start offline
```

若服务状态异常或需重新应用配置，可执行重置命令：

```bash
fsrepctl -service mysql reset -all -y
```

### 2. 在线同步启动

当需要指定断点续传位置时，使用 `online` 命令并指定 binlog 文件和偏移量：

```bash
fsrepctl -service mysql online -from-event <binlog文件>:<偏移量>
```

*   ⚠️ <strong>警告</strong>：指定的 binlog 文件必须在 MySQL 源端仍然存在。如果 binlog 已被 MySQL 清理，同步将失败。

### 3. 验证方法

配置生效后，通过以下方式验证同步状态：

1.  <strong>检查服务状态</strong>：
    执行 `fsrepctl services` 或 `fsrepctl -service mysql_master status`，确认输出中包含 `state: ONLINE`。
2.  <strong>检查 MySQL 进程</strong>：
    在 MySQL 源端执行 `SHOW PROCESSLIST`，应能看到 KFS 伪装成的从库连接。
3.  <strong>检查日志</strong>：
    查看 KFS 日志文件（如 `fsrepsvc.log`、`replicator-user.log`），确认无连接拒绝或认证失败错误。
4.  <strong>数据一致性校验</strong>：
    在目标端数据库执行查询，确认数据已实时变更。

## 常见问题与最佳实践

### Q: KFS 配置 MySQL 源端时，`serverId` 应该如何设置？
A: 必须设置一个唯一值，且不能与 MySQL 源端现有的其他从库（Slave）的 `serverId` 冲突。建议在 KFS 配置文件中通过 `property=replicator.extractor.dbms.serverId` 明确指定，并建立统一的分配机制。

### Q: 为什么同步后的数据会出现乱码？
A: 这是异构数据库同步的常见问题。请在 KFS 源端配置中开启 `enable-heterogeneous-master=true` 参数，以启用专门的字符集转换处理机制。

### Q: 如何重置 KFS 的 MySQL 源端服务状态？
A: 可以使用命令 `fsrepctl -service mysql reset -all -y` 进行重置。这通常用于在配置修改后或出现异常状态时恢复服务。

### Q: KFS 默认监听哪些端口用于 MySQL 源端同步？
A: KFS 实例的 RMI 端口默认为 <strong>11000</strong>，KFS 服务的 KUFL 端口默认为 <strong>3112</strong>。请确保这些端口在防火墙中已开放，且未被其他服务占用。

### Q: 如果 MySQL 的 binlog 被清理了，KFS 还能同步吗？
A: 不能。KFS 需要读取 MySQL 的 binlog 文件。如果 binlog 被清理，需要使用 `fsrepctl -service mysql online -from-event` 命令指定一个仍然存在的、较新的 binlog 文件和偏移量来重新建立同步点。

💡 <strong>建议</strong>：确保 MySQL 源端的 binlog 保留时间足够长，以覆盖 KFS 的最大同步延迟窗口。同时，针对 KFS 的 RMI (11000) 和 KUFL (3112) 端口建立监控告警，以便及时发现网络或服务异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
