# 金仓数据库生态｜Kingbase FlySync高可用部署实操指南

本文档旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，完成KFS高可用（HA）集群的标准化部署。KFS是一款基于[增量日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的异构数据同步软件，支持多种同步拓扑，能够实现端到端的事务级数据完整性。在高可用场景下，通过配置HA集群，可确保在主节点故障时服务自动切换，保障数据同步链路的连续性。

<strong>操作目标</strong>：在Linux环境下，完成KFS HA集群的安装、HA拓扑参数配置及服务状态验证，确保源端与目标端数据同步链路畅通且具备高可用能力。

<strong>适用环境</strong>：
- 操作系统：主流Linux发行版（如CentOS 7+/Ubuntu 18.04+）
- 数据库环境：源端与目标端支持多种主流关系型数据库、开源数据库及云数据库
- 网络环境：节点间网络互通，防火墙已放行必要端口

## 1. 环境准备

在开始安装前，需确保系统满足基础依赖，并规划好网络端口，避免与现有服务冲突。

### 1.1 系统依赖与前置检查

确保安装用户（如`kfs`）具有sudo权限，并检查Java环境。KFS依赖Java运行时环境，请确保已安装JDK 1.8或更高版本。

```bash
# 检查Java版本
java -version
```

<strong>预期结果</strong>：输出Java版本信息，版本号大于等于1.8。

### 1.2 网络端口规划与防火墙配置

KFS涉及多个服务端口，需在防火墙中开放相应端口。关键端口包括RMI端口、KUFL端口以及HA集群通信端口。

<strong>端口白名单参考</strong>：
- <strong>11000/11001</strong>：RMI/JMX监控端口
- <strong>3112</strong>：KUFL（Kingbase Unified Filter Layer）端口，用于源端日志解析
- <strong>8089/8090/8091</strong>：管控平台、服务中心、比对服务默认端口（具体以实际部署配置为准，示例中HA节点使用8081）

```bash
# 以iptables为例，开放必要端口
iptables -A INPUT -p tcp --dport 11000:11001 -j ACCEPT
iptables -A INPUT -p tcp --dport 3112 -j ACCEPT
iptables -A INPUT -p tcp --dport 8081 -j ACCEPT
```

<strong>预期结果</strong>：防火墙规则生效，节点间可通过上述端口通信。

⚠️ <strong>警告</strong>：请勿将HA示例端口8081与管控平台默认端口8089混淆。若环境中已使用8089，请调整KFS管控平台端口或HA节点端口，避免冲突。

## 2. 安装部署

KFS的安装采用命令行工具`fspm`，流程标准化，无需复杂图形界面配置。

### 2.1 同步服务安装与变量配置

1. 解压安装包至指定目录。
2. 在安装用户`$HOME`目录下创建`flysync.ini`配置文件。
3. 使用`fspm validate`校验配置，随后执行`fspm install`。

```bash
# 1. 解压安装包
tar -zxvf kfs_install_package.tar.gz

# 2. 创建并编辑 flysync.ini
vi ~/flysync.ini
# 填入基础配置，参考下方模板

# 3. 校验配置
fspm validate

# 4. 执行安装
fspm install
```

<strong>预期结果</strong>：`fspm validate`无报错；`fspm install`输出安装成功信息，并在安装目录下生成相关组件。

### 2.2 HA集群节点初始化

安装完成后，需将`license.dat`文件复制到安装目录，并启动同步服务。

```bash
# 复制License文件
cp license.dat /opt/kfs/install/

# 启动同步服务
replicator start
```

<strong>预期结果</strong>：服务启动命令返回成功，进程列表中可见相关Java进程。

## 3. 配置步骤

HA部署的核心在于`flysync.ini`和`config.properties`的正确配置，需严格区分源端集群与目标端集群。

### 3.1 HA集群拓扑参数配置

在`flysync.ini`中配置HA相关参数。注意：
- <strong>目标端</strong>：配置`repl_ha_local_cluster_*`系列参数。
- <strong>源端</strong>：配置`repl_ha_master_cluster_*`系列参数。
- <strong>节点格式</strong>：`IP:PORT::PRIORITY`，其中`-1::0`表示不参与选主的虚拟节点。

<strong>flysync.ini 配置示例（目标端）</strong>：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端HA集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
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

在HA包的`conf`目录下创建`config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>预期结果</strong>：配置文件语法正确，节点ID与列表一致。

### 3.2 数据源过滤与同步范围配置

通过`property=replicator.filter.replicate.do`指定同步的数据对象范围。例如，仅同步`flysync` schema下的对象。

<strong>验证方法</strong>：检查`flysync.ini`中`property`参数是否包含预期的表名或Schema名。

## 4. 验证测试

安装配置完成后，需验证服务状态及同步链路。

### 4.1 HA服务状态检查

使用`fsrepctl`命令检查服务状态。

```bash
# 检查所有服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service replicator status
```

<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 若为HA集群，需确保至少半数节点在线，否则不会发生主节点切换。
- 日志文件`fsrepsvc.log`中无严重错误。

### 4.2 同步链路连通性验证

在源端插入测试数据，观察目标端是否同步成功。

```sql
-- 源端插入测试数据
INSERT INTO flysync.test_table VALUES (1, 'test_data');
```

<strong>预期结果</strong>：
- 目标端`test_table`中查询到新增数据。
- 使用`fsrepctl status`查看`appliedLastSeqno`是否增长，`appliedLatency`保持在合理范围。

## 5. 常见问题

### Q：KFS HA集群中，RMI端口和KUFL端口的默认值分别是多少？配置时需要注意什么？
A：RMI端口默认值为<strong>11000</strong>，KUFL端口默认值为<strong>3112</strong>。配置时需确保防火墙已放行这些端口，且端口未被其他服务占用。若修改默认端口，需同步更新`flysync.ini`中的对应参数。

### Q：在配置HA节点地址时，`IP:PORT::PRIORITY`格式中，端口8081是用于什么服务？它与管控平台端口8089有何区别？
A：8081是HA集群节点间通信的示例端口，用于节点间的心跳和选举通信。8089是管控平台的默认Web端口，用于Web界面管理。<strong>两者服务不同，不可混用</strong>。若管控平台已使用8089，请调整HA节点端口或管控平台端口。

### Q：如何配置同步过滤规则，仅同步特定Schema（如`flysync.*`）下的数据？
A：在`flysync.ini`的对应数据源段（如`[mysql_master]`）中，添加或修改参数：`property=replicator.filter.replicate.do=flysync.*`。这将限制同步范围仅为`flysync` schema下的对象。

### Q：安装完成后，如何验证KFS HA服务是否已正常启动且节点间通信正常？
A：执行`fsrepctl services`，确认关键服务状态为`state: ONLINE`。同时检查`fsrepsvc.log`日志，确认无连接超时或握手失败错误。

### Q：如果同步服务启动失败，常见的日志排查路径和关键错误码有哪些？
A：主要日志路径为`/opt/kfs/install/logs/`下的`fsrepsvc.log`、`failure_record_file.log`和`replicator-user.log`。常见错误包括端口占用（Address already in use）、License无效或网络不通。请根据日志中的错误码定位问题。

## 6. 最佳实践

💡 <strong>建议</strong>：
1. <strong>监控日志文件</strong>：定期检查`fsrepsvc.log`和`failure_record_file.log`，及时发现同步异常。
2. <strong>HA节点数量</strong>：确保HA集群至少包含<strong>2台物理机器+1个虚拟节点</strong>，且虚拟节点不参与选主（优先级设为0或-1::0），以提供仲裁能力。
3. <strong>恢复参数调整</strong>：示例中的恢复参数（repl_auto_recovery_max_attempts=30, repl_auto_recovery_delay_interval=60s, repl_auto_recovery_reset_interval=300s）可根据实际网络状况调整，<strong>注意这些为示例值，需根据现场环境确认</strong>。
4. <strong>版本一致性</strong>：确保源端和目标端的KFS版本一致，避免因版本差异导致同步兼容性问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
