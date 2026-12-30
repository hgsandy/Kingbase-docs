# 金仓数据库生态｜Kingbase FlySync KUFL文件配置与断点续传实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/56b28d9c-f076-4e46-882f-a203f85ec6df.webp)

本文旨在指导已采购电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的 DBA 和运维工程师，如何配置 KFS 的 KUFL（Kingbase Unified Format Log）模块，实现高可靠的数据同步与断点续传功能。适用环境为已安装 KFS 的异构数据同步场景，例如将多种主流关系型数据库及数据源的数据同步至金仓数据库（KingbaseES）。

## 操作目标

电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）采用 KUFL 作为异构数据同步的中间存储格式。KUFL 具备加密存储、断点续传及多种健壮性保障机制，确保对异构数据库的支持、高可靠性及最小数据损失。通过本指南，您将掌握 KUFL 的关键参数配置，包括端口、校验开关及异常恢复策略，并学会如何验证断点续传功能的有效性。

## 环境准备

在开始配置之前，请确保 KFS 服务已正确安装，且源端数据库已开启归档或日志模式，以便 KFS 能够捕获事务变更。网络方面，需确保源端与目标端 KFS 服务间的网络互通。

<strong>KUFL 通信默认端口为 3112</strong>。请检查防火墙策略，确保该端口在源端和目标端均处于开放状态。如果生产环境有严格的端口管控要求，请提前规划自定义端口方案。

## 安装部署与 KUFL 目录初始化

KFS 的 KUFL 模块在启动服务时会自动进行初始化。采集模块在捕获事务变更后，会将数据操作信息移动到外部的 KUFL 文件中。

<strong>步骤 1：启动源端 KFS 服务</strong>

在源端服务器上，执行以下命令启动 KFS 服务。启动过程中，KFS 会在其工作目录下自动创建 `kufl` 子目录用于存储中间日志文件。

```bash
# 假设安装目录为 /opt/kfs/install
cd /opt/kfs/install
./replicator start
```

<strong>预期结果</strong>：服务启动成功，进程状态显示为运行中。

<strong>步骤 2：启动目标端 KFS 服务</strong>

在目标端服务器上，执行相同的启动命令。

```bash
cd /opt/kfs/install
./replicator start
```

<strong>验证方法</strong>：
检查 KFS 安装目录下是否生成了 `kufl` 子目录。您可以执行 `ls -l <install-directory>/kufl` 查看目录结构。同时，检查日志文件 `fsrepsvc.log`，确认无启动报错。

⚠️ <strong>警告</strong>：请勿手动删除 `kufl` 目录，这可能导致同步链路中断或数据不一致。

## 关键配置步骤

KUFL 的核心配置集中在 `flysync.ini` 文件中。以下配置项对于保障数据完整性和同步稳定性至关重要。

### 4.1 端口配置

KUFL 通信端口用于源端与目标端之间的数据传输。

- <strong>源端</strong>：配置 `kufl-port`，指定源端 KFS 服务的 KUFL 端口号。
- <strong>目标端</strong>：配置 `master-kufl-port`，指定源端 KFS 服务的 KUFL 端口号（需与源端配置保持一致）；同时配置自身的 `kufl-port`，指定目标端 KFS 服务的 KUFL 端口号。

在 `flysync.ini` 中，确保以下配置正确：

```ini
[mysql_master]
# 源端配置
kufl-port=3112

[kes_slave]
# 目标端配置
master-kufl-port=3112
kufl-port=3113
```

<strong>预期结果</strong>：源端监听 3112 端口，目标端能够成功连接源端的 3112 端口。

### 4.2 数据完整性配置

为了防止数据在传输过程中发生损坏，建议开启 KUFL 写出校验。

配置项 `property=replicator.store.kufl.doChecksum` 默认值为 `false`。在生产环境中，<strong>建议将其设置为 `true`</strong>，以在 KUFL 写出时同时写出记录校验值，并在读取时进行验证。

```ini
[mysql_master]
# 开启 KUFL 写出校验
property=replicator.store.kufl.doChecksum=true
```

<strong>预期结果</strong>：KUFL 文件生成时包含校验信息，读取时若校验失败将触发异常处理机制。

### 4.3 异常恢复策略

当源端或目标端出现异常时，KUFL 模块有相应的处理策略。

- <strong>源端异常策略</strong>：配置 `property=replicator.store.kufl.server_failure_policy`。默认值为 `stop`（异常时停止服务）。若希望自动重试，可设置为 `retry`，即清理本地 KUFL 并重新从数据库解析。
- <strong>目标端异常策略</strong>：配置 `property=replicator.store.kufl.client_failure_policy`。默认值为 `retry`，即清理本地 KUFL 并重新从源端读取。

```ini
[mysql_master]
# 源端异常策略：retry 表示重试，stop 表示停止
property=replicator.store.kufl.server_failure_policy=retry

[kes_slave]
# 目标端异常策略：retry 表示重试
property=replicator.store.kufl.client_failure_policy=retry
```

<strong>预期结果</strong>：当网络抖动或数据库短暂不可用时，KFS 能够根据配置策略自动恢复，无需人工干预。

## 验证测试

配置完成后，需要进行全面的验证，确保 KUFL 模块按预期工作。

### 5.1 连通性验证

测试 KUFL 端口连通性。在目标端服务器上，使用 `telnet` 或 `nc` 命令测试源端 KUFL 端口。

```bash
# 测试源端 3112 端口连通性
telnet <source_ip> 3112
```

<strong>预期结果</strong>：连接成功，显示端口开放。

### 5.2 断点续传模拟

这是 KUFL 最核心的功能验证。

1. 启动同步任务，观察数据同步进度。
2. 在同步过程中，<strong>手动停止 KFS 服务</strong>（模拟服务崩溃或重启）。
3. 等待一段时间后，重新启动 KFS 服务。
4. 观察同步日志。

<strong>预期结果</strong>：服务重启后，KFS 会从最新的 KUFL 文件继续读取数据，实现断点续传。<strong>无需重新扫描源数据库日志</strong>，同步进度应紧接着中断前的位置继续增长。

### 5.3 异常处理验证

模拟网络中断，检查 `retry` 策略是否生效。

1. 在同步过程中，断开目标端与源端的网络连接。
2. 观察 KFS 日志输出。
3. 恢复网络连接。

<strong>预期结果</strong>：网络断开时，若配置为 `retry`，KFS 会记录异常并尝试重试；网络恢复后，同步自动继续。若配置为 `stop`，服务将停止，需手动重启。

## 常见问题

### Q：KUFL 文件默认存储在哪个目录？

A：KUFL 文件通常存储在 KFS 服务实例的工作目录下的 `kufl` 子目录中。具体路径取决于 KFS 的安装配置，请检查 KFS 配置文件中定义的工作目录参数。

### Q：如何开启 KUFL 数据校验以确保数据一致性？

A：在 KFS 配置文件中添加或修改参数：`property=replicator.store.kufl.doChecksum=true`。默认值为 `false`，开启后可在写出时生成校验值，读取时进行验证。

### Q：同步中断后，KUFL 如何实现断点续传？

A：KUFL 文件持久化存储了未投递的事务变更。当同步任务重启时，目标端会读取最新的 KUFL 文件，从断点处继续读取数据，无需重新从源数据库解析日志。

### Q：如果源端数据库发生异常，KUFL 模块如何处理？

A：默认策略为 `stop`（停止服务），可通过配置 `property=replicator.store.kufl.server_failure_policy=retry` 改为重试策略，即清理本地 KUFL 并重新从数据库解析日志。

### Q：KUFL 通信端口是多少？可以修改吗？

A：默认端口为 3112。源端通过 `kufl-port` 配置，目标端通过 `master-kufl-port` 指向源端端口。用户可根据网络环境自定义修改。

## 最佳实践

- <strong>定期监控 KUFL 目录磁盘使用率</strong>：虽然 KUFL 文件在投递成功后通常会自动清理，但在高并发或异常情况下可能会临时占用较多空间。建议设置磁盘告警阈值。
- <strong>生产环境建议开启 Checksum 校验</strong>：开启 `doChecksum=true` 可以有效防止数据在传输过程中发生静默损坏，确保数据一致性。
- <strong>合理设置 failure_policy</strong>：根据业务对数据一致性的要求和网络稳定性，选择合适的异常处理策略。在网络不稳定的环境中，`retry` 策略可能更合适，但需确保重试不会导致无限循环或死锁。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
