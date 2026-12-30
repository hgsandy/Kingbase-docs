# 金仓数据库生态｜Kingbase FlySync部署实操：从安装到配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2e2d995a-4993-4c08-b5c7-dcd762edd064.webp)

本文档旨在为已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师提供一份从零开始的可执行指南。KFS是一款面向异构数据平台的实时、增量数据同步产品，基于物理日志解析技术，支持多种同步拓扑、断点续传及数据一致性校验。本文覆盖从环境检查、软件安装、核心参数配置到同步链路验证的全过程，确保用户能够顺利完成部署并验证同步状态。

## 1. 操作目标与适用环境

本指南的操作目标是完成KFS在单机或集群环境下的基础部署与配置，建立稳定的数据同步链路。适用场景包括同城/异地容灾、数据库平滑升级替换、数据集中共享与分发以及数据分析平台建设。

**适用环境**：
- **操作系统**：Linux（如CentOS、Oracle Linux、Anolis等），需具备root或sudo权限。
- **数据库环境**：源端与目标端需支持多种主流数据库及数据源（关系型数据库、开源数据库、云数据库等），具体兼容性建议联系厂商确认。
- **网络环境**：KFS服务端需与源/目标数据库保持TCP连通性。

**前置检查清单**：
1. 源端数据库需开启归档模式（Archive Log），确保物理日志可被解析。
2. 目标端数据库需具备足够的表空间以接收同步数据。
3. 确认防火墙状态，确保相关端口开放（详见第2节）。

## 2. 环境准备

在开始安装前，需确保系统满足基本依赖要求。虽然KFS不强制绑定特定JDK版本，但需确保Java运行环境可用。

**步骤 1：检查Java环境**
执行以下命令确认Java已安装且版本符合要求（通常建议JDK 8或以上）：
```bash
java -version
```
**预期结果**：输出Java版本信息，无“command not found”错误。

**步骤 2：开放端口**
KFS依赖RMI端口和KUFL端口进行通信。默认情况下，RMI端口为**11000**，KUFL端口为**3112**。若使用默认端口，需确保防火墙放行：
```bash
# 以firewalld为例
firewall-cmd --permanent --add-port=11000/tcp
firewall-cmd --permanent --add-port=3112/tcp
firewall-cmd --reload
```
**预期结果**：端口监听状态正常，无连接拒绝错误。

## 3. 安装部署

KFS的安装采用标准命令行形态，通过解压、初始化配置、校验及安装服务完成。

**步骤 1：解压安装包**
将安装包上传至服务器，并解压到指定目录：
```bash
tar -zxvf KingbaseFlySync_Vxxx.tar.gz -C /opt/
```
**预期结果**：在 `/opt/` 目录下生成 `kingbaseflysync` 或类似名称的安装目录。

**步骤 2：初始化配置文件**
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，需包含安装路径、端口及数据源连接信息。

**步骤 3：校验配置**
进入安装目录，执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。注意：该命令不带参数，仅校验当前目录下的配置文件。
```bash
cd /opt/kingbaseflysync
./fspm validate
```
**预期结果**：控制台输出 `Validate Success` 或类似成功标识。若失败，请根据提示修正 `flysync.ini`。

**步骤 4：安装服务**
执行安装命令，将KFS注册为系统服务：
```bash
./fspm install
```
**预期结果**：控制台输出 `Installation Successful`。

**步骤 5：启动服务**
复制 `license.dat` 到安装目录，并启动同步服务：
```bash
cp license.dat /opt/kingbaseflysync/
./replicator start
```
**预期结果**：服务启动成功，无报错信息。

**验证方法**：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，检查输出中 `state` 字段是否为 `ONLINE`。

## 4. 配置步骤

KFS的配置主要通过 `flysync.ini` 文件完成。以下是关键参数的配置说明。

**4.1 基础服务配置**
在 `flysync.ini` 的 `[defaults]` 段中，配置安装路径及端口：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112
```
**预期结果**：服务启动时能正确绑定11000和3112端口。

**4.2 数据源连接配置**
在对应的数据源段（如 `[mysql_master]` 或 `[kes_slave]`）中，配置JDBC连接信息：
```ini
[mysql_master]
role=master
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
```
⚠️ **警告**：`replication-password` 为明文存储，建议修改配置文件权限为 `600`，仅允许安装用户访问。

**4.3 同步角色与拓扑配置**
通过 `role` 参数指定节点角色（`master` 或 `slave`）。KFS支持一对一、一对多、多对一等拓扑结构，具体由 `members` 和 `master` 参数决定。

**验证方法**：
重启服务后，检查日志文件（如 `fsrepsvc.log`），确认无 "Bind Exception" 或 "Connection Refused" 错误。

## 5. 验证测试

部署完成后，需通过管控平台和命令行验证同步链路的连通性与数据一致性。

**5.1 管控平台访问验证**
访问KFS提供的可视化管控平台。默认HTTP端口需根据实际安装配置确认（常见为8089，具体以安装文档为准）。
```bash
# 浏览器访问 http://<KFS_IP>:<HTTP_PORT>
```
**预期结果**：登录界面正常显示，可查看系统运行天数、启动时间及同步链路状态。

**5.2 同步链路连通性测试**
在管控平台创建同步任务，启动Extract和Replicate进程。
**预期结果**：任务状态从 "Idle" 变为 "Running"，且日志中显示 `state: ONLINE`。

**5.3 数据一致性校验**
执行一次全量搬迁或增量同步，观察监控面板指标：
- **实时同步速度**：查看条数/分钟。
- **成功率**：确认为100%。
- **同步延迟**：KFS支持最小50ms的延迟，需关注最大延迟时间指标。

**预期结果**：目标端数据行数与源端一致，无数据丢失。

## 6. 常见问题 (FAQ)

### Q：启动时提示端口 11000 或 3112 被占用怎么办？
A：修改 `flysync.ini` 中的 `rmi-port` 或 `kufl-port` 为其他可用端口，并确认防火墙放行新端口。

### Q：同步任务启动后状态为 Error，日志显示连接失败？
A：检查源/目标端的 JDBC 配置（IP、端口、用户、密码），确认网络连通性及数据库账户权限。

### Q：如何查看当前的同步延迟？
A：登录可视化管控平台，查看“实时同步延迟”或“最大延迟时间”指标。

### Q：数据库重启后，同步任务需要手动重启吗？
A：KFS支持断点续传和故障自动恢复。通常重启后服务会自动尝试重连并续传，但需检查任务状态是否为 Running。

### Q：如何配置只同步特定的表或列？
A：在同步任务配置中使用“过滤规则”，指定表名、列名映射或大小写转换规则。

## 7. 最佳实践

- **资源监控**：定期查看同步进程对源系统的 CPU 占用率，确保在 **5% 以内**，避免影响业务性能。
- **权限最小化**：用于同步的数据库账户仅授予 SELECT（源端）和 INSERT/UPDATE/DELETE（目标端）权限，遵循最小权限原则。
- **日志清理**：配置日志轮转策略，定期清理 `fsrepsvc.log` 等日志文件，避免磁盘占满影响 KUFL 端口通信。
- **变更管理**：修改同步拓扑或过滤规则前，先在测试环境验证，并备份配置文件。

💡 **建议**：在生产环境中，建议启用KFS的高可用（HA）功能，通过配置 `repl_ha_cluster_mode=true` 实现主备切换，进一步提升数据同步的可靠性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
