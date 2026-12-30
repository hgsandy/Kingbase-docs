# 金仓数据库生态｜Kingbase FlySync异构不停机迁移：全量搬迁与实时同步部署实操

本文档旨在指导运维工程师在<strong>生产环境不中断业务</strong>的前提下，利用电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)完成异构数据库的存量数据全量搬迁及增量实时同步。通过“全量搬迁+增量捕获”的双阶段模式，实现源端到目标端的数据平滑迁移。

<strong>核心目标</strong>：在不影响源库业务运行的情况下，将历史数据迁移至目标库，并建立基于CDC（Change Data Capture）的实时同步链路，确保业务切换时数据零丢失。

## 1. 操作目标与环境准备

### 1.1 适用场景与核心能力
本方案适用于数据库平滑升级替换、应用上云迁移、同城/异地容灾等场景。KFS 具备强大的异构兼容能力，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的数据流转。

<strong>关键能力包括</strong>：
- <strong>CDC增量捕获</strong>：基于源库日志解析，实现亚秒级实时数据复制。
- <strong>断点续传</strong>：节点故障重启后，自动从上次提交的事务点恢复同步，保证事务完整性。
- <strong>数据一致性校验</strong>：同步结果自动校验，支持查看差异并提供修复手段。

### 1.2 环境前置检查清单
在开始部署前，请确保满足以下条件：
1.  <strong>网络连通性</strong>：源库、目标库与 KFS 服务端之间网络互通，端口白名单已开放（RMI/JMX: 11000/11001, KUFL: 3112, 管控平台: 8089, 服务中心: 8090, 比对服务: 8091）。
2.  <strong>源库日志配置</strong>：源数据库必须开启归档日志或 Redo 日志，且格式支持异构解析。
3.  <strong>目标库资源</strong>：目标库需具备足够的表空间以容纳全量数据。
4.  <strong>权限准备</strong>：同步用户需具备读取日志、创建表/索引等必要权限。

> 💡 <strong>建议</strong>：在异构环境中，不同数据库的字符集和日期格式可能存在差异，建议在测试环境先行验证 DDL 兼容性。

## 2. 安装部署

### 2.1 部署 KFS 服务端
KFS 服务端负责日志解析、转换和分发。请按以下步骤操作：

1.  <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini`。
3.  <strong>校验配置</strong>：执行校验命令。
    ```bash
    # 执行整行校验，不带额外参数
    fspm validate
    ```
    <strong>预期结果</strong>：校验通过，无报错信息。
4.  <strong>安装服务</strong>：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：服务安装完成，配置文件已写入 profile-script。
5.  <strong>部署 License</strong>：复制 `license.dat` 至安装目录。
6.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```
7.  <strong>验证状态</strong>：
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：看到 `state: ONLINE`，表示服务正常启动。

### 2.2 部署管控平台
KFS 提供统一的可视化管控平台，用于监控拓扑和同步状态。

1.  启动管控平台服务。
2.  通过浏览器访问管控平台地址（默认端口 8089）。
3.  登录并查看“监控看板”。
    <strong>预期结果</strong>：成功加载拓扑视图，显示默认的服务状态。

> ⚠️ <strong>警告</strong>：请勿随意修改默认端口（如 8088 非官方默认端口），以免引发连接冲突。自定义端口需确保防火墙策略同步更新。

## 3. 配置步骤：全量搬迁与增量同步

### 3.1 选择全量搬迁策略
针对存量数据迁移，KFS 支持两种主流方案，请根据实际版本和环境选择：

*   <strong>方案 A：中间库 + Kingbase Flysync Loader</strong>
    *   <strong>适用场景</strong>：数据量极大，希望利用 KFS 原生 Loader 工具进行高效导入。
    *   <strong>操作</strong>：配置 Loader 任务，指定源端导出路径和目标端导入路径，通过中间库中转数据。
*   <strong>方案 B：查询 SCN + KDTS 指定断点</strong>
    *   <strong>适用场景</strong>：需要精确控制迁移起始点，或利用 KDTS 工具链。
    *   <strong>操作</strong>：在源库查询当前 SCN/LSN，在 KDTS 任务中指定该断点开始迁移存量数据。

<strong>关键决策点</strong>：若版本支持且追求标准化异构迁移，推荐使用 <strong>[Kingbase Flysync Loader](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/start_quickly_deploy)</strong>；若需精确断点控制，使用 <strong>KDTS 指定断点</strong> 方式。

### 3.2 配置增量同步链路（CDC）
全量搬迁完成后，需配置增量同步链路以捕获搬迁期间的变更数据。

1.  <strong>配置 `flysync.ini`</strong>：
    在 `[mysql_master]` 和 `[kes_slave]` 等段中，确保包含以下关键参数：
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    repl_ha_cluster_mode=true
    # HA 集群配置示例，需根据实际节点修改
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
    datasource-mysql-conf=/etc/my.cnf
    enable-heterogeneous-master=true
    # 同步范围控制：仅同步 flysync 库下的所有表
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
    property=replicator.extractor.dbms.serverId=1001
    # 断点续传参数（示例值，实际需根据业务容忍度调整）
    repl_auto_recovery_max_attempts=30
    repl_auto_recovery_delay_interval=60s
    repl_auto_recovery_reset_interval=300s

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

2.  <strong>配置 HA 集群（可选但推荐）</strong>：
    在 HA 包的 `conf` 目录下创建 `config.properties`，确保节点列表一致：
    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```
    <strong>注意</strong>：HA 至少需要 2 台机器加 1 个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

### 3.3 配置容错与 DDL 同步
-   <strong>容错处理</strong>：KFS 支持忽略错误继续搬迁。若遇到脏数据，任务不会中断，而是将出错数据单独保存，便于后续二次处理。
-   <strong>DDL 同步</strong>：KFS 支持丰富的 DDL 同步。当源库发生表结构变更（如加列）时，目标库会自动同步结构变更。
    <strong>注意</strong>：异构数据库间 DDL 语法可能存在差异，需提前测试兼容性。

## 4. 验证测试

### 4.1 全量搬迁验证
1.  登录管控平台，查看“搬迁信息统计”。
2.  确认源表数据条目数与目标端一致。
3.  检查异常错误信息列表，确保无未处理的严重错误。

### 4.2 增量同步验证
1.  在源库插入或更新测试数据。
2.  观察目标库是否在 <strong>亚秒级</strong> 内出现相同变更。
3.  在管控平台查看同步速率进度信息及拓扑状态，确认 `state: ONLINE` 且 `appliedLatency` 正常。

### 4.3 一致性比对与修复
1.  使用 KFS 内置的数据一致性比对工具。
2.  查看具体数据差异报告。
3.  如有差异，使用提供的修复手段进行自动或手动修复，保证数据一致性。

> 💡 <strong>建议</strong>：在生产切换前，务必进行全链路压测和一致性比对，确保 RPO（恢复点目标）为 0。

## 5. 常见问题 (FAQ)

### Q：全量搬迁时，如果某条数据格式错误导致任务中断，如何配置才能忽略错误继续？
A：KFS 默认具备强大的容错处理能力。配置中无需额外开启“忽略错误”开关，系统会自动忽略单条错误并继续搬迁，同时将出错数据单独保存。运维人员可在管控平台查看错误记录，进行二次处理。

### Q：存量数据迁移应该选 Loader 还是 KDTS？
A：若使用 KFS 原生 Loader 工具（Kingbase Flysync Loader）配合中间库，适合标准化异构迁移；若需精确控制 SCN 断点或已有 KDTS 生态，可使用 KDTS 指定断点方式。请根据实际版本确认工具支持情况。

### Q：如何只同步特定表，避免同步所有无用表？
A：在 Replicator 配置中使用 `property=replicator.filter.replicate.do` 参数指定表名或模式（如 `schema.table`）。例如 `flysync.*` 表示同步 flysync 库下的所有表。

### Q：异构环境下的 DDL 变更是否自动同步？
A：是的，KFS 支持丰富的 DDL 同步。但需注意异构数据库间的 DDL 语法兼容性，建议在测试环境验证复杂结构变更。

### Q：同步链路中断后，重启服务能自动恢复吗？
A：能。KFS 支持断点续传，节点故障重启后，会自动从上次提交的事务点恢复同步，保证数据一致性。恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。

## 6. 最佳实践

-   <strong>拓扑设计</strong>：对于大规模同步，建议采用“一对多”或“级联”拓扑，分散源库压力。
-   <strong>监控告警</strong>：充分利用可视化管控平台的监控看板，设置同步延迟和速率的告警阈值。
-   <strong>预测试</strong>：在生产迁移前，务必在测试环境验证异构数据类型的转换及 DDL 的兼容性。
-   <strong>资源规划</strong>：由于 KFS 基于日志解析，需确保源库归档日志保留策略满足增量同步的追溯需求，避免日志被清理导致同步中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
