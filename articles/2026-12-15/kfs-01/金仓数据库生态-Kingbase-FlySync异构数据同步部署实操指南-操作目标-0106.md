# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南｜操作目标

本文档旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，完成从环境准备、核心组件安装到链路验证的全流程操作。KFS是一款基于物理日志解析技术的[异构数据同步工具](https://www.kingbase.com.cn/product/details_552_584.html)，<strong>支持丰富的异构数据源、多种同步拓扑结构及断点续传能力</strong>，适用于同城/异地容灾、数据库平滑升级替换、数据集中共享分发等场景。

本文档基于通用部署框架编写，重点阐述关键配置逻辑与验证方法。由于不同版本在默认端口、具体安装命令参数上可能存在差异，<strong>建议在操作前务必核对官方具体版本的《安装部署手册》以获取精确命令参数</strong>。

## 操作目标

通过本指南，读者将掌握KFS的核心组件安装流程，理解集中部署与分离部署的区别，并能独立验证服务状态及同步链路的连通性。操作目标包括：
1. 确认服务器环境满足KFS运行要求。
2. 完成服务中心、管控平台、比对服务及同步程序的部署。
3. 配置基础同步参数并验证数据一致性。

## 环境准备

### 系统与环境要求

KFS具有良好的跨平台兼容性，支持多种主流操作系统及CPU硬件体系结构。
- <strong>操作系统</strong>：支持中标麒麟、银河麒麟、其他Linux发行版。
- <strong>CPU架构</strong>：支持X86、龙芯、飞腾、鲲鹏等硬件体系结构。

<strong>建议</strong>：确保目标服务器已安装JDK环境，具体版本要求请参考官方文档。

### 前置检查清单

在开始安装前，请完成以下检查：
1. <strong>网络连通性</strong>：源端数据库、目标端数据库及KFS服务器之间网络互通。
2. <strong>端口白名单</strong>：确保防火墙放行KFS所需端口。根据纠错依据，<strong>管控平台默认HTTP端口为8089，服务中心默认端口为8090，比对服务默认端口为8091</strong>。HA示例端口为8081，请根据实际规划调整。
3. <strong>磁盘空间</strong>：预留足够空间用于安装文件、日志文件（如`fsrepsvc.log`、`failure_record_file.log`）及中间文件存储。

## 安装部署

### 部署模式选择

KFS支持两种部署模式，请根据实际架构选择：
- <strong>集中部署</strong>：KFS组件与数据库部署在同一台机器上，适用于测试环境或资源受限场景。
- <strong>分离部署</strong>：KFS组件独立部署，与数据库分离，适用于生产环境，避免同步任务占用数据库服务器资源。

### 核心组件安装流程

KFS主要组件包括：服务中心（manager）、管控平台（console）、比对服务（compare）、同步程序（replicator）。

1. <strong>解压安装包</strong>
   将安装包解压至指定目录。
   ```bash
   tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
   ```
   <strong>预期结果</strong>：`/opt/kfs/`目录下生成安装文件及脚本。

2. <strong>编写配置文件</strong>
   在安装用户 `$HOME` 目录下编写 `flysync.ini`。该文件是KFS的核心配置，包含各服务段的参数。
   <strong>预期结果</strong>：`~/.bash_profile` 或指定路径下生成 `flysync.ini` 文件。

3. <strong>校验配置</strong>
   使用 `fspm validate` 命令校验配置文件语法及连通性。
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：无报错输出，提示校验通过。

4. <strong>执行安装</strong>
   执行安装命令，将组件部署至指定目录。
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装脚本执行完毕，生成相应的服务启动脚本。

5. <strong>复制License</strong>
   将获取的 `license.dat` 文件复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```
   <strong>预期结果</strong>：License文件存在于安装目录，服务启动时即可读取。

6. <strong>启动同步程序</strong>
   启动replicator服务。
   ```bash
   replicator start
   ```

### 关键服务启动与验证

启动所有服务后，需验证服务状态。
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log`。

## 配置步骤

### 基础参数配置

在 `flysync.ini` 中，需配置 `[defaults]` 段及具体源/目标端段。
- <strong>HA集群配置</strong>：若启用高可用，需配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。
- <strong>恢复参数</strong>：默认恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。若需调整，请确保符合业务容忍度。

<strong>⚠️警告</strong>：HA配置中，`repl_ha_local_cluster_server_lists`（目标端集群）与 `repl_ha_master_cluster_server_lists`（源端集群）不得混列。目标端列表仅包含目标集群成员，源端列表仅包含源集群成员。

### 同步链路配置逻辑

1. <strong>定义源端与目标端</strong>
   在 `flysync.ini` 中分别定义 `[mysql_master]`（源端）和 `[kes_slave]`（目标端）等段。
   - 源端需配置 `replication-host`、`replication-port`、`replication-user` 及密码。
   - 目标端需配置对应的连接信息。

2. <strong>配置同步范围</strong>
   使用 `property=replicator.filter.replicate.do` 控制同步的表或模式。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

3. <strong>配置转换过滤</strong>
   支持模式名/表名/列名映射、过滤表/列、DDL过滤等。根据业务需求配置相应的转换规则。

## 验证测试

### 组件健康检查

执行 `fsrepctl services` 确认所有组件状态为 `ONLINE`。
同时检查日志文件 `replicator-user.log`，确认无严重错误日志。

### 同步功能验证

1. <strong>启动同步任务</strong>
   通过管控平台或命令行启动同步任务。

2. <strong>监控同步状态</strong>
   观察同步状态字段，应为 `state: ONLINE`。
   监控 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency`（延迟）是否在可接受范围内。

3. <strong>数据一致性比对</strong>
   利用KFS提供的比对服务，对源端和目标端数据进行一致性校验。
   <strong>预期结果</strong>：比对服务返回一致，或差异数据可被自动修复。

<strong>💡 建议</strong>：在生产环境正式切换前，务必进行全量数据比对，确保数据零差异。

## 常见问题

### Q：KFS支持哪些操作系统和CPU架构？
A：支持中标麒麟、银河麒麟、其他Linux等操作系统；支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。

### Q：KFS有哪些核心组件，分别承担什么职责？
A：核心组件包括服务中心（manager，负责资源调度）、管控平台（console，提供可视化界面）、比对服务（compare，负责数据一致性校验）、同步程序（replicator，负责数据抽取与加载）。

### Q：KFS支持哪些同步拓扑结构？
A：支持一对一、一对多、多对一、级联等多种同步拓扑结构，满足不同业务场景需求。

### Q：如何确认KFS同步过程中的数据一致性？
A：KFS提供数据一致性比对和修复功能。可通过比对服务对源端和目标端数据进行校验，发现差异时可自动或手动修复，确保数据一致。

### Q：KFS在源系统CPU占用率方面表现如何？
A：KFS优化了同步进程的资源占用，<strong>同步进程对源系统的CPU占用率通常控制在5%以内</strong>，对源业务系统影响极小。

## 最佳实践

1. <strong>性能调优</strong>：企业版支持最小数据同步延迟50ms，支持单个数据源日增归档量≤5TB。建议根据实际数据量规划资源，避免单点过载。
2. <strong>高可用部署</strong>：HA集群至少需要2台机器加1个可ping通的虚拟节点。虚拟节点仅参与仲裁，不承载同步。<strong>未达到半数节点在线时，HA不会进行选主切换</strong>，请确保集群节点数量满足要求。
3. <strong>大事务处理</strong>：对于大事务或长事务，KFS支持分片同步和虚拟主键机制，建议在配置中启用相关特性以保障同步稳定性。
4. <strong>监控告警</strong>：充分利用管控平台的可视化能力，对 `appliedLatency` 和 `state` 设置告警阈值，及时发现同步延迟或中断问题。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
