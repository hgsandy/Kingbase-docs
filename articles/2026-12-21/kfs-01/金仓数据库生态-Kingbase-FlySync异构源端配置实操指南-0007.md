# 金仓数据库生态｜Kingbase FlySync异构源端配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/525f41d2-3e55-4851-aca0-a99da509e2bc.webp)

本文档面向已采购<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的源端配置指南。操作目标是通过调整源端数据库参数及配置KFS软件，完成从异构源端到目标端的CDC链路搭建。适用环境为Linux操作系统下的KFS标准命令行部署场景。

## 操作目标

在异构数据同步场景中，源端配置是确保数据变更能够被准确捕获并传输的关键环节。本指南将指导您完成以下核心任务：
1. 确认KFS支持的异构源端类型。
2. 了解源端数据库CDC参数调整的通用原则。
3. 配置`flysync.ini`文件中的基础参数及同步范围过滤器。
4. 验证KFS服务状态及同步链路连通性。

<strong>关键提示</strong>：KFS作为独立于数据库运行的数据同步软件，其源端配置分为两部分：一是源端数据库自身的CDC参数调整（需参考各数据库具体文档）；二是KFS软件侧`flysync.ini`的配置。

## 环境准备

### 2.1 支持源端类型

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）支持多种主流关系型数据库、开源数据库作为源端。根据官方能力基线，明确支持的源端类型包括：
*   <strong>KingbaseES V9</strong>：支持单机部署模式。
*   <strong>PostgreSQL</strong>：支持单机部署模式。
*   <strong>MariaDB</strong>：支持单机部署模式。
*   <strong>MySQL</strong>：支持单机部署模式。

这些源端类型覆盖了企业常见的异构数据源，确保KFS能够灵活接入不同技术栈的数据环境。

### 2.2 前置检查清单

在开始配置前，请确保满足以下条件：
1.  <strong>网络连通性</strong>：KFS服务器与源端数据库服务器之间网络互通，且源端数据库端口（如3306、54321等）对KFS服务器开放。
2.  <strong>用户权限</strong>：拥有源端数据库的超级用户或具备`REPLICATION`权限的专用同步账号，用于读取Binlog/WAL日志。
3.  <strong>KFS安装</strong>：KFS软件已解压并安装，安装用户具备`flysync.ini`文件的读写权限。
4.  <strong>License文件</strong>：`license.dat`文件已放置在KFS安装目录下。

## 源端数据库配置（通用框架）

### 3.1 数据库参数调整原则

不同源端数据库开启CDC（变更数据捕获）所需的内部参数各不相同。由于各数据库版本及配置差异较大，<strong>具体兼容性建议联系厂商确认</strong>或参考各数据库官方文档。

通用调整原则如下：
*   <strong>开启日志记录</strong>：确保数据库开启了二进制日志（Binlog）、WAL日志或归档日志，这是KFS捕获变更数据的基础。
*   <strong>配置复制槽/账号</strong>：创建专用的同步账号，并授予必要的读取权限。部分数据库需配置逻辑复制槽或物理复制槽。
*   <strong>性能影响评估</strong>：开启CDC会轻微增加源端数据库的I/O开销，建议在低峰期进行配置调整，并监控源端性能指标。

### 3.2 常见源端参数配置指引

由于知识库中未提供各数据库具体的参数名列表，此处仅提供配置思路。实际操作中，请针对您的源端类型执行相应操作：
*   <strong>对于MySQL/MariaDB</strong>：需确保`binlog_format`设置为`ROW`，并配置`server_id`。
*   <strong>对于PostgreSQL</strong>：需调整`wal_level`为`logical`或`replica`，并配置`max_replication_slots`。
*   <strong>对于KingbaseES V9</strong>：需参考KingbaseES官方文档，开启相应的归档及日志模式。

<strong>⚠️ 警告</strong>：修改源端数据库参数可能导致数据库重启或性能波动，请务必在测试环境验证后，在生产环境低峰期操作，并做好备份。

## KFS源端软件配置

### 4.1 `flysync.ini`基础参数配置

KFS软件侧的配置主要通过`flysync.ini`文件完成。该文件通常位于安装用户`$HOME`目录下。以下是基础参数配置步骤：

1.  <strong>编辑`flysync.ini`文件</strong>：在安装用户目录下创建或编辑`flysync.ini`。
2.  <strong>配置基础信息</strong>：在`[defaults]`段中配置安装路径、RMI端口等。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

*   `install-directory`：KFS软件的安装路径，需与实际解压路径一致。
*   `profile-script`：环境变量文件路径，KFS安装时会更新此文件以设置`KFS_HOME`等变量。
*   `rmi-port`：RMI远程访问端口，<strong>默认为11000</strong>。

3.  <strong>配置源端服务段</strong>：在`flysync.ini`中新增源端服务段（如`[mysql_master]`或`[kes_master]`），指定源端连接信息。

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

*   `role`：固定为`master`，表示该服务段对应源端。
*   `master`/`members`：源端KFS节点的IP地址。
*   `kufl-port`：KFS内部通信端口，<strong>默认为3112</strong>。
*   `replication-host/port/user/password`：源端数据库的连接信息，需与实际数据库账号匹配。
*   `datasource-type`：源端数据库类型，如`mysql`、`kingbase`、`postgresql`等。

### 4.2 同步范围过滤器配置（Do/Ignore）

KFS支持基于对象名称的过滤器，用于精确控制同步范围，避免同步不必要的数据，提升同步效率。

在`[defaults]`或源端服务段中，使用`property`参数配置过滤器：

```ini
# 示例：指定需要同步的模式和表（Do配置）
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 示例：指定不需要同步的模式和表（Ignore配置）
# property=replicator.filter.replicate.ignore=test1.*,test2.table2
```

*   `replicator.filter.replicate.do`：指定需要同步的模式（Schema）和表（Table）。支持通配符`*`。例如`flysync.*`表示同步`flysync`模式下的所有表。
*   `replicator.filter.replicate.ignore`：指定不需要同步的模式和表。优先级高于`do`配置。

<strong>💡 建议</strong>：在生产环境中，建议先使用`ignore`排除大表或日志表，再使用`do`指定核心业务表，以确保同步性能。

## 验证测试

### 5.1 服务状态检查

配置完成后，需验证KFS服务是否启动正常。

1.  <strong>启动KFS服务</strong>：
    ```bash
    replicator start
    ```

2.  <strong>检查服务状态</strong>：
    使用`fsrepctl`命令检查服务状态，确保状态为`ONLINE`。
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：输出中应包含`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志文件排查原因。

    <strong>关键信息</strong>：KFS同步状态仅使用`state: ONLINE / OFFLINE / ERROR`，请勿使用`running`或`active`等非标准状态描述。

### 5.2 同步链路连通性验证

1.  <strong>检查日志</strong>：
    查看`replicator-user.log`和`fsrepsvc.log`，确认是否有连接源端数据库成功及开始捕获日志的记录。
    ```bash
    tail -f /opt/kfs/install/logs/replicator-user.log
    ```

2.  <strong>验证数据同步</strong>：
    在源端插入测试数据，观察目标端是否在规定时间内（亚秒级）同步。
    *   <strong>预期结果</strong>：目标端数据库中出现与源端一致的新增数据。
    *   <strong>监控指标</strong>：通过KFS管控平台或命令行工具查看`appliedLastSeqno`是否增长，`appliedLatency`是否在正常范围内。

<strong>💡 建议</strong>：首次同步时，建议先同步少量测试数据，确认链路通畅后再开启全量或核心业务同步。

## 常见问题

### Q：KFS支持哪些类型的异构源端数据库？
A：KFS支持KingbaseES V9、PostgreSQL、MariaDB、MySQL等多种主流关系型数据库和开源数据库作为源端。

### Q：`flysync.ini`中`rmi-port`的默认值是多少？
A：`rmi-port`的默认值为<strong>11000</strong>。

### Q：如何在KFS中配置只同步特定模式或表的数据？
A：在`flysync.ini`中使用`property=replicator.filter.replicate.do=模式名.表名`进行配置，或使用`ignore`排除不需要同步的对象。

### Q：KFS-HA集群中`nodeId`的配置格式是什么？
A：`nodeId`格式为`IP:端口::优先级`，例如`DB_HOST:8081::100`。默认端口为<strong>8081</strong>。

### Q：源端数据库配置完成后，如何快速验证KFS是否已启动并准备就绪？
A：执行`fsrepctl services`命令，检查输出中是否包含`state: ONLINE`。同时检查`fsrepsvc.log`日志确认无报错。

## 最佳实践

1.  <strong>权限最小化</strong>：为KFS同步创建的数据库账号应仅授予必要的读取权限，避免使用超级用户，以降低安全风险。
2.  <strong>网络优化</strong>：确保KFS服务器与源端、目标端之间的网络带宽充足，延迟低，以保障实时同步的亚秒级性能。
3.  <strong>定期校验</strong>：利用KFS的数据校验功能，定期比对源端和目标端的数据一致性，确保数据同步的准确性。
4.  <strong>监控告警</strong>：配置KFS管控平台的告警规则，对同步延迟、服务异常等关键指标进行实时监控，以便及时响应故障。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
