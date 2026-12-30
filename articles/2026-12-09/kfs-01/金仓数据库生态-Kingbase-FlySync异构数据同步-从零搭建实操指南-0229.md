# 金仓数据库生态｜Kingbase FlySync异构数据同步：从零搭建实操指南

本文档旨在指导 DBA 和运维工程师在异构数据库环境中，从零开始完成<strong>[电科金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）</strong>的部署、配置与验证。KFS 是一款基于物理日志解析技术的数据集成平台，支持 Oracle、MySQL、SQL Server 等多种主流关系型数据库及开源数据库之间的实时同步、增量同步及[数据初始搬迁](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)。通过本文，您将掌握如何构建高可用拓扑、配置同步链路，并利用可视化管控平台确保数据一致性。

## 1. 操作目标

### 1.1 适用场景与环境说明
KFS 主要面向同城/异地容灾、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设以及应用上云迁移等场景。其核心优势在于基于数据库物理日志解析，实现任意方向的按需数据流转，保证<strong>数据不丢失、状态可监控、流转数据量可统计、数据一致性可保障</strong>。

### 1.2 本文档预期成果
完成本指南后，您将能够：
1.  在 Linux 环境下完成 KFS 服务端与客户端的基础安装。
2.  配置 `flysync.ini` 以建立源端（如 MySQL/Oracle）到目标端（如 KingbaseES）的同步链路。
3.  通过管控平台验证同步状态，并处理常见的配置错误与同步中断问题。

## 2. 环境准备

### 2.1 系统要求与前置检查清单
KFS 对运行环境的资源占用极少，但需确保基础网络连通性。
- <strong>操作系统</strong>：主流 Linux 发行版（如 CentOS 7+, Ubuntu 18.04+）。
- <strong>前置检查</strong>：确保源端数据库已开启归档模式（Oracle/PostgreSQL系）或 Binlog（MySQL系），这是物理日志解析的前提。

### 2.2 异构数据源兼容性概览
KFS 支持丰富的异构数据源，具体兼容性建议联系厂商确认。
- <strong>源端/目标端支持</strong>：多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>典型支持列表</strong>：包括 Oracle (10g-19c)、MySQL (5.5-8.0)、SQL Server (2008-2022)、KingbaseES (V7-V9R1) 等。
- <strong>注意</strong>：不同版本组合可能存在细微差异，部署前请核对具体版本的兼容性矩阵。

### 2.3 网络与端口规划
KFS 依赖多个内部通信端口，需在防火墙中放行。
- <strong>管控平台</strong>：默认 HTTP 端口 <strong>8089</strong>。
- <strong>服务中心</strong>：默认端口 <strong>8090</strong>。
- <strong>比对服务</strong>：默认端口 <strong>8091</strong>。
- <strong>RMI/JMX</strong>：默认端口 <strong>11000/11001</strong>。
- <strong>KUFL 端口</strong>：默认端口 <strong>3112</strong>（用于日志解析通信）。
- <strong>⚠️ 警告</strong>：请勿将 8088 误写为默认管控端口；若使用自定义端口，需同步修改所有相关配置。

## 3. 安装部署

### 3.1 服务端安装步骤
请在安装用户（如 `kfs`）的 `$HOME` 目录下执行以下操作。

1.  <strong>解压安装包</strong>
    将 KFS 安装包解压至指定目录。
    ```bash
    tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/
    ```

2.  <strong>编写配置文件</strong>
    在安装目录下创建 `flysync.ini`。这是 KFS 的核心配置，需包含 `[defaults]` 及具体的源/目标端配置段。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # HA 相关配置示例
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
    # 同步范围控制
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

3.  <strong>校验配置</strong>
    运行 `fspm validate` 检查配置语法。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无错误输出，提示配置校验通过。

4.  <strong>执行安装</strong>
    ```bash
    fspm install
    ```

5.  <strong>部署 License</strong>
    将 `license.dat` 文件复制到安装目录。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

6.  <strong>启动服务</strong>
    ```bash
    replicator start
    ```

### 3.2 客户端（Agent）部署
客户端部署逻辑与服务端类似，需确保 `flysync.ini` 中的 `replication-host` 指向正确的源端或目标端 IP。

### 3.3 安装后初步验证
<strong>验证方法</strong>：执行以下命令查看服务状态。
```bash
fsrepctl services
# 或针对特定服务
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 核心配置文件解析
`flysync.ini` 分为 `[defaults]` 和具体数据源段。
- <strong>`rmi-port`</strong>：RMI 通信端口，默认 11000。
- <strong>`kufl-port`</strong>：日志解析端口，默认 3112。
- <strong>`replication-*`</strong>：源数据库的连接信息，包括 IP、端口、用户及密码。

### 4.2 同步拓扑与范围配置
- <strong>同步范围</strong>：通过 `property=replicator.filter.replicate.do` 指定同步的库或表。例如 `flysync.*` 表示同步 flysync 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.3 关键参数适配建议
- <strong>HA 配置</strong>：若启用高可用，需配置 `repl_ha_local_cluster_*`（目标端集群）和 `repl_ha_master_cluster_*`（源端集群）。
- <strong>⚠️ 警告</strong>：HA 至少需要 2 台机器加 1 个虚拟节点。虚拟节点的端口应设为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步任务。
- <strong>节点列表一致性</strong>：`repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致，不得混列源端和目标端机器。

## 5. 验证测试

### 5.1 连通性与状态检查
使用 `fsrepctl wait` 命令等待服务上线。
```bash
fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令返回成功，表示服务在 60 秒内达到 ONLINE 状态。

### 5.2 数据同步链路验证
1.  <strong>源端操作</strong>：在源数据库插入测试数据。
    ```sql
    INSERT INTO test_table (id, name) VALUES (1, 'test_sync');
    ```
2.  <strong>目标端检查</strong>：查询目标数据库。
    ```sql
    SELECT * FROM test_table WHERE id = 1;
    ```
<strong>预期结果</strong>：目标端应能立即或亚秒级内查询到该条记录。

### 5.3 数据一致性校验
KFS 提供数据一致性比对和修复功能。
- <strong>监控指标</strong>：在管控平台观察 `appliedLastSeqno` 是否增长，以及 `appliedLatency` 是否在合理范围。
- <strong>状态标识</strong>：同步状态仅使用 `ONLINE`、`OFFLINE`、`ERROR`，请勿使用 `running` 或 `active` 等非标准描述。

## 6. 常见问题

### 6.1 同步中断或延迟高
<strong>Q: 同步中断或延迟高怎么办？</strong>
<strong>A:</strong> 检查 `fsrepsvc.log` 中的错误信息。KFS 支持断点续传和节点故障自动恢复。恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`（手册中的 100/10s/300s 为示例值，需根据实际环境调整）。若网络抖动，服务会自动尝试重连。

### 6.2 异构类型转换错误
<strong>Q: 异构类型转换错误如何解决？</strong>
<strong>A:</strong> 检查 `flysync.ini` 中的 `datasource-type` 配置是否正确。对于 Oracle 到 KingbaseES 等异构场景，确保源端和目标端的字符集兼容，并检查 DDL 同步配置是否包含必要的类型映射规则。

### 6.3 初始搬迁失败排查
<strong>Q: 数据初始搬迁失败或缓慢？</strong>
<strong>A:</strong> 初始搬迁通过 SQL 查询、Java 封装或批量加载（copy/insert）方式执行。请检查源端数据库性能、网络带宽以及目标端的写入能力。全量搬迁性能受硬件环境影响，<strong>文档给出的全量搬迁口径</strong>为典型参考值，非绝对承诺值。

### 6.4 许可证与授权问题
<strong>Q: 启动时报 License 错误？</strong>
<strong>A:</strong> 确保 `license.dat` 文件已正确放置在安装目录下，且文件权限允许当前用户读取。

### 6.5 监控平台无法连接
<strong>Q: 管控平台无法连接？</strong>
<strong>A:</strong> 检查防火墙是否放行 <strong>8089</strong>（管控平台）、<strong>8090</strong>（服务中心）和 <strong>8091</strong>（比对服务）端口。同时确认 `fspm install` 后，`profile-script` 中的环境变量是否已生效。

## 7. 最佳实践

### 7.1 高可用拓扑设计建议
- <strong>节点数量</strong>：HA 集群建议至少 3 个节点（2 个实体节点 + 1 个虚拟仲裁节点），以确保达到半数以上节点在线时能正常选主。
- <strong>拓扑组合</strong>：KFS 支持一对一、一对多、多对一、双向、级联等多种拓扑结构。建议根据业务重要性选择<strong>一对一</strong>或<strong>双向</strong>拓扑，避免过于复杂的级联结构增加运维难度。

### 7.2 性能调优与资源监控
- <strong>资源监控</strong>：利用可视化管控平台实时监控同步速率、进度及资源占用。KFS 设计为资源占用极少，但大流量场景下仍需关注 CPU 和 IO。
- <strong>增量同步</strong>：日常运维以增量同步为主，<strong>增量同步能力在 1C2G 环境下约为 文档给出的吞吐口径/天</strong>，此为增量处理能力参考，非全量搬迁指标。

### 7.3 故障恢复与数据修复策略
- <strong>定期校验</strong>：建议定期执行数据一致性比对，发现不一致数据时，利用 KFS 内置的修复手段进行修复。
- <strong>日志保留</strong>：保留 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，以便在出现 `ERROR` 状态时快速定位问题根源。

💡 <strong>建议</strong>：在生产环境部署前，务必在测试环境中验证 `flysync.ini` 配置及网络连通性，特别是 HA 模式的节点列表一致性，以避免线上切换失败。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
