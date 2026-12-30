# 金仓数据库生态｜Kingbase FlySync部署指南：异构数据同步实操：环境准备与前置检查

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4dcbe6b3-f895-40d3-a9f4-df68667389cc.webp)

本文档旨在为已采购<strong>[电科金仓](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师提供一套标准化的部署与验证指南。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门用于解决异构数据平台间的实时、增量数据同步问题。

<strong>操作目标</strong>：通过本指南，您将掌握KFS的基础安装流程、核心配置逻辑及链路验证方法，确保在多种主流数据库及数据源间实现数据不丢失、状态可监控、流转数据量可统计、同步结果可校验。

<strong>适用环境</strong>：
- 已安装多种主流数据库（如关系型数据库、开源数据库、云数据库等）的生产或测试环境。
- 具备Linux操作系统权限，且网络连通性良好的服务器。
- 已获取KFS安装包及有效的License文件。

## 1. 环境准备与前置检查

在开始安装前，请确保目标服务器满足以下基础条件。KFS通过解析数据库物理日志实现CDC（变更数据捕获），其同步进程对源系统CPU占用率通常控制在<strong>5%以内</strong>，但需预留足够的I/O带宽以应对高并发同步场景。

### 1.1 系统资源基线
- <strong>CPU/内存</strong>：建议至少2核4G起步，具体取决于同步数据量。若涉及大规模同步，需根据数据源日增归档量评估资源，极限同步性能支持单个数据源日增归档量≤5TB。
- <strong>磁盘空间</strong>：需预留足够空间存放日志文件及断点续传的中间状态文件。
- <strong>JDK依赖</strong>：确保系统已安装兼容版本的JDK（通常为JDK 8或更高），并配置好`JAVA_HOME`环境变量。

### 1.2 网络与端口检查
KFS由管控平台、服务中心、比对服务等多个组件构成，需确保防火墙放行以下关键端口（具体端口以实际配置为准）：
- <strong>RMI/JMX端口</strong>：用于组件间通信。
- <strong>KUFL端口</strong>：用于加密跟踪文件传输。
- <strong>管控端口</strong>：Web管控平台访问端口。

⚠️ <strong>警告</strong>：请勿随意修改端口后未更新防火墙规则，否则会导致管控平台无法连接服务节点，或节点间心跳检测失败。

### 1.3 数据库权限准备
在源端和目标端数据库上，需创建专用的同步用户，并授予其读取物理日志及特定系统视图的权限。

## 2. 安装部署流程

KFS的安装采用命令行工具`fspm`进行统一管理。请确保以非root用户执行以下操作，并将安装目录写入配置文件中。

### 2.1 解压与初始化
将安装包解压至指定目录，并在安装用户目录下创建或编辑`flysync.ini`配置文件。配置文件需包含各服务段的详细参数。

```bash
# 示例：解压安装包
tar -zxvf KingbaseFlySync-linux-x64.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/
```

### 2.2 配置文件编写
在`flysync.ini`中，必须正确配置`[defaults]`及数据源段。
- <strong>defaults段</strong>：配置`install-directory`、`rmi-port`、`profile-script`路径。
- <strong>数据源段</strong>：配置`role`（master/slave）、地址、`kufl-port`、`replication-host/port/user/password`以及`datasource-type`。

<strong>关键配置项说明</strong>：
- `enable-heterogeneous-master=true`：开启异构主库支持。
- `property=replicator.filter.replicate.do`：用于控制同步范围，如指定特定模式或表。
- `repl_auto_recovery_*`：配置自动恢复参数，默认最大尝试次数30次，间隔60秒。

### 2.3 执行安装与启动
使用`fspm`工具进行校验、安装并启动服务。

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 执行安装（此步骤会更新profile-script）
fspm install

# 3. 复制License文件到安装目录
cp license.dat /opt/kfs/install/

# 4. 启动Replicator服务
replicator start
```

<strong>预期结果</strong>：
- `fspm validate`输出校验通过。
- `replicator start`执行后无报错。
- 执行`fsrepctl services`或`fsrepctl -service <服务名> status`，应看到状态为`state: ONLINE`。

⚠️ <strong>警告</strong>：若`fspm install`失败，请检查配置文件中路径是否存在权限问题，或`profile-script`指向的文件是否可写。

## 3. 配置同步任务

KFS支持双向同步及按需定制同步。配置的核心在于定义源端与目标端的映射关系及过滤规则。

### 3.1 数据源连接配置
在`flysync.ini`的对应段中，填写源数据库的连接信息。
- `datasource-type`：指定数据库类型。
- `replication-host/port`：源数据库的实际IP和端口。
- `replication-user/password`：同步专用账号。

### 3.2 同步范围与过滤
通过`property`参数精细控制同步对象。
- <strong>指定模式/表</strong>：使用`property=replicator.filter.replicate.do=flysync.*`或正则表达式指定特定表。
svc-extractor-filters=replicate
- <strong>字段级过滤</strong>：若需过滤特定字段，需在过滤规则中配置相应策略。

### 3.3 高可用（HA）配置（可选）
若部署HA集群，需在`flysync.ini`和`config.properties`中同步配置集群信息。
- `repl_ha_local_cluster_group_id`：本地集群组ID。
- `repl_ha_master_cluster_group_id`：主集群组ID。
- `nodeId`与`nodeLists`：在`config.properties`中配置节点列表，确保源端和目标端集群成员集合完全一致，不得混列。

💡 <strong>建议</strong>：HA集群至少需要2台机器加1个虚拟节点（端口写-1，仅参与仲裁）。未达到半数节点在线时，HA不会进行选主切换，请确保网络稳定。

## 4. 验证测试与监控

部署完成后，必须通过以下步骤验证同步链路的正确性。

### 4.1 服务状态验证
执行以下命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：所有核心服务（Extractor, Dumper, Replicator）状态应为`state: ONLINE`。若出现`ERROR`，请检查日志文件`fsrepsvc.log`。

### 4.2 链路连通性测试
在源端插入一条测试数据，观察目标端是否同步更新。
- <strong>源端操作</strong>：`INSERT INTO test_table VALUES (1, 'test');`
- <strong>目标端验证</strong>：查询`test_table`，应能立即或极短时间内看到该记录。

### 4.3 数据一致性校验
KFS内置校验工具，可用于定期比对源端与目标端数据一致性。
- 执行校验任务后，查看校验报告，确保<strong>数据不丢失、状态可监控、同步结果可校验</strong>。
- 关注`appliedLastSeqno`的增长与`appliedLatency`（延迟），企业版最小延迟可低至50ms。

### 4.4 断点续传验证
模拟数据库重启或网络中断场景：
1. 停止源数据库或断开网络。
2. 观察KFS服务状态，应保持`ONLINE`或自动恢复。
3. 恢复源数据库，KFS应自动从断点处继续同步，无需重新全量初始化。

## 5. 常见问题（FAQ）

### Q: KFS支持哪些异构数据源之间的同步？
A: KFS支持广泛的异构数据源，包括Oracle、MySQL、MariaDB、SQL Server、多种主流数据库、国产数据库、DB2、Kafka、Greenplum、PostgreSQL等。具体兼容性建议联系厂商确认。

### Q: 同步过程中如果数据库重启或网络中断，数据会丢失吗？
A: 不会。KFS支持断点续传，支持数据库重启、主备集群切换后的断点续传，以及同步软件故障自动恢复，保证数据不丢失。

### Q: KFS对源数据库的性能影响有多大？
A: KFS通过物理日志解析技术实现同步，同步进程对源系统CPU占用率在5%以内，性能开销较低。

### Q: 如何实现只同步特定的表或字段？
A: KFS支持按需定制同步，可以指定模式、表、字段，并支持正则表达式过滤，实现精细化的数据同步控制。

### Q: 如何验证同步链路是否正常工作？
A: 可以通过监控同步状态（`state: ONLINE`）、检查同步结果校验报告、以及在源端插入测试数据观察目标端是否同步更新来验证。

## 6. 最佳实践

### 6.1 性能调优
- <strong>并行度设置</strong>：根据服务器CPU核心数调整Extractor和Replicator的并行度，避免单点瓶颈。
- <strong>缓冲区优化</strong>：适当增大传输缓冲区大小，提升大流量同步效率。

### 6.2 高可用部署
- 采用多节点HA架构，确保单点故障不影响同步链路。
- 虚拟节点仅参与仲裁，不承载同步任务，提升选主效率。

### 6.3 监控与告警
- 配置对`state: OFFLINE`或`ERROR`状态的实时监控告警。
- 定期检查`failure_record_file.log`，排查同步失败记录。

💡 <strong>建议</strong>：定期执行数据一致性校验，特别是对于关键业务数据，确保源端与目标端的最终一致性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
