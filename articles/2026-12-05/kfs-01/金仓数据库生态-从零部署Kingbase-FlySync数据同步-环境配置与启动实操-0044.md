# 金仓数据库生态｜从零部署Kingbase FlySync数据同步：环境配置与启动实操

本文档旨在指导 DBA 和运维工程师从零开始部署电科金仓异构数据同步软件Kingbase FlySync（简称KFS）。通过本指南，您将完成从环境准备、服务安装到链路验证的全过程。<strong>KFS 是一款高性能异构数据同步软件，支持基于 Kingbase xlogical 日志的实时增量同步</strong>，具备断点续传、数据一致性比对修复及可视化管控能力。本文档重点阐述如何配置默认端口、验证同步性能（最小延迟 50ms、CPU 占用 <5%）以及确保管控平台的基本可用性。

## 1. 操作目标

### 1.1 本文档适用范围
本指南适用于已采购 KFS 的 DBA 和运维工程师。操作环境需满足操作系统基础要求，<strong>KFS 同步进程对源系统 CPU 占用率控制在 5% 以内</strong>，确保业务系统稳定运行。本文档涵盖基于 Kingbase xlogical 日志的增量解析配置、异构数据平台间的实时同步链路搭建，以及可视化管控平台的接入验证。

### 1.2 核心能力概述
KFS 支持多线程并行解析与入库、小事务合并入库及数据传输压缩，显著提升同步效率。<strong>单个数据源日增归档处理能力极限为 5TB</strong>，满足大规模数据同步需求。同时，KFS 提供数据一致性比对与修复功能，支持断点续传，确保在数据库重启、主备切换或软件故障后，同步任务能自动恢复，无需重新全量同步。

## 2. 环境准备

### 2.1 系统与环境要求
在开始部署前，请确保目标服务器操作系统兼容 KFS 运行环境。KFS 作为数据同步工具，独立于数据库运行，不承载业务数据存储与查询。请确认服务器网络互通，且源端与目标端之间的防火墙已开放必要端口。

### 2.2 前置检查清单（含端口检查）
部署前必须检查以下端口是否被占用，避免启动失败。
- <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
- <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志解析与数据传输。
- <strong>管控平台端口</strong>：具体端口需参考对应版本的部署配置文档。

执行以下命令检查端口占用情况：
```bash
# 检查 RMI 端口
netstat -tlnp | grep 11000
# 检查 KUFL 端口
netstat -tlnp | grep 3112
```
<strong>预期结果</strong>：若端口未被占用，命令应无输出；若被占用，需修改 `flysync.ini` 中的端口配置或终止占用进程。

## 3. 安装部署

### 3.1 解压与目录规划
1. 将 KFS 安装包上传至安装目录。
2. 解压安装包。
3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

<strong>⚠️ 警告</strong>：请勿使用 root 用户直接运行同步服务，建议使用专用运维用户。

### 3.2 启动同步服务进程
1. 执行 `fspm validate` 校验配置文件语法。
2. 执行 `fspm install` 安装服务。
3. 复制 `license.dat` 到安装目录。
4. 启动服务：`replicator start`。
5. 验证服务状态：`fsrepctl services` 或 `fsrepctl -service <服务名> status`。

<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。

<strong>验证方法</strong>：
执行 `fsrepctl services`，确认所有关键服务（如 Extractor, Deliverer）状态均为 `ONLINE`。若出现 `ERROR`，请检查日志文件 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 关键配置文件解析
KFS 的核心配置位于 `flysync.ini`。需根据实际环境修改以下关键参数：
- <strong>install-directory</strong>：安装路径，如 `/opt/kfs/install`。
- <strong>rmi-port</strong>：RMI 通信端口，默认 11000。
- <strong>kufl-port</strong>：KUFL 端口，默认 3112。
- <strong>replication-host/port/user/password</strong>：源端或目标端数据库连接信息。

### 4.2 同步范围与过滤配置
通过属性配置指定同步范围，避免全表同步带来的性能压力。
```ini
[defaults]
# 指定同步范围，例如只同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
<strong>预期结果</strong>：KFS 仅解析并传输配置范围内对象的数据变更。

<strong>验证方法</strong>：
在源端执行 DML 操作，观察目标端是否仅同步指定表的数据。

### 4.3 版本适配性说明
KFS 版本序列与数据库产品相互独立。<strong>严禁将数据库产品的版本号用在 KFS 上</strong>。具体版本兼容性建议向厂商确认。本文档配置基于通用标准，若使用特定版本，请查阅对应版本的官方文档。

## 5. 验证测试

### 5.1 服务状态验证
服务启动后，需验证同步链路的健康度。
- 执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪。
- 检查日志文件 `replicator-user.log` 和 `failure_record_file.log` 是否有报错。

<strong>预期结果</strong>：命令执行无报错，日志中无 `ERROR` 级别信息。

### 5.2 同步链路与健康度检查
通过可视化管控平台查看实时同步速度、延迟、成功率等监控指标。
- <strong>最小同步延迟</strong>：KFS 最小数据同步延迟为 <strong>50ms</strong>。
- <strong>资源占用</strong>：监控源端 CPU 占用率，应保持在 <strong>5% 以内</strong>。

<strong>验证方法</strong>：
在管控平台界面，确认 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在毫秒级。若延迟过高，检查网络带宽或源端日志解析压力。

## 6. 常见问题

### Q: KFS 的最小同步延迟是多少？如何监控？
A: KFS 最小数据同步延迟为 50ms。可以通过可视化管控平台查看实时同步速度、延迟、成功率等监控指标。

### Q: 部署 KFS 时，默认的 RMI 和 KUFL 端口是多少？如果冲突怎么办？
A: 默认 RMI 端口为 11000，默认 KUFL 端口为 3112。如果冲突，需在 `flysync.ini` 中修改对应端口，并确保防火墙开放新端口。

### Q: KFS 对源数据库的性能影响大吗？
A: 影响极小。KFS 同步进程对源系统 CPU 占用率控制在 5% 以内，并采用多线程并行解析和小事务合并入库技术。

### Q: 如果数据库重启或发生主备切换，同步会中断吗？
A: 不会。KFS 支持断点续传功能，在数据库重启、主备切换或软件故障后，可自动恢复同步，无需重新全量同步。

### Q: 如何控制只同步特定的表或范围？
A: 可以通过配置属性 `property=replicator.filter.replicate.do` 来指定需要同步的数据范围，实现细粒度过滤。

## 7. 最佳实践

### 7.1 性能调优建议
- <strong>多线程并行</strong>：启用多线程并行解析与入库，提升吞吐量。
- <strong>小事务合并</strong>：配置小事务合并入库，减少目标端写入压力。
- <strong>传输压缩</strong>：开启数据传输压缩，降低网络带宽占用。

### 7.2 高可用与断点续传策略
- <strong>断点续传</strong>：利用 KFS 的断点续传机制，确保网络抖动或服务重启后数据不丢失、不重复。
- <strong>连接重连</strong>：KFS 支持连接失败自动重连（默认 5 次），提高链路稳定性。
- <strong>数据校验</strong>：定期执行数据一致性比对，确保源端与目标端数据完全一致。

<strong>💡 建议</strong>：在生产环境中，建议定期备份 `flysync.ini` 和 `license.dat`，并监控 `failure_record_file.log`，以便快速定位同步异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
