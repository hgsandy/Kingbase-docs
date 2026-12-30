# 金仓数据库｜KingbaseES Clusterware Linux 安装避坑指南：高可用架构的基石

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f7279998-15ed-47be-a4e4-09a86105b1d4.webp)


在构建企业级数据库高可用架构时，你是否遇到过这样的困惑：明明数据库本身运行正常，但集群资源却莫名其妙地“脑裂”，或者在节点故障切换时，VIP（虚拟 IP）迟迟无法漂移，导致业务中断时间远超预期？对于运维人员而言，数据库软件本身的稳定性只是基础，真正决定业务连续性的，往往是底层的集群资源管理软件。很多团队在初期选型时，往往只关注数据库内核的性能，而忽视了底层集群组件（Clusterware）的安装细节与环境配置，导致上线后频繁出现资源调度异常、心跳检测延迟等问题。

Clusterware 就像是集群的“神经系统”和“大脑”，负责协调多个节点的状态、管理资源（如数据库实例、IP、存储挂载点）的迁移，以及执行故障检测和自动切换。在 Linux 环境下安装和配置金仓 Clusterware，不仅涉及到操作系统的参数调优，还涉及到 Corosync 通信、Pacemaker 资源管理以及共享存储的依赖关系。任何一个配置文件的错误、权限的疏忽或网络拓扑的理解偏差，可能导致整个集群处于“假死”或“分裂”状态。本文将深入解析 KingbaseES RAC 集群中 Clusterware 的安装逻辑与避坑指南，帮助技术管理者与 DBA 构建稳固的高可用底座。

## 集群资源管理：Clusterware 的核心角色与架构逻辑

要理解 Clusterware 的安装难点，首先必须明确它在整个金仓高可用方案中的定位。金仓集群资源管理软件（Kingbase Clusterware）并非数据库内核的一部分，而是一个全局资源管理系统。它的主要职责是提供集群成员管理、故障检测、处置调度等功能。在 KingbaseES RAC（共享存储集群）架构中，Clusterware 是数据库软件所依赖的底层集群管理组件。

你可以将 Clusterware 想象成一个精密的“交通指挥中心”。在这个系统中，Corosync 是通信子系统，负责节点间的“心跳”和配置广播；Pacemaker 是资源管理器，负责决定哪个节点应该运行哪个资源（如 VIP 或文件系统）；而 crmsh 则是管理员与指挥中心交互的命令行工具。

在 Linux 环境中，这种去中心化的架构设计避免了单一中心节点带来的负载压力。Corosync 通过多播或单播协议，将配置信息（如 `corosync.conf`）广播到集群中的每一个节点。当某个节点发生故障，Corosync 中的 `corosync-qdevice` 进程会基于共享存储中的“投票存储”进行选举，判定分区 quorum（法定人数），从而避免集群脑裂。赢得选举的分区内，各个节点上的 Corosync 达成共识，形成通信网络。随后，Pacemaker 服务被拉起，开始接管 VIP、Filesystem 以及数据库实例等资源的管理。

这种架构的核心优势在于自动化与解耦。Kingbase Clusterware 能够自动快速地完成数据库及依赖组件的部署，极大地减少了 DBA 在部署时的操作及学习成本。然而，正因为其涉及 Corosync、Pacemaker 以及底层存储的复杂交互，Linux 环境下的安装过程显得尤为关键且容易出错。

## Linux 环境安装实战：两种主流模式与关键路径

在金仓数据库中，部署 Clusterware 通常有两种主要模式：基于安装包的安装和绿色版（免安装版）安装。无论选择哪种模式，核心原则都是“多节点一致性”与“权限正确性”。

### 模式一：安装包安装模式

这是最常见的企业级部署方式。在安装过程中，你需要选择 KingbaseES RAC 模式。安装完成后，需确认 KingbaseES RAC 数据库已被成功装载在数据库安装目录下（例如 `/home/kingbase/KingbaseRAC/Server`）。

<strong>避坑关键点：</strong>
1. <strong>脚本执行用户</strong>：在安装目录下，找到集群部署脚本所在子目录。必须使用 <strong>root</strong> 用户执行集群部署脚本。这是因为 Clusterware 需要配置系统级服务（如 systemd 服务文件、网络接口绑定等），普通用户无权操作。
2. <strong>组件确认</strong>：执行脚本后，必须确认 Clusterware 的相关组件已被成功装载在 Clusterware 组件安装目录下。如果该目录下缺少关键的可执行文件或配置文件，后续的 Pacemaker 服务将无法启动。

### 模式二：绿色版安装模式

绿色版安装更加灵活，适合需要自定义路径或快速验证的场景。

<strong>操作步骤与避坑细节：</strong>

1. <strong>解压与权限</strong>：
   - 将 KingbaseES 安装包解压至新建用户（如 `kingbase`）的家目录。
   - 执行解压命令。
   - <strong>关键步骤</strong>：更改解压后目录（假设为 `KingbaseES_RAC`）的所有者及权限。
     ```bash
     chown -R kingbase:kingbase KingbaseES_RAC
     chmod -R 755 KingbaseES_RAC
     ```
   - <strong>常见错误</strong>：很多用户忽略 `chown` 步骤，导致后续数据库实例启动时因权限不足而失败，或者 Clusterware 无法写入日志文件。

2. <strong>Clusterware 绿色版部署</strong>：
   - 下载 Kingbase Clusterware 安装包。
   - <strong>路径建议</strong>：将 Clusterware 绿色版放置于 `/opt/` 目录下，解压后目录名应为 `KingbaseHA`。
     ```bash
     tar –xvf kingbase-clusterware-linux-x86_64.tar
     ```
   - <strong>多节点一致性</strong>：要求在集群的 <strong>所有节点</strong> 上均完成 Clusterware 绿色版的安装，且路径、权限必须完全一致。任何节点的路径差异都会导致资源迁移失败。

## 共享存储与通信配置：被忽视的底层依赖

Clusterware 的安装不仅仅是解压文件，更核心的是配置集群的“骨架”——共享存储与通信网络。

### 共享存储的双重角色

在 KingbaseES RAC 架构中，通常需要提供两块 SAN（存储区域网络）设备：
1. <strong>数据存储</strong>：存放数据库的数据文件。
2. <strong>投票存储（Quorum Device）</strong>：用于 `corosync-qdevice` 进行选举，判定分区 quorum，避免脑裂。

<strong>避坑指南：</strong>
- 在 Linux 环境下，SAN 设备的挂载权限和文件系统类型（如 ext4, xfs）必须在所有节点上保持一致。
- 投票存储的路径必须在 `corosync.conf` 中正确配置，且所有节点对该路径有读写权限。如果投票存储不可达，集群将无法形成法定人数，导致资源无法启动。

### Corosync 与 Pacemaker 的启动顺序

Clusterware 的依赖关系非常严格，启动顺序错误会导致服务无法拉起。

1. <strong>先启动 Corosync</strong>：包括 `corosync` 和 `corosync-qdevice` 服务。Corosync 负责建立节点间的通信网络。
2. <strong>再启动 Pacemaker</strong>：Pacemaker 依赖 Corosync 提供的通信通道来管理资源。
3. <strong>验证配置</strong>：使用 `crm_verify --live-check` 检查配置是否有错误和警告。

<strong>常见陷阱：</strong>
- 如果先启动 Pacemaker 而 Corosync 未就绪，Pacemaker 可能会启动失败或进入错误状态。
- 在修改 `corosync.conf` 后，必须重启 Corosync 服务，否则新配置不会生效。

## 运维与变更管理：滚动升级与脱管模式

安装完成只是开始，后续的运维变更（如补丁升级、硬件维护）才是对 Clusterware 能力的真正考验。金仓 Clusterware 提供了两种主要的运维模式：滚动方式（Rolling）和脱管资源方式（Maintenance Mode）。

### 滚动升级（Rolling Upgrade）

适用于需要逐个节点维护，且不允许整个集群停机的场景。

1. <strong>设置节点为 Standby</strong>：
   ```bash
   crm_standby --node 节点1 -v on
   ```
2. <strong>资源转移</strong>：通过 `crm_mon` 确认资源已正确转移到其他节点。
3. <strong>停止 Clusterware</strong>：在目标节点上停止 Pacemaker 和 Corosync 服务。
4. <strong>执行变更</strong>：如打补丁、升级内核等。
5. <strong>恢复服务</strong>：启动 Corosync 和 Pacemaker。
6. <strong>清除 Standby 状态</strong>：
   ```bash
   crm_standby --node 节点1 -v off
   ```
7. <strong>资源迁移</strong>：如有需要，使用 `crm_resource -M` 将资源迁移回变更后的节点。

### 脱管资源方式（Maintenance Mode）

适用于需要对整个集群进行紧急维护或所有节点同时变更的场景。

1. <strong>进入维护模式</strong>：
   ```bash
   crm_attribute --name maintenance-mode --update true
   ```
   此操作会停止集群的资源监控，防止 Pacemaker 在维护期间误判资源状态并触发不必要的切换。
2. <strong>执行变更</strong>：在所有节点上停止 Clusterware 服务，进行维护。
3. <strong>退出维护模式</strong>：维护完成后，启动服务并退出维护模式，Pacemaker 将重新接管资源管理。

### 备份与恢复

Clusterware 的配置备份至关重要。

- <strong>成员管理备份</strong>：复制 `corosync.conf` 配置文件。
- <strong>资源管理备份</strong>：使用 `crm configure save` 命令备份资源配置。
- <strong>恢复步骤</strong>：重新安装 Clusterware 软件后，恢复配置文件，并使用 `crm configure load replace` 加载备份的资源配置。

## 结语

KingbaseES Clusterware 的安装与配置，是构建企业级高可用数据库架构的关键一步。从 Linux 环境的权限管理、共享存储的依赖配置，到 Corosync 与 Pacemaker 的协同工作，每一个环节都需要精确的执行与验证。通过遵循官方的安装指南与避坑建议，你可以有效避免集群脑裂、资源切换失败等常见问题，确保业务系统的连续性与稳定性。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件与配置细节，请以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
