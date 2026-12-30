# 金仓数据库生态｜异构数据实时同步：Kingbase FlySync部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c1c6a478-2769-43b5-aea2-7664a0c062a1.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份<strong>可落地、可验证</strong>的部署实操指南。KFS 是一款基于物理日志解析技术的[异构数据同步工具](https://www.kingbase.com.cn/product/details_552_584.html)，支持丰富的异构数据源、多种同步拓扑结构及断点续传能力。操作目标涵盖从安装包解压、组件安装、源端/目标端配置到链路验证的全流程。适用环境为 Linux 操作系统（包括中标麒麟、银河麒麟及其他主流 Linux 发行版），硬件架构支持 X86、龙芯、飞腾、鲲鹏等。

## 1. 操作目标与环境准备

在开始部署前，需明确 KFS 的核心价值在于实现异构数据平台间的实时、增量数据同步，保证数据不丢失、状态可监控、流转数据量可统计且数据一致性可保障。其适用场景包括[同城/异地容灾](https://www.kingbase.com.cn/solution/details_556_751.html)、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设、应用上云迁移及数据库负载均衡等。

<strong>系统与环境检查清单</strong>：
1.  <strong>操作系统与硬件</strong>：确认运行环境为支持的 Linux 发行版及硬件架构。
2.  <strong>用户权限</strong>：建议使用专用运维用户执行安装，避免使用 root 直接运行同步进程。
3.  <strong>依赖检查</strong>：确保 JDK 版本满足要求（通常需 JDK 1.8+）。
4.  <strong>网络连通性</strong>：测试管控平台、服务中心与同步程序之间，以及同步程序与源/目标数据库之间的网络连通性。
5.  <strong>源数据库准备</strong>：确认源数据库已开启物理日志或归档日志，并创建 KFS 专用同步账号，授予最小必要权限。

> 💡 <strong>建议</strong>：生产环境建议采用<strong>分离部署</strong>模式，即将管控组件（Manager/Console）与同步程序（Replicator）部署在不同机器上，避免同步高负载抢占管控资源，提升系统稳定性。

## 2. 安装部署流程

KFS 的组件主要包括服务中心（Manager）、管控平台（Console）、比对服务（Compare）和同步程序（Replicator）。部署方式分为集中部署（KFS 与数据库同机）和分离部署。以下以标准命令行形态为例，展示核心组件的安装链路。

<strong>步骤 1：解压与目录规划</strong>
解压安装包至指定目录，规划 `manager`、`console`、`replicator` 等组件目录。安装包命名通常包含版本占位符，请根据实际采购版本确认。

<strong>步骤 2：配置 flysync.ini</strong>
在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，需包含 `[defaults]` 及各个服务段的配置。

```ini
# 示例：flysync.ini 基础结构（需根据实际IP和端口修改）
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他HA相关配置需在此处定义

[mysql_master]
role=master
# 源端配置...

[kes_slave]
role=slave
# 目标端配置...
```

<strong>步骤 3：校验与安装</strong>
使用 `fspm` 工具进行配置校验和安装。

```bash
# 1. 校验配置文件的语法和连通性
fspm validate

# 2. 执行安装，生成必要的脚本和环境变量
fspm install

# 3. 复制 license.dat 到安装目录
cp license.dat /opt/kfs/install/
```

<strong>步骤 4：启动同步服务</strong>
启动 Replicator 服务并验证状态。

```bash
# 启动 replicator
replicator start

# 验证服务状态，应看到 state: ONLINE
fsrepctl services
# 或
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
- `fspm validate` 执行后无报错。
- `fsrepctl services` 输出中，各服务状态显示为 `state: ONLINE`。
- 可通过浏览器访问管控平台登录界面，具体端口以实际配置为准。

## 3. 配置步骤详解

配置的核心在于精准定义同步范围、拓扑结构及 HA 集群参数。

<strong>步骤 1：配置同步范围</strong>
使用 `property=replicator.filter.replicate.do` 参数指定同步的对象范围。例如，`flysync.*` 表示同步 `flysync` 库下的所有表 DML 操作。

<strong>步骤 2：配置 HA 集群（如适用）</strong>
若部署高可用集群，需在 `flysync.ini` 和 `config.properties` 中正确配置集群节点。

- <strong>flysync.ini 中的 HA 配置</strong>：
  需配置 `repl_ha_local_cluster_*`（目标端集群）和 `repl_ha_master_cluster_*`（源端集群）。
  ```ini
  repl_ha_cluster_mode=true
  repl_ha_local_cluster_group_id=kfsha_target
  repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
  repl_ha_local_cluster_node_id=DB_HOST:8081::100
  repl_ha_master_cluster_group_id=kfsha_source
  repl_ha_master_cluster_server_lists=DB_HOST:8081::100
  ```

- <strong>config.properties 中的 HA 配置</strong>（位于 HA 包 conf 目录）：
  ```properties
  dataPath=../data
  groupId=kfsha_target
  nodeId=DB_HOST:8081::100
  nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
  ```
  ⚠️ <strong>注意</strong>：`nodeId`、`nodeLists`、`groupId` 仅出现在 `config.properties` 中；`flysync.ini` 中的 HA 键为 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`。源端和目标端集群成员列表不得混列，且必须与 `config.properties` 中的 `nodeLists` 保持完全一致。

<strong>步骤 3：配置恢复参数</strong>
设置自动恢复尝试次数和间隔，确保故障后能快速恢复同步。
- 默认值参考：`repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。
- 在 `flysync.ini` 中配置：
  ```ini
  repl_auto_recovery_max_attempts=30
  repl_auto_recovery_delay_interval=60s
  repl_auto_recovery_reset_interval=300s
  ```

<strong>验证方法</strong>：
- 在管控平台 Console 中创建同步任务，检查任务状态是否为“已配置”或“运行中”，无红色报错提示。
- 检查日志文件 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确认无启动报错。

## 4. 验证测试

部署完成后，需通过多维度验证确保同步链路畅通且数据一致。

<strong>步骤 1：连通性与进程验证</strong>
- 使用 `ping` 和 `telnet` 测试各组件间及与数据库间的端口连通性。
- 执行 `ps -ef | grep kfs` 确认所有相关进程存活。

<strong>步骤 2：CDC 抓取验证</strong>
- 观察 Replicator 日志，确认是否成功捕获源端的初始数据及增量日志。
- 检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否在合理范围内。

<strong>步骤 3：数据一致性验证</strong>
- <strong>全量阶段</strong>：对比源端与目标端的数据行数及样例数据，确认初始搬迁完成且数据一致。
- <strong>增量阶段</strong>：在源端执行 DML 操作，观察目标端是否在<strong>亚秒级</strong>内同步更新。
- <strong>断点续传测试</strong>：模拟网络中断或进程停止，恢复后观察同步是否自动从断点处继续，而非重新全量同步。

<strong>预期结果</strong>：
- 同步状态显示为 `state: ONLINE`。
- 源端数据变更后，目标端数据在极短时间内（企业版支持最小延迟 50ms）保持一致。
- 同步进程对源系统的 CPU 占用率保持在 <strong>5% 以内</strong>，证明同步效率优化良好。

## 5. 常见问题

### Q: KFS 的管控平台 (Console) 和服务中心 (Manager) 的默认端口号是多少？
<strong>A:</strong> 请查阅当前版本官方安装手册中的“端口配置”章节。不同版本或安装模式可能默认不同，严禁使用非官方默认的 8080/8081，需确认具体版本对应的默认端口（例如可能为 8089/8090 等，以文档为准）。

### Q: 在 1C2G 的低配服务器上，KFS 能跑多大的同步吞吐量？
<strong>A:</strong> 官方未提供 1C2G 环境下的固定吞吐量指标。性能取决于源端归档日志生成速度和网络带宽。建议参考“企业版极限同步性能：单个数据源日增归档量≤5TB”作为上限参考，但实际需压测。

### Q: KFS 支持哪些具体的异构数据库版本？
<strong>A:</strong> 文档仅提及“支持丰富的异构数据源”。具体兼容性矩阵（如 Oracle、MySQL、SQL Server 等）需查阅单独的《兼容性列表》文档，此处未提供详细列表。

### Q: 如何配置才能只同步特定表（如 flysync 库下的所有表）？
<strong>A:</strong> 在 Replicator 配置中，设置 `property=replicator.filter.replicate.do=flysync.*`。这将同步 flysync 库下的所有 DML 操作。
svc-extractor-filters=replicate

### Q: KFS 的全量搬迁速度是多少？
<strong>A:</strong> 文档提及“数据初始搬迁能力”，但未给出固定的 GB/小时指标。全量搬迁速度受源端读取能力和目标端写入能力影响，建议关注增量同步性能指标。

## 6. 最佳实践

- <strong>同步范围最小化</strong>：务必配置 `replicate.do` 排除大表或不必要表，降低源端负载和网络开销。
- <strong>定期比对</strong>：利用内置 Compare 服务定期校验数据一致性，发现差异及时修复，确保数据可靠性。
- <strong>监控告警</strong>：利用 Console 提供的统计功能，设置同步延迟和错误率的告警阈值，实现主动运维。
- <strong>HA 节点管理</strong>：确保 HA 集群至少包含 2 台机器加 1 个虚拟节点（不参与选主），未达到半数节点在线时不会切换主节点，避免脑裂风险。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
