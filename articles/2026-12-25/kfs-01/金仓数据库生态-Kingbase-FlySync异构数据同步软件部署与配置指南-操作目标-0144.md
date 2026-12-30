# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置指南：操作目标

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ebc0d6ab-6ebd-41f8-bcf3-a165bb249c87.webp)

本指南面向已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA与运维工程师。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，旨在解决异构数据平台间的实时、增量数据同步问题。通过本文，你将掌握KFS在数据共享交换、异地容灾等场景下的标准部署流程、关键配置及验证方法。

## 1. 操作目标

在数据共享交换平台场景中，核心目标是建立稳定、实时的异构数据同步链路。KFS支持多种同步拓扑结构，包括一对一、一对多、多对一及级联等方式，可灵活组合以适应复杂的数据分发需求。

<strong>适用场景</strong>：
- <strong>数据集中共享与分发</strong>：将分散在各业务库的数据实时汇聚至数据仓库或共享平台。
- <strong>异地容灾</strong>：利用KFS的断点续传和高可靠机制，实现跨地域的数据实时同步。
- <strong>数据库平滑迁移/升级</strong>：在源库不停服的情况下，逐步将数据迁移至目标库。

<strong>目标受众</strong>：
本指南假设读者已具备基础的Linux运维能力，并已获得KFS软件安装包及License文件。

## 2. 环境准备

在开始部署前，需确保目标服务器满足KFS的运行环境要求。KFS具有良好的硬件兼容性和操作系统适应性。

### 2.1 系统与环境要求

KFS支持多种主流操作系统和硬件架构，具体支持情况如下：
- <strong>操作系统</strong>：支持中标麒麟、银河麒麟及其他主流Linux操作系统。
- <strong>硬件架构</strong>：支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。

### 2.2 前置检查清单

在部署前，请确认以下事项：
1. <strong>端口预留</strong>：确保服务器防火墙已开放KFS所需端口。管控平台默认HTTP端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。若需自定义端口，请提前规划。
2. <strong>磁盘空间</strong>：KFS需要足够的磁盘空间存储日志文件（如 `fsrepsvc.log`、`failure_record_file.log` 等）及同步过程中的临时数据。
3. <strong>网络连通性</strong>：确保源数据库、目标数据库与KFS部署节点之间的网络互通，特别是数据库端口（如MySQL的3306、Kingbase的54321等）及KFS内部通信端口（如RMI端口11000、KUFL端口3112等）。

## 3. 安装部署

KFS的安装分为图形化安装和手动部署两种方式。核心组件包括：服务中心（manager）、管控平台（console）、比对服务（compare）和同步程序（replicator）。

### 3.1 组件介绍

- <strong>Manager（服务中心）</strong>：负责任务的调度与管理。
- <strong>Console（管控平台）</strong>：提供可视化的监控与管理界面，可查看拓扑、同步状态、速率进度等信息。
- <strong>Compare（比对服务）</strong>：负责数据一致性校验，提供数据差异查看与修复手段。
- <strong>Replicator（同步程序）</strong>：负责实际的数据抽取与加载，基于物理日志解析技术实现增量同步。

### 3.2 安装步骤

以下以手动部署为例，展示标准安装链路。

<strong>步骤 1：解压安装包</strong>
将KFS安装包解压至目标目录。

<strong>步骤 2：编写配置文件</strong>
在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了各组件的运行参数及同步拓扑信息。

```ini
# 示例：flysync.ini 基础配置
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他HA配置...
```

<strong>步骤 3：校验配置</strong>
执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。注意：该命令整行执行，不带安装包或目录参数。

```bash
fspm validate
```

<strong>步骤 4：执行安装</strong>
执行 `fspm install` 命令完成组件安装。

```bash
fspm install
```

<strong>步骤 5：部署License</strong>
将获取的 `license.dat` 文件复制到安装目录（`install-directory`）下。

<strong>步骤 6：启动服务</strong>
启动同步程序。

```bash
replicator start
```

### 3.3 预期结果与验证

<strong>预期结果</strong>：
所有组件服务启动成功，管控平台可访问。

<strong>验证方法</strong>：
使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。若看到 `state: ONLINE`，则表明服务运行正常。

⚠️ <strong>警告</strong>：
切勿臆造 `start.sh` 或 `<安装包解压目录>/tools` 等不存在的启动脚本；也不要导出 `KFS_HOME`、`RMI_PORT` 等KFS不支持的环境变量。KFS的配置完全由 `flysync.ini` 管理，`fspm install` 会自动更新 `profile-script`。

## 4. 配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中，特别是同步范围的界定。

### 4.1 关键配置文件解析

`flysync.ini` 是KFS的核心配置文件，包含 `[defaults]`、源端配置段（如 `[mysql_master]`）和目标端配置段（如 `[kes_slave]`）。

### 4.2 同步范围配置示例

通过 `property=replicator.filter.replicate.do` 参数指定同步范围。例如，设置为 `flysync.*` 表示同步该库下所有表的DML操作。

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
# 指定同步范围：同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 4.3 版本适配性说明

KFS的版本序列与数据库产品相互独立。在配置时，请根据实际使用的源库和目标库版本，确认KFS的兼容性。具体兼容性建议向厂商确认。

## 5. 验证测试

部署完成后，需通过可视化平台和命令行工具验证同步链路的连通性及数据一致性。

### 5.1 可视化平台登录与拓扑查看

访问管控平台（默认端口8089），登录后可查看当前的同步拓扑结构。确认源端和目标端节点状态均为绿色或在线状态。

### 5.2 同步链路连通性验证

在管控平台中，检查同步任务的运行状态。KFS支持以事务为单位保证交易完整性和一致性。

<strong>验证方法</strong>：
观察同步状态是否为 `state: ONLINE`，并检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否保持在较低水平（如亚秒级）。

### 5.3 数据一致性与校验验证

KFS提供自动数据校验功能。在管控平台中，可查看具体的数据差异，并提供修复手段。

<strong>验证方法</strong>：
执行数据比对任务，若发现差异，可使用KFS提供的修复功能进行数据修正，确保源端和目标端数据一致。

## 6. 常见问题

### Q：KFS 支持哪些操作系统和硬件架构？
A：支持中标麒麟、银河麒麟及其他Linux操作系统；支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。

### Q：KFS 的核心组件有哪些，各自作用是什么？
A：包含服务中心（manager，负责任务调度与管理）、管控平台（console，提供可视化监控与管理）、比对服务（compare，负责数据一致性校验）、同步程序（replicator，负责实际的数据抽取与加载）。

### Q：如何配置只同步特定数据库或表的数据？
A：通过修改 `replicator.filter.replicate.do` 参数指定同步范围，例如设置为 `flysync.*` 表示同步该库下所有表的DML操作。

### Q：同步过程中如果节点故障，数据会丢失吗？
A：不会。KFS 以事务为单位保证交易完整性和一致性，节点故障重启后可自动恢复同步，并支持断点续传。

### Q：如何确认源端和目标端数据是否一致？
A：可通过管控平台查看同步状态，KFS 提供自动数据校验功能，可查看具体数据差异并提供修复手段。

## 7. 最佳实践

### 7.1 高可用拓扑建议

KFS支持高可用拓扑结构。在部署时，建议配置至少2台机器加1个虚拟节点的高可用集群。虚拟节点只参与仲裁，不承载同步任务，以确保在节点故障时能快速切换。

<strong>💡 建议</strong>：
在配置HA集群时，务必确保 `repl_ha_local_cluster_server_lists`（目标端集群）和 `repl_ha_master_cluster_server_lists`（源端集群）的成员集合完全一致，且未达半数节点在线时不会发生选主切换，避免脑裂数据不一致。

### 7.2 性能优化注意事项

- <strong>日志管理</strong>：定期清理或归档 `fsrepsvc.log`、`failure_record_file.log` 等日志文件，避免磁盘占满影响同步性能。
- <strong>网络带宽</strong>：确保源库和目标库之间的网络带宽充足，特别是对于大数据量的实时同步场景。
- <strong>事务控制</strong>：合理控制源端事务的大小，避免大事务导致同步延迟增加。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
