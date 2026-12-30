# 金仓数据库生态｜MongoDB数据同步：基于Kingbase FlySync的异构数据实时同步指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档面向已采购并部署电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份**跟着做就能跑通**的实操指南。随着企业数据架构向多模态演进，**将 MongoDB 作为数据同步的目标端**已成为常见场景。本文档基于 KFS V2R2 版本及以上，详细演示如何配置 KFS 将异构数据实时同步至 MongoDB 目标端，涵盖安装、配置、验证及性能优化。

## 操作目标

本指南的核心目标是完成 KFS 向 MongoDB 目标端的数据同步链路搭建。通过配置，实现源端数据到 MongoDB 的实时复制，确保数据的一致性与低延迟。

**适用环境：**
*   **软件版本**：Kingbase FlySync V2R2 及以上版本（明确支持 MongoDB 作为目标端）。
*   **源端**：支持多种主流关系型数据库、开源数据库、云数据库及消息队列（具体兼容性建议联系厂商确认）。
*   **目标端**：MongoDB 集群或单节点。
*   **网络**：源端、KFS 服务节点、目标端 MongoDB 之间网络互通，端口白名单已配置。

## 环境准备

在开始安装前，需确保基础环境满足 KFS 运行要求。

1.  **系统检查**：确认 Linux 操作系统已安装 JDK 8 或更高版本（具体版本依赖 KFS 安装包要求）。
2.  **网络连通性**：
    *   KFS 服务节点需能访问源端数据库的复制端口（`replication-port`）。
    *   KFS 服务节点需能访问目标端 MongoDB 的端口（默认 27017，或通过 `replication-port` 自定义）。
    *   **关键端口白名单**：确保以下端口在防火墙中开放：
        *   `11000`/`11001`：RMI/JMX 通信端口。
        *   `3112`：KUFL 中间文件传输端口（默认值，可自定义）。
        *   `8089`：管控平台端口。
        *   `8090`：服务中心端口。
        *   `8091`：比对服务端口。
3.  **权限准备**：
    *   创建 KFS 安装用户（如 `kfsuser`），确保该用户对安装目录有读写权限。
    *   在 MongoDB 目标端创建专用同步用户（如 `sync_user`），赋予读写权限。**注意**：虽然示例配置中可能展示空密码，但生产环境严禁使用空密码。

## 安装部署

KFS 的安装采用标准命令行形态，无需图形界面依赖。

### 步骤 1：解压与目录规划

将安装包解压至目标目录，并规划安装路径。

```bash
# 示例：解压安装包
tar -zxvf flysync-v2r2.tar.gz -C /opt/

# 规划安装目录，例如 /opt/kfs/install
mkdir -p /opt/kfs/install
```

**预期结果**：解压后的文件结构完整，安装目录 `/opt/kfs/install` 存在且属于 `kfsuser`。

### 步骤 2：初始化配置与校验

在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件，并使用 `fspm` 工具进行校验。

```bash
# 切换到安装用户
su - kfsuser

# 编写 flysync.ini (内容见下文配置章节)
vi ~/flysync.ini

# 执行校验命令（整行不带参数）
fspm validate
```

**预期结果**：命令执行后无报错输出，提示 `Validation passed` 或类似成功信息。若报错，请根据提示修正 `flysync.ini` 中的语法错误。

### 步骤 3：安装服务

执行安装命令，将 KFS 服务注册到系统中。

```bash
# 执行安装
fspm install

# 复制 license.dat 到安装目录
cp /path/to/license.dat /opt/kfs/install/
```

**预期结果**：安装脚本执行完毕，安装目录下生成必要的脚本和配置文件。

### 步骤 4：启动服务

启动 KFS 核心服务，并验证状态。

```bash
# 启动 replicator 服务
replicator start

# 检查服务状态
fsrepctl services
```

**预期结果**：
*   `fsrepctl services` 输出中，关键服务的 `state` 字段显示为 **`ONLINE`**。
*   若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

## 配置步骤

配置是同步链路的核心。KFS 使用 `flysync.ini` 文件定义源端（Master）和目标端（Slave）的角色及连接信息。

### 步骤 5：配置源端（Master）

在 `flysync.ini` 中定义源端服务。假设源端为 MySQL 或 KES。

```ini
[defaults]
# 全局默认配置
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 启用 HA 集群模式（可选，根据拓扑需求）
repl_ha_cluster_mode=true

[mysql_master]
role=master
# 源端数据库 IP
master=DB_HOST
# 当前服务器 IP
members=DB_HOST
# KUFL 端口
kufl-port=3112
# 源端数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<源端密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 指定同步范围，例如同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 避免 MySQL 字符串乱码
enable-heterogeneous-master=true
```

**预期结果**：配置文件中 `[mysql_master]` 段落下参数完整，无语法错误。

### 步骤 6：配置目标端（MongoDB Slave）

在 `flysync.ini` 中定义 MongoDB 目标端。**注意**：KFS V2R2 明确支持将 MongoDB 作为目标端（`role=slave`）。

```ini
[mongodb_slave]
role=slave
# 指向源端 KFS 服务 IP
master=DB_HOST
# 源端 KUFL 端口
master-kufl-port=3112
# 当前服务器 IP
members=DB_HOST
# 目标端 KUFL 端口
kufl-port=3113
# MongoDB 目标端连接信息
replication-host=DB_HOST
replication-port=27017
# 生产环境请替换为实际用户和密码
replication-user=sync_user
replication-password=<MongoDB密码>
# 指定数据源类型为 MongoDB
datasource-type=mongodb
# 启用自动索引优化写入性能
replicator.applier.dbms.autoIndex=true
```

**预期结果**：
*   `datasource-type` 明确设置为 `mongodb`。
*   `role` 设置为 `slave`。
*   `replicator.applier.dbms.autoIndex=true` 已配置，用于**提升 MongoDB 写入性能**。

⚠️ **警告**：示例配置中 `replication-password` 可能展示为空或占位符。**严禁在生产环境中使用空密码**。请确保 MongoDB 目标端已创建对应用户并设置强密码，否则同步服务启动后将因认证失败而报错。

### 步骤 7：验证配置

修改配置后，需重新校验并重启服务。

```bash
# 再次校验
fspm validate

# 重启服务使配置生效
fsrepctl -service mongodb_slave reset -all -y
replicator start
```

**预期结果**：校验通过，服务重启后状态恢复为 `ONLINE`。

## 验证测试

配置完成后，需通过多维度验证同步链路的健康度。

### 步骤 8：链路连通性验证

使用 `fsrepctl` 命令检查目标端服务的详细状态。

```bash
fsrepctl -service mongodb_slave status
```

**预期结果**：
*   输出中包含 `state: ONLINE`。
*   查看 `appliedLastSeqno`（已应用序列号）是否持续增长。
*   查看 `appliedLatency`（应用延迟）。

### 步骤 9：延迟与一致性验证

1.  **延迟监控**：
    *   KFS 的最小数据同步延迟指标为 **50ms**。
    *   执行 `fsrepctl -service mongodb_slave status`，观察 `appliedLatency`。
    *   **判断标准**：若 `appliedLatency` 为 **0** 且源端无新数据产生，说明数据已完全追平。

2.  **数据一致性比对**：
    *   在源端和目标端分别执行计数查询。
    *   源端：`SELECT COUNT(*) FROM flysync.test_table;`
    *   目标端（MongoDB）：`db.test_table.countDocuments()`
    *   **验证方法**：对比两者结果，确保条数一致。

3.  **日志审计**：
    *   检查 `replicator-user.log` 和 `failure_record_file.log`，确认无同步错误记录。
    *   KFS 支持同步记录审计，可通过管控平台查看同步历史。

## 常见问题

### Q：KFS V2R2 是否支持将 MongoDB 作为数据源（Source）？
**A**：根据现有证据，KFS V2R2 明确支持将 MongoDB 作为**目标端**（Target）。对于 MongoDB 作为源端的支持情况，证据库召回不足，建议参考最新官方文档或联系技术支持。本文档主要演示 MongoDB 作为目标端的配置。

### Q：在配置 MongoDB 目标端时，`replication-user` 和 `replication-password` 应该如何设置？
**A**：官方示例中提供了 `replication-user=` 和 `replication-password=REDACTED` 的空配置示例。但在生产环境中，强烈建议为 MongoDB 创建专用同步用户并设置强密码，将配置修改为 `replication-user=sync_user` 和 `replication-password=REDACTED`。

### Q：如何优化 KFS 向 MongoDB 写入数据的性能？
**A**：可以在目标端配置中启用 `replicator.applier.dbms.autoIndex=true`。该参数允许 KFS 自动管理索引以提高更新性能，减少手动维护索引的开销。

### Q：如何判断 KFS 同步链路是否已追平（Lag=0）？
**A**：可以通过查看同步服务的状态信息，关注 `appliedLatency` 字段。如果 `appliedLatency` 为 0 且源端无新数据产生，则说明数据已追平。同时，最小数据同步延迟指标为 50ms。

### Q：安装 KFS 时，`install-directory` 和环境变量文件 `profile-script` 有什么作用？
**A**：`install-directory` 指定 KFS 同步服务的安装目录（如 `/opt/kfs/install`）。`profile-script` 指定环境变量文件（如 `~/.bash_profile`），用于在 KFS 服务启动时加载必要的 Java 或其他依赖环境变量，确保服务正常运行。

## 最佳实践

💡 **建议**：
1.  **生产安全**：务必配置 MongoDB 目标端的认证用户，避免使用默认或空密码，防止数据泄露或同步中断。
2.  **性能调优**：对于高写入量的场景，务必启用 `replicator.applier.dbms.autoIndex=true`，并监控 MongoDB 的磁盘 I/O 和 CPU 使用率。KFS 同步进程对源系统的 CPU 占用率应控制在 **5%以内**。
3.  **监控告警**：利用 KFS 管控平台监控 `state: ONLINE/OFFLINE/ERROR` 状态变化。配置 `appliedLatency` 告警阈值，确保延迟在可接受范围内。
4.  **断点续传**：KFS 支持断点续传，包括数据库重启、主备切换及软件故障后的续传。在计划内维护前，建议先暂停同步任务，维护结束后自动恢复。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
