# 金仓数据库生态｜Kingbase FlySync部署实操：数据共享交换平台搭建指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/cdefe3fb-f004-4341-b9c6-1cd8708aae59.webp)

本文档面向已采购 <strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)</strong> 的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。我们将通过标准命令行形态，完成KFS的安装、配置及验证，搭建一个支持异构数据源实时共享与分发的交换平台。

<strong>操作目标</strong>：利用KFS的[物理日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/SQL和数据对象/DDL语句/CREATE/避免表发生重写与数据类型二进制兼容)，实现异构数据库间数据的任意方向按需流转，支撑数据集中共享、实时容灾及数据分析平台建设。
<strong>适用环境</strong>：支持中标麒麟、银河麒麟、其他Linux操作系统；支持X86、龙芯、飞腾、鲲鹏等CPU架构。

## 1. 环境准备

在开始部署前，请确认源端和目标端数据库环境满足兼容性要求。KFS支持丰富的异构数据源，包括Oracle、MySQL、MariaDB、SQL Server及KingbaseES等。

<strong>1.1 系统与环境要求</strong>
*   <strong>操作系统</strong>：中标麒麟、银河麒麟、其他Linux发行版。
*   <strong>硬件架构</strong>：X86、龙芯、飞腾、鲲鹏等。
*   <strong>网络要求</strong>：确保管控节点与源/目标数据库之间网络互通，防火墙放行KFS相关端口（如管控平台、服务中心、比对服务端口）。

<strong>1.2 前置检查清单</strong>
*   [ ] 确认源端数据库已开启归档日志（如Oracle的Archive Log，MySQL的Binlog），这是KFS进行物理日志解析的基础。
*   [ ] 确认目标端数据库已创建，并具备足够的存储空间。
*   [ ] 准备具有源端读取权限和目标端写入权限的数据库账号。
*   [ ] 确认KFS安装包（包含图形化安装程序或手动部署包）已上传至服务器。

💡 <strong>建议</strong>：在隔离环境中搭建测试平台时，确保传输路径畅通。若涉及跨网段同步，需提前配置好网络策略，避免同步链路因网络超时中断。

## 2. 安装部署

KFS提供两种部署模式：<strong>集中部署</strong>（KFS与数据库部署在同一机器）和<strong>分离部署</strong>（KFS与数据库分离部署）。对于高并发的数据共享交换平台，推荐采用<strong>分离部署</strong>，将KFS服务独立运行，避免与业务数据库争抢资源。

<strong>2.1 解压与初始化</strong>
将安装包解压至指定目录，并在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件。

```bash
# 解压安装包（示例）
tar -zxvf KFS_Linux_x86_64.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install
```

<strong>2.2 配置文件编写</strong>
在 `$HOME/flysync.ini` 中配置基本参数。确保 `install-directory` 指向实际安装路径。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

<strong>2.3 执行安装与授权</strong>
使用 `fspm` 工具进行校验和安装，并部署License文件。

```bash
# 校验配置文件
fspm validate

# 执行安装
fspm install

# 复制License文件到安装目录
cp license.dat /opt/kfs/install/
```

⚠️ <strong>警告</strong>：请确保 `license.dat` 文件权限正确，且未过期。错误的License会导致服务无法启动或功能受限。

<strong>2.4 启动服务</strong>
启动同步程序，并验证服务状态。

```bash
# 启动同步服务
replicator start

# 验证服务状态
fsrepctl services
```

<strong>预期结果</strong>：执行 `fsrepctl services` 后，应看到关键服务的 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

## 3. 配置步骤

配置的核心在于定义源端与目标端的关系，以及同步的过滤规则。

<strong>3.1 源端与目标端注册</strong>
在 `flysync.ini` 中分别配置源端（Master）和目标端（Slave）的连接信息。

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
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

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

<strong>3.2 同步链路配置</strong>
KFS支持一对一、一对多、多对一及级联等多种拓扑结构。通过配置 `members` 和 `master` 字段即可实现复杂拓扑。

*   <strong>一对多（数据分发）</strong>：一个源端配置多个目标端Slave。
*   <strong>多对一（数据汇聚）</strong>：多个源端Master配置同一个目标端Slave。

<strong>3.3 数据校验策略</strong>
KFS支持数据一致性比对和修复。在配置中启用校验功能，确保共享数据的准确性。

```ini
# 示例：配置自动恢复参数
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

💡 <strong>建议</strong>：对于核心业务数据，建议开启DDL同步，确保源端表结构变更能实时同步到目标端，保持元数据一致性。

## 4. 验证测试

部署完成后，需通过以下步骤验证链路连通性及数据同步状态。

<strong>4.1 服务状态监控</strong>
使用 `fsrepctl` 命令检查服务状态。

```bash
# 等待服务进入ONLINE状态
fsrepctl wait -state ONLINE -limit 60
```

<strong>4.2 同步链路连通性测试</strong>
在管控平台查看拓扑图，确认源端与目标端连接正常。

<strong>4.3 数据一致性校验验证</strong>
执行一次全量或增量同步任务，观察同步速率和延迟。KFS支持“亚秒”级同步，大数据量下应保持低延迟。

<strong>预期结果</strong>：
*   管控平台监控看板显示同步状态为“正常”。
*   同步速率稳定，延迟在可接受范围内。
*   若开启校验，比对服务应无差异报告或差异已自动修复。

## 5. 常见问题

### Q: KFS在异构数据源之间同步时，如何保证数据的一致性？
A: KFS支持数据一致性比对和修复功能。同步过程中会自动进行校验，若发现差异，用户可通过管控平台查看具体数据差异详情，并触发修复手段进行数据修正，确保最终一致性。

### Q: 如果同步链路中的某个节点发生故障或重启，同步会停止吗？
A: 不会。KFS具有高容错能力，支持断点续传机制。当节点故障重启后，同步进程会自动恢复，从断点处继续同步，无需人工重新初始化链路，保证数据流转的连续性。

### Q: KFS是否支持在同步过程中执行DDL（数据定义语言）操作？
A: 是的。KFS支持丰富的数据类型及相关操作，包括DDL操作。在配置同步链路时，可以开启DDL同步，确保源端表结构变更能实时同步到目标端。

### Q: 在搭建数据共享交换平台时，KFS支持哪些拓扑结构？
A: KFS支持灵活的拓扑结构，包括一对一、一对多（数据分发）、多对一（数据汇聚）以及级联方式。这些方式可以任意组合延伸，适应复杂的数据共享与分发场景。

### Q: 如何监控KFS的实时同步状态和延迟？
A: 通过KFS提供的统一可视化管控平台，用户可以实时查看同步拓扑、各节点同步状态、数据同步速率及进度信息。KFS支持亚秒级同步，监控看板能直观反映实时延迟情况。

## 6. 最佳实践

<strong>6.1 高并发场景下的资源调优</strong>
在数据共享交换平台中，若面临高并发写入，建议将KFS服务与数据库分离部署，并合理分配CPU和内存资源。监控 `appliedLatency` 指标，若延迟升高，可适当调整提取器线程数。

<strong>6.2 数据共享平台的容灾架构建议</strong>
KFS企业版支持多种容灾场景，包括单向主备实时容灾、双中心双活实时容灾及多中心多活实时容灾。建议根据业务重要性选择架构：
*   <strong>一般共享</strong>：采用一对一或一对多同步。
*   <strong>核心容灾</strong>：采用双活或多活架构，利用KFS的断点续传和高容错能力，确保数据不丢失。

💡 <strong>建议</strong>：对于关键业务，建议配置多活容灾架构，利用KFS的异构实时容灾能力，实现数据在异构环境间的无缝切换与备份。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
