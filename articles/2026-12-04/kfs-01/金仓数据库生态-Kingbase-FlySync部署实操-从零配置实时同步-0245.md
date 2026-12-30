# 金仓数据库生态｜Kingbase FlySync部署实操：从零配置实时同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7d549643-b30a-456e-8e78-3275475a60f9.webp)

本文旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供一份标准化的部署与配置指南。KFS是一款具备CDC能力的异构数据同步软件，支持多种主流数据库及数据源间的实时增量同步、断点续传及数据一致性校验。通过本文，您将掌握从零开始完成环境准备、服务安装、参数配置及链路验证的完整流程，确保异构数据源间的数据流转稳定可靠。

## 1. 操作目标

### 1.1 适用场景
本指南适用于需要将多种主流关系型数据库、开源数据库、云数据库及消息队列中的数据，实时同步至金仓数据库或其他目标系统的场景。无论是构建实时数据仓库、实现跨中心容灾，还是进行异构数据源间的平滑迁移，KFS均能提供高可用的数据集成方案。

### 1.2 预期成果
完成部署后，您将实现以下目标：
1. <strong>服务在线</strong>：KFS实例服务及管控平台正常启动，端口监听状态为 `state: ONLINE`。
2. <strong>链路畅通</strong>：源端与目标端连接测试通过，同步任务成功启动。
3. <strong>数据一致</strong>：全量搬迁与增量同步无缝衔接，<strong>同步结果自动校验并提供修复手段</strong>，确保数据零丢失。

## 2. 环境准备

### 2.1 系统与环境要求
部署KFS前，请确保服务器满足以下基础要求：
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
- <strong>JDK环境</strong>：建议安装JDK 1.8或更高版本，确保Java运行环境可用。
- <strong>磁盘空间</strong>：根据同步数据量规划，建议预留至少20GB以上空间用于安装及日志存储。
- <strong>网络策略</strong>：确保源端、目标端与KFS服务器之间的网络互通，<strong>端口白名单需开放11000/11001（RMI/JMX）、3112（KUFL）以及管控平台端口</strong>。

### 2.2 支持的数据源兼容性清单
KFS企业版支持丰富的源端和目标端数据源，覆盖多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>源端支持</strong>：包括Oracle、MySQL、MariaDB、SQL Server、KingbaseES、国产数据库DB、GreatSQL等。
- <strong>目标端支持</strong>：包括Oracle、MySQL、KingbaseES、国产数据库、DB2、Kafka、KADB、Greenplum、PostgreSQL、SQL文件及RDS云数据库等。
*注：具体兼容性建议联系厂商确认，不同版本可能存在细微差异。*

### 2.3 前置检查清单
在启动服务前，请执行以下检查：
1. <strong>端口占用检查</strong>：确认默认RMI端口 `11000` 和KUFL端口 `3112` 未被其他进程占用。
   ```bash
   netstat -tlnp | grep 11000
   netstat -tlnp | grep 3112
   ```
2. <strong>权限检查</strong>：确保安装用户拥有对安装目录及数据目录的读写权限。
3. <strong>时间同步</strong>：确保所有节点时间同步，避免因时间偏差导致同步异常。

## 3. 安装部署

### 3.1 解压与目录规划
1. 将KFS安装包上传至服务器指定目录。
2. 解压安装包，规划安装目录（例如 `/opt/kfs/install`）。
   ```bash
   # 示例：解压安装包
   tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
   ```
3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

### 3.2 启动KFS实例服务
1. <strong>校验配置</strong>：使用 `fspm validate` 命令校验 `flysync.ini` 配置文件的语法正确性。
   ```bash
   # 执行整行不带参数，校验配置文件
   fspm validate
   ```
   <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示。

2. <strong>安装服务</strong>：执行安装命令，生成服务脚本及配置文件。
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：提示服务安装成功，并生成相应的profile脚本。

3. <strong>部署License</strong>：将获取的 `license.dat` 文件复制到安装目录的指定位置。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

4. <strong>启动服务</strong>：启动KFS实例服务。
   ```bash
   replicator start
   ```

### 3.3 验证服务启动状态
使用 `fsrepctl` 命令检查服务状态。
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

## 4. 配置步骤

### 4.1 配置源端与目标端连接
在 `flysync.ini` 中配置源端和目标端的连接信息。以MySQL源端和KingbaseES目标端为例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA相关配置...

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
# 其他HA参数...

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

### 4.2 配置同步任务（Replicator）
通过 `property` 参数指定同步范围。例如，仅同步 `flysync` 用户下的所有对象：
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
<strong>关键参数说明</strong>：
- `repl_auto_recovery_max_attempts`：自动恢复最大尝试次数，默认 `30`（示例值，可根据业务容忍度调整）。
- `repl_auto_recovery_delay_interval`：恢复延迟间隔，默认 `60s`（示例值）。
- `repl_auto_recovery_reset_interval`：重置间隔，默认 `300s`（示例值）。

### 4.3 关键参数说明
- <strong>DDL支持</strong>：KFS支持丰富的数据类型及相关操作，包括DDL操作，确保结构变更也能同步。
- <strong>过滤规则</strong>：`property=replicator.filter.replicate.do` 是控制同步范围的核心参数，支持通配符配置。

## 5. 验证测试

### 5.1 服务端口验证
使用 `telnet` 或 `nc` 命令验证端口连通性。
```bash
telnet <server_ip> 11000
telnet <server_ip> 3112
```
<strong>预期结果</strong>：连接成功，端口处于监听状态。

### 5.2 同步链路连通性测试
1. 启动同步任务。
2. 在源端插入测试数据。
3. 在目标端查询数据。
<strong>预期结果</strong>：目标端能实时看到源端插入的数据，<strong>同步结果自动校验并提供修复手段</strong>，确保数据一致。

### 5.3 数据一致性校验
通过KFS提供的<strong>可视化监控看板</strong>，查看同步延迟和一致性状态。
- 监控 `appliedLastSeqno` 是否持续增长。
- 监控 `appliedLatency` 是否在合理范围内。
- 检查是否有 `ERROR` 状态的任务，如有，请根据日志进行修复。

## 6. 常见问题

### Q：KFS默认的管理端口和通信端口是多少，如何检查是否被占用？
A：KFS实例的RMI端口默认为 `11000`，KUFL端口默认为 `3112`。管控平台默认端口为 `8089`，服务中心为 `8090`，比对服务为 `8091`。可使用 `netstat -tlnp | grep <端口号>` 检查占用情况。

### Q：配置同步任务时，如何指定只同步特定用户或表的数据？
A：在 `flysync.ini` 中使用 `property=replicator.filter.replicate.do` 参数。例如，`property=replicator.filter.replicate.do=db_user.table_name` 可指定同步特定表。

### Q：全量搬迁失败或中断后，如何配置断点续传或忽略错误继续？
A：KFS支持<strong>断点续传</strong>和<strong>忽略错误继续搬迁</strong>。在配置中设置相关恢复参数，出错数据将单独保存，不影响后续同步任务。

### Q：如何查看实时同步的延迟情况和数据一致性状态？
A：通过KFS提供的<strong>可视化监控看板</strong>查看。关注 `appliedLatency`（延迟）和 `state`（状态，应为 `ONLINE`）。

### Q：支持从Oracle同步到MySQL，需要注意哪些数据类型映射问题？
A：异构同步时，需注意Oracle与MySQL之间的数据类型差异（如CLOB、BLOB、日期格式等）。建议在测试环境充分验证映射规则，必要时在目标端进行数据类型转换。

## 7. 最佳实践

### 7.1 拓扑结构选择建议
KFS支持多种同步拓扑结构，包括<strong>一对一、一对多、多对一、级联</strong>等方式任意组合延伸。
- <strong>一对一</strong>：适用于简单的数据迁移或备份场景。
- <strong>一对多</strong>：适用于将核心业务数据分发到多个数据仓库或分析系统。
- <strong>多对一</strong>：适用于多源数据汇聚，构建统一数据视图。
- <strong>级联</strong>：适用于跨地域、多层级的数据同步架构，降低源端压力。
*建议根据业务需求和网络架构选择最合适的拓扑结构。*

### 7.2 性能与稳定性优化
1. <strong>全量搬迁优化</strong>：KFS具备数据初始搬迁能力，支持<strong>不中断业务运行</strong>。可在业务高峰期采用低优先级同步，或在低峰期进行全量搬迁，<strong>支持忽略错误继续搬迁，并将出错数据单独保存</strong>。
2. <strong>HA高可用</strong>：建议部署高可用（HA）集群，确保单点故障时服务自动切换，保障数据同步的连续性。
3. <strong>监控告警</strong>：充分利用KFS的<strong>可视化监控看板</strong>，配置关键指标告警（如延迟超过阈值、状态异常等），实现主动运维。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
