# 金仓数据库生态｜Kingbase FlySync 异构数据同步实操：MongoDB 目标端配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/02ca99d0-3222-4cff-a468-ef16f565b1e4.webp)

本文旨在指导运维工程师将 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 配置为连接 MongoDB 的数据同步目标端。通过本文，您将掌握基于 KFS V2R2 及以上版本的安装链路、异构 DDL 同步配置及增量数据同步验证方法。

<strong>适用环境</strong>：
- <strong>软件版本</strong>：KFS V2R2 及以上版本（支持 MongoDB 作为目标端）。
- <strong>操作系统</strong>：Linux/Unix 环境。
- <strong>网络要求</strong>：KFS 服务器与 MongoDB 实例之间网络互通。

## 1. 环境准备与前置检查

在开始部署前，请确保目标端 MongoDB 实例已就绪，并满足以下基础条件。

1.  <strong>版本确认</strong>：确认 KFS 安装版本为 V2R2 或更高。早期版本可能不支持 MongoDB 作为异构目标端。
2.  <strong>权限配置</strong>：MongoDB 用户需具备对目标数据库的写权限（Write）及必要的元数据访问权限。
3.  <strong>网络连通性</strong>：确保 KFS 所在服务器能通过网络访问 MongoDB 的监听端口（默认 27017，若修改则需对应调整）。

<strong>⚠️ 警告</strong>：
- 请确保目标端 MongoDB 实例已备份，因为异构 DDL 同步可能会修改表结构。
- 不要在生产高峰期进行大规模的初始配置变更，建议在维护窗口期操作。

## 2. 安装部署 KFS 目标端组件

KFS 的目标端组件负责接收源端推送的数据并写入 MongoDB。请按照标准链路进行安装。

### 步骤 1：解压与初始化

在安装用户（如 `kfs`）的 `$HOME` 目录下解压安装包，并编写基础配置文件 `flysync.ini`。

```bash
# 示例：解压安装包
tar -zxvf kfs_install_package.tar.gz

# 进入安装目录
cd /opt/kfs/install
```

在 `flysync.ini` 中配置目标端服务段。对于 MongoDB 目标端，需指定 `datasource-type` 为 `mongodb`（注：具体驱动类型需参考 V2R2 文档，此处以通用异构配置逻辑为例）。

```ini
[mongodb_target]
role=slave
master=<源端IP>
members=<目标端IP>
replication-host=<MongoDB_IP>
replication-port=27017
replication-user=<sync_user>
replication-password=<password>
datasource-type=mongodb
# 其他必要参数...
```

<strong>预期结果</strong>：配置文件语法正确，无报错。

### 步骤 2：验证与安装

执行 `fspm validate` 校验配置，随后执行安装。

```bash
# 校验配置
fspm validate

# 安装服务
fspm install
```

<strong>预期结果</strong>：
- `fspm validate` 输出校验通过信息。
- 安装完成后，服务进程应处于待启动状态。

### 步骤 3：启动服务

复制 License 文件至安装目录，并启动 Replicator 服务。

```bash
# 复制 License
cp license.dat /opt/kfs/install/

# 启动服务
replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
<strong>关键检查点</strong>：输出中必须包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log` 和 `failure_record_file.log`。

## 3. 配置异构 DDL 与增量同步

KFS 支持异构 DDL 同步和基于日志解析的增量同步。以下是配置核心逻辑。

### 步骤 1：配置增量数据同步

KFS 通过解析源端日志（如 binlog、xlog 等）获取增量数据。在 `flysync.ini` 或相关配置文件中，需确保 Extract 进程已正确配置日志解析路径。

```ini
# 示例：配置日志解析相关参数
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>注意</strong>：上述恢复参数为默认值或示例值，实际生产环境可根据业务容忍度调整。

### 步骤 2：启用异构 DDL 同步

KFS V2R2 起支持异构 DDL 同步。在目标端配置中，需启用 DDL 处理开关。

<strong>⚠️ 警告</strong>：
- DDL 同步会直接修改 MongoDB 的集合结构（Schema）。
- 请确保目标端 MongoDB 版本与 KFS 支持的异构转换规则兼容。
- 建议在测试环境先验证 DDL 转换效果。

在配置中通常涉及类似以下的参数（具体参数名请查阅 V2R2 手册）：
- 启用 DDL 同步选项。
- 配置 DDL 错误处理策略（如跳过、记录日志或中断）。

### 步骤 3：配置同步拓扑

KFS 支持多种拓扑结构，包括 1 对 1、1 对 N、N 对 1、双向及级联。
- <strong>1 对 1</strong>：单一源库同步至单一 MongoDB 目标库。
- <strong>N 对 1</strong>：多个源库汇聚至单一 MongoDB 目标库（需注意主键冲突处理）。
- <strong>级联</strong>：源 -> 中间库 -> MongoDB 目标库。

<strong>最佳实践</strong>：
- 对于 <strong>N 对 1</strong> 场景，务必检查源端主键是否冲突，建议在源端或同步层处理唯一性约束。
- 拓扑配置需在 `flysync.ini` 的 `[defaults]` 或集群配置段中明确 `repl_ha_local_cluster_server_lists` 等参数，确保 HA 集群成员一致。

## 4. 验证测试

配置完成后，必须进行功能与性能验证，确保数据一致性与同步实时性。

### 功能验证

1.  <strong>数据同步验证</strong>：
    - 在源端插入一条测试记录。
    - 在 MongoDB 目标端查询该记录。
    - <strong>预期结果</strong>：MongoDB 中应实时出现该记录，字段映射正确。

2.  <strong>DDL 同步验证</strong>：
    - 在源端执行一个 DDL 操作（如添加字段、修改类型）。
    - 观察 MongoDB 目标端集合结构是否同步变更。
    - <strong>预期结果</strong>：目标端集合结构发生相应变化，且无报错日志。

### 性能与状态验证

1.  <strong>同步状态检查</strong>：
    - 使用 `fsrepctl status` 查看同步状态。
    - <strong>关键指标</strong>：`appliedLastSeqno` 应持续增长，`appliedLatency` 保持在可接受范围内。

2.  <strong>延迟监控</strong>：
    - 由于缺乏具体的吞吐量指标，建议通过观察源端 Extract 与目标端 Replicat 之间的时间戳差值来评估实时性。
    - 监控 KFS 服务器的 CPU 和 IO 占用，确保同步过程未造成资源瓶颈。

## 5. 常见问题排查

### Q1: KFS 提示连接 MongoDB 失败？
<strong>A</strong>: 1. 检查 MongoDB 服务是否运行且端口可达。2. 验证 `flysync.ini` 中的 `replication-host`、`replication-port`、`replication-user` 及密码是否正确。3. 检查 MongoDB 用户权限是否包含写操作。

### Q2: 增量数据未同步？
<strong>A</strong>: 1. 检查源端 Extract 进程状态是否为 `ONLINE`。2. 查看 `fsrepsvc.log` 是否有日志解析错误。3. 确认源端日志（如 binlog）是否已归档且未被清理。

### Q3: DDL 同步报错？
<strong>A</strong>: 1. 检查 DDL 语句是否符合 MongoDB 语法规范。2. 查看 KFS 日志中关于 DDL 转换的具体错误信息。3. 确认目标端 MongoDB 版本是否支持该 DDL 操作。

### Q4: 如何查看同步延迟？
<strong>A</strong>: 使用 `fsrepctl status` 命令，关注 `appliedLatency` 字段。若延迟过高，检查网络带宽及 MongoDB 写入性能。

### Q5: 拓扑结构不支持 N 对 1？
<strong>A</strong>: KFS 支持 N 对 1 拓扑。若配置失败，请检查各源端 KFS 版本是否一致，以及目标端是否配置了足够的并发处理能力。

## 6. 最佳实践

💡 <strong>建议</strong>：
- <strong>定期清理日志</strong>：定期归档和清理源端及 KFS 的日志文件，避免磁盘占满导致同步中断。
- <strong>监控链路状态</strong>：建立对 KFS 服务状态、同步延迟及 MongoDB 写入性能的监控告警。
- <strong>避免高峰期 DDL</strong>：尽量避免在业务高峰期执行大规模 DDL 操作，以减少对同步链路的影响。
- <strong>版本一致性</strong>：确保拓扑中所有节点的 KFS 版本一致，避免因版本差异导致的功能兼容性问题。

具体兼容性建议向厂商确认，或查阅对应版本的官方技术资料中的“兼容性矩阵”章节。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
