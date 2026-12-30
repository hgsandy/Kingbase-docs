# 金仓数据库｜电科金仓共享存储集群：Clusterware 部署与备份恢复

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8b01947a-3a23-4344-b18a-be8609490884.webp)


当你的核心业务数据库突然无法访问，而监控大屏上的集群节点状态一片红色的时候，你是否会感到一阵心悸？对于运维人员来说，共享存储集群（RAC）虽然能解决单点故障，但 Clusterware 本身的配置丢失、存储连接异常或节点意外宕机，往往意味着更深层的故障。很多团队在搭建集群时，往往只关注了业务层面的高可用（如主备切换），却忽略了集群基础软件本身的“自愈”能力。

一旦 Clusterware 的配置信息（如 Corosync 通信配置、Pacemaker 资源定义）丢失，即便磁盘阵列完好无损，集群也无法启动，数据库实例更是无从谈起。这时候，你需要的不是重启服务器，而是一套经过验证的、从 Clusterware 层面恢复集群管理服务的标准化流程。今天，我们就来拆解金仓 Clusterware 的部署细节与备份恢复机制，帮助运维人员在面临计划外停机时，通过标准化流程快速恢复服务。

## 核心挑战：集群管理软件的“脆弱性”

在构建高可用架构时，DBA 和系统管理员通常会将注意力集中在数据库实例本身。然而，KingbaseES RAC 集群是一个分层架构，最底层是共享存储（SAN），中间层是 KingbaseES 数据库实例，而最上层则是负责协调这些资源的 Kingbase Clusterware。

Clusterware 就像是一个去中心化的“交通指挥中心”。它不直接存储业务数据，而是负责管理集群成员、检测故障、调度资源（如虚拟 IP VIP、文件系统、数据库服务）。<strong>如果这个指挥中心的“通讯录”（Corosync 配置）或“调度表”（Pacemaker 资源配置）丢了，整个集群将无法协调资源，导致数据库服务不可用。</strong>

常见的挑战包括：
1.  <strong>脑裂风险</strong>：在多节点环境中，如果网络分区导致节点间失去联系，集群可能分裂成多个独立分区，各自认为自己是主节点，导致数据不一致。
2.  <strong>配置漂移</strong>：随着业务需求变化，管理员可能多次修改资源约束，一旦配置错误且未备份，恢复时极易出错。
3.  <strong>恢复复杂性</strong>：Clusterware 本身不提供存储冗余。如果发生节点硬件故障或存储连接中断，Clusterware 需要从备份中恢复其配置，并确认底层存储连接正常后，才能重新拉起数据库服务。

## 概念解析：Clusterware 是如何“指挥”集群的？

要理解备份恢复，首先要理解 Clusterware 的运作原理。金仓 Clusterware 基于成熟的开源组件（Corosync 和 Pacemaker）构建，但其管理逻辑经过优化，以适配 KingbaseES 的特性。

<strong>1. 通信与共识：Corosync 的角色</strong>
你可以把 Corosync 想象成集群的“神经系统”。它负责节点间的通信。在 RAC 架构中，为了实现无中心化的管理，Corosync 利用共享存储中的“投票存储”（Quorum Device）进行选举。
*   <strong>类比</strong>：就像公司开会，Corosync 确保所有节点（员工）都能听到彼此的声音，并通过投票（Quorum）决定谁是合法的决策者，从而避免“脑裂”（两个部门同时宣布自己是总部）。

<strong>2. 资源管理：Pacemaker 的角色</strong>
Pacemaker 是“调度员”。它不直接处理数据，而是管理外部资源。在 KingbaseES RAC 中，Pacemaker 负责管理：
*   <strong>VIP（虚拟 IP）</strong>：业务访问的统一入口。
*   <strong>Filesystem</strong>：共享存储挂载点。
*   <strong>Database Instance</strong>：数据库实例的启停。

<strong>3. 管理工具：crmsh</strong>
管理员通过 `crmsh` 工具配置 Pacemaker。当你执行配置命令时，`crmsh` 会将配置信息通过 Corosync 广播到集群所有节点。这意味着，<strong>配置信息的一致性是通过网络广播保证的，但备份文件是本地生成的。</strong>

## 深入分析：部署架构与关键组件

在 KingbaseES RAC 共享存储集群方案中，Clusterware 的部署并非简单的软件安装，而是一套严密的系统级配置。

### 1. 组网与存储依赖
RAC 集群必须依赖两块 SAN 存储设备：
*   <strong>数据存储</strong>：存放 KingbaseES 的数据文件。
*   <strong>投票存储（Quorum Storage）</strong>：存放 Corosync 的投票信息，用于判定集群分区（Partition）的合法性。

这种设计确保了即使部分节点离线，剩余节点仍能通过投票存储维持集群的法定人数（Quorum），从而继续提供服务。

### 2. 安装与部署流程
在金仓数据库中，RAC 模式的部署通常通过安装包完成。
*   <strong>数据库安装</strong>：在安装 KingbaseES RAC 模式时，系统会将数据库核心装载至指定目录（如 `/home/kingbase/KingbaseRAC/Server`）。
*   <strong>Clusterware 部署</strong>：随后，使用 `root` 用户执行脚本 `rootDeployClusterware.sh`。这一步至关重要，它将 Clusterware 的相关组件装载到 `/opt/KingbaseHA` 目录下。
*   <strong>服务启动顺序</strong>：必须先启动 `corosync` 服务（包括 `qdevice`），因为它是通信基础。只有 Corosync 运行正常，才能拉起 `Pacemaker` 服务来管理资源。

### 3. 核心配置组件
Clusterware 的配置主要依赖两个关键文件/机制：
*   <strong>`corosync.conf`</strong>：定义集群成员、通信协议、投票设备等。这是集群的“身份ID”。
*   <strong>`crm configure`</strong>：定义资源（Resource）和约束（Constraint）。这是集群的“行为规则”。

## 实践应用：Clusterware 的备份与恢复策略

由于 Clusterware 本身不提供数据冗余，<strong>一旦配置丢失，必须从备份恢复</strong>。以下是基于金仓官方运维规范的备份与恢复实操指南。

### 1. 备份策略：双管齐下

为了应对计划外停机，你需要定期备份以下两部分内容：

<strong>A. 成员管理配置备份</strong>
*   <strong>内容</strong>：复制 `corosync.conf` 配置文件。
*   <strong>位置</strong>：通常位于 `/etc/corosync/` 或集群指定的配置目录。
*   <strong>频率</strong>：每次修改集群节点或通信参数后必须立即备份。

<strong>B. 资源管理配置备份</strong>
*   <strong>内容</strong>：使用 `crm configure save` 命令生成备份文件。
*   <strong>作用</strong>：该文件包含了所有 VIP、文件系统挂载、数据库实例启停脚本等资源的定义及约束关系。
*   <strong>频率</strong>：每次资源调整（如新增节点、修改 VIP）后必须执行。

> <strong>注意</strong>：备份文件应存储在集群外部或独立的共享存储位置，避免与集群配置文件存放在同一块可能损坏的磁盘上。

### 2. 恢复流程：从软件环境到业务上线

当发生集群故障或站点故障时，Clusterware 需要从备份中恢复配置。以下是标准恢复步骤：

#### 第一步：恢复软件环境
如果节点操作系统或集群软件本身损坏，需要重新安装 Clusterware 软件。
*   重新配置系统参数（如网络、时间同步）。
*   安装 Kingbase Clusterware 软件包。
*   确认 `/opt/KingbaseHA` 目录下的组件正常。

#### 第二步：恢复成员管理配置
*   将之前备份的 `corosync.conf` 文件复制回集群的配置文件位置。
*   <strong>关键检查</strong>：确保文件权限正确，且所有节点的配置完全一致。
*   启动 `corosync` 服务。此时，集群节点应能重新建立通信，并通过投票存储达成 Quorum 共识。

#### 第三步：恢复资源管理配置
*   使用 `crm configure load replace` 命令加载之前备份的资源配置文件。
    ```bash
    crm configure load replace backup_file.xml
    ```
*   <strong>注意</strong>：`replace` 参数会清除当前集群中可能存在的错误配置，并完全替换为备份中的配置。

#### 第四步：验证与启动
*   启动 `Pacemaker` 服务。
*   使用 `crm_mon` 命令检查集群状态。
    *   确认所有节点状态为 `online`。
    *   确认 VIP、文件系统、数据库实例等资源状态为 `Started` 或 `Online`。
*   检查日志，确保没有资源漂移或启动失败的警告。

### 3. 特殊场景：脱管资源进行运维

在进行计划内停机维护（如补丁升级）时，为了避免资源在维护期间自动切换导致操作中断，可以使用“维护模式”：

1.  <strong>进入维护模式</strong>：
    ```bash
    crm_attribute --name maintenance-mode --update true
    ```
    这将暂停资源的自动故障切换。

2.  <strong>停止 Clusterware</strong>：
    在集群每个节点上停止 Clusterware 服务，执行变更操作。

3.  <strong>恢复服务</strong>：
    变更完成后，启动 Clusterware，并通过 `crm_mon` 确认资源状态正常，退出维护模式。

## 结语

共享存储集群的高可用，不仅依赖于底层存储的可靠性，更取决于集群管理软件（Clusterware）的配置完整性。<strong>备份 `corosync.conf` 和资源配置文件，是应对计划外停机最低成本、最高效的防御手段。</strong> 在金仓 RAC 架构中，理解 Corosync 的通信机制与 Pacemaker 的资源调度逻辑，是实施有效备份恢复的前提。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
