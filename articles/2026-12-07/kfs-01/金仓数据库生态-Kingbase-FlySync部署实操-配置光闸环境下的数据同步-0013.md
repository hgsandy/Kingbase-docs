# 金仓数据库生态｜Kingbase FlySync部署实操：配置光闸环境下的数据同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在存在网络隔离设备（光闸/网闸）的企业环境中，实现异构数据源的安全交换是运维的核心挑战。<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 作为一款面向异构数据平台的实时、增量数据同步产品，具备断点续传、数据校验和可视化监控等企业级特性，非常适合通过光闸进行跨网段数据交换。本文旨在指导运维工程师在光闸隔离环境下，完成 KFS 的安装部署、端口适配及同步链路验证，确保数据在物理隔离网络中的稳定流转。

## 1. 操作目标

### 1.1 本文目标
本文档提供在光闸环境下部署 KFS 的标准操作指南。目标是通过配置 KFS 的核心参数，使其适配光闸的网络策略，建立从源端到目标端的实时/增量同步链路，并验证数据的一致性与同步延迟。

### 1.2 适用环境
- <strong>源端/目标端</strong>：多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>网络环境</strong>：存在光闸或网闸隔离，需配置特定端口白名单。
- <strong>操作系统</strong>：Linux（CentOS/RedHat/Ubuntu等）或 Windows Server。
- <strong>KFS 版本</strong>：基于通用企业版功能，具体兼容性建议向厂商确认。

## 2. 环境准备

### 2.1 系统与环境要求
在开始部署前，请确保服务器满足基本运行要求。虽然具体硬件指标需参考最新官方文档，但通常建议至少 2C4G 资源以保障解析进程稳定。<strong>光闸环境下的网络连通性是部署前提</strong>，需提前规划 IP 段与端口映射。

### 2.2 前置检查清单（光闸适配）
1. <strong>网络连通性</strong>：确保 KFS 安装节点与源数据库、目标数据库之间的 TCP 连接在光闸策略下是通的。
2. <strong>端口规划</strong>：
   - <strong>RMI 端口</strong>：默认 `11000`，用于服务间通信。
   - <strong>KFL 端口</strong>：默认 `3112`，用于日志解析传输。
   - <strong>业务端口</strong>：源库与目标库的实际监听端口（如 MySQL 3306, Kingbase 54321）。
   - ⚠️ <strong>警告</strong>：请确保光闸策略放行了上述所有端口，且仅允许配置文件中指定的 IP 访问，禁止全端口开放。
3. <strong>用户权限</strong>：使用非 root 用户（如 `kfs_user`）进行安装，该用户需对安装目录有读写权限。

## 3. 安装部署

### 3.1 解压与目录规划
1. 上传 KFS 安装包至服务器 `/opt` 或指定目录。
2. 解压安装包，规划安装目录（例如 `/opt/kfs/install`）。

```bash
# 示例：解压安装包
tar -zxvf Kingbase_FlySync_Linux_x64.tar.gz -C /opt/kfs/
```

3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。此文件是 KFS 的核心配置，需包含所有服务段的定义。

### 3.2 启动与状态检查
1. 执行 `fspm validate` 校验配置文件语法。
2. 执行 `fspm install` 安装服务。
3. 将 `license.dat` 复制到安装目录。
4. 启动服务并检查状态。

```bash
# 校验配置
fspm validate

# 安装服务
fspm install

# 启动 replicator
replicator start

# 检查服务状态，预期输出应包含 state: ONLINE
fsrepctl services
```

<strong>预期结果</strong>：执行 `fsrepctl services` 后，所有服务状态显示为 `state: ONLINE`，表示 KFS 基础服务已就绪。

## 4. 配置步骤

### 4.1 核心配置文件修改
在 `flysync.ini` 中，需配置源端（Master）与目标端（Slave）的连接信息及同步参数。<strong>关键配置包括 RMI 端口、KFL 端口及异构数据库特定参数</strong>。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他默认配置...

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
# 关键：避免 MySQL 解析字符串乱码
enable-heterogeneous-master=true
# 同步范围过滤：仅同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001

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

### 4.2 光闸端口与网络配置
在光闸设备上配置策略，允许以下端口的双向通信：
- <strong>11000</strong> (RMI)
- <strong>3112/3113</strong> (KFL)
- <strong>源库端口</strong> (如 3306)
- <strong>目标库端口</strong> (如 54321)

<strong>验证方法</strong>：在 KFS 服务器上使用 `telnet <目标IP> <端口>` 测试连通性，确保光闸未阻断 KFS 内部通信或数据库连接。

### 4.3 同步任务与过滤配置
通过 `property=replicator.filter.replicate.do` 参数控制同步范围。例如，设置为 `flysync.*` 表示同步 `flysync` 模式下的所有对象。若需同步特定表，可配置为 `flysync.table_a, flysync.table_b`。

⚠️ <strong>警告</strong>：修改 `replicator.filter.replicate.do` 后，需重启 replicator 服务生效。错误配置可能导致数据遗漏或同步全库，请谨慎操作。

## 5. 验证测试

### 5.1 连通性与端口验证
1. 检查 KFS 服务状态：
   ```bash
   fsrepctl -service replicator status
   ```
   <strong>预期结果</strong>：输出中应包含 `state: ONLINE`。

2. 检查端口监听：
   ```bash
   netstat -tlnp | grep -E '11000|3112|3113'
   ```

### 5.2 同步链路数据一致性验证
1. <strong>监控界面查看</strong>：登录 KFS 可视化监控平台，查看“实时速度/延迟/成功率”。
2. <strong>延迟验证</strong>：KFS 的最小数据同步延迟为 <strong>50ms</strong>。在光闸环境下，由于网络传输延迟，实际延迟可能略高，但应保持稳定。
3. <strong>数据一致性</strong>：在源端插入测试数据，等待同步完成后，在目标端查询确认数据一致。
4. <strong>断点续传验证</strong>：模拟光闸中断或 KFS 服务重启，观察服务恢复后是否从断点处继续同步，且无数据丢失。

<strong>关键验证点</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 可等待服务完全上线，确保在光闸网络波动后服务能自动恢复至 `ONLINE` 状态。

## 6. 常见问题

### 6.1 光闸超时导致同步中断
<strong>Q: 光闸网络不稳定导致同步中断，KFS 能自动恢复吗？</strong>
<strong>A:</strong> 可以。KFS 支持断点续传和自动恢复机制。当数据库重启、主备切换或软件故障后，KFS 能够从断点处继续同步，保证数据不丢失。配置参数 `repl_auto_recovery_max_attempts` 和 `repl_auto_recovery_delay_interval` 控制恢复行为。

### 6.2 异构数据库字符集乱码
<strong>Q: 同步 MySQL 数据时出现乱码，如何配置？</strong>
<strong>A:</strong> 在 `flysync.ini` 的源端配置段中设置 `enable-heterogeneous-master=true`。该参数专门用于避免 MySQL 等异构数据库解析时的字符串乱码问题。

### 6.3 断点续传验证失败
<strong>Q: 如何验证断点续传功能？</strong>
<strong>A:</strong> 在源端记录当前同步位点（LSN 或 Sequence No），停止 KFS 服务，在目标端删除最后几条数据，重启 KFS 并启动同步。检查目标端数据是否自动补全，且监控界面显示 `appliedLastSeqno` 持续增长。

### 6.4 同步延迟过高
<strong>Q: 如何验证同步链路在光闸后的实时性？</strong>
<strong>A:</strong> 通过 KFS 可视化监控界面查看“实时速度/延迟/成功率”。KFS 的最小数据同步延迟为 50ms。若延迟过高，请检查光闸策略是否限制了小包频率，或源库日志生成速度是否过慢。

### 6.5 端口冲突排查
<strong>Q: 在光闸环境下，KFS 需要开放哪些默认端口？</strong>
<strong>A:</strong> 主要需要开放 RMI 端口（默认 11000）和 KFL 端口（默认 3112）。请根据实际部署修改配置文件中的 `rmi-port` 和 `kufl-port`，并确保光闸策略放行这些端口及对应的 IP 段。若端口被占用，需在 `flysync.ini` 中更改为其他空闲端口。

## 7. 最佳实践

### 7.1 大事务与高并发处理
对于企业版用户，建议启用并行解析与入库功能。通过配置多处理器、多线程并行解析，可显著提升高并发场景下的同步吞吐量。<strong>KFS 支持大事务分片同步及小事务合并入库</strong>，能有效减轻目标库压力，避免大事务导致的锁竞争。

### 7.2 监控与审计策略
建立常态化的监控审计机制：
1. <strong>实时监控</strong>：关注同步延迟（目标 < 1s）、成功率及吞吐量。
2. <strong>历史审计</strong>：定期下载故障记录，分析同步中断原因。
3. <strong>拓扑查看</strong>：利用 KFS 提供的拓扑视图，直观掌握数据流向，确保光闸隔离环境下的数据链路清晰可控。

💡 <strong>建议</strong>：在光闸环境中，建议将 `repl_auto_recovery_max_attempts` 设置为较高值（如 30），并适当增加 `repl_auto_recovery_delay_interval`，以应对光闸可能带来的短暂网络抖动，确保同步链路的自愈能力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
