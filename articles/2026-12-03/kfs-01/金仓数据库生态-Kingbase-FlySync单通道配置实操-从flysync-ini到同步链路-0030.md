# 金仓数据库生态｜Kingbase FlySync单通道配置实操：从flysync.ini到同步链路

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e7a5f378-d5a9-4376-974a-1aa4ef489171.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的单通道同步配置指南。KFS 是数据同步工具，与 KingbaseES 数据库是不同产品，本文仅关注 KFS 的配置与链路验证，不涉及数据库内核操作。操作目标是通过修改 `flysync.ini` 配置文件，明确源端（Master）与目标端（Slave）的角色、IP、端口及数据库连接信息，并验证链路连通性。适用环境为 Linux 操作系统，KFS 版本以官方技术资料为准，其他数据库源/目标需确保网络互通且账号具备相应权限。

## 1. 操作目标与环境准备

### 1.1 本文档适用场景
本指南适用于 KFS 单通道数据同步场景，即从一个数据源实时同步数据到一个目标数据库。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端，但单通道配置的核心逻辑一致。

### 1.2 环境前置检查清单
在开始配置前，请确保满足以下条件：
- **网络连通性**：KFS 服务器与源端数据库、目标端数据库之间网络互通。
- **端口开放**：确保防火墙放行 KFS 内部通信端口（默认 `3112`）及数据库端口。
- **数据库账号**：源端数据库需具备同步账号权限（如 `REPLICATION` 权限），目标端需具备写入权限。
- **磁盘空间**：确保 KFS 安装目录及日志目录有足够空间。

## 2. 安装部署与基础验证

### 2.1 确认 KFS 安装目录及配置文件位置
KFS 安装后，核心配置文件为 `flysync.ini`，通常位于安装目录的 `conf` 子目录下。请确认安装路径，例如 `/opt/kfs/install`。

### 2.2 验证操作系统依赖与端口占用
执行以下命令检查端口占用情况，避免冲突：
```bash
# 检查 KFS 默认 kufl 端口 3112 是否被占用
netstat -tlnp | grep 3112
# 检查 RMI 端口 11000 是否被占用
netstat -tlnp | grep 11000
```
**预期结果**：若无输出，表示端口空闲；若有输出，需修改 `flysync.ini` 中的端口配置或终止占用进程。

## 3. 单通道配置实操：修改 flysync.ini

### 3.1 配置源端（Master）节点信息
在 `flysync.ini` 中新增或修改源端节点配置。假设源端为 MySQL，IP 为 `DB_HOST`，当前 KFS 节点 IP 为 `DB_HOST`。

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
enable-heterogeneous-master=true
```
**预期结果**：`role=master` 标识该节点为源端；`master` 指向 KFS 源端服务 IP；`members` 指向当前服务器 IP。

### 3.2 配置目标端（Slave）节点信息
在 `flysync.ini` 中新增或修改目标端节点配置。假设目标端为 KingbaseES，IP 为 `DB_HOST`，端口 `54306`。

```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54306
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```
**预期结果**：`role=slave` 标识该节点为目标端；`master` 指向源端 KFS 服务 IP；`master-kufl-port` 需与源端 `kufl-port` 一致。

### 3.3 配置同步范围与过滤规则（可选）
默认情况下，KFS 解析 DML 时，默认会解析所有表对象的 DML 语句。若需限制同步范围，使用 `property` 参数。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 4. 关键参数详解与版本适配

### 4.1 节点角色与地址参数说明
- **`role`**：`master` 为源端，`slave` 为目标端。
- **`master`**：KFS 源端服务的 IP 地址。
- **`members`**：当前运行 KFS 实例的服务器 IP 地址。
- **`replication-host`**：最终接收数据的数据库实例 IP 地址。

### 4.2 内部通信端口（kufl-port/rmi-port）配置
- **`kufl-port`**：KFS 服务的 kufl 端口号，默认 `3112`。
- **`rmi-port`**：KFS 实例的 rmi 端口号，默认 `11000`，需在 `[defaults]` 段配置。

```ini
[defaults]
rmi-port=11000
```
**预期结果**：确保 `rmi-port` 在 `[defaults]` 中唯一配置，避免多实例冲突。

### 4.3 数据库连接参数（replication-host/port）说明
- **`replication-host`**：数据库 IP。
- **`replication-port`**：数据库端口。
- **`replication-user`**：数据库同步账号。
- **`replication-password`**：数据库同步账号密码。

**预期结果**：这些参数直接用于 KFS 连接数据库，需确保账号具备 `REPLICATION` 或相应读取/写入权限。

## 5. 启动服务与链路验证

### 5.1 启动 KFS 服务
执行以下命令启动 KFS 服务：
```bash
# 进入 KFS 安装目录
cd /opt/kfs/install

# 启动 replicator 服务
./bin/replicator start
```
**预期结果**：服务启动后，无报错信息返回。

### 5.2 验证同步链路连通性
使用 `fsrepctl` 命令检查服务状态：
```bash
# 查看服务状态
./bin/fsrepctl services
```
**预期结果**：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查配置或日志。

### 5.3 日志关键信息解读
查看日志文件 `fsrepsvc.log` 或 `replicator-user.log`：
```bash
tail -f /opt/kfs/install/log/fsrepsvc.log
```
**预期结果**：日志中应出现 `Connected`、`Replication` 等关键词，表明链路建立成功。

## 6. 常见问题与排查

### 6.1 端口冲突或服务无法启动
**Q: 启动时报端口占用错误怎么办？**
A: 检查 `netstat -tlnp | grep <端口>`，确认端口是否被其他进程占用。若有冲突，修改 `flysync.ini` 中的 `kufl-port` 或 `rmi-port`，并重启服务。

### 6.2 数据库连接失败（Replication Host 错误）
**Q: 日志显示 `Connection refused` 或 `Access denied`？**
A: 检查 `replication-host` 和 `replication-port` 是否正确；确认数据库账号密码无误；检查数据库防火墙是否放行 KFS 服务器 IP。

### 6.3 同步链路不通或延迟高
**Q: 服务状态为 `ONLINE` 但无数据同步？**
A: 检查 `property=replicator.filter.replicate.do` 配置是否正确；确认源端数据库 binlog/redo log 已开启；查看 `appliedLastSeqno` 是否增长。

## 7. 最佳实践

### 7.1 配置备份与版本管理
每次修改 `flysync.ini` 前，建议备份原文件：
```bash
cp flysync.ini flysync.ini.bak
```
**💡 建议**：使用版本控制系统（如 Git）管理配置文件，便于回溯和协作。

### 7.2 监控与日志维护建议
- **日志轮转**：定期清理 `fsrepsvc.log` 等日志文件，避免磁盘占满。
- **监控指标**：关注 `appliedLatency`（同步延迟）和 `appliedLastSeqno`（同步序列号），确保数据实时性。
- **💡 建议**：配置日志轮转策略，保留最近 7 天的日志，便于故障排查。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
