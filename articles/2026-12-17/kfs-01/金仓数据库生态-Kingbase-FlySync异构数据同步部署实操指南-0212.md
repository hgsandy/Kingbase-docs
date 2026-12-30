# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）是一款面向异构数据平台的实时数据同步工具。本文档旨在为DBA和运维工程师提供一套从环境准备到链路验证的实操指南。通过本指南，您将掌握KFS的安装部署、核心配置及故障排查方法，确保在同城/异地容灾、数据集中共享及平滑迁移场景中，建立一条稳定、低延迟的同步链路。

## 操作目标

本指南适用于需要部署KFS以实现异构数据库间数据同步的场景。预期成果包括：
1. 完成KFS服务端、管控平台的安装与基础配置。
2. 建立一条从源数据库（如多种主流关系型数据库）到目标数据库（如金仓数据库）的同步链路。
3. 验证同步链路的连通性，确保数据能按配置范围（如`flysync.*`）进行实时增量同步或全量搬迁。

## 环境准备

在部署前，请确保源端和目标端满足以下硬性要求，这是保障同步稳定性的基础。

### 系统与依赖要求

KFS运行依赖于标准的Linux操作系统和Java运行环境。
- <strong>操作系统</strong>：主流Linux发行版（如CentOS、RHEL、Ubuntu等）。
- <strong>Java版本</strong>：需安装兼容的JDK版本（通常推荐JDK 8或更高，具体需参考对应版本的官方支持列表）。
- <strong>磁盘空间</strong>：预留足够的空间用于安装程序、日志文件及临时数据缓冲。

### 源端与目标端前置检查

KFS基于物理日志解析技术工作，因此源数据库必须开启相应的日志模式。
- <strong>源数据库</strong>：需开启归档日志（Archive Log）或Binlog，确保KFS能捕获变更数据。
- <strong>目标数据库</strong>：需创建用于同步的专用用户，并授予相应的写入权限。
- <strong>网络连通性</strong>：确保KFS服务端与源、目标数据库之间的网络互通，防火墙已放行相关端口。

### 端口规划与防火墙配置

KFS涉及多个内部通信端口，请在防火墙中提前开放。根据标准配置，以下端口为常见默认值：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间远程调用。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志解析与传输。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于Web管理界面访问。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：若上述端口已被占用，请在安装前修改配置文件中的端口设置，否则服务将无法启动。

## 安装部署

KFS的安装过程相对标准化，主要涉及解压、配置初始化及服务启动。

### 服务端安装步骤

1. <strong>解压安装包</strong>：将KFS安装包解压至指定目录，例如 `/opt/kfs/install`。
2. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。这是KFS的核心配置文件，需定义安装目录、RMI端口、KUFL端口以及HA集群信息。
   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   rmi-port=11000
   repl_ha_cluster_mode=true
   # 其他HA及同步源配置...
   ```
3. <strong>校验配置</strong>：使用 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
   ```bash
   fspm validate
   ```
4. <strong>执行安装</strong>：运行 `fspm install` 命令，将配置写入系统环境。
5. <strong>复制License</strong>：将 `license.dat` 文件复制到安装目录。
6. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

<strong>预期结果</strong>：服务进程正常启动，端口监听正常，日志中无报错。

### 管控平台部署与访问

管控平台通常随服务端一同部署。安装完成后，通过浏览器访问管控平台地址（默认端口8089）。
- <strong>访问地址</strong>：`http://<Server-IP>:8089`
- <strong>登录</strong>：使用默认管理员账号登录。

<strong>预期结果</strong>：浏览器能正常加载管控平台登录界面，且能显示已安装的服务节点状态。

## 配置步骤

配置阶段是KFS部署的核心，主要涉及同步范围指定、资源配额及性能调优。

### 关键配置文件说明

KFS的配置主要集中在 `flysync.ini` 中。不同服务段（如 `[mysql_master]`、`[kes_slave]`）定义了源端和目标端的连接信息。
- <strong>源端配置</strong>：指定 `datasource-type`（如mysql、kingbase等），连接IP、端口、用户名及密码。
- <strong>目标端配置</strong>：指定同步角色为 `slave`，并配置对应的连接参数。

### 同步范围指定

为避免同步整个数据库造成性能浪费，建议通过配置指定同步范围。例如，仅同步特定模式下的表：
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
上述配置表示仅同步 `flysync` 模式下的对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 资源配额与性能调优

KFS支持多线程并行解析与入库、小事务合并入库及数据传输压缩，以优化性能。
- <strong>CPU占用控制</strong>：KFS设计目标是将源系统CPU占用率控制在 <strong>5%</strong> 以内。
- <strong>延迟优化</strong>：企业版支持最小数据同步延迟 <strong>50ms</strong>。
- <strong>性能指标参考</strong>：在标准硬件环境下，单个数据源日增归档量处理能力可达 <strong>5TB</strong> 级别。

💡 <strong>建议</strong>：在生产环境中，建议根据源库的负载情况，合理配置 `replicator` 的线程数和数据压缩策略，以平衡同步性能与源库资源占用。

## 验证测试

部署完成后，必须进行严格的验证，确保链路连通且数据一致。

### 服务健康检查

1. <strong>检查服务状态</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。
   ```bash
   fsrepctl services
   ```
2. <strong>预期输出</strong>：服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 或 `failure_record_file.log`。

### 同步链路连通性验证

1. <strong>启动同步任务</strong>：在管控平台或通过命令行启动同步任务。
2. <strong>观察延迟</strong>：监控 `appliedLatency` 指标，确保其保持在较低水平。
3. <strong>数据一致性比对</strong>：利用KFS提供的数据一致性比对功能，对源端和目标端的关键表进行抽样或全量比对。

<strong>预期结果</strong>：服务状态为 `ONLINE`，`appliedLastSeqno` 持续增长，延迟指标正常，比对结果无差异。

### 全量搬迁验证

若进行初始全量搬迁，KFS支持“忽略错误继续搬迁”及“出错数据二次搬迁”。
- <strong>验证方法</strong>：搬迁完成后，检查目标端数据总量是否与源端一致。
- <strong>断点续传</strong>：若搬迁中断，重启服务后应能从断点处继续，无需从头开始。

## 常见问题

### Q: KFS 部署时，RMI 和 KUFL 端口的默认值是多少？如何修改？
A: 默认 RMI 端口为 <strong>11000</strong>，KUFL 端口为 <strong>3112</strong>。这些端口在 `flysync.ini` 的 `[defaults]` 段中定义。若端口冲突，需修改对应端口号并重启服务。

### Q: 如何确保 KFS 对源数据库的性能影响最小？
A: KFS 设计目标是将源系统 CPU 占用率控制在 <strong>5%</strong> 以内。建议开启多线程并行解析和事务合并入库功能，并合理配置资源配额。

### Q: 全量搬迁过程中如果发生错误，能否继续执行？
A: 可以。KFS 支持“忽略错误继续搬迁”以及“出错数据二次搬迁”，并支持断点续传，无需从头开始。

### Q: KFS 支持哪些异构数据源之间的同步？
A: 支持丰富的异构数据源，包括但不限于多种主流关系型数据库、开源数据库及云数据库等。具体支持矩阵请参考对应版本的官方支持列表。

### Q: 如何验证同步链路是否正常工作？
A: 可通过管控平台查看链路状态，使用“数据一致性比对”功能验证源端与目标端数据是否一致，并观察同步延迟指标（企业版目标延迟≤50ms）。

## 最佳实践

### 生产环境资源配额建议

在生产环境中，建议为KFS分配独立的资源配额，避免与其他业务争抢CPU和IO资源。合理设置 `replicator` 的线程数，通常建议根据源库的CPU核心数进行配置，以达到最佳并行解析效率。

### 监控与告警配置要点

利用KFS提供的统一可视化管控平台，配置关键指标的告警规则：
- <strong>延迟告警</strong>：当 `appliedLatency` 超过阈值（如1秒）时触发告警。
- <strong>状态告警</strong>：当服务状态变为 `OFFLINE` 或 `ERROR` 时立即通知。
- <strong>日志监控</strong>：定期轮询 `replicator-user.log`，排查潜在的数据转换错误。

### 定期一致性比对与修复策略

尽管KFS支持实时同步，但网络抖动或极端故障仍可能导致数据不一致。建议：
1. <strong>定期比对</strong>：每周或每月对核心业务表执行一次全量一致性比对。
2. <strong>自动修复</strong>：利用KFS的比对修复功能，自动识别并修复不一致数据，确保数据最终一致性。

💡 <strong>建议</strong>：对于关键业务数据，建议采用“双写+比对”或“同步+定期校验”的策略，以构建更可靠的数据一致性保障体系。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
