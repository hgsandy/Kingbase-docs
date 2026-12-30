# 金仓数据库生态｜Kingbase FlySync异构数据同步软件安装与高可用配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6a66a090-ba1f-4649-9373-85e69bc6ee77.webp)

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)是一款面向异地容灾和数据集中共享场景的异构数据实时/增量同步工具。本文档旨在为运维工程师提供在中标麒麟、银河麒麟及主流 Linux 操作系统下的标准化安装与配置指南。通过遵循本指南，您可以顺利完成 KFS 的部署，确保管控平台、服务中心、比对服务及同步程序正确注册，并解决异构数据同步场景下的端口配置准确性及高可用（HA）基础设置问题，排除因环境不兼容或配置错误导致的部署失败。

## 1. 操作目标

### 1.1 本文档适用范围
本文档适用于已采购 KFS 的 DBA 和运维工程师。重点解决在特定操作系统环境下的安装流程、异构数据同步场景下的部署可行性、端口配置准确性及高可用（HA）基础设置。

### 1.2 核心同步场景概述
KFS 采用物理日志解析技术，实现异构数据平台间的实时、增量数据同步，保证数据不丢失、状态可监控。支持的源端包括多种主流关系型数据库、开源数据库及云数据库；目标端同样支持广泛的数据库及消息队列类型。

## 2. 环境准备

### 2.1 操作系统与硬件兼容性检查
KFS 具备广泛的系统兼容性，支持中标麒麟、银河麒麟及其他 Linux 发行版。在硬件架构方面，支持 X86、龙芯、飞腾、鲲鹏等多种 CPU 体系结构。请在安装前确认目标服务器满足上述兼容性要求。

### 2.2 前置依赖与资源规划
KFS 组件包含图形化安装程序（Linux/Windows）、服务中心（manager）、管控平台（console）、比对服务（compare）及同步程序（replicator）。请确保安装用户拥有足够的磁盘空间用于解压安装包及存放日志文件。

### 2.3 网络与端口预检清单
网络连通性是同步链路稳定的基础。请确保以下端口在防火墙中已开放：
- <strong>11000/11001</strong>：RMI/JMX 通信端口
- <strong>3112</strong>：KUFL 端口
- <strong>8089</strong>：管控平台默认端口
- <strong>8090</strong>：服务中心默认端口
- <strong>8091</strong>：比对服务默认端口

⚠️ <strong>注意</strong>：8088 并非官方默认端口。

## 3. 安装部署

### 3.1 图形化安装程序执行步骤
1. 将安装包上传至安装用户 `$HOME` 目录。
2. 解压安装包。
3. 在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
4. 执行 `fspm validate`（整行不带参数）校验配置文件。
5. 执行 `fspm install` 进行安装。

<strong>预期结果</strong>：安装目录 `/opt/kfs/install` 下生成完整的组件目录结构。

### 3.2 核心组件安装验证
安装完成后，需将 `license.dat` 复制到 `install-directory` 目录下。

<strong>验证方法</strong>：
执行 `replicator start` 启动同步服务。随后使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。
<strong>预期结果</strong>：服务状态应显示 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `failure_record_file.log`。

### 3.3 静默安装模式（可选）
若需进行批量部署，可使用静默安装模式。请根据实际环境调整响应文件中的安装路径及端口配置。

<strong>预期结果</strong>：安装过程无交互界面，日志记录于指定目录。

## 4. 配置步骤

### 4.1 关键配置文件与参数解析
KFS 的配置主要写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 更新 profile-script。

<strong>版本适配性</strong>：以下配置适用于 KFS 主流版本，具体端口以实际部署文档为准。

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

<strong>预期结果</strong>：配置文件语法校验通过，无报错信息。

### 4.2 HA 高可用集群配置详解
HA 部署需配置 `config.properties`，该文件仅位于 HA 包 `conf` 目录下，包含四个关键键：`dataPath`、`groupId`、`nodeId`、`nodeLists`。

<strong>版本适配性</strong>：HA 配置需严格遵循节点格式 `IP:PORT::PRIORITY`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键点</strong>：
- `nodeId` 中的端口若为虚拟节点（仅参与仲裁，不承载同步），应写为 `-1`（形如 `DB_HOST:-1::0`）。
- <strong>HA 至少 2 台机器加 1 个可 ping 通的虚拟节点</strong>。
- `repl_ha_local_cluster_server_lists` 放目标集群成员，`repl_ha_master_cluster_server_lists` 放源集群成员，两者不得混列。
- 未达到半数节点在线时 HA 不会选主。

<strong>验证方法</strong>：
启动服务后，检查 `state: ONLINE` 并观察 `appliedLastSeqno` 是否增长。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

<strong>示例配置</strong>：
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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：仅同步 `flysync.*` 模式下的对象。

## 5. 验证测试

### 5.1 服务进程与端口连通性检查
使用 `netstat` 或 `ss` 命令检查端口监听状态。

<strong>验证方法</strong>：
执行 `netstat -tlnp | grep -E '11000|3112|8089|8090|8091'`。
<strong>预期结果</strong>：应看到对应端口处于 `LISTEN` 状态。

### 5.2 HA 集群状态验证
检查 HA 集群节点状态及优先级生效情况。

<strong>验证方法</strong>：
执行 `fsrepctl services`。
<strong>预期结果</strong>：主节点状态为 `ONLINE`，备节点状态为 `ONLINE` 或 `STANDBY`，且 `appliedLatency` 保持在较低水平。

### 5.3 基础同步链路连通性测试
配置源端与目标端连接信息，启动同步任务。

<strong>验证方法</strong>：
观察 `replicator-user.log` 中的同步进度日志。
<strong>预期结果</strong>：日志中应出现 `appliedLastSeqno` 持续增长，且无 `ERROR` 级别日志。

## 6. 常见问题

### Q：端口冲突与服务无法启动
<strong>A</strong>：检查防火墙是否放行了 11000、3112、8089、8090、8091 端口。若使用自定义端口，请确保 `flysync.ini` 与 `config.properties` 中的端口配置一致，并重启服务。

### Q：HA 节点无法加入集群
<strong>A</strong>：检查 `nodeId` 格式是否正确（`IP:PORT::PRIORITY`）。确保 `nodeLists` 中列出了同一集群的全部节点，且成员集合完全一致。若未达到半数节点在线，HA 不会选主，请检查其他节点状态。

### Q：图形化安装界面乱码或无响应
<strong>A</strong>：确认操作系统已安装中文字体包。若为远程安装，请确保 X11 转发配置正确，或改用静默安装模式。

### Q：同步状态显示 ERROR
<strong>A</strong>：检查 `failure_record_file.log` 和 `fsrepsvc.log`。常见原因包括源端日志解析失败、目标端连接超时或权限不足。

### Q：如何确认同步是否成功？
<strong>A</strong>：使用 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务就绪。随后检查 `appliedLastSeqno` 是否增长，并比对源端与目标端的数据量。

## 7. 最佳实践

### 7.1 生产环境安装规范
<strong>💡 建议</strong>：在生产环境中，建议使用静默安装模式进行批量部署，并通过脚本自动化校验 `flysync.ini` 配置，减少人为错误。

### 7.2 HA 部署架构建议
<strong>💡 建议</strong>：HA 集群中，<strong>优先级数字越大越优先</strong>。建议配置至少 3 个节点（2 台物理机 + 1 台虚拟节点）以确保仲裁能力。虚拟节点端口应设置为 `-1`，仅参与选主，不承载同步流量，从而提升同步性能与稳定性。

<strong>💡 建议</strong>：定期备份 `flysync.ini` 及 `config.properties` 配置文件，以便在故障恢复时快速重建同步环境。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
