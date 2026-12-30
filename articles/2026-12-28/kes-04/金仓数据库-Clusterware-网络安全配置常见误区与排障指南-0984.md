# 金仓数据库 Clusterware 网络安全配置常见误区与排障指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b1691609-97cd-4772-887e-5116eadaf7e0.webp)


在搭建高可用集群时，你是否遇到过这样的困惑：明明防火墙端口已经全部放行，集群节点之间却仍然无法建立心跳连接？或者在配置了复杂的访问控制策略后，发现 Pacemaker 资源管理器无法启动，日志里却只留下一串晦涩的错误代码？

很多 DBA 在部署金仓 Clusterware 时，往往把重心放在业务数据的可用性上，而忽视了底层集群通信的安全与网络配置。实际上，Clusterware 就像集群的神经系统，负责成员管理、故障检测和处置调度[S#]。一旦网络安全配置出现偏差，轻则导致节点无法加入集群，重则引发“脑裂”导致数据不一致。本文将深入剖析金仓 Clusterware 在网络安全配置中的常见误区，并提供一套可落地的排障指南。

## 误区一：混淆“业务端口”与“集群通信端口”

很多管理员在配置防火墙时，习惯性地只开放数据库的业务端口（如 5432），而忽略了 Clusterware 内部组件之间的通信端口。

金仓 Clusterware 是一个去中心化的系统，它依赖于 Corosync 和 Pacemaker 两个核心组件协同工作[S#]。Corosync 负责集群成员管理和通信，Pacemaker 负责资源管理。这两个组件之间、以及各个节点上的组件之间，需要频繁交换心跳信息和状态数据。

<strong>类比理解</strong>：
如果把数据库实例比作“住户”，那么 Clusterware 就是“物业管理系统”。你只给住户通了水电（业务端口），却切断了物业对讲机（集群通信端口）的信号，物业自然无法管理住户，也无法在紧急情况下（如故障切换）做出反应。

<strong>常见错误配置</strong>：
仅开放 KingbaseES 数据库监听端口，未开放 Corosync 使用的 UDP 5404 端口和 TCP 2224 端口，以及 Pacemaker 使用的 TCP 3121 端口。

<strong>正确做法</strong>：
在配置防火墙（如 firewalld 或 iptables）时，必须确保集群节点间的所有通信端口双向互通。对于金仓 Clusterware，除了数据库端口外，还需确保 Corosync 和 Pacemaker 的通信端口在集群所有节点间可见。

## 误区二：忽视“共享存储投票”的网络隔离

Clusterware 的核心优势之一是防止“脑裂”（Split-Brain）。脑裂是指集群节点间通信中断，导致多个节点同时认为自己是主节点，从而对共享存储进行写入，造成数据损坏。

金仓 Clusterware 通过 Corosync-qdevice 进程实现分区 quorum 的判定，从而避免脑裂[S#]。这通常需要两块 SAN 设备，一块用于数据存储，另一块专门用于投票存储。

<strong>常见误区</strong>：
管理员认为只要节点间网络通畅即可，忽略了投票存储网络的独立性和安全性。实际上，投票网络与业务网络应当物理或逻辑隔离，以确保在业务网络拥塞或故障时，集群仍能通过投票机制做出正确的仲裁决策。

<strong>技术原理</strong>：
在选举中，赢得选举的分区会形成通信网络，Corosync 会将配置信息广播到整个集群[S#]。如果投票网络不可靠，这种广播和共识机制就会失效，导致集群状态不一致。

<strong>正确配置建议</strong>：
确保投票存储网络的高可用性和低延迟。在配置防火墙时，不要将投票网络的流量与业务流量混合过滤，应为其设立独立的规则链，并监控其连通性。

## 误区三：错误理解“资源管理”的安全上下文

Pacemaker 是 Clusterware 中负责管理外部资源（如 VIP、Filesystem、数据库实例）的核心组件[S#]。管理员通过 crmsh 工具来配置这些资源。

<strong>常见误区</strong>：
许多管理员在配置资源约束时，忽略了资源运行的安全上下文（如用户权限、文件访问权限）。例如，在配置 VIP（虚拟 IP）漂移时，未确保 VIP 切换脚本具有足够的权限，或者未正确配置 SELinux 策略，导致资源在故障切换时启动失败。

<strong>排障案例</strong>：
在实际应用中，若 VIP 无法漂移，应检查备用节点上的 VIP 脚本权限及 SELinux 策略。

<strong>正确做法</strong>：
在配置资源时，明确指定资源运行的用户和权限。对于涉及文件系统挂载的资源，确保挂载点权限正确。同时，检查 SELinux 状态，必要时将其设置为 Permissive 或配置正确的策略。

## 深入分析：Clusterware 通信机制与安全配置

要彻底解决网络安全配置问题，必须理解 Clusterware 的通信机制。

金仓 Clusterware 的部署需要在集群的每个节点上安装[S#]。其通信子系统基于 Corosync，负责各节点间的配置读取和状态通信[S#]。在启动时，必须先启动 Corosync 服务，再拉起 Pacemaker 服务[S#]。

<strong>通信流程</strong>：
1.  <strong>成员管理</strong>：Corosync 负责维护集群成员列表，检测节点故障。
2.  <strong>资源广播</strong>：通过 crmsh 配置的 Pacemaker 资源信息，会通过 Corosync 广播到整个集群[S#]。
3.  <strong>状态同步</strong>：Corosync 还负责运行中各种状态和数据的通信[S#]。

<strong>安全配置关键点</strong>：
-   <strong>防火墙规则</strong>：必须允许 Corosync 和 Pacemaker 的所有通信端口在节点间互通。
-   <strong>NTP 同步</strong>：集群节点间的时间必须严格同步，否则可能导致心跳超时，误判节点故障。
-   <strong>主机名解析</strong>：确保 `/etc/hosts` 文件中配置了所有节点的主机名与 IP 的正确映射，避免 DNS 解析延迟或失败影响通信。

## 实践应用：KingbaseES 中的安全配置与排障

在 KingbaseES 集群环境中，你可以按照以下步骤进行 Clusterware 的网络安全配置与排障。

### 1. 配置防火墙规则

确保以下端口在集群所有节点间开放：
-   Corosync UDP 5404
-   Corosync TCP 2224
-   Pacemaker TCP 3121

<strong>示例命令</strong>：
```bash
# 以 firewalld 为例
firewall-cmd --permanent --add-port=5404/udp
firewall-cmd --permanent --add-port=2224/tcp
firewall-cmd --permanent --add-port=3121/tcp
firewall-cmd --reload
```

### 2. 验证集群通信

使用 `crm_mon` 命令检查集群资源状态，确认所有资源均被正确识别[S#]。如果资源状态异常，检查 Corosync 日志（通常位于 `/var/log/cluster/corosync.log`）和 Pacemaker 日志（`/var/log/pacemaker.log`）。

### 3. 处理故障切换中的网络问题

在故障切换演练中，如果 VIP 无法漂移，请按以下步骤排查：
1.  检查备用节点上的 VIP 脚本权限。
2.  检查 SELinux 状态和策略。
3.  检查节点间时间同步（NTP）。
4.  检查 `/etc/hosts` 文件配置。

### 4. 利用脱管资源方式进行维护

在进行计划内停机维护（如补丁升级）时，建议使用脱管资源方式[S#]。通过执行 `crm_attribute --name maintenance-mode --update true` 命令，可以暂停资源管理，避免在维护过程中发生不必要的故障切换。

<strong>注意</strong>：
在维护完成后，务必通过 `crm_mon` 确认全部资源状态被正确识别，并重新管控资源[S#]。

## 结语

金仓 Clusterware 的网络安全配置并非简单的端口开放，而是涉及通信机制、存储隔离、资源权限等多方面的系统工程。只有深入理解其原理，才能避免常见误区，确保集群的高可用性和数据安全性。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
