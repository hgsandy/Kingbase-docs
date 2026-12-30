# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操

本文档旨在指导已采购 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师，完成从环境准备、安装部署到链路验证的全流程操作。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，基于物理日志解析技术，实现任意方向按需流转，保证数据不丢失、状态可监控、流转量可统计、一致性可保障。

## 1. 操作目标

### 1.1 适用场景
KFS面向异构数据平台间的实时、增量数据同步，适用于同城/异地容灾、平滑升级、数据共享分发及云迁移等场景。其核心优势在于亚秒级同步延迟、高容错断点续传能力及数据一致性校验与修复功能。

### 1.2 目标读者
本文档主要面向具备Linux基础操作能力、熟悉主流关系型数据库、开源数据库及云数据库配置的DBA及运维工程师。

## 2. 环境准备

### 2.1 系统与环境要求
在开始安装前，请确保目标服务器满足以下基础要求：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 20.04等）。
- <strong>JDK环境</strong>：需安装兼容版本的JDK（通常建议JDK 8或JDK 11），并配置 `JAVA_HOME` 环境变量。
- <strong>磁盘空间</strong>：根据同步数据量规划 `/opt/kfs` 目录所在分区的剩余空间，建议预留至少20%用于日志和临时文件。

### 2.2 数据库兼容性检查清单
KFS支持广泛的异构数据源。源端与目标端均支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>源端/目标端示例</strong>：Oracle、MySQL、SQL Server、KingbaseES、国产数据库、PostgreSQL、Kafka等。
- <strong>注意</strong>：具体版本兼容性建议向厂商确认，特别是针对特定集群模式（如RAC, DataGuard）的支持细节。

### 2.3 网络与端口规划
KFS部署涉及多个关键端口，需在防火墙中提前开放：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志解析与传输。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于Web管理界面访问。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
⚠️ <strong>警告</strong>：若上述端口被占用，必须在配置阶段修改为其他可用端口，并确保源/目标数据库端口（如3306, 54321等）网络互通。

## 3. 安装部署

### 3.1 后端同步程序安装
KFS后端程序负责核心的数据解析与同步任务，部署流程如下：

1. <strong>解压安装包</strong>
   将安装包上传至服务器，解压至指定目录（如 `/opt/kfs`）。

2. <strong>编写配置文件</strong>
   在安装用户 `$HOME` 目录下创建 `flysync.ini`。这是KFS的核心配置文件，需包含 `[defaults]` 及具体源/目标端配置段。
   ⚠️ <strong>警告</strong>：配置文件中涉及 `replication-password` 等敏感信息，请确保文件权限设置为 `600`。

   示例配置片段（`flysync.ini`）：
   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   # HA相关配置需根据实际集群拓扑填写
   repl_ha_cluster_mode=true
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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
   datasource-mysql-conf=/etc/my.cnf
   enable-heterogeneous-master=true
   property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
   property=replicator.extractor.dbms.serverId=1001
   ```

3. <strong>校验配置</strong>
   执行 `fspm validate` 命令校验 `flysync.ini` 语法是否正确。
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：无报错输出，提示配置校验通过。

4. <strong>安装服务</strong>
   执行安装命令，将配置写入系统环境。
   ```bash
   fspm install
   ```

5. <strong>部署License</strong>
   将获取的 `license.dat` 文件复制到 `install-directory` 目录下。

6. <strong>启动服务</strong>
   启动同步服务。
   ```bash
   replicator start
   ```

### 3.2 管理控制平台安装
管理控制平台提供可视化监控、任务管理及数据校验功能。
1. 解压管控平台安装包。
2. 修改 `config.properties`（位于HA包conf目录），配置 `dataPath`, `groupId`, `nodeId`, `nodeLists`。
   ⚠️ <strong>注意</strong>：`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的HA集群成员列表完全一致，且源端与目标端集群列表不得混用。
3. 启动管控平台服务。

## 4. 配置步骤

### 4.1 关键参数配置说明
- <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 指定同步的对象范围，例如 `flysync.*` 表示同步 `flysync` 模式下的所有表。
- <strong>HA集群配置</strong>：`repl_ha_local_cluster_server_lists` 用于配置目标端集群成员，`repl_ha_master_cluster_server_lists` 用于配置源端集群成员。
- <strong>恢复参数</strong>：默认 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些参数决定了故障自动重试的策略。

### 4.2 同步任务创建与过滤规则配置
KFS支持细粒度的数据过滤与转换：
- <strong>表/列过滤</strong>：支持过滤特定表或列，减少无效数据传输。
- <strong>DDL过滤</strong>：支持过滤所有DDL或基于对象类型/名称过滤。
- <strong>数据转换</strong>：支持模式名、表名、列名的大小写转换及映射（增加前缀/后缀）。
- <strong>无主键表支持</strong>：支持为无主键表生成虚拟主键进行同步。

### 4.3 版本适配性注意事项
KFS版本序列与数据库产品相互独立。配置时，请确保源端数据库的驱动包与KFS版本兼容。若源端为Oracle，需确保KFS具备无侵入式远程日志解析能力；若为MySQL，需确保binlog解析配置正确。

## 5. 验证测试

### 5.1 基础服务健康检查
服务启动后，通过 `fsrepctl` 命令检查服务状态。
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 和 `failure_record_file.log`。

### 5.2 同步链路连通性验证
在管控平台界面查看同步任务状态，确认 `appliedLastSeqno` 持续增长，且 `appliedLatency` 保持在较低水平（企业版最小延迟可达50ms）。
<strong>预期结果</strong>：源端写入数据后，目标端在亚秒级内可见，且无报错日志。

### 5.3 数据一致性校验实操
KFS提供强大的数据校验与修复功能：
1. <strong>创建校验任务</strong>：在管控平台创建校验任务，支持单次手动、定时或定期执行。
2. <strong>执行校验</strong>：针对大表，可使用分片校验功能，提高校验效率。
3. <strong>查看差异与修复</strong>：校验完成后，查看差异报告。KFS支持自动修复校验失败的任务，或提供手动修复手段。
   ⚠️ <strong>警告</strong>：自动修复前请确认差异数据的业务含义，避免误修复。

## 6. 常见问题

### 6.1 端口占用或服务启动失败
<strong>Q: 启动时报端口冲突怎么办？</strong>
A: 检查 `flysync.ini` 中的 `rmi-port`、`kufl-port` 及管控平台端口是否被占用。修改为其他可用端口后，需重新执行 `fspm install` 更新配置。

<strong>Q: 服务启动后立即停止？</strong>
A: 检查 `license.dat` 是否放置正确，以及 `fsrepsvc.log` 中是否有权限或配置错误。确保安装用户拥有 `/opt/kfs` 目录的读写权限。

### 6.2 同步延迟高或中断
<strong>Q: 同步延迟突然升高？</strong>
A: 检查源端数据库负载，KFS同步进程对源系统CPU占用率应控制在5%以内。若源端负载过高，建议调整同步窗口或增加并行解析线程。

<strong>Q: 网络中断后数据是否丢失？</strong>
A: 不会。KFS支持断点续传。节点故障重启或同步软件故障自动恢复后，支持从断点处继续同步，保证数据不丢失。

### 6.3 数据格式转换异常
<strong>Q: 异构同步时数据类型不匹配？</strong>
A: 检查 `datasource-mysql-conf` 或对应源库配置文件中的类型映射。KFS支持基于数据类型匹配及默认转换规则，若需自定义转换，需通过 `ddlscan` 工具辅助分析。

## 7. 最佳实践

### 7.1 性能优化建议
- <strong>并行解析</strong>：启用多线程并行解析与并行入库，提升大吞吐量场景下的同步效率。
- <strong>压缩传输</strong>：开启KUFL中间文件存储/数据传输压缩，降低网络带宽占用。
- <strong>资源配额</strong>：合理配置资源配额，避免同步任务占用过多系统资源，影响源库业务。

### 7.2 高可用与容灾配置建议
- <strong>HA集群部署</strong>：源端与目标端均建议部署HA集群。配置 `repl_ha_cluster_mode=true`，并确保 `nodeLists` 中至少包含2台物理机器加1个虚拟节点（仅参与仲裁）。
- <strong>自动恢复</strong>：利用 `repl_auto_recovery` 相关参数，配置合理的重试次数与间隔，确保在短暂故障后能自动恢复同步，减少人工干预。
- <strong>监控告警</strong>：结合管控平台，对 `state: ERROR` 及延迟阈值设置告警，实现故障早发现、早处理。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
