# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置指南

本文档面向已采购电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的DBA和运维工程师。目标是提供一份标准化的部署操作指南，涵盖环境准备、安装步骤、基础配置及验证方法，确保您能<strong>从零开始部署并确认可用性</strong>。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与KingbaseES互补，旨在解决异构数据源间的实时同步与数据集成需求。

## 1. 操作目标与适用环境

本指南旨在帮助运维人员快速完成KFS的安装与基础配置。通过执行本指南中的步骤，您将达成以下预期效果：
- 完成KFS在主流Linux发行版上的安装部署。
- 确保关键服务端口（RMI、KUFL、HA通信）就绪并监听正常。
- 验证基础同步链路，确认KFS能解析并同步默认范围内的数据对象。

适用环境包括已采购KFS软件的服务器，操作系统需为64位发行版。本文档不涉及具体的数据库迁移评估或迁移执行工具配置，仅聚焦于KFS同步软件本身的部署。

## 2. 环境准备

在开始安装之前，请确认您的服务器操作系统符合KFS的支持列表。KFS支持在多种国产及通用Linux发行版上部署，包括但不限于：
- <strong>通用发行版</strong>：CentOS 6.X、7.X。
- <strong>国产发行版</strong>：Kylin 4.0（银河麒麟）、UOS 20（统信）、普华 5.0、凝思 6.0、湖南麒麟 3.x。
- <strong>专用环境</strong>：专用机海光 CPU + 中科方德 OS。

<strong>系统架构要求</strong>：所有支持的操作系统必须为 <strong>64位</strong> 版本。

<strong>前置检查清单</strong>：
1. <strong>端口占用检查</strong>：确保服务器未被其他进程占用以下关键端口（默认值，可在配置中修改）：
   - RMI端口：11000
   - KUFL端口：3112
   - HA集群节点通信端口（示例）：8081
   - 管控平台端口：8089
   - 服务中心端口：8090
   - 比对服务端口：8091
2. <strong>依赖包检查</strong>：确保系统已安装基础运行库，如Java运行时环境（JRE）等，具体依赖视安装包说明而定。

## 3. 安装部署

KFS的安装流程标准化，请严格按照以下步骤操作。

### 3.1 解压与初始化

1. 将KFS安装包上传至服务器指定目录。
2. 解压安装包。
3. 在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。这是KFS的核心配置文件，所有服务参数均在此定义。

### 3.2 启动KFS服务

使用KFS提供的管理工具 `fspm` 进行安装和启动。

```bash
# 1. 校验配置文件
fspm validate

# 2. 执行安装（根据fspm validate结果执行）
fspm install

# 3. 复制license.dat到安装目录
# 注意：请将 license.dat 替换为实际文件路径
cp /path/to/license.dat /opt/kfs/install/

# 4. 启动同步服务
replicator start
```

<strong>预期结果</strong>：服务启动后，后台进程应正常运行。

### 3.3 验证服务启动状态

使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态
fsrepctl services

# 或针对特定服务检查状态
fsrepctl -service replicator status
```

<strong>预期结果</strong>：输出中应显示 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log` 排查原因。

<strong>验证方法</strong>：执行上述命令，确认关键服务状态均为 `ONLINE`。

## 4. 配置步骤

KFS的配置主要通过 `flysync.ini` 文件完成。以下是关键配置项的说明。

### 4.1 关键端口配置

在 `flysync.ini` 的 `[defaults]` 段中，配置RMI和HA相关端口：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>注意</strong>：
- `rmi-port` 默认为 <strong>11000</strong>。
- HA集群节点间通信端口示例为 <strong>8081</strong>，请确保防火墙开放此端口。
- `repl_ha_local_cluster_server_lists` 用于目标端集群，`repl_ha_master_cluster_server_lists` 用于源端集群，两者不得混列。

### 4.2 默认同步范围配置

KFS默认解析所有表对象的DML语句。如需指定同步范围，可通过以下参数配置：

```ini
[property]
replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

- `property=replicator.filter.replicate.do`：用于指定同步范围。
- 默认情况下，若不配置或配置为 `flysync.*`，则解析所有表对象的DML。

<strong>⚠️ 警告</strong>：修改同步范围参数后，需重启同步服务生效。请确保目标端数据库已存在对应表结构，或启用自动建表功能（若支持）。

### 4.3 配置文件修改与生效

修改 `flysync.ini` 后，需重新加载配置。

```bash
# 重新应用配置
fspm install

# 重启服务
replicator restart
```

<strong>验证方法</strong>：检查 `fsrepsvc.log` 确认无配置解析错误，并通过 `fsrepctl services` 确认服务状态恢复为 `ONLINE`。

## 5. 验证测试

部署完成后，需进行连通性和同步功能验证。

### 5.1 端口连通性测试

使用 `telnet` 或 `netstat` 检查端口监听情况。

```bash
# 检查RMI端口
netstat -tlnp | grep 11000

# 检查KUFL端口
netstat -tlnp | grep 3112

# 检查HA通信端口
netstat -tlnp | grep 8081
```

<strong>预期结果</strong>：应看到对应端口处于 `LISTEN` 状态。

### 5.2 基础同步链路验证

1. 在源端数据库插入测试数据。
2. 在目标端数据库查询数据是否同步。

<strong>验证方法</strong>：若目标端能实时看到源端插入的数据，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围，则同步链路正常。

## 6. 常见问题

### Q：KFS支持哪些具体的Linux发行版？
A：KFS支持CentOS 6.X/7.X、Kylin 4.0、UOS 20、普华5.0、凝思6.0、湖南麒麟3.x、中科方德等64位发行版。具体兼容性建议向厂商确认。

### Q：KFS服务启动后，需要开放哪些默认端口？
A：主要端口包括RMI端口11000、KUFL端口3112、HA集群通信端口（示例8081）、管控平台8089、服务中心8090、比对服务8091。请根据实际配置开放防火墙。

### Q：如何确认KFS的RMI和KUFL端口是否监听正常？
A：使用 `netstat -tlnp | grep <端口号>` 或 `ss -tlnp | grep <端口号>` 检查端口状态。若显示 `LISTEN`，则监听正常。

### Q：默认情况下，KFS会同步哪些类型的数据库对象？
A：默认解析所有表对象的DML语句。可通过 `property=replicator.filter.replicate.do` 参数指定特定表或模式。

### Q：在HA集群模式下，节点间通信使用哪个默认端口？
A：HA集群节点间通信端口在配置示例中默认为 <strong>8081</strong>。请确保 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 中的端口一致且防火墙已开放。

## 7. 最佳实践

### 💡 建议：生产环境端口安全
生产环境中，建议将RMI、KUFL等内部通信端口限制在特定网段访问，避免暴露在公网。管控平台端口8089应配置强密码认证。

### 💡 建议：同步范围精细化控制
默认同步所有表对象可能带来不必要的负载。建议通过 `property=replicator.filter.replicate.do` 明确指定需要同步的表或模式，如 `schema.table_name`，以提升同步效率和安全性。

### 💡 建议：HA集群节点配置一致性
HA集群中，`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_*_cluster_server_lists` 完全一致，且成员集合不得混列源端和目标端。确保未达到半数节点在线时不触发选主，避免脑裂。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
