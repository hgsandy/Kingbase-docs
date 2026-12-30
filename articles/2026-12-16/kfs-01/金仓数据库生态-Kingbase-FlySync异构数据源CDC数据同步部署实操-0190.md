# 金仓数据库生态｜Kingbase FlySync异构数据源CDC数据同步部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/89a346e5-78d4-4257-8018-3c0275fa7a05.webp)

本文档面向已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，提供从环境准备、安装部署到CDC（Change Data Capture）链路验证的标准操作流程。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析源端增量日志实现异构数据源间的实时、增量同步，具备事务级一致性、断点续传及自动恢复能力。

## 1. 操作目标

本指南旨在帮助运维人员完成 KFS 的基础安装及基础 CDC 同步链路配置。
- <strong>目标</strong>：在异构数据库环境（如 Oracle/MySQL 迁移至 KingbaseES）中，建立稳定、低延迟的数据同步通道。
- <strong>适用场景</strong>：支持一对一、一对多、多对一及级联等多种同步拓扑，适用于实时数据集成、灾备同步等场景。

## 2. 环境准备

在部署 KFS 之前，需确保源端和目标端数据库满足基础运行条件。

### 2.1 系统与环境要求
- <strong>操作系统</strong>：Linux 操作系统（需确认内核版本兼容性，建议参考官方文档确认具体支持版本）。
- <strong>网络连通性</strong>：确保 KFS 服务器与源/目标数据库之间网络互通，且防火墙已放行相关通信端口。

### 2.2 前置检查清单
1. <strong>源端配置</strong>：
   - <strong>Oracle</strong>：需开启归档日志（Archive Log）模式，并配置 supplemental log。
   - <strong>MySQL</strong>：需开启 Binlog 功能，并设置 `binlog_format=ROW`。
   - <strong>KingbaseES/PostgreSQL</strong>：需开启 WAL 日志，并设置 `wal_level=logical`。
2. <strong>目标端配置</strong>：
   - 创建专用的同步用户（如 `sync_user`），并授予相应的读取权限。
3. <strong>端口规划</strong>：
   - <strong>RMI 端口</strong>：默认 `11000`，用于服务间通信。
   - <strong>KUFL 端口</strong>：默认 `3112`，用于日志捕获。
   - <strong>HA 通信端口</strong>：示例中常使用 `8081`，需确保集群节点间互通。
   - ⚠️ <strong>注意</strong>：管控平台、服务中心及比对服务的默认端口需参考具体版本文档，避免使用未经验证的默认值。

## 3. 安装部署

请严格按照以下步骤执行，确保环境初始化正确。

### 步骤 1：解压安装包
将 KFS 安装包上传至服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 示例：解压安装包
tar -zxvf KFS_Linux_x64.tar.gz
cd kfs_install_dir
```

### 步骤 2：初始化运行环境
在安装用户目录下编写 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，需包含 `defaults` 及源/目标端服务段。

<strong>关键配置项说明</strong>：
- `install-directory`：KFS 安装目录。
- `rmi-port`：RMI 通信端口，默认 `11000`。
- `replication-host/port/user/password`：源端数据库连接信息。
- `datasource-type`：数据源类型（如 `mysql`, `kingbase`）。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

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
```

### 步骤 3：校验与安装
执行 `fspm` 工具进行配置校验并安装服务。

```bash
# 1. 校验配置
fspm validate

# 2. 安装服务
fspm install
```

### 步骤 4：启动服务
复制有效的 `license.dat` 到安装目录，并启动复制服务。

```bash
# 复制 License
cp license.dat /opt/kfs/install/

# 启动服务
replicator start
```

<strong>预期结果</strong>：
- `fspm validate` 输出 `Validation passed`。
- `replicator start` 后，进程正常启动，无报错退出。

<strong>验证方法</strong>：
执行 `fsrepctl services`，确认服务状态显示为 `state: ONLINE`。

## 4. 配置步骤

KFS 通过配置文件指定同步范围和目标端信息。

### 关键配置 1：指定同步范围
使用 `property=replicator.filter.replicate.do` 参数控制同步对象。
- <strong>示例</strong>：配置 `flysync.*` 表示同步 `flysync` 库下的所有表 DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

```ini
# 在 [mysql_master] 段落下添加
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 关键配置 2：配置目标端
在配置文件中添加目标端服务段（如 `kes_slave`）。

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

### 关键配置 3：高可用（HA）配置（可选）
若部署 HA 集群，需在 `flysync.ini` 和 `config.properties` 中同步配置集群信息。
- `repl_ha_local_cluster_server_lists`：目标端集群成员。
- `repl_ha_master_cluster_server_lists`：源端集群成员。
- ⚠️ <strong>警告</strong>：源端和目标端集群成员不得混列；虚拟节点（不参与选主）端口应设为 `-1`。

<strong>版本适配</strong>：不同版本 KFS 配置文件路径可能略有差异，请以实际安装目录为准。

## 5. 验证测试

部署完成后，需进行端到端验证，确保链路通畅。

### 验证 1：检查同步进程状态
```bash
fsrepctl -service replicator status
```
<strong>预期结果</strong>：
- 状态显示为 `state: ONLINE`。
- 日志文件 `fsrepsvc.log` 中无 `ERROR` 级别报错。

### 验证 2：数据实时同步测试
1. 在源端数据库插入测试数据：
   ```sql
   INSERT INTO flysync.test_table VALUES (1, 'test_data');
   ```
2. 在目标端数据库查询：
   ```sql
   SELECT * FROM test_table;
   ```
<strong>预期结果</strong>：
- 目标端应<strong>实时</strong>（亚秒级延迟）出现插入的数据。

### 验证 3：监控指标查看
登录 KFS 管控平台，查看以下指标：
- <strong>实时同步速度</strong>：显示为“条/分钟”或“KB/秒”。
- <strong>延迟（Latency）</strong>：应保持在较低水平。
- <strong>同步成功率</strong>：应为 100%。

<strong>💡 建议</strong>：若延迟较高，请检查源端日志解析压力及网络带宽，适当调整缓冲区参数。

## 6. 常见问题

### Q: 源端归档日志未开启导致的同步失败？
<strong>A:</strong> 检查源端数据库日志模式。Oracle 需处于 `ARCHIVELOG` 模式，MySQL 需开启 `binlog`，KingbaseES 需设置 `wal_level=logical`。重启 KFS 服务前需确保证书或日志位置配置正确。

### Q: 目标端主键冲突或唯一索引约束错误？
<strong>A:</strong> 这通常发生在增量同步阶段。请检查源端数据在目标端是否已存在重复记录。KFS 支持断点续传，若配置了冲突处理策略（如忽略或覆盖），请确认策略符合业务预期。

### Q: 网络防火墙导致 RMI 或数据端口不通？
<strong>A:</strong> 确保防火墙放行以下端口：
- RMI 端口（默认 `11000`）
- KUFL 端口（默认 `3112`）
- 源/目标数据库端口
- HA 节点间通信端口（如 `8081`）

## 7. 最佳实践

### 💡 建议配置数据校验任务
KFS 企业版支持丰富的数据校验功能，包括模式/表/列名映射校验、分区子表校验及大表分片校验。
- <strong>操作</strong>：在管控平台配置手动、定时或周期执行的校验任务。
- <strong>价值</strong>：校验任务支持结果筛选、详情查看及<strong>自动修复</strong>，能有效保障异构数据同步的一致性，防止因网络抖动或配置错误导致的数据不一致。

### 💡 监控延迟与吞吐量
- 关注监控界面中的“延迟 TOP10”和“数据量变化趋势”。
- 若发现同步延迟持续增加，建议检查源端日志生成速度及目标端写入性能，必要时调整 `repl_auto_recovery` 相关参数以优化自动恢复机制。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
