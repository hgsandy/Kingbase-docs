# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南｜数据同步软件

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/574e62d9-2865-4e17-8fd8-08863cd7b6e1.webp)

本文档面向已采购<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的部署实操指南。KFS是一款面向异构数据平台间实时、增量数据同步的产品，基于增量日志解析技术，支持亚秒级实时同步和断点续传。

<strong>操作目标</strong>：完成KFS基础环境搭建、异构链路配置及连通性验证，确保数据从源数据库（如Oracle、MySQL等）平滑、一致地同步至目标数据库（如KingbaseES）。

## 环境准备

在开始安装之前，必须确认源端和目标端数据库的前置条件，以及KFS运行所需的系统环境。

### 1. 系统与环境要求
KFS运行依赖于Java环境。建议部署在通用的Linux操作系统上，并安装官方兼容性列表推荐的JDK版本。<strong>具体JDK版本和OS发行版版本需参考官方兼容性列表确认</strong>，不确定的环境建议先进行小规模测试。

### 2. 数据库前置检查
异构同步的核心在于日志解析，因此源端和目标端的配置至关重要：
- <strong>源端</strong>：必须开启归档日志或增量日志模式（如Oracle的Archive Log、MySQL的Binlog），并授予同步账号足够的读取权限。
- <strong>目标端</strong>：需具备写入权限，并确保目标库结构已初始化或允许KFS自动创建对象。
- <strong>JDBC驱动</strong>：准备对应数据库版本的JDBC驱动JAR包（例如连接KingbaseES需`kingbase8-8.6.0.jar`）。

### 3. 网络与端口规划
KFS各组件间通信依赖特定端口，需在防火墙中放行。根据官方默认配置：
- <strong>RMI端口</strong>：默认 `11000`，用于服务注册与发现。
- <strong>KUFL端口</strong>：默认 `3112`，用于日志捕获与分发。
- <strong>管控平台端口</strong>：默认 `8089`（需参考具体部署文档确认）。
- <strong>服务中心端口</strong>：默认 `8090`。
- <strong>比对服务端口</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：请确保这些端口未被其他服务占用，且源端和目标端数据库端口（如MySQL 3306、KingbaseES 54321等）对KFS部署节点网络可达。

## 安装部署

本节介绍KFS的标准安装流程。请确保以非root用户（如`kfsadmin`）执行以下操作。

### 1. 软件包上传与解压
将KFS安装包上传至目标服务器，并解压至工作目录：

```bash
# 示例命令，具体包名以实际版本为准
tar -zxvf kingbase_flysync_installer.tar.gz -C /opt/kfs/
```

### 2. 基础组件安装与配置
KFS的核心组件是`replicator`。安装前需编写配置文件 `flysync.ini`。

<strong>步骤 2.1：编写 flysync.ini</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini`，配置安装目录、RMI端口及HA集群信息。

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

<strong>步骤 2.2：执行安装校验</strong>
使用 `fspm` 工具校验配置文件的语法正确性。

```bash
# 进入安装目录下的bin目录执行
cd /opt/kfs/install/bin
./fspm validate
```

<strong>预期结果</strong>：校验通过，无报错信息。

<strong>步骤 2.3：执行安装</strong>
校验通过后，执行安装命令：

```bash
./fspm install
```

<strong>步骤 2.4：部署License</strong>
将获取的 `license.dat` 文件复制到安装目录：

```bash
cp license.dat /opt/kfs/install/
```

<strong>步骤 2.5：启动服务</strong>
启动Replicator服务：

```bash
./replicator start
```

<strong>预期结果</strong>：服务启动成功，日志中无ERROR级别报错。

## 配置步骤

KFS的配置核心在于定义源端（Master）和目标端（Slave）的角色、连接信息及异构映射规则。

### 1. 角色与连接配置
在 `flysync.ini` 中，通过 `[mysql_master]` 和 `[kes_slave]` 段定义源和目标。
- <strong>源端</strong>：设置 `role=master`，配置 `replication-host` 为源数据库地址，`datasource-type` 为对应类型（如`mysql`、`oracle`）。
- <strong>目标端</strong>：设置 `role=slave`，配置 `replication-host` 为目标数据库地址，`datasource-type` 为`kingbase`。

⚠️ <strong>警告</strong>：`replication-password` 需使用强密码，并在生产环境中通过加密方式管理，避免明文存储。

### 2. 异构映射与转换
KFS支持丰富的数据转换功能，可在配置中定义：
- <strong>对象映射</strong>：支持模式名、表名、列名的映射规则。例如，将源库的 `user_info` 映射为目标库的 `t_user_info`。
- <strong>大小写转换</strong>：可配置自动转换标识符的大小写，以兼容不同数据库的默认行为。
- <strong>过滤规则</strong>：通过 `property=replicator.filter.replicate.do` 指定同步范围，支持按表、列过滤。
- <strong>标记列</strong>：支持添加时间戳或操作类型列，便于数据追踪。

<strong>💡 建议</strong>：对于异构同步，建议在配置初期明确 `dbselector.db` 指向的逻辑库，并通过 `replicator.filter.replicate.do` 精确控制同步对象，避免全库同步带来的性能损耗。

### 3. 高可用（HA）配置
若部署高可用架构，需在 `flysync.ini` 和 `config.properties` 中同步配置HA参数。
- `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 必须列出同一集群的全部节点。
- `config.properties` 中的 `nodeId` 和 `nodeLists` 需与 `flysync.ini` 中的HA节点列表保持一致。
- <strong>虚拟节点</strong>：至少2台物理机器加1个虚拟节点，虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

## 验证测试

部署完成后，需通过以下步骤验证链路通畅性和数据一致性。

### 1. 组件状态检查
使用 `fsrepctl` 命令检查服务状态：

```bash
./fsrepctl services
```

<strong>预期结果</strong>：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需查看 `fsrepsvc.log` 排查原因。

### 2. 链路连通性测试
执行等待命令，确认服务能否在限定时间内上线：

```bash
./fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：命令返回成功，表示Replicator进程已正常启动并注册。

### 3. 数据同步验证
- <strong>延迟监控</strong>：在源端插入测试数据，观察目标端同步延迟。KFS最小同步延迟可达 <strong>50ms</strong>，正常情况下应接近此值。
- <strong>状态监控</strong>：通过 `fsrepctl status` 查看 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否稳定。
- <strong>数据校验</strong>：
    - <strong>手动校验</strong>：执行手动校验任务，对比源和目标表的数据行数。
    - <strong>自动校验</strong>：配置定时校验任务，支持大表分片校验。
    - <strong>差异修复</strong>：若发现差异，KFS支持自动修复或出错跳过。

<strong>💡 建议</strong>：在生产环境初期，建议开启高频手动校验，确认数据一致性后再切换到自动校验模式，以建立信任基线。

## 常见问题

### Q：JDBC驱动加载失败怎么办？
<strong>A</strong>：检查 `flysync.ini` 中 `datasource-mysql-conf` 或类似配置指向的驱动路径是否正确；确认JAR包版本与数据库版本匹配；检查文件权限是否允许KFS运行用户读取。

### Q：源端日志解析失败？
<strong>A</strong>：确认源端数据库已开启归档/增量日志模式；检查同步账号是否有读取日志的权限；查看 `replicator-user.log` 中的具体错误码，确认日志格式是否被KFS支持。

### Q：同步延迟过高？
<strong>A</strong>：检查网络带宽是否瓶颈；确认源端数据库CPU占用率，KFS同步进程CPU占用应控制在 <strong>5%以内</strong>，若过高需优化源端查询或增加资源；检查目标端写入性能。

### Q：断点续传失效？
<strong>A</strong>：确认源端归档日志未被意外删除或未保留足够时间；检查目标端是否因网络中断导致进程挂起；确认KFS版本支持当前数据库版本的断点续传特性。

### Q：如何验证同步链路是否正常工作？
<strong>A</strong>：1. 检查Replicator进程状态为 `ONLINE`；2. 查看同步延迟监控（应接近50ms）；3. 执行手动校验任务，对比源和目标表的数据行数及关键字段内容；4. 查看同步日志是否有报错。

## 最佳实践

### 1. 异构数据校验策略
KFS支持自动、手动和定时校验。建议在生产环境中配置 <strong>定时周期校验</strong>，并启用大表分片校验功能。对于关键业务表，建议每日执行一次全量比对，利用自动修复或跳过机制处理微小差异，确保数据一致性。

### 2. 高可用架构建议
- <strong>节点数量</strong>：HA集群至少包含2台物理机器和1个虚拟节点，确保达到半数节点在线即可选主。
- <strong>故障恢复</strong>：KFS支持节点故障重启自动恢复，`repl_auto_recovery_max_attempts` 默认30次，`repl_auto_recovery_delay_interval` 默认60秒。若遇主备切换，KFS支持断点续传，无需重新全量同步。
- <strong>拓扑选择</strong>：根据业务场景选择拓扑。同城灾备推荐 <strong>一对一</strong> 或 <strong>一对多</strong>；数据集中共享推荐 <strong>多对一</strong>；跨地域同步可考虑 <strong>级联</strong> 拓扑以降低源端压力。

<strong>💡 建议</strong>：在配置HA时，务必确保 `flysync.ini` 和 `config.properties` 中的节点列表完全一致，避免因配置不一致导致选主失败或脑裂。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
