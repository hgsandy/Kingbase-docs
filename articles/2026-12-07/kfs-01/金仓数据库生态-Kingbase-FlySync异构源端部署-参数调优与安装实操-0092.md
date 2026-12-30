# 金仓数据库生态｜Kingbase FlySync异构源端部署：参数调优与安装实操

本文旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供一份标准化的源端部署指南。操作目标明确：完成从异构数据库（如MySQL、PostgreSQL、KingbaseES等）的参数调优，到KFS Extractor组件的安装、`flysync.ini`配置，直至同步链路连通性验证的完整闭环。适用环境包括多种主流关系型数据库、开源数据库及云数据库。通过本文，读者将掌握如何精准配置源端数据库日志、编写KFS配置文件、设置对象级过滤规则，并有效规避因参数缺失或配置错误导致的同步失败。

## 1. 操作目标与环境准备

在开始部署前，必须确认源端环境满足基础要求。<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 支持多种异构源端，包括但不限于PostgreSQL、MariaDB、MySQL、KingbaseES等。配置工作分为两个独立部分：一是源端数据库本身的参数调整，二是KFS软件的安装与配置。

### 1.1 前置检查清单

在修改任何配置前，请执行以下检查：
1.  <strong>账号权限</strong>：确认源端数据库账号具备读取二进制日志（Binlog/WAL）及同步库表的SELECT权限。
2.  <strong>网络连通性</strong>：确保源端服务器与管理端之间的网络通畅，特别是KFS所需的默认端口（RMI 11000、Kufl 3112）未被防火墙拦截。
3.  <strong>磁盘空间</strong>：预留足够的磁盘空间用于KFS日志文件及临时数据缓冲。

## 2. 源端数据库参数配置

KFS通过解析源端数据库的日志流来实现实时同步，因此<strong>开启日志记录功能是同步的前提</strong>。不同数据库的具体参数名称各异，需参考对应数据库的官方文档。

### 2.1 MySQL/MariaDB 源端配置

对于MySQL或MariaDB源端，需确保二进制日志（Binlog）已开启，并配置正确的格式。

<strong>⚠️ 警告</strong>：修改数据库参数可能导致服务重启或性能波动，请在业务低峰期操作。

在`my.cnf`或`my.ini`中，需确认以下关键项（具体参数名可能因版本略有差异，请以官方文档为准）：
*   `log_bin`：开启二进制日志。
*   `binlog_format`：设置为`ROW`模式以支持更细粒度的同步。
*   `server-id`：必须唯一，不能与KFS配置的`serverId`冲突。

创建同步专用账号：
```sql
CREATE USER 'sync_user'@'%' IDENTIFIED BY 'REDACTED';
GRANT SELECT, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'sync_user'@'%';
FLUSH PRIVILEGES;
```

### 2.2 PostgreSQL/KingbaseES 源端配置

对于PostgreSQL或KingbaseES源端，需开启WAL（Write-Ahead Logging）归档。

在`kingbase.conf`中，需确认：
*   `wal_level`：设置为`logical`或`replica`（取决于KFS版本对逻辑解析的支持情况，通常逻辑解析需`logical`）。
*   `max_replication_slots`：根据同步任务数量适当增加。
*   `max_wal_senders`：确保足够数量的发送器。

<strong>关键提示</strong>：KingbaseES作为源端时，需特别注意字符集兼容性，后续在KFS配置中需启用异构兼容模式。

## 3. KFS 源端组件安装与部署

KFS的源端组件称为Extractor。安装过程包括解压、初始化配置及启动服务。

### 3.1 安装步骤

1.  <strong>解压安装包</strong>：将KFS安装包解压至目标目录（如`/opt/kfs`）。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建`flysync.ini`文件。
3.  <strong>校验配置</strong>：执行`fspm validate`命令校验`flysync.ini`语法。
4.  <strong>安装组件</strong>：执行`fspm install`完成组件注册。
5.  <strong>复制License</strong>：将`license.dat`复制到安装目录。
6.  <strong>启动服务</strong>：执行`replicator start`启动Extractor服务。

### 3.2 关键配置文件 `flysync.ini` 详解

`flysync.ini`是KFS源端配置的核心。以下以MySQL源端为例，展示关键配置项。

#### 3.2.1 基础连接配置

在`[mysql_master]`段中，需指定源端数据库的连接信息：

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
```

*   `replication-host/port/user/password`：源端数据库的实际连接信息。
*   `datasource-type`：指定数据源类型，如`mysql`、`kingbase`、`postgresql`等。
*   `kufl-port`：KFS数据流传输端口，默认`3112`。

#### 3.2.2 唯一性标识

每个KFS实例必须配置唯一的`serverId`，以避免冲突：

```ini
property=replicator.extractor.dbms.serverId=1001
```

<strong>注意</strong>：该值需在全网KFS部署中保持唯一，且不能与源端数据库自身的`server-id`冲突。

#### 3.2.3 异构兼容配置

当源端与目标端字符集或数据类型不一致时（如MySQL到KingbaseES），需开启异构兼容模式以防止乱码：

```ini
enable-heterogeneous-master=true
```

### 3.3 同步范围过滤配置（Do/Ignore）

KFS支持基于对象名称的过滤，可精确控制同步范围。

1.  <strong>启用过滤器</strong>：
    ```ini
    svc-extractor-filters=replicate
    ```
2.  <strong>配置同步白名单（Do）</strong>：
    使用`property`参数指定需同步的库表，支持通配符：
    ```ini
    property=replicator.filter.replicate.do=flysync.*
    ```
3.  <strong>配置忽略名单（Ignore）</strong>：
    如需排除特定表，使用`ignore`参数：
    ```ini
    property=replicator.filter.replicate.ignore=flysync.tmp_table
    ```

## 4. 端口配置与安全策略

KFS源端组件依赖特定端口进行通信，需在防火墙中放行。

### 4.1 默认端口说明

*   <strong>RMI端口</strong>：默认`11000`。用于KFS管理端与Extractor组件之间的远程管理通信。
*   <strong>Kufl端口</strong>：默认`3112`。用于源端日志解析后的数据流传输。

### 4.2 防火墙与安全组配置

确保源端服务器防火墙允许管理端IP访问上述端口：

```bash
# 示例：放行RMI和Kufl端口
iptables -A INPUT -p tcp --dport 11000 -j ACCEPT
iptables -A INPUT -p tcp --dport 3112 -j ACCEPT
```

<strong>💡 建议</strong>：在生产环境中，建议修改默认端口以避免冲突及潜在安全风险，并在`flysync.ini`中同步更新端口配置。

## 5. 验证测试

配置完成后，需进行多层级验证以确保同步链路畅通。

### 5.1 服务启动验证

启动Extractor服务后，检查日志文件确认无报错：
*   日志文件：`fsrepsvc.log`、`replicator-user.log`。
*   验证命令：
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：服务状态显示为`state: ONLINE`。

### 5.2 连通性验证

使用`telnet`或`nc`测试端口连通性：
```bash
telnet <管理端IP> 11000
telnet <管理端IP> 3112
```
<strong>预期结果</strong>：连接成功，无超时或拒绝提示。

### 5.3 数据同步链路验证

1.  <strong>插入测试数据</strong>：在源端数据库执行`INSERT`操作。
2.  <strong>目标端检查</strong>：在目标端查询对应表，确认数据实时同步。
3.  <strong>过滤规则验证</strong>：若配置了`ignore`规则，尝试插入被忽略的表数据，确认目标端无此数据。

## 6. 常见问题（FAQ）

### Q：同步出现乱码怎么办？
A：检查`flysync.ini`中是否配置了`enable-heterogeneous-master=true`，并确认源端与目标端字符集兼容。

### Q：如何只同步特定表？
A：在`flysync.ini`中使用`property=replicator.filter.replicate.do=dbname.tablename`配置白名单，或使用通配符如`dbname.*`。

### Q：RMI端口11000连接失败？
A：首先检查防火墙是否放行11000端口；其次确认`flysync.ini`中的`master` IP配置正确；最后检查KFS服务是否正常运行。

### Q：MySQL源端`serverId`冲突如何解决？
A：确保每个KFS实例的`replicator.extractor.dbms.serverId`值在全网唯一，且不与源端数据库的`server-id`冲突。

### Q：如何确认KFS支持我的数据库版本？
A：KFS明确支持PostgreSQL、MariaDB、MySQL、KingbaseES等多种主流数据库作为源端。对于其他特定版本或老旧版本，建议联系技术支持确认兼容性矩阵。

## 7. 最佳实践

### 7.1 账号最小权限原则
同步账号仅授予读取日志及特定库表的SELECT权限，避免使用`root`或`sysadmin`等高权限账号，降低安全风险。

### 7.2 端口规划
生产环境中建议修改默认RMI（11000）和Kufl（3112）端口，并在防火墙中仅允许受信任IP访问，增强网络安全性。

### 7.3 过滤器优化
在`flysync.ini`中尽早配置`do/ignore`过滤器，从源头减少不必要的数据传输，降低网络带宽压力和源端数据库负载。

### 7.4 日志监控
定期检查`fsrepsvc.log`和`replicator-user.log`，关注`serverId`冲突、连接断开或解析错误等警告信息，确保同步链路稳定。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
