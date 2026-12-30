# 金仓数据库生态｜Kingbase FlySync安装配置：从零搭建异构数据同步链路

本文档旨在为运维工程师和DBA提供一份可落地的 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 安装与配置指南。KFS 是一款高性能的异构数据同步工具，支持从多种主流数据库及数据源进行实时增量同步。通过本指南，您可以从零开始搭建一条高可靠、断点续传的异构数据同步链路，实现数据在异构平台间的任意方向按需流转。

## 1. 操作目标

### 1.1 适用场景与目标
本操作适用于异地容灾、数据集中共享及云迁移等场景。核心目标是建立源端与目标端之间的稳定连接，实现数据状态的实时监控与校验。通过配置 KFS，您可以实现 **数据不丢失、状态可监控、流转数据量可统计、同步结果可校验** 的业务需求。

### 1.2 前置环境要求
在开始安装前，请确保目标服务器满足以下基础条件：
*   **操作系统**：支持主流 Linux 发行版（如 CentOS 7+、Ubuntu 18.04+ 等）。
*   **用户权限**：建议使用非 root 用户（如 `kfs` 或 `admin`）进行安装，具备对安装目录的读写权限。
*   **网络连通性**：源端与目标端服务器之间需保持网络互通，且防火墙已放行 KFS 所需的服务端口。

## 2. 环境准备

### 2.1 系统资源与依赖检查
KFS 企业版具备高性能资源控制能力，同步进程对源系统 CPU 占用率通常控制在 **5% 以内**。建议检查服务器内存与磁盘 I/O，确保满足同步负载需求。对于高并发场景，建议启用多处理器与多线程并行解析入库。

### 2.2 网络端口规划
KFS 服务依赖多个端口进行通信。请提前规划并开放以下端口（默认值，可根据实际环境调整）：
*   **RMI 端口**：默认 `11000`，用于服务间远程调用。
*   **KUFL 端口**：默认 `3112`，用于日志解析与数据捕获。
*   **其他端口**：若部署管控平台或 HA 集群，需额外开放如 `8089`（管控平台）、`8090`（服务中心）等端口。请确保这些端口未被其他服务占用。

### 2.3 数据库前置配置清单
*   **源端数据库**：需开启归档日志（Archive Log）或 Binlog，并创建具有读取权限的同步专用用户（如 `sync_user`）。
*   **目标端数据库**：需创建对应的目标库和表结构，确保目标库用户具备 DML 写入权限。
*   **版本兼容性**：建议源端与目标端安装的 KFS 软件版本保持一致，以避免潜在的兼容性问题。

## 3. 安装部署

### 3.1 解压与目录初始化
将 KFS 安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。

```bash
# 假设安装包名为 kfs-installer.tar.gz
tar -zxvf kfs-installer.tar.gz
cd kfs-install-dir
```

### 3.2 创建 KFS 实例
解压后，需生成配置文件 `flysync.ini`。此文件是 KFS 的核心配置，定义了安装路径、服务角色及数据库连接信息。

```bash
# 初始化配置，生成 flysync.ini
./fspm init
```

**预期结果**：当前目录下生成 `flysync.ini` 文件。

### 3.3 验证实例创建成功
使用 `fspm validate` 命令校验配置文件语法是否正确。该命令仅校验 `flysync.ini`，不带其他参数。

```bash
./fspm validate
```

**预期结果**：若配置无误，命令行应输出 `Validation successful` 或类似成功提示；若有错，请根据报错信息修正 `flysync.ini`。

## 4. 配置步骤

### 4.1 核心配置文件 `flysync.ini` 详解
`flysync.ini` 采用 INI 格式，包含 `[defaults]` 全局配置及各个服务实例配置。以下是关键配置项说明：

*   `install-directory`：KFS 安装目录。
*   `role`：定义角色，`master` 为源端，`slave` 为目标端。
*   `replication-host/port/user/password`：目标数据库的连接信息。
*   `datasource-type`：数据源类型（如 `mysql`, `kingbase` 等）。

### 4.2 源端与目标端连接参数配置
以下是一个典型的异构同步配置示例，源端为 MySQL，目标端为 KingbaseES。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<您的密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 恢复参数示例：最大尝试次数30，延迟间隔60s，重置间隔300s
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<您的密码>
datasource-type=kingbase
```

### 4.3 同步范围与过滤规则配置
KFS 支持按需定制同步，可通过正则表达式或通配符指定同步对象。使用 `property` 参数控制同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。真正的同步范围由 `replicator.filter.replicate.do` 控制。

### 4.4 版本兼容性注意事项
**建议源端与目标端 KFS 版本保持一致**。虽然 KFS 支持广泛的异构数据源（包括多种主流关系型数据库、开源数据库及云数据库等），但不同版本的 KFS 在协议解析上可能存在差异。若版本不一致，可能导致同步中断或数据解析错误。

## 5. 验证测试

### 5.1 启动服务与状态检查
配置完成后，复制 `license.dat` 到安装目录，然后启动服务。

```bash
# 复制许可证文件
cp license.dat /opt/kfs/install/

# 启动同步服务
./fspm install
replicator start
```

**预期结果**：服务启动后，使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查状态。

**验证方法**：执行状态检查命令，应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

### 5.2 链路连通性验证
在源端数据库执行少量 DML 操作（如插入一条测试数据）。

**验证方法**：观察目标端数据库，数据应在 **50ms** 左右的延迟内同步完成。同时，监控 KFS 控制台或日志中的 `appliedLastSeqno` 是否增长，以及 `appliedLatency` 是否在合理范围内。

### 5.3 数据同步效果验证
执行批量数据插入或更新，验证 **断点续传** 能力。

**验证方法**：模拟网络中断或重启 KFS 服务，恢复后检查同步是否自动从断点处继续，且无数据丢失。KFS 企业版支持高容错，可在数据库重启或主备切换后自动恢复同步。

## 6. 常见问题

### 6.1 端口冲突或连接拒绝
**Q：KFS 的默认端口是多少？如果端口被占用该如何处理？**
A：KFS 实例 RMI 端口默认为 11000，KUFL 端口默认为 3112。若被占用，需在 `flysync.ini` 中修改为可用端口，并确保防火墙放行。

### 6.2 同步延迟过高或中断
**Q：同步过程中出现网络中断，数据会丢失吗？**
A：不会。KFS 具备高容错能力，支持断点续传及自动恢复。在软件故障或网络中断后，可自动从断点处继续同步。

### 6.3 对象过滤规则不生效
**Q：如何配置只同步特定数据库或表？**
A：在 `flysync.ini` 中使用 `property=replicator.filter.replicate.do` 参数。例如 `flysync.*` 表示同步 flysync 库下所有表；也可使用正则表达式进行更细粒度过滤。

### 6.4 版本不一致导致的兼容性问题
**Q：源端和目标端的 KFS 版本需要一致吗？**
A：是的，建议源端与目标端 KFS 版本保持一致，以避免潜在的兼容性问题。

### 6.5 资源占用过高
**Q：KFS 对源系统资源占用大吗？**
A：KFS 支持资源控制，同步进程对源系统 CPU 占用率通常控制在 5% 以内。若占用过高，可检查是否开启了过多的并行解析线程或调整批处理大小。

## 7. 最佳实践

### 7.1 高可用与容灾配置建议
KFS 支持双向同步，可实现 **双活容灾** 业务需求。在生产环境中，建议配置 HA（高可用）集群，确保单点故障不影响同步链路。

### 7.2 性能优化与资源控制
对于大数据量同步场景，建议启用 **多处理器、多线程并行解析/入库** 及 **小事务合并入库** 功能。同时，开启数据传输压缩，可减少网络带宽占用，提升同步效率。

### 7.3 运维监控与审计
定期查看 `replicator-user.log` 和 `failure_record_file.log`，监控同步状态。KFS 支持同步记录审计，建议开启审计功能，以便追踪数据流转历史，满足合规性要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
