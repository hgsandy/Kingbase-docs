# 金仓数据库生态｜Kingbase FlySync双轨并行部署实操指南

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)企业版提供“双轨并行”解决方案，专为数据库平滑迁移与升级场景设计。该方案利用KFS的实时同步能力，在保持源端业务持续运行的同时，将增量数据实时同步至目标端，实现新旧系统并存与无缝切换。本文面向已采购KFS的DBA和运维工程师，通过标准化步骤指导如何搭建双轨并行环境，确保迁移过程的高可用性与数据一致性。

## 1. 操作目标与适用环境

双轨并行的核心目标是<strong>实现业务零中断迁移</strong>。在迁移窗口期内，源数据库继续承载生产业务，KFS作为独立于数据库运行的数据同步软件，实时捕获源端变更并投递至目标端。待目标端数据追平且一致性校验通过后，应用层切换连接至新库，随后下线旧库。

适用环境需满足以下条件：
- <strong>KFS版本</strong>：必须使用<strong>KFS企业版</strong>，该版本明确支持双轨并行解决方案及高级服务管理功能。
- <strong>数据源类型</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。
- <strong>网络要求</strong>：源端与目标端之间需保持低延迟、高带宽的网络连通性，以保障实时同步性能。

## 2. 环境准备

在部署KFS之前，需完成源端与目标端的资源检查与权限配置。

### 2.1 系统依赖检查
确保安装KFS的服务节点满足最低硬件要求。在资源受限环境（如1C2G）中，KFS的增量同步能力约为文档给出的吞吐口径/天；若涉及全量搬迁，对外标准性能指标为<strong>文档给出的全量搬迁口径</strong>。请注意，此性能指标基于标准测试环境，实际现场性能可能因硬件配置与数据复杂度而异，建议根据实际负载进行扩容规划。

### 2.2 数据库账号与权限
- <strong>源端</strong>：创建专用的同步账号（如`sync_user`），需具备读取redo/undo日志或binlog的权限，以及查询相关元数据的权限。
- <strong>目标端</strong>：创建专用的同步账号，需具备写入数据、创建表结构及执行DDL操作的权限。

⚠️ <strong>警告</strong>：同步账号不应拥有`DROP`或`TRUNCATE`等高危权限，仅授予`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`等必要权限，遵循最小权限原则。

### 2.3 前置检查清单
- 确认源端与目标端的时区设置一致，避免时间戳同步偏差。
- 检查防火墙规则，确保KFS服务端口（如管控平台8089、服务中心8090、比对服务8091）及数据库端口互通。
- 确认源端数据库已开启归档或日志模式（如Oracle的Archive Log，MySQL的Binlog）。

## 3. 安装部署

KFS的安装采用标准命令行形态，需在安装用户`$HOME`目录下进行配置。

### 3.1 解压与初始化
将安装包解压至指定目录，并在安装用户目录下创建`flysync.ini`配置文件。

```bash
# 示例：解压安装包
tar -zxvf flysync-enterprise-*.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install
```

### 3.2 配置校验与安装
使用`fspm`工具校验配置文件的语法正确性，随后执行安装。此步骤会将配置写入系统环境变量脚本中。

```bash
# 校验配置，整行不带参数
fspm validate

# 执行安装，更新profile脚本
fspm install
```

### 3.3 启动服务与状态验证
复制有效的`license.dat`到安装目录，启动Replicator服务，并验证服务状态。

```bash
# 启动服务
replicator start

# 验证服务状态，预期输出应包含 state: ONLINE
fsrepctl services
```

预期结果：执行`fsrepctl services`后，关键服务的`state`字段应显示为<strong>`ONLINE`</strong>。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志排查端口冲突或配置错误。

## 4. 配置步骤

双轨并行的核心在于配置源端捕获（Extract）与目标端应用（Replicat），并设置同步范围。

### 4.1 配置源端捕获进程
在`flysync.ini`中配置源端节点，指定数据源类型、连接信息及KUFL端口。

```ini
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
enable-heterogeneous-master=true
```

### 4.2 配置目标端应用进程
配置目标端节点，指向源端KUFL地址，并指定目标数据库连接信息。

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

### 4.3 设置同步范围与过滤
为避免全量同步带来的网络压力，需通过`property`参数指定同步范围。例如，仅同步`flysync`库下的所有表：

```ini
# 在对应节点配置中追加
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

💡 <strong>建议</strong>：在双轨并行初期，建议先同步核心业务库，待数据追平后再逐步扩大同步范围，以降低对源端数据库的性能影响。

## 5. 验证测试

双轨并行方案的高可靠性依赖于严格的验证流程，包括初始搬迁、实时同步及一致性比对。

### 5.1 初始数据搬迁验证
KFS支持通过SQL查询、Java封装或批量加载（copy/insert）进行初始数据搬迁。搬迁完成后，需比对源端与目标端的记录数。

### 5.2 实时增量同步链路验证
启动同步任务后，观察监控看板或执行以下命令检查同步延迟：

```bash
# 检查同步状态，预期 appliedLatency 应接近 0
fsrepctl status
```

预期结果：`appliedLastSeqno`应持续增长，`appliedLatency`保持在毫秒级。<strong>`state`必须稳定为`ONLINE`</strong>。

### 5.3 数据一致性比对与修复
KFS提供数据一致性比对服务（默认端口8091）。在切换前，执行全量比对任务。若发现不一致，KFS支持自动或手动修复机制，确保目标端数据与源端完全一致。

## 6. 常见问题

### Q：同步延迟高如何处理？
A：检查网络带宽及源端数据库负载。若源端为Oracle，确认归档日志生成速度是否匹配。可适当增加Extract进程数，但需评估源端CPU压力。

### Q：数据不一致如何修复？
A：利用KFS的比对服务发现差异记录。对于少量数据，可通过手动修正或重新同步特定表修复；对于大量不一致，建议暂停同步，重新执行初始搬迁并校验。

### Q：应用切换时的数据丢失风险如何规避？
A：在应用切换前，确保同步链路延迟为0且无积压。切换瞬间，源端停止写入或进入只读模式，KFS完成最后几秒的数据投递，确认`appliedLatency`归零后，再切换应用连接。

### Q：异构数据类型转换失败怎么办？
A：KFS支持丰富的数据类型映射。若转换失败，检查`flysync.ini`中的类型映射配置，或参考KFS兼容性文档调整目标端字段类型。

### Q：如何监控双轨并行状态？
A：通过KFS可视化管控平台（默认端口8089）实时监控同步拓扑、延迟、吞吐量及错误日志。关键指标包括`state: ONLINE`及`appliedLatency`。

## 7. 最佳实践

- <strong>性能调优</strong>：根据数据量调整`repl_auto_recovery_max_attempts`（默认30）等恢复参数，避免频繁重试占用资源。
- <strong>迁移窗口期管理</strong>：双轨并行期间，源端业务不受影响，但需监控KFS进程的资源占用，避免与业务争抢CPU/IO。
- <strong>回滚方案</strong>：在切换前保留源端完整备份。若切换失败，应用层可直接切回源端连接，因为源端业务全程未中断。

💡 <strong>建议</strong>：在生产环境执行大规模切换前，务必在测试环境进行<strong>全链路演练</strong>，包括模拟网络抖动和服务重启，验证KFS的断点续传与HA切换能力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
