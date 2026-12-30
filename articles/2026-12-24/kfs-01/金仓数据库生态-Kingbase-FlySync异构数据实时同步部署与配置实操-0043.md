# 金仓数据库生态｜Kingbase FlySync异构数据实时同步部署与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b04436e4-7000-4991-b6ed-ab8b99024211.webp)

本文档旨在为 DBA 和运维工程师提供一套可落地的 <strong>[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）</strong> 部署与配置指南。通过本文，您可以独立完成从环境检查、服务安装、链路配置到同步验证的全流程操作。KFS 是一款独立于数据库运行的异构数据同步软件，基于物理日志解析实现实时/增量数据同步，具备断点续传、高可用容错及可视化管控能力。

## 操作目标与适用环境

本指南适用于已采购 KFS 的企业用户，核心目标包括：
1. <strong>搭建同步链路</strong>：完成从源数据库到目标数据库（如金仓数据库 KingbaseES）的实时同步配置。
2. <strong>配置关键参数</strong>：掌握 RMI、KUFL 端口及同步范围过滤器的配置方法。
3. <strong>验证同步效果</strong>：通过可视化平台监控延迟、吞吐量及数据一致性。
4. <strong>故障排查</strong>：掌握断点续传机制及常见异常的处理流程。

适用环境包括 Linux 操作系统，源端与目标端支持多种主流关系型数据库、开源数据库及云数据库。

## 环境准备与前置检查

在开始部署前，需确保目标服务器满足基础系统要求，并预留必要的端口资源。KFS 依赖 Java 运行环境，请确认已安装适配版本的 JDK。

<strong>端口资源规划</strong>：
- <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
- <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志解析与传输。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>（HTTP），用于 Web 管理界面访问。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

<strong>⚠️ 警告</strong>：请确保上述端口在源端和目标端服务器防火墙中已开放，且未被其他服务占用。若需自定义端口，请在后续配置文件中同步修改，避免端口冲突导致服务启动失败。

<strong>兼容性确认</strong>：
KFS 支持丰富的异构数据源。具体支持的数据库版本矩阵可能随版本迭代更新，建议在正式部署前联系厂商获取最新的兼容性列表，以确保源端数据库版本在支持范围内。

## 安装部署流程

KFS 的安装基于命令行工具 `fspm`。请确保以具备 sudo 权限的用户（如 `kfs` 或 `root`）执行以下操作。

### 步骤 1：解压与初始化配置

将安装包解压至目标目录，并在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。

```bash
# 解压安装包（示例）
tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install

# 创建配置文件
touch flysync.ini
```

<strong>预期结果</strong>：`/opt/kfs/install` 目录下存在 `flysync.ini` 文件。

### 步骤 2：校验配置

使用 `fspm validate` 命令检查 `flysync.ini` 的语法正确性。

```bash
# 执行校验，不带任何参数
fspm validate
```

<strong>预期结果</strong>：若配置无误，命令行应返回 `Validation passed` 或类似成功提示；若有误，请根据报错信息修正 `flysync.ini`。

### 步骤 3：安装服务

执行安装命令，将服务注册到系统。

```bash
fspm install
```

<strong>预期结果</strong>：服务安装完成，系统提示安装成功。

### 步骤 4：部署 License

将合法的 `license.dat` 文件复制到 KFS 的安装目录下。

```bash
cp /path/to/license.dat /opt/kfs/install/
```

<strong>预期结果</strong>：License 文件存在于安装目录。

### 步骤 5：启动服务

启动同步服务并验证状态。

```bash
# 启动服务
replicator start

# 验证服务状态
fsrepctl services
```

<strong>预期结果</strong>：
- 执行 `fsrepctl services` 后，应看到服务状态为 `state: ONLINE`。
- 若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

<strong>💡 建议</strong>：在生产环境中，建议将 `replicator start` 加入系统启动项，确保服务器重启后同步服务自动恢复。

## 关键配置详解

KFS 的核心配置集中在 `flysync.ini` 文件中。以下以 MySQL 源端到金仓数据库 KingbaseES 目标端的异构同步为例，说明关键参数。

### 源端配置（MySQL Master）

在 `flysync.ini` 中定义源端节点信息。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<您的密码>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围控制：仅同步 flysync 库下的所有对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 服务器 ID，需唯一
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明</strong>：
- <strong>`property=replicator.filter.replicate.do`</strong>：用于指定同步范围。例如 `flysync.*` 表示仅同步 `flysync` 库下的对象。若需同步多个库，可使用逗号分隔或正则表达式（视具体版本支持情况而定）。
- <strong>`kufl-port`</strong>：KUFL 监听端口，默认 <strong>3112</strong>。
- <strong>`repl_auto_recovery_*`</strong>：自动恢复参数。默认最大尝试次数为 <strong>30</strong> 次，延迟间隔 <strong>60s</strong>，重置间隔 <strong>300s</strong>。这些是默认值，可根据实际网络稳定性调整。

### 目标端配置（KingbaseES Slave）

定义目标端节点信息，指向源端。

```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<您的密码>
datasource-type=kingbase
```

<strong>关键参数说明</strong>：
- <strong>`master`</strong>：源端 IP 地址。
- <strong>`master-kufl-port`</strong>：源端 KUFL 端口，必须与源端配置一致。
- <strong>`replication-port`</strong>：目标端数据库监听端口，默认 KingbaseES 为 <strong>54321</strong>（请根据实际环境修改）。

<strong>⚠️ 警告</strong>：确保 `replication-user` 在目标端 KingbaseES 中具有足够的写入权限，否则同步数据时会报权限错误。

## 验证测试与监控

配置完成后，需通过可视化管控平台和命令行工具验证同步链路。

### 1. 基础连通性验证

启动服务后，首先检查进程状态。

```bash
fsrepctl -service replicator status
```

<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `ERROR`，请查看 `failure_record_file.log` 获取详细错误码。

### 2. 可视化平台监控

登录管控平台（默认端口 <strong>8089</strong>），查看以下关键指标：
- <strong>实时同步速度</strong>：单位通常为条数/分钟，反映当前吞吐量。
- <strong>最大延迟时间</strong>：企业版支持最小 <strong>50ms</strong> 同步延迟。若延迟持续高于此值，需检查网络或源端负载。
- <strong>同步成功率</strong>：应接近 100%。若出现下降，需检查目标端数据库状态。
- <strong>数据量变化趋势</strong>：确认源端插入数据后，目标端数据量同步增长。
- <strong>延迟 TOP10</strong>：查看延迟最高的表或操作，定位性能瓶颈。

<strong>💡 建议</strong>：定期查看“历史/今日/昨日累计同步量”和“日环比”，以便评估同步链路的稳定性及数据增长趋势。

### 3. 断点续传验证

模拟源端数据库重启或网络中断场景：
1. 在同步过程中，重启源端 MySQL 服务。
2. 等待源端服务恢复。
3. 在目标端观察同步状态。

<strong>预期结果</strong>：KFS 应自动检测连接断开，并在源端恢复后自动重连，从断点处继续同步，<strong>不会丢失</strong>中断期间产生的日志。此功能依赖于基于物理日志的增量解析能力。

## 常见问题排查

### Q: 同步中断后，数据会丢失吗？
<strong>A:</strong> 不会。KFS 支持基于物理日志的断点续传。无论是数据库重启、主备集群切换，还是同步软件故障，恢复后均可从断点处继续同步，确保数据一致性。

### Q: 如何配置只同步特定表或 Schema 的数据？
<strong>A:</strong> 在 `flysync.ini` 的对应节点下，配置 `property=replicator.filter.replicate.do` 参数。例如，仅同步 `flysync` 库下的所有表，可设置为 `flysync.*`。

### Q: 同步延迟过高（>50ms）该如何排查？
<strong>A:</strong> 首先通过管控平台查看“延迟 TOP10”，定位具体表或操作。常见原因包括：
1. 源端数据库负载过高，日志生成慢。
2. 网络带宽不足或延迟高。
3. 目标端数据库写入压力大。
4. 同步范围过大，包含大量 DDL 或大事务。
建议针对性优化源端 SQL 或调整同步范围。

### Q: 端口冲突如何解决？
<strong>A:</strong> 若 RMI（默认 <strong>11000</strong>）或 KUFL（默认 <strong>3112</strong>）端口被占用，请在 `flysync.ini` 中修改对应端口号，并确保防火墙已开放新端口。修改后需重启服务生效。

### Q: DDL 同步异常如何处理？
<strong>A:</strong> 确保 `enable-heterogeneous-master=true` 已启用。若 DDL 执行失败，请检查目标端数据库语法兼容性。KFS 支持异构 DDL 转换，但极端复杂或版本差异大的 DDL 可能需要手动干预。

## 最佳实践

1. <strong>同步范围精细化控制</strong>：
   避免同步全库，除非业务必需。使用 `property=replicator.filter.replicate.do` 精确指定需要同步的库和表，可显著降低源端日志解析开销和目标端写入压力。

2. <strong>高可用架构下的故障恢复</strong>：
   在生产环境中，建议配置多节点集群。KFS 支持主备集群切换后的断点续传。请确保配置文件中 `repl_auto_recovery_*` 参数合理，以应对网络抖动导致的短暂中断。

3. <strong>性能调优</strong>：
   KFS 企业版单数据源日增归档处理能力极限可达 <strong>5TB</strong>。若数据量接近此阈值，建议：
   - 增加同步节点数量，实现负载均衡。
   - 优化源端数据库日志配置，确保日志生成效率。
   - 定期检查管控平台中的“系统运行天数”和“数据量变化趋势”，提前规划扩容。

4. <strong>定期备份配置</strong>：
   定期备份 `flysync.ini` 和 `license.dat`，以便在服务器故障时快速恢复同步链路。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
