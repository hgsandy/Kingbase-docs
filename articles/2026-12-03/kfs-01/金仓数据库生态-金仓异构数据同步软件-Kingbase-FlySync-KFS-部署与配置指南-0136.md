# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync（KFS）部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在为已采购 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 的 DBA 和运维工程师提供标准化的部署指南。KFS 是一款面向异构数据源的实时数据同步工具，支持 Oracle、MySQL、SQL Server 等多种主流关系型数据库及云数据库，适用于异地容灾、数据集中共享与分发、数据分析平台建设等场景。通过本文档，您可以快速完成从环境检查、组件安装、参数配置到链路验证的全过程，确保异构数据同步链路顺利跑通。

## 1. 操作目标与适用环境

本指南的操作目标是帮助您在异构数据源（如 Oracle、MySQL 等）与金仓数据库（KingbaseES）之间建立实时数据同步链路。适用环境包括中标麒麟、银河麒麟、其他 Linux 发行版以及 Windows 操作系统，CPU 架构涵盖 X86、龙芯、飞腾、鲲鹏等。

**关键信息**：KFS 的核心部署包含 **服务中心（Manager）**、**管控平台（Console）**、**比对服务（Compare）** 和 **同步程序（Replicator）** 四大组件。部署前请确保已获取这四个安装包，并确认源端数据库（如 Oracle 19c RAC、MySQL 5.7/8.0）与目标端数据库（如 KingbaseES V9）的兼容性。

## 2. 环境准备

在开始安装前，需完成基础环境的检查与资源规划。

### 2.1 系统与环境要求

KFS 对操作系统和硬件具有广泛的兼容性。请确认服务器操作系统为中标麒麟、银河麒麟、其他主流 Linux 或 Windows。CPU 架构需支持 X86、龙芯、飞腾、鲲鹏等。

### 2.2 前置依赖检查

1.  **JDK 环境**：确保服务器上已安装 JDK 1.8 或更高版本，并配置 `JAVA_HOME` 环境变量。
2.  **数据库权限**：
    *   **源端**：需具备读取物理日志（如 Redo Log、Binlog）的权限，并创建专用的同步用户（如 `sync_user`）。
    *   **目标端**：需具备创建表、插入数据的权限。
3.  **网络连通性**：确保部署 KFS 的服务器与源/目标数据库之间网络互通，且防火墙已放行所需端口。

### 2.3 资源规划

建议为每个组件分配独立的服务器或容器资源。对于大规模数据同步场景，**Replicator** 组件对 CPU 和内存资源消耗较大，建议根据数据量级预留充足资源。

## 3. 安装部署

KFS 的安装采用命令行方式，需依次安装各组件。

### 3.1 组件包获取与解压

将下载的安装包上传至服务器，并解压。假设安装包为 `kfs-manager.tar.gz` 等，解压后得到对应的安装目录。

### 3.2 服务中心 (Manager) 安装

服务中心负责元数据管理和任务调度。

```bash
# 进入解压后的 manager 目录
cd /opt/kfs/install/manager

# 执行安装脚本（具体命令视安装包版本而定，通常为 install.sh）
./install.sh
```

**预期结果**：安装脚本执行完毕，无报错信息，提示服务安装成功。

**验证方法**：执行 `ps -ef | grep manager`，确认进程存在。

### 3.3 管控平台 (Console) 安装

管控平台提供 Web 可视化配置界面。

```bash
# 进入 console 目录
cd /opt/kfs/install/console

# 执行安装
./install.sh
```

**预期结果**：安装成功，Web 服务启动。

**验证方法**：在浏览器访问 `http://<Console_IP>:<默认端口>`，若能打开登录界面，则安装成功。

### 3.4 同步程序 (Replicator) 部署

同步程序负责实际的日志捕获和数据投递，需部署在源端和目标端服务器上。

```bash
# 在源端和目标端分别执行
cd /opt/kfs/install/replicator
./install.sh
```

**预期结果**：Replicator 服务注册成功。

**验证方法**：执行 `fsrepctl services`，查看服务状态。

### 3.5 比对服务 (Compare) 安装

比对服务用于数据一致性校验。

```bash
# 进入 compare 目录
cd /opt/kfs/install/compare
./install.sh
```

**预期结果**：比对服务启动成功。

**验证方法**：执行 `fsrepctl services`，确认 Compare 服务状态为 `ONLINE`。

## 4. 配置步骤

安装完成后，需通过配置文件和管控平台进行详细配置。

### 4.1 全局参数配置

KFS 的全局配置写在 `flysync.ini` 文件中。需在安装用户 `$HOME` 目录下创建该文件，并配置 `[defaults]` 段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 其他 HA 相关配置...
```

**关键信息**：`rmi-port` 默认值为 **11000**，用于 RMI/JMX 通信。请确保该端口未被占用。

### 4.2 数据源配置

在 `flysync.ini` 中分别配置源端和目标端的数据源信息。

**源端配置示例（以 MySQL 为例）：**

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

**目标端配置示例（以 KingbaseES 为例）：**

```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

**验证方法**：执行 `fspm validate` 命令，校验 `flysync.ini` 配置的正确性。

### 4.3 同步任务配置

通过管控平台（Console）创建同步任务。

1.  登录 Console 界面。
2.  添加源端和目标端数据源。
3.  创建同步任务，选择 **CDC 捕获规则**（如全量+增量）。
4.  配置 **映射关系**，指定需要同步的表结构。
5.  选择 **拓扑结构**，如一对一、一对多或多对一。

### 4.4 容灾与一致性配置

在任务配置中，启用 **断点续传** 功能，确保网络中断后能自动恢复。同时，配置 **数据一致性比对** 策略，定期运行比对任务以发现并修复数据差异。

## 5. 验证测试

配置完成后，需进行全面的验证测试。

### 5.1 服务状态验证

执行以下命令检查各组件状态：

```bash
fsrepctl services
```

**预期结果**：所有服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志。

### 5.2 链路连通性测试

在 Console 中测试数据源连接，确保源端和目标端数据库连接正常。

### 5.3 同步功能验证

1.  启动同步任务。
2.  观察 **Replicator 日志**（`replicator-user.log`），确认有正常的 SCN/LSN 推进记录。
3.  在源端插入测试数据，检查目标端是否实时同步。

### 5.4 数据一致性校验

使用 Compare 服务对源端和目标端指定表进行数据比对，确认数据一致性。

## 6. 常见问题

### Q: 服务启动失败怎么办？
A: 检查端口是否冲突，特别是 RMI 端口（默认 11000）和 KUFL 端口（默认 3112/3113）。检查日志文件 `fsrepsvc.log` 获取详细错误信息。

### Q: 同步链路中断如何处理？
A: KFS 支持断点续传。链路恢复后，Replicator 会自动从上次中断位置继续。若无法自动恢复，检查网络连通性及数据库日志模式（如 Oracle 的 Archive Log 是否开启）。

### Q: 数据延迟高如何排查？
A: 检查 Replicator 线程数配置，适当增加线程数可提升吞吐量。同时检查网络带宽是否充足，以及源端数据库的日志生成速度。

### Q: 兼容性报错如何解决？
A: 确认源端和目标端数据库版本是否在支持列表中。对于特定版本，建议联系厂商确认兼容性。

## 7. 最佳实践

💡 **建议**：在生产环境中，建议对 **Manager** 和 **Console** 进行高可用部署，避免单点故障。对于 **Replicator**，可根据数据量级调整线程数，并预留足够的网络带宽，以确保实时同步的性能。定期运行数据比对任务，确保数据一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
