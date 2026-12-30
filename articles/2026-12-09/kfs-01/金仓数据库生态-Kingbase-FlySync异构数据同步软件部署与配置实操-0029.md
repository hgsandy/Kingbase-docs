# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置实操

本文档旨在为运维工程师和 DBA 提供一份可落地的 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 部署与配置指南。KFS 是一款独立于数据库运行的数据同步工具，支持异构数据平台间的实时/增量同步、断点续传及双向同步，适用于异地容灾、数据集中共享等场景。

<strong>操作目标</strong>：通过标准命令行完成 KFS 安装，配置 `flysync.ini` 打通异构数据链路，并通过日志验证同步状态。
<strong>适用环境</strong>：Linux 操作系统，支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。

## 1. 环境准备

### 1.1 系统与环境要求
KFS 对操作系统无特殊依赖，但需确保服务器具备稳定的网络连接。
- <strong>操作系统</strong>：主流 Linux 发行版（如 CentOS 7+、Ubuntu 18.04+）。
- <strong>JDK 环境</strong>：建议安装 JDK 1.8 或更高版本，确保 `java` 命令可用。
- <strong>端口规划</strong>：
  - <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
  - <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志捕获与传输。
  - <strong>防火墙策略</strong>：需放行上述端口，确保源端、目标端与 KFS 服务器之间网络互通。

### 1.2 前置检查清单
- [ ] 确认源数据库与目标数据库版本在兼容性列表中。
- [ ] 确认同步账号具备必要的权限（如读取 redo/undo 日志、DDL 权限等）。
- [ ] 检查服务器磁盘空间，确保 `/opt` 或指定安装目录有足够空间。
- [ ] 确认 `flysync.ini` 配置文件中涉及的 IP 地址可 ping 通。

## 2. 安装部署

### 2.1 服务端安装步骤
以下步骤以 Linux 环境为例，假设安装包为 `kfs-installer.tar.gz`。

<strong>步骤 1：解压安装包</strong>
```bash
tar -zxvf kfs-installer.tar.gz -C /opt/
```
> <strong>预期结果</strong>：`/opt/` 目录下生成 KFS 安装目录。

<strong>步骤 2：编写配置文件</strong>
在安装用户（如 `kfs`）的 `$HOME` 目录下创建 `flysync.ini`。
⚠️ <strong>警告</strong>：配置文件路径错误将导致服务无法启动。

```ini
# 示例：/home/kfs/flysync.ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 相关配置见第 7 节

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>步骤 3：校验配置</strong>
```bash
cd /opt/kfs/install
./fspm validate
```
> <strong>预期结果</strong>：输出 `Validation passed` 或类似成功信息，无报错。

<strong>步骤 4：执行安装</strong>
```bash
./fspm install
```
> <strong>预期结果</strong>：安装脚本自动更新 `~/.bash_profile`，并初始化服务目录。

<strong>步骤 5：部署 License</strong>
将购买的 `license.dat` 文件复制到安装目录。
```bash
cp license.dat /opt/kfs/install/
```

<strong>步骤 6：启动服务</strong>
```bash
replicator start
```

### 2.2 客户端安装步骤
客户端通常指需要同步数据的目标端或源端代理。若为异构同步，需在源端和目标端均部署相应的代理组件。
1. 解压客户端包。
2. 配置对应的 `flysync.ini`，指定 `role=slave` 或 `role=master`。
3. 执行 `./fspm install` 和 `replicator start`。

## 3. 配置步骤

### 3.1 关键配置文件详解 (`flysync.ini`)
`flysync.ini` 是 KFS 的核心配置，定义了同步角色、源/目标连接信息及 HA 策略。

- <strong>`role`</strong>：定义节点角色，`master` 为源端，`slave` 为目标端。
- <strong>`replication-host/port`</strong>：源数据库的连接地址和端口。
- <strong>`datasource-type`</strong>：数据源类型，如 `mysql`, `kingbase`, `oracle` 等。
- <strong>`repl_ha_cluster_mode`</strong>：是否启用高可用模式，设为 `true`。

### 3.2 同步范围与过滤配置
KFS 支持按需定制同步，避免全量同步带来的性能损耗。

<strong>配置示例：仅同步特定模式或表</strong>
```ini
# 在 [mysql_master] 或 [kes_slave] 段落下添加
property=replicator.filter.replicate.do=flysync.*
```
- `flysync.*`：表示同步 `flysync` 模式下的所有对象。
- 支持正则表达式，如 `flysync.user_table` 仅同步单表。
- 支持字段级过滤，通过 `property=replicator.filter.replicate.do` 配合具体字段名配置。

> <strong>预期结果</strong>：配置生效后，KFS 仅捕获并传输符合过滤规则的数据变更。

## 4. 验证测试

### 4.1 服务状态检查
安装并启动后，需验证服务是否正常运行。

```bash
fsrepctl services
# 或
fsrepctl -service <服务名> status
```
> <strong>预期结果</strong>：
> - 输出中应包含 `state: ONLINE`。
> - 若显示 `OFFLINE` 或 `ERROR`，需检查日志。

<strong>关键日志文件</strong>：
- `fsrepsvc.log`：服务核心日志。
- `failure_record_file.log`：失败记录日志。
- `replicator-user.log`：同步业务日志。

### 4.2 同步链路连通性验证
1. <strong>源端插入测试数据</strong>：
   ```sql
   INSERT INTO flysync.test_table (id, name) VALUES (1, 'test');
   ```
2. <strong>目标端查询</strong>：
   ```sql
   SELECT * FROM flysync.test_table;
   ```
> <strong>预期结果</strong>：目标端能立即或延迟极短时间（最小 50ms）内看到新增数据。

3. <strong>查看同步延迟</strong>：
   在管控平台或通过 CLI 查看 `appliedLatency` 指标。
   > <strong>预期结果</strong>：延迟值应在合理范围内（如 <1s），且 `appliedLastSeqno` 持续增长。

## 5. 常见问题

### 5.1 服务启动失败排查
<strong>Q: 服务启动失败，日志报错 `Connection refused`？</strong>
A: 检查 `flysync.ini` 中的 `master` IP 和 `replication-port` 是否正确，确保源数据库允许 KFS 服务器连接。同时检查防火墙是否放行 RMI (11000) 和 KUFL (3112) 端口。

<strong>Q: `fspm validate` 报错？</strong>
A: 检查 `flysync.ini` 语法是否正确，特别是 `[defaults]` 段落的必填项（如 `install-directory`, `rmi-port`）是否缺失。

### 5.2 同步延迟过高处理
<strong>Q: 同步延迟超过 1 秒，如何处理？</strong>
A:
1. 检查网络带宽，KFS 支持数据传输压缩，可启用以优化。
2. 检查源端数据库性能，KFS 对源系统 CPU 占用率控制在 5% 以内，若 CPU 过高，考虑优化源端 SQL。
3. 启用企业版特性“小事务合并入库”，减少入库开销。

## 6. 最佳实践

### 6.1 性能优化建议
- <strong>启用多线程并行解析/入库</strong>：在 `flysync.ini` 中配置并行线程数，提升大吞吐量场景下的同步效率。
- <strong>资源配额管理</strong>：为不同同步任务配置资源配额，避免单一任务占用过多系统资源。
- <strong>大事务分片</strong>：对于大事务，启用“大事务分片”功能，将其拆分为小事务处理，降低锁竞争和内存压力。

### 6.2 高可用配置建议
KFS 支持高可用（HA）部署，确保服务连续性。

<strong>HA 拓扑要求</strong>：
- 至少 2 台物理机器 + 1 个虚拟节点（参与仲裁，不承载同步）。
- 虚拟节点 `nodeId` 端口写 `-1`（如 `DB_HOST:-1::0`）。

<strong>配置示例</strong>：
```ini
# flysync.ini [defaults] 段
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>config.properties</strong>（HA 包 conf 目录）：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
> <strong>注意</strong>：`nodeLists` 必须包含集群所有节点，且 `repl_ha_local_cluster_server_lists` 与 `nodeLists` 成员集合需一致。未达到半数节点在线时，HA 不会切换主节点，确保数据一致性。

<strong>💡 建议</strong>：在生产环境中，务必配置多个源端或目标端节点，避免单点故障。同时，定期备份 `flysync.ini` 和 `license.dat`，以便快速恢复。

## 7. 附录：FAQ

### Q：KFS 安装过程中，RMI 端口 11000 被占用该如何处理？
A：修改 `flysync.ini` 中 `[defaults]` 段的 `rmi-port` 为其他空闲端口，并确保防火墙放行。

### Q：如何配置 KFS 仅同步特定表或特定字段？
A：在对应服务段的 `flysync.ini` 中添加 `property=replicator.filter.replicate.do=模式名.表名`，支持正则表达式。

### Q：为什么 Oracle 源端需要配置“无侵入式远程日志解析”？
A：这是 KFS 的核心优势，通过将 Oracle 日志传输到第三方服务器解析，避免对生产库造成侵入式配置或性能影响。

### Q：同步链路建立后，如何验证数据的一致性？
A：利用 KFS 内置的数据校验功能和可视化监控界面，检查同步延迟及事务提交状态，确保 `state: ONLINE` 且延迟在预期范围内。

### Q：如果需要同步的大事务导致性能瓶颈，有什么解决方案？
A：启用企业版“大事务分片”、“小事务合并入库”特性，并配置资源配额，优化并行解析和入库效率。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
