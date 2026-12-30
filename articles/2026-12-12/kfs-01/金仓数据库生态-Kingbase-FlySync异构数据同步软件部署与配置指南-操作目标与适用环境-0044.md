# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置指南｜操作目标与适用环境

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师完成<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>管理控制平台（KFSMC）及后端同步程序的部署。通过本指南，您将掌握从环境检查、组件安装、HA高可用配置到最终验证的全流程操作。KFS作为独立的数据集成平台，其前端通过Web UI进行管理，后端负责异构数据源的实时同步。正确配置端口与节点是确保同步链路稳定运行的基础。

## 操作目标与适用环境

本指南适用于已采购KFS的DBA和系统运维工程师。核心目标包括：
1. 完成KFSMC管理平台的初始安装与启动。
2. 配置后端同步程序，支持集中部署与分离部署模式。
3. 掌握HA（高可用）模式下的特殊端口与节点配置规范。
4. 验证管理平台连通性及同步链路状态。

适用环境为Linux操作系统，需确保目标服务器已安装Java运行环境，且源端与目标端数据库的网络策略已开放相关通信端口。

## 环境准备

在开始安装前，必须完成以下前置检查，以避免后续部署中的端口冲突或服务中断。

<strong>1. 系统与环境检查</strong>
确认目标服务器操作系统版本符合兼容性要求，并安装JDK。检查防火墙及安全组策略，确保以下关键端口在服务器间互通：
- <strong>管控平台端口</strong>：8089（默认）
- <strong>服务中心端口</strong>：8090（默认）
- <strong>比对服务端口</strong>：8091（默认）
- <strong>后端RMI端口</strong>：11000（默认）
- <strong>后端KUFL端口</strong>：3112（默认）

<strong>2. 数据库前置条件</strong>
确保源端数据库已开启CDC（变更数据捕获）所需的日志模式。具体配置需参考对应数据库产品的官方文档，KFS仅负责读取这些日志。

<strong>3. 端口规划警告</strong>
⚠️ <strong>注意</strong>：严禁将 `8088`、`8080` 或 `8081` 误认为是KFS的通用默认端口。`8081` 仅在HA部署的特定配置示例中出现，若环境中存在端口冲突，请务必使用自定义端口。

## 安装部署

KFS的部署分为管理平台（KFSMC）与后端同步程序两部分。

### 3.1 管理平台 (KFSMC) 部署

管理平台是KFS的Web前端，用于节点管理和任务监控。

1.  <strong>解压安装包</strong>：将KFS安装包解压至目标目录。
2.  <strong>启动服务</strong>：执行管理平台启动脚本。
3.  <strong>预期结果</strong>：控制台输出启动成功日志，Web服务监听在8089端口。

<strong>验证方法</strong>：
在浏览器中访问 `http://<服务器IP>:8089`。若看到登录界面，说明管理平台启动成功。

### 3.2 后端同步程序部署

后端同步程序负责实际的数据抽取、转换和加载。支持两种部署模式：

*   <strong>集中部署</strong>：KFS程序与数据库实例位于同一主机，适用于测试环境或小型生产环境。
*   <strong>分离部署</strong>：KFS程序与数据库实例位于不同主机，适用于大型生产环境，以减轻数据库服务器负载。

<strong>配置步骤</strong>：
1.  在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
2.  配置 `[defaults]` 段，指定 `install-directory` 和 `profile-script`。
3.  配置数据源段（如 `[mysql_master]` 或 `[kes_slave]`），指定 `role`、`master`、`replication-host`、`replication-port` 等关键参数。

<strong>验证方法</strong>：
执行命令 `fspm validate` 校验配置文件的语法正确性。若无报错，则配置格式合法。

## 配置步骤

### 4.1 节点管理配置

登录KFSMC前端界面，进入“部署管理-节点管理”模块。

1.  <strong>添加节点</strong>：点击“添加”，输入后端同步程序的IP地址和对应的RMI端口（默认11000）。
2.  <strong>配置参数</strong>：确保节点名称唯一，且网络可达。
3.  <strong>保存并注册</strong>：保存配置后，节点状态应显示为“在线”或“注册成功”。

<strong>关键信息</strong>：节点注册是同步任务执行的前提，确保节点IP与 `flysync.ini` 中配置的 `replication-host` 一致。

### 4.2 HA（高可用）部署特殊配置

若需部署HA模式，需额外配置 `config.properties` 文件。此文件位于HA包的 `conf` 目录下。

<strong>配置要点</strong>：
1.  <strong>节点地址格式</strong>：HA节点地址格式为 `IP:端口::优先级`。
2.  <strong>端口规范</strong>：
    -   `config.properties` 中的 `nodeId` 和 `nodeLists` 需包含集群内所有节点的地址。
    -   示例中使用的端口 `8081` 仅为特定HA场景下的示例值，<strong>非通用默认值</strong>。实际部署中，请根据环境规划自定义端口，并确保与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 保持一致。
3.  <strong>集群成员一致性</strong>：
    -   `repl_ha_local_cluster_server_lists`（目标端集群）与 `repl_ha_master_cluster_server_lists`（源端集群）必须分别列出各自集群的成员。
    -   <strong>严禁</strong>将源端和目标端机器混入同一个 `local` 列表中。
    -   未达半数节点在线时，HA不会进行选主切换。

<strong>⚠️ 警告</strong>：HA配置错误可能导致脑裂或服务中断。请务必核对节点数量与在线状态，确保配置文件中各集群成员集合完全一致。

## 验证测试

部署完成后，需进行以下验证以确保系统正常运行。

### 5.1 管理平台连通性验证

1.  登录KFSMC，进入“节点管理”列表。
2.  检查所有已注册的KFS后端节点状态。
3.  <strong>预期结果</strong>：节点状态显示为“在线”或 `state: ONLINE`。若显示“离线”，请检查后端程序是否启动及防火墙端口（11000/3112）是否通畅。

### 5.2 同步链路验证

1.  在管理平台创建同步任务，选择少量数据进行测试同步。
2.  启动任务，观察任务监控页面。
3.  <strong>预期结果</strong>：
    -   任务状态显示“运行中”。
    -   后端日志（`fsrepsvc.log` 或 `replicator-user.log`）中无ERROR级别报错。
    -   目标端数据库数据出现实时增量更新。

<strong>关键验证命令</strong>：
使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态，确认输出中包含 `state: ONLINE`。

## 常见问题

### Q: 前端页面无法访问？
A: 检查服务器防火墙是否放行8089和8090端口；确认KFSMC服务进程是否存活；检查浏览器是否支持当前Web UI版本。

### Q: 节点显示“离线”或无法连接？
A: 检查后端同步程序是否启动；检查RMI端口（11000）及KUFL端口（3112）是否通畅；检查 `config.properties` 中IP配置是否正确，确保节点IP与注册时一致。

### Q: HA部署中端口冲突如何处理？
A: 确认是否误用了8088或8080等非标准默认端口；检查HA配置中节点地址格式是否符合 `IP:端口::优先级` 规范；确保 `config.properties` 与 `flysync.ini` 中的HA集群列表端口一致。

### Q: 同步任务启动失败？
A: 检查源端数据库CDC日志是否开启；检查目标端表结构是否与源端一致；检查同步账号权限是否足够。

### Q: 如何区分集中部署与分离部署的配置差异？
A: 核心差异在于 `flysync.ini` 中 `replication-host` 指向本机还是远程DB IP；分离部署需额外配置网络策略以允许KFS服务器访问数据库服务器。

## 最佳实践

💡 <strong>建议</strong>：
1.  <strong>端口规划</strong>：建议自定义非默认端口以避免冲突，特别是在多实例部署或与其他Web服务共存时。
2.  <strong>权限最小化</strong>：KFS同步账号仅授予必要的CDC读取及目标端写入权限，避免使用超级用户。
3.  <strong>监控告警</strong>：结合监控系统对KFSMC及后端进程的端口监听状态进行监控，确保服务可用性。
4.  <strong>配置备份</strong>：定期备份 `flysync.ini` 和 `config.properties`，以便在故障时快速恢复。

通过以上步骤，您可以完成KFS管理平台的部署与验证，确保数据同步链路的稳定运行。具体版本兼容性建议向厂商确认，以确保最佳实践。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
