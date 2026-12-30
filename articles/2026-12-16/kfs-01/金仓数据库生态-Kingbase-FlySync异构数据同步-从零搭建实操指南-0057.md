# 金仓数据库生态｜Kingbase FlySync异构数据同步：从零搭建实操指南

本文旨在帮助已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，从零开始完成[异构数据库间的实时数据同步链路](https://www.kingbase.com.cn/product/details_552_584.html)搭建。KFS基于CDC（Change Data Capture）技术，支持亚秒级实时同步、断点续传及数据一致性校验，适用于同城/异地容灾、数据库平滑升级替换及数据集中分发等场景。

<strong>操作目标</strong>：完成KFS基础环境部署，配置源端（Master）与目标端（Slave）角色，实现特定对象过滤同步，并通过可视化平台验证链路状态。
<strong>适用环境</strong>：Linux操作系统（需确认glibc等基础库兼容），Java环境（JDK 1.8或更高），源端与目标端网络互通。

## 1. 环境准备与前置检查

在部署KFS之前，必须确保源端数据库和目标数据库满足CDC捕获与回放的基础条件。源端需开启归档模式（Oracle/PostgreSQL系）或Binlog（MySQL系），并确保同步用户具有读取日志的权限。目标端需确保目标库存在且可写，用户具有对应Schema的写入权限。

<strong>网络与端口检查</strong>：
确保源端与目标端之间网络互通，且防火墙已开放以下关键端口：
- <strong>RMI端口</strong>：默认 `11000`（用于服务间通信）
- <strong>KUFL端口</strong>：默认 `3112`（用于日志捕获与传输）
- <strong>管控平台端口</strong>：默认 `8089`（用于可视化监控）

<strong>预期结果</strong>：源端日志文件可被KFS进程读取，目标端数据库连接正常，关键端口无冲突。

## 2. 安装部署指南

### 2.1 解压安装包

从官方渠道获取KFS安装包，并在安装用户 `$HOME` 目录下执行解压。

```bash
# 示例：解压至 /opt/kfs
tar -zxvf kingbase_flysync-*.tar.gz -C /opt/kfs
```

<strong>预期结果</strong>：`/opt/kfs` 目录下生成 `bin`, `conf`, `lib`, `data` 等标准文件夹结构。

### 2.2 配置环境变量

KFS依赖 `flysync.ini` 进行配置，无需设置 `KFS_HOME` 等环境变量，但需确保系统 `JAVA_HOME` 指向正确的JDK路径。

```bash
# 编辑 ~/.bash_profile
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk
export PATH=$JAVA_HOME/bin:$PATH
source ~/.bash_profile
```

<strong>验证方法</strong>：执行 `java -version` 确认版本符合要求，执行 `env | grep JAVA_HOME` 确认变量生效。

### 2.3 服务初始化

进入安装目录，执行 `fspm` 工具进行服务初始化。

```bash
cd <安装包解压目录>/tools
./fspm init
```

<strong>预期结果</strong>：生成默认的配置文件和日志目录，无报错信息。

## 3. 关键配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中，需分别配置源端（Master）和目标端（Slave）的角色、数据源连接信息及同步过滤规则。

### 3.1 角色定义：源端 (Master) 与 目标端 (Slave)

在 `flysync.ini` 中定义 `[defaults]` 及具体的源/目标段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群模式配置（如需高可用）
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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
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

<strong>关键说明</strong>：
- `datasource-type` 指定源/目标数据库类型。
- `replication-host/port/user/password` 为实际数据库连接信息。
- <strong>恢复参数默认值</strong>：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值（如100/10s）仅为示例，需标注“示例”。

### 3.2 同步对象过滤配置

使用 `property=replicator.filter.replicate.do` 指定同步范围，支持正则表达式。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

<strong>示例</strong>：仅同步 `flysync` 模式下的所有对象。
```ini
property=replicator.filter.replicate.do=flysync.*
```

⚠️ <strong>警告</strong>：错误配置可能导致全表同步，严重影响性能或产生数据冲突。务必在测试环境验证过滤规则。

### 3.3 高可用配置（HA）

若需部署高可用集群，需在 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>HA拓扑硬约束</strong>：
- HA至少2台机器 + 1个虚拟节点：虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。
- 目标端 `local` 列表放目标集群成员，`master` 列表放源集群成员，两者不得混列。
- 未达到半数节点在线时HA不会选主；切换前需核对节点数量与在线状态。

## 4. 启动与验证测试

### 4.1 启动服务

使用 `fspm` 工具安装配置并启动服务。

```bash
# 1. 校验配置
./fspm validate

# 2. 安装配置
./fspm install

# 3. 复制许可证
cp license.dat /opt/kfs/install/

# 4. 启动复制器
./replicator start
```

<strong>预期结果</strong>：进程启动成功，无报错。

### 4.2 验证同步状态

使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态
./fsrepctl services

# 或检查特定服务
./fsrepctl -service replicator status
```

<strong>验证方法</strong>：执行后应看到 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 或 `failure_record_file.log`。

<strong>同步状态指标</strong>：
- 使用 `state: ONLINE / OFFLINE / ERROR`，<strong>不得</strong>使用 `running/active/UP`。
- 配合 `appliedLastSeqno` 增长与 `appliedLatency` 判断同步是否实时。

### 4.3 数据一致性校验

1. 在源端插入测试数据。
2. 等待同步延迟降至亚秒级。
3. 在目标端查询该数据，比对字段值。
4. 使用KFS内置校验工具进行全量/增量一致性比对，查看具体数据差异。

<strong>预期结果</strong>：目标端数据与源端完全一致，监控平台显示同步速率稳定，延迟极低。

## 5. 常见问题 (FAQ)

### Q：启动时报错“RMI端口被占用”怎么办？
A：检查默认 `11000` 端口是否被其他进程占用，或在 `flysync.ini` 的 `[defaults]` 中修改 `rmi-port` 为空闲端口。

### Q：同步延迟较高，如何排查？
A：检查网络带宽、源端日志生成速率、目标端事务提交频率，以及是否因大事务导致回放阻塞。

### Q：异构同步中，Oracle CLOB/BLOB字段同步失败？
A：确认KFS版本是否支持该类型字段，检查目标端对应字段类型是否兼容，必要时调整数据转换规则。

### Q：如何确认同步链路是否真的在捕获数据？
A：在源端执行DML操作，查看KFS日志中是否有对应的Extract进程记录，并在监控平台观察队列长度变化。

### Q：目标端数据冲突如何解决？
A：KFS支持冲突检测与解决策略（如最后写入获胜、忽略、报错等），需在配置文件中明确指定冲突处理规则。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
