# 金仓数据库生态｜MongoDB数据同步：Kingbase FlySync异构同步实操指南

本文档旨在为运维工程师提供 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 针对 MongoDB 异构数据源的部署与配置指南。KFS 明确支持 MongoDB 作为数据源，通过解析物理日志或变更流实现实时增量同步，具备高容错与断点续传能力。本指南将跳过通用的产品宣传，直接聚焦于 <strong>V5/V6 版本下 MongoDB 异构同步的实操步骤</strong>，帮助读者快速建立同步链路并验证数据一致性。

## 1. 操作目标

### 1.1 本文档适用场景
本文档适用于需要将 MongoDB 中的业务数据实时同步至关系型数据库（如 KingbaseES、MySQL 等）的场景。由于 MongoDB 是文档型数据库，其数据结构灵活，而目标端通常为结构化存储，因此本指南重点解决 <strong>异构数据源之间的结构映射与实时捕获</strong> 问题。适用环境包括生产环境的非核心业务数据同步、数据仓库实时数仓构建等场景。

### 1.2 预期成果
完成部署后，应实现以下目标：
*   <strong>实时同步</strong>：源端 MongoDB 的变更能被 KFS 捕获并同步至目标端，<strong>最小数据同步延迟控制在 50ms 以内</strong>。
*   <strong>链路稳定</strong>：具备自动重连与断点续传能力，网络抖动或软件重启后数据不丢失。
*   <strong>资源可控</strong>：同步进程对源系统 CPU 占用率保持在 <strong>5% 以内</strong>，支持数据传输压缩。

## 2. 环境准备

### 2.1 系统要求与依赖项
KFS 服务端需部署在独立的第三方服务器上，避免与源端或目标端数据库争抢资源。
*   <strong>操作系统</strong>：支持主流 Linux 发行版（CentOS 7+, Ubuntu 18.04+ 等）。
*   <strong>Java 环境</strong>：确保系统已安装 JDK 8 或更高版本，并配置 `JAVA_HOME`。
*   <strong>磁盘空间</strong>：预留足够的空间用于 KUFL 中间文件存储及日志记录，建议预留源端日增数据量的 1.5 倍空间。

### 2.2 网络与端口规划
防火墙需开放以下关键端口，确保 KFS 组件间及与数据源的通信畅通：
*   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于 KFS 服务间通信。
*   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于中间文件传输。
*   <strong>管控端口</strong>：默认 <strong>8089</strong>（管控平台）、<strong>8090</strong>（服务中心）、<strong>8091</strong>（比对服务）。
*   <strong>数据源端口</strong>：MongoDB 默认 <strong>27017</strong>，需确保 KFS 服务器可访问该端口。

### 2.3 前置检查清单
1. 确认 MongoDB 版本在 KFS V5/V6 支持范围内。
2. 确保 MongoDB 已开启 Oplog（操作日志），这是 KFS 进行增量同步的基础。
3. 创建专用的同步用户，并赋予读取 Oplog 及指定集合的权限。

## 3. 安装部署

### 3.1 KFS 服务组件安装
1.  <strong>解压安装包</strong>：
    将 KFS 安装包上传至服务器，使用安装用户执行解压。
    ```bash
    tar -zxvf KingbaseFlySync-<version>.tar.gz -C /opt/kfs/
    ```
2.  <strong>编写配置文件</strong>：
    在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。此文件定义了源端（MongoDB）与目标端的连接信息及同步规则。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # 此处省略 HA 相关配置，单机部署可忽略或设为 false

    [mongo_source]
    role=master
    master=DB_HOST
    members=DB_HOST
    kufl-port=3112
    replication-host=DB_HOST
    replication-port=27017
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=mongodb
    # 注意：MongoDB 具体配置参数需根据实际版本调整，此处为通用框架
    enable-heterogeneous-master=true
    property=replicator.filter.replicate.do=mongo_db.*
svc-extractor-filters=replicate
    property=replicator.extractor.dbms.serverId=2001
    ```
3.  <strong>校验配置</strong>：
    执行校验命令，确保配置语法无误。
    ```bash
    cd /opt/kfs/install
    ./fspm validate
    ```
    <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示，无报错信息。

4.  <strong>安装并启动</strong>：
    ```bash
    ./fspm install
    # 复制 license.dat 到 install-directory
    cp license.dat /opt/kfs/install/
    ./replicator start
    ```

### 3.2 验证安装状态
使用 `fsrepctl` 命令检查服务状态。
```bash
./fsrepctl services
```
<strong>预期结果</strong>：
*   看到 `state: ONLINE` 状态。
*   若使用 HA 集群，需确保节点在线数量达到半数以上。

## 4. 配置步骤

### 4.1 源端（MongoDB）配置框架
MongoDB 作为 NoSQL 数据库，其同步核心在于 <strong>Oplog 的解析</strong>。
*   <strong>开启 Oplog</strong>：确保 MongoDB 副本集已配置 Oplog 大小充足，避免因 Oplog 过期导致同步中断。
*   <strong>权限配置</strong>：同步用户需具备 `read` 权限及访问 `local` 数据库（读取 Oplog）的权限。
*   <strong>时区同步</strong>：确保 KFS 服务器与 MongoDB 服务器时区一致，避免时间戳解析错误。

### 4.2 目标端配置框架
目标端通常为关系型数据库（如 KingbaseES、MySQL）。
*   <strong>字符集设置</strong>：确保目标端数据库字符集支持 MongoDB 文档中可能存在的 Unicode 字符，推荐 <strong>UTF-8</strong>。
*   <strong>表结构映射</strong>：由于 MongoDB 是文档结构，目标端需提前创建好对应的表结构，或使用 KFS 的 DDL 自动建表功能（若支持）。
*   <strong>并发控制</strong>：根据目标端性能，调整目标端的并发写入线程数，避免压垮目标库。

### 4.3 同步链路配置与参数说明
在 `flysync.ini` 中，通过 `property` 参数精细控制同步范围。
*   <strong>指定同步集合</strong>：
    ```ini
    property=replicator.filter.replicate.do=mongo_db.collection_name
    ```
    此配置表示仅同步 `mongo_db` 数据库下的 `collection_name` 集合。若需同步多个集合，可使用通配符或逗号分隔。
*   <strong>事务一致性</strong>：
    KFS 支持基于事务的同步，确保端到端的数据完整性。对于 MongoDB 的多文档事务，KFS 会将其转换为目标端的事务操作。

### 4.4 关键参数适配性说明
*   <strong>异构同步开关</strong>：`enable-heterogeneous-master=true` 必须开启，以启用异构数据类型的转换逻辑。
*   <strong>自动恢复</strong>：
    ```ini
    repl_auto_recovery_max_attempts=30
    repl_auto_recovery_delay_interval=60s
    ```
    这些参数定义了同步失败后的重试策略，<strong>默认最大重试 30 次</strong>，间隔 60 秒，确保在网络波动时自动恢复。

## 5. 验证测试

### 5.1 连通性与基础同步验证
1.  <strong>插入测试数据</strong>：在 MongoDB 中插入一条测试文档。
2.  <strong>观察同步状态</strong>：
    在 KFS 管控平台或命令行查看同步进度。
    ```bash
    ./fsrepctl status
    ```
    <strong>预期结果</strong>：
    *   目标端数据库中应出现对应的记录。
    *   日志中应显示 `appliedLastSeqno` 增长，表示数据已成功应用。

### 5.2 数据一致性与延迟监控
*   <strong>延迟监控</strong>：通过 KFS 可视化管控平台，查看 <strong>实时同步延迟</strong>。在正常网络环境下，<strong>延迟应稳定在 50ms 左右</strong>。
*   <strong>数据比对</strong>：使用 KFS 提供的比对服务，随机抽取源端与目标端数据进行比对，确保内容一致。
*   <strong>吞吐量验证</strong>：在测试环境中模拟高并发写入，验证 KFS 是否能处理 <strong>单个数据源日增归档量 ≤ 5TB</strong> 的极限性能（注：此为极限指标，日常运行需根据资源调整）。

### 5.3 故障恢复与断点续传验证
1.  <strong>模拟中断</strong>：在同步过程中，停止 KFS 服务或断开网络。
2.  <strong>恢复服务</strong>：重新启动 KFS 服务。
3.  <strong>验证续传</strong>：
    观察日志，确认 KFS 从断点处继续同步，而非从头开始。
    <strong>预期结果</strong>：
    *   日志中出现 `Resume from checkpoint` 或类似提示。
    *   目标端数据无重复、无缺失。
    *   KFS 支持连接失败 <strong>自动重连 5 次</strong>，若网络短暂中断，服务应自动恢复。

## 6. 常见问题

### 6.1 常见部署与配置问题
<strong>Q: KFS 目前对 MongoDB 的支持程度如何？</strong>
A: 根据官方文档，KFS V5 和 V6 版本明确标记支持 MongoDB。建议在非核心业务场景先行验证，关注后续版本对 MongoDB 特性的完善情况。

<strong>Q: 在配置 KFS 同步链路时，如何指定只同步特定的 MongoDB 集合或字段？</strong>
A: 可以利用 KFS 提供的过滤参数进行配置。例如使用 `property=replicator.filter.replicate.do` 参数指定同步范围。由于 MongoDB 是文档型数据库，建议根据实际业务需求，在 KFS 配置中明确指定需要同步的集合（Collection）名称，避免全量同步带来的性能压力。

### 6.2 同步性能与稳定性问题
<strong>Q: KFS 同步 MongoDB 数据时，如果出现网络中断，数据会丢失吗？</strong>
A: 不会丢失。KFS 具备高容错及断点续传能力，支持在同步软件故障恢复后从断点继续同步。此外，KFS 支持连接失败自动重连，默认重试次数为 5 次，进一步保障链路稳定性。

<strong>Q: 如何监控 MongoDB 到目标端的数据同步延迟和吞吐量？</strong>
A: KFS 提供统一的可视化管控平台，可查看实时同步速度、最大延迟时间及数据量变化趋势等。性能指标方面，KFS 最小数据同步延迟为 50ms，单个数据源日增归档量极限为 5TB。

<strong>Q: 部署 KFS 时，需要注意哪些端口配置？</strong>
A: 需确保防火墙开放 KFS 实例的 RMI 端口（默认 11000）以及 KUFL 端口（默认 3112）。这些端口用于 KFS 各组件间的通信及数据文件传输，配置错误会导致服务无法启动或数据不同步。

## 7. 最佳实践

### 7.1 MongoDB 异构同步注意事项
*   <strong>文档结构扁平化</strong>：MongoDB 的嵌套文档在同步至关系型数据库时，建议提前规划好扁平化映射策略，避免深层嵌套导致的解析性能瓶颈。
*   <strong>数据类型映射</strong>：注意 MongoDB 中的 ObjectId、Date 等类型在目标端的映射，必要时在 KFS 配置中进行类型转换。
*   <strong>DDL 同步</strong>：若源端集合结构频繁变更，建议开启 DDL 同步功能，但需评估对目标端表结构的影响。

### 7.2 监控与资源优化建议
*   <strong>资源配额</strong>：利用 KFS 的资源配额功能，限制同步进程对源系统 CPU 的占用，确保业务系统性能不受影响。
*   <strong>压缩传输</strong>：启用 KUFL 中间文件存储/数据传输压缩，减少网络带宽消耗，尤其适用于跨地域同步场景。
*   <strong>并行处理</strong>：KFS 支持多线程并行解析与入库，建议根据服务器 CPU 核心数调整并行线程数，以提升同步吞吐量。
*   <strong>定期巡检</strong>：定期检查 `fsrepsvc.log` 和 `failure_record_file.log`，及时发现并处理同步异常。

通过遵循本指南，运维人员可以高效完成 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 针对 MongoDB 的部署与验证，实现稳定、高效的异构数据同步。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
