# 金仓数据库生态｜Kingbase FlySync双轨并行部署：平滑迁移与无感回退实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/768615f4-17d6-42e1-812d-3eef66473016.webp)

本文档旨在指导运维工程师在国产软硬件平台替换过程中，利用<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>构建“双轨并行”架构。通过全量与增量同步机制，实现原业务系统与国产平台系统的平滑过渡，并具备在故障发生时实现业务无感回退且数据零丢失的能力。

## 1. 操作目标

### 1.1 场景定义：什么是双轨并行？

双轨并行是指在系统升级、迁移或维护期间，同时运行原业务系统（源端）与新国产平台系统（目标端）的运行模式。KFS在此场景中扮演核心数据同步引擎，通过建立异构数据容灾链路，确保两端数据的一致性。

<strong>核心目标</strong>：
- <strong>平滑过渡</strong>：业务逐步从旧系统迁移至新系统，降低单点切换风险。
- <strong>风险抵御</strong>：若新系统出现严重故障，可立即切回旧系统，实现“后悔药”机制，确保业务连续性与数据完整性。

### 1.2 适用环境：系统升级与国产替代过渡期

本指南适用于以下环境：
- <strong>源端</strong>：多种主流关系型数据库及数据源（如Oracle、MySQL等）。
- <strong>目标端</strong>：金仓数据库KingbaseES（KES）或其他国产数据库。
- <strong>网络环境</strong>：源端与目标端之间网络互通，延迟在可控范围内。

## 2. 环境准备

### 2.1 前置检查清单：源端与目标端一致性校验

在部署KFS前，需确保源端与目标端的元数据一致性，避免同步过程中出现对象冲突。

<strong>操作步骤</strong>：
1. 检查源端与目标端的字符集是否兼容。
2. 确认目标端表结构已创建，或配置KFS自动建表功能。
3. 验证源端数据库是否开启归档日志（如Oracle需开启Archive Log，MySQL需开启Binlog）。

<strong>预期结果</strong>：
源端日志开启正常，目标端表结构与源端一致或为空。

### 2.2 依赖项：网络连通性与账号权限配置

<strong>操作步骤</strong>：
1. 确保源端与目标端之间的网络端口（如RMI端口、KUFL端口）已开通防火墙策略。
2. 创建同步专用账号，赋予读取源端日志/归档及写入目标端的权限。

<strong>⚠️ 警告</strong>：
同步账号权限不宜过大，遵循最小权限原则，避免生产数据泄露风险。

<strong>验证方法</strong>：
使用`telnet <源端IP> <端口>`或`nc -zv <源端IP> <端口>`测试网络连通性。

## 3. 安装部署

### 3.1 源端捕获进程部署

<strong>操作步骤</strong>：
1. 解压KFS安装包至安装目录。
2. 在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件，定义源端捕获进程参数。
3. 执行 `fspm validate` 校验配置文件的语法正确性。
4. 执行 `fspm install` 安装服务。
5. 复制 `license.dat` 到安装目录。
6. 启动服务：`replicator start`。

<strong>预期结果</strong>：
源端捕获进程启动成功，开始读取源端日志。

### 3.2 目标端投递与应用进程部署

<strong>操作步骤</strong>：
1. 在目标端服务器解压安装包。
2. 编写 `flysync.ini`，定义目标端投递进程参数，指向源端地址。
3. 执行 `fspm validate` 和 `fspm install`。
4. 复制 `license.dat` 到安装目录。
5. 启动服务：`replicator start`。

<strong>预期结果</strong>：
目标端投递进程启动成功，开始接收并应用源端数据变更。

### 3.3 预期结果验证

<strong>操作步骤</strong>：
1. 执行命令 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
2. 检查输出状态。

<strong>预期结果</strong>：
服务状态显示为 `state: ONLINE`，表示同步链路已建立。

## 4. 配置步骤

### 4.1 关键配置文件参数说明

KFS的配置核心在于 `flysync.ini`，需根据实际环境修改以下关键参数：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA相关配置，若无双机热备可忽略或按实际集群配置
repl_ha_cluster_mode=true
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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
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

<strong>关键参数说明</strong>：
- `repl_auto_recovery_max_attempts`：默认值为30，表示最大重试次数。
- `repl_auto_recovery_delay_interval`：默认60s，表示重试间隔。
- `repl_auto_recovery_reset_interval`：默认300s，表示重置间隔。
- <strong>注意</strong>：上述恢复参数为默认值，若需调整，请根据实际网络状况配置，但需标注为示例值。

### 4.2 数据一致性校验配置

为确保双轨并行期间数据一致性，需配置同步过滤规则。

<strong>操作步骤</strong>：
1. 在 `flysync.ini` 中配置 `property=replicator.filter.replicate.do`，指定需要同步的对象范围（如 `flysync.*` 表示所有对象，或指定具体表名）。
2. 若需排除特定表，可使用 `property=replicator.filter.replicate.drop`。

<strong>预期结果</strong>：
仅指定对象被同步，其他对象不受影响。

## 5. 验证测试

### 5.1 全量同步完成验证

<strong>操作步骤</strong>：
1. 启动全量同步任务。
2. 观察目标端数据量是否与源端一致。

<strong>验证方法</strong>：
执行SQL查询源端和目标端的记录数，对比是否一致。

### 5.2 增量同步延迟监控

<strong>操作步骤</strong>：
1. 在源端进行少量数据更新操作。
2. 在目标端查询数据是否实时更新。

<strong>验证方法</strong>：
使用 `fsrepctl` 命令查看 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在可接受范围内。

### 5.3 双轨切换演练（无感回退测试）

<strong>操作步骤</strong>：
1. 模拟新系统故障场景。
2. 将业务流量切回源端旧系统。
3. 验证旧系统数据是否完整，无丢失。

<strong>预期结果</strong>：
业务无感切换，数据零丢失，实现“后悔药”机制。

## 6. 常见问题

### Q：双轨并行期间，源端业务写入与新系统读取如何保证数据最终一致性？
A：KFS通过全量同步初始化数据，随后通过增量同步（CDC）捕获源端日志变更并实时投递至目标端。在双轨并行期间，源端作为唯一写入点，目标端只读，确保数据最终一致性。

### Q：执行“无感回退”操作时，是否需要停止源端业务？回退耗时如何评估？
A：无需停止源端业务。回退操作主要是将应用连接指向源端旧系统。回退耗时取决于应用重连时间和数据一致性校验时间，通常秒级完成。

### Q：KFS双轨同步对源数据库CPU和IO资源的影响有多大？是否有官方性能指标参考？
A：KFS通过读取源端日志（如Binlog、Archive Log）进行同步，对源库资源影响较小。具体影响取决于同步速率和源库负载，建议在生产环境压测后确定最佳同步速率。

### Q：如果在双轨期间发现目标端数据错误，是直接覆盖还是追加日志？如何配置？
A：KFS默认采用追加日志方式，确保数据不丢失。若需覆盖，需配置相应的过滤规则或手动处理，但需谨慎操作以避免数据不一致。

### Q：双轨并行架构中，如何监控同步延迟并设置告警阈值？
A：通过 `fsrepctl` 监控 `appliedLatency` 指标。建议设置告警阈值（如超过5秒），当延迟超过阈值时触发告警，以便及时处理。

## 7. 最佳实践

### 7.1 迁移窗口期的性能优化建议

- <strong>分批同步</strong>：对于大表，建议分批同步，避免一次性同步造成源库压力过大。
- <strong>监控资源</strong>：实时监控源库和KFS服务的CPU、内存、IO使用率，确保同步过程不影响业务性能。

### 7.2 回退策略与数据保护规范

- <strong>定期校验</strong>：在双轨并行期间，定期校验源端与目标端的数据一致性。
- <strong>备份策略</strong>：在切换前，对源端和目标端数据进行全量备份，确保回退时有据可查。
- <strong>灰度切换</strong>：建议先切换少量非核心业务进行验证，确认无误后再全量切换。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
