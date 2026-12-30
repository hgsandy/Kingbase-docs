# 金仓数据库生态｜Kingbase FlySync异构数据同步安装部署实操

本文档旨在为运维工程师提供电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)在 Linux 环境下的标准化安装、配置及验证指南。KFS 是一款[基于物理日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的异构数据同步软件，<strong>支持多种主流关系型数据库、开源数据库、云数据库及消息队列</strong>间的实时与增量数据同步。通过本指南，您可以快速完成从环境准备、HA 集群搭建到同步链路验证的全过程，确保数据在异地容灾或数据集中共享场景下不丢失、状态可监控。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作的目标是部署一套具备高可用能力的 KFS 同步环境。我们将配置源端（Master）与目标端（Slave）节点，建立基于物理日志的实时同步链路，并验证数据的一致性。<strong>核心目标是确保 RMI 与 KUFL 端口通信正常，HA 集群能正确选举主节点。</strong>

### 1.2 适用环境说明
KFS 具备广泛的硬件与操作系统兼容性，支持跨平台无缝互操作。
*   <strong>操作系统</strong>：支持中标麒麟、银河麒麟及其他主流 Linux 发行版。
*   <strong>硬件架构</strong>：兼容 X86、龙芯、飞腾、鲲鹏等多种 CPU 体系结构。
*   <strong>数据库源/目标端</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认。

### 1.3 前置检查清单
在执行安装前，请确保满足以下前置条件：
1.  <strong>用户权限</strong>：使用具有 sudo 权限的普通用户（如 `kfsuser`）进行安装，避免使用 root 直接运行服务。
2.  <strong>端口规划</strong>：确认以下端口未被占用，且防火墙已放行：
    *   RMI 端口：<strong>11000</strong>（默认）
    *   KUFL 端口：<strong>3112</strong>（默认）
    *   HA 通信端口：示例中常使用 <strong>8081</strong>，请确保集群间该端口互通。
3.  <strong>资源评估</strong>：KFS 增量同步能力与硬件配置相关，具体性能需结合现场硬件确认。

## 2. 安装部署实操

### 2.1 安装包获取与解压
将 KFS 安装包上传至目标服务器，并解压至安装目录。

```bash
# 创建安装目录
mkdir -p /opt/kfs/install

# 解压安装包（假设文件名为 kfs-install.tar.gz）
tar -zxvf kfs-install.tar.gz -C /opt/kfs/install/
```

<strong>预期结果</strong>：`/opt/kfs/install` 目录下出现 `bin`、`conf`、`lib` 等标准子目录。

### 2.2 基础配置生成
KFS 的核心配置依赖于 `flysync.ini` 文件。在安装用户 `$HOME` 目录下创建该文件。

<strong>⚠️ 警告</strong>：`flysync.ini` 是 KFS 启动的关键配置文件，错误的配置将导致服务无法启动或 HA 选举失败。请勿随意修改默认路径。

```ini
# 在 $HOME 下创建 flysync.ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

### 2.3 服务初始化与安装
使用 `fspm` 工具进行校验和安装。

```bash
# 进入安装目录
cd /opt/kfs/install

# 校验配置文件
./fspm validate

# 执行安装
./fspm install
```

<strong>验证方法</strong>：执行 `fspm validate` 后应无报错信息；执行 `fspm install` 后，检查 `~/.bash_profile` 是否被自动追加了 KFS 的环境变量路径。

## 3. 关键配置步骤

### 3.1 网络端口配置 (RMI/KUFL)
在 `flysync.ini` 中明确指定 RMI 和 KUFL 端口。RMI 用于服务间通信，KUFL 用于日志解析通道。

```ini
[defaults]
# ... 其他配置
rmi-port=11000
```

<strong>预期结果</strong>：服务启动后，监听 11000 端口。

### 3.2 HA 高可用集群配置
KFS 支持高可用（HA）部署，通过 `repl_ha_*` 系列参数配置集群成员。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。

<strong>源端（Master）配置示例</strong>：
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

# HA 配置：源端集群
repl_ha_cluster_mode=true
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>目标端（Slave）配置示例</strong>：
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

# HA 配置：目标端集群
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```

<strong>⚠️ 警告</strong>：`repl_ha_local_cluster_server_lists` 必须列出目标集群成员，`repl_ha_master_cluster_server_lists` 必须列出源集群成员，两者不得混列。HA 选举遵循“数字越大优先级越高”原则，示例中 `::100` 表示优先级为 100。

### 3.3 同步范围参数配置
默认情况下，KFS 解析所有表对象的 DML。若需限制同步范围，使用 `property` 参数。

```ini
[mysql_master]
# 仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：只有符合 `flysync.*` 规则的表变更会被捕获。

## 4. 验证测试

### 4.1 服务健康检查
启动服务并检查状态。

```bash
# 启动 replicator 服务
cd /opt/kfs/install
./replicator start

# 检查服务状态
./fsrepctl services
```

<strong>验证方法</strong>：执行 `fsrepctl services` 后，应看到目标服务的 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

<strong>关键日志文件</strong>：
*   `fsrepsvc.log`：服务运行日志
*   `failure_record_file.log`：失败记录
*   `replicator-user.log`：用户操作日志

### 4.2 端到端同步链路验证
在源端数据库执行简单的 DML 操作（如插入一条记录），观察目标端是否实时写入。

```sql
-- 源端执行
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
```

<strong>验证方法</strong>：
1.  检查目标端 `flysync.test_table` 是否出现该记录。
2.  执行 `fsrepctl -service <服务名> status`，观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否保持在毫秒级。
3.  确认状态稳定在 `state: ONLINE`。

## 5. 常见问题与排查

### Q: 端口冲突与防火墙
<strong>A:</strong> 若服务启动失败，首先检查 11000 (RMI) 和 3112 (KUFL) 端口是否被占用。使用 `netstat -tlnp | grep <端口号>` 查看。确保服务器间防火墙允许 HA 通信端口（如 8081）及同步端口的双向通信。

### Q: HA 选举失败排查
<strong>A:</strong> HA 选举失败通常由以下原因导致：
1.  <strong>节点数量不足</strong>：HA 集群至少需要 2 台机器加 1 个虚拟节点。若在线节点未达到半数，不会进行选主。
2.  <strong>配置不一致</strong>：检查 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与 HA 包 `conf` 目录下的 `config.properties` 中的 `nodeLists` 是否完全一致。
3.  <strong>优先级配置错误</strong>：确保 `IP:PORT::PRIORITY` 格式正确，且数字越大优先级越高。

### Q: 同步延迟与日志解析
<strong>A:</strong> 若出现同步延迟，检查 `replicator-user.log` 中是否有解析错误。确保源端数据库开启了物理日志（WAL/Redo Log）且归档模式正常。对于异构同步，确认 `datasource-type` 配置正确。

## 6. 最佳实践

### 6.1 配置备份与版本管理
<strong>💡 建议</strong>：每次修改 `flysync.ini` 或 `config.properties` 前，务必备份原文件。KFS 的配置变更应纳入版本控制系统（如 Git），以便在 HA 切换或故障恢复时快速回滚。

### 6.2 监控与性能调优建议
<strong>💡 建议</strong>：在生产环境中，建议启用 KFS 的管控平台进行集中监控。重点关注 `appliedLatency`（应用延迟）指标。若延迟持续升高，需检查网络带宽及源端数据库的日志生成速率。对于全量搬迁场景，建议避开业务高峰时段，并预留足够的磁盘 I/O 资源。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
