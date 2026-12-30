# 金仓数据库生态｜Kingbase FlySync异构实时数据集成部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/42cdeec4-b32f-4bba-b8c5-6550c660b331.webp)

本文档旨在为DBA和运维工程师提供一套标准化的部署流程，帮助读者从零搭建并验证电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的同步链路。KFS是基于增量日志解析技术的异构数据同步产品，支持从多种主流关系型数据库、开源数据库及云数据库等源端到KingbaseES、国产数据库、Kafka等多种目标端的实时同步。通过本指南，您将掌握环境准备、安装部署、关键参数配置及验证方法，确保实现低延迟（最小50ms）、高容错及高吞吐（单源日增≤5TB）的数据集成目标。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次实操的目标是完成KFS在异构环境下的基础部署，建立稳定的数据同步链路。KFS的核心价值在于实现异构数据源之间大规模增量数据的任意方向流转和实时同步，支持端到端的事务级数据完整性。

### 1.2 系统与环境要求
在开始部署前，请确保服务器满足以下基础要求：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS、Ubuntu、KylinOS等）。
- <strong>资源规划</strong>：KFS同步进程对源系统的CPU占用率通常控制在5%以内。对于高吞吐场景（如日增归档量接近5TB上限），建议预留充足的I/O带宽和内存资源。
- <strong>网络连通性</strong>：确保KFS服务端与源数据库、目标数据库之间的网络互通，特别是需要同步的数据库端口及KFS内部组件端口（如RMI端口、KUFL端口等）已开放。

### 1.3 前置检查清单
- [ ] 确认源数据库已开启归档日志（Archive Log）或Binlog，并具备读取权限。
- [ ] 确认目标数据库已创建同步专用用户，并授予必要的DDL/DML权限。
- [ ] 规划KFS各组件端口，避免与系统其他服务冲突。
- [ ] 准备License文件（license.dat）。

## 2. 安装部署

### 2.1 获取安装包与环境检查
从官方渠道获取Kingbase FlySync安装包，解压至指定目录。检查Java环境是否满足要求，并创建专用的安装用户（如`kfs_user`）。

### 2.2 安装KFS软件
在安装用户主目录下编写`flysync.ini`配置文件。该文件是KFS的核心配置，需包含[defaults]及各个同步链路（如[mysql_master]、[kes_slave]）的详细参数。

⚠️ <strong>警告</strong>：配置文件中的路径、端口及密码需严格核对，错误配置可能导致服务启动失败或数据同步异常。

配置完成后，执行以下命令进行校验和安装：

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 执行安装，生成服务脚本
fspm install
```

<strong>预期结果</strong>：`fspm validate` 输出校验通过信息；`fspm install` 成功生成服务脚本并注册系统服务。

### 2.3 关键组件启动
安装完成后，需复制License文件至安装目录，并启动同步服务。

```bash
# 1. 复制License
cp license.dat /opt/kfs/install/

# 2. 启动同步服务
replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志排查原因。

## 3. 配置步骤

### 3.1 源端数据库配置（以Oracle/MySQL为例）
源端配置主要涉及日志解析权限及网络连通性。
- <strong>Oracle</strong>：需开启最小附加日志（Minimal Supplemental Logging）。
- <strong>MySQL</strong>：需开启Binlog，并设置 `server_id`。

### 3.2 目标端数据库配置
目标端需确保数据库字符集与源端兼容，或配置KFS进行字符集转换。创建同步用户并授权。

### 3.3 KFS同步链路配置（Extract & Replicator）
在`flysync.ini`中定义同步拓扑。例如，配置一个从MySQL源端到KingbaseES目标端的链路：

```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
# HA相关配置需根据实际集群节点填写
repl_ha_cluster_mode=true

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
# 指定同步范围，此处示例为同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：配置文件语法正确，KFS能识别源端日志位置。

### 3.4 异构同步特殊参数处理
针对异构数据库（如Oracle到MySQL），需特别注意字符集和类型映射。
- <strong>乱码处理</strong>：在配置中启用 `enable-heterogeneous-master=true` 可有效避免异构解析过程中的乱码问题。
- <strong>ServerID冲突</strong>：确保源端MySQL的 `serverId` 全局唯一，避免与其他同步工具冲突。

💡 <strong>建议</strong>：在生产环境中，建议通过 `property=replicator.filter.replicate.do` 精确指定需要同步的表或库，避免全库同步带来的性能损耗和数据冗余。

## 4. 验证测试

### 4.1 服务状态验证
启动服务后，立即检查服务状态。

```bash
fsrepctl services
```

<strong>预期结果</strong>：所有配置的服务状态均为 `state: ONLINE`。

### 4.2 同步链路连通性测试
在源端插入测试数据，观察目标端是否实时出现。

<strong>验证方法</strong>：
1. 在源库执行 `INSERT INTO test_table VALUES (1, 'test');`
2. 观察目标库 `test_table` 是否在数秒内出现该记录。
3. 检查 `replicator-user.log` 或 `fsrepsvc.log`，确认无报错且 `appliedLastSeqno` 持续增长。

### 4.3 数据一致性验证
对于关键业务，建议使用KFS内置的一致性校验工具或第三方工具进行全量数据比对，确保源端与目标端数据完全一致。

## 5. 常见问题

### 5.1 同步延迟高或进程挂起
<strong>Q: 同步延迟高或进程挂起怎么办？</strong>
A: 首先检查网络带宽和源库性能。若源库CPU占用超过5%，可能导致解析延迟。其次，检查 `fsrepsvc.log` 是否有锁等待或超时错误。KFS支持自动恢复，若进程挂起，可尝试重启服务，KFS会从断点续传。

### 5.2 异构数据解析乱码或类型不匹配
<strong>Q: Oracle到MySQL同步出现乱码？</strong>
A: 确保在`flysync.ini`中配置了 `enable-heterogeneous-master=true`。同时，检查目标库字符集是否支持源库字符集，必要时在KFS中进行字符集转换配置。

### 5.3 端口冲突或服务启动失败
<strong>Q: 启动时报端口占用错误？</strong>
A: 检查`flysync.ini`中配置的RMI端口（默认11000）、KUFL端口（默认3112等）及管控平台端口（默认8089）是否被占用。修改配置中的端口号，并确保防火墙已开放新端口。

### 5.4 断点续传机制触发条件
<strong>Q: 服务重启后如何保证数据不丢失？</strong>
A: KFS支持断点续传。当同步进程意外终止或数据库重启后，重新启动服务，KFS会自动从上次提交的最后序列号（Seqno）处继续同步，确保数据完整性。

### 5.5 源库日志清理导致同步中断
<strong>Q: 源库归档日志被清理后同步中断？</strong>
A: 若源库归档日志或Binlog被清理，而KFS尚未同步该部分数据，将导致同步中断。需重新进行全量同步。建议设置合理的日志保留策略，或配置KFS的自动恢复参数（如 `repl_auto_recovery_max_attempts`）以应对短暂的网络抖动。

## 6. 最佳实践

### 6.1 拓扑结构选择建议
KFS支持一对一、一对多、多对一及级联等多种拓扑结构。
- <strong>一对多</strong>：适用于数据分发场景，如从核心库同步到多个分析库。
- <strong>级联</strong>：适用于跨地域同步，减少源库压力，但需注意延迟累积。
建议根据业务场景选择最简拓扑，避免过度复杂的链式同步。

### 6.2 性能调优建议
- <strong>多线程并行</strong>：KFS支持多线程并行解析与入库，对于大表同步，建议启用多线程配置以提升吞吐量。
- <strong>小事务合并</strong>：启用小事务合并入库功能，减少目标库的I/O压力。
- <strong>压缩传输</strong>：在网络带宽受限的场景下，启用数据传输压缩，平衡CPU与带宽资源。

💡 <strong>建议</strong>：对于高并发写入场景，建议先在测试环境进行压测，根据实际延迟和CPU占用情况调整并行线程数和事务合并阈值，以达到最佳性能平衡。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
