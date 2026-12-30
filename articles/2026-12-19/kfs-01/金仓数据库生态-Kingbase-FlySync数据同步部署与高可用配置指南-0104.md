# 金仓数据库生态｜Kingbase FlySync数据同步部署与高可用配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5e7fd70f-7e9e-44c0-932a-df1f77fc693b.webp)

本文旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，完成从单机安装、基础配置到高可用（HA）集群搭建的全流程操作。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于异构数据源之间的实时同步、断点续传及一致性校验。通过本文档，您将掌握基于增量日志解析技术的同步链路搭建方法，以及如何通过配置`config.properties`实现主节点故障时的自动切换，确保同城/异地灾备场景下的高可用性。

## 1. 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是帮助您从零开始部署KFS，配置源端（如MySQL、Oracle）至目标端（如KingbaseES、MySQL）的实时同步任务，并搭建至少包含2台物理节点加1个虚拟仲裁节点的HA集群。最终实现数据在异构数据库间的任意方向流转，并具备高容错能力。

### 1.2 适用环境
- <strong>操作系统</strong>：Linux主流发行版（如CentOS 7/8, RedHat 8, Ubuntu 20.04等）。
- <strong>数据库支持</strong>：
  - <strong>源端</strong>：支持多种主流关系型数据库及开源数据库，包括Oracle、MySQL、SQL Server、KingbaseES等。
  - <strong>目标端</strong>：支持Oracle、MySQL、KingbaseES、国产数据库、DB2、PostgreSQL、KADB等多种主流数据库及数据源。
- <strong>网络要求</strong>：确保KFS服务器与源/目标数据库之间网络互通。关键端口需开放：RMI端口（默认11000）、KUFL端口（默认3112）、管控平台端口（默认8089）及业务数据库端口。

## 2. 安装部署

### 2.1 前置检查清单
在开始安装前，请确认以下事项：
1. <strong>JDK环境</strong>：确保系统已安装JDK 1.8或更高版本，并配置`JAVA_HOME`环境变量。
2. <strong>磁盘空间</strong>：KFS运行用户需对安装目录及数据目录拥有读写权限。
3. <strong>数据库日志</strong>：源数据库需开启必要的日志模式（如Oracle Archive Log, MySQL binlog），这是KFS进行增量解析的基础。

### 2.2 安装步骤

<strong>步骤1：解压安装包</strong>
将下载的安装包解压至指定目录（建议为`/opt/kfs`）。
```bash
# 假设安装包位于 /tmp/ 目录下
tar -zxvf KFS_V9R3C002.tar.gz -C /opt/kfs/
```
- <strong>预期结果</strong>：`/opt/kfs/`目录下生成完整的KFS目录结构，包含`bin`, `conf`, `lib`等子目录。
- <strong>验证方法</strong>：执行 `ls <安装包解压目录>/tools`，确认存在`fspm`等可执行文件。

<strong>步骤2：初始化配置与校验</strong>
在安装用户（如`kingbase`）的`$HOME`目录下创建`flysync.ini`配置文件。该文件是KFS的核心配置入口。
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```
执行`fspm validate`命令校验配置文件的语法正确性。
```bash
cd <安装包解压目录>/tools
./fspm validate
```
- <strong>预期结果</strong>：命令行输出`Validation passed`或类似成功提示，无错误信息。
- <strong>验证方法</strong>：检查输出日志，确保无`ERROR`级别报错。

<strong>步骤3：安装与启动</strong>
执行安装命令，将配置写入系统环境，并复制License文件。
```bash
./fspm install
# 复制license.dat到安装目录
cp /path/to/license.dat /opt/kfs/install/
# 启动同步服务
./replicator start
```
- <strong>预期结果</strong>：服务启动成功，后台进程运行。
- <strong>验证方法</strong>：使用`fsrepctl services`或`fsrepctl -service <服务名> status`检查状态，应显示`state: ONLINE`。

## 3. 配置步骤

### 3.1 基础配置详解
KFS的配置主要分布在`flysync.ini`和HA专用的`config.properties`中。

<strong>1. 源端同步配置 (`flysync.ini`)</strong>
在`flysync.ini`中定义源端（Master）和目标端（Slave）的连接信息。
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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```
- <strong>关键点</strong>：
  - `serverId`：MySQL源端必须配置唯一的Server ID。
  - `enable-heterogeneous-master`：针对MySQL源端，建议设为`true`以避免字符串解析乱码。
  - `replicate.do`：通过此属性指定同步范围，例如`flysync.*`表示同步`flysync`库下的所有表。

<strong>2. 目标端配置 (`flysync.ini`)</strong>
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

### 3.2 高可用配置 (`config.properties`)
HA集群的配置位于HA包`conf`目录下的`config.properties`文件中。此文件仅包含四个关键键值对。
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:-1::0
```
- <strong>`nodeId`</strong>：格式为`IP:PORT::PRIORITY`。`PRIORITY`值越高，优先级越高。
- <strong>`nodeLists`</strong>：列出集群所有成员节点，包括物理节点和虚拟仲裁节点。
- <strong>虚拟节点</strong>：`DB_HOST:-1::0`为虚拟节点，端口为-1，不参与选主，仅用于仲裁。
- <strong>⚠️ 警告</strong>：`nodeLists`中的成员集合必须与`flysync.ini`中的HA集群成员完全一致，不得遗漏或混入其他机器。

## 4. 高可用（HA）配置与部署

### 4.1 HA拓扑要求
KFS的HA部署至少需要<strong>2台物理机器</strong>加<strong>1个虚拟节点</strong>。
- <strong>物理节点</strong>：承载同步任务，参与选主。
- <strong>虚拟节点</strong>：仅参与仲裁，不承载同步负载。
- <strong>选主机制</strong>：当主节点故障时，系统会自动选举`nodeId`中优先级（`PRIORITY`）最高的在线节点作为新主。若在线节点未达到半数，则不会进行切换，确保数据一致性。

### 4.2 启动HA集群
1. <strong>配置各节点</strong>：确保每台物理节点的`config.properties`中的`nodeLists`包含所有节点（包括虚拟节点）。
2. <strong>启动顺序</strong>：建议先启动高优先级节点，或直接同时启动。KFS内部机制会处理主从选举。
3. <strong>验证HA状态</strong>：
   - 查看`logs/fsrepsvc.log`，确认HA状态日志。
   - 使用`fsrepctl services`查看服务状态，正常应为`state: ONLINE`。
   - 检查`appliedLastSeqno`是否持续增长，`appliedLatency`是否保持在低位。

## 5. 验证测试

### 5.1 安装与链路验证
1. <strong>管控平台登录</strong>：访问`http://<KFS_IP>:8089`，确认可视化管控平台可正常登录。
2. <strong>数据同步测试</strong>：
   - 在源端MySQL插入测试数据：
     ```sql
     INSERT INTO flysync.test_table VALUES (1, 'test_data');
     ```
   - 在目标端KingbaseES查询：
     ```sql
     SELECT * FROM test_table;
     ```
   - <strong>预期结果</strong>：目标端应能实时（秒级延迟）看到插入的数据。
3. <strong>DDL同步测试</strong>：
   - 在源端执行`CREATE TABLE`或`ALTER TABLE`，验证目标端是否同步结构变更。

### 5.2 HA切换验证
1. 手动停止主节点KFS服务：`./replicator stop`。
2. 观察备节点日志，确认是否有`Master changed`或类似切换日志。
3. 在备节点执行`fsrepctl services`，确认其状态变为`ONLINE`并接管服务。
4. 恢复原主节点，确认其重新加入集群并处于`STANDBY`或`OFFLINE`状态（取决于具体配置）。

## 6. 常见问题 (FAQ)

### Q：启动KFS时报错“Port already in use”？
<strong>A</strong>：检查`rmi-port`（默认11000）或`kufl-port`（默认3112）是否被其他进程占用。可通过`netstat -anp | grep 11000`查看占用进程，修改`config.properties`或`flysync.ini`中的端口配置，或终止占用进程后重启。

### Q：同步延迟高或中断？
<strong>A</strong>：首先检查网络带宽是否瓶颈；其次确认源端数据库日志（如Redo Log/Binlog）未被过早清理；最后检查KFS日志（`logs/replicator-user.log`）中是否有`Extractor`或`Replicator`线程阻塞或报错信息。若日志显示`appliedLatency`持续增长，需排查目标端写入性能。

### Q：MySQL源端同步出现乱码？
<strong>A</strong>：在`flysync.ini`的源端配置段中设置`enable-heterogeneous-master=true`。同时确认源库和目标库的字符集设置一致，并在数据库连接串中指定正确的字符集参数。

### Q：HA模式下节点无法自动切换？
<strong>A</strong>：检查以下几点：1. `nodeId`中的`PRIORITY`值配置是否正确；2. `nodeLists`中所有节点的IP和端口是否互通，防火墙是否拦截了内部通信端口（如8081）；3. 确认在线节点数量是否达到半数以上，若未达半数，HA机制不会触发切换。

### Q：如何指定只同步特定表？
<strong>A</strong>：在`flysync.ini`的源端配置中，修改`property=replicator.filter.replicate.do`参数。例如，若只同步`db1`库的`t1`表和`db2`库的所有表，可设置为`property=replicator.filter.replicate.do=db1.t1,db2.*`。

## 7. 最佳实践

- <strong>资源隔离</strong>：建议为KFS进程分配独立的CPU和内存资源，避免与源/目标数据库进程争抢资源，影响同步性能。
- <strong>监控告警</strong>：集成监控系统（如Zabbix/Prometheus），重点监控KFS的线程状态、`appliedLatency`（延迟时间）和同步队列长度。设置延迟阈值告警，及时发现同步中断。
- <strong>定期备份配置</strong>：定期备份`flysync.ini`和`config.properties`文件，以及同步任务定义。以便在服务器故障时能快速恢复配置。
- <strong>灰度发布</strong>：在大规模数据同步前，建议先在少量非核心表上进行测试，验证同步性能和一致性，确认无误后再全量开启。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
