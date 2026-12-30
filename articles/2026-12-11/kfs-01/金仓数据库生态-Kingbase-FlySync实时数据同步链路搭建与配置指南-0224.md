# 金仓数据库生态｜Kingbase FlySync实时数据同步链路搭建与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a58e7ac5-9326-40ee-a223-51ef4ee95d1a.webp)

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份标准化的实时数据同步链路搭建指南。KFS是一款基于增量日志解析技术的异构数据同步软件，支持多种同步拓扑与容灾场景，具备高可用（HA）部署能力，并提供详细的监控与审计功能。

<strong>适用环境</strong>：Linux操作系统，源端与目标端为多种主流关系型数据库、开源数据库、云数据库及消息队列。本文以MySQL源端至KingbaseES目标端的典型场景为例，演示从环境准备、安装部署、配置到验证的全流程。

<strong>预期成果</strong>：完成KFS服务端与管控平台的部署，建立稳定的CDC（Change Data Capture）同步链路，实现数据从源端到目标端的实时同步，并具备故障自动恢复能力。

## 1. 环境准备

### 1.1 系统与环境要求

在开始安装前，请确保运行KFS的服务节点满足以下基本条件：
*   <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, RedHat 7/8, Ubuntu 18.04/20.04等）。
*   <strong>Java环境</strong>：KFS服务端依赖Java运行环境，建议安装JDK 1.8或更高版本。
*   <strong>网络连通性</strong>：确保KFS服务端、管控平台节点、源数据库和目标数据库之间的网络互通，特别是需要同步链路涉及的端口（如RMI、KUFL、数据库监听端口等）在白名单内。

### 1.2 数据库源端/目标端前置检查

不同数据库开启CDC同步所需的配置不同，请根据实际源端类型进行前置检查。

<strong>MySQL源端示例</strong>：
需确保MySQL开启了二进制日志（Binary Log），且格式为ROW。
```sql
-- 检查binlog格式
SHOW VARIABLES LIKE 'binlog_format';
-- 检查server_id
SHOW VARIABLES LIKE 'server_id';
```

<strong>KingbaseES源端示例</strong>：
需开启WAL日志，并设置适当的保留策略。

<strong>⚠️ 警告</strong>：修改数据库配置后需重启数据库服务或重新加载配置，请确保在维护窗口期操作，避免影响业务。

## 2. 安装部署

### 2.1 服务端安装与初始化

KFS的安装采用解压即用模式，通过`fspm`工具进行包管理。

1.  <strong>解压安装包</strong>：
    将安装包上传至服务器，并在安装用户（如`kfs`）的`$HOME`目录下解压。
    ```bash
    tar -zxvf KingbaseFlySync-V002R002Bxxxx.tar.gz
    ```

2.  <strong>生成配置文件</strong>：
    进入解压后的目录，生成默认的`flysync.ini`配置文件。
    ```bash
    ./fspm init
    ```

3.  <strong>验证配置</strong>：
    使用`fspm validate`命令校验`flysync.ini`的语法正确性。
    ```bash
    ./fspm validate
    ```
    <strong>预期结果</strong>：若无错误输出，表示配置文件语法正确。

4.  <strong>安装服务</strong>：
    执行安装命令，将服务注册到系统。
    ```bash
    ./fspm install
    ```

5.  <strong>复制License</strong>：
    将购买的`license.dat`文件复制到安装目录的`conf`目录下。
    ```bash
    cp license.dat /opt/kfs/install/conf/
    ```

### 2.2 管控平台部署与启动

KFS提供统一的可视化管控平台，便于监控同步状态。

1.  <strong>启动管控平台</strong>：
    ```bash
    ./fspm start console
    ```
    <strong>预期结果</strong>：管控平台默认监听<strong>8089</strong>端口。

2.  <strong>启动同步服务</strong>：
    ```bash
    ./fspm start replicator
    ```

3.  <strong>启动HA服务（若启用HA）</strong>：
    ```bash
    ./fspm start ha
    ```

### 2.3 HA高可用集群配置

KFS支持HA集群部署，通过优先级自动选择主机，实现故障自动切换。

<strong>配置要点</strong>：
*   <strong>端口规范</strong>：管控平台默认<strong>8089</strong>，服务中心默认<strong>8090</strong>，比对服务默认<strong>8091</strong>。HA集群内部通信端口需确保在白名单中。
*   <strong>节点配置</strong>：HA至少需要2台机器加1个虚拟节点。虚拟节点只参与仲裁，不承载同步。

<strong>配置示例</strong>：
在`flysync.ini`中配置HA集群信息：
```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
<strong>注意</strong>：`repl_ha_local_cluster_server_lists`为当前节点所在集群（目标端），`repl_ha_master_cluster_server_lists`为源端集群。两者不得混淆。

## 3. 配置步骤

### 3.1 源端数据库配置

在`flysync.ini`中定义源端连接信息。以MySQL为例：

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
```
*   `kufl-port`：KFS内部通信端口，默认<strong>3112</strong>。
*   `replication-user`：需具备读取Binlog权限的用户。

### 3.2 同步链路拓扑配置

定义目标端信息，建立源端到目标端的映射。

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

### 3.3 过滤规则与参数调优

通过`property`参数控制同步范围，避免同步不必要的数据。

```ini
[mysql_master]
# 仅同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 设置serverId，确保唯一性
property=replicator.extractor.dbms.serverId=1001
```

<strong>恢复参数配置</strong>：
```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
*注：以上恢复参数为默认值，可根据实际网络状况调整。*

## 4. 验证测试

### 4.1 服务状态检查

启动服务后，检查各组件状态。

```bash
./fsrepctl services
```
<strong>预期结果</strong>：
*   `replicator`状态应为`state: ONLINE`。
*   `ha`状态应为`state: ONLINE`（若启用HA）。
*   `console`状态应为`state: ONLINE`。

### 4.2 链路连通性测试

使用`fsrepctl wait`命令等待同步链路达到ONLINE状态。

```bash
./fsrepctl wait -state ONLINE -limit 300
```
<strong>预期结果</strong>：命令返回成功，表示链路已建立并进入同步状态。

### 4.3 数据同步一致性验证

1.  <strong>源端插入测试数据</strong>：
    ```sql
    INSERT INTO flysync.test_table VALUES (1, 'test_data');
    ```
2.  <strong>目标端查询验证</strong>：
    ```sql
    SELECT * FROM flysync.test_table;
    ```
    <strong>预期结果</strong>：目标端应能立即查询到源端插入的数据。

3.  <strong>监控平台验证</strong>：
    登录管控平台（http://<IP>:8089），查看“同步链路”页面。
    <strong>预期结果</strong>：
    *   同步状态显示为“正常”。
    *   <strong>实时延迟时间</strong>应保持在较低水平（如50ms以内）。
    *   <strong>同步成功率</strong>为100%。

## 5. 常见问题

### Q: KFS支持哪些具体的数据库版本？
A: KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认，常见支持包括Oracle 10g-19c, MySQL 5.5-8.0, KingbaseES V7-V9等。

### Q: KFS管控平台和服务端的默认端口是多少？如何避免与HA配置端口冲突？
A: 管控平台默认<strong>8089</strong>，服务中心默认<strong>8090</strong>，比对服务默认<strong>8091</strong>。HA集群内部通信端口需自定义或在防火墙中开放。避免冲突的方法是在配置HA时指定不同的端口，并确保所有涉及端口在服务器防火墙白名单中。

### Q: 如何配置KFS以实现对特定表或Schema的同步过滤？
A: 在`flysync.ini`的源端配置段中，使用`property=replicator.filter.replicate.do`参数指定同步范围。例如：`property=replicator.filter.replicate.do=flysync.*`表示仅同步`flysync`库下的所有对象。

### Q: 在Oracle或MySQL源端，开启CDC同步需要修改哪些数据库参数？
A:
*   <strong>MySQL</strong>：需开启`binlog_format=ROW`，并设置唯一的`server_id`。
*   <strong>Oracle</strong>：需开启归档模式，并配置`LOG_ARCHIVE_DEST`等参数，确保KFS能远程解析Redo Log。

### Q: 同步链路出现“连接失败”或“延迟高”时，主要的排查步骤有哪些？
A:
1.  <strong>连接失败</strong>：检查源端数据库用户权限、网络连通性、防火墙端口是否开放。查看`fsrepsvc.log`日志获取详细错误信息。
2.  <strong>延迟高</strong>：检查源端数据库负载（CPU/IO），KFS同步进程对源系统CPU占用率应控制在5%以内。检查网络带宽。查看管控平台“实时同步速度”和“实时延迟时间”指标。

## 6. 最佳实践

### 6.1 性能优化建议
*   <strong>资源隔离</strong>：KFS同步进程对源系统的CPU占用率应控制在<strong>5%以内</strong>。建议在低峰期进行全量搬迁或大数据量同步。
*   <strong>增量同步极限</strong>：单个数据源日增归档量支持<strong>≤5TB</strong>，最小数据同步延迟可达<strong>50ms</strong>。

### 6.2 监控与审计配置
*   启用管控平台的监控功能，重点关注<strong>同步链路日志</strong>、<strong>实时同步速度</strong>、<strong>同步成功率</strong>和<strong>数据量变化趋势</strong>。
*   配置同步记录审计，便于故障追溯和数据合规性检查。

### 6.3 故障恢复策略
*   KFS支持断点续传，数据库重启或主备集群切换后，同步链路会自动恢复。
*   支持同步软件故障自动恢复，重试次数默认<strong>5次</strong>，可根据网络稳定性调整`repl_auto_recovery_max_attempts`参数。
*   在HA集群中，若未达到半数节点在线，HA不会选主，请确保集群节点数量满足高可用要求。

<strong>💡 建议</strong>：在生产环境中，建议定期备份`flysync.ini`配置文件和`license.dat`文件，以便在服务器故障时快速恢复同步环境。同时，建议配置监控告警，当同步延迟超过阈值或同步失败时，及时通知运维人员。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
