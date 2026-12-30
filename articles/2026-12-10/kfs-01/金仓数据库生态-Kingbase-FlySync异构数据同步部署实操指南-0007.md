# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

本文旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，完成KFS在异构环境下的安装、配置及验证。KFS是一款面向异构数据平台的实时增量同步工具，支持多种操作系统、CPU架构及数据源，具备HA高可用部署能力。通过本指南，您可以快速搭建同步链路，实现同城/异地灾备、数据平滑迁移及数据集中共享等场景。

## 1. 操作目标

本指南的操作目标是完成KFS核心组件的安装与基础配置，建立源端与目标端之间的实时同步链路。适用环境包括Linux主流发行版（如CentOS、Redhat、Ubuntu等）及国产操作系统（如麒麟、统信UOS等），硬件架构涵盖X86_64、ARM（鲲鹏/飞腾）、MIPS（龙芯）及SW64（申威）。

<strong>关键信息</strong>：KFS作为数据同步工具，与KingbaseES数据库是不同产品，禁止混淆。KFS不承载业务数据存储与查询，仅负责数据流转。

## 2. 环境准备

### 2.1 系统与硬件要求

KFS支持广泛的操作系统和CPU架构，确保在异构环境中灵活部署。

<strong>支持的操作系统</strong>：
- 国产系统：中标麒麟、银河麒麟、Kylin（4.0/6.0）、iSoft Server OS、UOS（22/BCLinux 21.10）、凝思、湖南麒麟、麒麟V10/V11等。
- 国际系统：CentOS (6.X/7.X/8.X)、Redhat (6.X/7.X/9.X)、AIX (7.X)等。

<strong>支持的CPU架构</strong>：
- X86_64、飞腾 (Phytium-FT1500A)、龙芯 (Loongson-3B3000/3B4000/3B5000)、鲲鹏 (鲲鹏 920)、申威等。

### 2.2 前置检查清单

在开始安装前，请确保满足以下条件：
1. <strong>网络连通性</strong>：源端与目标端之间、KFS各节点之间网络互通。
2. <strong>端口开放</strong>：确保防火墙或安全组开放必要端口。
   - RMI/JMX端口：11000/11001
   - KUFL端口：3112
   - 管控平台端口：8089
   - 服务中心端口：8090
   - 比对服务端口：8091
3. <strong>磁盘空间</strong>：预留足够空间存放日志文件（`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`）及同步数据。
4. <strong>用户权限</strong>：建议使用非root用户安装，并赋予执行权限。

## 3. 安装部署

### 3.1 解压与权限设置

1. 将KFS安装包上传至目标服务器。
2. 解压安装包，进入解压后的目录。
3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

<strong>预期结果</strong>：目录结构完整，配置文件存在。

### 3.2 启动核心组件

KFS包含图形化安装程序、服务中心（manager）、管控平台（console）、比对服务（compare）及同步程序（replicator）。

1. 执行校验命令，检查配置文件合法性：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：无报错输出，提示校验通过。

2. 执行安装命令：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装完成，生成安装目录及配置文件。

3. 复制 `license.dat` 到安装目录。

4. 启动同步程序：
   ```bash
   replicator start
   ```

## 4. 配置步骤

### 4.1 HA高可用配置

KFS支持HA高可用部署，通过 `config.properties` 配置集群节点信息。

1. 编辑HA包conf目录下的 `config.properties`，仅包含以下四个键：
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```
   <strong>注意</strong>：
   - `nodeId` 格式为 `IP:PORT::PRIORITY`，端口示例为8081。
   - `nodeLists` 列出集群全部节点，成员集合必须一致。
   - HA至少2台机器加1个可ping通的虚拟节点，虚拟节点端口写-1（如 `DB_HOST:-1::0`），只参与仲裁。

2. 编辑 `flysync.ini`，配置HA相关键：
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
   <strong>关键信息</strong>：目标端local列表放目标集群成员，master列表放源集群成员，两者不得混列。

### 4.2 异构同步参数配置

配置 `flysync.ini` 中的源端和目标端信息，支持异构同步。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。

## 5. 验证测试

### 5.1 服务状态检查

1. 检查服务状态：
   ```bash
   fsrepctl services
   ```
   或
   ```bash
   fsrepctl -service <服务名> status
   ```
   <strong>预期结果</strong>：看到 `state: ONLINE`。不得使用 `running/active/UP` 等非标准状态描述。

2. 等待服务上线：
   ```bash
   fsrepctl wait -state ONLINE -limit <秒>
   ```

### 5.2 同步链路验证

1. 检查同步状态：
   - 观察 `appliedLastSeqno` 是否增长。
   - 观察 `appliedLatency` 是否保持在合理范围。

2. 验证端到端事务完整性：
   - 在源端插入测试数据。
   - 在目标端查询数据是否一致。

<strong>关键信息</strong>：同步状态只用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 验证。

## 6. 常见问题

### Q：KFS支持哪些具体的操作系统和CPU架构？
A：KFS支持中标麒麟、银河麒麟、CentOS、Redhat、UOS、AIX等多种操作系统，以及X86_64、飞腾、龙芯、鲲鹏、申威等多种CPU架构。

### Q：如何配置KFS的HA高可用模式？
A：在 `config.properties` 中配置 `nodeId`、`nodeLists` 和 `groupId`，在 `flysync.ini` 中配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。HA至少2台机器加1个虚拟节点，虚拟节点端口写-1。

### Q：异构同步时如何避免MySQL解析乱码？
A：在 `flysync.ini` 的源端配置段中设置 `enable-heterogeneous-master=true`。

### Q：KFS的核心组件有哪些，各自作用是什么？
A：包含图形化安装程序、服务中心（manager）、管控平台（console）、比对服务（compare）及同步程序（replicator）。

### Q：如何验证KFS同步链路是否正常？
A：执行 `fsrepctl services` 查看 `state: ONLINE`，并检查 `appliedLastSeqno` 是否增长及 `appliedLatency` 是否正常。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，务必确保HA集群节点数量满足半数以上在线，否则不会发生主备切换。同时，定期检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`，及时发现并处理同步异常。

💡 <strong>建议</strong>：配置同步范围时，使用 `property=replicator.filter.replicate.do` 精确指定需要同步的表或库，避免全表同步带来的性能压力。

💡 <strong>建议</strong>：在进行异构同步时，特别是从MySQL到KingbaseES，务必启用 `enable-heterogeneous-master=true` 以优化字符集处理，避免乱码问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
