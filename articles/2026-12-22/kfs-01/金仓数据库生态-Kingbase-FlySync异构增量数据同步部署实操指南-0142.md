# 金仓数据库生态｜Kingbase FlySync异构增量数据同步部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3f22b180-d13e-4963-ac42-eb85df6dc36e.webp)

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）是面向异构数据平台间实现实时、增量数据同步的独立软件，不承载业务数据存储与查询。本文档旨在为已采购KFS的DBA和运维工程师提供一份标准的部署实操指南，涵盖从环境准备、安装部署、关键配置到链路验证的完整流程。通过基于物理日志解析技术和加密跟踪文件（KUFL）的端到端传输机制，确保异构数据源之间的事务完整性、一致性以及高可靠性。

## 1. 操作目标与适用环境

本实操指南的核心目标是帮助用户快速完成KFS的部署，建立稳定的异构数据同步链路。

<strong>适用环境说明：</strong>
- <strong>源端与目标端异构</strong>：源端与目标端为多种主流数据库及数据源（如关系型数据库、开源数据库、云数据库等），需实现增量数据的实时同步。
- <strong>拓扑结构</strong>：支持一对一、一对多、多对一及级联等多种拓扑结构，具体选择需根据业务数据流向决定。
- <strong>性能预期</strong>：在标准配置下，同步进程对源系统的CPU占用率应控制在 <strong>5%以内</strong>，极限同步性能支持单个数据源日增归档量 <strong>≤5TB</strong>。

## 2. 环境准备

在正式安装前，必须确保源端和目标端的数据库环境满足KFS的运行要求。

### 2.1 系统依赖与前置检查

1.  <strong>源端数据库配置</strong>：
    -   确保源端数据库已开启归档模式（Archive Log Mode），以便KFS能够解析物理日志。
    -   创建专用的同步用户，并赋予其读取归档日志或特定系统视图的权限。
2.  <strong>目标端数据库配置</strong>：
    -   确保目标端数据库已创建，并具备DDL/DML操作权限，以便KFS进行数据加载。
    -   检查目标端网络连通性，确保能接收来自KFS Agent的数据写入。
3.  <strong>网络端口预留</strong>：
    -   <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于加密跟踪文件的传输。
    -   <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
    -   确保防火墙已开放上述端口，且源端与目标端之间网络延迟较低。

⚠️ <strong>警告</strong>：请勿在生产环境直接删除同步数据表或修改源端核心配置，以免导致同步链路断裂或数据丢失。

### 2.2 资源评估

-   <strong>CPU资源</strong>：KFS通过高效日志解析技术，确保同步进程对源端业务的CPU占用率 <strong><5%</strong>，避免影响主业务性能。
-   <strong>数据规模</strong>：评估源端日增量数据规模。若单源日增量超过5TB，建议拆分数据源或优化同步规则，以确保同步稳定性。

## 3. 安装部署

KFS的安装部署基于命令行工具 `fspm`，请确保在安装用户（如 `root` 或专用用户）下执行以下操作。

### 步骤1：解压与初始化

将KFS安装包解压至指定目录，并初始化配置文件。

```bash
# 解压安装包
tar -zxvf KingbaseFlySync-Vxxx-RHEL7-x86_64.tar.gz

# 进入安装目录
cd <install-directory>

# 初始化配置文件 flysync.ini
# 注意：具体参数配置将在下一步详细说明
```

<strong>预期结果</strong>：解压目录下生成 `flysync.ini` 配置文件及必要的脚本文件。

### 步骤2：安装同步代理（Agent）

使用 `fspm` 工具进行安装验证与部署。

```bash
# 1. 校验配置文件
fspm validate

# 2. 执行安装
fspm install

# 3. 复制许可证文件
# 将 license.dat 复制到安装目录
cp /path/to/license.dat <install-directory>/
```

<strong>预期结果</strong>：`fspm validate` 输出校验通过信息；`fspm install` 成功安装KFS服务组件。

### 步骤3：启动服务

启动KFS核心服务，并检查服务状态。

```bash
# 启动 replicator 服务
replicator start

# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
-   执行 `fsrepctl services` 后，应看到关键服务的 `state` 为 <strong>ONLINE</strong>。
-   若状态为 `OFFLINE` 或 `ERROR`，请检查 `flysync.ini` 配置及网络连接。

## 4. 关键配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中，需根据源端和目标端的实际环境进行修改。

### 4.1 配置文件解析

在 `<install-directory>/flysync.ini` 中，主要配置以下部分：

1.  <strong>[defaults] 段</strong>：
    -   `install-directory`：KFS安装路径。
    -   `rmi-port`：RMI通信端口，默认 <strong>11000</strong>。
    -   `repl_ha_cluster_mode`：是否启用HA集群模式，默认 `true`。

2.  <strong>源端/目标端连接配置</strong>：
    -   `replication-host`：源端或目标端数据库IP。
    -   `replication-port`：数据库端口（如MySQL默认3306，KingbaseES默认54321）。
    -   `replication-user` / `replication-password`：同步专用账号及密码。

3.  <strong>KUFL传输配置</strong>：
    -   `kufl-port`：KUFL文件传输端口，默认 <strong>3112</strong>。
    -   `datasource-type`：数据源类型（如 `mysql`, `kingbase` 等）。

### 4.2 配置示例

以下为一个典型的异构同步配置片段（源端MySQL，目标端KingbaseES）：

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

💡 <strong>建议</strong>：修改配置前务必备份原 `flysync.ini` 文件。若涉及HA集群配置，请确保 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 中的节点列表与 `config.properties` 中的 `nodeLists` 保持一致，且成员集合完全一致。

## 5. 验证测试

部署完成后，需通过以下步骤验证同步链路的可用性与数据一致性。

### 验证1：服务状态检查

确保所有KFS组件运行正常。

```bash
# 检查服务状态
fsrepctl services

# 等待特定服务上线（可选）
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：
-   所有服务的 `state` 显示为 <strong>ONLINE</strong>。
-   无 `ERROR` 状态的服务。

### 验证2：链路连通性与延迟测试

启动同步任务，观察KUFL文件的生成与传输情况。

1.  <strong>启动同步任务</strong>：在管控平台或通过命令行启动同步作业。
2.  <strong>观察KUFL传输</strong>：检查源端是否生成KUFL文件，以及目标端是否成功接收。
3.  <strong>延迟监控</strong>：
    -   企业版最小数据同步延迟预期为 <strong>50ms</strong>。
    -   在标准网络环境下，大数据量同步应达到 <strong>亚秒级</strong> 响应。

<strong>预期结果</strong>：
-   目标端数据库中出现源端的增量数据。
-   同步延迟在预期范围内，无大量堆积。

### 验证3：数据一致性校验

KFS支持自动数据校验，确保源端与目标端数据一致。

```bash
# 查看同步状态与校验结果
fsrepctl status
```

<strong>预期结果</strong>：
-   同步状态显示 <strong>ONLINE</strong>。
-   校验结果显示数据一致，无差异报告。若存在差异，KFS提供具体的数据差异信息及修复手段。

## 6. 常见问题 (FAQ)

### Q：KUFL文件传输中断如何处理？
A：KFS支持断点续传机制。若同步过程中节点故障或网络中断，重启同步任务后，KFS会自动从断点处恢复传输，无需全量重传，保证事务完整性和一致性。

### Q：同步延迟过高（超过50ms）如何排查？
A：首先检查网络带宽是否充足，其次检查源端数据库的归档生成速度是否跟得上业务写入速度。同时，确认源端CPU占用率是否超过5%，若过高需优化同步规则或增加资源。

### Q：异构数据类型转换失败怎么办？
A：检查 `flysync.ini` 中的类型映射配置，确保源端数据类型在目标端有对应的兼容类型。若为复杂类型转换，建议联系厂商确认具体版本的兼容性。

### Q：如何查看同步过程中的错误日志？
A：定位KFS安装目录下的 `log` 文件夹，查看 `fsrepsvc.log`、`failure_record_file.log` 或 `replicator-user.log` 文件，根据日志中的错误码进行排查。

### Q：单源日增量超过5TB是否支持？
A：KFS的极限同步性能为单个数据源日增归档量 <strong>≤5TB</strong>。若超出此范围，建议拆分数据源、优化同步规则或联系厂商进行性能调优。

## 7. 最佳实践

-   <strong>拓扑选择</strong>：根据业务场景选择一对一、一对多或级联拓扑。避免单点过载，确保同步链路的负载均衡。
-   <strong>资源监控</strong>：定期监控源端CPU占用率，确保同步进程对业务主库的影响控制在 <strong>5%以内</strong>。
-   <strong>定期校验</strong>：启用KFS的自动数据校验功能，定期比对源端与目标端数据差异，及时发现并修复数据不一致问题。
-   <strong>备份策略</strong>：在大规模同步或配置变更前，对目标端进行全量备份，防止配置错误导致数据污染。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
