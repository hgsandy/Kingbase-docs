# 金仓数据库生态｜电科金仓异构数据同步软件Kingbase FlySync级联拓扑搭建与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/73fa9e25-ee0a-4326-9409-b69a989cebb7.webp)

本文旨在指导运维工程师在 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 中搭建级联同步拓扑。通过组合多个“1对1”同步链路，实现源端数据经中间端数据库转发至目标端数据库的架构。本指南覆盖环境准备、组件部署、链路配置及验证方法，确保数据在跨地域或跨网络隔离环境下的稳定流转。

## 1. 操作目标

### 1.1 适用场景
级联同步适用于源端与目标端之间存在网络隔离、带宽限制或需要数据汇聚/分发的复杂场景。例如，总部数据中心作为源端，需将数据同步至多个分支机构，但分支间网络不稳定，此时可通过中心机房作为中间节点，先同步至中心，再由中心分发至各分支。

### 1.2 拓扑逻辑说明
KFS 原生支持通过多个一对一数据链路组合实现级联同步。
- <strong>链路1</strong>：源端数据库 -> 中间端数据库。
- <strong>链路2</strong>：中间端数据库 -> 目标端数据库。
在此架构中，中间端数据库既作为链路1的目标端，也作为链路2的源端。KFS 企业版进一步支持在级联场景下控制中间节点的数据是否同步，即决定中间节点是仅作为转发通道，还是进行本地持久化存储。

## 2. 环境准备

### 2.1 系统与环境要求
级联拓扑涉及三个独立的 KFS 实例或节点集群，分别部署在源、中间、目标位置。
- <strong>操作系统</strong>：支持主流 Linux 发行版（如 CentOS 7.9+, Ubuntu 20.04+）。
- <strong>Java 环境</strong>：确保所有节点安装兼容版本的 JDK（建议 JDK 1.8 或 JDK 11）。
- <strong>网络连通性</strong>：
    - 源端 KFS 需能访问源数据库及中间端 KFS 的 RMI 端口（默认 11000）。
    - 中间端 KFS 需能访问源端 KFS、中间端数据库及目标端 KFS。
    - 目标端 KFS 需能访问中间端数据库及目标端数据库。
- <strong>端口开放</strong>：确保防火墙放行 RMI 端口、KUFL 端口（默认 3112/3113）及管控平台端口（默认 8089）。

### 2.2 前置检查清单
在开始部署前，请确认以下事项：
1. 所有节点的时区设置一致，避免时间戳差异导致同步异常。
2. 源端、中间端、目标端数据库均已开启必要的日志模式（如 MySQL 的 binlog，Oracle 的 archive log）。
3. 同步用户具备读取日志及执行同步操作的权限。
4. <strong>⚠️ 警告</strong>：中间端数据库需预留足够的磁盘空间，若配置为本地同步，需承载源端全量及增量数据。

## 3. 安装部署

### 3.1 源端、中间端、目标端 KFS 组件部署
级联拓扑要求在每个节点独立安装 KFS 服务。以标准命令行形态为例，在源端、中间端、目标端分别执行以下操作：

1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf KingbaseFlySync.tar.gz -C /opt/
   ```

2. <strong>配置 flysync.ini</strong>：
   在安装用户 `$HOME` 目录下编写 `flysync.ini`。
   - <strong>源端配置</strong>：定义源数据库为 master，指向中间端 KFS 服务。
   - <strong>中间端配置</strong>：定义中间端数据库为 slave（接收源端数据），同时定义另一个任务指向目标端 master（若目标端也是 KFS 管理的库）。
   - <strong>目标端配置</strong>：定义目标端数据库为 slave，指向中间端 KFS 服务。

   > 💡 <strong>建议</strong>：每个节点的 `flysync.ini` 中 `install-directory` 路径应保持一致，便于后续维护。

3. <strong>校验与安装</strong>：
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ./fspm install
   ```

4. <strong>启动服务</strong>：
   复制 `license.dat` 至安装目录，并启动服务：
   ```bash
   ./replicator start
   ```

### 3.2 数据库端准备
- <strong>源端数据库</strong>：确保 CDC 采集权限正常。
- <strong>中间端数据库</strong>：若仅作为转发节点，可关闭不必要的写入业务，避免资源竞争。
- <strong>目标端数据库</strong>：确保目标库表结构与源端一致，或已配置 KFS 的自动建表功能。

## 4. 配置步骤

### 4.1 配置源端到中间端的同步链路
在源端 KFS 的 `flysync.ini` 中配置提取任务（Extractor）和复制任务（Replicator）。

1. <strong>定义源端数据源</strong>：
   ```ini
   [mysql_source]
   role=master
   master=DB_HOST
   members=DB_HOST
   datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
   replication-host=DB_HOST
   replication-port=3306
   replication-user=sync_user
   replication-password=<password>
   ```

2. <strong>定义目标端（中间端）服务</strong>：
   在源端配置中，指定中间端 KFS 的服务地址，确保数据能推送至中间端。

3. <strong>验证链路</strong>：
   执行 `fspm validate` 确保配置语法正确。

### 4.2 配置中间端到目标端的同步链路
在中间端 KFS 上，配置从中间端数据库提取数据并推送至目标端 KFS 的任务。

1. <strong>定义中间端数据源</strong>：
   中间端作为此链路的源端（Master）：
   ```ini
   [kes_middle]
   role=master
   master=DB_HOST
   members=DB_HOST
   datasource-type=kingbase
   replication-host=DB_HOST
   replication-port=54321
   replication-user=sync_user
   replication-password=<password>
   ```

2. <strong>定义目标端服务</strong>：
   指向目标端 KFS 的服务地址。

3. <strong>⚠️ 警告</strong>：确保中间端数据库的 `kingbase.conf` 或对应数据库配置允许 KFS 服务进程的连接，避免因权限问题导致提取失败。

### 4.3 级联场景下的中间节点控制（企业版功能）
KFS 企业版支持在级联场景下控制中间节点的数据是否同步。
- <strong>仅转发模式</strong>：若中间节点仅需转发数据，无需本地持久化，可在配置中限制中间端数据库的写入或仅启用 KFS 的转发服务，不启动本地应用写入。
- <strong>本地同步模式</strong>：若中间节点需保留数据副本，需确保中间端 KFS 的 `replicator` 服务正常运行，并将数据写入中间端数据库。

具体控制策略需结合业务需求，在 `flysync.ini` 的 `property` 字段中调整过滤规则，例如：
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
通过调整 `do` 参数，可精确控制哪些对象在中间节点进行同步。

## 5. 验证测试

### 5.1 链路连通性验证
1. 检查各节点 KFS 服务状态：
   ```bash
   ./fsrepctl services
   ```
   预期结果：所有服务的 `state` 应为 `ONLINE`。

2. 检查日志输出：
   查看 `fsrepsvc.log`，确认无连接拒绝或认证失败的错误。

### 5.2 数据同步一致性验证
1. <strong>源端插入测试数据</strong>：
   在源端数据库插入一条测试记录。

2. <strong>检查中间端</strong>：
   若配置为本地同步，检查中间端数据库是否出现该记录。

3. <strong>检查目标端</strong>：
   在目标端数据库查询，确认记录已同步到达。

4. <strong>监控延迟</strong>：
   使用 `fsrepctl -service <服务名> status` 查看 `appliedLatency`，确保延迟在可接受范围内。

## 6. 常见问题

### Q: KFS 的级联同步是通过单个复杂任务实现的，还是多个简单任务组合？
A: 级联同步是通过组合多个“1对1”同步链路实现的。源端到中间端为一个链路，中间端到目标端为另一个链路。

### Q: 在级联拓扑中，中间节点数据库会存储源端的历史数据吗？
A: 这取决于 KFS 的版本和功能。KFS 企业版支持在级联场景下控制中间节点的数据是否同步。如果配置为不同步，中间节点可能仅作为转发通道或临时存储；如果配置为同步，则中间节点会持久化数据。

### Q: 搭建级联拓扑时，对中间节点的数据库有什么特殊要求？
A: 中间节点通常也需要支持 CDC 的数据库环境。具体兼容性需参考 KFS 与目标数据库（如多种主流数据库及数据源）的兼容性矩阵。

### Q: 级联同步相比直连同步，主要的性能瓶颈在哪里？
A: 主要瓶颈在于网络延迟的累积和中间节点的 I/O 压力。每增加一级级联，延迟可能叠加，且中间节点需同时处理接收和发送负载。

### Q: 如果中间节点的网络断开，源端和目标端的数据会怎样？
A: 源端到中间端的链路会中断，中间端到目标端的链路也会中断。KFS 通常具有断点续传能力，网络恢复后需重新同步增量数据。

## 7. 最佳实践

### 7.1 级联拓扑的扩展性建议
KFS 支持同步拓扑的任意组合与无限拓展。建议合理规划链路层级，避免级联层级过深导致数据同步严重滞后。对于大规模数据同步，建议采用“1对多”或“多对1”拓扑，而非长链级联，以减少单点故障风险。

### 7.2 性能优化注意事项
- <strong>监控延迟</strong>：定期监控 `appliedLatency`，若发现延迟持续增加，检查中间节点的 CPU 和磁盘 I/O。
- <strong>资源隔离</strong>：建议将中间端 KFS 服务与数据库服务部署在不同主机或容器内，避免资源争抢。
- <strong>网络优化</strong>：确保节点间网络带宽充足，特别是在高并发写入场景下。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
