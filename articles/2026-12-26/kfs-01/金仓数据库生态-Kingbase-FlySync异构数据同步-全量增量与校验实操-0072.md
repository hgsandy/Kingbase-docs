# 金仓数据库生态｜Kingbase FlySync异构数据同步：全量增量与校验实操

本文面向已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备、全量搬迁与增量同步配置，到数据一致性校验的完整实操指南。KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于[异构数据源](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)间的实时同步、断点续传与数据校验。

## 1. 操作目标

本指南旨在帮助运维人员掌握 KFS 的核心部署流程。通过本文，您将学会如何配置 KFS 以支持异构数据库（如 Oracle、MySQL 迁移至 KingbaseES）之间的全量搬迁与增量实时同步。重点涵盖基于物理日志解析的增量同步机制配置，以及如何利用 KFS 内置的数据校验功能验证源端与目标端的数据一致性，确保端到端事务级完整性和一致性保护。

## 2. 环境准备

在开始部署前，需确认源端与目标端的环境兼容性。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端，具体兼容性建议向厂商确认。

### 2.1 网络与端口检查

KFS 依赖特定的端口进行进程间通信和数据传输。确保防火墙已开放以下默认端口：

- <strong>RMI 端口</strong>：默认 `11000`，用于服务注册与发现。
- <strong>KUFL 端口</strong>：默认 `3112`，用于内部统一格式的加密跟踪文件传输。

<strong>预期结果</strong>：KFS 服务端与源/目标数据库之间上述端口网络连通，无拦截。

### 2.2 源端日志模式

增量同步基于数据库物理日志解析技术。
- <strong>Oracle 源端</strong>：需确保数据库处于 `ARCHIVELOG` 模式，并启用补充日志（Supplemental Logging）。
- <strong>MySQL 源端</strong>：需启用 `binlog` 且格式为 `ROW`。

## 3. 全量搬迁与增量同步部署

### 3.1 安装与初始化

1. 解压安装包。
2. 在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
3. 执行整行不带参数的校验命令：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：校验通过，无报错信息。

4. 执行安装命令：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：服务组件安装完成，配置文件已写入系统路径。

5. 复制 `license.dat` 到安装目录 `install-directory`。
6. 启动同步服务：
   ```bash
   replicator start
   ```

### 3.2 关键参数配置

在 `flysync.ini` 中，需配置源端抽取与目标端同步参数。以 Oracle 到 KingbaseES 为例：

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
# 指定同步范围，例如仅同步 flysync 模式下的对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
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
replication-password=<占位符>
datasource-type=kingbase
```

<strong>⚠️ 警告</strong>：`property=replicator.filter.replicate.do` 用于控制同步范围，配置错误可能导致数据遗漏或同步无关对象。请根据实际业务需求调整。

### 3.3 验证同步状态

执行以下命令检查服务状态：

```bash
fsrepctl services
```

<strong>预期结果</strong>：看到 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志排查原因。

## 4. 数据校验与一致性验证

KFS 具备内置的数据校验能力，可在同步过程中或完成后验证数据一致性。

### 4.1 启用校验功能

在 `flysync.ini` 的对应服务段中，确保已启用校验相关配置（具体参数视版本而定，通常默认开启或需显式声明）。

### 4.2 执行校验操作

通过 `fsrepctl` 工具触发校验任务：

```bash
fsrepctl check -source <源端标识> -target <目标端标识>
```

<strong>预期结果</strong>：系统开始比对源端与目标端数据。

### 4.3 查看结果与修复

校验完成后，系统会自动生成差异报告。运维人员可查看具体数据差异位置。若发现不一致，KFS 提供相应的修复手段，确保数据最终一致。

<strong>💡 建议</strong>：在生产环境切换前，务必执行一次全量校验，确认无重大差异后再进行业务割接。

## 5. 常见问题与最佳实践

### 5.1 常见问题

<strong>Q: 同步中断或数据库主备切换后，数据会丢失吗？</strong>
A: 不会。KFS 支持断点续传机制。当发生节点故障重启或数据库主备集群切换时，同步软件可自动恢复，确保数据不丢失且保持一致性。

<strong>Q: 如何限制只同步特定的表或 Schema？</strong>
A: 通过配置 `property=replicator.filter.replicate.do` 指定同步范围。例如，设置 `flysync.*` 仅同步 `flysync` 模式下的数据。

### 5.2 最佳实践

- <strong>资源占用控制</strong>：KFS 同步进程对源系统的 CPU 占用率通常控制在 <strong>5%以内</strong>，建议监控源端资源使用情况，避免影响业务性能。
- <strong>性能指标参考</strong>：增量同步极限性能为单个数据源日增归档量 <strong>≤5TB</strong>，最小数据同步延迟可达 <strong>50ms</strong>。全量搬迁速度受网络和目标库写入性能影响，建议在小规模测试中评估具体环境的吞吐量。
- <strong>拓扑选择</strong>：支持一对一、一对多、多对一、级联、双向等多种拓扑结构，可根据异地容灾、数据集中共享等场景灵活组合。

<strong>💡 建议</strong>：对于[大规模数据](https://www.kingbase.com.cn/product/details_552_180037.html)迁移，建议先进行全量搬迁，再开启增量同步以追赶数据，最后进行校验和切换，以降低单次操作风险。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
