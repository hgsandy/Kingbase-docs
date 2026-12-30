# 金仓数据库 Clusterware 部署常见报错与排障指南

在构建高可用数据库集群时，你是否遇到过这样的困惑：明明各个节点的硬件配置都达标了，网络也是通的，但一旦启动 Clusterware，系统就报出各种晦涩的错误，导致整个集群无法拉起？这种“明明看起来没问题，实际上就是跑不起来”的现象，往往让运维人员在深夜里对着满屏的日志无从下手。

更令人头疼的是，有时候服务虽然启动了，但在进行故障切换演练时，才发现资源并没有按照预期转移，或者在滚动升级补丁时，因为一个配置参数的微小差异，导致部分节点长时间处于“Standby”状态无法恢复。这些部署阶段的“绊脚石”，不仅延长了项目交付周期，更让原本应该保障业务连续性的集群架构变得脆弱。今天，我们就深入金仓 Clusterware 的底层逻辑，梳理部署中常见的报错场景，并提供一套系统化的排障指南。

## 一、 从“起不来”到“转不动”：部署中的典型痛点

在 KingbaseES Clusterware 的部署实践中，我们常遇到两类核心问题：一是“启动失败”，即集群服务在初始化阶段就报错终止；二是“运行异常”，即服务看似正常运行，但在纳管数据库实例或执行资源切换时出现逻辑错误。

在实际部署实践中，常见的问题包括 Corosync 通信子系统的配置冲突。由于未正确配置多播地址，导致节点间无法建立心跳连接，Pacemaker 服务随之无法启动。这类问题通常隐藏在系统日志深处，如果没有清晰的排查路径，排查时间往往较长。

## 二、 核心组件解析：Clusterware 是如何工作的？

要解决报错，首先得理解报错背后的原理。KingbaseES Clusterware 并不是一个简单的数据库启动脚本，它是一个由多个组件协同工作的复杂系统。

你可以把 Clusterware 想象成一个“交通指挥中心”。其中，<strong>Corosync</strong> 是负责通信的“对讲机系统”，它确保集群中的每个节点都能听到彼此的“心跳”；<strong>Pacemaker</strong> 则是负责调度的“交通交警”，它决定哪个节点应该运行数据库 VIP，哪个节点应该挂载文件系统；而 <strong>crmsh</strong> 就是管理员手中的“控制终端”，用于向交警下达指令。

在 KingbaseES RAC 架构中，这三者缺一不可。Corosync 负责广播配置信息和状态数据，防止“脑裂”（即集群分裂成两个独立部分，导致数据不一致）；Pacemaker 则根据预设的规则，管理 VIP、文件系统以及 KingbaseES 数据库实例等资源。

<strong>在金仓 Clusterware 的典型实现方案中</strong>，其集成的 Pacemaker 组件采用分布式设计。这意味着资源管理器在集群节点间进行主备选举，确保集群管理功能的可用性，即使集群规模扩大，每个节点只需处理局部通信，从而保证了在高并发、高负载场景下的高吞吐能力。通过多节点冗余部署，有效降低单点故障风险，也解释了为什么在部署时需要确保每个节点都正确安装并启动这些组件。

## 三、 深入原理：为什么会出现这些报错？

理解了组件分工，我们就能从原理层面分析常见的报错原因。大多数部署报错，归根结底是<strong>通信、权限、状态</strong>这三个维度的异常。

### 1. 通信故障：Corosync 与 qdevice

Corosync 是 Clusterware 的通信基石。在部署时，必须确保 `corosync.conf` 配置正确，特别是多播地址和端口。如果防火墙拦截了 Corosync 默认使用的端口（如 5404/5405 等，具体视配置而定），节点间就无法达成共识。

此外，<strong>Corosync-qdevice</strong> 进程至关重要。作为 Corosync 的扩展组件，它基于投票存储进行选举，实现分区 quorum（法定人数）的判定。在 quorum 配置下，如果 qdevice 配置错误或网络不通，可能导致集群无法达成法定人数，从而导致整个集群挂起或拒绝服务。

### 2. 权限与依赖：Pacemaker 与资源代理

Pacemaker 管理的资源（如 VIP、文件系统、数据库实例）需要特定的系统权限。如果安装脚本 `rootDeployClusterware.sh` 执行不彻底，或者用户权限配置错误，Pacemaker 将无法拉起资源。

例如，在部署 KingbaseES RAC 时，如果数据库安装目录权限不对，Pacemaker 尝试挂载或启动数据库时会报“Permission denied”。这类错误通常出现在集群安装目录或数据库目录下，日志中会明确指向集群资源代理（Resource Agents）的执行失败。

### 3. 状态不一致：crmsh 配置与集群状态

管理员通过 `crmsh` 配置的资源规则，必须与集群当前的状态一致。如果手动修改了配置文件但未通过 `crm configure load` 同步，或者在升级补丁后未重新加载配置，集群就会处于“配置与运行时状态不匹配”的混乱中，导致资源漂移或无法启动。

## 四、 实战排障：金仓 Clusterware 部署与运维最佳实践

基于上述原理，我们整理了一套从部署到运维的标准化排障流程。在实际项目中，遵循以下步骤可以有效解决常见的 Clusterware 部署问题。

### 1. 部署阶段：确保环境与组件就绪

在开始安装前，请确认以下基础条件：

*   <strong>网络互通</strong>：确保所有节点间可以通过 SSH 无密码互信，且防火墙已开放 Corosync 和 Pacemaker 所需端口。
*   <strong>共享存储</strong>：KingbaseES RAC 依赖共享存储。通常建议配置独立的投票存储（Quorum Device），可以是独立的磁盘、网络投票设备或共享存储分区，具体需根据部署架构和官方文档要求配置。确保所有节点都能正确挂载这些文件系统。
*   <strong>组件安装</strong>：使用 `root` 用户执行安装脚本 `rootDeployClusterware.sh` 后，务必检查集群安装目录下的组件是否完整装载。

> <strong>以金仓数据库为例</strong>，在 KingbaseES RAC 模式下安装时，系统会自动处理大部分依赖。但管理员仍需通过 `crm_mon` 命令确认所有资源状态被正确识别，这是部署成功的“金标准”。

### 2. 常见报错与解决方案

#### 场景一：集群服务无法启动（Corosync/Pacemaker 报错）

<strong>现象</strong>：执行 `systemctl start corosync` 或 `pacemaker` 时报错，日志提示“Token lost”或“Quorum lost”。

<strong>排查步骤</strong>：
1.  <strong>检查 Corosync 配置</strong>：查看 `/etc/corosync/corosync.conf`，确认多播地址（mcastaddr）和端口（mcastport）在所有节点上完全一致。
2.  <strong>检查 qdevice 状态</strong>：执行 `corosync-qdevice-tool status`，确认 qdevice 是否在线并与集群节点通信正常。
3.  <strong>验证网络</strong>：使用 `nc -vz <其他节点IP> <端口>` 测试节点间端口连通性。

#### 场景二：数据库实例无法纳管或启动

<strong>现象</strong>：Pacemaker 状态显示资源为 `stopped` 或 `failed`，日志提示“Connection refused”或“Permission denied”。

<strong>排查步骤</strong>：
1.  <strong>检查数据库服务</strong>：手动在非集群环境下启动 KingbaseES，确认数据库本身运行正常。
2.  <strong>检查资源代理权限</strong>：查看 `/var/log/messages` 或 `journalctl -u pacemaker`，确认 Pacemaker 是否有权限访问数据库安装目录和数据目录。
3.  <strong>验证配置文件</strong>：检查 `kingbase.conf` 中的 `listen_addresses` 是否包含集群 VIP 或节点 IP。

#### 场景三：滚动升级或补丁部署中的资源漂移

<strong>现象</strong>：在对集群进行滚动升级时，某个节点的资源未自动迁移，或升级后集群状态异常。

<strong>最佳实践</strong>：
1.  <strong>设置维护模式</strong>：在执行升级前，建议先通过 `crm_attribute --name maintenance-mode --update true` 设置集群为维护模式，避免不必要的资源迁移干扰。
2.  <strong>滚动升级步骤</strong>：
    *   将目标节点设为 Standby：`crm_standby --node <节点名> -v on`
    *   确认资源已迁移到其他节点。
    *   停止该节点的 Clusterware 服务：`/etc/init.d/pacemaker stop` 等。
    *   完成补丁升级。
    *   启动服务并验证：`crm_verify --live-check`
    *   清除 Standby 状态：`crm_standby --node <节点名> -v off`
3.  <strong>注意版本兼容性</strong>：根据官方规范，跨版本升级或涉及通讯协议变更时，不支持简单的滚动升级，需申请停机时间使用“脱管资源”方式升级。

## 五、 智能运维：利用 KEMCC 提升排障效率

对于大规模集群，手动排查日志效率低下。金仓提供了 <strong>KEMCC（Kingbase Enterprise Manager Cloud Control）</strong> 企业级统一管控平台，将集群状态可视化。

通过 KEMCC，你可以实时监控 Corosync 的心跳状态、Pacemaker 的资源分布以及数据库实例的健康度。当发生异常时，KEMCC 会提供明确的告警信息，帮助运维人员快速定位是网络问题、配置问题还是资源争用问题。

> <strong>在 KingbaseES 运维中</strong>，建议结合 KES OPS 和 KEMCC 构建智能运维体系。通过性能监控和慢 SQL 分析，不仅能解决集群层面的故障，还能优化数据库本身的运行效率，实现从“被动救火”到“主动预防”的转变。

## 结语

金仓 Clusterware 的部署与排障，本质上是对通信机制、权限管理和状态一致性的精细化掌控。理解 Corosync 与 Pacemaker 的协作原理，遵循标准的部署与升级流程，并利用智能运维工具辅助诊断，是保障高可用集群稳定运行的关键。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
