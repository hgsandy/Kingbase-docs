# 金仓数据库生态｜Kingbase FlySync部署实操：Oracle实时同步链路搭建

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a38b8aee-e1ad-4f34-8e52-77a8d24a2b8e.webp)

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)是一款面向异构数据源的实时数据同步软件。本文档旨在为运维工程师提供一份<strong>可直接执行的实操指南</strong>，帮助您在 Oracle 源端搭建实时同步链路。操作前请确认环境兼容性，特别是针对宽表和无主键表的解析限制，以避免部署失败。

## 1. 操作目标

### 1.1 本文适用范围
本指南适用于已采购 KFS 的 DBA 和运维工程师。操作目标是通过解析 Oracle 物理日志（Redo Log），实现异构数据平台的实时增量数据同步。KFS 无需侵入业务代码，通过日志捕获变更数据。

### 1.2 核心能力说明
KFS 的核心能力在于对 Oracle 日志的解析。<strong>关键限制</strong>：在 V002R002C004PS001/PS002/PS003 版本中，不支持解析超过 110 列的无主键宽表，也不支持压缩表。企业版支持最小同步延迟 50ms，单个数据源日增归档量极限 ≤5TB。

## 2. 环境准备与前置检查

### 2.1 系统与环境要求
确保源端 Oracle 数据库处于归档模式（Archive Log Mode），并开启最小补充日志。目标端需提前创建好对应的数据库实例和表空间。

### 2.2 源端 Oracle 兼容性自查（关键）
在部署前，请务必执行以下自查，<strong>这是避免同步失败的关键步骤</strong>：
1. <strong>表结构检查</strong>：确认需要同步的表是否超过 110 列。如果是无主键宽表且列数 > 110，当前版本不支持。
2. <strong>压缩表检查</strong>：确认表中是否使用了 Oracle 压缩功能。压缩表当前版本不支持解析。
3. <strong>权限检查</strong>：确保同步用户拥有 `SELECT`、`FLASHBACK` 等必要权限。

### 2.3 网络与端口规划
KFS 运行依赖多个端口，需在防火墙中放行。已知默认端口包括：
- RMI/JMX 端口：11000
- KUFL 端口：3112
- 管控平台、服务中心等端口建议自定义，避免冲突。

## 3. KFS 安装部署概览

### 3.1 安装包获取与校验
从官方渠道获取 KFS 安装包，并校验 MD5 值确保文件完整。

### 3.2 基础环境初始化
在安装用户 $HOME 目录下初始化配置文件 `flysync.ini`。该文件定义了安装路径、端口及集群信息。

### 3.3 服务启动与状态检查
执行安装命令后，复制 license.dat 到安装目录，并启动服务。通过 `fsrepctl services` 检查服务状态是否为 `ONLINE`。

## 4. 关键配置步骤（通用框架）

### 4.1 源端 Oracle 日志补全配置指引
KFS 依赖 Oracle 的补充日志（Supplemental Logging）来捕获主键或唯一键变更。由于具体 SQL 命令需根据 Oracle 版本调整，<strong>请务必参考 KFS 官方最新《数据库适配指南》中针对 Oracle 的“补充日志配置”章节</strong>。通常需要在源端执行类似 `ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;` 的命令。

### 4.2 目标端数据库准备
在目标端创建对应的数据库对象。确保目标端字符集与源端兼容，避免数据乱码。

### 4.3 KFS 管控平台与服务配置
编辑 `flysync.ini` 文件，配置源端和目标端的连接信息。
```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
kufl-port=3112

[oracle_master]
role=master
master=DB_HOST
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
enable-heterogeneous-master=true
```
<strong>注意</strong>：`replication-password` 需替换为实际密码。

## 5. 验证测试

### 5.1 链路连通性验证
执行 `fspm validate` 校验配置文件。确认无误后，启动服务。通过 `fsrepctl -service <服务名> status` 查看状态。

### 5.2 数据同步功能验证
在源端插入测试数据，观察目标端是否实时出现。<strong>关键验证点</strong>：检查同步状态是否为 `state: ONLINE`，并确认 `appliedLastSeqno` 持续增长。

### 5.3 性能与延迟验证
执行插入操作，记录从源端提交到目标端可见的时间差。<strong>企业版支持最小同步延迟 50ms</strong>，请确保网络和硬件满足要求。

## 6. 常见问题排查

### 6.1 同步链路无法启动
检查 `fsrepsvc.log` 和 `failure_record_file.log`。常见原因包括端口冲突、license 过期或配置文件错误。

### 6.2 捕获不到增量数据
1. 检查 Oracle 端补充日志是否开启。
2. 检查表是否属于限制类型（>110列无主键宽表或压缩表）。
3. 检查同步用户权限。

### 6.3 宽表或压缩表同步失败
如果表结构不符合要求，KFS 将无法解析 Redo 日志。<strong>解决方案</strong>：迁移表结构以符合限制，或升级至支持该特性的版本（需联系厂商确认）。

### 6.4 端口冲突或服务异常
检查防火墙是否放行 11000、3112 等端口。修改 `flysync.ini` 中的端口配置并重启服务。

### 6.5 日志补全配置错误
如果捕获不到数据，重点检查 Oracle 端的 `SUPPLEMENTAL LOG DATA` 配置。具体 SQL 需参考官方文档。

## 7. 最佳实践

### 7.1 监控与告警建议
建议配置对 `state: ONLINE / OFFLINE / ERROR` 状态的监控。<strong>关键建议</strong>：当状态变为 `ERROR` 时，立即检查 `replicator-user.log` 获取详细错误信息。

### 7.2 大规模数据同步优化
对于日增归档量接近 5TB 的场景，建议优化网络带宽和磁盘 I/O。<strong>建议</strong>：在正式同步前，进行小规模压测，评估实际性能表现，避免线性外推导致的生产事故。

### FAQ

### Q：KFS 是否支持 Oracle 所有版本的实时同步？有哪些表结构限制？
A：KFS 支持 Oracle 物理日志解析，但在 V002R002C004PS001/PS002/PS003 版本中，<strong>不支持</strong>解析超过 110 列的无主键宽表，也<strong>不支持</strong>压缩表。请在部署前自查表结构。

### Q：如何配置 Oracle 端的日志补全（Supplemental Logging）？
A：具体 SQL 命令证据不足，建议操作框架。通常需在 Oracle 源端开启补充日志以捕获主键或唯一键变更。由于官方文档细节缺失，请务必参考 KFS 官方最新《数据库适配指南》中针对 Oracle 的“补充日志配置”章节，或联系技术支持获取针对您当前 Oracle 版本的精确 SQL 脚本。

### Q：KFS 处理 Oracle 同步的性能上限是多少？
A：根据企业版规格，单个数据源日增归档量极限为 ≤5TB，最小数据同步延迟为 50ms。具体全量搬迁速度受网络和硬件影响，建议进行小规模压测。

### Q：安装 KFS 后，默认端口有哪些？如何修改？
A：已知 rmi-port 默认为 11000，kufl-port 默认为 3112。管控平台、服务中心等端口默认值依据缺失，建议在部署时通过配置文件或启动脚本显式指定非冲突端口，并查阅《端口规划指南》。

### Q：同步链路报错“无法解析日志”或“捕获不到数据”，如何排查？
A：首先检查 Oracle 端日志补全是否开启；其次检查表是否属于限制类型（>110列无主键宽表或压缩表）；最后检查 KFS 服务日志中的权限和网络连通性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
