# 金仓数据库生态｜Kingbase FlySync增量数据同步部署：配置与启动实操指南

本文旨在指导运维工程师与DBA在生产环境中部署电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS），实现从异构数据源到目标库的<strong>[增量数据同步](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/start_quickly_concept)</strong>。通过解析源端物理日志并经由加密跟踪文件传输，KFS能够以极低的延迟和CPU占用率保障数据一致性。本文涵盖从环境准备、安装部署到配置验证的全流程，重点解析企业版的高容错与断点续传机制，帮助读者快速构建稳定可靠的数据同步链路。

## 1. 操作目标

### 1.1 本文目标
部署一套可运行的KFS实例，实现从源数据库（如Kingbase或Oracle）到目标数据库的实时增量同步。重点验证日志解析、KUFL传输及断点续传功能，确保在数据库重启或主备切换场景下数据不丢失。

### 1.2 适用环境说明
本文适用于已采购KFS的DBA和运维工程师。目标环境需满足基础Linux操作系统要求，并具备网络连通性。KFS支持多种主流数据库及数据源，具体兼容性建议向厂商确认。

## 2. 环境准备

### 2.1 系统与依赖要求
确保目标服务器已安装JDK 8或更高版本（具体依赖以安装包说明为准）。**KFS企业版具备高容错与断点续传能力**，支持数据库重启、主备集群切换及软件故障后的自动恢复，建议在资源充足的服务器上部署以发挥多线程并行解析优势。

### 2.2 前置检查清单（端口与权限）
在部署前，必须确认以下端口未被占用，并确保安装用户（如`kfs`）对安装目录具有读写权限。

| 端口/服务 | 默认值 | 说明 |
| :--- | :--- | :--- |
| RMI 端口 | 11000 | 服务间通信，需在`flysync.ini`配置 |
| KUFL 端口 | 3112 | 增量数据传输端口，需在`flysync.ini`配置 |
| 管控平台 | 8089 | Web管理界面访问端口 |
| 服务中心 | 8090 | 核心服务端口 |
| 比对服务 | 8091 | 数据校验服务端口 |

⚠️ **警告**：请勿将8088端口误写为默认管控端口，官方依据中无此默认值。若生产环境端口冲突，需提前规划自定义端口并更新防火墙策略。

## 3. 安装部署

### 3.1 解压与目录规划
使用安装用户执行解压操作，规划安装目录（如`/opt/kfs/install`）。

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/install
```

### 3.2 服务启动与状态验证
在 `$HOME` 目录下创建 `flysync.ini` 配置文件。根据合并约束卡B，配置文件需包含 `[defaults]` 及源/目标端服务段。

**预期结果**：配置文件语法正确，无缺失键值。

**验证方法**：执行 `fspm validate` 命令。

```bash
cd /opt/kfs/install
# 整行不带参数校验配置
./fspm validate
```

若输出显示配置校验通过，执行安装命令：

```bash
./fspm install
```

将 `license.dat` 复制到安装目录，并启动服务：

```bash
# 启动同步服务
./replicator start

# 验证服务状态
./fsrepctl services
```

**预期结果**：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查 `fsrepsvc.log` 日志排查。

## 4. 配置步骤

### 4.1 核心参数配置（RMI/KUFL端口）
编辑 `flysync.ini`，确保 `[defaults]` 段包含必要的HA及端口配置。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA相关配置示例
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

**关键信息**：KUFL端口需在源端和目标端服务段中分别配置，确保两端通信端口一致或按实际规划映射。

### 4.2 同步范围与过滤配置
KFS默认解析所有表对象，生产环境建议通过参数指定同步范围，减少无效数据传输。

在源端服务段（如 `[mysql_master]`）中添加：

```ini
# 示例：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：同步链路仅捕获指定库表的DML变更。

### 4.3 企业版高级特性配置（断点续传/压缩）
KFS企业版支持小事务合并入库及数据传输压缩，提升性能并降低源端CPU占用。

在源端服务段配置恢复参数（示例值，需根据实际业务容忍度调整）：

```ini
# 自动恢复最大尝试次数
repl_auto_recovery_max_attempts=30
# 恢复延迟间隔（示例）
repl_auto_recovery_delay_interval=60s
# 重置间隔（示例）
repl_auto_recovery_reset_interval=300s
```

⚠️ **注意**：上述恢复参数值为示例，**非**官方强制默认值。具体参数含义需结合版本说明确认。

## 5. 验证测试

### 5.1 链路连通性验证
启动服务后，检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。

**预期结果**：日志中无连接拒绝或认证失败报错，服务状态稳定为 `ONLINE`。

### 5.2 增量同步功能验证
在源端执行少量DML操作（INSERT/UPDATE/DELETE），观察目标端数据变化。

**验证方法**：
1. 源端执行：`INSERT INTO flysync.test_table VALUES (1);`
2. 检查目标端对应表是否出现数据。
3. 通过管控平台查看同步速度及延迟。

**关键信息**：KFS企业版最小数据同步延迟可达 **50ms**，且同步进程对源系统的CPU占用率控制在 **5%** 以内，适合对性能敏感的生产环境。

### 5.3 监控与数据校验
登录管控平台（默认端口8089），查看“实时同步速度”和“同步成功率”。

**数据校验**：
使用内置校验功能，支持分区子表校验及自动修复。对于逻辑增删改标记场景，可执行一致性校验确保数据准确。

## 6. 常见问题

### Q: KFS 企业版在数据库主备切换或重启后，如何保证增量同步不丢失数据？
A: KFS 企业版具备断点续传能力。当数据库发生主备集群切换、重启或同步软件故障时，KFS 能够自动恢复并从中断点继续同步，确保数据一致性。

### Q: 如何配置 KFS 仅同步特定数据库下的特定表，而不是全量同步？
A: 通过修改配置文件中的 `replicator.filter.replicate.do` 参数指定同步范围。例如，设置为 `flysync.*` 表示同步 `flysync` 库下的所有表 DML；也可指定具体表名进行过滤。

### Q: KFS 的增量同步延迟和源端 CPU 占用情况如何？
A: KFS 企业版最小数据同步延迟可达 50ms。同步进程对源系统的 CPU 占用率控制在 5% 以内，单个数据源日增归档量极限支持 ≤5TB。

### Q: KFS 默认使用的通信端口有哪些？如果端口被占用怎么办？
A: 默认 RMI 端口为 11000，KUFL 端口为 3112。如果端口冲突，用户可自行定义 KUFL 端口，RMI 端口建议在配置文件中调整或检查防火墙策略。

### Q: KFS 是否支持对 Oracle 数据库进行无侵入式的增量捕获？
A: 是的，KFS 企业版支持 Oracle 数据库的无侵入式远程日志解析。它可以将 Oracle 的日志传输到第三方服务器上进行增量数据捕获，从而减少对生产库的侵入影响。

## 7. 最佳实践

### 7.1 性能优化建议
利用KFS企业版的**多线程并行解析与入库**能力，提升大数据量同步效率。对于小事务频繁的场景，启用小事务合并入库功能，减少目标端写入压力。同时，开启KUFL中间文件存储/数据传输压缩，降低网络带宽占用。

### 7.2 高可用架构建议
在HA部署中，确保至少2台机器加1个虚拟节点。虚拟节点的端口应设置为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁不承载同步。务必核对 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的节点列表一致性，**未达到半数节点在线时HA不会选主**，需提前规划节点数量以保障高可用。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
