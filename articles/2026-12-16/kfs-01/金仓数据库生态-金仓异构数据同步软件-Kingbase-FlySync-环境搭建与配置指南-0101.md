# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync 环境搭建与配置指南

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，快速完成基础环境的安装与核心配置。KFS是一款面向异构数据平台间实时、增量数据同步的产品，基于增量日志解析技术，实现异构数据源之间大规模增量数据的任意方向流转。本文档适用于同城/异地灾备、数据库平滑迁移/升级、数据集中共享与分发等场景。

## 1. 操作目标与适用环境

本指南的操作目标是完成KFS服务的安装、基础参数配置及服务启动，并验证同步链路的连通性。

<strong>适用环境说明：</strong>
*   <strong>操作系统</strong>：Linux操作系统（如CentOS、RedHat、Ubuntu等）。
*   <strong>数据库环境</strong>：源端和目标端需为支持的数据源。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。常见支持包括KingbaseES（V7/V8系列）、Oracle、MySQL、SQL Server等。
*   <strong>网络要求</strong>：源端与目标端之间网络互通，且需开放KFS内部通信端口。

<strong>前置准备清单：</strong>
1.  确认源端数据库已开启归档模式（Archive Log）及附加日志（Supplemental Log），确保CDC（Change Data Capture）能力正常。
2.  确认目标端数据库实例已创建，并具备相应的读写权限。
3.  检查服务器防火墙，确保 `rmi-port`（默认11000）和 `kufl-port`（默认3112）端口畅通。

## 2. 安装部署步骤

请确保以非root用户（如 `kfs` 用户）执行以下操作，以避免权限问题。

### 步骤1：解压安装包

将安装包上传至服务器指定目录，并解压。

```bash
# 假设安装包位于 /opt/install 目录下
cd /opt/install
tar -zxvf kfs_install.tar.gz
```

<strong>预期结果</strong>：当前目录下生成 `kfs` 目录，包含可执行文件、配置文件模板及依赖库。

<strong>验证方法</strong>：执行 `ls -l kfs`，检查目录结构是否完整，确认包含 `bin`、`conf`、`lib` 等子目录。

### 步骤2：初始化目录结构

KFS运行需要特定的日志和数据目录。若解压后未自动生成，需手动创建并赋予正确权限。

```bash
# 进入安装目录
cd kfs

# 创建必要的子目录（若不存在）
mkdir -p data logs

# 设置目录权限（假设运行用户为 kfs）
chown -R kfs:kfs data logs
```

<strong>预期结果</strong>：`data` 和 `logs` 目录创建成功，且属主为当前运行用户。

### 步骤3：验证二进制文件

确认KFS核心组件已正确解压且具备执行权限。

```bash
# 检查核心命令是否存在
ls -l bin/fspm bin/replicator
```

<strong>预期结果</strong>：命令文件存在且拥有执行权限（`x`）。

## 3. 核心配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中。该文件位于 `conf` 目录下。配置时需严格区分源端（Master）和目标端（Slave）的角色定义。

### 步骤1：配置 `flysync.ini` 基础参数

编辑 `conf/flysync.ini` 文件。以下是标准配置模板，请根据实际网络环境修改IP、端口及数据库账号密码。

<strong>⚠️ 警告</strong>：修改默认端口前，请务必确保目标端口未被其他服务占用，并已在防火墙中放行。

```ini
[defaults]
# 安装目录路径
install-directory=/opt/kfs/install
# RMI通信端口，默认11000
rmi-port=11000
# 是否启用HA集群模式，基础部署可设为false，高可用场景设为true
repl_ha_cluster_mode=false

[mysql_master]
# 角色定义：源端必须为master
role=master
# 源端数据库连接信息
master=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=REDACTED
# 数据源类型
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# KUFL通信端口，默认3112
kufl-port=3112

[kes_slave]
# 角色定义：目标端必须为slave
role=slave
# 指向源端Master的地址
master=DB_HOST
# 目标端数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=REDACTED
# 数据源类型
datasource-type=kingbase
# KUFL通信端口，默认3112
kufl-port=3112
```

<strong>关键配置说明：</strong>
*   <strong>`role`</strong>：源端配置段必须设置为 `master`，目标端配置段必须设置为 `slave`。这是KFS识别数据流向的核心标识。
*   <strong>`rmi-port`</strong>：KFS内部服务间通信端口，默认 <strong>11000</strong>。
*   <strong>`kufl-port`</strong>：KFS与数据库交互的通信端口，默认 <strong>3112</strong>。

### 步骤2：配置数据转换与过滤（可选）

若需进行表名映射、列过滤或DDL过滤，可在对应角色段落下添加 `property` 参数。

```ini
# 示例：仅同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：配置文件语法正确，无拼写错误。

<strong>验证方法</strong>：执行 `fspm validate` 命令校验配置文件。

```bash
# 进入安装目录的 bin 下执行
./fspm validate
```

<strong>预期结果</strong>：若无报错输出，说明 `flysync.ini` 语法校验通过。

## 4. 服务启动与验证

配置完成后，需启动KFS服务并验证同步链路状态。

### 步骤1：启动同步服务

使用 `replicator` 命令启动服务。建议先启动源端，再启动目标端。

```bash
# 启动源端服务
./replicator start mysql_master

# 启动目标端服务
./replicator start kes_slave
```

<strong>预期结果</strong>：服务进程启动，后台日志开始记录运行信息。

### 步骤2：验证服务状态

使用 `fsrepctl` 工具检查服务状态。

```bash
# 检查所有服务状态
./fsrepctl services

# 或检查特定服务状态
./fsrepctl -service mysql_master status
```

<strong>预期结果</strong>：
*   服务状态应显示为 <strong>`state: ONLINE`</strong>。
*   若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `logs/fsrepsvc.log` 或 `logs/replicator-user.log` 排查原因。

<strong>⚠️ 警告</strong>：严禁使用 `running`、`active` 等非标准状态词描述KFS服务状态，官方标准状态仅为 `ONLINE`、`OFFLINE` 或 `ERROR`。

### 步骤3：数据同步连通性测试

1.  <strong>源端插入测试数据</strong>：
    在源端MySQL数据库中插入一条测试记录。
    ```sql
    INSERT INTO flysync.test_table (id, name) VALUES (1, 'KFS_TEST');
    ```

2.  <strong>目标端查询验证</strong>：
    在目标端KingbaseES数据库中查询该表。
    ```sql
    SELECT * FROM flysync.test_table WHERE id = 1;
    ```

<strong>预期结果</strong>：
*   目标端应能在 <strong>亚秒级</strong>（最小延迟50ms）内看到新增数据。
*   这证明了KFS基于增量日志解析的实时同步能力已生效。

### 步骤4：断点续传验证（高级）

KFS具备高可靠性，支持断点续传。
1.  在同步过程中，手动停止KFS服务：`./replicator stop`。
2.  在源端继续插入多条数据。
3.  重新启动KFS服务。
4.  观察日志，确认服务重启后自动从断点处继续同步，而非重新全量同步。

<strong>预期结果</strong>：日志中应出现自动恢复（Auto Recovery）相关日志，且目标端数据最终与源端一致。

## 5. 常见问题排查

### Q: 启动时报错端口被占用？
<strong>A:</strong> 检查 `rmi-port` (11000) 或 `kufl-port` (3112) 是否被其他进程占用。可使用 `netstat -tlnp | grep 11000` 查看。若被占用，请修改 `flysync.ini` 中的端口号，并确保防火墙已更新规则。

### Q: 源端数据变更后，目标端无更新？
<strong>A:</strong> 请检查以下三点：
1.  源端数据库是否已开启归档模式及附加日志。
2.  `flysync.ini` 中的同步列表（`replicator.filter.replicate.do`）是否包含变更的表。
3.  检查 `logs/replicator-user.log` 是否有权限认证失败的报错。

### Q: 同步延迟较高？
<strong>A:</strong> KFS设计目标为亚秒级同步。若延迟较高，请检查：
1.  源端数据库CPU负载，KFS进程占用率应控制在 <strong>5%以内</strong>。
2.  是否存在未配置分片同步的大事务。
3.  网络带宽是否瓶颈。

### Q: 进程启动后立即退出？
<strong>A:</strong> 查看 `logs/fsrepsvc.log` 末尾错误信息。常见原因包括：配置文件 `flysync.ini` 语法错误、数据库连接认证失败、或运行用户权限不足。

### Q: 异构表名/列名映射失败？
<strong>A:</strong> 检查 `flysync.ini` 中的映射规则配置。确保源端和目标端的字符集及大小写处理策略一致，必要时配置 `property` 参数进行显式映射。

## 6. 最佳实践

💡 <strong>建议定期校验数据一致性</strong>：利用KFS内置的数据校验功能，定期比对源端和目标端数据，确保同步结果的准确性。

💡 <strong>建议监控源端资源占用</strong>：KFS对源系统性能影响极小，但建议监控源端CPU和IO，确保KFS进程占用率保持在合理范围（<5%），避免影响业务性能。

💡 <strong>建议关注日志归档</strong>：定期清理或归档 `logs` 目录下的日志文件（如 `fsrepsvc.log`、`failure_record_file.log`），避免磁盘空间耗尽导致服务中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
