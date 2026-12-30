# 金仓数据库生态｜Kingbase FlySync部署指南：异构数据同步链路搭建

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)是一款基于[物理日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的异构数据同步工具，专为解决异地容灾、数据集中共享及实时数据集成场景设计。本文档面向已采购KFS的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。通过本指南，您将掌握KFS在多种操作系统（中标麒麟、银河麒麟、Linux、Windows）及硬件架构（X86、龙芯、飞腾、鲲鹏）上的标准部署流程，并成功搭建从源端异构数据库到目标端的实时同步链路。

<strong>操作目标</strong>：完成KFS核心组件安装、配置异构数据源连接、启用高可用（HA）模式，并验证数据同步链路的连通性与状态。<strong>适用环境</strong>：Linux/Windows服务器，源端与目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。

## 1. 操作目标与环境准备

在开始部署前，需明确KFS的定位：它是独立于数据库运行的数据集成平台，与KingbaseES（KES）互补，不承载业务数据存储与查询。KFS支持多种主流数据库及数据源之间的任意方向实时移动流转。

<strong>1.1 操作目标</strong>
本次部署的核心目标是建立稳定的实时同步链路。KFS通过解析源端物理日志，实现增量数据的实时捕获与回放，保证数据不丢失、状态可监控、流转数据量可统计。

<strong>1.2 环境准备清单</strong>
*   <strong>操作系统</strong>：中标麒麟、银河麒麟、其他Linux发行版或Windows Server。
*   <strong>硬件架构</strong>：X86、龙芯、飞腾、鲲鹏等CPU体系结构。
*   <strong>网络要求</strong>：确保源数据库、目标数据库与KFS服务器之间网络互通，防火墙开放必要端口（详见第3节）。
*   <strong>数据库用户</strong>：源端需具备读取日志权限及同步账号（如`sync_user`），目标端需具备DML执行权限。
*   <strong>磁盘空间</strong>：预留足够空间用于安装目录、日志文件及临时数据。

💡 <strong>建议</strong>：在部署前，务必确认源端数据库已开启归档日志（Archive Log）或等效的物理日志功能，这是KFS进行实时同步的前提条件。

## 2. 安装部署指南

KFS的手动部署包包含四个核心组件：服务中心、管控平台、比对服务和同步程序。安装过程需遵循严格的顺序，确保各组件正确注册。

<strong>2.1 组件解压与目录规划</strong>

假设安装用户为`kfs_user`，安装目录规划为`/opt/kfs`。请依次解压以下四个安装包：

```bash
# 1. 解压服务中心 (Manager)
tar -zxvf KingbaseFlySync-V00XR00XC00X-manager.tar.gz -C /opt/kfs/

# 2. 解压管控平台 (Console)
tar -zxvf KingbaseFlySync-V00XR00XC00X-console.tar.gz -C /opt/kfs/

# 3. 解压比对服务 (Compare)
tar -zxvf KingbaseFlySync-V00XR00XC00X-compare.tar.gz -C /opt/kfs/

# 4. 解压同步程序 (Replicator)
tar -zxvf KingbaseFlySync-V00XR00XC00X-replicator.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs`目录下应包含`manager`、`console`、`compare`、`replicator`四个子目录，且内部结构完整。

<strong>2.2 关键组件初始化</strong>

安装前需生成并校验配置文件。KFS使用`fspm`工具进行生命周期管理。

```bash
# 1. 进入安装目录
cd /opt/kfs

# 2. 生成默认配置文件 flysync.ini
# 注意：fspm validate 仅校验 flysync.ini，不带其他参数
./fspm validate

# 3. 执行安装，更新环境变量
./fspm install
```

⚠️ <strong>警告</strong>：`fspm install`会更新当前用户的`.bash_profile`或等效配置文件，请确保当前用户拥有写入权限。安装完成后，需重新加载环境变量：
```bash
source ~/.bash_profile
```

<strong>预期结果</strong>：执行`fspm validate`无报错；`fspm install`提示安装成功，且`~/.bash_profile`中包含KFS相关路径配置。

<strong>2.3 授权与启动</strong>

将合法的`license.dat`文件复制到安装目录，并启动同步服务。

```bash
# 复制许可证文件
cp license.dat /opt/kfs/install/

# 启动 replicator 服务
replicator start

# 验证服务状态
fsrepctl services
```

<strong>预期结果</strong>：`fsrepctl services`输出中，`replicator`服务的`state`应为`ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志`fsrepsvc.log`。

## 3. 配置异构同步链路

KFS的核心配置集中在`flysync.ini`文件中。需分别配置源端（Master）和目标端（Slave）的连接参数、HA集群信息及同步过滤规则。

<strong>3.1 核心配置文件解析</strong>

`flysync.ini`包含`[defaults]`、源端服务段（如`[mysql_master]`）和目标端服务段（如`[kes_slave]`）。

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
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

<strong>关键参数说明</strong>：
*   <strong>端口</strong>：`rmi-port`默认11000，`kufl-port`默认3112。管控平台默认8089，服务中心默认8090，比对服务默认8091。
*   <strong>HA配置</strong>：`repl_ha_local_cluster_*`用于目标端集群，`repl_ha_master_cluster_*`用于源端集群。节点ID格式为`IP:PORT::PRIORITY`。
*   <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`为默认值，示例中的其他值仅供参考。

<strong>3.2 高可用（HA）配置约束</strong>

HA部署需满足以下硬约束：
1.  <strong>节点数量</strong>：至少2台物理机器 + 1个虚拟节点。虚拟节点`nodeId`端口写`-1`（如`DB_HOST:-1::0`），仅参与仲裁，不承载同步。
2.  <strong>列表一致性</strong>：`repl_ha_local_cluster_server_lists`、`repl_ha_master_cluster_server_lists`与`config.properties`中的`nodeLists`必须列出同一集群的全部节点，成员集合完全一致。
3.  <strong>选主逻辑</strong>：未达到半数节点在线时，HA不会进行选主切换。

💡 <strong>建议</strong>：在修改HA配置前，务必核对`config.properties`中的`groupId`、`nodeId`、`nodeLists`与`flysync.ini`中的HA键值是否对应，避免源端和目标端机器混列。

<strong>3.3 同步范围与过滤配置</strong>

默认情况下，KFS会解析所有表对象的DML语句。若需指定同步范围，使用`property=replicator.filter.replicate.do`。例如，`flysync.*`表示仅同步`flysync`库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 4. 验证测试与链路监控

部署完成后，需通过命令行工具验证服务状态及链路连通性。

<strong>4.1 服务状态验证</strong>

执行以下命令查看服务详细状态：

```bash
# 查看特定服务状态
fsrepctl -service replicator status
```

<strong>预期结果</strong>：输出中应包含`state: ONLINE`。同时观察`appliedLastSeqno`是否持续增长，`appliedLatency`是否在合理范围内。若状态为`OFFLINE`或`ERROR`，请检查`replicator-user.log`和`failure_record_file.log`。

<strong>4.2 同步链路连通性测试</strong>

使用`fsrepctl wait`命令等待服务进入ONLINE状态，确保链路就绪：

```bash
# 等待服务进入ONLINE状态，超时时间设为60秒
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：命令返回成功，表示同步服务已就绪并准备接收数据。此时可在源端插入测试数据，观察目标端是否实时同步。

## 5. 常见问题与最佳实践

<strong>5.1 高频故障排查</strong>

Q: KFS 支持哪些具体的数据库版本作为源端和目标端？
A: 源端支持多种主流关系型数据库、开源数据库及云数据库；目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体版本细节请参考[企业版文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)。

Q: 部署 KFS 时需要准备哪些核心组件包？
A: 需要解压并安装四个组件：服务中心 (`manager`), 管控平台 (`console`), 比对服务 (`compare`), 同步程序 (`replicator`)。

Q: KFS 的默认通信端口是多少？如何修改？
A: 默认 `rmi-port` 为 11000，`kufl-port` 为 3112。HA 默认端口为 8081。管控平台默认 8089，服务中心默认 8090，比对服务默认 8091。这些端口在配置文件中定义，可根据实际环境防火墙策略进行调整。

Q: 如何配置 KFS 实现高可用 (HA) 部署？
A: 在 `config.properties` 中配置 `nodeId`，格式为 `IP:8081::优先级`。优先级数字越大，该节点在故障切换时越优先成为主机。同时需配置集群节点列表等 HA 相关参数，确保源端和目标端集群列表不混列。

Q: 如何指定只同步特定表或特定库的数据？
A: 使用参数 `property=replicator.filter.replicate.do`。例如，设置为 `flysync.*` 则只同步 `flysync` 库下的所有表。默认情况下，若不配置此参数，KFS 会解析所有表对象的 DML 语句。

<strong>5.2 项目落地最佳实践</strong>

*   <strong>平滑迁移</strong>：利用KFS支持的双轨并行解决方案，可实现无中间库的平滑迁移，业务切换风险更低。
*   <strong>容灾场景</strong>：KFS适用于单向主备、双中心双活、多中心多活等容灾场景，以及湖仓实时汇聚等数据集成场景。
*   <strong>监控告警</strong>：定期检查`fsrepsvc.log`和`failure_record_file.log`，结合管控平台监控数据流转量，及时发现同步延迟或中断问题。

💡 <strong>建议</strong>：在生产环境中，建议定期备份`flysync.ini`和`config.properties`，并在变更配置前进行`fspm validate`校验，避免因配置错误导致同步服务无法启动。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
