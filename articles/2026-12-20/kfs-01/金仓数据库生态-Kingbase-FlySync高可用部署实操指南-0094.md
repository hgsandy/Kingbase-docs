# 金仓数据库生态｜Kingbase FlySync高可用部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e446f60d-7dab-464c-89f4-08c868277e13.webp)

本文档面向已采购[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）的 DBA 和运维工程师，提供 <strong>[KFS 高可用（HA）集群](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/haoverview/haoverview-05)</strong> 的完整部署、配置及验证步骤。通过本指南，您可以掌握基于优先级机制的主备自动切换配置，确保在节点故障时数据同步服务不中断。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作旨在构建一个具备自动故障转移能力的 KFS 同步集群。核心目标是实现 <strong>主节点故障时自动选举新主节点</strong>，保障同步链路连续性。我们将配置至少 2 个物理节点加 1 个虚拟仲裁节点，确保集群满足半数以上节点在线即可选主的硬性约束。

### 1.2 适用版本与环境要求
*   <strong>适用产品</strong>：金仓异构数据同步软件 Kingbase FlySync（KFS）
*   <strong>环境要求</strong>：
    *   操作系统：主流 Linux 发行版（如 CentOS 7/8, RedHat 8 等）。
    *   网络：节点间需保持低延迟通信，<strong>防火墙需放行 RMI 端口、KUFL 端口及 HA 通信端口</strong>。
    *   资源：建议单节点内存不低于 2G，CPU 核心数根据同步数据量评估。

### 1.3 前置检查清单
在执行安装前，请确认以下事项：
1.  <strong>主机名解析</strong>：所有节点需配置 `/etc/hosts`，确保 IP 与主机名双向解析正常。
2.  <strong>端口规划</strong>：确认以下默认端口未被占用：
    *   RMI 端口：`11000`
    *   KUFL 端口：`3112`
    *   HA 通信端口：`8081`（示例值，需在配置中明确）
    *   管控平台：`8089`
    *   服务中心：`8090`
    *   比对服务：`8091`
3.  <strong>用户权限</strong>：使用非 root 用户（如 `kfs`）进行安装，该用户需对安装目录拥有读写权限。

## 2. KFS-HA 集群安装部署

### 2.1 安装包获取与解压
从官方渠道获取高可用安装包，例如 `KingbaseFlySync-V002R002Bxxxx-ha.tar.gz`。

```bash
# 1. 创建安装目录
mkdir -p /opt/kfs/install

# 2. 解压安装包
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz -C /opt/kfs/install/
```

### 2.2 节点初始化与目录规划
KFS 采用分布式的配置管理方式。需在每个节点的安装目录下创建 `flysync.ini` 配置文件。

<strong>⚠️ 警告</strong>：严禁直接修改 `start.sh` 或硬编码环境变量。KFS 配置必须写入 `flysync.ini`，由安装脚本统一加载。

在每个节点执行以下初始化操作：

```bash
# 进入安装目录
cd /opt/kfs/install

# 创建配置文件
touch flysync.ini
```

### 2.3 服务启动与状态检查
安装完成后，需通过 `fspm` 工具进行校验和安装，最后启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装（更新profile脚本）
fspm install

# 3. 复制License文件
cp license.dat /opt/kfs/install/

# 4. 启动Replicator服务
replicator start
```

<strong>预期结果</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，应看到 `state: ONLINE`。

## 3. 高可用配置详解

### 3.1 核心配置文件 `config.properties`
HA 集群的核心配置位于每个节点的 `conf/config.properties` 文件中。此文件仅包含四个关键键值对，用于定义节点身份和集群成员。

```properties
# config.properties 示例
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:-1::0
```

<strong>关键参数说明</strong>：
*   `groupId`：集群唯一标识，同一集群内所有节点必须一致。
*   `nodeId`：格式为 `IP:PORT::PRIORITY`。<strong>数字越大优先级越高</strong>，KFS-HA 将自动选择优先级最高的节点作为主节点。
*   `nodeLists`：列出集群中所有参与选主的节点。
*   `dataPath`：数据持久化路径。

<strong>⚠️ 警告</strong>：
1.  <strong>虚拟节点配置</strong>：若需引入仲裁节点，其 `nodeId` 端口必须写为 `-1`（如 `DB_HOST:-1::0`），该节点仅参与投票，不承载同步任务。
2.  <strong>成员一致性</strong>：`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists`（目标端）或 `repl_ha_master_cluster_server_lists`（源端）保持<strong>完全一致</strong>。不得出现一处 1 台、另一处 2 台的情况。

### 3.2 集群成员与优先级配置
在 `flysync.ini` 中配置 HA 集群信息。源端和目标端的配置段不同，需区分对待。

<strong>源端配置示例 (`flysync.ini`)</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
# 源端HA集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90

[mysql_master]
role=master
master=DB_HOST
# ... 其他同步参数
```

<strong>目标端配置示例 (`flysync.ini`)</strong>：
```ini
[defaults]
# ... defaults 配置同上

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
# 目标端HA集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
# ... 其他同步参数
```

<strong>验证方法</strong>：
检查 `flysync.ini` 中的 `repl_ha_*_cluster_server_lists` 是否包含了 `config.properties` 中 `nodeLists` 列出的所有物理节点。

### 3.3 故障恢复与超时参数调优
KFS 支持自动故障恢复，需配置重试次数和间隔时间。

```ini
[mysql_master]
# 自动恢复最大尝试次数
repl_auto_recovery_max_attempts=30
# 自动恢复延迟间隔（示例值）
repl_auto_recovery_delay_interval=60s
# 自动恢复重置间隔（示例值）
repl_auto_recovery_reset_interval=300s
```

<strong>💡 建议</strong>：
*   `repl_auto_recovery_max_attempts` 默认值为 `30`。
*   `repl_auto_recovery_delay_interval` 默认值为 `60s`。
*   `repl_auto_recovery_reset_interval` 默认值为 `300s`。
*   生产环境中，若网络抖动频繁，可适当增加 `repl_auto_recovery_delay_interval`，避免频繁切换导致同步震荡。

## 4. 验证与测试

### 4.1 集群连通性验证
启动所有节点后，检查服务状态。

```bash
# 在所有节点执行
fsrepctl services
```

<strong>预期结果</strong>：
所有节点的服务状态均应显示为 `state: ONLINE`。若某节点显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

### 4.2 主备切换功能验证
1.  <strong>确认当前主节点</strong>：查看优先级最高的节点（如 `DB_HOST:8081::100`）是否为当前 Master。
2.  <strong>模拟故障</strong>：停止主节点上的 KFS 服务。
    ```bash
    replicator stop
    ```
3.  <strong>观察切换</strong>：在备节点上观察日志或执行状态检查。
    ```bash
    fsrepctl -service replicator status
    ```
4.  <strong>验证结果</strong>：
    *   原备节点应自动提升为 Master。
    *   同步链路应自动恢复，`appliedLastSeqno` 持续增长。
    *   日志中应出现故障转移相关的提示。

<strong>⚠️ 警告</strong>：
HA 切换的前提是<strong>超过半数节点在线</strong>。若集群只有 2 个物理节点，停止 1 个后剩余 1 个，未达到半数，HA 不会选主，同步将暂停。因此，生产环境建议至少部署 2 个物理节点 + 1 个虚拟仲裁节点，或 3 个物理节点。

### 4.3 数据同步链路验证
在主备切换完成后，在源端插入测试数据，确认目标端能实时接收。

```sql
-- 源端执行
INSERT INTO test_table (id, name) VALUES (1, 'ha_test');
```

<strong>预期结果</strong>：
目标端 `test_table` 中应立即出现该记录，证明同步链路在故障转移后依然有效。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查
<strong>Q: 节点启动后状态为 ERROR，如何排查？</strong>
A: 检查 `fsrepsvc.log` 和 `failure_record_file.log`。常见原因包括：
1.  `config.properties` 中的 `nodeId` 或 `nodeLists` 配置错误，导致集群成员识别失败。
2.  防火墙未放行端口 `8081`（HA 通信）、`11000`（RMI）或 `3112`（KUFL）。
3.  节点间时间不同步，导致证书或心跳验证失败。

<strong>Q: 主备切换后，同步延迟突然增大？</strong>
A: 切换瞬间会有短暂的数据追赶。若延迟持续不降，检查源端数据库负载是否过高，或网络带宽是否瓶颈。

### 5.2 生产环境部署建议
<strong>💡 建议</strong>：
1.  <strong>优先级设置</strong>：务必为不同节点设置不同的优先级，避免平票导致切换失败。例如，核心机房节点设为 `100`，灾备节点设为 `90`。
2.  <strong>虚拟节点仲裁</strong>：在偶数节点集群中（如 2 台物理机），务必引入 1 个虚拟仲裁节点，确保选主机制能正常工作。
3.  <strong>日志监控</strong>：配置对 `fsrepsvc.log` 的监控，重点关注 `state: ONLINE/OFFLINE` 的变化及异常堆栈。
4.  <strong>配置备份</strong>：每次修改 `flysync.ini` 或 `config.properties` 后，务必备份原文件，以便快速回滚。

### FAQ

### Q：KFS-HA 集群中，主节点和备节点的角色是如何自动选举的？
A：KFS-HA 基于 `config.properties` 中配置的 `nodeId` 优先级进行选举。<strong>优先级数字越大，越优先成为主节点</strong>。当主节点宕机，剩余节点中优先级最高的将自动提升为主节点。

### Q：如果主节点意外宕机，KFS-HA 多久能检测到并完成切换？
A：检测时间取决于心跳间隔和超时设置，通常在秒级。切换完成时间取决于集群规模和数据量。配置 `repl_auto_recovery_delay_interval` 可影响恢复延迟，默认建议保持 `60s` 或根据网络状况调整。

### Q：配置 `nodeId` 时，IP 地址和端口格式有什么严格要求？
A：格式必须严格为 `IP:PORT::PRIORITY`。例如 `DB_HOST:8081::100`。其中 `PORT` 通常为 `8081`（示例），`PRIORITY` 为整数。若为虚拟仲裁节点，端口必须写为 `-1`。

### Q：KFS 同步服务默认使用的端口有哪些？防火墙需要放行哪些？
A：默认端口包括：RMI `11000`、KUFL `3112`、HA 通信 `8081`、管控平台 `8089`、服务中心 `8090`、比对服务 `8091`。防火墙需放行这些端口，确保节点间及管控端与节点间的通信畅通。

### Q：修改 HA 配置后，是否需要重启所有节点才能生效？
A：是的。HA 配置涉及集群成员和优先级，修改 `config.properties` 或 `flysync.ini` 中的 HA 相关参数后，需要<strong>重启所有相关节点</strong>的服务才能使新配置生效并重新建立集群关系。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
