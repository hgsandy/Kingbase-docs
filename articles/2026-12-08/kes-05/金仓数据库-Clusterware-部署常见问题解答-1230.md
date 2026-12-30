# 金仓数据库 Clusterware 部署常见问题解答

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3f24625f-f070-47c4-96e7-f43cc692688d.webp)


在企业级数据库架构中，高可用性（High Availability, HA）是保障业务连续性的基石。当你听到“金仓 Clusterware”这个词时，它指的是电科金仓（原人大金仓）提供的一种集群资源管理软件。简单来说，它是 KingbaseES 数据库集群的“大管家”，负责管理集群成员、检测故障并进行调度处理。

对于技术入门者或业务人员而言，理解 Clusterware 的意义在于：当某台服务器突然宕机时，你的业务系统能否自动切换到另一台健康的服务器，而用户几乎感知不到中断？Clusterware 正是通过协调多种资源，配合 KingbaseES 数据库，构建起这种高可用的防线。本文将针对部署过程中常见的痛点与解决方案进行梳理，帮助你避开这些“坑”。

## 部署前：环境准备与依赖检查

在动手安装之前，充分的准备是成功的一半。许多部署失败并非源于软件本身，而是环境配置不当。

<strong>常见问题：缺少 JDK 或 JAVA_HOME 未配置</strong>

金仓的许多管理工具和集群组件依赖于 Java 运行环境。如果工具启动报错，最常见的原因就是系统缺少 JDK 或者环境变量未正确指向 JDK 安装路径。

*   <strong>解决方案</strong>：确认服务器已安装 JDK 8 及以上版本，并正确配置 `JAVA_HOME` 环境变量。在 Linux 系统中，可以通过 `java -version` 命令验证 Java 是否可用，并通过 `echo $JAVA_HOME` 检查变量是否已设置，结合 `java -version` 确认环境配置正确。

<strong>常见问题：网络不通或端口未开放</strong>

集群节点之间需要频繁通信以维持心跳和同步状态。如果防火墙拦截了关键端口，集群将无法建立连接。

*   <strong>解决方案</strong>：检查源端和目标端（即集群的各个节点）之间的网络连通性。确保防火墙设置允许集群通信所需的标准端口（如 Corosync 默认端口等）双向开放。通常，Corosync 和 Pacemaker 等集群组件需要特定的端口范围，需提前规划并放行。

<strong>常见问题：目标模式/数据库不存在</strong>

在配置集群资源时，如果指向的数据库实例或模式尚未创建，服务启动可能会失败。

*   <strong>解决方案</strong>：在 KingbaseES 中预先创建目标数据库，并赋予相应用户授权。确保集群资源指向的数据库实例是真实存在且可访问的。

## 核心组件：Clusterware 的工作原理与部署

理解 Clusterware 由哪些部分组成，有助于你更好地排查故障。它不仅仅是一个软件包，而是一套协同工作的系统。

<strong>Clusterware 包含哪些关键组件？</strong>

金仓 Clusterware 主要依赖以下几个核心组件来实现高可用：

1.  <strong>Corosync</strong>：集群的通信子系统。它负责广播配置信息，并在节点间同步状态数据。Corosync 还会通过 `qdevice` 进程接收仲裁投票，辅助判定分区 quorum，从而避免“脑裂”（即集群分裂成两个独立部分，各自认为自己是主节点）。
2.  <strong>Pacemaker</strong>：资源管理器。它负责管理外部资源，如虚拟 IP (VIP)、文件系统以及数据库实例资源。管理员通过工具配置 Pacemaker 按照规则和约束来管理这些资源。
3.  <strong>crmsh</strong>：命令行管理工具。这是 DBA 最常用的工具，用于配置和管理 Pacemaker 以及它所管理的资源。

<strong>部署步骤简述</strong>

部署 Clusterware 通常涉及以下步骤（以安装包安装为例）：

1.  <strong>安装 KingbaseES RAC 数据库</strong>：选择 KingbaseES RAC 模式进行安装。安装完成后，确认数据库已被成功装载在数据库安装目录下（例如 `/home/kingbase/KingbaseRAC/Server`）。
2.  <strong>安装 Clusterware 组件</strong>：在数据库安装目录下，找到 `install/script` 子目录，使用 `root` 用户执行 `rootDeployClusterware.sh` 脚本。
3.  <strong>验证安装</strong>：确认 Clusterware 的相关组件已被成功装载在 `/opt/KingbaseHA` 目录下。

> <strong>注意</strong>：建议使用官方最新文档推荐的工具进行集群部署。安装包中的 `db.zip` 获取方式可能因版本而异，具体操作请参见《KingbaseES 工具参考手册》中的相关章节。

## 运维与故障恢复：日常管理与应急

部署完成只是开始，后续的运维和应急处理能力同样重要。

<strong>计划内停机运维：如何平滑升级？</strong>

当需要对集群节点进行补丁升级或配置变更时，直接重启可能导致业务中断。Clusterware 支持滚动升级，确保业务连续性。

*   <strong>步骤 1</strong>：在目标节点（假设为节点 1）执行 `crm_standby --node 节点1 -v on`，将其设置为待机状态。
*   <strong>步骤 2</strong>：通过 `crm_mon` 确认所有资源已正确转移到其他节点。
*   <strong>步骤 3</strong>：停止该节点上的 Clusterware 服务（依次停止 pacemaker、corosync-qdevice、corosync）。
*   <strong>步骤 4</strong>：完成变更（如打补丁、升级）。
*   <strong>步骤 5</strong>：重新启动 Clusterware 服务。
*   <strong>步骤 6</strong>：执行 `crm_verify --live-check` 验证配置无错误。
*   <strong>步骤 7</strong>：执行 `crm_standby --node 节点1 -v off` 清除待机状态，使其重新参与集群。

<strong>脱管资源方式：批量维护</strong>

如果需要同时对所有节点进行维护，可以使用维护模式（maintenance-mode）暂时让 Clusterware 脱管所有资源，避免资源在维护期间频繁漂移。

*   <strong>操作</strong>：执行 `crm_attribute --name maintenance-mode --update true` 开启维护模式。
*   <strong>恢复</strong>：维护完成后，执行相同命令将值设为 `false`，重新管控资源。

<strong>应急预案：从计划外停机中恢复</strong>

如果集群因意外故障（如节点崩溃、配置丢失）需要恢复，Clusterware 提供了备份和恢复机制。

1.  <strong>备份</strong>：
    *   <strong>成员管理</strong>：备份 `corosync.conf` 配置文件。
    *   <strong>资源管理</strong>：使用 `crm configure save` 命令备份资源配置到文件中。
2.  <strong>恢复</strong>：
    *   <strong>恢复软件环境</strong>：重新配置系统参数，重新安装 Clusterware 组件。
    *   <strong>恢复配置</strong>：将备份的 `corosync.conf` 复制回配置文件位置；使用 `crm configure load replace` 命令加载资源备份文件。

## 适用场景与最佳实践

Clusterware 并非适用于所有场景，了解其适用条件有助于做出正确的架构决策。

<strong>适用场景</strong>

*   <strong>共享存储高可用方案</strong>：适用于单机性能已满足需求，但需要提高数据库可用性的场景。通过 Clusterware 实现故障自动切换，低成本增加可用性。
*   <strong>高可用多活方案</strong>：
    *   单个应用做了库级解耦，可以通过分库将压力分散到不同数据库实例。
    *   多个应用的集约化部署，每个应用使用单个数据库实例。

<strong>最佳实践</strong>

1.  <strong>共享存储准备</strong>：为了实现多节点数据共享，需要提供多节点共享的存储设备。通常需要两块 SAN 设备，分别作为数据存储和投票存储。
2.  <strong>通信网络保障</strong>：确保 Corosync 各节点间的通信网络稳定，这是集群达成共识的基础。
3.  <strong>版本一致性</strong>：确保集群中所有节点的 KingbaseES 和 Clusterware 版本一致，避免因版本差异导致兼容性问题。
4.  <strong>定期备份配置</strong>：定期备份 `corosync.conf` 和资源配置，以便在紧急情况下快速恢复。

## 结语

金仓 Clusterware 作为 KingbaseES 高可用架构的核心组件，通过协调 Corosync、Pacemaker 等组件，有效解决了集群脑裂、资源调度等分布式系统常见问题。对于企业而言，理解其部署前提、运维流程和应急恢复机制，是构建稳定数据库基础设施的关键。

在部署过程中，务必注意环境依赖、网络配置和版本兼容性。遵循官方文档和最佳实践，可以最大程度减少部署风险，确保数据库集群的高可用性。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
