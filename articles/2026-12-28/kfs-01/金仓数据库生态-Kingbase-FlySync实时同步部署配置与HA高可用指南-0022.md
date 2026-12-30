# 金仓数据库生态｜Kingbase FlySync实时同步部署配置与HA高可用指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f2a5cce3-cf93-463a-b983-2d75509b8edd.webp)

本文档面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，提供一套“跟着做就能跑通”的操作指南。KFS是一款[基于增量日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的异构数据同步软件，对标业界主流方案，支持任意方向流转、实时同步、端到端事务级完整性及高可用性（HA）部署。

<strong>操作目标</strong>：在Linux环境下，完成KFS的基础安装、HA高可用集群配置，并验证同步链路是否正常。<strong>适用环境</strong>：CentOS 7+ / RedHat 7+ / Ubuntu 18.04+，源端与目标端网络互通，且已具备合法的License文件。

## 1. 环境准备

在开始安装前，请确保目标服务器满足以下基础要求。KFS作为独立运行的数据同步软件，不承载业务数据存储与查询，其性能高度依赖底层网络与磁盘IO。

### 1.1 前置检查清单

1.  <strong>端口预留</strong>：确保以下端口未被占用：
    *   RMI端口：<strong>11000</strong>（默认）
    *   KUFL端口：<strong>3112</strong>（默认）
    *   管控平台端口：<strong>8089</strong>
    *   服务中心端口：<strong>8090</strong>
    *   比对服务端口：<strong>8091</strong>
    *   ⚠️ <strong>注意</strong>：HA集群示例中使用的8081端口仅为通信示例端口，非全局默认管控端口，请根据实际规划避免冲突。
2.  <strong>依赖检查</strong>：安装 `java-1.8.0-openjdk` 或更高版本JDK，确保 `netstat` 或 `ss` 命令可用。
3.  <strong>用户权限</strong>：使用非root用户（如 `kfs`）进行安装，并赋予其 `/opt/kfs` 目录的读写权限。

<strong>💡 建议</strong>：在正式部署前，建议在测试环境中先进行端口扫描，确保无残留进程占用上述关键端口，避免启动失败。

## 2. 安装部署

### 2.1 基础环境初始化

解压安装包，并初始化基础配置。

```bash
# 1. 解压安装包
tar -zxvf Kingbase_FlySync_V002R002C001.tar.gz -C /opt/

# 2. 创建安装目录并进入
mkdir -p /opt/kfs/install
cd /opt/kfs/install

# 3. 生成默认配置文件
# 注意：fspm validate 不带任何参数，仅校验当前目录下的 flysync.ini
./fspm validate
```

<strong>预期结果</strong>：执行 `fspm validate` 后，若 `flysync.ini` 格式正确，应返回 `Validation passed` 或类似成功提示；若格式错误，需根据报错修正INI文件。

### 2.2 安装与License加载

```bash
# 1. 执行安装
./fspm install

# 2. 复制License文件
# 将获取的 license.dat 复制到安装目录
cp /path/to/license.dat /opt/kfs/install/

# 3. 启动Replicator服务
./replicator start
```

<strong>预期结果</strong>：服务启动后，可通过 `fsrepctl services` 查看服务状态。

## 3. 配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中。所有关键参数均需在 `[defaults]` 及对应数据源段中明确定义。

### 3.1 基础同步配置

以 MySQL 源端迁移至 KingbaseES 目标端为例，配置 `flysync.ini`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
*   `repl_auto_recovery_*`：默认值分别为30、60s、300s，此处为示例值，可根据实际网络稳定性调整。

### 3.2 HA高可用集群配置

HA部署至少需要 <strong>2台机器 + 1个虚拟节点</strong>。虚拟节点仅参与仲裁，不承载同步。

<strong>源端集群配置 (`flysync.ini`)</strong>：
```ini
[defaults]
# 源端集群列表
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>目标端集群配置 (`flysync.ini`)</strong>：
```ini
[defaults]
# 目标端集群列表
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```

<strong>HA包 `conf/config.properties` 配置</strong>（仅HA包生效）：
```properties
dataPath=../data
groupId=kfsha_target
# 节点ID格式：IP:PORT::PRIORITY
# 虚拟节点示例：DB_HOST:-1::0 (不参与选主，仅仲裁)
nodeId=DB_HOST:8081::100
# 必须与 flysync.ini 中对应集群成员完全一致
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：`nodeLists` 与 `flysync.ini` 中的 `repl_ha_*_server_lists` 必须列出同一集群的全部节点，成员集合完全一致。源端和目标的集群列表不得混列。

## 4. 验证测试

配置完成后，按以下步骤验证链路。

### 4.1 服务状态验证

```bash
# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
*   所有服务状态显示为 `state: ONLINE`。
*   若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 或 `failure_record_file.log`。
*   避免使用 `running/active/UP` 等非标准状态描述。

### 4.2 同步链路连通性测试

```bash
# 等待服务达到ONLINE状态，最长等待60秒
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：命令返回成功，且日志中 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在低延迟范围。

### 4.3 HA故障切换演练

1.  模拟主节点（如 `DB_HOST`）宕机。
2.  观察备节点日志，确认是否触发选主。
3.  执行 `fsrepctl services` 确认新主节点状态为 `ONLINE`。

<strong>💡 建议</strong>：HA切换需满足半数以上节点在线。若未达半数，集群不会选主，此时需人工介入修复节点。

## 5. 常见问题

### Q：KFS的HA高可用默认端口是多少？为什么示例中是8081？
A：管控平台默认端口为8089，服务中心为8090，比对服务为8091。HA配置示例中使用的8081端口仅为集群内部通信的示例端口，非全局默认管控端口。实际部署中，HA节点地址格式为 `IP:PORT::PRIORITY`，端口可根据规划自定义，但需确保 `config.properties` 与 `flysync.ini` 中的端口一致。

### Q：如何配置KFS只同步特定库或特定表的数据？
A：通过 `flysync.ini` 中的过滤参数控制。
1. 使用 `dbselector.db` 指定解析的逻辑库。
2. 使用 `property=replicator.filter.replicate.do` 指定同步对象，例如 `property=replicator.filter.replicate.do=flysync.*` 表示同步该库下所有表。
svc-extractor-filters=replicate

### Q：KFS支持哪些异构数据库组合？
A：KFS支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认，常见组合如Oracle至KingbaseES、MySQL至KingbaseES等。

### Q：HA集群中，如何正确设置节点优先级以确保主备切换？
A：在节点地址格式 `IP:PORT::PRIORITY` 中，`PRIORITY` 为优先级数值。数值越大，优先级越高。虚拟节点优先级通常设为0（如 `-1::0`），仅参与仲裁。

### Q：安装KFS时，RMI端口11000和KUFL端口3112的作用及冲突处理？
A：RMI端口（默认11000）用于服务间通信，KUFL端口（默认3112）用于日志解析。若端口冲突，需在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 或对应数据源段的 `kufl-port`，并重启服务。

## 6. 最佳实践

### 6.1 性能调优建议
*   <strong>网络优化</strong>：确保源端与目标端之间网络带宽充足，延迟低于10ms。
*   <strong>参数调优</strong>：根据数据量调整 `repl_auto_recovery_max_attempts` 等恢复参数，避免频繁重试占用资源。
*   <strong>资源隔离</strong>：KFS独立于数据库运行，建议部署在独立服务器上，避免与业务数据库争抢CPU和IO资源。

### 6.2 运维监控与备份策略
*   <strong>日志监控</strong>：定期检查 `fsrepsvc.log` 和 `replicator-user.log`，关注 `appliedLatency` 指标。
*   <strong>配置备份</strong>：定期备份 `flysync.ini` 和 `config.properties`，确保故障时可快速恢复配置。
*   <strong>License管理</strong>：确保License文件有效，避免因License过期导致服务中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
