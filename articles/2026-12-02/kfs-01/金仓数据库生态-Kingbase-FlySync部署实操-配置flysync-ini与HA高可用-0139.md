# 金仓数据库生态｜Kingbase FlySync部署实操：配置flysync.ini与HA高可用

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a57a9dc8-b060-49a2-acff-4cad18a69ce2.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。操作目标是通过标准命令行完成KFS的基础安装，配置核心文件 `flysync.ini` 实现异构数据源的实时同步，并通过 `config.properties` 配置高可用（HA）集群，确保业务连续性。

**适用环境**：Linux操作系统（CentOS 7/8、RHEL 7/8等主流发行版），已安装兼容版本的JDK。网络环境需开放KFS内部通信端口及管控平台端口。

## 1. 环境准备与前置检查

在开始安装前，必须确保服务器环境满足KFS的运行要求。KFS基于增量日志解析技术，对网络连通性和端口占用较为敏感。

**1.1 端口与依赖检查**

KFS运行依赖多个内部端口，安装前需确认这些端口未被其他服务占用。

*   **RMI端口**：默认 `11000`（用于服务间通信）。
*   **Kufl端口**：默认 `3112`（用于日志捕获）。
*   **管控平台端口**：默认 `8089`（HTTP访问）。
*   **服务中心端口**：默认 `8090`。
*   **比对服务端口**：默认 `8091`。

执行以下命令检查端口占用情况：

```bash
netstat -tlnp | grep -E '(11000|3112|8089|8090|8091)'
```

**预期结果**：命令应无输出，或仅显示KFS相关进程占用的端口。若显示其他进程占用，需修改配置或停止冲突服务。

> 💡 **建议**：生产环境中，建议将KFS的管控平台端口从默认的8089修改为非标准端口，并通过防火墙策略限制访问IP，以增强安全性。

## 2. 安装部署实操

KFS的安装采用解压即用模式，无需复杂的编译过程。

**2.1 解压安装包**

将安装包上传至服务器，并在目标安装用户（如 `kfsadmin`）的 `$HOME` 目录下解压。

```bash
# 假设安装包名为 kfs_install_package.tar.gz
tar -zxvf kfs_install_package.tar.gz
```

**预期结果**：生成 `kingbase-flysync` 目录，包含 `bin`、`conf`、`lib` 等子目录。

**验证方法**：
```bash
ls -l ./kingbase-flysync/bin/fspm
```
若文件存在且可执行，说明解压成功。

**2.2 配置环境变量**

KFS不依赖全局环境变量 `KFS_HOME`，而是通过 `flysync.ini` 中的 `profile-script` 参数来更新用户的环境变量。

在 `$HOME` 目录下创建或编辑 `flysync.ini` 文件。这是KFS的核心配置文件。

## 3. 关键配置步骤

配置分为两部分：定义同步链路的 `flysync.ini` 和定义HA集群的 `config.properties`。

### 3.1 配置同步链路 (`flysync.ini`)

`flysync.ini` 用于定义源端、目标端及同步规则。

**操作步骤**：

1.  编辑 `$HOME/flysync.ini`。
2.  在 `[defaults]` 段中配置基础路径和HA模式。
3.  在源端段（如 `[mysql_master]`）配置源数据库连接信息。
4.  在目标端段（如 `[kes_slave]`）配置目标数据库连接信息。
5.  配置同步范围过滤。

**配置示例**：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端HA集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围控制：默认解析所有表DML，此处指定同步flysync库下所有表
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

**关键参数说明**：
*   `property=replicator.filter.replicate.do`：用于指定同步范围。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。若不配置，默认解析所有表对象DML。
*   `repl_auto_recovery_*`：恢复参数。`repl_auto_recovery_max_attempts` 默认为30，`repl_auto_recovery_delay_interval` 默认为60s，`repl_auto_recovery_reset_interval` 默认为300s。这些是官方默认值，手册中的其他数值仅为示例，**请勿随意修改默认值**。

**验证方法**：
执行 `fspm validate` 校验配置语法。
```bash
cd /opt/kfs/install/bin
./fspm validate
```
**预期结果**：输出 `Validate flysync.ini success`，无错误信息。

### 3.2 配置高可用集群 (`config.properties`)

HA配置位于安装目录的 `conf` 文件夹下，文件名为 `config.properties`。

**操作步骤**：

1.  进入安装目录的 `conf` 文件夹：`cd /opt/kfs/install/conf`。
2.  编辑 `config.properties`。

**配置示例**：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**关键约束**：
*   **端口注意**：示例中的 `8081` 为HA通信端口示例值，**非**管控平台默认端口（8089）。请根据实际网络规划修改。
*   **节点格式**：`nodeId` 格式为 `IP:PORT::PRIORITY`。数字越大优先级越高，KFS会自动选举优先级最高的节点为主节点。
*   **集群一致性**：`nodeLists` 必须包含集群内所有节点，且与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 成员集合完全一致。
*   **虚拟节点**：若需参与仲裁但不承载同步，可使用 `-1::0` 格式（如 `DB_HOST:-1::0`）。

**⚠️ 警告**：严禁将源端集群节点和目标端集群节点混入同一个 `local` 列表。`repl_ha_local_cluster_*` 仅配置目标端集群成员，`repl_ha_master_cluster_*` 仅配置源端集群成员。

## 4. 安装启动与验证

配置完成后，执行安装并启动服务。

**4.1 执行安装与启动**

```bash
# 1. 执行安装（更新环境变量等）
cd /opt/kfs/install/bin
./fspm install

# 2. 复制 License 文件
cp /path/to/license.dat /opt/kfs/install/

# 3. 启动同步服务
./replicator start
```

**4.2 状态验证**

使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看所有服务状态
./fsrepctl services

# 或检查特定服务状态
./fsrepctl -service replicator status
```

**预期结果**：
*   服务状态显示 `state: ONLINE`。
*   日志文件 `fsrepsvc.log` 中无 `ERROR` 级别报错。
*   日志文件 `replicator-user.log` 中应能看到同步任务启动信息。

**4.3 同步功能验证**

1.  在源端数据库插入测试数据。
2.  在目标端数据库查询相同数据。
3.  **预期结果**：目标端数据实时出现，且数据内容一致。

**4.4 HA高可用验证**

1.  模拟主节点宕机：`kill -9 <master_pid>`。
2.  观察日志 `fsrepsvc.log`，寻找 `Failover` 或 `New Master Selected` 关键字。
3.  检查备用节点状态是否变为 `ONLINE` 并接管服务。

**预期结果**：在未达到半数节点在线前，HA不会发生切换。切换后，业务连接应能自动指向新的主节点，且数据同步不中断。

## 5. 常见问题 (FAQ)

### Q：KFS 默认管控平台 HTTP 端口是多少？若被占用如何修改？
A：默认管控平台HTTP端口为 **8089**，服务中心端口为 **8090**，比对服务端口为 **8091**。若被占用，需在 `flysync.ini` 或相关服务配置文件中修改对应端口，并重启服务。注意不要将HA示例端口（如8081）误认为管控端口。

### Q：在 `flysync.ini` 中如何精确指定只同步某个库下的特定表？
A：使用 `property=replicator.filter.replicate.do` 参数。例如，若要同步 `flysync` 库下的 `table_a` 和 `table_b`，可配置为 `property=replicator.filter.replicate.do=flysync.table_a,flysync.table_b`。默认情况下，若不配置此参数，KFS会解析所有表对象的DML。

### Q：HA 配置中 `nodeId` 的优先级数字越大代表越优先成为主节点吗？
A：是的。`nodeId` 格式为 `IP:PORT::PRIORITY`，**PRIORITY 数字越大，优先级越高**。KFS-HA 机制会自动选择优先级最高的在线节点作为主节点（Master）。

### Q：KFS 支持哪些具体的 Oracle 和 MySQL 版本组合进行异构同步？
A：KFS支持丰富的异构数据源。源端支持 Oracle (10g/11g/12c/19c)、MySQL (5.5.48/5.7/8.0)等；目标端同样支持这些版本及 KingbaseES、国产数据库、DB2 等。具体兼容性建议向厂商确认，以确保版本匹配。

### Q：如果主节点宕机，KFS 的自动切换机制默认开启吗？如何验证切换成功？
A：在 `flysync.ini` 中设置 `repl_ha_cluster_mode=true` 即开启HA模式。验证切换成功的方法是：检查备用节点的 `fsrepsvc.log` 日志中是否出现 `state: ONLINE` 的切换记录，并确认 `fsrepctl services` 显示新主节点状态正常。同时，业务连接应能无缝切换至新主节点。

## 6. 最佳实践

*   **配置隔离**：生产环境中，建议将 `flysync.ini` 中的敏感信息（如密码）进行加密处理，或使用外部密钥管理服务，避免明文存储。
*   **HA 优先级规划**：根据服务器硬件性能（CPU、内存、磁盘IO）设置 `PRIORITY`。确保高性能节点优先成为主节点，以提升同步吞吐量和容灾恢复速度。
*   **监控集成**：利用KFS提供的统一可视化管控平台，监控同步延迟（`appliedLatency`）和吞吐量。设置阈值告警，及时发现同步阻塞或延迟过高的问题。
*   **端口管理**：严格区分管控端口（8089/8090/8091）与内部通信端口（11000/3112）。在防火墙策略中，仅开放必要的管控端口给运维网段，内部通信端口应在服务器内部放行。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
