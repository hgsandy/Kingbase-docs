# 金仓数据库生态｜Kingbase FlySync 多通道配置：跨网段同步实操指南

本文旨在指导运维工程师在跨网段、防火墙或单向通信光闸等复杂网络环境下，完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的部署与验证。通过本文，读者将掌握 KFS 多通道拓扑结构的配置方法，解决跨隔离装置同步中的链路连通性与数据一致性难题。

## 1. 操作目标与适用环境

<strong>电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）</strong> 原生支持多种复杂的同步拓扑结构，包括 1 对 1、1 对多、多对 1、级联、双向同步，以及<strong>跨网段、跨网络隔离装置（如单向通信光闸、物理隔离网络、防火墙）</strong>的同步场景。

本指南适用于以下环境：
- <strong>异构数据库间同步</strong>：源端与目标端为不同品牌的数据库。
- <strong>跨网段环境</strong>：源端与目标端处于不同子网，需经过路由器或三层交换机。
- <strong>高安全隔离环境</strong>：需经过单向通信光闸或物理隔离网络，对端口策略有严格要求的生产环境。

## 2. 环境准备

在开始配置前，必须确保网络与系统环境满足 KFS 运行要求。

### 2.1 网络连通性检查
KFS 依赖特定的端口进行控制信令交互与数据流传输。在跨网段或经过防火墙/光闸的场景下，<strong>必须确保相关端口在网络安全策略中放行</strong>。

主要关注以下端口：
- <strong>RMI 端口</strong>：用于管理通信。
- <strong>KUF 端口</strong>：用于数据流传输。
- <strong>数据流端口</strong>：源端与目标端数据库的实际通信端口。

### 2.2 前置检查清单
- <strong>操作系统权限</strong>：确保安装用户拥有 `root` 或 `sudo` 权限，以便修改系统配置。
- <strong>数据库用户权限</strong>：
    - 源端：需具备 CDC 捕获权限（读取 redo/undo 日志）。
    - 目标端：需具备 DDL/DML 执行权限。
- <strong>时间同步</strong>：确保跨网段的所有节点均配置 NTP 服务，保持时间一致，避免事务冲突或日志解析错误。

## 3. 安装部署

### 步骤 1：安装 KFS 服务端
解压安装包，并在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件，随后执行安装。

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz
cd flysync

# 在 $HOME 下配置 flysync.ini
# 执行安装命令
./fspm install
```

<strong>预期结果</strong>：服务进程启动，监听端口就绪。

<strong>验证方法</strong>：
执行 `ps -ef | grep flysync`，应看到相关服务进程处于运行状态。

### 步骤 2：初始化 KFS 配置目录
安装完成后，系统会自动生成 `conf` 目录及基础配置文件。如需自定义 HA 集群配置，需手动创建 `config.properties`。

<strong>验证方法</strong>：
检查 `conf` 目录下是否包含 `config.properties` 及日志文件目录。

## 4. 配置步骤（核心：多通道与跨网段适配）

### 步骤 1：定义同步拓扑（Source/Target 配置）
在 `flysync.ini` 中定义 Source 和 Target 的链路参数。对于跨网段场景，需重点配置 `replication-host` 和 `replication-port`，确保其指向正确的远程地址。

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

<strong>跨网段适配</strong>：确认 `rmi-port` 和 `kufl-port` 在防火墙/光闸策略中已放行。

### 步骤 2：配置同步范围与过滤（多通道逻辑隔离）
KFS 支持通过配置文件指定同步范围，实现逻辑上的“多通道”隔离。默认情况下，KFS 解析 DML 时会解析所有表对象，这可能导致跨网段带宽压力过大。

<strong>关键配置</strong>：使用 `property=replicator.filter.replicate.do` 指定同步的库或表。

```ini
[mysql_master]
# 仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>目的</strong>：实现逻辑上的“多通道”隔离，仅同步特定业务数据，减少跨网段带宽压力。

### 步骤 3：配置双向同步（可选，用于双活）
KFS 支持双向同步，通过在两个数据库系统中分别搭建 KFS，使其互相作为对方的目标服务器，实现双活容灾。

<strong>⚠️ 警告</strong>：双向同步需配置冲突检测与解决策略，避免数据环路或冲突。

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

## 5. 验证测试

### 链路连通性验证
检查 KFS 日志，确认 Source 与 Target 心跳正常。

<strong>验证方法</strong>：
查看 `fsrepsvc.log` 或 `replicator-user.log`，应看到 "Connection established" 或类似成功握手信息。

### 数据同步验证
在 Source 插入测试数据，观察 Target 是否实时捕获。

<strong>验证一致性</strong>：
检查 Target 数据是否与 Source 一致，确认事务完整性。KFS 支持基于事务的同步，能够保证端到端的事务级完整性和一致性。

### 跨网段延迟验证
进行大体积数据传输测试，监控同步延迟是否在可接受范围内。

## 6. 常见问题

### Q: KFS 是否支持经过防火墙或单向光闸的跨网段同步？
A: 是的。KFS 原生支持跨网段、跨网络隔离装置（包括单向通信光闸、物理隔离网络、防火墙）的同步拓扑。需确保相关通信端口在安全策略中放行。

### Q: 在跨网段环境中，如何保证数据同步的事务一致性？
A: KFS 支持基于事务的同步机制，能够保证端到端的事务级完整性和一致性。即使在经过隔离装置的网络中，也能确保数据提交的原子性。

### Q: 什么是 KFS 的“多通道”配置？如何限制同步的数据范围？
A: “多通道”通常指通过配置不同的复制器（Replicator）或过滤规则来实现逻辑上的数据隔离。通过修改配置文件中的 `replicator.filter.replicate.do` 参数（如设置为 `flysync.*`），可以精确指定同步的库或表，避免全量数据跨网段传输带来的性能问题。

### Q: 如何利用 KFS 实现跨网段的双活容灾？
A: KFS 支持双向同步。您可以在两端数据库系统中分别搭建 KFS 服务，配置它们互相作为对方的 Source 和 Target。这样当一端发生故障时，另一端可继续提供服务，实现双活容灾。需注意配置冲突解决策略。

### Q: 配置 KFS 跨网段同步时，有哪些关键端口需要关注？
A: 主要关注 RMI 端口（用于管理通信）和 KUF 端口（用于数据流传输）。在跨网段或经过防火墙/光闸的场景下，必须确保这些端口在网络安全策略中是互通的，否则会导致连接失败或数据不同步。

## 7. 最佳实践

💡 <strong>网络优化</strong>：建议在跨网段同步中启用压缩传输（若支持），以减少带宽占用。

💡 <strong>监控告警</strong>：配置对同步延迟、队列堆积的监控。重点关注 `appliedLastSeqno` 的增长与 `appliedLatency`，确保同步状态为 `state: ONLINE`。

💡 <strong>安全加固</strong>：确保 KFS 管理端口不暴露在公网，仅通过内网或加密通道访问。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
