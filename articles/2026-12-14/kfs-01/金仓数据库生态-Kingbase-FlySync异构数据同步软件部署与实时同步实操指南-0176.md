# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9802e19e-9f1b-416d-8a29-ebb0ef0dddff.webp)

本文档旨在为DBA和运维工程师提供一套<strong>从零开始搭建电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）并实现数据同步</strong>的实操指南。通过本指南，读者可以掌握KFS的安装部署、核心组件配置、实时增量同步链路搭建以及一致性验证方法。

## 1. 操作目标与适用环境

### 1.1 操作目标
本指南的核心目标是帮助读者快速部署KFS，实现<strong>异构数据源间的实时增量同步、全量初始搬迁、断点续传及一致性修复</strong>。KFS基于物理日志解析技术，支持在不停机的情况下完成数据迁移，确保端到端事务级数据完整性。

### 1.2 适用环境与支持的数据源
KFS适用于多种主流关系型数据库、开源数据库、云数据库及消息队列之间的同步场景。源端支持Oracle、MySQL、SQL Server、KingbaseES等多种数据源，目标端同样支持广泛的数据类型。

| 数据源类型 | 支持版本/架构示例 | 备注 |
| :--- | :--- | :--- |
| Oracle | 10g/11g/12c/19c | 支持RAC, DataGuard, Active DataGuard |
| MySQL | 5.5.48/5.7/8.0 | 支持集群环境 |
| SQL Server | 2008/2012/2014/2016/2017/2019/2022 | 支持集群环境 |
| KingbaseES | V9R1 | 支持读写分离集群及多种兼容模式 |

*注：具体兼容性建议联系厂商确认，以上列表仅基于常见支持范围整理。*

## 2. 环境准备与前置检查

### 2.1 系统依赖与目录结构
KFS安装后，服务目录默认位于`/opt/kfs/`，配置文件默认路径为安装用户 `$HOME/flysync.ini`。请确保安装用户对该目录拥有读写权限。

### 2.2 网络与端口检查清单
在启动KFS前，必须确保以下端口在防火墙中已开放，且未被其他服务占用：

- <strong>11000 / 11001</strong>：RMI/JMX通信端口，用于管理服务间的通信。
- <strong>3112</strong>：KUFL端口，用于源端日志解析与数据抽取。
- <strong>8089 / 8090 / 8091</strong>：管控平台、服务中心及比对服务的默认HTTP端口（具体端口以实际安装配置为准，若冲突需自定义）。

⚠️ <strong>警告</strong>：若端口被占用，KFS服务将无法启动。请在启动前使用 `netstat -tlnp` 或 `lsof -i :<端口号>` 检查端口状态。

## 3. 安装部署步骤

### 3.1 安装KFS核心组件
KFS的安装流程标准化，请严格按照以下步骤执行：

1. <strong>解压安装包</strong>
   将KFS安装包解压至指定目录。

2. <strong>编写配置文件</strong>
   在安装用户的 `$HOME` 目录下创建 `flysync.ini` 文件。该文件是KFS的核心配置，需包含 `defaults`、源端（如 `mysql_master`）及目标端（如 `kes_slave`）的配置段。

   ```ini
   # flysync.ini 示例片段
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   # 其他HA及基础配置...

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
   # 同步过滤规则示例
   property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
   ```

3. <strong>校验配置</strong>
   执行校验命令，确保 `flysync.ini` 语法正确：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：命令执行无报错，提示配置校验通过。

4. <strong>执行安装</strong>
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装脚本自动更新环境变量，并在 `/opt/kfs/install` 下生成服务文件。

5. <strong>部署License</strong>
   将 `license.dat` 文件复制到 `install-directory` 目录下。

### 3.2 启动同步服务与管理平台
安装完成后，启动KFS核心服务：

```bash
replicator start
```

启动后，KFS包含三个核心组件：
- <strong>fsmanager</strong>：同步服务，负责数据抽取与投递。
- <strong>fsconsole</strong>：管控台，提供可视化界面。
- <strong>fscompare</strong>：比对服务，负责数据一致性校验。

## 4. 配置实时同步链路

### 4.1 核心配置文件`flysync.ini`详解
`flysync.ini` 是KFS运行的灵魂。除了基础的连接信息，还需关注以下关键配置：

- <strong>源端定义</strong>：在 `[mysql_master]` 段中，`role=master` 标识源端，`replication-host` 和 `replication-port` 指定源数据库地址。
- <strong>目标端定义</strong>：在 `[kes_slave]` 段中，`role=slave` 标识目标端，`master` 指向源端IP。
- <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 控制同步对象。例如，`flysync.*` 表示同步 `flysync` 库下的所有表。

### 4.2 源端连接与同步过滤规则配置
为确保同步效率，建议仅同步业务所需的库表。避免全库同步带来的性能损耗。

💡 <strong>建议</strong>：在配置 `replication-user` 时，确保该用户拥有源端数据库的 `REPLICATION` 权限及同步表结构的 `SELECT` 权限。

## 5. 验证测试与一致性比对

### 5.1 服务状态验证
服务启动后，需验证各组件状态是否为在线：

```bash
fsrepctl services
```
或针对特定服务：
```bash
fsrepctl -service fsmanager status
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `/opt/kfs/install/logs/fsrepsvc.log` 日志文件。

### 5.2 全量搬迁与增量同步验证
1. <strong>全量搬迁</strong>：KFS支持在不中断业务的情况下，通过快照方式将存量数据全量搬迁至目标系统。
2. <strong>增量同步</strong>：全量搬迁完成后，KFS自动开始解析源端增量日志，实现实时同步。
3. <strong>一致性比对</strong>：利用 `fscompare` 服务对源端和目标端数据进行比对，确保数据一致性。

<strong>验证方法</strong>：
- 在源端插入测试数据，观察目标端是否在秒级内同步。
- 执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪。
- 检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在低延迟范围。

## 6. 常见问题排查

### 6.1 端口冲突与连接失败
<strong>Q: 启动服务时报端口占用错误？</strong>
A: 检查 `11000` (RMI) 和 `3112` (KUFL) 端口是否被占用。若被占用，需在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 或 `kufl-port`，并同步更新防火墙规则。

<strong>Q: 源端连接超时？</strong>
A: 检查源端数据库防火墙是否放行了KFS服务器的IP，以及 `replication-host` 和 `replication-port` 配置是否正确。

### 6.2 同步延迟与数据一致性问题
<strong>Q: 同步延迟较高？</strong>
A: 检查源端数据库日志生成速度及网络带宽。若源端数据库负载过高，建议错峰进行全量搬迁。

<strong>Q: 数据不一致？</strong>
A: 使用 `fscompare` 进行全量比对，定位不一致对象。KFS支持出错数据二次搬迁及一致性修复，可根据比对报告进行修复。

## 7. 最佳实践建议

### 7.1 高可用架构建议
对于关键业务场景，建议部署KFS的高可用（HA）集群。HA集群至少包含2台物理机器加1个虚拟节点，虚拟节点仅参与仲裁，不承载同步任务。通过 `repl_ha_cluster_mode=true` 启用HA模式，确保单点故障时服务自动切换。

### 7.2 性能优化注意事项
- <strong>同步范围最小化</strong>：仅同步必要的库表，避免全库同步带来的资源消耗。
- <strong>监控日志</strong>：定期查看 `fsrepsvc.log` 和 `failure_record_file.log`，及时发现并处理同步错误。
- <strong>断点续传</strong>：KFS支持断点续传，网络抖动或重启后无需重新全量搬迁，直接从中断点继续增量同步。

💡 <strong>建议</strong>：在生产环境部署前，务必在测试环境中进行全链路压测，验证同步延迟和数据一致性，确保满足业务SLA要求。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
