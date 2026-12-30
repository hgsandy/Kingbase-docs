# 金仓数据库生态｜Kingbase FlySync实时增量同步链路搭建实操指南

本文旨在指导已采购<strong>电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，将传统的离线 ETL 任务转化为基于 KFS 的实时增量同步链路。通过本指南，您可以完成从环境准备、软件安装、核心配置到链路验证的完整实操，特别是针对异构数据源（如 Oracle、MySQL 等）到 KingbaseES 的 CDC 同步配置。

## 操作目标与适用环境

本指南适用于需要进行 <strong>ETL 实时化改造</strong>、<strong>异地容灾</strong>或<strong>数据集中共享</strong>的场景。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过物理日志解析技术，实现异构数据平台间任意方向的实时、增量数据同步。

核心目标包括：
1.  <strong>异构 CDC 同步</strong>：支持 Oracle、MySQL、SQL Server 等多种主流关系型数据库与 KingbaseES 之间的实时增量同步。
2.  <strong>数据一致性保障</strong>：具备断点续传及数据一致性比对修复能力，确保数据不丢失、状态可监控。
3.  <strong>高可用部署</strong>：支持 HA 架构部署，保障同步链路在节点故障时的自动切换与业务连续性。

## 环境准备

在开始安装前，请确认目标环境符合以下要求。KFS 企业版对国产化环境有良好支持。

### 系统要求

KFS 支持多种 CPU 架构和操作系统，确保在异构硬件环境下稳定运行。

-   <strong>CPU 架构</strong>：支持 X86_64、飞腾 (Phytium-FT1500A)、龙芯 (Loongson-3B3000/3B4000/3B5000)、鲲鹏 (Kunpeng 920)、申威等。
-   <strong>操作系统</strong>：支持 CentOS 6.X/7.X/8.X、Redhat 6.X/7.X/9.X、Kylin 4.0/6.0、UOS 22 等。

### 数据库源端准备

KFS 支持丰富[的异构数据](https://www.kingbase.com.cn/product/details_552_584.html)源，包括但不限于以下版本及集群模式：

-   <strong>Oracle</strong>：10g、11g、12c、19c（支持 RAC、DataGuard、Active DataGuard 等集群模式）。
-   <strong>MySQL</strong>：5.5.48、5.7、8.0。
-   <strong>MariaDB</strong>：5.x、10.x。
-   <strong>SQL Server</strong>：2008-2022。
-   <strong>KingbaseES</strong>：V7-V9R1。

<strong>⚠️ 警告</strong>：请确保源端数据库已开启必要的日志模式（如 Oracle 的 Archive Log、MySQL 的 Binlog），并创建具有同步权限的专用用户。具体兼容性建议向厂商确认。

### 前置检查清单

1.  <strong>网络连通性</strong>：确保 KFS 各组件节点之间、以及 KFS 与源/目标数据库之间的网络互通。
2.  <strong>端口占用</strong>：检查默认端口是否被占用。
    -   `kufl-port`：默认 <strong>3112</strong>
    -   `rmi-port`：默认 <strong>11000</strong>
    -   管控平台、服务中心、比对服务端口（具体默认值请查阅对应版本的 `install.properties` 或默认配置文档，若冲突需修改）。
3.  <strong>权限预检</strong>：确保安装用户（通常为 `root` 或指定用户）具有解压、写入配置及启动服务的权限。

## 安装部署

KFS 的安装包通常包含多个核心组件，需分别解压并初始化。

### 安装包结构解析

标准 Linux 安装包 (`KingbaseFlySync-V00XR00XC00XBYYYYMMDD-Linux-XXXX.tar.gz`) 包含以下核心组件的部署包：

-   <strong>管控平台 (Console)</strong>：`console.tar.gz`，提供图形化管理界面。
-   <strong>服务中心 (Manager)</strong>：`manager.tar.gz`，负责任务调度与元数据管理。
-   <strong>比对服务 (Compare)</strong>：`compare.tar.gz`，用于数据一致性校验。
-   <strong>同步程序 (Replicator)</strong>：`replicator.tar.gz`，执行实际的数据抽取与加载。

### 安装步骤

以下以 Linux 环境下的手动部署为例。

1.  <strong>解压安装包</strong>

    ```bash
    # 在目标目录解压主安装包
    tar -zxvf KingbaseFlySync-V00XR00XC00XBYYYYMMDD-Linux-XXXX.tar.gz

    # 分别解压各组件
    tar -zxvf manager.tar.gz -C /opt/kfs/
    tar -zxvf console.tar.gz -C /opt/kfs/
    tar -zxvf compare.tar.gz -C /opt/kfs/
    tar -zxvf replicator.tar.gz -C /opt/kfs/
    ```

2.  <strong>初始化配置</strong>

    在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置文件，所有服务参数均在此定义。

    ```bash
    # 创建配置文件
    touch $HOME/flysync.ini
    ```

3.  <strong>安装与验证</strong>

    使用 `fspm` 工具进行校验和安装。

    ```bash
    # 校验配置文件语法
    fspm validate

    # 执行安装，更新环境变量
    fspm install

    # 复制 license.dat 到安装目录
    cp license.dat /opt/kfs/install/

    # 启动同步程序
    replicator start
    ```

<strong>预期结果</strong>：执行 `replicator start` 后，进程应正常启动，无报错信息。

## 配置步骤

配置的核心在于 `flysync.ini` 文件。请根据实际网络环境修改以下关键参数。

### 核心端口配置

在 `[defaults]` 段中配置基础通信端口。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

<strong>注意</strong>：`kufl-port` 默认值为 <strong>3112</strong>，若需修改，请在各服务段（如 `[mysql_master]`）中单独指定 `kufl-port`。

### 同步范围定义

通过 `property=replicator.filter.replicate.do` 参数指定同步范围。

例如，配置 `flysync.*` 表示同步 `flysync` 库下的所有表的 DML 操作。

```ini
[mysql_master]
role=master
# ... 其他配置 ...
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>💡 建议</strong>：生产环境中，建议根据业务需求精细化配置同步范围，避免同步无关表导致资源浪费。

### HA 高可用配置

KFS 支持 HA 部署，需配置源端和目的端的集群信息。HA 配置涉及 `flysync.ini` 中的 `repl_ha_*` 参数以及 HA 包 `conf` 目录下的 `config.properties`。

<strong>⚠️ 警告</strong>：HA 至少需要 2 台机器加 1 个虚拟节点。虚拟节点只参与仲裁，不承载同步。

1.  <strong>配置 `flysync.ini` (HA 相关参数)</strong>

    ```ini
    [defaults]
    # 目标端集群配置
    repl_ha_cluster_mode=true
    repl_ha_local_cluster_group_id=kfsha_target
    repl_ha_local_cluster_server_lists=DB_HOST:8081::100
    repl_ha_local_cluster_node_id=DB_HOST:8081::100

    # 源端集群配置
    repl_ha_master_cluster_group_id=kfsha_source
    repl_ha_master_cluster_server_lists=DB_HOST:8081::100
    ```

2.  <strong>配置 `config.properties` (HA 包 conf 目录)</strong>

    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```

    <strong>注意</strong>：`nodeId` 和 `nodeLists` 中的端口示例为 <strong>8081</strong>，请根据实际环境调整。确保 `flysync.ini` 与 `config.properties` 中的集群成员集合完全一致。

## 验证测试

安装配置完成后，需进行链路验证。

### 服务状态验证

使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看所有服务状态
fsrepctl services

# 或检查特定服务
fsrepctl -service replicator status
```

<strong>预期结果</strong>：关键服务的 `state` 应显示为 <strong>ONLINE</strong>。若显示 `ERROR` 或 `OFFLINE`，请检查日志。

### 同步链路验证

1.  <strong>启动同步任务</strong>：在管控平台或通过命令行启动同步任务。
2.  <strong>观察日志</strong>：查看 `fsrepsvc.log`、`replicator-user.log` 等日志文件，确认无报错。
3.  <strong>监控延迟</strong>：观察 `appliedLastSeqno` 的增长情况与 `appliedLatency`。

<strong>💡 建议</strong>：在生产环境中，建议配置监控告警，当 `appliedLatency` 超过阈值时及时通知运维人员。

### 一致性比对

利用比对服务确认源端与目标端数据一致。

1.  在管控平台创建比对任务。
2.  执行比对，KFS 将自动进行数据一致性比对修复。

## 常见问题

### Q: KFS 的管控平台和服务中心默认端口是多少？如果与现有服务冲突怎么办？

A: 同步程序相关端口 `kufl-port` 默认为 <strong>3112</strong>，`rmi-port` 默认为 <strong>11000</strong>。HA 配置示例中使用了 <strong>8081</strong> 端口。具体管控平台（Console）和服务中心（Manager）的默认 HTTP/HTTPS 端口未在通用证据中明确列出，建议部署时查阅具体版本的 `install.properties` 或默认配置文档。若冲突，需在配置文件中修改对应端口。

### Q: 如何配置 KFS 只同步特定数据库下的特定表？

A: 使用参数 `property=replicator.filter.replicate.do`。例如，配置 `flysync.*` 表示同步 `flysync` 库下的所有表 DML。如需更细粒度，需查阅具体版本的过滤语法文档。

### Q: KFS 是否支持国产化操作系统和 CPU 架构？

A: 是的。支持 CPU 包括 X86_64、飞腾 (Phytium)、龙芯 (Loongson)、鲲鹏 (Kunpeng)、申威 (Sunway) 等；支持操作系统包括 CentOS 6.X/7.X/8.X、Redhat 6.X/7.X/9.X、Kylin 4.0/6.0、UOS 22 等（适用版本：企业版）。

### Q: 安装 KFS 需要哪些核心组件？

A: 核心组件包括：管控平台 (Console, `console.tar.gz`)、服务中心 (Manager, `manager.tar.gz`)、比对服务 (Compare, `compare.tar.gz`) 和同步程序 (Replicator, `replicator.tar.gz`)。

### Q: 在异构数据源同步中，KFS 如何保证数据不丢失？

A: KFS 采用物理日志解析技术，支持断点续传及数据一致性比对修复，确保数据不丢失、状态可监控、流转数据量可统计。

## 最佳实践

### 生产环境 HA 部署建议

在生产环境中，强烈建议采用 HA 架构部署。确保集群中至少半数节点在线，否则不会进行主节点切换，从而避免脑裂和数据不一致风险。

### 同步范围精细化控制策略

避免同步全库全表。通过 `property=replicator.filter.replicate.do` 精确指定需要同步的库和表，减少网络带宽占用和数据库 I/O 压力。

### 监控与告警配置建议

配置对 `state: ONLINE` 状态、`appliedLatency` 延迟以及日志错误信息的监控。一旦检测到同步中断或延迟过高，立即触发告警，以便快速介入处理。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
