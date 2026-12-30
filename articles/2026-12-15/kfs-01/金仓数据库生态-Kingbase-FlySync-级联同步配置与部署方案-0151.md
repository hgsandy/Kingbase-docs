# 金仓数据库生态｜Kingbase FlySync 级联同步配置与部署方案

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师在 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 环境中搭建级联同步拓扑。通过本指南，您可以掌握如何将复杂的数据分发需求拆解为多个独立的一对一链路，实现从源端到中间端，再至目标端的分阶段数据同步。该方案特别适用于跨地域数据分发、多中心灾备或需要中间节点进行数据清洗与过滤的场景。

## 1. 操作目标

<strong>级联同步</strong>是KFS支持的一种重要拓扑结构，其核心逻辑是将复杂的“一对多”或“多对多”关系解耦为多个独立的“一对一”数据链路。在级联场景中，数据流向严格遵循“源端 -> 中间端 -> 目标端”的路径。

本操作的目标包括：
1. 明确级联同步中各节点的角色定义：源端负责捕获变更，中间端既作为接收者也作为新的发送者，目标端负责最终落地。
2. 掌握关键配置参数 `property=ha.KVPrefix` 的设置方法，确保链路身份识别的正确性。
3. 验证中间节点的数据同步控制能力，确保可根据业务需求独立控制中间端数据的同步状态。

## 2. 环境准备

在开始部署前，请确保所有节点满足以下基础条件。KFS支持多种主流关系型数据库及数据源作为源或目标，本指南以通用关系型数据库环境作为参考。

### 2.1 系统与环境检查
*   <strong>操作系统</strong>：确保源端、中间端、目标端服务器操作系统版本兼容（基于KFS V001R006C003B20220107及后续版本通用规范）。
*   <strong>网络连通性</strong>：
    *   源端 KFS 需能访问源数据库及中间端 KFS 的 KUFL 端口（默认示例端口 3112）。
    *   中间端 KFS 需能访问源端 KFS 的 KUFL 端口，以及目标端 KFS 的 KUFL 端口。
    *   所有 KFS 节点间需保持 RMI 端口（默认 11000）及 HA 通信端口（默认示例 8081）的互通。
*   <strong>资源预留</strong>：每个 KFS 节点需预留足够的 CPU 和内存以运行 Extractor 和 Replicator 进程。

### 2.2 前置检查清单
1.  <strong>数据库连通性测试</strong>：使用 `ping` 或 `telnet` 测试各节点间数据库端口及 KFS 服务端口的连通性。
2.  <strong>用户权限确认</strong>：确保同步用户（`sync_user`）在源端、中间端（若作为源）和目标端均拥有必要的读取权限。
3.  <strong>版本一致性</strong>：建议所有节点的 KFS 版本保持一致，以避免协议兼容性问题。

## 3. 安装部署

级联同步涉及三个逻辑节点：源端（Source）、中间端（Intermediate）、目标端（Target）。每个节点均需独立安装 KFS 服务。

### 3.1 节点规划
*   <strong>源端节点</strong>：安装 KFS，配置为 Master 角色，负责捕获源数据库变更。
*   <strong>中间端节点</strong>：安装 KFS，配置为 Slave（接收源端数据）且同时作为下一跳的 Master（向目标端发送数据）。
*   <strong>目标端节点</strong>：安装 KFS，配置为 Slave 角色，负责接收中间端数据并写入目标数据库。

### 3.2 安装步骤
以下以标准命令行形态为例，在 `$HOME` 目录下进行配置。

1.  <strong>解压安装包</strong>：
    ```bash
    tar -zxvf flysync-installer.tar.gz
    ```

2.  <strong>编写配置文件 `flysync.ini`</strong>：
    根据节点角色，编写对应的 `flysync.ini`。注意，中间端需要两份配置逻辑或在一个文件中定义多组服务（具体取决于部署架构，通常建议中间端部署两个 KFS 实例或一个实例管理多组链路，此处以单实例多链路逻辑为例，重点在于参数配置）。

3.  <strong>校验配置</strong>：
    ```bash
    ./fspm validate
    ```
    <strong>预期结果</strong>：无错误输出，提示配置校验通过。

4.  <strong>安装服务</strong>：
    ```bash
    ./fspm install
    ```

5.  <strong>复制 License</strong>：
    将 `license.dat` 复制到 KFS 安装目录的 `conf` 或指定目录下。

6.  <strong>启动服务</strong>：
    ```bash
    ./replicator start
    ```

### 3.3 验证方法
执行以下命令检查各节点服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：所有相关服务的 `state` 应显示为 `ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志。

## 4. 配置步骤

级联同步的核心在于配置多个一对一链路，并确保链路标识的一致性。

### 4.1 关键配置文件解析

#### 源端配置 (`flysync.ini`)
源端需定义 Extractor 和 Replicator，将数据发送至中间端。
```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
# 注意：级联场景下，ha.KVPrefix 需与目标端保持一致，用于链路身份识别
property=ha.KVPrefix=cascade_link_01

[mysql_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST  # 中间端 IP
replication-port=3306         # 中间端数据库端口
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 关键参数：链路标识
property=ha.KVPrefix=cascade_link_01
```

#### 中间端配置 (`flysync.ini`)
中间端配置较为复杂，它既是源端数据的接收者（Slave），也是目标端数据的发送者（Master）。

<strong>第一部分：接收源端数据</strong>
```ini
[kes_intermediate_recv]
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
# 关键参数：必须与源端一致
property=ha.KVPrefix=cascade_link_01
```

<strong>第二部分：向目标端发送数据</strong>
```ini
[kes_intermediate_send]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3114
replication-host=DB_HOST  # 目标端 IP
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
# 关键参数：链路标识，可复用或定义新标识，需与目标端对应链路一致
property=ha.KVPrefix=cascade_link_01
```

#### 目标端配置 (`flysync.ini`)
目标端仅作为接收者。
```ini
[kes_target]
role=slave
master=DB_HOST
master-kufl-port=3114
members=DB_HOST
kufl-port=3115
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
# 关键参数：必须与中间端发送链路一致
property=ha.KVPrefix=cascade_link_01
```

### 4.2 级联核心参数：`ha.KVPrefix`
<strong>`property=ha.KVPrefix`</strong> 是级联同步中用于标识链路身份的关键参数。
*   <strong>一致性要求</strong>：在一条级联链路中，从源端到最终目标端，所有相关服务段的 `ha.KVPrefix` 值必须完全一致。
*   <strong>作用</strong>：KFS 利用该前缀来关联 Extractor 和 Replicator，确保数据在多级链路中正确流转，防止数据错乱或重复同步。

### 4.3 链路启动与验证
1.  按顺序重启各节点 KFS 服务以加载新配置。
2.  使用 `fsrepctl` 检查链路状态。

<strong>验证方法</strong>：
```bash
fsrepctl info
```
<strong>预期结果</strong>：
*   源端至中间端的链路状态应为 `ONLINE`。
*   中间端至目标端的链路状态应为 `ONLINE`。
*   查看 `appliedLastSeqno` 是否持续增长，确认数据正在同步。

## 5. 验证测试

### 5.1 数据一致性验证
1.  在源端数据库中插入一条测试记录。
2.  观察中间端数据库，确认记录是否同步。
3.  观察目标端数据库，确认记录是否同步。
<strong>预期结果</strong>：源端、中间端、目标端的数据应保持一致，延迟在可接受范围内。

### 5.2 链路监控
监控级联场景下的延迟表现。由于数据经过两次传输，总延迟约为单链路延迟之和。
<strong>建议</strong>：重点关注中间端的 I/O 和网络延迟，这是常见的性能瓶颈点。

### 5.3 控制能力验证
测试中间节点的数据同步开关。
1.  在中间端配置中，尝试修改同步过滤规则或暂停 Replicator 服务。
2.  观察源端数据是否继续被捕获，以及目标端是否停止接收更新。
<strong>预期结果</strong>：中间端可独立控制是否将数据继续同步至目标端，而不影响源端至中间端的同步（取决于具体配置策略，通常中间端作为独立链路节点可独立启停）。

## 6. 常见问题

### Q：KFS 级联同步的具体延迟和吞吐量指标是多少？
A：实际延迟取决于网络带宽、中间端处理能力及数据量。建议通过实际压测获取基线数据，并参考官方技术资料。

### Q：中间端数据库除了 KingbaseES 还支持哪些版本？
A：KFS 支持多种主流关系型数据库作为中间节点，具体需结合版本确认。建议参考兼容性矩阵文档，或联系技术支持确认具体版本支持情况。

### Q：KFS 支持多少层级的级联同步？
A：KFS 通过多个一对一数据链路实现级联，理论上支持多级级联。但每增加一级都会增加延迟和管理复杂度。建议生产环境谨慎使用超过两级的级联，优先采用稳定的一对一结构。

### Q：如果中间端数据库故障，KFS 会自动修复数据吗？
A：KFS 支持断点续传和日志重做机制。若中间端故障恢复，KFS 可从最近的有效序列号继续同步。具体的自动故障转移依赖于底层的 HA 集群机制。具体操作请参考 HA 部署手册。

### Q：配置 `ha.KVPrefix` 时，源端和目标端必须完全一致吗？
A：是的。在一条级联链路中，<strong>源端和目标端（及中间端相关链路）的 `ha.KVPrefix` 必须完全一致</strong>。这是为了确保 KFS 能够正确识别链路身份并建立稳定的捕获/投递关系。配置不一致可能导致链路无法启动或数据同步错误。

## 7. 最佳实践

💡 <strong>建议采用稳定的一对一级联结构</strong>，避免复杂网状拓扑。级联同步的本质是链式传输，结构越简单，故障排查和数据一致性维护越容易。

💡 <strong>重点监控中间端的 I/O 和网络延迟</strong>。中间端既是消费者又是生产者，其资源占用通常是整个链路的瓶颈。建议设置监控告警，当中间端延迟超过阈值时及时干预。

💡 <strong>定期备份 KFS 配置文件</strong>，特别是涉及链路标识（如 `ha.KVPrefix`）和数据库连接信息的参数。配置错误是级联同步失败的主要原因之一，备份可快速恢复。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
