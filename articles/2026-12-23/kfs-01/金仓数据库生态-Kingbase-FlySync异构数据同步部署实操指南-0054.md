# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

本文档面向已采购<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)</strong>的DBA和运维工程师，提供从环境准备、安装部署到链路验证的标准操作流程。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门用于解决[异构数据源](https://www.kingbase.com.cn/product/details_552_584.html)（如Oracle、MySQL、SQL Server等）与目标端（如KingbaseES、国产数据库、PostgreSQL等）之间的实时同步、灾备容灾及数据集中共享需求。

## 1. 操作目标

本指南旨在帮助运维人员快速搭建KFS同步链路，确保数据在异构环境下的<strong>事务级一致性</strong>与<strong>低延迟传输</strong>。

*   <strong>适用场景</strong>：异构数据迁移、实时增量同步、同城/异地灾备。
*   <strong>预期成果</strong>：完成KFS服务安装，配置源端与目标端连接，实现数据同步链路<strong>状态为ONLINE</strong>，并具备断点续传与自动校验能力。

## 2. 环境准备

在部署前，需确认源端与目标端的兼容性，并检查网络与系统资源。

### 2.1 系统与环境要求

*   <strong>操作系统</strong>：支持主流Linux发行版（如CentOS、RedHat、Ubuntu等）。
*   <strong>资源预留</strong>：
    *   CPU：同步进程对源系统CPU占用率应控制在<strong>5%以内</strong>（基于多线程并行解析与资源配额管理）。
    *   内存：建议至少分配1C2G以上资源以保障基础同步能力，具体需根据数据量评估。
    *   磁盘IO：需保证足够的IOPS以支撑增量日志（KUFL）的高效读写。

### 2.2 数据库前置检查清单

<strong>⚠️ 警告</strong>：若源端数据库未开启归档或增量日志，KFS将无法解析变更数据，导致同步启动失败。

1.  <strong>源端配置</strong>：
    *   <strong>Oracle</strong>：开启归档模式（ArchiveLog），确保补充日志（Supplemental Logging）已启用。
    *   <strong>MySQL</strong>：开启Binlog，格式需为ROW，并配置`server-id`。
    *   <strong>KingbaseES/PostgreSQL</strong>：开启WAL日志，确保`wal_level`为`replica`或`logical`。
2.  <strong>目标端配置</strong>：
    *   创建专用同步用户（如`sync_user`），授予目标库表的INSERT/UPDATE/DELETE权限。
    *   确保目标库字符集与源端兼容，避免数据转换异常。
3.  <strong>网络连通性</strong>：
    *   确认源端与KFS服务器、KFS服务器与目标端之间的网络互通。
    *   放行以下关键端口（默认值）：
        *   RMI端口：<strong>11000</strong>（用于服务间通信）
        *   KUFL端口：<strong>3112</strong>（用于增量日志传输）
        *   管控平台端口：<strong>8089</strong>
        *   服务中心端口：<strong>8090</strong>
        *   比对服务端口：<strong>8091</strong>

## 3. 安装部署

KFS采用命令行方式部署，流程标准化，需严格遵循解压、配置、校验、启动的步骤。

### 3.1 解压与初始化

1.  将KFS安装包上传至服务器指定目录。
2.  解压安装包：
    ```bash
    tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
    ```
3.  <strong>验证</strong>：检查解压后的目录结构，确保包含`bin`、`conf`、`lib`等核心目录。

### 3.2 配置文件编写

在安装用户（如`kfs`）的 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置，需定义源端、目标端及HA集群信息。

<strong>示例配置片段</strong>：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群配置示例
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 过滤规则示例：仅同步flysync库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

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

<strong>注意</strong>：
*   `repl_ha_local_cluster_*` 配置目标端集群成员。
*   `repl_ha_master_cluster_*` 配置源端集群成员。
*   若启用HA，需确保集群节点数满足半数以上在线才能选主。

### 3.3 服务启动与组件加载

1.  <strong>校验配置</strong>：
    执行以下命令检查 `flysync.ini` 语法及连通性：
    ```bash
    fspm validate
    ```
    *预期结果*：无报错信息，提示校验通过。

2.  <strong>安装服务</strong>：
    ```bash
    fspm install
    ```
    *预期结果*：服务脚本生成并注册到系统。

3.  <strong>启动服务</strong>：
    复制 `license.dat` 到安装目录后，启动Replicator服务：
    ```bash
    replicator start
    ```

4.  <strong>验证状态</strong>：
    使用以下命令检查服务状态：
    ```bash
    fsrepctl services
    ```
    *预期结果*：关键服务（如Extractor、Replicator）的 `state` 显示为 <strong>ONLINE</strong>。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`。

## 4. 配置步骤

### 4.1 关键参数调优

在 `flysync.ini` 的 `[defaults]` 或对应服务段中，可调整以下参数以优化性能：

*   <strong>多线程并行</strong>：开启多线程并行解析与入库，提升吞吐能力。
*   <strong>小事务合并</strong>：启用小事务合并入库机制，减少目标端写入开销。
*   <strong>数据传输压缩</strong>：在带宽受限的网络环境中，开启压缩传输以节省带宽。

<strong>⚠️ 警告</strong>：修改端口或HA配置后，必须重启相关服务才能生效。确保防火墙已放行新端口。

### 4.2 同步对象与过滤

通过 `property` 参数控制同步范围，避免全表同步带来的性能压力。

*   <strong>指定同步库表</strong>：
    ```ini
    property=replicator.filter.replicate.do=flysync.*
    ```
    上述配置表示仅同步 `flysync` 库下的所有对象。

*   <strong>版本适配性</strong>：
    *   针对 <strong>Oracle 19c</strong>：需确保源端已配置逻辑解码或归档日志保留策略。
    *   针对 <strong>MySQL 8.0</strong>：需确认Binlog格式为ROW，且GTID已启用（若使用GTID模式）。

## 5. 验证测试

部署完成后，需通过以下步骤验证同步链路的可用性与性能。

### 5.1 基础连通性验证

1.  登录KFS管控平台（默认端口 <strong>8089</strong>）。
2.  查看“链路状态”或“服务状态”页面。
3.  <strong>验证方法</strong>：确认所有节点状态为 <strong>ONLINE</strong>，且无红色告警。

### 5.2 同步功能验证

1.  <strong>全量搬迁测试</strong>：
    *   在源端插入测试数据。
    *   观察目标端数据是否同步出现。
    *   检查日志中是否有 `appliedLastSeqno` 增长。

2.  <strong>增量同步与延迟验证</strong>：
    *   在源端执行UPDATE/DELETE操作。
    *   <strong>验证方法</strong>：检查目标端数据是否实时变更。
    *   <strong>性能指标</strong>：企业版环境下，最小数据同步延迟应接近 <strong>50ms</strong>（具体延迟受网络与数据量影响）。
    *   <strong>CPU占用</strong>：监控源端CPU，同步进程占用率应保持在 <strong>5%以内</strong>。

3.  <strong>断点续传验证</strong>：
    *   模拟KFS服务停止或数据库重启。
    *   恢复服务后，检查同步是否从断点继续，而非从头开始。
    *   <strong>验证方法</strong>：比对源端与目标端数据行数及最新时间戳，确保无数据丢失。

## 6. 常见问题

### Q: 源端日志未开启导致同步失败，如何排查？
A: 检查源端数据库的归档模式（ArchiveLog）或Binlog/WAL日志状态。KFS依赖增量日志解析，若日志未开启或格式错误，Extractor进程将无法启动。查看 `fsrepsvc.log` 中的错误码，确认是否提示“Log not enabled”或“Format mismatch”。

### Q: 端口冲突或防火墙拦截导致连接超时怎么办？
A: 确认本地及远程防火墙是否放行 <strong>11000</strong> (RMI)、<strong>3112</strong> (KUFL) 及管控端口 <strong>8089</strong>。若端口冲突，需在 `flysync.ini` 中修改 `rmi-port` 或 `kufl-port`，并重启服务。

### Q: 同步延迟过高，如何优化？
A: 1. 检查网络带宽是否瓶颈；2. 启用多线程并行解析；3. 开启小事务合并入库；4. 检查源端数据库负载，确保同步进程CPU占用不超过 <strong>5%</strong> 的阈值。

### Q: 异构数据类型转换异常（如Oracle CLOB到MySQL Text）？
A: KFS支持主流异构数据源间的类型映射。若遇到转换错误，需在 `flysync.ini` 中配置字段映射规则，或确认目标端字段长度足够。建议先在测试环境验证特定字段的同步效果。

### Q: 进程启动失败，常见原因有哪些？
A: 1. `flysync.ini` 语法错误（使用 `fspm validate` 检查）；2. 依赖的JDBC驱动缺失；3. 安装目录权限不足（确保运行用户有读写权限）；4. 端口被占用。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议启用<strong>资源配额管理</strong>，限制KFS进程对源端数据库资源的占用，避免影响业务性能。

💡 <strong>建议</strong>：对于重要业务数据，建议开启<strong>数据校验</strong>功能。KFS支持自动校验并修复差异，可定期执行全量或增量校验，确保源端与目标端数据<strong>100%一致</strong>。

💡 <strong>建议</strong>：在HA集群部署中，确保至少 <strong>2台机器 + 1个虚拟节点</strong>，且虚拟节点仅参与仲裁。未达半数节点在线时，HA不会选主，需手动干预或等待节点恢复，以避免脑裂或数据不一致。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
