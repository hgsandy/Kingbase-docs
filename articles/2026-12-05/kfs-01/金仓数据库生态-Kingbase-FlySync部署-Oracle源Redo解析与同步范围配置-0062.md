# 金仓数据库生态｜Kingbase FlySync部署：Oracle源Redo解析与同步范围配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）针对 Oracle 源端的部署与配置。通过本文，您将掌握如何配置 KFS 以正确解析 Oracle Redo 日志，以及如何精确控制同步的数据范围（表级过滤）。本文适用于 Oracle 11g/12c/19c 版本，兼容 RAC、DataGuard、Active DataGuard 等主流架构。

## 环境准备与前置检查

在开始部署前，必须确认源端 Oracle 数据库满足 KFS 的同步要求。KFS 企业版全面支持 Oracle 10g/11g/12c/19c 版本，并原生支持 RAC、DataGuard、Active DataGuard 等复杂架构。

### 系统依赖与网络检查

确保部署服务器已安装 Java 运行环境，并配置好 Oracle Instant Client 或完整的 Oracle 客户端库，以便 KFS 能够连接源数据库。网络策略方面，需开放 KFS 管控端口、RMI 端口（默认 11000）和 KUFL 端口（默认 3112）。

⚠️ <strong>警告</strong>：严禁将 HA 部署示例中的端口 `8081` 误认为是 KFS 的默认端口。根据配置规范，`8081` 仅为示例值，实际部署中管控平台默认端口通常为 8089，服务中心为 8090，比对服务为 8091。请务必根据实际组件确认默认端口，避免端口冲突。

### Oracle 侧准备

确保 Oracle 归档日志（Archive Log）处于开启状态。KFS 通过解析 Redo 日志实现同步，因此归档日志的保留策略必须满足 KFS 的解析需求。若归档日志被过早清理，将导致同步中断。

<strong>预期结果</strong>：网络连通性测试通过，Oracle 归档日志正常生成。

## 安装部署基础步骤

KFS 的安装采用标准命令行形态，整个过程需严格遵循以下步骤，以确保服务进程正常启动。

### 步骤 1：解压与初始化

将 KFS 安装包解压至目标目录。在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，需包含安装路径、RMI 端口、HA 集群模式等关键信息。

```ini
# flysync.ini 示例片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 其他 HA 配置...
```

<strong>预期结果</strong>：配置文件写入成功，无语法错误。

### 步骤 2：校验与安装

执行 `fspm validate` 命令校验配置文件。该命令不带参数，仅校验 `flysync.ini` 的完整性。校验通过后，执行 `fspm install` 进行安装。

⚠️ <strong>警告</strong>：`fspm validate` 仅校验配置文件，不要传入安装包路径或目录参数，否则可能导致校验失败。

<strong>预期结果</strong>：控制台输出校验通过信息，无报错。

### 步骤 3：启动服务

复制 `license.dat` 到安装目录下的 `license` 文件夹。执行 `replicator start` 启动同步服务。

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态显示为 `state: ONLINE`。

## 配置步骤：Redo 解析与同步范围

Oracle 源端的配置核心在于确认解析模式为 Redo，并精确控制同步范围。

### 4.1 配置 Oracle 源端连接

在 `flysync.ini` 的源端服务段（如 `[mysql_master]` 或对应 Oracle 源端配置段）中，指定 Oracle 的连接信息。

```ini
[oracle_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
enable-heterogeneous-master=true
```

<strong>关键参数</strong>：确认 `datasource-type` 设置为 `oracle`。在 Oracle 与 KingbaseES 组合的部署场景中，源端 Oracle 必须采用 <strong>Redo 日志解析方式</strong>，这是 KFS 实现低开销、实时同步的关键机制。

### 4.2 配置同步范围过滤（核心）

为避免全量同步所有表导致网络带宽耗尽或目标库压力过大，建议显式配置同步范围。通过参数 `property=replicator.filter.replicate.do` 可精确指定同步的表对象。

```ini
# 在源端配置段中添加
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：KFS 仅解析并同步 `flysync` 库下所有表的 DML 操作。

<strong>验证方法</strong>：在 Oracle 源端执行 DML 操作，检查 KFS 日志中是否有对应的 Redo 解析记录，并观察目标端数据库数据是否实时更新。

### 4.3 HA 集群节点配置

若部署 HA 集群，需在 `flysync.ini` 和 `config.properties` 中配置节点信息。节点配置格式为 `IP:PORT::PRIORITY`。

```ini
# flysync.ini 中的 HA 配置
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```

<strong>注意</strong>：端口号需使用官方默认值或实际规划值，严禁直接使用示例中的 `8081` 作为默认配置。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点，未达半数节点在线不切换。

## 常见问题 (FAQ)

### Q：KFS 对 Oracle 版本的兼容性范围是多少？是否支持 RAC 环境？
A：KFS 企业版支持 Oracle 10g/11g/12c/19c 版本，并原生支持 RAC、DataGuard、Active DataGuard 等复杂架构。

### Q：在配置 Oracle 源端时，必须选择哪种解析方式？
A：必须选择 <strong>Redo 日志解析方式</strong>。这是 KFS 针对 Oracle 源端的标准低开销同步模式。

### Q：如何配置 KFS 仅同步特定的表，而不是同步 Oracle 中的所有表？
A：修改同步任务配置，设置参数 `property=replicator.filter.replicate.do`。例如设置为 `flysync.*` 可同步该库下所有表的 DML。若不配置，默认同步所有表。

### Q：KFS 服务启动后，主要监听哪些端口？默认值是多少？
A：主要监听 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）。注意：HA 节点配置示例中的 8081 仅为格式示例，非组件默认端口，需查阅具体组件的默认端口（如管控平台通常为 8089/8090 等）。

### Q：配置完同步范围后，如何验证 Redo 解析是否正常工作？
A：在 Oracle 源端执行 DML 操作，检查 KFS 服务端日志中是否有对应的 Redo 解析记录，并观察目标端数据库数据是否实时更新。

## 最佳实践

💡 <strong>建议</strong>：生产环境务必配置 `replicator.filter.replicate.do`，避免全表同步。这不仅有助于优化网络带宽使用，还能显著降低目标数据库的压力。同时，定期清理 Oracle 归档日志，确保 KFS 可读取到最新日志，避免因日志缺失导致同步中断。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
