# 金仓数据库生态｜Kingbase FlySync异构数据同步：从零部署与配置实操指南

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份标准化的部署与验证指南。KFS是一款基于物理日志解析技术的异构数据同步工具，具备低延迟、高容错及可视化管控能力。通过本文，您将掌握从环境准备、组件安装、链路配置到最终验证的完整流程，确保在同城/异地容灾、数据库平滑升级等场景下快速构建稳定可靠的数据同步链路。

## 1. 操作目标与环境准备

### 1.1 适用场景与目标
本次操作的目标是完成KFS的基础部署，并建立一条从源数据库到目标数据库的实时同步链路。该方案特别适用于以下场景：
*   <strong>同城/异地容灾</strong>：保障核心业务数据的高可用性。
*   <strong>数据库平滑升级替换</strong>：在不停服或低停服时间内完成异构数据库迁移。
*   <strong>数据集中共享与分发</strong>：构建数据分析平台，实现多源数据汇聚。

### 1.2 系统与环境要求
KFS具备广泛的硬件与操作系统兼容性，支持多种主流关系型数据库、开源数据库、云数据库及消息队列。在开始部署前，请确认您的环境满足以下基础要求：

*   <strong>操作系统</strong>：支持Linux平台，包括中标麒麟、银河麒麟及其他主流Linux发行版。
*   <strong>CPU架构</strong>：支持X86、龙芯、飞腾、鲲鹏等主流CPU架构。
*   <strong>前置检查清单</strong>：
    *   <strong>磁盘空间</strong>：确保安装目录及KUFL中间文件存储路径有足够空间。
    *   <strong>网络端口</strong>：确保防火墙放行关键通信端口。
    *   <strong>JDK环境</strong>：部分组件运行依赖Java环境，请确保已安装适配版本的JDK。

<strong>验证方法</strong>：执行 `uname -a` 查看系统内核，执行 `cat /etc/os-release` 确认操作系统版本。

## 2. 安装部署：组件初始化

### 2.1 部署模式选择
根据生产环境的资源隔离需求，选择以下两种部署模式之一：
*   <strong>集中部署</strong>：KFS组件与数据库部署在同一台机器。适用于测试环境或资源受限的小规模场景。
*   <strong>分离部署</strong>：KFS组件与数据库物理隔离。推荐生产环境使用，以避免同步进程占用业务数据库的CPU和IO资源。

### 2.2 关键组件安装步骤
KFS主要包含四大核心组件：服务中心（manager）、管控平台（console）、比对服务（compare）及同步程序（replicator）。请按照以下顺序进行安装：

1.  <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2.  <strong>初始化配置</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3.  <strong>执行安装</strong>：运行安装脚本完成各组件的初始化。

⚠️ <strong>警告</strong>：安装前请备份现有配置文件，确保以具有sudo权限的用户执行，避免权限不足导致的服务异常。

<strong>验证方法</strong>：安装完成后，执行 `ps -ef | grep kfs` 检查各组件进程是否存活。若进程列表中包含 `manager`、`console`、`replicator` 等相关进程，则表明基础安装成功。

## 3. 配置步骤：构建同步链路

### 3.1 基础网络与端口配置
KFS的组件间通信依赖于特定的端口。请在 `flysync.ini` 的 `[defaults]` 段中配置以下关键参数：

```ini
[defaults]
# 组件间通信端口，默认11000
rmi-port=11000
# 中间文件传输端口，默认3112
kufl-port=3112
# 安装目录
install-directory=/opt/kfs/install
```

<strong>注意</strong>：请确保防火墙已放行 `11000` 和 `3112` 端口。若生产环境端口冲突，可自定义端口，但需保证所有节点配置一致。

### 3.2 源端与目标端连接配置
在 `flysync.ini` 中分别定义源端（Master）和目标端（Slave）的连接信息。以MySQL源端和KingbaseES目标端为例：

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>

[kes_slave]
role=slave
master=DB_HOST
members=DB_HOST
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

<strong>验证方法</strong>：执行 `fspm validate` 命令校验配置文件语法。该命令只校验 `flysync.ini`，不带其他参数。若输出显示校验通过，则配置语法正确。

### 3.3 同步任务核心参数配置
为确保同步效率与准确性，需配置同步范围与性能参数：

*   <strong>同步范围控制</strong>：使用 `property=replicator.filter.replicate.do` 指定需要同步的表或模式，避免全库同步带来的性能开销。
*   <strong>性能优化</strong>：启用多线程并行解析与入库，开启小事务合并入库功能，以提升吞吐量。
*   <strong>资源配额</strong>：配置资源配额，防止同步进程对源数据库造成过大压力。

<strong>验证方法</strong>：启动同步服务后，观察日志文件 `fsrepsvc.log` 和 `replicator-user.log`，确认是否有报错信息。

## 4. 验证测试：链路连通性检查

### 4.1 服务健康检查
启动KFS服务后，首先检查各组件状态：

1.  <strong>启动服务</strong>：执行 `replicator start` 启动同步程序。
2.  <strong>检查状态</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。

<strong>预期结果</strong>：各组件状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志排查原因。

### 4.2 同步链路端到端测试
1.  <strong>源端操作</strong>：在源数据库创建测试表 `test_sync`，并插入一条测试数据。
2.  <strong>目标端验证</strong>：在目标数据库查询 `test_sync` 表。
3.  <strong>延迟观察</strong>：KFS具备实时数据复制能力，<strong>最小数据同步延迟可达50ms</strong>。请观察数据到达目标端的时间，确认是否在秒级或毫秒级范围内。

<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪。随后检查目标端数据是否与源端一致。

### 4.3 高可用与容错测试（可选）
模拟数据库重启或主备切换，观察KFS是否支持<strong>断点续传</strong>。在故障恢复后，KFS应能从断点处继续同步，无需重新全量搬迁，确保数据不丢失。

## 5. 常见问题与快速解决

### Q: 管控平台无法连接服务中心？
<strong>A:</strong> 检查 `rmi-port`（默认11000）的防火墙策略，确保管控平台服务器与服务中心服务器之间的网络连通。同时确认服务中心进程是否正常运行。

### Q: 同步任务启动失败，提示日志解析错误？
<strong>A:</strong> 检查源数据库的归档日志是否已开启且可访问。确认 `kufl-port`（默认3112）未被占用，并检查KUFL中间文件存储路径的读写权限。

### Q: 同步延迟过高？
<strong>A:</strong> 检查网络带宽是否成为瓶颈。调整多线程并行解析参数，检查目标端是否存在锁竞争。若源端CPU占用率超过5%，需优化同步配置或增加资源配额。

### Q: 异构字段类型映射错误？
<strong>A:</strong> 检查源端与目标端的字段类型兼容性。在 `flysync.ini` 中配置类型转换规则，或使用目标端支持的兼容类型。

### Q: 全量搬迁速度慢？
<strong>A:</strong> 启用数据传输压缩功能。检查磁盘IO性能，适当调整并行度。注意，全量搬迁性能受硬件配置影响，<strong>极限同步性能为单个数据源日增归档量≤5TB</strong>，具体速度需结合实际环境评估。

## 6. 最佳实践建议

### 6.1 生产环境部署建议
*   <strong>分离部署优先</strong>：推荐将KFS组件与数据库分离部署，避免同步进程占用业务库资源。KFS同步进程对源系统的CPU占用率通常控制在5%以内，但分离部署能进一步保障业务稳定性。
*   <strong>定期清理中间文件</strong>：KUFL中间文件在同步完成后应被及时清理，避免磁盘写满导致服务异常。

### 6.2 性能调优方向
*   <strong>并行处理</strong>：充分利用多线程并行解析和并行入库能力，提升大数据量下的同步吞吐。
*   <strong>资源隔离</strong>：合理设置资源配额，确保同步任务不会因资源竞争而影响源端业务的正常运行。

<strong>💡 建议</strong>：在配置同步范围时，务必使用 `property=replicator.filter.replicate.do` 精确指定需要同步的对象，避免全库同步带来的额外开销和潜在风险。

通过遵循上述步骤，您可以快速构建起稳定、高效的异构数据同步链路。KFS凭借其物理日志解析技术和高容错机制，为数据一致性提供了坚实保障。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
