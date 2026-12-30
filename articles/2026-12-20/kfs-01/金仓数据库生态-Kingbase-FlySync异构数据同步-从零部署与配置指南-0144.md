# 金仓数据库生态｜Kingbase FlySync异构数据同步：从零部署与配置指南

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析源端物理日志（如Kingbase xlogical）实现异构数据平台间的实时/增量同步。操作目标涵盖从软件安装、`flysync.ini`配置、链路创建到同步验证的全流程。适用环境包括同城/异地容灾、平滑升级替换、数据集中共享等场景，支持一对一、一对多、多对一等拓扑结构。

## 1. 操作目标与环境准备

在开始部署前，需明确KFS的核心能力边界。KFS基于物理日志解析技术，保证数据不丢失、状态可监控、流转量可统计、一致性可保障。其核心优势在于<strong>高容错（断点续传）</strong>、<strong>低延迟（企业版支持最小同步延迟50ms）</strong>及可视化管控。

### 1.1 本文适用场景与版本说明

本文档适用于解决异构数据平台间数据任意方向按需流转的问题。KFS支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。在版本方面，KFS版本序列与数据库产品相互独立，本文档基于通用特性编写，具体兼容性建议向厂商确认。

### 1.2 系统要求与前置检查清单

KFS同步进程对源系统CPU占用率在<strong>5%以内</strong>，资源消耗极低。部署前请确保：
1.  <strong>网络连通性</strong>：源端、目标端与KFS服务器之间网络互通，防火墙已开放必要端口。
2.  <strong>端口规划</strong>：
    *   RMI端口：默认<strong>11000</strong>（用于服务间通信）。
    *   Kufl端口：默认<strong>3112</strong>（用于日志解析）。
    *   管控平台端口：默认<strong>8089</strong>（用于可视化管控）。
    *   服务中心端口：默认<strong>8090</strong>。
    *   比对服务端口：默认<strong>8091</strong>。
3.  <strong>数据库权限</strong>：源端和目标端数据库需创建专用的同步用户（如`sync_user`），并赋予读取归档日志或Binlog的权限。

## 2. 安装部署：KFS 软件安装

安装过程需严格遵循标准命令行形态，确保环境一致性。

### 2.1 解压与目录规划

将安装包解压至目标服务器。建议自定义安装目录，例如`/opt/kfs/install`。

```bash
# 示例：解压安装包
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```

### 2.2 环境变量配置

在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。KFS没有 `KFS_HOME` 或 `RMI_PORT` 等环境变量，配置均写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 更新 profile-script。

<strong>关键配置项说明</strong>：
*   `install-directory`：安装目录。
*   `rmi-port`：RMI端口，默认11000。
*   `profile-script`：环境变量脚本路径，如 `~/.bash_profile`。

### 2.3 安装验证

执行安装命令并启动服务，验证状态是否为 `ONLINE`。

```bash
# 1. 校验配置文件
fspm validate

# 2. 执行安装
fspm install

# 3. 复制 license.dat 到 install-directory

# 4. 启动复制服务
replicator start

# 5. 验证服务状态
fsrepctl services
# 或
fsrepctl -service replicator status
```

<strong>预期结果</strong>：执行 `fsrepctl services` 后，应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

## 3. 配置步骤：源端与目标端定义

KFS的核心在于 `flysync.ini` 的配置。需明确定义源端（Master）和目标端（Slave）的连接信息及同步规则。

### 3.1 配置源端连接（Source）

以MySQL为例，配置 `flysync.ini` 中的源端段。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.2 配置目标端连接（Target）

以[KingbaseES（KES）](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/Config_Mgmt/)为例，配置目标端段。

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
replication-password=<占位符>
datasource-type=kingbase
```

### 3.3 同步链路创建与参数设置

配置完成后，需重新加载配置并启动同步。

```bash
# 重新加载配置
fspm install

# 启动服务
replicator start
```

<strong>预期结果</strong>：服务启动后，通过 `fsrepctl -service replicator status` 查看状态。

## 4. 验证测试：连通性与同步验证

配置完成后，需验证链路连通性及数据同步效果。

### 4.1 链路连通性测试

使用 `fspm validate` 确保配置无语法错误，并检查端口连通性。

### 4.2 初始数据搬迁验证

KFS支持数据初始搬迁（全量同步）。在同步初期，管控平台会显示较大的同步量。

<strong>验证方法</strong>：
1.  在源端插入测试数据。
2.  在目标端查询对应表，确认数据已同步。
3.  查看管控平台，确认“同步量”指标增长。

### 4.3 实时增量同步验证

全量搬迁完成后，KFS进入增量同步阶段。

<strong>验证方法</strong>：
1.  执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务稳定。
2.  在源端执行DML操作（INSERT/UPDATE/DELETE）。
3.  观察目标端数据是否实时变更。
4.  查看管控平台的 <strong>最大延迟</strong> 和 <strong>实时速度</strong> 指标，确认延迟在合理范围内（企业版可低至50ms）。

## 5. 常见问题与排查

### 5.1 连接被拒绝或端口不通

<strong>Q: 提示连接被拒绝？</strong>
<strong>A:</strong> 检查源端和目标端的防火墙是否开放了 `replication-port` 以及KFS的 `kufl-port`（默认3112）。同时确认 `replication-user` 是否有权限访问日志。

### 5.2 权限不足或日志解析失败

<strong>Q: 日志解析失败？</strong>
<strong>A:</strong> KFS基于物理日志解析。源端需开启归档日志模式（如Oracle Archive Log，MySQL Binlog）。请确认源端数据库配置正确，且同步用户有读取权限。

### 5.3 同步延迟过高或中断

<strong>Q: 同步延迟突然升高？</strong>
<strong>A:</strong> 检查源端CPU负载（应<5%）和网络带宽。若正在进行全量搬迁，延迟较高属正常现象。若增量同步延迟高，检查目标端写入性能。

## 6. 最佳实践建议

### 6.1 资源监控与调优

KFS提供统一可视化管控平台，支持查看历史/今日/昨日同步量、日环比、运行天数、最大延迟、实时速度、成功率、故障信息等。

<strong>💡 建议</strong>：定期查看管控平台的 <strong>成功率</strong> 和 <strong>故障信息</strong> 指标。若成功率下降，及时查看 `failure_record_file.log` 定位问题。

### 6.2 高可用与容灾配置建议

KFS支持高可用部署，具备断点续传能力（数据库重启/主备切换/软件故障后）。

<strong>💡 建议</strong>：在生产环境中，建议配置 <strong>断点续传</strong> 参数（如 `repl_auto_recovery_max_attempts`），以确保在故障恢复后能自动重试，保证数据一致性。

<strong>外部参照案例</strong>：
*注：以下案例为独立参照案例，与本案例无关。*
某金融客户使用KFS实现Oracle至KingbaseES的实时同步，在发生主备切换后，KFS自动重连并续传，未出现数据丢失，验证了KFS的高容错能力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
