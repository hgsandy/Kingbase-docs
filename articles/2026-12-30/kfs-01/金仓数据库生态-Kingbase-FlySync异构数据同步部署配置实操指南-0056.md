# 金仓数据库生态｜Kingbase FlySync异构数据同步部署配置实操指南

![文章示意图](https://ewidget.top/media/9938f2eec2afff925fd4e587.png)

本文档旨在为已采购 <strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供一份“跟着做就能跑通”的部署指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，主要面向异地容灾、数据集中共享及云迁移等场景。通过本文档，您将掌握KFS的安装链路、核心配置文件 `flysync.ini` 的编写规范、以及同步链路的验证方法。

## 操作目标

本指南的核心目标是完成KFS在异构数据源之间的基础部署与配置。适用环境为Linux操作系统下的标准命令行环境。预期成果包括：
1. 完成KFS软件包的解压与环境初始化。
2. 正确编写源端（Master）和目标端（Slave）的 `flysync.ini` 配置文件。
3. 启动同步服务，并通过状态检查确认同步链路连通。
4. 掌握常见配置错误的排查方法。

## 环境准备

在开始安装前，请确保满足以下基础条件。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端，具体兼容性建议联系厂商确认。

<strong>前置检查清单：</strong>
- <strong>网络连通性</strong>：确保源端数据库服务器、KFS服务器、目标端数据库服务器之间网络互通，特别是KFS使用的通信端口（如RMI端口11000、[KUFL](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)端口3112）未被防火墙拦截。
- <strong>系统权限</strong>：建议使用非root用户进行安装和运行，该用户需对安装目录拥有读写权限。
- <strong>源端日志</strong>：若源端为Oracle，需确保已开启归档日志；若为MySQL，需开启Binlog。KFS通过解析数据库物理日志实现增量捕获，对源系统侵入性低，CPU占用率通常在5%以内。

## 安装部署

KFS的安装过程遵循标准命令行形态，无需复杂的依赖包管理，核心在于目录规划与配置文件生成。

### 步骤1：解压安装包

将KFS安装包上传至服务器指定目录，并使用非root用户进行解压。

```bash
# 假设安装包位于 /opt/kfs/ 目录下
tar -zxvf KingbaseFlySync-Linux-x86_64.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：解压后在 `/opt/kfs/` 目录下生成安装目录及相关脚本。

### 步骤2：初始化安装环境

在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。该文件是KFS的核心配置，定义了安装路径、端口、角色及数据源连接信息。

⚠️ <strong>警告</strong>：请勿随意修改 `install-directory` 路径，否则可能导致后续服务启动失败。

```bash
# 进入安装目录
cd /opt/kfs/install

# 创建或编辑配置文件
vi ~/flysync.ini
```

### 步骤3：执行安装校验与安装

使用 `fspm` 工具进行配置校验和安装。`fspm validate` 仅校验 `flysync.ini` 语法，不带任何参数。

```bash
# 校验配置文件语法
fspm validate

# 执行安装
fspm install
```

<strong>预期结果</strong>：校验通过后，安装命令会在用户 `profile` 脚本中更新环境变量，无需手动 `export` 复杂的环境变量。

### 步骤4：部署License

将获取的 `license.dat` 文件复制到安装目录下。

```bash
cp /path/to/license.dat /opt/kfs/install/
```

## 配置步骤

KFS的配置核心在于 `flysync.ini` 文件。源端配置为 `master`，目标端配置为 `slave`。以下提供标准配置模板及关键参数说明。

### 核心配置文件 `flysync.ini` 详解

<strong>源端（Master）配置示例：</strong>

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>目标端（Slave）配置示例：</strong>

```ini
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

### 关键参数说明

- <strong>端口配置</strong>：
    - `rmi-port`：默认 <strong>11000</strong>，用于RMI/JMX通信。
    - `kufl-port`：默认 <strong>3112</strong>，用于KUFL中间文件传输。
    - ⚠️ <strong>注意</strong>：示例中出现的 `11003` 或 `4754` 为自定义端口，非默认值。若端口冲突，需在配置中修改并确保两端一致。
- <strong>角色定义</strong>：
    - `role=master`：标识源端，负责解析源数据库日志。
    - `role=slave`：标识目标端，负责接收并写入数据。
- <strong>恢复参数</strong>：
    - `repl_auto_recovery_max_attempts`：最大重试次数，默认 <strong>30</strong>（示例值）。
    - `repl_auto_recovery_delay_interval`：重试延迟，默认 <strong>60s</strong>（示例值）。
    - `repl_auto_recovery_reset_interval`：重置间隔，默认 <strong>300s</strong>（示例值）。

💡 <strong>建议</strong>：在生产环境中，建议根据实际网络状况调整 `repl_auto_recovery_delay_interval`，避免因网络抖动导致频繁重试消耗资源。

### 配置验证

在启动服务前，务必再次执行校验命令。

```bash
fspm validate
```

<strong>预期结果</strong>：无错误提示，输出校验通过信息。

## 验证测试

配置完成后，启动同步服务并验证链路状态。

### 步骤1：启动同步服务

```bash
replicator start
```

<strong>预期结果</strong>：服务启动无报错，后台进程开始运行。

### 步骤2：检查进程状态

使用 `fsrepctl` 命令检查服务状态。

```bash
fsrepctl services
# 或检查特定服务状态
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `failure_record_file.log`。
- <strong>注意</strong>：不要使用 `running` 或 `active` 等非官方状态词。

### 步骤3：等待同步就绪

为确保服务完全就绪，可使用等待命令。

```bash
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：命令在60秒内返回成功，表示服务已进入在线同步状态。

### 步骤4：数据一致性简易验证

在源端插入测试数据，观察目标端是否出现相同数据。同时，可通过 `appliedLastSeqno` 增长和 `appliedLatency` 监控同步延迟。

<strong>预期结果</strong>：
- 目标端数据与源端一致。
- 同步延迟保持在毫秒级（最小延迟约50ms，具体取决于网络和数据量）。

## 常见问题

### Q: KFS 的默认通信端口是多少？如果与现有服务冲突怎么办？
A: 默认 RMI 端口为 <strong>11000</strong>，KUFL 端口为 <strong>3112</strong>。若冲突，需在 `flysync.ini` 中修改 `rmi-port` 和 `kufl-port`，并确保源端和目标端配置一致，同时检查防火墙策略。

### Q: 源端和目标端的 KFS 版本可以不一致吗？
A: 不建议。官方建议目标端 KFS 版本与源端一致（如均为 C4 版本），以避免潜在的兼容性问题或功能缺失。

### Q: KFS 支持哪些源端数据库？
A: 支持广泛，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。具体如 Oracle (10g-19c), MySQL (5.7/8.0), SQL Server (2008-2019), KingbaseES (V7-V9), 国产数据库, DB2, PostgreSQL, Kafka 等。

### Q: 如何验证同步链路是否正常工作？
A: 启动 KFS 服务后，检查进程状态为 `state: ONLINE`；在源端插入测试数据，观察目标端是否实时或准实时出现相同数据；查看日志文件 `fsrepsvc.log` 确认无同步错误。

### Q: KFS 对源端数据库性能有影响吗？
A: 影响极小。同步进程通过物理日志解析技术实现，对源系统 CPU 占用率通常在 <strong>5% 以内</strong>，对源业务侵入性低。

## 最佳实践

### 性能调优建议

- <strong>多线程并行</strong>：KFS支持多线程并行解析与入库，可根据数据量调整线程数，提升同步吞吐量。
- <strong>数据压缩</strong>：启用数据传输压缩（含KUFL中间文件存储/传输压缩），可有效降低网络带宽占用，尤其适用于跨地域同步场景。

### 高可用与断点续传配置

- <strong>断点续传</strong>：KFS具备断点续传能力，网络中断恢复后可从断点继续同步，确保数据完整性。
- <strong>高可用拓扑</strong>：若部署HA集群，需确保至少2台机器加1个可ping通的虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- ⚠️ <strong>注意</strong>：未达到半数节点在线时，HA不会选主。配置 `config.properties` 时，`nodeId`、`nodeLists`、`groupId`、`dataPath` 四个键必须准确填写，且与 `flysync.ini` 中的HA集群列表保持一致。

### 监控与告警集成建议

- <strong>可视化监控</strong>：利用KFS提供的可视化监控界面，实时查看同步延迟、吞吐量及错误率。
- <strong>日志监控</strong>：定期轮询 `replicator-user.log` 和 `failure_record_file.log`，设置告警阈值，及时发现同步异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
