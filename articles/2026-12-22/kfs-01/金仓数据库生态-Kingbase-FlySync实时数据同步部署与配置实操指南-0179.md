# 金仓数据库生态｜Kingbase FlySync实时数据同步部署与配置实操指南

本文档旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在Linux环境下完成KFS的安装、基础配置及异构数据同步验证。KFS是基于物理日志解析技术的异构数据同步软件，独立于数据库运行、不承载业务数据存储与查询，与[KingbaseES（KES）](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)互补。通过KFS，可实现多种主流数据库及数据源之间的[实时增量同步](https://www.kingbase.com.cn/solution/details_556_751.html)，具备断点续传、高容错及可视化管控能力。

适用场景包括同城/异地灾备、平滑迁移及实时数据集成。预期结果是成功启动KFS服务，建立源端到目标端的实时同步链路，确保数据变更可实时捕获并应用。

## 1. 环境准备与前置检查

在开始安装前，需确保Linux环境满足基本要求，并完成源端数据库的配置。

<strong>系统要求</strong>：
- 操作系统：Linux平台（具体发行版及版本需参考官方兼容性列表）。
- 硬件建议：CPU、内存、磁盘IO需满足性能指标要求。

<strong>依赖项检查</strong>：
- 确认Java环境（若KFS管控平台依赖Java，需指定版本）。
- 确认源端数据库开启归档日志（Archive Log）及补充日志（Supplemental Log）。
- 网络连通性：确保KFS服务器与源/目标数据库之间端口互通。

<strong>前置检查清单</strong>：
- [ ] 源端数据库版本是否在KFS支持列表中。
- [ ] 源端已开启最小补充日志（Minimum Supplemental Logging）。
- [ ] 目标端数据库已创建同步所需账号及表空间。
- [ ] 防火墙已开放KFS相关端口（如Manager端口、Extract/Replicat端口）。

## 2. 安装部署

KFS的安装过程相对标准化，遵循解压、配置、校验、启动的流程。

<strong>步骤1：解压安装包</strong>
将安装包解压至指定目录，例如 `/opt/kfs`。
```bash
tar -zxvf kfs_linux_x64.tar.gz -C /opt/
```
<strong>预期结果</strong>：`/opt/kfs` 目录下生成完整目录结构。
<strong>验证方法</strong>：执行 `ls -l /opt/kfs` 确认目录存在。

<strong>步骤2：初始化环境变量与配置文件</strong>
在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。根据技术资料，KFS使用 `fspm` 工具进行安装管理，配置写在 `flysync.ini` 的 `[defaults]` 中，由 `fspm install` 更新 profile-script。

<strong>⚠️ 警告</strong>：不要手动 export `KFS_HOME` / `RMI_PORT` / `KUFL_PORT` 等环境变量，KFS没有这些环境变量，配置应写在 `flysync.ini` 中。

<strong>步骤3：校验与安装</strong>
使用 `fspm validate` 校验 `flysync.ini` 配置的正确性。
```bash
fspm validate
```
<strong>预期结果</strong>：校验通过，无报错信息。
<strong>验证方法</strong>：检查命令输出是否为成功提示。

执行安装命令：
```bash
fspm install
```
<strong>预期结果</strong>：KFS服务组件安装完成。

<strong>步骤4：启动服务</strong>
复制 `license.dat` 到 `install-directory` 后，启动 replicator 服务。
```bash
replicator start
```
<strong>预期结果</strong>：Replicator 服务启动。
<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看 `state: ONLINE`。

## 3. 配置异构数据同步

KFS支持异构数据源之间的实时增量数据同步，基于物理日志解析技术，通过内部统一格式的加密跟踪文件(KUFL)进行端到端传输。

<strong>步骤1：配置源端（Extract）</strong>
以MySQL源端为例，KFS支持无侵入式远程日志解析，获取增量数据。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `property=replicator.filter.replicate.do` 控制。

<strong>步骤2：配置目标端（Replicat）</strong>
配置目标端数据库连接及同步应用参数。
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

<strong>步骤3：配置高可用（HA）</strong>
若需配置高可用，需在HA包 `conf` 目录下配置 `config.properties`，仅放以下四个键：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

## 4. 验证测试

部署完成后，需验证同步链路是否正常及数据一致性。

<strong>测试1：服务健康检查</strong>
通过Web控制台查看系统运行天数、模块状态。
<strong>预期结果</strong>：所有模块绿色，无Error日志。

<strong>测试2：同步链路连通性</strong>
在源端插入/更新/删除测试数据，观察目标端是否实时同步。
<strong>验证方法</strong>：观察同步延迟时间。KFS具备高容错能力，支持同步软件故障自动恢复及恢复后的断点续传。

<strong>测试3：断点续传测试</strong>
模拟Extract进程停止，重启后观察是否从断点继续。
<strong>预期结果</strong>：同步不中断，数据无丢失。

<strong>关键验证命令</strong>：
执行 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务状态稳定。
同步状态只用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency`。

## 5. 常见问题排查

<strong>Q: Extract进程启动失败，报错“无法连接源数据库”</strong>
A: 检查源端数据库监听状态、账号权限及网络防火墙。

<strong>Q: 同步延迟高，超过预期阈值</strong>
A: 检查KUFL文件存储IO性能；检查源端数据库日志生成速度；检查目标端应用并发度。

<strong>Q: 异构同步出现数据类型不匹配错误</strong>
A: 检查映射配置中的类型转换规则；确认源端与目标端字符集设置。

<strong>Q: 监控平台显示同步成功率为0</strong>
A: 检查Replicat进程日志，确认是否因主键冲突或表结构不一致导致应用失败。

<strong>Q: 如何查看历史同步数据量？</strong>
A: 登录可视化管控平台，查看“历史/今日累计同步数据量”指标。

## 6. 最佳实践

<strong>性能优化</strong>：
- 对于大表同步，建议先进行全量搬迁，再进行增量同步。
- 合理配置Extract和Replicat的并行度，避免单线程瓶颈。

<strong>高可用配置</strong>：
- 建议Manager服务集群部署，避免单点故障。
- 配置Extract和Replicat的自动重启策略。

<strong>监控告警</strong>：
- 配置同步延迟超过阈值的告警，以便及时介入。
- 定期备份KFS元数据配置，防止配置丢失。

💡 <strong>建议</strong>：KFS提供统一的可视化管控平台，支持查看历史/今日累计同步数据量、系统运行天数、最大延迟时间及数据量、实时同步速度、同步成功率、数据量变化趋势、实时同步延迟时间TOP10等监控指标。充分利用这些监控指标，可以及时发现并解决同步过程中的潜在问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
