# 金仓数据库｜KingbaseES RAC 集群迁移：从 Clusterware 到 Clusterware 的完整步骤

在大型金融机构的核心业务系统演进中，数据库集群的平滑迁移往往比单机替换更为复杂。某省级农信社在推进核心账务系统国产化替代时，面临着一个棘手的技术挑战：其现有的 KingbaseES RAC 集群基于较旧版本的 Kingbase Clusterware 构建，随着业务量的激增，旧版集群在节点通信效率和资源调度上逐渐显露瓶颈。

为了在不中断业务的前提下完成底层集群架构的升级，该机构决定将现有的 Kingbase Clusterware 环境迁移至最新版本的 Kingbase Clusterware。这并非简单的数据库软件升级，而是一次涉及高可用架构、共享存储依赖以及集群通信机制的全面重构。对于正在规划类似高可用集群迁移的技术决策者而言，理解从旧版 Clusterware 到新版 Clusterware 的迁移路径，是确保业务连续性的关键。

## 替代背景：为何要迁移 Clusterware 环境

此次迁移的触发点源于性能瓶颈与运维复杂度的双重压力。原有的 KingbaseES RAC 集群虽然稳定运行多年，但随着数据量的增长，旧版 Clusterware 在节点间状态同步时的开销逐渐变大。特别是在高峰时段，节点间的通信延迟影响了事务处理的响应速度。

此外，旧版集群依赖的部署工具链已经不再维护。例如，早期的集群图形化部署工具 DeployTools 已被移除，取而代之的是更现代化的 KStudio 工具。继续使用旧版 Clusterware 意味着运维团队需要维护一套即将淘汰的技术栈，这不仅增加了人力成本，也带来了潜在的安全合规风险。

因此，该机构决定实施一次“静默”的集群底层升级。目标是将 KingbaseES RAC 数据库及其依赖的 Kingbase Clusterware 组件，从旧版本平滑迁移至最新稳定版。这要求迁移过程必须实现“零数据丢失”和“最小化业务中断”，对迁移方案的严谨性提出了极高要求。

## 评估选型：为什么选择 Kingbase Clusterware 原生升级路径

在评估迁移方案时，技术团队主要考量了两种路径：一是“卸载重装”，即搭建全新的集群环境并迁移数据；二是“原地升级”，即在现有集群节点上直接升级 Clusterware 组件。

经过对比，原地升级被确认为更优选择。首先，Kingbase Clusterware 提供了完善的滚动升级机制，允许在不中断集群服务的情况下，逐节点进行组件升级。其次，KingbaseES RAC 架构紧密依赖共享存储（SAN）和投票机制，原地升级可以最大限度地保留现有的网络拓扑和存储配置，减少因架构变更带来的潜在风险。

选型过程中，团队特别关注了 Kingbase Clusterware 的核心组件兼容性。新版 Clusterware 依赖于 Corosync 进行节点间的通信与选举，通过 Pacemaker 管理外部资源。评估确认，新版 Clusterware 能够无缝接管旧版的资源管理配置，无需重新定义复杂的资源约束规则。

最终，团队选择了基于 Kingbase Clusterware 原生的滚动升级方案。该方案利用 `crmsh` 工具链进行资源管理，确保在升级过程中，VIP、文件系统以及数据库实例等资源能够自动且正确地转移到未升级的节点上，从而实现业务层面的无感知迁移。

## 替代路径：Clusterware 迁移的完整步骤

迁移实施分为准备、脱管升级、验证三个主要阶段。整个过程严格遵循“先备后主、逐节点滚动”的原则。

### 1. 迁移前准备与备份

在启动迁移前，必须对集群配置和数据进行完整备份。

*   <strong>备份集群配置</strong>：使用 `crm_config` 或相关工具导出当前的 Pacemaker 配置信息。
*   <strong>备份数据库数据</strong>：虽然 Clusterware 升级不直接操作数据文件，但为防止意外，需对 KingbaseES 数据目录进行快照或逻辑备份。
*   <strong>检查依赖环境</strong>：确认所有节点的操作系统版本、内核参数以及共享存储连接状态正常。

### 2. 进入维护模式

为了确保升级期间没有资源漂移或事务冲突，首先将集群进入维护模式。

执行以下命令将集群置为维护状态：
```synopsis
crm_attribute --name maintenance-mode --update true
```
此时，Pacemaker 将暂停自动的资源故障转移和迁移操作，所有资源保持当前运行状态，为后续操作提供稳定环境。

### 3. 滚动升级 Clusterware 组件

这是迁移的核心环节，采用逐节点升级的方式，确保集群始终有部分节点在线提供服务。

<strong>步骤 A：选择待升级节点并设置为 Standby</strong>

假设集群有三个节点，首先选择节点 1 进行升级。通过以下命令将其标记为备用状态，迫使资源迁移到其他节点：
```synopsis
crm_standby --node 节点1 -v on
```
通过 `crm_mon` 命令确认所有 VIP 和数据库实例资源已成功转移到节点 2 和节点 3。

<strong>步骤 B：停止旧版 Clusterware 服务</strong>

在节点 1 上，依次停止 Corosync 和 Pacemaker 服务：
```synopsis
/etc/init.d/pacemaker stop
/etc/init.d/corosync-qdevice stop
/etc/init.d/corosync stop
```

<strong>步骤 C：执行软件升级</strong>

将新版 Kingbase Clusterware 的安装包解压至指定目录（如 `/opt/KingbaseHA`），并执行安装脚本。注意，Kingbase Clusterware 的绿色版通常包含 `cluster_install.sh` 等核心脚本，需确保所有节点上的文件权限正确（`chown -R kingbase:kingbase`）。

<strong>步骤 D：启动新版 Clusterware 服务</strong>

安装完成后，在节点 1 上启动新版本的集群服务：
```synopsis
/etc/init.d/corosync start
/etc/init.d/corosync-qdevice start
/etc/init.d/pacemaker start
```

<strong>步骤 E：验证与恢复节点</strong>

启动后，使用 `crm_verify --live-check` 验证配置无错误。确认无误后，清除节点 1 的 Standby 状态，使其重新加入集群管理：
```synopsis
crm_standby --node 节点1 -v off
```
此时，资源可能会根据策略自动迁回节点 1，或者保持在其他节点，视负载策略而定。

<strong>步骤 F：重复操作</strong>

对节点 2 和节点 3 重复上述 B 至 E 的步骤，完成所有节点的升级。

### 4. 退出维护模式与最终验证

所有节点升级完成后，退出维护模式，恢复集群的自动故障转移能力：
```synopsis
crm_attribute --name maintenance-mode --update false
```
最后，通过 `crm_mon` 全面检查所有资源的状态，确保数据库实例、VIP 等均在预期节点上正常运行，且集群通信无延迟。

## 风险与应对：迁移过程中的关键挑战

在 Clusterware 升级过程中，最大的风险在于“脑裂”和数据不一致。

<strong>风险点 1：投票机制失效导致脑裂</strong>

Kingbase Clusterware 依赖 Corosync-qdevice 进行分区 Quorum 判定。如果在升级过程中，qdevice 服务未能正确启动，可能导致集群无法达成共识，进而引发脑裂。

<strong>应对措施</strong>：在升级每个节点的 Corosync 服务前，必须确认 qdevice 的配置参数（如 `corosync.conf`）在新版本中依然兼容。升级后，优先启动 qdevice 服务，再启动 Corosync，确保选举机制正常。

<strong>风险点 2：资源迁移失败导致业务中断</strong>

如果在将节点设为 Standby 后，资源未能成功迁移到剩余节点，强行升级将导致业务中断。

<strong>应对措施</strong>：在设置 Standby 后，必须通过 `crm_mon` 实时监控资源状态。如果发现资源停留在待升级节点且无法迁移，应立即撤销 Standby 设置，排查网络或权限问题，严禁在资源未迁移完成时停止服务。

<strong>风险点 3：配置不兼容</strong>

旧版的 Pacemaker 资源配置可能包含新版不支持的参数或约束。

<strong>应对措施</strong>：在升级前，仔细审查 `crmsh` 导出的配置清单。对于不确定的参数，建议在测试环境中先行验证。升级后，使用 `crm_verify` 进行严格校验，及时发现并修正配置错误。

## 替代效果：迁移后的量化验证

迁移完成后，通过以下指标验证了替代效果：

1.  <strong>业务连续性</strong>：整个迁移过程采用滚动升级，业务系统仅在节点切换 Standby 时有毫秒级的连接抖动，未发生任何事务回滚或数据丢失，实现了真正的平滑迁移。
2.  <strong>运维效率提升</strong>：新版 Clusterware 配合 KStudio 工具，使得集群状态监控和资源管理更加可视化。相比旧版，配置下发和故障排查时间显著缩短。
3.  <strong>通信性能优化</strong>：新版 Corosync 通信机制在节点间状态同步上的开销降低，集群在高并发事务处理下的响应时间有所提升，有效缓解了原有的性能瓶颈。

通过从旧版 Kingbase Clusterware 迁移至最新版本，该机构不仅解决了技术债务问题，还提升了集群的健壮性和可维护性，为后续的业务扩展奠定了坚实基础。

## 结语：给集群迁移规划者的核心建议

对于正在规划 KingbaseES RAC 集群迁移的技术决策者，以下几点建议至关重要：

首先，<strong>务必采用滚动升级策略</strong>。不要尝试同时停机升级所有节点，Kingbase Clusterware 的滚动升级机制是其最大优势，应充分利用这一特性来保障业务连续性。

其次，<strong>重视配置备份与验证</strong>。集群配置远比数据复杂，迁移前导出并测试配置文件的兼容性，迁移后使用官方工具进行严格校验，是避免生产事故的关键。

最后，<strong>关注底层依赖的兼容性</strong>。Clusterware 依赖 Corosync 和 Pacemaker，确保操作系统内核、网络配置以及共享存储驱动与新版 Clusterware 兼容，往往比数据库本身的问题更值得提前排查。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
