# 金仓数据库生态｜Kingbase FlySync多通道配置：同步拓扑搭建实操

本文档旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的多通道配置。通过本指南，您将掌握如何在一对一、一对多、多对一及级联等复杂拓扑结构中，配置异构数据源间的实时增量同步链路。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，能够基于增量日志解析技术，实现异构数据源之间大规模增量数据的任意方向流转。

<strong>操作目标</strong>：构建支持多种异构数据源（如Oracle、MySQL、KingbaseES等）的实时同步链路，实现断点续传及数据一致性比对修复。
<strong>适用环境</strong>：生产环境部署，需确保源端与目标端数据库兼容，且网络互通。

## 环境准备

在开始配置前，必须完成基础环境的检查与准备，这是确保同步链路稳定的前提。

1.  <strong>系统与环境检查</strong>
    确认操作系统及依赖库已就绪。基于通用Linux环境部署时，请确保满足官方安装文档中的依赖要求。

2.  <strong>数据库前置配置</strong>
    *   <strong>源端</strong>：必须开启归档或增量日志。例如，Oracle需开启归档模式，MySQL需开启binlog。
    *   <strong>目标端</strong>：确保数据库实例正常运行，版本符合兼容性要求。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。

3.  <strong>网络与权限验证</strong>
    *   <strong>网络连通性</strong>：确保KFS节点与数据库节点、KFS节点之间的关键端口互通。
        *   RMI端口：默认 <strong>11000</strong>
        *   Kufl端口：默认 <strong>3112</strong>
        *   HA示例端口：示例中常使用 <strong>8081</strong>（具体以实际配置为准）
    *   <strong>用户权限</strong>：源端同步用户需具备读取日志的权限；目标端同步用户需具备DML写入权限。

## 安装部署

KFS的安装部署需遵循标准命令行形态，确保服务进程正常启动并监听。

### 步骤1：安装KFS服务端

1.  解压安装包至指定目录。
2.  在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
3.  执行校验命令：
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：校验通过，无语法错误提示。
4.  执行安装命令：
    ```bash
    fspm install
    ```
5.  复制 `license.dat` 到 `install-directory`。
6.  启动服务：
    ```bash
    replicator start
    ```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

⚠️ <strong>警告</strong>：切勿臆造 `start.sh` 或 `<安装包解压目录>/tools` 等非标准路径；不要导出 `KFS_HOME`、`RMI_PORT` 等不存在的环境变量，KFS配置写入 `flysync.ini` 的 `[defaults]` 段，由 `fspm install` 自动更新 profile-script。

### 步骤2：配置HA高可用（如需要）

若需部署高可用集群，需在 `flysync.ini` 中配置HA参数，并在HA包 `conf` 目录的 `config.properties` 中补充集群节点信息。

1.  <strong>配置 `flysync.ini` HA参数</strong>
    在 `[defaults]` 段添加以下键值对：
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
    ```

2.  <strong>配置 `config.properties`</strong>
    仅在HA包 `conf` 目录下放置以下四个键：
    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```

<strong>HA拓扑硬约束</strong>：
*   节点地址格式为 `IP:PORT::PRIORITY`。数字越大优先级越高，KFS-HA自动选择优先级高的作为主机。
*   <strong>源端与目标端分离</strong>：`repl_ha_local_cluster_server_lists` 放目标集群成员，`repl_ha_master_cluster_server_lists` 放源集群成员，两者不得混列。
*   <strong>虚拟节点</strong>：HA至少2台机器加1个可ping通的虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
*   <strong>选主条件</strong>：未达到半数节点在线时，HA不会选主。

⚠️ <strong>警告</strong>：修改配置后需重启服务生效。误删配置或节点列表不一致可能导致脑裂或同步中断。

<strong>验证方法</strong>：查看 `fsrepsvc.log` 或 `failure_record_file.log`，确认HA选举结果，高优先级节点状态为主节点，且 `state: ONLINE`。

## 配置步骤（多通道拓扑搭建）

KFS支持一对一、一对多、多对一、级联等方式任意组合延伸。配置核心在于定义源端与目标端的连接参数，并指定同步范围。

### 步骤1：定义源端连接

在 `flysync.ini` 中为源端定义服务段，指定数据库类型及连接信息。KFS支持Oracle (10g-19c)、MySQL (5.5.48-8.0)、MariaDB、SQL Server及KingbaseES等多种异构数据源。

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
```

<strong>预期结果</strong>：KFS能够解析源端增量日志，建立与源库的连接。

### 步骤2：定义目标端连接

为目标端定义服务段，指定目标库类型及连接信息。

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

<strong>预期结果</strong>：KFS能够将解析后的DML语句写入目标库。

### 步骤3：配置多通道同步规则

通过 `property` 参数指定同步范围，实现精细化的通道控制。

*   <strong>同步范围控制</strong>：
    使用 `property=replicator.filter.replicate.do` 指定同步的表对象。
    ```ini
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
    ```
    上述配置表示同步 `flysync` 库下面的所有表的DML。<strong>默认行为</strong>是解析所有表对象的DML语句，若需过滤，请在此参数中明确指定。

*   <strong>拓扑实现策略</strong>：
    *   <strong>一对多</strong>：配置一个源端通道，多个目标端通道指向不同实例。只需在 `flysync.ini` 中定义多个 `[slave]` 段，分别指向不同的目标库。
    *   <strong>级联</strong>：前一级的目标端作为后一级的源端。需在该目标端KFS实例中，将自身配置为新的 `master`，并重新定义下游的 `slave`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。范围由 `replicator.filter.replicate.do` 控制。

<strong>验证方法</strong>：检查配置文件语法是否正确，服务启动无报错。观察 `replicator-user.log`，确认无解析错误。

## 验证测试

完成配置后，需通过链路连通性、同步功能及容错能力进行综合验证。

### 步骤1：链路连通性验证

检查RMI端口(11000)和Kufl端口(3112)是否正常监听。执行以下命令查看服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：所有配置的服务状态均为 `state: ONLINE`。

### 步骤2：同步功能验证

1.  在源端插入测试数据。
2.  观察目标端数据是否实时同步。
3.  <strong>一致性比对</strong>：利用KFS的数据一致性比对功能，验证源端与目标端数据是否一致。

<strong>验证方法</strong>：
*   检查 `appliedLastSeqno` 是否持续增长。
*   检查 `appliedLatency` 是否保持在合理范围。
*   确保同步状态为 `state: ONLINE`，而非 `running` 或 `active`。

### 步骤3：容错验证（可选）

模拟网络中断，恢复后验证断点续传功能是否正常。KFS支持断点续传，重启服务后应能从中断点继续同步，无需全量搬迁。

💡 <strong>建议</strong>：在生产环境中，建议定期执行数据一致性比对，确保异构数据源间的实时同步数据准确无误。

## 常见问题

### Q: 多通道配置后，部分表未同步？
A: 检查 `replicator.filter.replicate.do` 参数是否准确指定了表名或库名。默认解析所有表，若未生效需检查过滤规则是否配置正确。

### Q: HA模式下主节点未切换？
A: 检查 `IP:PORT::PRIORITY` 配置，确认高优先级节点网络连通且服务正常。查看日志中HA选举信息，确认是否满足半数节点在线条件。

### Q: 异构数据源连接失败？
A: 确认源端/目标端数据库版本是否在支持列表内（如Oracle 10g-19c, MySQL 5.5.48-8.0等），并检查JDBC驱动版本及连接参数。

### Q: 同步延迟高？
A: 检查网络带宽、数据库I/O性能，以及是否因同步范围过大（如全库同步）导致性能瓶颈。

### Q: 配置修改后服务无法启动？
A: 检查配置文件格式（如 `property=...` 格式），确保无语法错误。查看 `fsrepsvc.log` 定位具体错误行。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
