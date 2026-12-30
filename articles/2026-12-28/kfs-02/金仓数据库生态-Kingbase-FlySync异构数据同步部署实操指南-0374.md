# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

![文章示意图](https://ewidget.top/media/569d628c43a47745e4d4e655.png)

本文档旨在为已采购电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份[从环境准备](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)、安装部署到配置验证的完整实操指南。KFS是一款面向异构数据平台的实时、增量数据同步工具，支持物理日志解析、断点续传、数据一致性比对及多种同步拓扑结构。通过本文档，您可以快速跑通同步链路，确保数据不丢失、状态可监控、流转数据量可统计、数据一致性可保障。

## 1. 操作目标

### 1.1 适用场景与目标
KFS主要应用于同城/异地容灾、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设、应用上云迁移及数据库负载均衡等场景。其核心目标是实现异构数据平台间任意方向按需流转，提供实时数据复制能力和数据初始搬迁能力。

### 1.2 前置知识要求
- 熟悉Linux操作系统的基本命令及用户权限管理。
- 了解源端数据库（如多种主流关系型数据库、开源数据库等）的基础架构及日志归档机制。
- 具备基本的网络配置知识，确保源端与目标端之间的网络连通性。

## 2. 环境准备

### 2.1 硬件与操作系统兼容性检查
KFS支持集中部署（与数据库同机）和分离部署。在部署前，请确认服务器满足以下兼容性要求：
- <strong>操作系统</strong>：支持中标麒麟、银河麒麟及其他主流Linux发行版。
- <strong>硬件平台</strong>：支持X86、龙芯、飞腾、鲲鹏等多种架构。

### 2.2 源数据库前置配置
KFS基于数据库物理日志解析技术实现增量同步。以金仓数据库为例，需根据版本开启相应日志：
- <strong>金仓数据库 V7</strong>：需开启归档日志（Archive Log），并确保归档目录可被KFS读取。
- <strong>金仓数据库 V8</strong>：需开启Xlog日志，并配置适当的保留策略，确保KFS能够解析到所需的日志片段。

> 💡 <strong>建议</strong>：源端数据库的日志保留策略应与KFS的同步延迟相匹配，避免因日志被清理而导致同步中断。

### 2.3 依赖项与端口规划
在规划网络时，需预留以下端口供KFS使用：
- <strong>管控平台</strong>：默认HTTP端口为 <strong>8089</strong>。
- <strong>服务中心</strong>：默认端口为 <strong>8090</strong>。
- <strong>比对服务</strong>：默认端口为 <strong>8091</strong>。
- <strong>RMI/JMX</strong>：默认端口为 <strong>11000/11001</strong>。
- <strong>KUFL</strong>：默认端口为 <strong>3112</strong>（示例值，实际根据配置调整）。

> ⚠️ <strong>警告</strong>：请确保防火墙已开放上述端口，且端口未被其他服务占用。具体端口配置需参考实际部署环境的规划，避免冲突。

## 3. 安装部署

### 3.1 安装包获取与解压
从官方渠道获取KFS安装包，并在目标服务器上解压。解压后的目录结构将包含配置文件、可执行文件及依赖库。

### 3.2 初始化 KFS 环境
1. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
2. 根据实际环境填写源端（Source）和目标端（Target）的连接信息及同步参数。
3. 使用 `fspm validate` 命令校验配置文件语法是否正确。该命令仅校验 `flysync.ini`，不带其他参数。

```bash
# 示例：校验配置
fspm validate
```

4. 执行安装命令，将KFS安装至指定目录。

```bash
# 示例：执行安装
fspm install
```

5. 将 `license.dat` 文件复制到安装目录的 `license` 文件夹下。

### 3.3 验证安装状态
启动KFS服务，并检查服务状态。

```bash
# 启动服务
replicator start

# 检查服务状态
fsrepctl services
```

预期结果：服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 以排查原因。

## 4. 配置步骤

### 4.1 源端连接器配置（Source）
在 `flysync.ini` 中配置源端数据库连接信息。以MySQL为例，需指定 `datasource-type` 及连接参数。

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
```

### 4.2 目标端连接器配置（Target）
配置目标端数据库连接信息。以金仓数据库为例：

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

### 4.3 同步任务配置（Replicator）
通过 `property=replicator.filter.replicate.do` 参数指定同步范围，例如 `flysync.*` 表示同步 `flysync` 模式下的所有对象。

- <strong>数据转换</strong>：支持模式名、表名大小写转换及映射，支持列名映射。
- <strong>过滤规则</strong>：支持过滤特定表、列，或基于对象类型/名称过滤DDL。
- <strong>高级特性</strong>：支持大事务分片、长事务、隐藏列同步、添加标记列等。

> 💡 <strong>建议</strong>：在生产环境中，建议先配置少量表进行同步测试，确认数据一致后再扩展同步范围，以降低风险。

## 5. 验证测试

### 5.1 进程状态检查
使用 `fsrepctl` 命令检查同步进程状态。

```bash
fsrepctl -service replicator status
```

预期结果：状态应为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平（如企业版测试环境下最小延迟可达50ms）。

### 5.2 数据同步链路验证
在源端插入测试数据，观察目标端是否实时出现。同时，监控KFS管控平台（端口8089）上的同步流量统计，确认数据流转正常。

### 5.3 数据一致性比对
KFS支持数据一致性比对和修复功能。在同步稳定后，可运行比对任务，检查源端与目标端的数据差异。若发现不一致，可利用KFS提供的修复工具进行修复。

## 6. 常见问题

### Q：源端日志解析失败怎么办？
A：检查源端数据库的日志归档/Xlog是否已正确生成，并确认KFS配置中的日志目录路径是否正确。查看 `fsrepsvc.log` 中的错误信息，确认是否有权限问题或日志格式不匹配。

### Q：同步延迟过高如何处理？
A：检查网络带宽及源端数据库性能。KFS支持多线程并行解析和入库，可适当调整线程数。同时，确保小事务合并入库功能已启用，以减少I/O开销。

### Q：异构类型转换错误如何解决？
A：检查源端与目标端的数据类型映射配置。KFS支持多种数据类型转换，若遇到不支持的类型，需手动配置转换规则或调整源端表结构。

### Q：断点续传触发异常怎么办？
A：KFS支持断点续传，包括数据库重启、主备切换后的续传。若触发异常，请检查网络稳定性及KFS进程状态。确保在故障恢复后，KFS能正确读取断点位置并继续同步。

### Q：管控平台无法连接？
A：检查防火墙是否开放了管控平台端口（默认8089）。确认KFS服务已正常启动，且 `flysync.ini` 中的配置无误。

## 7. 最佳实践

### 7.1 性能调优建议
- <strong>多线程并行</strong>：启用多线程并行解析和入库，提升同步吞吐量。
- <strong>数据压缩</strong>：启用同步数据传输压缩及KUFL中间文件存储/传输压缩，减少网络带宽占用。
- <strong>资源配额</strong>：合理设置资源配额，避免KFS进程占用过多源端系统资源（建议CPU占用率在5%以内）。

### 7.2 高可用与容灾配置
KFS支持多种同步拓扑结构（一对一、一对多、多对一、级联等）。在容灾场景中，建议配置主备同步链路，并利用KFS的高容错能力，确保在主备切换或软件故障后能自动续传，保证数据不丢失。

> 💡 <strong>建议</strong>：定期执行数据一致性比对，及时发现并修复潜在的数据不一致问题，确保容灾环境的数据有效性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
