# 金仓数据库生态｜Kingbase FlySync级联拓扑配置实操指南

本指南旨在帮助已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，快速构建并验证<strong>级联同步</strong>拓扑。级联拓扑通过多个“1对1”数据链路串联，实现数据从源端经中间端流转至目标端。本文基于KFS V001R006C003B20220107版本及后续兼容版本编写，重点解决多节点间的数据流转、中间节点同步控制及网络连通性配置问题。

## 1. 操作目标与适用环境

<strong>操作目标</strong>：完成源端、中间端、目标端三节点的KFS级联拓扑配置，确保数据链路畅通，并掌握通过参数控制中间节点数据是否继续同步至下游的方法。

<strong>适用环境</strong>：
- <strong>操作系统</strong>：Linux（CentOS/RedHat等主流发行版）。
- <strong>组件部署</strong>：KFS服务与数据库集中部署在同一台服务器上。
- <strong>网络环境</strong>：源端、中间端、目标端服务器间网络互通，防火墙已开放必要端口。
- <strong>数据库支持</strong>：源端支持多种主流关系型数据库（如Oracle），中间端支持多种主流关系型数据库（如KES），目标端支持多种主流关系型数据库（如MySQL）。

## 2. 环境准备与前置检查

在开始配置前，必须确保基础环境满足级联同步要求。

1. <strong>网络连通性检查</strong>
   确保源端、中间端、目标端服务器之间可以互相Ping通。
   ```bash
   # 示例：在中间端测试源端和目标端连通性
   ping DB_HOST
   ping DB_HOST
   ```

2. <strong>主机名解析配置</strong>
   在所有节点的 `/etc/hosts` 文件中添加其他节点的主机名与IP映射，避免DNS解析延迟或失败。
   ```text
   # /etc/hosts 示例内容
   DB_HOST oracle_source_host
   DB_HOST kes_mid_host
   DB_HOST mysql_target_host
   ```

3. <strong>端口白名单开放</strong>
   根据纠错依据，需确保以下端口在防火墙中放行：
   - <strong>RMI端口</strong>：默认 `11000`，用于服务间通信。
   - <strong>KUFL端口</strong>：默认 `3112`，用于日志捕获传输。
   - <strong>HA端口</strong>：示例中常用 `8081`，用于高可用集群通信。
   - <strong>管控/服务端口</strong>：`8089`（管控平台）、`8090`（服务中心）、`8091`（比对服务）。

4. <strong>数据库权限准备</strong>
   - <strong>源端</strong>：确保KFS用户拥有读取Redo日志或归档日志的权限。
   - <strong>中间端/目标端</strong>：确保KFS用户拥有对目标库的读写权限。

## 3. 级联拓扑配置详解

级联拓扑的核心在于配置多个独立的“1对1”链路。我们将分别配置源端、中间端和目标端的 `flysync.ini` 配置文件。

### 3.1 源端配置（Oracle -> KES）

源端KFS实例负责捕获源数据库变更，并发送给中间端。

<strong>配置文件</strong>：`flysync.ini`
<strong>关键参数说明</strong>：
- `role=master`：标识该实例为源端。
- `replication-host`：指向中间端KFS服务的IP。
- `datasource-type`：指定源数据库类型。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112

[oracle_master]
role=master
# 源端数据库信息
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# Oracle Redo解析相关配置，具体路径依实际环境而定
oracle-redo-path=/u01/app/oracle/archivelog

# 同步范围控制：默认解析所有表，此处可指定特定库或表
# property=replicator.filter.replicate.do=SCHEMA.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：源端KFS服务启动后，能成功连接Oracle数据库并捕获日志。

### 3.2 中间端配置（接收源端 -> 发送目标端）

中间端KFS实例具有双重角色：作为下游的“源端”发送数据，同时作为上游的“目标端”接收数据。<strong>这是级联拓扑的关键节点</strong>。

<strong>配置文件</strong>：`flysync.ini`
<strong>关键策略</strong>：通过配置两个独立的Replicator实例或队列，实现数据的“接收-写入-再发送”。

```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11001  # 中间端建议区分端口，避免冲突
kufl-port=3113

# 实例1：作为目标端，接收来自源端的数据
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
# 连接中间端本地数据库
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase

# 实例2：作为源端，将数据发送给目标端
[kes_forward_master]
role=master
replication-host=DB_HOST  # 指向目标端IP
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
# 注意：此处datasource-type应指向中间端数据库类型
```

<strong>⚠️ 警告</strong>：中间端若需控制数据是否同步到目标端，需重点配置 `property=replicator.filter.replicate.do`。若希望中间端仅作为缓存不向外同步，可在此处过滤掉所有表或停止该实例。

### 3.3 目标端配置（接收中间端）

目标端KFS实例仅作为接收方，将数据写入目标数据库。

<strong>配置文件</strong>：`flysync.ini`
<strong>关键参数说明</strong>：
- `master`：指向中间端KFS服务的IP。

```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11002
kufl-port=3114

[mysql_target]
role=slave
master=DB_HOST  # 指向中间端IP
master-kufl-port=3113
members=DB_HOST
# 连接目标端本地数据库
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
```

## 4. 启动与验证

配置完成后，需按顺序启动各节点KFS服务，并验证链路状态。

### 4.1 启动服务

在各节点执行以下命令启动KFS服务：

```bash
# 1. 校验配置
fspm validate

# 2. 安装/更新配置
fspm install

# 3. 启动Replicator服务
replicator start
```

### 4.2 状态验证

使用 `fsrepctl` 命令检查服务状态，确保所有节点状态为 `ONLINE`。

```bash
# 检查服务状态
fsrepctl services
# 预期输出应包含：state: ONLINE
```

<strong>验证方法</strong>：
1. <strong>链路连通性</strong>：在管控平台或命令行查看各Replicator实例的连接状态，确认源->中、中->目的链路均为“已连接”。
2. <strong>数据一致性</strong>：
   - 在源端Oracle插入一条测试记录。
   - 检查中间端KES数据库，确认记录已到达。
   - 检查目标端MySQL数据库，确认记录已到达。
   - 对比三处数据，确保字段值、时间戳一致。

### 4.3 级联控制验证

若需测试中间节点是否同步数据：
1. 修改中间端 `flysync.ini` 中的 `property=replicator.filter.replicate.do`，过滤掉测试表。
2. 重启中间端KFS服务。
3. 在源端更新测试表数据。
4. 检查目标端，确认目标端不再接收该表数据，而中间端本地数据库仍有更新（取决于具体配置）。

## 5. 常见问题

### Q: 级联同步中，中间端数据延迟大怎么办？
A: 检查中间端和目标端的网络带宽，增加KFS实例的线程数，或调整批量提交大小。确保中间端服务器资源充足，避免KFS与数据库争抢CPU/IO。

### Q: 源端Oracle Redo日志解析失败？
A: 检查Oracle归档日志路径配置是否正确，KFS运行用户是否有读取权限，以及Redo日志是否完整未损坏。

### Q: 中间端KFS启动失败，提示端口冲突？
A: 检查RMI端口（默认11000）、KUFL端口（默认3112）和HA端口（默认8081）是否被其他进程占用。级联场景中，不同实例建议使用不同端口。

### Q: 如何确保中间节点不向目标端同步数据？
A: 在中间端KFS配置中，通过 `replicator.filter.replicate.do` 参数过滤掉所有表，或停止指向目标端的同步任务实例。

### Q: 目标端MySQL写入报错？
A: 检查目标端KFS与MySQL的连接配置，确保MySQL用户有写入权限，且字符集兼容。注意MySQL版本差异可能导致的数据类型转换问题。

## 6. 最佳实践

💡 <strong>网络规划</strong>：建议源端、中间端、目标端部署在低延迟网络中，避免跨广域网级联导致高延迟。若必须跨网段，请确保防火墙策略稳定。

💡 <strong>主机名解析</strong>：务必在所有节点配置 `/etc/hosts` 或使用稳定的DNS，避免IP变更导致同步中断。

💡 <strong>资源隔离</strong>：中间端服务器若同时运行数据库和KFS，建议为KFS分配独立CPU和内存资源，避免影响数据库性能。

💡 <strong>配置备份</strong>：定期备份KFS配置文件，特别是涉及IP和端口配置的部分，以便故障时快速恢复。

💡 <strong>同步范围控制</strong>：默认KFS解析所有表对象的DML语句。在生产环境中，建议通过 `property=replicator.filter.replicate.do` 精确指定同步范围，减少不必要的网络传输和解析开销。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
