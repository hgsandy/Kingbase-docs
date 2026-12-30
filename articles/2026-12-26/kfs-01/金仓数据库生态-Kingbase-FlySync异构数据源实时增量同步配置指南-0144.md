# 金仓数据库生态｜Kingbase FlySync异构数据源实时增量同步配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/cc522641-2390-4a44-96e3-de6e338ec254.webp)

本文档面向已采购<strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。我们将通过标准的命令行操作，完成从环境准备、安装部署、参数配置到链路验证的全过程。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门解决异构数据源之间的实时增量同步、断点续传及数据校验问题。

## 1. 操作目标与适用环境

<strong>目标</strong>：完成KFS在异构数据源（如Oracle到MySQL，或KingbaseES到国产数据库等）之间的实时增量同步链路配置，并验证同步状态与数据一致性。

<strong>适用环境</strong>：
- 源端与目标端为不同数据库类型，且网络互通。
- 源端数据库需开启归档日志（Archive Log）及补充日志（Supplemental Log），以确保KFS能基于增量日志解析技术捕获变更。
- 目标端具备相应的写入权限，且KFS服务端与客户端版本匹配。

<strong>核心能力说明</strong>：KFS支持一对一、一对多、多对一及级联等任意组合的同步拓扑结构。其技术原理基于[物理日志](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)解析，通过KUFL文件进行端到端传输，确保事务级数据完整性。

## 2. 环境准备

在开始安装前，请确认以下前置条件，这是保障同步链路稳定的基础。

1.  <strong>系统兼容性检查</strong>：确认操作系统符合官方部署手册要求。
2.  <strong>源端配置</strong>：
    - 开启归档日志模式。
    - 配置补充日志，确保KFS能解析到足够的变更数据。
3.  <strong>网络与端口</strong>：
    - 确保源端、目标端与KFS服务器之间的网络连通。
    - 放行必要的防火墙端口（详见第3节）。
4.  <strong>账号准备</strong>：
    - 准备源端读取归档/日志的账号。
    - 准备目标端写入数据的账号。

## 3. 安装部署与端口配置

KFS的安装链路遵循标准流程。请严格使用以下命令序列，避免臆造不存在的脚本或环境变量。

### 3.1 安装步骤

1.  <strong>解压安装包</strong>：
    将安装包解压至指定目录。

2.  <strong>编写配置文件</strong>：
    在安装用户的 `$HOME` 目录下编写 `flysync.ini`。这是KFS的核心配置文件，所有服务段（如源端、目标端）的配置均在此定义。

3.  <strong>校验配置</strong>：
    执行整行不带参数的校验命令：
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：命令返回校验通过信息，无报错。

4.  <strong>执行安装</strong>：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：服务进程启动，配置文件被正确加载。

5.  <strong>部署License</strong>：
    将 `license.dat` 复制到安装目录（`install-directory`）。

6.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```

7.  <strong>验证服务状态</strong>：
    使用以下命令检查服务是否在线：
    ```bash
    fsrepctl services
    # 或检查特定服务
    fsrepctl -service <服务名> status
    ```
    <strong>预期结果</strong>：输出中显示 `state: ONLINE`。注意，KFS同步状态仅使用 `ONLINE`、`OFFLINE` 或 `ERROR`，不得使用 `running` 或 `active`。

### 3.2 关键端口说明

在配置防火墙或网络策略时，请开放以下默认端口：

| 端口号 | 用途 | 配置项/说明 |
| :--- | :--- | :--- |
| <strong>11000</strong> | RMI端口 | 配置项 `rmi-port` |
| <strong>3112</strong> | KUFL端口 | 配置项 `kufl-port`（示例值） |
| <strong>8089</strong> | 管控平台 | 默认端口 |
| <strong>8090</strong> | 服务中心 | 默认端口 |
| <strong>8091</strong> | 比对服务 | 默认端口 |

<strong>注意</strong>：HA部署中，节点地址格式为 `IP:PORT::PRIORITY`，示例中使用的端口为 `8081`，请根据实际HA拓扑调整。

## 4. 配置步骤

KFS的配置核心在于 `flysync.ini` 文件。以下是一个标准的异构同步配置模板，包含源端（MySQL）和目标端（KingbaseES）的关键参数。

### 4.1 配置文件模板

请将以下配置写入 `flysync.ini`，并根据实际环境修改IP、端口及密码。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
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
# 关键：指定同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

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

### 4.2 关键配置解析

1.  <strong>同步范围定义</strong>：
    参数 `property=replicator.filter.replicate.do=flysync.*` 用于指定同步的对象范围。
    - `flysync.*` 表示同步 `flysync` 库下的所有表DML。
    - <strong>最佳实践</strong>：默认情况下KFS会解析所有表对象DML，这可能导致资源浪费。建议显式指定需要同步的表或库，以提升性能。

2.  <strong>恢复参数</strong>：
    - `repl_auto_recovery_max_attempts=30`：最大重试次数（示例值）。
    - `repl_auto_recovery_delay_interval=60s`：重试延迟间隔（示例值）。
    - `repl_auto_recovery_reset_interval=300s`：重置间隔（示例值）。
    - <strong>注意</strong>：这些是示例值，实际生产环境中应根据业务容忍度进行调整。

3.  <strong>HA配置约束</strong>：
    - 目标端集群（`repl_ha_local_cluster_*`）与源端集群（`repl_ha_master_cluster_*`）必须区分清楚，不得混列。
    - `config.properties` 中的 `nodeId`、`nodeLists`、`groupId` 仅用于HA包conf目录，与 `flysync.ini` 中的HA键值对应关系需严格遵循官方文档，不得互换。

⚠️ <strong>警告</strong>：修改配置文件前请务必备份。错误的HA节点列表配置可能导致选主失败或脑裂，严重影响业务连续性。

## 5. 验证测试

配置完成后，需通过以下步骤验证链路健康度。

### 5.1 链路连通性验证

启动同步任务后，观察服务端日志文件。

- <strong>日志文件</strong>：主要查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。
- <strong>预期结果</strong>：日志中出现类似 `Connected` 或 `Start Replicating` 的信息，且 `state` 变为 `ONLINE`。

### 5.2 数据一致性验证

1.  <strong>源端操作</strong>：在源数据库插入测试数据。
2.  <strong>目标端查询</strong>：在目标数据库查询对应数据。
3.  <strong>预期结果</strong>：目标端数据与源端一致，且延迟在可接受范围内。

### 5.3 监控看板验证

登录KFS可视化监控平台，查看以下关键指标：

- <strong>同步状态</strong>：应显示为 `Running` 或 `ONLINE`。
- <strong>实时同步速度</strong>：显示条数/分钟，应有数据增长。
- <strong>同步成功率</strong>：应接近100%。
- <strong>最大延迟时间</strong>：监控该指标，及时发现网络或性能瓶颈。

💡 <strong>建议</strong>：定期查看同步速率和历史累计量，结合 `appliedLastSeqno` 的增长情况，能更准确地判断同步链路是否健康。

## 6. 常见问题

### Q1: 同步任务启动后无日志输出？
<strong>A</strong>: 首先检查源端归档日志是否开启，补充日志是否配置正确。其次，检查RMI端口（默认11000）是否被防火墙拦截，确保KFS服务端能正常通信。

### Q2: 异构数据源类型不匹配？
<strong>A</strong>: 确认源端和目标端是否在KFS支持列表中。KFS支持Oracle (10g-19c)、MySQL (5.7-8.0)、KingbaseES (V7-V9)、国产数据库(v7-v8)、DB2 (LUW9.x-11.x)等多种主流关系型数据库及消息队列。若不在列表中，需联系厂商确认兼容性。

### Q3: 数据同步延迟高？
<strong>A</strong>: 检查网络带宽是否充足；查看监控看板中的“最大延迟时间”；检查目标端写入性能是否存在瓶颈。若延迟持续较高，可尝试优化 `kufl-port` 相关配置或调整重试间隔。

### Q4: 如何修改同步的表范围？
<strong>A</strong>: 修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do` 参数，指定新的表或库模式，然后重启同步进程生效。

### Q5: 断点续传失效？
<strong>A</strong>: 检查KUFL文件传输路径的读写权限；确认配置中已启用断点续传选项（默认开启）。若KUFL文件损坏，KFS应能自动从断点继续，若未生效，请检查 `failure_record_file.log` 中的错误记录。

## 7. 最佳实践

1.  <strong>显式指定同步对象</strong>：避免使用默认全量同步，通过 `replicate.do` 参数精确指定表，减少不必要的日志解析开销，提升同步性能。
2.  <strong>利用可视化监控</strong>：定期查看同步速率、历史累计量及同步成功率，及时发现异常延迟或失败任务。
3.  <strong>高可用部署</strong>：对于关键业务，建议采用HA部署模式，利用节点优先级（`IP:PORT::PRIORITY`）保障服务连续性。确保HA集群中至少半数节点在线，否则不会发生主节点切换。
4.  <strong>定期校验</strong>：利用KFS的数据校验功能，定期比对源端与目标端数据，确保一致性。对于大表，可使用分片校验功能，提高校验效率。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
