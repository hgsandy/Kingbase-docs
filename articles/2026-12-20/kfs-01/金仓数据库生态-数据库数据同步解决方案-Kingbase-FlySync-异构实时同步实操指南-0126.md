# 金仓数据库生态｜数据库数据同步解决方案：Kingbase FlySync 异构实时同步实操指南

本文旨在指导运维工程师完成<strong>[电科金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）</strong>的部署、配置及验证。KFS 是一款独立于数据库运行的数据同步软件，通过物理日志解析技术，实现异构数据平台间的实时、增量数据同步，具备断点续传、数据校验及高容错特性。本指南适用于 Oracle、MySQL、多种主流数据库及数据源之间的数据同步链路搭建。

## 1. 操作目标

本操作的核心目标是建立一条稳定、低延迟的异构数据同步链路。通过标准命令行部署 KFS，配置源端与目标端的连接参数，并指定同步范围。最终通过日志监控与服务状态检查，确认数据流转正常，满足异地容灾或数据集中共享的业务需求。

## 2. 环境准备

在开始安装前，需确保服务器环境满足 KFS 运行要求，并配置好源端与目标端数据库的基础权限。

### 2.1 系统与环境要求

KFS 依赖 Java 运行环境。请确保服务器已安装匹配版本的 JDK。磁盘空间需预留足够容量以存储加密跟踪文件（[KUFL](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)），建议根据业务日志量预留至少数倍于日增量的空间。

### 2.2 前置检查清单

- <strong>源端配置</strong>：源数据库需开启归档日志（如 Oracle Archive Log 或 MySQL Binlog）。若为 Oracle，需开启最小附加日志以支持物理日志解析。
- <strong>目标端权限</strong>：在目标库创建专用的同步用户（如 `sync_user`），并赋予其 DDL 和 DML 权限。
- <strong>网络连通</strong>：确保 KFS 服务器与源/目标数据库之间的网络互通，特别是 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）需开放。

## 3. 安装部署

KFS 采用解压即用的安装模式，无需复杂的安装程序。

### 3.1 解压与目录结构

将安装包上传至服务器，并执行解压命令。

```bash
# 解压安装包（示例）
tar -zxvf kingbaseflysync-*.tar.gz
```

<strong>预期结果</strong>：生成 `kingbaseflysync` 主目录，包含 `bin`（脚本）、`conf`（配置）、`lib`（依赖库）等子目录。

### 3.2 依赖组件配置

KFS 通过 JDBC 连接数据库。请将源端和目标端数据库对应的 JDBC 驱动 JAR 包复制到 KFS 安装目录的 `lib` 文件夹下。

<strong>验证方法</strong>：进入 `lib` 目录，确认存在对应的 `.jar` 文件（如 `mysql-connector-java.jar` 或 `ojdbc8.jar`）。

## 4. 配置步骤

KFS 的核心配置位于 `flysync.ini` 文件中。该文件定义了服务端口、集群模式、源端与目标端的连接信息及同步规则。

### 4.1 核心配置文件修改

在 `$HOME` 目录下创建或编辑 `flysync.ini`。以下是关键配置项说明：

```ini
[defaults]
# 安装目录
install-directory=/opt/kfs/install
# RMI 端口，用于服务间通信
rmi-port=11000
# 启用 HA 集群模式
repl_ha_cluster_mode=true
# 目标端 HA 集群配置（示例）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端 HA 集群配置（示例）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
# 角色定义
role=master
# 源端数据库连接信息
master=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<替换为实际密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# KUFL 端口，默认 3112
kufl-port=3112

[kes_slave]
# 角色定义
role=slave
# 目标端数据库连接信息
master=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<替换为实际密码>
datasource-type=kingbase
# 目标端 KUFL 端口
kufl-port=3113
```

⚠️ <strong>警告</strong>：`replication-password` 为敏感信息，请确保配置文件权限设置为 `600`，仅安装用户可读写。

### 4.2 同步规则配置

通过 `property` 参数指定同步范围，避免全量同步带来的性能压力。

- <strong>指定同步对象</strong>：使用 `property=replicator.filter.replicate.do=flysync.*` 指定同步的 Schema 或表。
svc-extractor-filters=replicate
- <strong>正则过滤</strong>：支持使用正则表达式进行更精细的表名或字段过滤。

### 4.3 版本适配性检查

KFS 支持多种主流关系型数据库、开源数据库及云数据库。请确认源端和目标端的数据库版本在支持列表中。若使用特定小版本，建议先进行小规模 POC 测试。

## 5. 验证测试

配置完成后，需通过命令行工具验证安装有效性并启动服务。

### 5.1 安装校验与启动

1. <strong>校验配置</strong>：执行 `fspm validate` 命令，检查 `flysync.ini` 语法是否正确。
2. <strong>安装服务</strong>：执行 `fspm install` 完成服务注册。
3. <strong>复制 License</strong>：将 `license.dat` 复制到 `install-directory` 下。
4. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

<strong>预期结果</strong>：服务启动无报错，进程正常运行。

### 5.2 服务状态验证

使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态
fsrepctl services
```

<strong>验证方法</strong>：输出中应显示 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log`。

### 5.3 数据同步功能验证

1. <strong>源端操作</strong>：在源数据库执行简单的 INSERT 或 UPDATE 操作。
2. <strong>目标端检查</strong>：观察目标库对应表的数据是否同步更新。
3. <strong>延迟监控</strong>：通过 `fsrepctl` 或监控工具查看 `appliedLatency`，企业版最小同步延迟可达 <strong>50ms</strong> 级别。

⚠️ <strong>警告</strong>：在生产环境进行全量搬迁时，性能指标因硬件而异。通常全量搬迁能力约为 <strong>文档给出的全量搬迁口径</strong>，具体性能需结合实际环境测试，不可线性外推。

## 6. 常见问题

### Q：源端日志解析失败，提示日志缺失或权限错误？
A：请检查源端数据库是否开启了归档日志（Archive Log/Binlog）及最小附加日志。同时确认同步用户是否有读取日志的权限。

### Q：目标端写入报错，提示字段类型不匹配？
A：异构同步中，Oracle 的 Date/Number 类型与 MySQL 的 Timestamp/Decimal 类型可能存在映射差异。请在 `flysync.ini` 中配置数据转换规则，或使用 KFS 提供的字段映射功能。

### Q：同步延迟突然升高？
A：检查网络带宽是否瓶颈，或目标端数据库负载是否过高。KFS 支持多线程并行解析与入库，若数据量大，可检查是否触发了资源配额限制。

### Q：如何监控同步状态？
A：KFS 提供可视化监控平台（默认端口 8089）及命令行工具。可通过 `fsrepctl` 查看 `appliedLastSeqno` 的增长情况，确认数据流转量。

### Q：KUFL 文件占用磁盘空间过大？
A：KUFL 是加密跟踪文件，用于断点续传。若磁盘空间不足，可配置清理策略或扩展磁盘。企业版支持自动清理机制，需确保配置正确。

## 7. 最佳实践

### 💡 建议：启用企业版高级特性

在生产环境中，建议启用 [KFS 企业版的高级特性](https://www.kingbase.com.cn/news/details_584_21972.html)以提升稳定性：

1. <strong>断点续传</strong>：确保配置了 `repl_auto_recovery` 相关参数，支持数据库重启或主备切换后的自动恢复，保证数据不丢失。
2. <strong>性能调优</strong>：开启多线程并行解析、小事务合并及传输压缩。这能将源系统 CPU 占用率控制在 <strong>5%</strong> 以内，显著提升同步效率。
3. <strong>大事务处理</strong>：对于大事务，启用分片机制，避免长事务阻塞同步链路。

通过上述步骤，您可以快速搭建并验证一个高可靠、低延迟的异构数据同步链路。具体兼容性建议联系厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
