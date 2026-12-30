# 金仓数据库生态｜Kingbase FlySync异构数据同步软件安装部署与高可用配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a585a0b1-9808-4a00-8c59-1459de793220.webp)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的安装部署、高可用（HA）集群配置及验证工作。KFS 是一款独立的实时数据同步工具，与 KingbaseES 数据库产品互补，不承载业务数据存储与查询。通过本指南，读者将掌握在多种 Linux 发行版及国产操作系统上搭建 KFS 实例的方法，解决 MySQL 源端适配问题，并配置基于仲裁的 HA 集群以确保同步链路的高可用性。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是构建一个稳定、高可用的 KFS 同步环境。我们将完成从安装包解压、配置文件编写到服务启动的全流程，并重点配置 HA 集群模式，确保在主节点故障时，系统能自动切换至备用节点，保障数据同步的连续性。

### 1.2 适用环境与系统要求
KFS 具备广泛的操作系统兼容性，支持在多种主流 Linux 发行版及特定国产操作系统上安装部署。**建议在 CentOS 6.X/7.X、Kylin 4.0、UOS 20、凝思 6.0、湖南麒麟 3.x 及中科方德 OS 等 64 位环境中进行部署**。这些环境经过广泛验证，能够确保 KFS 服务的稳定运行。

在数据库源端支持方面，KFS 支持多种主流关系型数据库、开源数据库及云数据库。例如，它明确支持 DB2 V9.X、V10.X 及 V11.X 版本。对于 MySQL 源端，KFS 能够自动解析 DML 语句，默认解析所有表对象，也可通过配置指定同步范围。

### 1.3 前置检查清单
在开始安装前，请确保满足以下条件：
- 服务器 CPU 架构为 64 位。
- 已创建专用的 KFS 安装用户（如 `kfs_user`），并具备相应目录的读写权限。
- 网络防火墙已放行 KFS 所需端口（详见第 2 节）。
- 源端数据库已开启日志功能（如 MySQL binlog），并创建了具有同步权限的用户。

## 2. 安装部署实操

### 2.1 目录结构与环境变量配置
KFS 的安装目录结构清晰，主要包含 `install-directory`（同步服务安装目录）和 `profile-script`（环境变量文件）。安装过程无需复杂的编译，只需解压并配置环境变量即可。

**步骤 1：解压安装包**
将下载的 KFS 安装包解压至目标目录。
```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/
```
**预期结果**：`/opt/kfs/` 目录下出现 `bin`、`conf`、`lib` 等标准子目录。

**步骤 2：编写 flysync.ini 配置文件**
KFS 的核心配置集中在 `flysync.ini` 文件中。该文件需放置在安装用户的 `$HOME` 目录下。配置文件中必须包含 `[defaults]` 段以及具体的源端/目标端服务段。

```ini
[defaults]
# 安装目录，需与实际解压路径一致
install-directory=/opt/kfs/install
# 环境变量文件路径，由 fspm install 自动生成或更新
profile-script=~/.bash_profile
# RMI 端口，默认 11000，用于服务间通信
rmi-port=11000
# 启用 HA 集群模式
repl_ha_cluster_mode=true
# HA 本地集群配置（目标端）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# HA 主集群配置（源端）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
# 角色定义
role=master
# 源端数据库连接信息
master=DB_HOST
members=DB_HOST
# KUFL 端口，默认 3112，用于日志采集
kufl-port=3112
# 数据库连接参数
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
# 避免 MySQL 解析字符串乱码
enable-heterogeneous-master=true
# 同步范围过滤，flysync.* 表示同步 flysync 库下所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 源端 ServerID，必须唯一
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
# 角色定义
role=slave
# 主节点信息
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
# 目标端数据库连接参数
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```
**预期结果**：配置文件语法正确，关键端口（RMI 11000, KUFL 3112）已定义。

**验证方法**：执行 `fspm validate` 命令。该命令不带参数，仅校验 `flysync.ini` 的语法合法性。
```bash
cd <安装包解压目录>/tools
./fspm validate
```
**预期结果**：若无报错输出，则配置语法正确。

### 2.2 实例初始化与端口确认
**步骤 3：安装并更新环境变量**
执行安装命令，该命令会自动生成 `profile-script` 中的环境变量，确保后续命令可执行。
```bash
./fspm install
```
**预期结果**：提示安装成功，并在 `~/.bash_profile` 中写入 `KFS_HOME` 等相关路径。

**步骤 4：复制 License 文件**
⚠️ **警告**：License 文件是服务启动的必要条件，缺失将导致服务无法启动。
将合法的 `license.dat` 文件复制到 `install-directory` 目录下。
```bash
cp /path/to/license.dat /opt/kfs/install/
```

**步骤 5：启动服务**
```bash
./replicator start
```
**预期结果**：服务进程启动，后台日志开始滚动。

**验证方法**：使用 `fsrepctl` 检查服务状态。
```bash
./fsrepctl services
```
**预期结果**：在输出列表中，找到对应服务，其 `state` 字段应显示为 `ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

## 3. HA 集群配置详解

### 3.1 HA 模式启用与节点优先级
KFS 的 HA 机制基于仲裁投票。在 `flysync.ini` 中，通过 `repl_ha_cluster_mode=true` 启用集群模式。HA 配置分为“本地集群”（Local Cluster，通常指目标端或当前节点所属集群）和“主集群”（Master Cluster，通常指源端集群）。

**关键配置说明**：
- **节点地址格式**：`IP:PORT::PRIORITY`。其中 `PORT` 在示例中常使用 8081，但这仅为示例端口，非全局默认值。管控平台默认 HTTP 端口为 8089，服务中心为 8090，比对服务为 8091。
- **优先级设定**：`PRIORITY` 数字越大，优先级越高。KFS-HA 会自动选择优先级最高的在线节点作为主机（Active Node）。
- **虚拟节点**：HA 至少需要 2 台物理机器加 1 个虚拟节点。虚拟节点的 `nodeId` 端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步任务。

### 3.2 自动恢复与容错参数配置
为防止网络抖动或短暂故障导致不必要的切换，KFS 提供了自动恢复参数。

- `repl_auto_recovery_max_attempts`：最大尝试次数，默认示例值为 100，建议根据实际网络稳定性调整，手册中常设为 30。
- `repl_auto_recovery_delay_interval`：重试间隔，默认示例值为 10s，建议设为 60s 以减少频繁切换。
- `repl_auto_recovery_reset_interval`：重置间隔，默认 300s。

**💡 建议**：在生产环境中，建议将 `repl_auto_recovery_delay_interval` 设置为 60s 以上，避免因瞬间网络波动导致主备频繁切换，影响业务稳定性。

### 3.3 源端/目标端一致性配置
在 HA 场景中，源端和目标端的配置必须保持逻辑一致。
- **`property=ha.KVPrefix`**：用于存储判断前缀，源端和目标端必须保持一致，否则可能导致数据解析错误。
- **`nodeLists` 与 `cluster_server_lists` 一致性**：在 `config.properties`（HA 包 conf 目录）中配置的 `nodeLists`，必须与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 列出完全一致的节点集合。不得出现一处 1 台、另一处 2 台的情况。

## 4. 常见源端适配问题处理

### 4.1 MySQL ServerID 冲突解决
当 KFS 同步 MySQL 源端数据时，KFS 的 Extractor 组件需要生成一个 `serverId` 以标识自身。如果该 ID 与 MySQL 主库或其他 KFS 节点冲突，会导致同步失败。

**解决方案**：
修改 `flysync.ini` 中 `[mysql_master]` 段的配置：
```ini
property=replicator.extractor.dbms.serverId=1001
```
确保该 ID 在 MySQL 集群及所有 KFS 节点中唯一。

### 4.2 字符串乱码问题规避
在同步 MySQL 异构数据时，有时会出现字符串解析乱码。

**解决方案**：
在 `[mysql_master]` 段中添加或修改以下参数：
```ini
enable-heterogeneous-master=true
```
该参数专门用于避免 MySQL 解析字符串时出现的乱码问题，建议在异构同步场景中始终启用。

## 5. 验证测试与最佳实践

### 5.1 服务状态与端口监听验证
安装完成后，需验证关键端口是否被正确监听。
- **RMI 端口**：默认 11000，用于服务间远程调用。
- **KUFL 端口**：默认 3112，用于日志采集通信。
- **HA 通信端口**：如示例中的 8081，需确保防火墙放行。

**验证命令**：
```bash
netstat -tlnp | grep -E '11000|3112|8081'
```
**预期结果**：上述端口应处于 `LISTEN` 状态。

### 5.2 同步链路连通性测试
通过 `fsrepctl wait` 命令等待服务达到稳定状态。
```bash
./fsrepctl wait -state ONLINE -limit 60
```
**预期结果**：命令返回成功，表示服务在 60 秒内达到 `ONLINE` 状态。

随后检查日志 `replicator-user.log`，观察 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency` 是否在合理范围内。

### 5.3 运维最佳实践建议
- **端口管理**：严禁将 8088 写为默认端口。管控平台、服务中心、比对服务的默认端口分别为 8089、8090、8091。自定义端口时，请确保在防火墙中开放相应端口。
- **HA 节点数量**：HA 集群必须满足“半数以上节点在线”才能选主。若节点数为 3，则至少需要 2 个节点在线。虚拟节点仅用于仲裁，不计入业务承载节点。
- **日志监控**：重点关注 `fsrepsvc.log` 和 `failure_record_file.log`。若出现 `state: ERROR`，请立即排查网络连通性及数据库权限。
- **版本一致性**：KFS 版本与数据库版本相互独立。请确保 KFS 安装包与目标数据库版本兼容，具体兼容性建议向厂商确认。

---

### Q：KFS 支持哪些操作系统和数据库版本？
A：KFS 支持 CentOS 6/7, Kylin 4.0, UOS 20, 凝思 6.0, 湖南麒麟 3.x, 中科方德 OS 等 64 位系统。支持 DB2 V9.X/V10.X/V11.X 版本，以及多种主流关系型数据库和开源数据库。

### Q：安装 KFS 时，关键端口有哪些默认值？
A：RMI 端口默认为 11000，KUFL 端口默认为 3112。HA 配置示例中使用了 8081 端口，但该值仅为示例，非全局默认。管控平台默认 HTTP 端口为 8089，服务中心为 8090，比对服务为 8091。

### Q：在 HA 模式下，如何决定哪个节点是主节点？
A：配置节点地址格式为 `IP:PORT::PRIORITY`。KFS-HA 自动选择优先级编号（PRIORITY）数字越大的节点作为主机。若节点数不足半数，则不会进行主备切换。

### Q：同步 MySQL 源端时，遇到 serverId 冲突或乱码怎么办？
A：冲突时，修改 `property=replicator.extractor.dbms.serverId` 确保唯一。乱码时，设置 `enable-heterogeneous-master=true` 以避免解析错误。

### Q：KFS 安装目录结构是怎样的？
A：主要包含 `install-directory`（同步服务安装目录，如 `/opt/kfs/install`）和 `profile-script`（环境变量文件，如 `~/.bash_profile`）。配置文件 `flysync.ini` 位于安装用户的 `$HOME` 目录下。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
