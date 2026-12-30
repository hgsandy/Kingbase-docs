# 金仓数据库生态｜Kingbase FlySync同步MongoDB：V5/V6实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d1ec3c45-03df-4063-9ec0-b4c31370b4bc.webp)

本文档旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，在V5和V6版本环境下，完成从MongoDB到KingbaseES（KES）或其他目标库的数据同步配置。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过实时捕获源端变更并传输至目标端，实现异构数据源的集成。

本指南基于KFS企业版支持MongoDB同步的POC（概念验证）结论编写。由于POC阶段在复杂DDL同步及特定数据类型映射上可能存在限制，<strong>生产环境使用前建议进行充分的POC测试以验证具体兼容性</strong>。操作将涵盖环境准备、安装部署、核心配置、链路验证及常见问题排查，确保读者能够“跟着做就能跑通”。

## 1. 操作目标

### 1.1 本文档适用范围
本文档适用于使用KFS V5或V6版本的用户。核心场景为将MongoDB作为源数据源，通过KFS实现数据的实时同步。由于证据表明该功能处于POC阶段，<strong>用户需重点关注MongoDB版本兼容性、数据类型映射规则以及基于日志解析的CDC实现方式</strong>。对于复杂的数据结构变更或特殊数据类型，建议先在小规模环境中验证。

### 1.2 预期达成效果
完成配置后，用户应能实现MongoDB至目标库（如KingbaseES）的数据同步链路搭建。预期达成以下效果：
- <strong>链路连通</strong>：KFS能成功连接MongoDB源端及目标端数据库。
- <strong>数据同步</strong>：源端产生的数据变更（新增、更新、删除）能实时或近实时同步至目标端。
- <strong>状态监控</strong>：通过KFS管控平台或命令行工具，能清晰查看同步任务状态（ONLINE/OFFLINE/ERROR）及延迟情况。

## 2. 环境准备

### 2.1 系统与环境要求
KFS服务端对操作系统无特殊强制要求，通常支持主流Linux发行版。确保服务器间网络互通，且防火墙已放行KFS所需端口（如RMI端口11000、管控平台端口8089等）。

MongoDB源端需满足以下条件：
- <strong>开启Oplog</strong>：MongoDB必须开启Oplog（操作日志），这是KFS进行增量同步（CDC）的基础。
- <strong>账号权限</strong>：同步账号需具备读取Oplog及源库数据的权限。
- <strong>版本兼容</strong>：由于证据仅指明V5/V6版本支持MongoDB同步，具体支持的MongoDB小版本范围需结合官方兼容性列表确认，建议优先测试主流稳定版本。

### 2.2 前置检查清单
在开始安装前，请执行以下检查：
1. 确认KFS安装包版本为V5或V6。
2. 确认MongoDB源端Oplog已开启且保留时间足够长，避免同步延迟导致断点续传失败。
3. 确认目标端数据库（如KingbaseES）已创建好对应的数据库及表结构（若支持DDL同步则无需手动建表，但POC阶段建议先验证DDL同步能力）。
4. 检查源端与目标端之间的网络延迟，确保在可接受范围内（通常建议<10ms）。

## 3. 安装部署

### 3.1 KFS服务端安装
遵循标准安装链路，以root或专用安装用户执行：

1. <strong>解压安装包</strong>
   将KFS安装包解压至指定目录。

2. <strong>编写配置文件</strong>
   在安装用户 `$HOME` 目录下创建 `flysync.ini`。对于MongoDB源端配置，需明确指定 `datasource-type` 为 `mongodb`（注：具体类型名需参考V5/V6版本文档，若文档未明确，通常需参照KFS支持矩阵中的类别定义）。

   ⚠️ <strong>警告</strong>：配置文件中的密码等敏感信息建议使用占位符或加密存储，避免明文硬编码。

3. <strong>校验与安装</strong>
   执行 `fspm validate` 校验配置文件语法。校验通过后，执行 `fspm install` 安装服务。

4. <strong>启动服务</strong>
   复制 `license.dat` 到安装目录，执行 `replicator start` 启动同步服务。

### 3.2 源端（MongoDB）与目标端准备
- <strong>源端</strong>：确保MongoDB服务运行正常，同步账号可远程连接。
- <strong>目标端</strong>：若使用KingbaseES作为目标，确保KES服务运行正常，且已创建好用于接收数据的数据库。

## 4. 配置步骤

### 4.1 创建同步任务源端配置
在 `flysync.ini` 中配置源端（MongoDB）信息。关键配置项包括：
- `datasource-type`：标识数据源类型。
- `replication-host` 和 `replication-port`：MongoDB的连接地址和端口。
- `replication-user` 和 `replication-password`：同步账号凭证。

由于KFS对MongoDB的支持处于POC阶段，<strong>建议先使用最小数据集进行连通性测试</strong>，确认基础CDC功能正常后再扩大范围。

### 4.2 创建同步任务目标端配置
配置目标端（如KingbaseES）信息：
- `datasource-type`：标识为目标数据库类型。
- `replication-host`、`replication-port`、`replication-user` 等参数需与目标库实际配置一致。

### 4.3 定义映射与过滤规则
- <strong>数据映射</strong>：KFS会自动处理大部分标准数据类型映射。对于MongoDB特有的数据类型（如ObjectId、Date），若出现转换异常，需在配置中指定映射规则或手动调整目标表结构。
- <strong>过滤规则</strong>：通过 `property=replicator.filter.replicate.do` 等参数配置需要同步的集合（Collection）或数据库，避免同步无关数据。

💡 <strong>建议</strong>：在POC阶段，建议先同步单个集合，验证数据一致性和延迟后，再逐步扩展至全库同步。

## 5. 验证测试

### 5.1 链路连通性验证
启动同步任务后，使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。
- <strong>预期结果</strong>：状态显示为 `state: ONLINE`。若显示 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log` 中的错误信息。

### 5.2 数据同步一致性验证
在MongoDB源端插入或更新一条测试数据，观察目标端是否同步。
- <strong>验证方法</strong>：对比源端与目标端的数据内容、数量及时间戳。
- <strong>注意</strong>：由于POC阶段对复杂数据类型映射可能存在限制，<strong>务必验证ObjectId、嵌套文档等复杂结构的目标端表现</strong>。

### 5.3 实时性验证
在源端高频写入数据，观察目标端的 `appliedLatency`（应用延迟）。
- <strong>预期结果</strong>：延迟应保持在较低水平。由于缺乏具体的性能指标证据，<strong>请以实际测试环境的延迟数据为准</strong>，若延迟过高，需检查网络带宽及源端Oplog读取效率。

## 6. 常见问题

### Q：KFS V5/V6同步MongoDB时，是否支持全量和增量同步？
A：KFS支持全量初始化同步及基于Oplog的增量同步。在POC阶段，建议先进行全量同步验证，再开启增量同步。

### Q：MongoDB的ObjectId或Date类型在同步到Kingbase时如何映射？
A：KFS会自动尝试映射标准类型。对于ObjectId，目标端可能映射为字符串或特定类型；Date类型通常映射为Timestamp。若出现转换错误，需检查目标表结构定义，必要时手动调整目标字段类型。

### Q：如何确认KFS已正确捕获MongoDB的Oplog变更？
A：检查 `replicator-user.log` 中是否有Oplog读取相关的日志条目。同时，观察同步状态是否保持 `ONLINE` 且 `appliedLastSeqno` 持续增长。

### Q：如果MongoDB执行了DDL操作（如创建集合），KFS是否会自动同步？
A：POC阶段对DDL同步的支持可能有限。<strong>建议在生产环境使用前，单独测试DDL同步功能</strong>。若不支持，需在目标端手动执行对应的DDL语句。

### Q：同步过程中出现“连接超时”或“认证失败”该如何排查？
A：
1. 检查MongoDB源端账号密码是否正确，权限是否足够。
2. 检查网络连通性，确保KFS服务器能访问MongoDB端口。
3. 检查防火墙是否放行KFS与数据库之间的通信端口。

## 7. 最佳实践

### 7.1 性能优化建议
- <strong>网络优化</strong>：确保KFS服务器与源/目标端之间网络低延迟、高带宽。
- <strong>资源分配</strong>：根据同步数据量，合理分配KFS服务器的CPU和内存资源。
- <strong>Oplog保留</strong>：确保MongoDB Oplog保留时间足够长，避免因同步延迟导致Oplog过期而断链。

### 7.2 高可用与容灾配置
KFS支持高可用部署。在配置HA时，需遵循以下原则：
- <strong>节点数量</strong>：HA集群至少包含2台物理机器加1个虚拟节点。
- <strong>配置一致性</strong>：确保 `flysync.ini` 中的HA配置与 `config.properties` 中的节点列表完全一致，不得混列源端和目标端节点。
- <strong>选主规则</strong>：未达到半数节点在线时，HA不会进行主备切换。

💡 <strong>建议</strong>：在生产环境部署HA时，务必进行主备切换演练，验证故障自动转移及数据一致性恢复能力。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
