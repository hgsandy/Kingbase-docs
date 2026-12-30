# 金仓数据库生态｜Kingbase FlySync升级与部署：从解压到启动校验

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的部署与升级需严格遵循<strong>版本一致性原则</strong>。在异构数据同步场景中，Replicator组件的版本必须与源端KFS版本保持一致，以避免兼容性问题。本文基于[Kingbase FlySync同步软件部署规范](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，指导运维工程师完成从解压、依赖配置、HA参数设置到启动校验的全流程操作。

<strong>核心操作目标</strong>是确保KFS Replicator组件正确安装、HA集群参数生效，并通过链路校验确认同步服务处于`state: ONLINE`状态。在生产环境进行版本更新时，建议参考官方备份与替换逻辑，并在操作前完成完整的环境备份。

## 1. 操作目标与环境准备

### 1.1 操作目标

本次操作旨在指导[KFS Replicator组件](https://www.kingbase.com.cn/product/details_552_584.html)的安装、HA配置及启动校验。通过标准化的部署步骤，确保同步链路就绪，能够稳定支持异构数据源的实时同步需求。<strong>版本一致性是部署成功的前提</strong>，任何版本错配都可能导致同步链路无法建立或数据解析错误。

### 1.2 环境要求与前置检查

在进行部署或升级前，必须确认以下环境要素：

*   <strong>适用版本</strong>：当前环境基于Kingbase FlySync同步软件部署规范。若涉及升级，需确认目标版本与当前版本的兼容性，具体兼容性建议向厂商确认。
*   <strong>版本一致性检查</strong>：确认Replicator版本与源端KFS版本一致。证据明确指出，解压KFS replicator压缩文件时，建议用C4版本，且版本必须与源端KFS一致。
*   <strong>依赖项准备</strong>：
    *   <strong>JDBC驱动</strong>：准备目标数据库的JDBC驱动包，例如`kingbase8-8.6.0.jar`。
    *   <strong>License文件</strong>：准备有效的`license.dat`文件，用于激活KFS服务。
    *   <strong>配置文件</strong>：准备`flysync.ini`配置文件，其中包含HA集群的关键参数。

## 2. 安装部署步骤

### 2.1 解压与基础部署

首先执行解压操作，生成KFS的基础目录结构。

```bash
# 假设安装包名为 flysync-replicator.tar.gz
tar -zxvf flysync-replicator.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：在`/opt/kfs/`目录下生成`flysync-replicator`目录，包含必要的二进制文件和配置模板。

### 2.2 依赖配置与License上传

KFS运行依赖特定的JDBC驱动和License文件。

1.  <strong>拷贝JDBC驱动</strong>：将目标数据库的JDBC驱动包拷贝至`flysync-replicator/lib`目录。
    ```bash
    cp kingbase8-8.6.0.jar /opt/kfs/flysync-replicator/lib/
    ```
2.  <strong>上传License</strong>：将`license.dat`文件放置在KFS安装目录下或配置指定的License路径。

<strong>验证方法</strong>：检查`lib`目录下是否存在对应的JDBC jar包，并确认`license.dat`文件可读。

## 3. HA配置与参数更新

在高可用（HA）场景下，KFS通过配置集群参数实现故障转移。HA部署需修改`flysync.ini`中的关键参数。

### 3.1 HA关键参数配置

在`flysync.ini`中，需配置`repl_ha_cluster_mode`、`nodeId`、`nodeLists`等参数。

⚠️ <strong>警告</strong>：HA配置错误可能导致脑裂或服务不可用。请仔细核对节点ID，确保`nodeId`与`nodeLists`中的成员集合完全一致，且源端与目标端的集群列表不得混列。

以下是一个典型的HA配置示例（基于Kingbase FlySync HA部署手册）：

```ini
[defaults]
# 启用HA集群模式
repl_ha_cluster_mode=true
# 目标端集群ID
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群节点列表 (格式: IP:Port::Weight)
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
# 当前节点ID
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群ID
repl_ha_master_cluster_group_id=kfsha_source
# 源端集群节点列表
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 其他同步参数...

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
# 其他同步参数...
```

### 3.2 配置生效与更新

修改`flysync.ini`后，配置不会立即生效，必须执行更新命令。

```bash
# 进入KFS安装目录
cd /opt/kfs/install

# 执行更新命令，使新配置生效
./fspm update
```

<strong>预期结果</strong>：配置服务读取最新参数，日志中无报错信息。

## 4. 启动校验与链路验证

部署完成后，需启动服务并验证同步链路的稳定性与数据一致性。

### 4.1 服务启动与状态检查

启动KFS同步服务，并检查其状态。

```bash
# 启动服务
./fspm start

# 检查服务状态
./fsrepctl services
```

<strong>验证方法</strong>：执行`fsrepctl services`后，应看到输出中包含`state: ONLINE`。若显示`OFFLINE`或`ERROR`，需检查日志文件（如`fsrepsvc.log`）排查原因。

### 4.2 数据校验与修复任务创建

为确保数据同步质量，部署完成后应创建校验和修复任务。通过KFSMC（Kingbase FlySync Management Console）管理控制台进行操作。

1.  <strong>创建校验任务</strong>：支持详细校验、毫秒值校验等模式，用于比对源端与目标端的数据差异。
2.  <strong>创建数据修复任务</strong>：支持自动修复阈值、特定表修复等策略，用于自动处理校验发现的差异。

<strong>验证方法</strong>：观察校验任务执行结果，确认无数据差异或修复成功。若发现大量差异，需检查同步链路配置或网络连通性。

## 5. 常见问题 (FAQ)

### Q：KFS部署时，Replicator版本与源端不一致会导致什么后果？

A：可能导致同步链路无法建立或数据解析错误。必须遵循版本一致性原则，建议Replicator使用C4版本且与源端KFS版本严格一致。

### Q：配置HA参数后，为什么服务没有立即生效？

A：HA参数修改后，必须执行`./fspm update`命令来更新配置并使其生效，否则服务可能仍使用旧配置运行。

### Q：如何确认KFS同步服务已经成功启动？

A：启动服务后，通过检查服务状态命令，确认返回的`state`字段显示为`online`。

### Q：部署完成后，如何验证数据同步的准确性？

A：通过KFSMC管理控制台创建校验任务，支持详细校验和毫秒值校验，并配置数据修复任务以自动处理阈值内的差异。

### Q：JDBC驱动应该放置在哪里才能被KFS识别？

A：需要将JDBC驱动（例如`kingbase8-8.6.0.jar`）拷贝到`flysync-replicator/lib`目录下。

## 6. 最佳实践与注意事项

*   <strong>版本一致性</strong>：在升级或部署时，<strong>版本一致性是核心</strong>。务必确认Replicator版本与源端KFS版本一致，避免因版本错配导致的同步失败。
*   <strong>备份优先</strong>：在生产环境进行任何配置更改或版本更新前，建议进行完整的环境备份，包括配置文件、License文件和同步数据。
*   <strong>定期校验</strong>：建议定期执行数据校验任务，以保障数据一致性。通过KFSMC创建校验任务，监控同步链路的稳定性。
*   <strong>HA节点监控</strong>：HA集群至少需要2台机器加1个虚拟节点。未达半数节点在线时，HA不会选主。请定期检查节点在线状态，确保集群高可用性。

通过遵循上述步骤，您可以顺利完成KFS的部署与初始化校验，确保异构数据同步链路的稳定运行。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
