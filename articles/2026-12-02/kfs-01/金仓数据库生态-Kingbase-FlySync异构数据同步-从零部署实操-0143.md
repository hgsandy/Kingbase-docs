# 金仓数据库生态｜Kingbase FlySync异构数据同步：从零部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/50918365-e922-4150-9a5f-edb670351e81.webp)

本文旨在指导运维工程师与DBA完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的基础部署，并搭建一条从异构数据源到目标端的CDC同步链路。KFS是一款独立于数据库运行的数据集成平台，专注于实时/增量数据同步、数据初始搬迁及断点续传，不承载业务数据存储与查询。通过本文，读者将掌握KFS的安装链路、核心端口配置、同步规则定义以及链路连通性验证方法，确保在异构环境（如Oracle、MySQL迁移至KingbaseES等场景）中实现数据的高效流转。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次实操的目标是完成KFS服务端组件的安装、基础配置文件（`flysync.ini`）的编写，并启动同步服务。最终验证目标包括：
1.  **服务状态正常**：KFS核心服务进程处于 `ONLINE` 状态。
2.  **链路连通**：KFS能成功连接源端与目标端数据库。
3.  **数据同步生效**：源端产生的增量数据能在规定时间内同步至目标端，且延迟在可接受范围内。

### 1.2 系统与环境要求
在开始安装前，请确保满足以下前置条件：
*   **操作系统**：支持主流Linux发行版（如CentOS、RedHat、Ubuntu等）。
*   **网络环境**：KFS服务器需与源端数据库、目标端数据库网络互通。
*   **源端配置**：若源端为KingbaseES，需开启归档及xlogical日志支持；若为其他异构数据库（如Oracle、MySQL），需确保其日志模式已正确配置以支持CDC解析。
*   **目标端权限**：目标端数据库需具备相应的表空间，且同步用户（如 `sync_user`）拥有写入权限。
*   **资源预留**：企业版支持资源配额管理，建议监控源端CPU占用率，确保同步进程对源系统CPU占用率在 **5%以内**，避免影响业务性能。

## 2. 安装部署实操

### 2.1 解压与目录规划
首先，将KFS安装包上传至服务器指定目录。建议将KFS安装在一个独立的目录中，例如 `/opt/kfs/install`。

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/install
```

**预期结果**：解压后目录包含 `bin`、`lib`、`conf` 等标准子目录，且文件权限正确。

### 2.2 初始化环境配置
KFS依赖Java运行环境。请确保系统已安装JDK，并配置 `JAVA_HOME`。虽然KFS配置主要写入 `flysync.ini`，但基础运行环境需预先就绪。

**验证方法**：执行 `java -version`，确认版本符合KFS要求（通常为JDK 1.8或更高，具体视KFS版本而定）。

## 3. 关键配置步骤

KFS的配置核心在于 `flysync.ini` 文件，该文件位于安装用户 `$HOME` 目录下。配置需涵盖RMI端口、KUFL端口、数据源连接信息及同步规则。

### 3.1 核心组件端口配置
KFS内部通信依赖特定端口，默认配置如下，请在 `flysync.ini` 的 `[defaults]` 部分确认或修改：
*   **RMI端口**：默认 `11000`（用于服务间通信）
*   **KUFL端口**：默认 `3112`（用于日志解析中间件通信）

⚠️ **警告**：若端口被占用，服务将无法启动。请确保 `11000` 和 `3112` 端口未被其他进程占用。

### 3.2 数据源连接参数配置
在 `flysync.ini` 中分别配置源端（Master）和目标端（Slave）的连接信息。以下是一个典型的异构同步配置示例（源端MySQL，目标端KingbaseES）：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA相关配置，若为非HA环境可忽略或设为false
repl_ha_cluster_mode=false

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<替换为实际密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 唯一ServerID，需确保全局唯一
property=replicator.extractor.dbms.serverId=1001

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<替换为实际密码>
datasource-type=kingbase
```

**关键说明**：
*   `replication-host/port/user/password`：指向实际的数据库实例地址。
*   `datasource-type`：明确指定数据源类型，KFS据此加载相应的解析插件。
*   `serverId`：必须全局唯一，避免解析冲突。

### 3.3 同步范围与规则配置
默认情况下，KFS会解析所有表对象的DML。若需指定同步范围，可使用 `property` 参数。例如，仅同步 `flysync` 库下的所有表：

```ini
[mysql_master]
# ... 其他配置 ...
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：配置文件中各数据源段（`[mysql_master]`, `[kes_slave]`）参数完整，无语法错误。

## 4. 服务启动与验证测试

### 4.1 执行校验与安装
在启动服务前，必须先执行校验命令，确保配置文件格式正确。

```bash
# 进入KFS安装目录的bin文件夹
cd /opt/kfs/install/bin

# 执行校验，不带任何参数
./fspm validate

# 执行安装，生成运行时配置
./fspm install
```

**验证方法**：`fspm validate` 执行后应无报错输出。`fspm install` 执行后，会在 `profile-script` 指定的路径（如 `~/.bash_profile`）生成环境变量脚本。

### 4.2 启动服务与状态检查
复制 `license.dat` 到安装目录后，启动同步服务。

```bash
# 启动同步服务
./replicator start

# 检查服务状态
./fsrepctl services
```

**预期结果**：
*   查看 `fsrepctl services` 输出，关键服务的 `state` 字段应显示为 **`ONLINE`**。
*   若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `failure_record_file.log` 排查原因。

### 4.3 链路连通性与数据同步验证
1.  **连接测试**：在管控平台或CLI中测试源端和目标端连接，确认返回“Success”。
2.  **全量搬迁**：若需初始搬迁，启动全量任务。企业版支持大表分片与并行解析，可显著提升效率。
3.  **增量同步验证**：
    *   在源端插入测试数据。
    *   观察目标端数据是否同步。
    *   企业版支持最小 **50ms** 的同步延迟，可通过管控平台查看“实时延迟时间”指标。

**验证方法**：
*   执行 `fsrepctl -service replicator status`，确认 `state: ONLINE`。
*   查看管控平台“数据量趋势”图，确认同步数据量随源端写入而增长。
*   检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否保持在低位。

### 4.4 高容错能力验证（可选）
企业版支持断点续传与自动重连。
*   **模拟中断**：重启源端数据库或断开网络。
*   **恢复测试**：恢复后，KFS应自动重连（默认重试5次），并在连接恢复后从断点处继续同步，无需重新全量搬迁。

## 5. 常见问题与最佳实践

### 5.1 高频问题FAQ

### Q：启动时报端口占用错误怎么办？
A：检查RMI（默认11000）和KUFL（默认3112）端口。使用 `netstat -tlnp | grep <port>` 确认占用情况，修改 `flysync.ini` 中的端口号并重启服务。

### Q：源端Kingbase重启后同步中断如何恢复？
A：企业版支持断点续传。重启KFS服务或等待自动重连机制触发，KFS会自动从断点处继续解析日志，无需重新全量搬迁。

### Q：如何查看实时同步延迟和数据量？
A：通过可视化管控平台查看“实时同步速度”、“最大延迟时间”及“数据量趋势”。平台还提供历史/今日累计同步量、日环比等详细指标。

### Q：异构数据源连接失败如何处理？
A：首先检查网络及账号权限。企业版支持连接失败自动重试5次。若仍失败，检查SSL配置（如Oracle场景需加密连接）或数据源驱动兼容性。

### Q：如何限制KFS对源端CPU的影响？
A：企业版支持资源配额。可通过配置调整解析进程数，确保源端CPU占用率保持在5%以内，避免影响业务性能。

### 5.2 最佳实践建议

💡 **建议**：对于大表同步或高并发场景，建议使用**并行解析/入库**功能。企业版支持多处理器、多线程并行处理，并支持小事务合并入库，可显著提升吞吐量并降低对源端的压力。

💡 **建议**：在生产环境中，务必启用**可视化管控平台**的监控告警功能。利用“故障信息”和“成功率”指标设置阈值，一旦发现同步延迟异常或成功率下降，立即介入处理，确保数据一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
