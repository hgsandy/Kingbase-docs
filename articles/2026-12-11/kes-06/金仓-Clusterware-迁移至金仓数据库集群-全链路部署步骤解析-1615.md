# 金仓 Clusterware 迁移至金仓数据库集群：全链路部署步骤解析

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/fa6f6f50-5cf2-4962-9bc4-2b528fdd9f71.webp)


某大型金融机构在推进核心业务系统国产化替代的过程中，面临着从传统共享存储架构向高可用集群平滑过渡的严峻挑战。该项目涉及数十个关键业务数据库实例的迁移，且要求在迁移期间保持业务连续性，实现“零停机”或“微停机”目标。这不仅仅是简单的数据搬迁，更是一场涉及底层集群软件、共享存储以及数据库内核协同工作的复杂工程。

面对这种规模的项目，传统的“停机窗口期”搬迁模式已无法满足业务部门对服务可用性的严苛要求。工程师们需要一种能够在不中断业务的前提下，完成集群组件升级、补丁修复以及数据库版本迭代的方案。这正是金仓 Clusterware（Kingbase Clusterware）展现其价值的场景：作为金仓数据库高可用架构的“中枢神经”，它负责协调集群成员、管理故障切换以及调度资源。如何将 Clusterware 组件与 KingbaseES 数据库无缝集成，并实现全链路的平滑部署，成为项目成功的关键转折点。

## 1. 项目背景：高可用架构下的迁移痛点

在这个项目中，客户原有的数据库集群依赖于较为陈旧的集群管理软件，存在配置复杂、故障恢复时间长（RTO 较长）以及扩展性不足等问题。随着业务量的激增，原有的单节点或主备架构已无法承载高峰期的并发压力，客户决定升级为基于共享存储的高可用集群架构。

<strong>核心挑战在于：如何在不停止业务服务的情况下，将底层的集群管理组件 Clusterware 和上层的 KingbaseES 数据库同时升级并迁移至新架构？</strong> 这不仅涉及软件层面的替换，更涉及存储网络、心跳链路以及资源约束规则的重构。任何一步操作失误，都可能导致集群脑裂（Split-brain）或数据不一致。

## 2. 方案设计：基于 KingbaseES 高可用集群的协同部署

为了解决上述挑战，我们基于<strong>电科金仓</strong>的 KingbaseES 高可用集群解决方案设计了全链路部署方案。该方案的核心在于利用<strong>基于 Corosync/Pacemaker 的金仓 Clusterware 组件</strong>作为全局资源管理的系统，解决分布式系统中常见的脑裂、节点增减等问题，并配合 <strong>KingbaseES</strong> 实现多节点数据共享。

### 架构组件解析

*   <strong>Kingbase Clusterware</strong>：这是集群的“交通指挥中心”。它由 Corosync（通信子系统）和 Pacemaker（资源管理器）组成。Corosync 负责节点间的状态通信和配置广播，类似于集群内部的“神经信号”；Pacemaker 则负责根据规则管理 VIP、文件系统以及数据库实例资源，如同“交警”指挥交通。
*   <strong>Corosync-qdevice</strong>：这是一种基于第三方投票设备的仲裁机制。在共享存储中，它通过第三方的投票设备（QDevice）进行选举，确保在节点故障时能准确判定 quorum（法定人数），从而避免脑裂。
*   <strong>KingbaseES 高可用集群</strong>：基于共享存储的高可用数据库集群，支持多节点同时读写，提供高吞吐和高负载承载能力。

### 部署策略：滚动升级与脱管维护

考虑到业务连续性要求，我们采用了<strong>滚动升级（Rolling Upgrade）</strong>策略。即一次只对一个节点进行维护，而其他节点继续承载业务流量。同时，对于全量的 Clusterware 补丁升级，我们设计了<strong>脱管资源（Maintenance Mode）</strong>方案，确保在变更期间资源状态被正确锁定，避免误切换。

## 3. 实施过程：从环境准备到集群拉起

实施过程分为环境准备、Clusterware 部署、数据库集成以及资源验证四个阶段。每一步都严格遵循标准化操作流程。

### 阶段一：环境准备与软件解压

首先，需要在所有集群节点上准备安装目录。我们将 <strong>KingbaseES 安装包</strong>（如 `kingbase-rac-VXXXXXXXXXX-linux-x86_64.tar`）和 <strong>Clusterware 安装包</strong>（如 `kingbase-clusterware-linux-x86_64.tar`）分别解压到指定目录。

```bash
# 在所有节点解压 RAC 数据库包
tar -xvf kingbase-rac-VXXXXXXXXXX-linux-x86_64.tar
chown -R kingbase:kingbase KingbaseES_RAC
chmod -R 755 KingbaseES_RAC

# 在所有节点解压 Clusterware 包，建议放置于 /opt/
tar -xvf kingbase-clusterware-linux-x86_64.tar
# 解压后目录通常命名为 KingbaseHA
```

> <strong>注意</strong>：Clusterware 安装包建议放置于 `/opt/` 目录下，且要求在所有节点上均完成解压，确保环境一致性。

### 阶段二：Clusterware 组件安装

在数据库软件准备就绪后，我们执行集群初始化脚本。这一步会将 Clusterware 的相关组件装载到 `/opt/KingbaseHA` 目录下，并建立节点间的信任关系。

```bash
# 使用 root 用户在任意节点执行初始化脚本
./install/script/rootDeployClusterware.sh
```

执行后，需确认 KingbaseES 数据库已被成功装载在数据库安装目录下（如 `/home/kingbase/KingbaseRAC/Server`），且 Clusterware 组件已正确安装。

### 阶段三：资源配置与启动

安装完成后，系统会自动拉起 Corosync 服务。此时，管理员可以通过 `crmsh` 工具配置 Pacemaker 管理的资源。配置信息会通过 Corosync 广播到整个集群，所有节点达成共识。

## 4. 问题解决：滚动升级中的资源迁移

在实际操作中，最大的风险点在于<strong>节点维护期间的资源迁移</strong>。如果操作不当，可能导致业务中断。我们采用了“设置备用状态 -> 资源迁移 -> 变更 -> 恢复”的标准流程。

### 场景：单节点 Clusterware 补丁升级

假设需要对“节点1”进行 Clusterware 补丁升级，操作步骤如下：

1.  <strong>设置节点为 Standby 状态</strong>：
    将节点1标记为备用，Pacemaker 会自动将资源迁移到其他健康节点。
    ```bash
    crm_standby --node 节点1 -v on
    ```
    这就像高速公路上的“匝道封闭”，车辆（业务请求）会自动分流到其他车道（其他节点）。*

2.  <strong>验证资源转移</strong>：
    通过 `crm_mon` 确认所有资源已正确转移到其他节点。

3.  <strong>停止 Clusterware 服务</strong>：
    在节点1上依次停止 Corosync-qdevice、Corosync 和 Pacemaker 服务。
    ```bash
    /etc/init.d/pacemaker stop
    /etc/init.d/corosync-qdevice stop
    /etc/init.d/corosync stop
    ```

4.  <strong>完成变更（补丁升级）</strong>：
    在此窗口期内，执行 Clusterware 软件的补丁安装或升级操作。

5.  <strong>启动 Clusterware 服务</strong>：
    按顺序重新启动服务。
    ```bash
    /etc/init.d/corosync start
    /etc/init.d/corosync-qdevice start
    /etc/init.d/pacemaker start
    ```

6.  <strong>验证配置</strong>：
    使用 `crm_verify --live-check` 确认没有错误和警告。

7.  <strong>清除 Standby 状态并迁移资源</strong>：
    清除节点1的备用状态，使其重新加入集群。如果需要，可以将资源手动迁移回节点1，以实现负载均衡。
    ```bash
    crm_standby --node 节点1 -v off
    # 将资源1从节点2迁移回节点1
    crm_resource -M 节点1 -r 资源1
    ```

### 关键决策点：为什么选择滚动升级？

如果采用全停机方式，需要将所有节点同时下线，业务中断时间将长达数小时。而滚动升级虽然步骤繁琐，但能将业务中断时间压缩到分钟级，甚至实现真正的“零感知”维护。这是在高可用架构中必须做出的权衡。

## 5. 效果验证：全链路健康检查

迁移完成后，必须进行全方位的健康检查，确保集群稳定运行。

*   <strong>资源状态验证</strong>：
    使用 `crm_mon` 命令查看集群资源状态。确保所有数据库实例、VIP 和文件系统均处于 `Started` 状态，且分布符合预期。
*   <strong>通信链路验证</strong>：
    检查 Corosync 日志，确认节点间的心跳包正常，无丢包或延迟过高现象。
*   <strong>投票机制验证</strong>：
    模拟一个节点故障，观察 Corosync-qdevice 是否能正确触发选举，其他节点是否能迅速接管资源，验证脑裂防护机制的有效性。
*   <strong>业务连通性验证</strong>：
    通过应用层连接测试，确认数据库读写性能未因集群切换而下降，且事务一致性得到保证。

关于故障切换时间（RTO）及业务连续性指标，具体数值需以对应版本的官方测试报告或实际环境验证结果为准。

## 6. 结语：可复用的工程经验

本次从 Clusterware 到 KingbaseES 高可用集群的迁移，不仅是一次软件版本的升级，更是数据库高可用架构的一次优化。以下是从中提炼出的三条核心经验：

1.  <strong>标准化操作流程（SOP）是基石</strong>：无论是安装、配置还是升级，每一步都必须有明确的脚本和检查点。特别是 `crm_standby` 和 `crm_verify` 的使用，是保障变更安全的关键。
2.  <strong>理解底层通信机制</strong>：DBA 必须理解 Corosync 的广播机制和 Pacemaker 的资源约束规则。只有理解了“神经信号”如何传递，才能有效排查资源漂移或脑裂问题。
3.  <strong>滚动升级优于全停机</strong>：在可能的情况下，始终优先选择滚动升级策略。虽然前期配置复杂，但它能最大程度地保护业务连续性，体现高可用架构的真正价值。

通过金仓数据库与 Clusterware 的深度融合，企业能够构建起一个既具备高可用性，又易于运维管理的数据库基础设施。这不仅解决了当前的技术痛点，更为未来的业务扩展奠定了坚实基础。

### FAQ

### Q：在滚动升级过程中，如果资源迁移失败怎么办？
A：首先检查 `crm_mon` 输出，确认资源当前的运行节点和约束条件。如果是因为资源约束冲突导致迁移失败，可以尝试临时移除相关约束，或使用 `crm_resource -M` 强制迁移。同时，检查节点间的网络连通性和 Corosync 服务状态，确保通信链路正常。

### Q：Clusterware 备份和恢复的具体步骤是什么？
A：备份主要包括成员管理配置（`corosync.conf`）和资源管理配置（通过 `crm configure save` 导出）。恢复时，需先恢复软件环境和系统参数，然后复制 `corosync.conf` 到指定位置，最后通过 `crm configure load replace` 加载备份的资源配置文件。

### Q：KingbaseES 共享存储集群和读写分离集群有什么区别？
A：KingbaseES 共享存储集群基于共享存储，支持多节点同时读写，适用于高并发、海量数据场景；而金仓读写分离集群主要用于读写分离场景，通过主节点处理写请求，从节点处理读请求，适用于读多写少的业务场景。两者根据业务负载特性选择。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
