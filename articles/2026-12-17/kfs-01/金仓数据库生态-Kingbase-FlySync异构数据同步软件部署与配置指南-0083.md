# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置指南

本文档旨在为已采购 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师提供标准化的部署与配置指南。KFS是一款独立于数据库运行的实时数据同步软件，不承载业务数据存储与查询，专注于异构数据源之间的[增量日志解析](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)、断点续传及数据一致性校验。通过本指南，读者将掌握从环境准备、服务安装、HA集群配置到链路验证的全流程操作，确保在同城/异地灾备、数据库平滑迁移等场景中实现高效、可靠的数据集成。

## 1. 操作目标与适用环境

本指南的操作目标是完成KFS服务的安装、基础配置及高可用（HA）集群搭建，并验证源端至目标端的同步链路连通性。

<strong>适用环境说明</strong>：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7+、Ubuntu 18.04+等）。
- <strong>数据库源端/目标端</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括Oracle、MySQL、SQL Server、KingbaseES、PostgreSQL等。
- <strong>网络要求</strong>：同步节点间需保证低延迟、高带宽的网络连接，确保增量日志传输稳定。

## 2. 环境准备

在开始安装前，请确保目标服务器满足以下前置条件，以避免后续服务启动失败或同步异常。

1. <strong>系统依赖检查</strong>：
   确保系统已安装必要的依赖库（如glibc、libaio等）。执行以下命令检查基础环境：
   ```bash
   # 检查Java环境，KFS管控平台通常依赖Java
   java -version
   ```
   预期结果：输出Java版本信息，建议版本为JDK 1.8或更高。

2. <strong>权限与目录规划</strong>：
   - 建议使用专用用户（如`kfsuser`）运行KFS服务，避免使用root。
   - 规划安装目录，例如 `/opt/kfs/install`。
   - 确保该目录具有读写权限。

3. <strong>数据库日志模式检查</strong>：
   - <strong>Oracle</strong>：需开启归档模式（Archive Log）及补充日志（Supplemental Log）。
   - <strong>MySQL</strong>：需开启Binlog，且格式为`ROW`。
   - <strong>KingbaseES/PostgreSQL</strong>：需开启WAL日志，并配置`wal_level = logical`。
   - <strong>SQL Server</strong>：需启用数据库快照或事务日志备份。

   ⚠️ <strong>警告</strong>：若源端数据库未开启相应的日志捕获模式，KFS将无法解析增量数据，导致同步链路无法启动或数据缺失。

## 3. 安装部署

KFS的安装基于命令行工具`fspm`进行包管理。请严格按照以下步骤执行。

### 3.1 解压与初始化

将安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。

```bash
# 假设安装包为 kfs-installer.tar.gz
tar -xzf kfs-installer.tar.gz
cd kfs-installer
```

### 3.2 配置 flysync.ini

在安装目录下创建或编辑 `flysync.ini` 配置文件。该文件定义了服务角色、端口及同步参数。

<strong>关键配置项说明</strong>：
- `install-directory`：KFS安装根目录。
- `rmi-port`：RMI通信端口，<strong>默认值为 11000</strong>。
- `kufl-port`：KUFL（Kingbase Unified File Log）端口，用于增量日志传输，<strong>默认值为 3112</strong>。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他HA相关配置将在后续章节详述
```

### 3.3 校验与安装

使用`fspm`工具校验配置并安装服务。

```bash
# 1. 校验配置文件的语法正确性
./fspm validate

# 2. 执行安装
./fspm install
```

<strong>预期结果</strong>：
- `validate` 命令执行后无报错输出。
- `install` 命令执行后，提示服务注册成功，并自动生成 `profile-script` 中指定的环境变量脚本（如 `~/.bash_profile`）。

### 3.4 启动服务

1. 复制有效的 `license.dat` 文件到安装目录的 `license` 文件夹下。
2. 启动复制服务：

```bash
# 启动服务
./replicator start

# 查看服务状态
./fsrepctl services
```

<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

## 4. 配置步骤

### 4.1 同步基础配置

在 `flysync.ini` 中配置源端（Master）和目标端（Slave）的连接信息。

<strong>源端配置示例（MySQL）</strong>：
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
# 同步范围控制：仅同步 flysync 库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>目标端配置示例（KingbaseES）</strong>：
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

### 4.2 HA集群配置

为实现高可用，需配置HA集群。KFS的HA配置分为两部分：`flysync.ini` 中的集群成员列表和 `config.properties` 中的节点标识。

<strong>步骤 1：配置 flysync.ini 中的HA参数</strong>

```ini
[defaults]
# 目标端HA集群配置
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
# 格式：IP:端口::优先级
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>步骤 2：配置 HA 包 conf 目录下的 config.properties</strong>

此文件仅包含四个核心键，<strong>不得</strong>放入其他参数。

```properties
dataPath=../data
groupId=kfsha_target
# nodeId 格式：IP:端口::优先级
nodeId=DB_HOST:8081::100
# nodeLists 列出集群所有成员，必须与 flysync.ini 中的列表一致
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：
- `nodeId` 和 `nodeLists` 仅在 `config.properties` 中使用；`flysync.ini` 中使用的是 `repl_ha_local_cluster_*` 键。
- 源端和目的端的集群成员列表不得混淆。
- 虚拟节点（不参与选主）的端口应写为 `-1`，例如 `DB_HOST:-1::0`。
- <strong>HA至少需要2台物理机器加1个虚拟节点</strong>，且需达到半数节点在线才能进行主节点切换。

### 4.3 管控平台接入

KFS提供统一的可视化管控平台，默认HTTP端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。

- 访问地址：`http://<管控平台IP>:8089`
- 通过管控平台可直观查看同步拓扑、配置同步任务及监控延迟。

## 5. 验证测试

配置完成后，需进行多维度验证以确保同步链路正常。

### 5.1 服务状态验证

执行以下命令检查服务是否在线：

```bash
./fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
- 输出中包含 `state: ONLINE`。
- 若使用 `fsrepctl services`，应看到所有组件状态均为 `ONLINE`。

### 5.2 链路连通性验证

使用等待命令确认服务是否稳定在线：

```bash
# 等待服务进入ONLINE状态，超时时间设为60秒
./fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：
- 命令返回成功，无超时错误。

### 5.3 数据一致性比对

1. 在源端和目标端插入测试数据。
2. 等待同步延迟消除（观察 `appliedLatency` 接近0）。
3. 使用KFS内置的比对服务或管控平台功能进行数据校验。

<strong>预期结果</strong>：
- 比对结果显示源端与目标端数据一致。
- 日志文件 `replicator-user.log` 中无报错信息。

## 6. 常见问题

### Q：端口冲突如何处理？
A：KFS默认使用 RMI 11000、KUFL 3112、管控平台 8089 等端口。若冲突，需在 `flysync.ini` 和 `config.properties` 中修改对应端口，并确保防火墙放行新端口。

### Q：数据库日志模式未开启怎么办？
A：检查源端数据库日志配置。Oracle需开启归档和补充日志；MySQL需开启Binlog并设为ROW格式；KingbaseES/PostgreSQL需设置 `wal_level = logical`。修改后需重启数据库或重新捕获日志。

### Q：HA集群节点通信失败如何排查？
A：
1. 检查 `flysync.ini` 和 `config.properties` 中的节点IP和端口是否一致。
2. 确保所有节点间网络互通。
3. 检查是否满足半数节点在线条件。若节点数不足，HA不会触发切换。

### Q：同步延迟过高如何分析？
A：
1. 检查网络带宽是否饱和。
2. 查看 `appliedLastSeqno` 的增长速度。
3. 检查源端数据库负载及日志生成速度。
4. 确认目标端写入性能是否瓶颈。

### Q：管控平台登录异常？
A：
1. 确认管控平台服务是否启动（端口8089）。
2. 检查浏览器兼容性，建议使用Chrome或Firefox。
3. 清除浏览器缓存后重试。

## 7. 最佳实践

💡 <strong>建议</strong>：
- <strong>生产环境资源规划</strong>：根据数据量级规划服务器资源。例如，在1C2G环境下，增量同步能力约为文档给出的吞吐口径/天；全量搬迁能力约为文档给出的全量搬迁口径。请根据实际业务量评估是否需要扩容。
- <strong>高可用集群部署</strong>：HA集群至少包含2台物理节点和1个虚拟仲裁节点。虚拟节点不参与数据同步，仅参与选主，确保在节点故障时能快速恢复。
- <strong>监控与告警</strong>：利用KFS管控平台配置告警规则，对服务状态（OFFLINE/ERROR）、同步延迟（appliedLatency）及数据不一致进行实时监控，确保故障及时发现。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
