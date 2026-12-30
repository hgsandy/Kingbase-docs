# 金仓数据库生态｜Kingbase FlySync数据分发部署：一对多拓扑搭建实操指南

## 1. 操作目标与环境准备

### 1.1 操作目标
本文档旨在指导运维工程师在已采购的异构数据同步环境中，完成 <strong>金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的“一对多”数据分发拓扑搭建。通过配置，实现单一异构数据源向多个目标端的实时或增量数据同步。操作完成后，应能实现数据的集中共享与分发，确保多端数据的一致性。

### 1.2 适用环境
- <strong>软件版本</strong>：基于 KFS V001R006C003B20220107 版本验证。
- <strong>源端数据库</strong>：支持多种主流关系型及开源数据库，包括 Oracle、MySQL、MariaDB、SQL Server、KingbaseES 等。
- <strong>目标端数据库</strong>：支持多种主流数据库及数据源，包括 KingbaseES、MySQL、SQL Server、MongoDB、StarRocks 等。
- <strong>网络环境</strong>：源端与各目标端之间网络互通，需确保 KFS 组件所需端口（如 RMI 端口 11000、KUFL 端口 3112 等）防火墙策略已放行。

### 1.3 前置检查清单
在开始部署前，请确认以下事项：
1. <strong>操作系统兼容性</strong>：确保服务器操作系统符合 KFS 企业版规格清单要求（通常为 Linux 主流发行版或 Windows Server）。
2. <strong>资源评估</strong>：源端需预留足够的磁盘空间用于存放 Extract 进程生成的 Trail 文件；目标端需确保目标库有足够的存储空间接收数据。
3. <strong>用户权限</strong>：
   - 源端同步用户需具备读取归档日志或 Redo Log 的权限。
   - 目标端同步用户需具备对目标库表结构的 DDL 权限及数据的 DML 权限。
4. <strong>时间同步</strong>：所有节点（源端、目标端、管控平台）需确保系统时间同步，误差建议控制在秒级以内，以避免日志解析错位。

## 2. 安装部署（基础环境）

### 2.1 源端与目标端安装要求
KFS 采用分布式架构，需在源端和目标端分别部署同步组件。
- <strong>源端节点</strong>：需安装 Extract 组件，用于解析源数据库的增量日志。
- <strong>目标端节点</strong>：需安装 Replicat 组件，用于接收并应用数据变更。
- <strong>管控平台</strong>：建议独立部署或部署在源/目标节点上，用于全局监控和管理。

### 2.2 组件部署步骤
1. <strong>解压安装包</strong>：
   将 KFS 安装包上传至服务器指定目录，使用 `tar` 或解压工具解压。
   ```bash
   tar -zxvf Kingbase_FlySync_V001R006C003B20220107.tar.gz -C /opt/kfs/
   ```
2. <strong>初始化配置</strong>：
   进入解压后的安装目录，初始化基础配置文件。
   ```bash
   cd /opt/kfs/install
   ./fspm init
   ```
3. <strong>启动服务</strong>：
   使用 `fspm` 命令启动基础服务，确保管控平台、服务中心等核心进程正常运行。
   ```bash
   ./fspm start
   ```
   <strong>预期结果</strong>：执行后应看到服务启动成功的日志提示，且通过 `fspm status` 查看各组件状态为 `ONLINE`。

## 3. 配置步骤：一对多拓扑搭建

### 3.1 源端配置：定义多目标分发
在源端，我们需要配置 Extract 进程，使其能够捕获源数据库的变更，并将这些变更分发到多个目标端。

1. <strong>创建 Extract 进程</strong>：
   在管控平台或命令行中创建 Extract 进程，指定源数据库连接信息。
   ```bash
   fsrepctl extract create src_extract --source-db-type oracle --source-host DB_HOST --source-port 1521 --source-user sync_user --source-password <password>
   ```
2. <strong>配置分发目标</strong>：
   这是“一对多”配置的核心。在 Extract 进程中，需添加多个输出通道（Trail）或配置多目标路由。
   - <strong>逻辑说明</strong>：KFS 支持将源端的日志流复制并发送给多个不同的目标端。
   - <strong>配置要点</strong>：在管控平台的拓扑设计界面，将 `src_extract` 拖拽连接至多个目标 Replicat 节点；或在配置文件中设置多目标列表。
   - <strong>关键参数</strong>：确保 `enable-heterogeneous-master=true` 以支持异构源端。

3. <strong>启动 Extract 进程</strong>：
   ```bash
   fsrepctl extract start src_extract
   ```
   <strong>预期结果</strong>：进程状态变为 `RUNNING`，并开始读取源端日志。

### 3.2 目标端配置：接收同步数据
在每个目标端节点上，配置对应的 Replicat 进程，指向源端输出的数据流。

1. <strong>创建 Replicat 进程</strong>：
   针对每个目标端，创建一个独立的 Replicat 进程。
   ```bash
   fsrepctl replicat create tgt_replicat_1 --target-db-type kingbase --target-host DB_HOST --target-port 54321 --target-user sync_user --target-password <password>
   ```
   *注意：若有多个目标端，需重复此步骤，为每个目标端创建独立的 Replicat 进程（如 `tgt_replicat_2`, `tgt_replicat_3` 等）。*

2. <strong>配置数据映射</strong>：
   根据源端与目标端的表结构差异，配置数据映射规则。KFS 支持自动映射和手动映射。
   - <strong>自动映射</strong>：适用于表结构一致的场景。
   - <strong>手动映射</strong>：适用于异构数据库间字段类型或名称不一致的场景，需在管控平台中指定源字段与目标字段的对应关系。

3. <strong>启动 Replicat 进程</strong>：
   ```bash
   fsrepctl replicat start tgt_replicat_1
   ```
   <strong>预期结果</strong>：各目标端 Replicat 进程状态均为 `RUNNING`，并开始应用数据。

### 3.3 管控平台链路配置
1. <strong>登录管控平台</strong>：
   通过浏览器访问管控平台地址（默认端口通常为 8089，具体以实际配置为准）。
2. <strong>拓扑可视化配置</strong>：
   - 在拓扑图中，确认源端节点与各目标端节点之间的连线已建立。
   - 检查连线属性，确保“同步类型”设置为“实时同步”或“增量同步”。
   - <strong>验证连通性</strong>：使用管控平台的“测试连接”功能，分别测试源端到各目标端的网络及数据库连通性。

## 4. 验证测试

### 4.1 进程状态验证
配置完成后，需验证所有进程是否正常运行。

1. <strong>检查进程状态</strong>：
   使用 `fsrepctl` 命令检查各进程状态。
   ```bash
   fsrepctl services
   ```
   <strong>预期结果</strong>：
   - 源端 Extract 进程状态显示为 `RUNNING`。
   - 各目标端 Replicat 进程状态显示为 `RUNNING`。
   - 无 `ERROR` 状态进程。

2. <strong>查看同步延迟</strong>：
   在管控平台监控界面，查看各链路的“同步延迟”指标。
   <strong>预期结果</strong>：延迟值应保持在较低水平（如毫秒级或秒级），表明实时同步链路畅通。

### 4.2 数据一致性校验
为确保数据分发正确，需进行数据一致性比对。

1. <strong>执行一致性比对</strong>：
   使用 KFS 提供的数据一致性比对工具，对源端和关键目标端进行抽样或全量比对。
   ```bash
   fsrepctl consistency check --source-db <source_config> --target-db <target_config> --tables <table_list>
   ```
2. <strong>比对结果分析</strong>：
   - <strong>预期结果</strong>：比对报告应显示“一致”或“差异率为 0”。
   - <strong>异常处理</strong>：若发现差异，可使用 KFS 的“数据修复”功能自动修复不一致数据，或手动排查映射配置错误。

## 5. 常见问题

### Q: KFS 一对多数据分发支持哪些版本的源端和目标端组合？
A: 根据部署案例，V001R006C003B20220107 版本支持 Oracle/MySQL/MariaDB/SQL Server/KingbaseES 作为源端，KingbaseES/MySQL/SQL Server/MongoDB/StarRocks 作为目标端。具体兼容性需参考对应版本的技术资料。

### Q: 在一对多拓扑中，如果某个目标端同步延迟高，会影响其他目标端吗？
A: KFS 基于增量日志解析，各目标端通常独立消费源端输出的数据流。理论上一个目标端的延迟不会阻塞其他目标端的同步，但需关注源端磁盘 I/O 和网络带宽是否成为瓶颈。建议监控源端 Extract 进程的资源占用。

### Q: 数据分发场景下，如何确保源端到多个目标端的数据一致性？
A: KFS 提供数据一致性比对和修复功能。建议在首次全量搬迁后，利用管控平台的一致性检查工具对源端和关键目标端进行比对。实时同步过程中，可通过查看 Replicat 进程的已应用记录数（Applied Records）来监控进度。

### Q: 是否支持混合拓扑，例如“一对多”结合“多对一”？
A: 是的，KFS 支持拓扑任意组合延伸。可以构建复杂的网状或树状同步结构，但需确保每个节点的 Extract 和 Replicat 进程配置正确，避免环路或逻辑冲突。

### Q: 如果源端数据库升级（如 Oracle 11g 到 12c），KFS 同步链路需要重新配置吗？
A: 通常不需要重新配置整个拓扑，但可能需要检查源端 Extract 进程对新版本数据库日志格式的兼容性。建议先在测试环境验证升级后的同步情况，再在生产环境执行。

## 6. 最佳实践

### 6.1 性能与稳定性建议
- <strong>监控资源占用</strong>：在“一对多”分发场景下，源端 Extract 进程的压力较大。建议定期监控源端数据库的 CPU、IO 及网络带宽使用率，避免同步任务影响业务数据库性能。
- <strong>合理设置并发链路数</strong>：虽然 KFS 支持多目标分发，但单节点的处理能力有限。建议根据服务器硬件配置，合理控制同时运行的 Replicat 进程数量，避免资源争用。
- <strong>利用可视化监控</strong>：充分利用 KFS 管控平台的可视化监控功能，实时观测各链路的同步延迟、吞吐量及错误日志，做到故障早发现、早处理。
- <strong>异构数据映射优化</strong>：对于异构数据库间的复杂数据类型映射，建议在测试环境充分验证映射规则的正确性，生产环境采用灰度发布策略，逐步切换流量。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
