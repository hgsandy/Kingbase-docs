# 金仓数据库 Clusterware 部署踩坑指南：常见错误与排查思路

你是否曾在深夜的机房里，盯着满屏红色的 `crm_mon` 报错日志，怀疑人生？

“明明 IP 配对了，为什么 VIP 飘移失败？”
“明明 SAN 存储挂载成功，为什么数据库实例起不来？”
“明明配置了仲裁设备，为什么还是报 Quorum 丢失？”

在构建高可用集群时，Clusterware 就像是一个复杂的交通指挥系统。一旦信号灯（资源）和交警（Pacemaker）配合失误，整个交通网络（数据库服务）就会瘫痪。对于 DBA 而言，Clusterware 的部署不仅是安装软件，更是理清节点间通信、存储依赖和资源调度逻辑的过程。今天，我们就以金仓数据库（KingbaseES）的 Clusterware 部署为切入点，拆解那些容易让人踩坑的“暗礁”，并提供一套系统的排查思路。

## 集群的“神经系统”：理解 Clusterware 架构

很多初学者容易混淆 Clusterware 和数据库本身。简单来说，数据库是负责干活（处理 SQL）的工人，而 Clusterware 是负责调度资源（IP、存储、实例）的管家。

Kingbase Clusterware 作为金仓集群资源管理软件，其核心职责是提供集群成员管理、故障检测和处置调度。它并不直接存储业务数据，而是协调多种资源组成统一的服务。

### 核心组件解析

Clusterware 的架构可以类比为“广播站 + 决策者”的模式：

1.  **Corosync（通信子系统）**：这是集群的“神经系统”。它负责在所有节点间广播配置信息和状态数据。
    *   **类比**：就像公司的内部对讲机系统，确保每个经理（节点）都能收到总部的指令。
    *   **关键点**：Corosync 是通信子系统，负责广播配置和状态数据。qdevice（仲裁设备）是独立运行的进程，用于在节点数少于 3 或出现网络分区时辅助仲裁，防止脑裂。
2.  **Pacemaker（资源管理器）**：这是集群的“决策大脑”。它不直接通信，而是根据 Corosync 传来的信息，决定哪个节点应该启动 VIP 或数据库实例。
    *   **类比**：就像公司的调度中心，决定谁去接电话，谁去开会。
3.  **crmsh（命令行工具）**：这是管理员与 Pacemaker 交互的“遥控器”。

在 KingbaseES RAC 或高可用部署中，这些组件必须运行在**每一个节点**上。任何单一节点的通信中断，都可能导致整个集群感知不到该节点的存在，从而触发不必要的故障切换。

## 部署第一阶段：环境与权限的“隐形陷阱”

在正式配置集群之前，基础环境的配置往往是第一个“坑”所在。很多报错并非来自集群软件本身，而是来自操作系统层面的细微差异。

### 1. 用户权限与目录归属

金仓 Clusterware 的安装和运行依赖于特定的系统用户（通常为 `kingbase`）。

**常见错误**：
解压后的安装包目录所有者不是 `kingbase`，或者权限设置为 `777` 而非推荐的 `755`。这会导致后续脚本执行时出现 `Permission denied`，或者 Pacemaker 无法以正确用户拉起数据库进程。

**排查与解决**：
确保在所有节点上执行以下操作：
```bash
# 解压绿色版安装包
tar -xvf kingbase-rac-VXXXXXXXXXX-linux-x86_64.tar

# 更改所有者和权限
chown -R kingbase:kingbase KingbaseES_RAC
chmod -R 755 KingbaseES_RAC
```
对于 Clusterware 本身，建议将其解压至 `/opt/KingbaseHA` 目录下，并确保该目录由安装用户拥有。

### 2. 时间同步与网络连通性

集群节点间的时钟偏差不能超过 1 秒（通常建议 NTP 同步）。如果节点时间不一致，Corosync 的心跳检测会误判节点宕机，导致资源漂移。

**常见错误**：
防火墙未开放 Corosync 所需的组播端口。

**排查思路**：
集群节点间通信需开放 Corosync 所需的组播端口，具体端口号需参考对应版本的官方配置文档或实际环境配置。使用 `nc -vz <peer_ip> <port>` 测试端口连通性。如果不通，检查 `iptables` 或云服务器的安全组规则。

## 部署第二阶段：共享存储与仲裁的“生死线”

Clusterware 要实现高可用，必须依赖共享存储。金仓 RAC 或共享存储集群方案中，SAN 存储不仅是数据盘，还承担着“投票盘”的角色。

### 1. SAN 存储挂载失败

**问题现象**：
Pacemaker 资源状态为 `failed`，日志提示 `Filesystem` 资源启动失败。

**深入分析**：
Clusterware 中的 `Filesystem` 资源依赖于底层的挂载点。如果 SAN 存储多路径软件（Multipath）配置错误，或者存储权限未对 `kingbase` 用户开放，Pacemaker 就无法成功挂载文件系统，进而无法启动依赖该文件系统的数据库实例。

**金仓最佳实践**：
在 KingbaseES RAC 部署中，务必确保两块 SAN 设备分别作为数据存储和投票存储。投票存储用于 Corosync-qdevice 进行选举判定。

### 2. 仲裁设备（QDevice）配置误区

**问题现象**：
集群显示 `Quorum: lost`，节点被踢出集群。

**原理分析**：
Corosync-qdevice 通过 Corosync 协议与各节点通信。如果 qdevice 所在服务器网络延迟高或不可达，节点间无法形成多数派（Majority），集群将自动停止服务以保护数据一致性。

**排查步骤**：
1. 检查 `corosync-qdevice` 服务状态：`systemctl status corosync-qdevice`。
2. 检查 `crm_mon` 输出，确认 qdevice 是否被识别为 `Online`。

## 运维与升级：滚动升级与脱管资源的抉择

集群部署完成后，如何在不影响业务的情况下进行升级或维护，是另一个高频痛点。

### 1. 滚动升级 vs 脱管资源

金仓 Clusterware 提供了两种主要的升级/维护模式：

*   **脱管资源方式**：
    *   **操作**：执行 `crm_attribute --name maintenance-mode --update true` 将所有资源脱管。
    *   **特点**：所有节点同时停止 Clusterware 服务，进行变更。
    *   **适用场景**：跨版本升级、涉及底层通信协议变更、或需要停机窗口较大的场景。
    *   **风险**：升级期间服务完全中断。

*   **滚动升级方式**：
    *   **操作**：逐个节点设置 `crm_standby --node <node> -v on`，将该节点设为备用，资源自动漂移到其他节点。
    *   **特点**：服务仅在单个节点切换时有短暂中断。
    *   **限制**：**不支持跨版本升级**或涉及通讯协议变更的情况。对于使用 GFS2 文件系统的场景，由于 DLM 锁的特性，通常推荐使用滚动方式。

**金仓实践建议**：
在 KingbaseES V9 中，如果涉及集群文件系统 GFS2 的升级，请务必确认是否支持滚动升级。通常，**脱管资源**方式更适用于全量停机维护，而**滚动方式**适用于对可用性要求极高且版本一致的补丁升级。

### 2. 备份与恢复：配置丢失怎么办？

Clusterware (Pacemaker) 的配置信息默认持久化存储在集群节点本地磁盘中（如 cib.xml），重启服务后配置通常保留。建议定期备份配置文件以防误操作或磁盘故障。

**关键命令**：
*   **备份**：
    ```bash
    # 备份 corosync 配置
    cp /etc/corosync/corosync.conf /backup/
    # 备份 Pacemaker 资源配置
    crm configure save /backup/crm_backup.xml
    ```
*   **恢复**：
    ```bash
    # 恢复 corosync 配置
    cp /backup/corosync.conf /etc/corosync/
    # 恢复 Pacemaker 配置
    crm configure load replace /backup/crm_backup.xml
    ```

**注意**：恢复后必须重启 `corosync` 和 `pacemaker` 服务，并通过 `crm_verify --live-check` 验证配置无错误。

## 常见故障排查清单（FAQ）

### Q：部署时执行集群初始化脚本报错，提示找不到 `crond`？

**A**：这是一个典型的 Linux 环境路径问题。
1.  检查 `crond` 服务是否正常启动：`systemctl status crond`。
2.  使用 `which crond` 查找可执行文件。如果文件存在于 `/usr/sbin/crond` 但 `which` 找不到，说明 `/usr/sbin` 不在当前用户的 PATH 中，或者环境被污染。
3.  **解决方案**：将 `/usr/sbin/crond` 软链接或复制到 `/usr/bin/` 下，确保脚本能调用到它。
4.  某些国产 OS（如中科方德）可能存在类似路径差异，建议统一规范 PATH 环境变量。

### Q：`crm_mon` 显示资源状态为 `UNMANAGED` 或 `FAILED`，如何快速定位？

**A**：
1.  **检查维护模式**：确认是否误开了 `maintenance-mode`。
2.  **查看详细日志**：使用 `crm_mon -r` 查看资源失败的具体原因。
3.  **检查依赖**：如果是数据库实例失败，检查其依赖的 `Filesystem` 和 `VIP` 是否在线。
4.  **重启服务**：尝试在单个节点上重启 `pacemaker` 和 `corosync` 服务，观察日志 `/var/log/messages` 或 `/var/log/cluster/` 下的文件。

### Q：如何实现计划内停机的无损升级？

**A**：
1.  进入维护模式：`crm_attribute --name maintenance-mode --update true`。
2.  在所有节点停止 Clusterware 服务。
3.  执行软件升级或补丁安装。
4.  启动 Clusterware 服务。
5.  退出维护模式，资源将自动重新管控。
6.  使用 `crm_mon` 确认所有资源状态正常。

## 结语

金仓 Clusterware 的部署并非简单的软件安装，而是一次对集群通信、存储依赖和资源调度逻辑的深度梳理。从 Corosync 的节点发现，到 Pacemaker 的资源约束，再到 SAN 存储的权限挂载，每一个环节都环环相扣。掌握这些底层原理，才能在故障发生时，快速定位是“神经”断了，还是“大脑”懵了，从而构建起坚不可摧的高可用数据库基石。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
