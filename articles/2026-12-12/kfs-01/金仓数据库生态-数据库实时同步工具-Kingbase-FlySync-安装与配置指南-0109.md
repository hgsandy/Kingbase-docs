# 金仓数据库生态｜数据库实时同步工具 Kingbase FlySync 安装与配置指南

本文档面向已采购电科金仓异构数据同步软件 [Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）的 DBA 和运维工程师。目标是提供一份“跟着做就能跑通”的实操指南，帮助您在兼容的操作系统环境下完成 KFS 的部署、基础配置及链路验证。KFS 是一款面向异构数据平台的实时/增量同步工具，具备物理日志解析、断点续传、数据一致性校验及可视化管控能力，支持多种同步拓扑及国产化软硬件环境。

<strong>操作目标与环境准备</strong>

KFS 兼容中标麒麟、银河麒麟、Linux 等主流操作系统，支持 X86、龙芯、飞腾、鲲鹏等 CPU 架构。部署方式分为集中部署（KFS 与数据库同机）和分离部署（KFS 与数据库异机）。在开始安装前，请确保操作环境满足以下前置条件：

1.  <strong>操作系统检查</strong>：确认目标服务器已安装受支持的 Linux 发行版或国产操作系统。
2.  <strong>权限准备</strong>：建议使用非 root 用户（如 `kfs_user`）进行安装，并赋予该用户对安装目录的读写权限。
3.  <strong>端口预留</strong>：确保防火墙或安全组未占用 KFS 组件所需的默认端口。根据官方标准，<strong>管控平台默认端口为 8089，服务中心默认端口为 8090，比对服务默认端口为 8091</strong>。请预留这些端口，避免与其他服务冲突。
4.  <strong>依赖检查</strong>：确保系统已安装基础运行库（如 JDK，具体版本建议向厂商确认）。

<strong>安装包获取与解压</strong>

KFS 提供 Linux 和 Windows 平台的一体化安装包及手动部署包。以下以 Linux 平台为例，展示标准命令行形态的安装链路。

<strong>步骤1：解压安装包</strong>

将安装包上传至服务器，并解压到目标安装目录。

```bash
# 假设安装包名为 kfs-install.tar.gz，解压至 /opt/kfs/
tar -zxvf kfs-install.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs/` 目录下出现 `bin`、`conf`、`lib` 等标准目录结构。

<strong>步骤2：初始化配置文件</strong>

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置入口，所有服务参数均在此定义。

```bash
# 创建配置文件
touch ~/.bash_profile
# 注意：KFS 配置写在 flysync.ini 的 [defaults] 段，由 fspm install 更新 profile-script
# 请勿手动 export KFS_HOME / RMI_PORT / KUFL_PORT，这些由工具自动管理
```

<strong>关键配置项说明</strong>：
在 `flysync.ini` 中，需配置 `install-directory`、`profile-script` 以及 RMI 端口等基础信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

<strong>预期结果</strong>：配置文件生成，无语法错误。

<strong>验证方法</strong>：执行 `fspm validate`（整行不带参数）校验配置文件。若输出校验通过信息，则配置合法。

<strong>服务组件安装</strong>

KFS 的核心组件包括服务中心（Manager）、管控平台（Console）、比对服务（Compare）和同步程序（Replicator）。使用 `fspm` 工具进行标准化安装。

<strong>步骤3：执行安装</strong>

使用 `fspm install` 命令完成组件安装。

```bash
# 进入安装目录下的 bin 文件夹
cd <安装包解压目录>/tools

# 执行安装命令
./fspm install
```

<strong>预期结果</strong>：安装程序将配置文件写入指定目录，并生成相应的服务脚本。

<strong>步骤4：部署 License</strong>

将获取的 `license.dat` 文件复制到安装目录。

```bash
# 复制 license 文件到安装目录
cp /path/to/license.dat /opt/kfs/install/
```

<strong>⚠️ 警告</strong>：License 文件是 KFS 运行的必要凭证，若缺失或过期，同步服务将无法启动。请妥善保管。

<strong>步骤5：启动同步程序</strong>

启动核心的同步引擎 `replicator`。

```bash
# 启动 replicator 服务
./fspm start replicator
```

<strong>预期结果</strong>：服务启动成功，无报错信息。

<strong>验证方法</strong>：使用 `fsrepctl services` 或 `fsrepctl -service replicator status` 查看服务状态。

```bash
# 查看服务状态
./fsrepctl services
```

<strong>关键验证点</strong>：输出中应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

<strong>配置步骤</strong>

KFS 支持丰富的异构数据源，配置时需明确源端与目标端的角色。以下以 MySQL 源端至 KingbaseES 目标端的同步为例，展示核心配置逻辑。

<strong>步骤6：配置源端（Master）</strong>

在 `flysync.ini` 中定义源端数据库连接信息。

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>参数说明</strong>：
- `replication-host/port/user/password`：源端数据库连接信息。
- `datasource-type`：指定数据源类型。
- `repl_auto_recovery_*`：恢复参数默认值，示例中为 30 次、60 秒、300 秒。

<strong>步骤7：配置目标端（Slave）</strong>

定义目标端 KingbaseES 的连接信息。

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

<strong>⚠️ 警告</strong>：请确保目标端数据库已创建对应的同步用户，并赋予必要的权限。密码字段 `<占位符>` 请替换为实际密码。

<strong>验证方法</strong>：再次执行 `fspm validate` 确保源端与目标端配置无冲突。

<strong>高可用（HA）配置要点</strong>

若需部署高可用环境，需额外配置 HA 参数。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。

<strong>步骤8：配置 HA 集群</strong>

在 `flysync.ini` 中配置 HA 集群信息，并在 HA 包 `conf` 目录下的 `config.properties` 中配置节点信息。

`flysync.ini` HA 配置示例：
```ini
[defaults]
# ... 其他配置
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

`config.properties` 配置示例：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键约束</strong>：
- `nodeId` 和 `nodeLists` 只出现在 `config.properties`。
- `flysync.ini` 的 HA 键是 `repl_ha_local_cluster_*`（目标端集群）与 `repl_ha_master_cluster_*`（源端集群），两边不得互换。
- 虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- 未达到半数节点在线时 HA 不会选主，切换前需核对节点状态。

<strong>验证测试</strong>

<strong>步骤9：验证同步链路</strong>

启动服务后，通过管控平台或命令行验证链路状态。

```bash
# 等待服务进入 ONLINE 状态
./fsrepctl wait -state ONLINE -limit 300
```

<strong>预期结果</strong>：命令返回成功，服务状态为 `ONLINE`。

<strong>步骤10：数据一致性校验</strong>

KFS 支持数据一致性比对和修复。可通过管控平台查看同步速率、拓扑及状态。

<strong>验证方法</strong>：
1.  登录管控平台（默认端口 8089）。
2.  查看监控看板，确认同步任务状态为“运行中”。
3.  检查日志文件 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`，确认无报错。
4.  对比源端与目标端数据，确认一致性。

<strong>常见问题 (FAQ)</strong>

### Q：KFS 支持哪些具体的操作系统版本和 CPU 架构？
A：KFS 兼容中标麒麟、银河麒麟、Linux 等操作系统；支持 X86、龙芯、飞腾、鲲鹏等 CPU 架构。具体版本兼容性建议向厂商确认。

### Q：在 Linux 环境下，如何正确解压并启动 KFS 的服务中心（Manager）组件？
A：解压安装包至指定目录，使用 `fspm install` 安装，然后使用 `fspm start` 启动对应组件。KFS 使用 `fspm` 工具统一管理，无需手动编写启动脚本。

### Q：配置同步链路时，如何正确设置源端和目标端的数据库连接参数？
A：在 `flysync.ini` 中分别定义 `[master]` 和 `[slave]` 段。源端填写 `replication-host`、`replication-port`、`replication-user` 等；目标端填写对应的 KingbaseES 连接信息。确保 `datasource-type` 正确标识源和目标类型。

### Q：如何验证 KFS 安装成功且同步链路已正常打通？
A：执行 `fsrepctl services` 查看服务状态是否为 `state: ONLINE`。同时检查日志文件无报错，并在管控平台确认同步任务运行正常。

### Q：安装或启动过程中遇到权限不足或端口冲突该如何处理？
A：确保使用有权限的用户操作，并检查安装目录权限。端口冲突时，需在 `flysync.ini` 中修改 `rmi-port` 或自定义端口，并确保防火墙开放新端口。

<strong>最佳实践</strong>

💡 <strong>建议</strong>：在生产环境中，建议启用高可用（HA）部署，以保障同步服务的连续性。HA 配置需严格遵循节点数量要求，确保未达到半数节点在线时不盲目切换。

💡 <strong>建议</strong>：对于大规模数据同步，可利用 KFS 企业版的多线程并行解析、小事务合并入库及数据传输压缩特性，提升同步性能。企业版支持最小同步延迟 50ms，极限同步性能为单个数据源日增归档量 ≤5TB。

💡 <strong>建议</strong>：定期使用 KFS 的数据一致性比对和修复功能，确保源端与目标端数据的一致性。特别是在网络波动或主备切换后，应及时进行校验。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
