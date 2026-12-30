# 金仓数据库生态｜Kingbase FlySync异构数据同步与分发部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/20c36436-a828-4045-b0c7-9f88f8e86163.webp)

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份落地操作指南。本指南聚焦于“数据分发”场景，特别是“一对多”和“级联”拓扑结构的配置与验证。通过本文，读者将掌握KFS的基础安装、HA高可用部署、异构数据源配置以及链路验证方法，确保数据同步任务稳定运行。

## 1. 操作目标与适用环境

KFS是一款面向异构数据平台间实现实时、增量数据同步的产品，支持数据集中共享与分发。其核心目标是在复杂的异构环境中，建立高可靠、低延迟的数据链路。

<strong>适用场景</strong>：
- 异构数据平台间的实时、增量数据同步与分发。
- 需要高可靠、断点续传及数据校验能力的业务场景。
- 构建一对一、一对多、多对一或级联等多种同步拓扑结构。

<strong>核心能力</strong>：
- <strong>异构支持</strong>：广泛支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>高可用</strong>：支持HA部署，确保服务连续性。
- <strong>可视化</strong>：提供可视化管控平台，便于监控与管理。

## 2. 环境准备

在开始安装前，请确保满足以下环境与前置条件。

### 2.1 系统要求与依赖项
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, RedHat 7/8, Ubuntu 18.04/20.04等）。
- <strong>Java环境</strong>：确保系统已安装JDK 8或更高版本，并配置好`JAVA_HOME`环境变量。
- <strong>数据库兼容性</strong>：
  - <strong>源端</strong>：支持多种主流关系型数据库、开源数据库及云数据库。
  - <strong>目标端</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
  - *注意：具体兼容性建议联系厂商确认，确保源端和目标端驱动包齐全。*

### 2.2 前置检查清单
1. <strong>网络连通性</strong>：确保KFS服务器与源端、目标端数据库服务器之间网络互通。
2. <strong>端口预留</strong>：
  - <strong>HA组件默认端口</strong>：<strong>8081</strong>（HA节点间通信）。
  - *⚠️警告：请确保上述端口未被其他进程占用，避免端口冲突导致服务启动失败。*
3. <strong>磁盘空间</strong>：预留足够空间用于安装文件、日志文件及临时数据缓冲。
4. <strong>用户权限</strong>：建议使用非root用户（如`kfs`）进行安装和运行，并确保该用户对安装目录有读写权限。

## 3. 安装部署

本节介绍KFS的基础安装及HA高可用部署步骤。

### 3.1 基础安装包部署

1. <strong>解压安装包</strong>：
   将KFS安装包上传至服务器，并解压到指定目录。
   ```bash
   tar -zxvf flysync-<version>.tar.gz -C /opt/kfs/
   ```

2. <strong>配置环境变量</strong>：
   编辑`~/.bash_profile`，添加KFS安装路径。
   ```bash
   export PATH=<install-directory>/bin:$PATH
   ```
   执行`source ~/.bash_profile`使配置生效。

### 3.2 HA高可用部署

KFS支持HA部署，需配置`flysync.ini`文件。以下是HA部署的关键配置示例。

1. <strong>创建配置文件</strong>：
   在安装用户`$HOME`目录下创建`flysync.ini`。

2. <strong>配置HA参数</strong>：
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
   *注意：`repl_ha_local_cluster_server_lists`配置目标集群成员，`repl_ha_master_cluster_server_lists`配置源集群成员，两者不得混列。*

3. <strong>HA配置文件</strong>：
   在HA包`conf`目录下创建`config.properties`：
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```

4. <strong>执行安装与启动</strong>：
   ```bash
   fspm validate
   fspm install
   cp license.dat /opt/kfs/install/
   replicator start
   ```

### 3.3 验证安装

执行以下命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：
- 看到`state: ONLINE`表示服务正常启动。
- 检查HA节点端口<strong>8081</strong>是否监听正常。

## 4. 配置步骤：数据分发拓扑

KFS支持丰富的同步拓扑结构，本节介绍“一对多”和“级联”配置。

### 4.1 源端与目标端资源注册

在可视化管控平台或通过命令行注册数据源。
- <strong>源端</strong>：配置多种主流数据库连接信息。
- <strong>目标端</strong>：配置需要同步到的异构数据库连接信息。

### 4.2 配置“一对多”分发任务

“一对多”拓扑适用于一个源数据需要分发到多个目标系统的场景。

1. <strong>创建同步任务</strong>：
   在管控平台创建同步任务，选择“一对多”拓扑。
2. <strong>配置源端</strong>：
   指定唯一的源数据库连接。
3. <strong>配置目标端</strong>：
   添加多个目标数据库连接，指定各自的目标表结构。
4. <strong>关键参数</strong>：
   - <strong>同步批大小</strong>：根据网络带宽和目标端负载调整。
   - <strong>重试机制</strong>：设置合理的重试次数和间隔，应对网络波动。

### 4.3 配置“级联”分发任务

“级联”拓扑适用于数据需要逐级同步的场景，如源->中心->边缘。

1. <strong>配置第一跳</strong>：
   源端 -> 中心节点。
2. <strong>配置后续跳</strong>：
   中心节点作为源端，配置到边缘节点的目标端。
3. <strong>注意事项</strong>：
   - 确保每一跳的源端和目标端连接配置正确。
   - 监控每一跳的同步延迟，避免累积延迟过高。

## 5. 验证测试

配置完成后，必须进行严格的验证测试。

### 5.1 链路健康检查

- <strong>命令验证</strong>：
   ```bash
   fsrepctl wait -state ONLINE -limit 60
   ```
   <strong>预期结果</strong>：在60秒内看到`state: ONLINE`输出。

- <strong>可视化平台监控</strong>：
   登录管控平台，查看同步任务状态。
   <strong>预期结果</strong>：任务状态显示为“运行中”，无报错信息。

### 5.2 数据一致性校验

KFS支持数据校验功能，确保源端与目标端数据一致。

1. <strong>执行校验任务</strong>：
   在管控平台触发数据校验任务。
2. <strong>查看校验结果</strong>：
   <strong>预期结果</strong>：校验结果显示“一致”，无差异记录。

### 5.3 性能基线观察

- <strong>同步延迟</strong>：
   KFS具备“亚秒”级同步能力。
   <strong>验证方法</strong>：在源端插入测试数据，观察目标端出现该数据的时间差，应小于1秒。
- <strong>吞吐量</strong>：
   根据实际硬件配置和网络环境，观察同步吞吐量是否满足业务需求。
   *注意：具体吞吐量指标需结合版本/组件确认，不同硬件配置下性能表现可能不同。*

## 6. 常见问题

### Q：HA节点无法通信或端口冲突（8081等）？
A：检查防火墙是否放行HA组件默认端口<strong>8081</strong>，以及`flysync.ini`中配置的节点地址和端口是否正确。确保节点间网络互通。

### Q：异构数据源连接失败（驱动或权限问题）？
A：检查驱动包是否齐全，数据库账号是否具有读取权限（源端）和写入权限（目标端）。确认连接字符串和端口号正确。

### Q：同步延迟过高或中断排查？
A：检查网络带宽和延迟，调整同步批大小。查看`fsrepsvc.log`和`replicator-user.log`日志，排查是否有报错信息。利用断点续传功能，链路恢复后自动继续同步。

### Q：可视化平台登录异常？
A：检查管控平台服务是否启动，默认HTTP端口是否被占用。确认浏览器兼容性，清除缓存后重试。

### Q：版本兼容性报错处理？
A：确认源端和目标端数据库版本是否在KFS支持列表中。如需升级或降级，请联系厂商确认具体兼容性。

## 7. 最佳实践

💡 <strong>建议</strong>：
- <strong>网络与防火墙策略</strong>：提前规划好端口白名单，包括<strong>8081</strong>（HA）等，避免后续配置时因网络问题导致故障。
- <strong>异构数据映射注意事项</strong>：在进行异构数据同步时，注意数据类型转换，特别是时间戳、大字段等类型，建议在测试环境充分验证。
- <strong>监控与告警配置</strong>：充分利用可视化管控平台的监控功能，配置同步延迟、任务失败等告警规则，及时发现并处理问题。

通过遵循本指南，您可以快速完成KFS的安装与配置，实现稳定高效的数据分发。如有更多疑问，建议查阅官方文档或联系技术支持。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
