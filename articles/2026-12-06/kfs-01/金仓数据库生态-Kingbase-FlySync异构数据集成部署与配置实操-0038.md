# 金仓数据库生态｜Kingbase FlySync异构数据集成部署与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档面向已采购 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师，提供标准化的部署与配置指南。KFS是面向同城/异地容灾、数据共享分发及云迁移等场景的异构数据同步软件，支持[实时/增量同步](https://www.kingbase.com.cn/solution/details_556_751.html)、数据一致性校验与修复。<strong>操作目标</strong>是完成HA高可用环境搭建、关键网络端口配置以及验证数据同步链路通畅。本文严格遵循“环境准备-组件安装-HA配置-服务启动-链路验证”流程，确保在异构源（如多种主流关系型数据库、开源数据库、云数据库）到目标端（如多种主流关系型数据库、云数据库）的场景下，数据流转<strong>状态可监控、结果可校验</strong>。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次实操旨在通过命令行方式，在Linux环境下完成KFS的基础安装与HA集群配置。重点解决HA节点标识、RMI端口、KUFL端口等关键参数的正确配置，避免启动失败。最终实现源端数据库到目标端数据库的实时同步链路打通，并通过官方工具验证数据一致性。

### 1.2 系统与环境要求
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 18.04+）。
- <strong>Java环境</strong>：需安装JDK 8或更高版本，确保`java`命令在PATH中可用。
- <strong>网络环境</strong>：源端与目标端数据库之间网络互通；KFS各节点间（含HA虚拟节点）需互通。
- <strong>权限要求</strong>：建议使用非root用户（如`kfsuser`）进行操作，具备sudo权限以修改系统配置。

### 1.3 前置检查清单
1. 确认源端与目标端数据库版本在KFS支持范围内（支持多种主流关系型数据库、开源数据库、云数据库及消息队列）。
2. 确认防火墙已放行所需端口（默认RMI端口11000、KUFL端口3112、管控平台端口8089等）。
3. 准备源端同步账号（需具备CDC读取权限）和目标端写入账号。

## 2. 安装部署实操

### 2.1 基础组件安装
1. <strong>解压安装包</strong>
   将KFS安装包上传至服务器，并解压至指定目录。
   ```bash
   tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
   ```
   <strong>预期结果</strong>：`/opt/kfs/` 目录下生成 `install`、`bin` 等子目录。

2. <strong>生成配置文件</strong>
   在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。此文件是KFS的核心配置，所有服务参数均在此定义。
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
   <strong>注意</strong>：`rmi-port` 默认为 <strong>11000</strong>。HA配置中，`nodeId` 格式为 `IP:PORT::PRIORITY`，示例中默认端口为 <strong>8081</strong>，实际部署中需根据服务器规划指定可用端口。

3. <strong>校验配置</strong>
   执行校验命令，确保配置文件语法正确。
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ```
   <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示，无错误信息。

4. <strong>执行安装</strong>
   ```bash
   ./fspm install
   ```
   <strong>预期结果</strong>：安装程序将配置文件写入系统，并生成相应的服务脚本。

5. <strong>部署License</strong>
   ⚠️ <strong>警告</strong>：License文件包含授权信息，请妥善保管。
   将 `license.dat` 复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

### 2.2 HA高可用集群配置
KFS支持HA部署，确保同步服务的高可用性。HA配置需区分源端集群（Master）和目标端集群（Local）。

1. <strong>配置HA参数</strong>
   在 `flysync.ini` 的 `[defaults]` 段中，确保HA相关参数正确。
   - `repl_ha_local_cluster_server_lists`：目标端集群成员列表。
   - `repl_ha_master_cluster_server_lists`：源端集群成员列表。
   - `repl_ha_local_cluster_node_id`：当前节点ID，格式 `IP:PORT::PRIORITY`。

2. <strong>配置HA节点属性</strong>
   在HA包的 `conf` 目录下创建或修改 `config.properties`，仅包含以下四个键：
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```
   <strong>关键点</strong>：`nodeId` 和 `nodeLists` 中的端口示例为 <strong>8081</strong>，需确保各节点端口唯一。HA至少2台机器加1个可ping通的虚拟节点，虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

### 2.3 关键端口与服务初始化
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志采集。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于Web管理界面。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>注意</strong>：若端口冲突，需在 `flysync.ini` 中修改对应端口值，并更新防火墙规则。

## 3. 同步任务配置与启动

### 3.1 同步链路配置要点
在 `flysync.ini` 中定义具体的同步链路，包括源端（Master）和目标端（Slave）。

1. <strong>配置源端（Master）</strong>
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
   - `property=replicator.filter.replicate.do=flysync.*`：指定同步范围为 `flysync` 模式下的所有表。
   - 恢复参数默认值：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册里的100/10s/300s是示例值，dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。范围由 `property=replicator.filter.replicate.do` 控制。

### 3.2 启动同步服务
1. <strong>启动服务</strong>
   ```bash
   cd /opt/kfs/install
   ./replicator start
   ```
   <strong>预期结果</strong>：服务进程启动，无报错信息。

2. <strong>检查服务状态</strong>
   ```bash
   ./fsrepctl services
   ```
   或针对特定服务：
   ```bash
   ./fsrepctl -service <服务名> status
   ```
   <strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志。

## 4. 验证测试与故障排查

### 4.1 服务状态验证
执行等待命令，确保服务达到ONLINE状态。
```bash
./fsrepctl wait -state ONLINE -limit 300
```
<strong>预期结果</strong>：命令返回成功，或输出中显示所有服务状态为 `state: ONLINE`。

<strong>验证方法</strong>：
- 检查日志文件：`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`。
- 查看同步进度：关注 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围。

### 4.2 数据同步链路验证
1. <strong>源端插入测试数据</strong>
   在源端数据库插入一条测试记录。

2. <strong>目标端核对数据</strong>
   在目标端数据库查询对应记录，确认数据已同步。

3. <strong>一致性校验</strong>
   使用KFS提供的命令行工具或图形化界面进行校验。
   - <strong>MD5模式校验</strong>：适用于全量数据一致性检查。
   - <strong>快照比对</strong>：基于数据库快照进行高效比对。
   - <strong>自动修复</strong>：校验发现差异后，可配置自动修复功能。

   ```bash
   # 示例：执行校验任务（具体命令参考官方手册）
   ./fsrepctl validate --type md5 --task <任务名>
   ```

### 4.3 常见问题与解决方案

### Q: KFS HA部署中，`nodeId` 的标准格式是什么？示例中的8081端口是必须的吗？
A: 标准格式为 `IP:PORT::PRIORITY`。8081仅为文档示例端口，实际部署中需根据服务器规划指定可用端口，确保各节点端口唯一且不冲突。

### Q: 启动KFS服务时，默认的RMI和KUFL端口是多少？如果被占用如何处理？
A: 默认RMI端口为11000，默认KUFL端口为3112。若被占用，需在配置文件 `flysync.ini` 中修改这两个端口值，并确保防火墙放行新端口。

### Q: 如何确认KFS已经成功安装并启动？
A: 检查KFS相关进程是否运行，并通过访问管控平台默认端口（8089）或检查服务日志无报错来确认。执行 `fsrepctl services` 看到 `state: ONLINE` 是最直接的验证。

### Q: 安装过程中发现缺少Java依赖或JDK版本不兼容怎么办？
A: KFS依赖Java环境，请确保安装符合官方支持矩阵要求的JDK版本（通常建议JDK 8或更高）。具体兼容性建议向厂商确认。

### Q: 同步任务启动后，如何验证源端和目标端的数据是否一致？
A: 可使用KFS提供的命令行校验工具或图形化界面，选择MD5模式或基于数据库快照比对进行一致性校验，并观察校验报告中的差异数据。

## 5. 最佳实践建议

💡 <strong>建议</strong>：
1. <strong>端口规划</strong>：在部署前，务必规划好RMI（11000）、KUFL（3112）、管控平台（8089）等端口，避免与现有服务冲突。HA节点间端口需唯一。
2. <strong>HA节点配置</strong>：确保 `flysync.ini` 中的HA集群列表与 `config.properties` 中的 `nodeLists` 成员集合完全一致，不得一处1台、另一处2台。未达到半数节点在线时HA不会选主，需先核对节点数量与在线状态。
3. <strong>同步范围控制</strong>：使用 `property=replicator.filter.replicate.do` 精确控制同步对象，避免同步不必要的大表或日志表，提升同步效率。
4. <strong>监控与日志</strong>：定期查看 `fsrepsvc.log` 和 `replicator-user.log`，监控 `appliedLastSeqno` 和 `appliedLatency`，及时发现同步延迟或中断。
5. <strong>版本兼容性</strong>：源端与目标端数据库版本需在KFS支持范围内。具体版本兼容性建议向厂商确认，特别是对于较新的数据库版本。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
