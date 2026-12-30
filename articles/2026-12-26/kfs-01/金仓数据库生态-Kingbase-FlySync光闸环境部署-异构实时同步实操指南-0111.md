# 金仓数据库生态｜Kingbase FlySync光闸环境部署：异构实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2f6267e8-566c-42ee-95ad-ddde70c03968.webp)

本文档旨在指导运维工程师在光闸（网络隔离）环境中部署金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html) Kingbase FlySync（简称 KFS），实现异构数据库间的实时/增量数据同步。操作目标涵盖从基础解压、管控平台启动到源端/目标端配置及连通性验证的全流程。适用环境为存在光闸隔离的网络拓扑，需确保管控节点、源端 Extract 节点与目标端 Replicator 节点间的特定端口（RMI、KUFL 及管控服务端口）在光闸策略中已开通双向通信。

## 1. 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是建立一条稳定、低延迟的异构数据同步链路。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于解决跨网络隔离环境（如光闸）下的数据一致性、断点续传及可视化监控问题。通过本操作，您将完成 KFS 基础组件的安装，并验证其与多种主流关系型数据库及数据源（如开源数据库、云数据库等）的连接状态。

### 1.2 适用环境与前置检查清单
在开始部署前，请确认以下前置条件已满足：
- <strong>网络连通性</strong>：管控平台服务器、源端服务器、目标端服务器之间，通过光闸策略允许访问以下关键端口：
  - RMI 端口（默认 11000）：用于管控平台与各节点间的通信。
  - KUFL 端口（默认 3112）：用于源端 Extract 与目标端 Replicator 间的数据传输。
  - 管控服务端口（默认 8089/8090/8091）：用于 Web UI 访问及服务状态查询。
- <strong>操作系统</strong>：Linux 环境（CentOS 7+ / Ubuntu 18.04+），建议内核版本较新以支持最佳性能。
- <strong>资源准备</strong>：确保目标服务器有足够的磁盘空间用于安装目录及数据暂存，内存建议不低于 2GB 以保障管控平台稳定运行。

## 2. 安装部署步骤

### 2.1 解压与目录结构初始化
首先，将 KFS 安装包上传至目标服务器。推荐使用非 root 用户（如 `kfsadmin`）进行安装，以避免权限冲突。

```bash
# 创建安装目录
mkdir -p /opt/kfs/install

# 解压安装包至安装目录
tar -zxvf Kingbase_FlySync_Linux_x64.tar.gz -C /opt/kfs/install/

# 设置目录权限
chown -R kfsadmin:kfsadmin /opt/kfs/install
```

<strong>预期结果</strong>：`/opt/kfs/install` 目录下出现 `bin`、`conf`、`lib` 等标准子目录，且文件所有者为 `kfsadmin`。

### 2.2 管控平台（Console）部署与启动
管控平台是 KFS 的大脑，负责任务调度与监控。

1. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini`。
2. <strong>校验配置</strong>：使用 `fspm` 工具校验配置文件的语法正确性。
3. <strong>安装服务</strong>：执行安装命令，将配置写入系统环境。
4. <strong>启动服务</strong>：复制 License 文件并启动管控服务。

```bash
# 1. 进入安装目录
cd /opt/kfs/install

# 2. 校验配置（整行不带参数）
./fspm validate

# 3. 安装服务（更新 profile-script 等环境配置）
./fspm install

# 4. 复制 License 文件（假设 license.dat 在 /tmp 下）
cp /tmp/license.dat /opt/kfs/install/

# 5. 启动管控服务
./replicator start
```

<strong>⚠️ 警告</strong>：启动前请确保 8089、8090、8091 端口未被其他进程占用，否则服务将无法启动。

<strong>验证方法</strong>：执行 `./fsrepctl services`，检查输出中管控服务状态是否为 `state: ONLINE`。

### 2.3 源端（Extract）与目标端（Replicator）部署
源端和目标端的部署逻辑类似，均需配置 `flysync.ini` 中的对应服务段。

1. <strong>配置源端</strong>：在源端服务器配置 `[mysql_master]`（或对应源库类型）段。
2. <strong>配置目标端</strong>：在目标端服务器配置 `[kes_slave]`（或对应目标库类型）段。
3. <strong>启动服务</strong>：分别启动源端 Extract 服务和目标端 Replicator 服务。

```bash
# 在源端和目标端分别执行启动命令
./replicator start
```

<strong>预期结果</strong>：源端 Extract 服务成功读取源库日志，目标端 Replicator 服务成功连接目标库。

## 3. 关键配置指南

### 3.1 网络端口配置（RMI/KUFL/管控服务）
在光闸环境中，端口配置是连通性的关键。`flysync.ini` 中的 `[defaults]` 段定义了全局网络参数。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 若使用 HA 集群，需配置 repl_ha 相关参数
# repl_ha_cluster_mode=true
```

<strong>关键点</strong>：
- <strong>RMI 端口（11000）</strong>：管控平台与各节点通信的唯一通道，光闸必须放行。
- <strong>KUFL 端口（3112）</strong>：源端与目标端间传输同步数据的通道。若源端和目标是异构库，KUFL 端口需分别配置（如源端 3112，目标端 3113），确保不冲突。

### 3.2 同步范围与过滤配置
KFS 通过 `property=replicator.filter.replicate.do` 参数精确控制同步范围，避免全库同步带来的性能损耗。

```ini
# 在源端或目标端的配置段中添加
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>解释</strong>：上述配置表示仅同步 `flysync` 模式下的所有对象。若需同步特定表，可写为 `flysync.tableA, flysync.tableB`。

<strong>💡 建议</strong>：在生产环境中，<strong>务必通过 `replicate.do` 参数限制同步范围</strong>，仅同步业务所需库表，以降低光闸带宽压力及数据库负载。

## 4. 验证测试

### 4.1 服务状态验证
安装并启动后，首先验证各组件是否正常运行。

```bash
# 检查服务状态
./fsrepctl services

# 或检查特定服务状态
./fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：所有关键服务（管控、Extract、Replicator）的状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

### 4.2 同步链路连通性测试
服务在线不代表数据已同步，需验证端到端链路。

1. <strong>创建同步任务</strong>：在管控平台 Web UI（http://<管控IP>:8089）中创建同步任务，配置源端和目标端连接信息。
2. <strong>启动任务</strong>：启动同步任务，观察任务状态。
3. <strong>检查日志</strong>：查看 `replicator-user.log`，确认无 `Connection refused` 或 `Timeout` 错误。

<strong>验证方法</strong>：
- 在管控平台“任务监控”中，观察<strong>同步速率</strong>是否大于 0。
- 检查 `appliedLastSeqno` 是否持续增长，且 `appliedLatency` 保持在合理范围（如 <1s）。
- 在目标库中查询数据，确认新增数据已实时写入。

## 5. 常见问题 (FAQ)

### Q：在光闸环境中，KFS 的管控平台与源/目标端通信失败，常见原因是什么？
A：通常由 RMI 端口（默认 11000）或 KUFL 端口（默认 3112）在光闸策略中被拦截导致。需检查光闸策略是否允许管控 IP 与源/目标 IP 之间的双向通信，并确保端口未被占用。

### Q：如何确认 KFS 已正确识别异构数据源（如 Oracle 或 MySQL）？
A：在管控平台“资源管理”中查看数据源状态。若状态显示“连接成功”或“可用”，且能获取到数据源的基本元数据（如版本、表数量），则识别成功。若报错，需检查 JDBC 驱动版本及网络连通性。

### Q：同步链路建立后，如何判断数据是否开始实时同步？
A：查看管控平台“任务监控”中的“同步速率”指标。若“已同步行数”或“流量”随时间增长，且“延迟时间”保持在较低水平（如 <1s），则表明同步正常。同时检查源端 Extract 日志是否有 “Extract started” 及目标端 Replicator 日志是否有 “Replicator started”。

### Q：光闸网络延迟较高，导致同步中断或性能下降，应如何调整？
A：调整 KUFL 通道的参数。可增加心跳间隔（Heartbeat Interval）以避免误判连接断开；适当增大缓冲区大小。若延迟超过阈值，需检查光闸是否对小包进行了丢弃或重传，必要时联系网络团队优化 QoS 策略。

### Q：配置同步范围时，`replicate.do` 参数的格式要求是什么？
A：格式通常为 `schema.table` 或 `schema.*`。例如，同步 `flysync` 模式下的所有表，配置为 `flysync.*`。若需指定特定表，使用 `flysync.tableA, flysync.tableB`。注意区分大小写，具体取决于底层数据库的命名规范。

## 6. 最佳实践

### 6.1 光闸环境下的网络优化建议
光闸环境通常存在带宽限制或延迟抖动。建议在 `flysync.ini` 中调整以下参数以增强稳定性：
- <strong>心跳间隔</strong>：适当增加心跳检测频率，避免因光闸短暂丢包导致连接误断。
- <strong>缓冲区大小</strong>：根据光闸可用带宽，适当增大 Extract 和 Replicator 的缓冲区，以应对突发流量。
- <strong>断点续传</strong>：确保开启断点续传功能，KFS 默认支持，可在网络恢复后自动从断点继续同步，避免全量重传。

### 6.2 异构同步的一致性保障
为确保异构数据同步的准确性，建议定期执行数据校验。
- <strong>启用校验服务</strong>：KFS 企业版支持数据一致性比对和修复功能。建议在业务低峰期，定期运行校验任务，比对源端与目标端的关键表数据。
- <strong>监控延迟</strong>：持续监控 `appliedLatency`，若发现延迟持续升高，需检查源端数据库性能及光闸带宽利用率。

<strong>💡 建议</strong>：对于核心业务数据，<strong>建议开启 KFS 的数据校验功能</strong>，并设置定时任务，确保在光闸网络波动后数据一致性得到自动修复，保障业务连续性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
