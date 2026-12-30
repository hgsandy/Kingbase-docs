# 金仓数据库生态｜Kingbase FlySync异构数据源实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0e78f9f2-f93b-4e9a-901d-93132f631660.webp)

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份“跟着做就能跑通”的实操指南。KFS是一款基于物理日志解析技术的异构数据实时同步软件，<strong>独立于数据库运行、不承载业务数据存储与查询</strong>，专为异地容灾、数据集中共享场景设计。通过本文，您将掌握KFS在Linux环境下的标准安装链路、异构源端（如MySQL、Oracle）的关键配置参数，以及服务启动验证方法，确保数据流转状态可监控、流转数据量可统计。

适用环境：中标麒麟、银河麒麟、其他主流Linux操作系统；X86、龙芯、飞腾、鲲鹏等CPU架构。

## 1. 操作目标与适用环境

### 1.1 本文目标
本指南的目标是完成KFS核心组件（服务中心、管控平台、同步程序）的安装与基础配置，建立从异构源库（如MySQL/Oracle）到目标库（如KingbaseES/国产数据库）的实时同步链路。操作完成后，您应能确认服务组件正常运行，并具备排查基础端口冲突及异构配置问题的能力。

### 1.2 适用环境说明
KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。
*   <strong>源端支持</strong>：Oracle (10g-19c)、MySQL (5.5-8.0)、SQL Server、KingbaseES (V7-V9) 等。
*   <strong>目标端支持</strong>：Oracle、MySQL、KingbaseES、国产数据库、PostgreSQL、KADB 等。
*   <strong>操作系统</strong>：中标麒麟、银河麒麟及其他Linux发行版。

## 2. 环境准备与前置检查

### 2.1 系统要求
确保目标服务器操作系统为中标麒麟、银河麒麟或主流Linux版本。CPU架构需兼容X86、龙芯、飞腾或鲲鹏体系。请确认服务器具备足够的磁盘空间用于安装目录及日志写入。

### 2.2 数据库前置条件
*   <strong>源端</strong>：需开启数据库的物理日志解析能力（如MySQL的Binlog、Oracle的Archive Log）。
*   <strong>权限</strong>：同步账号需具备读取源库日志及目标库写入的权限。
*   <strong>网络</strong>：确保源库IP、目标库IP与KFS服务器之间的网络连通性，特别是同步通信端口（默认KUFL 3112）及数据库业务端口。

### 2.3 端口与依赖检查清单
在安装前，请检查以下默认端口是否被占用，避免启动失败：
*   <strong>RMI端口</strong>：默认 <strong>11000</strong>（用于组件间通信）。
*   <strong>KUFL端口</strong>：默认 <strong>3112</strong>（用于日志捕获与传输）。
*   <strong>管控平台</strong>：默认 <strong>8089</strong>（Web管理界面）。
*   <strong>服务中心</strong>：默认 <strong>8090</strong>（管理服务）。
*   <strong>比对服务</strong>：默认 <strong>8091</strong>（数据一致性校验）。

⚠️ <strong>警告</strong>：若上述端口被占用，请勿直接修改为其他常用端口（如8080/8088），以免与系统服务冲突。建议在配置文件中调整，或联系系统管理员释放端口。

## 3. KFS 安装部署实操

### 3.1 组件说明与安装包获取
KFS安装包包含图形化安装程序及核心组件：服务中心（manager）、管控平台（console）、比对服务（compare）和同步程序（replicator）。请从官方渠道获取对应版本的安装包。

### 3.2 安装服务中心 (Manager)
1.  解压安装包至目标目录。
2.  在安装用户（如 `kfs`）的 `$HOME` 目录下创建配置文件 `flysync.ini`。
3.  执行校验命令：
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无报错输出，提示配置文件语法正确。

4.  执行安装命令：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：安装程序自动更新 `~/.bash_profile` 环境变量，并生成安装目录结构。

### 3.3 安装管控平台 (Console)
管控平台通常随安装包一同部署。安装完成后，需将 `license.dat` 文件复制到安装目录下的 `conf` 或指定目录中。
*   启动管控平台服务。
*   访问 `http://<IP>:8089` 确认页面可加载。

### 3.4 验证组件启动状态
使用 `fsrepctl` 工具检查各服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：关键服务（如 `replicator`、`manager`）的 `state` 应显示为 <strong>ONLINE</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `failure_record_file.log` 排查原因。

## 4. 关键配置步骤

### 4.1 基础网络与端口配置
在 `flysync.ini` 的 `[defaults]` 段中，配置RMI端口及HA集群模式（若需高可用）：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA集群节点列表示例，需根据实际拓扑修改
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```
<strong>注意</strong>：`repl_ha_local_cluster_server_lists` 中的端口示例为8081，此为HA管理端口示例，非管控平台默认端口。

### 4.2 异构源端特殊参数配置
针对MySQL等异构源端，需特别注意乱码处理及ID唯一性。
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
# 关键配置：避免MySQL解析字符串乱码
enable-heterogeneous-master=true
# 关键配置：MySQL serverId必须全局唯一
property=replicator.extractor.dbms.serverId=1001
```
<strong>预期结果</strong>：配置生效后，源端MySQL的Binlog解析不再出现乱码，且同步任务能正常启动。

### 4.3 同步任务与过滤配置
通过 `property` 参数控制同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围必须由 `replicator.filter.replicate.do` 控制，否则可能导致全库同步或同步失败。

## 5. 验证测试与链路监控

### 5.1 服务健康检查
启动同步服务并检查状态：
```bash
replicator start
fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`。

### 5.2 同步链路连通性验证
在管控平台（Console）界面中，查看同步链路的实时状态。
*   <strong>状态栏</strong>：应显示为“正常”或“Running”。
*   <strong>延迟监控</strong>：观察 `appliedLatency` 指标，实时同步场景下延迟应保持在毫秒级或秒级低位。

### 5.3 数据一致性初步验证
1.  在源端MySQL插入一条测试数据。
2.  在目标端KingbaseES查询对应表。
3.  <strong>预期结果</strong>：目标端能实时看到新增数据，且数据内容无乱码、无丢失。

## 6. 常见问题与解决

### Q: KFS 支持哪些操作系统和 CPU 架构？
A: 支持中标麒麟、银河麒麟及其他主流 Linux 发行版；支持 X86、龙芯、飞腾、鲲鹏等 CPU 架构。

### Q: 安装 KFS 时，默认的 RMI 和 KUFL 端口是多少？如果被占用怎么办？
A: 默认 RMI 端口为 11000，KUFL 端口为 3112。若被占用，需在对应的配置文件（如 `flysync.ini` 或组件属性文件）中修改端口号并重启服务。

### Q: 从 MySQL 同步到 KingbaseES 时，出现字符串乱码或同步失败，如何配置？
A: 在 MySQL 源端同步配置中，必须设置 `enable-heterogeneous-master=true`，并确保 MySQL 的 `serverId` 全局唯一。

### Q: 如何确认 KFS 的管控平台 (Console) 和服务中心 (Manager) 是否启动成功？
A: 检查进程是否存在，并尝试访问默认端口：Console 通常为 8089，Manager 通常为 8090。若页面可访问且无报错，即表示启动成功。

### Q: KFS 是否支持高可用 (HA) 部署？如何配置？
A: 支持。需在配置文件中设置 `repl_ha_cluster_mode = true`，并指定集群节点列表（IP:PORT::PRIORITY）。HA 至少需要 2 台物理机器加 1 个虚拟节点，未达半数节点在线时不会切换主节点。

## 7. 最佳实践建议

### 7.1 高可用 (HA) 配置建议
在生产环境中，建议开启 HA 模式以保障同步服务的连续性。
*   <strong>节点规划</strong>：至少部署 2 台物理服务器作为同步节点，并配置 1 个不参与选主的虚拟节点（端口写为 -1）作为仲裁。
*   <strong>配置一致性</strong>：确保 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 包含完全一致的节点集合。
*   <strong>故障恢复</strong>：KFS 具备自动恢复机制，默认最大重试次数为 30 次，间隔 60 秒，重置间隔 300 秒。可根据网络波动情况调整这些参数，但<strong>不建议</strong>随意修改为极端值，以免掩盖底层网络问题。

### 7.2 性能优化与监控
*   <strong>资源监控</strong>：利用管控平台监控 `appliedLastSeqno` 的增长情况，判断同步是否停滞。
*   <strong>增量同步能力</strong>：在标准 1C2G 环境下，KFS 具备高效的增量同步能力，可处理每日数十 GB 的数据增量。
*   <strong>全量搬迁</strong>：对于初始全量搬迁场景，官方参考性能约为 文档给出的全量搬迁口径。请注意，<strong>此性能指标为参考值，不承诺每个现场均能达到</strong>，实际性能受网络带宽、磁盘 I/O 及源库负载影响。
*   <strong>定期校验</strong>：建议定期开启比对服务，对关键业务表进行数据一致性校验，确保“数据不丢失、状态可监控”。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
