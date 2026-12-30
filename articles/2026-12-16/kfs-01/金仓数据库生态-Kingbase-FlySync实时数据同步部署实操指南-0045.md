# 金仓数据库生态｜Kingbase FlySync实时数据同步部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0d4ff440-957f-42fb-b803-b36d10d6df5e.webp)

本文旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师完成实时数据同步链路的部署与验证。KFS基于物理日志解析技术，支持异构数据源之间的大规模增量数据任意方向流转。通过本指南，您可以快速搭建“全量搬迁+实时同步”链路，实现同城/异地灾备或数据库平滑迁移。

## 1. 环境准备与前置检查

在启动部署前，请确保网络与权限满足以下要求。<strong>KFS 是数据同步工具，与 KES（KingbaseES数据库）是不同产品</strong>，部署环境需独立于业务数据库运行。

1.  <strong>网络连通性</strong>：
    *   源端、目标端与 KFS 服务端之间需保持低延迟互通。
    *   <strong>关键端口白名单</strong>：需开放 RMI 端口（默认 `11000`）、KUFL 传输端口（默认 `3112`）。若使用管控平台，需开放 HTTP 端口（默认 `8089`）及服务中心端口（默认 `8090`）。
2.  <strong>源端数据库配置</strong>：
    *   <strong>Oracle</strong>：需开启归档日志（Archive Log），并安装 Logminer 工具或配置无侵入式远程日志解析环境。
    *   <strong>MySQL/KES</strong>：需开启 Binlog/WAL 日志，并确保同步账号具备读取日志及 DDL/DML 操作权限。
3.  <strong>系统依赖</strong>：
    *   确保安装用户（如 `kfs`）拥有 `$HOME` 目录的读写权限。
    *   确认 Java 运行环境（JDK 8/11）已安装且环境变量生效。

## 2. 安装部署流程

KFS 采用命令行工具 `fspm` 进行标准化安装。请严格遵循以下顺序，避免配置遗漏。

### 步骤 1：解压安装包

在安装用户下解压 KFS 安装包，生成标准目录结构。

```bash
# 解压安装包
tar -zxvf kfs_install_package.tar.gz
```

<strong>预期结果</strong>：当前目录下生成 `kfs` 或类似名称的安装目录，包含 `bin`, `lib`, `conf` 等核心子目录。

<strong>验证方法</strong>：
执行 `./bin/fspm --version`，若输出版本号及构建信息，则解压成功。

### 步骤 2：生成配置文件

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置入口，<strong>禁止</strong>使用 `export KFS_HOME` 等环境变量方式配置，所有参数均写入此文件。

<strong>关键配置项说明</strong>：
*   `install-directory`：KFS 安装路径。
*   `rmi-port`：RMI 服务端口，默认 `11000`。
*   `kufl-port`：KUFL 传输端口，默认 `3112`。

<strong>⚠️ 警告</strong>：请勿随意修改默认端口，除非网络策略强制要求。若修改，需确保防火墙及源/目标端配置同步更新。

### 步骤 3：执行安装与校验

使用 `fspm` 工具进行配置校验和安装。

```bash
# 1. 校验配置文件的语法正确性
./bin/fspm validate

# 2. 执行安装，生成 profile-script 并初始化服务
./bin/fspm install
```

<strong>预期结果</strong>：
*   `validate` 执行无报错输出。
*   `install` 执行后，在 `$HOME` 下生成 `.bash_profile` 或类似脚本，并初始化服务目录。

<strong>验证方法</strong>：
检查 `$HOME` 目录下是否生成了 `flysync.ini` 及相关的启动脚本。

### 步骤 4：部署 License

将授权文件 `license.dat` 复制到 KFS 安装目录的指定位置。

```bash
# 假设安装目录为 /opt/kfs/install
cp license.dat /opt/kfs/install/
```

## 3. 实时同步配置详解

KFS 的实时同步依赖于<strong>抽取进程（Extract）</strong>解析源端日志，通过内部加密文件（KUFL）传输，并在<strong>加载进程（Replicator）</strong>端应用。

### 3.1 源端抽取配置（Extract）

在 `flysync.ini` 中配置源端信息。以 MySQL 为例，需指定数据源类型、同步范围及 KUFL 端口。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
*   `serverId`：源端唯一标识，需确保不冲突。

### 3.2 目标端加载配置（Replicator）

配置目标端信息，指向源端 KUFL 地址。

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

<strong>⚠️ 警告</strong>：`master-kufl-port` 必须与源端配置的 `kufl-port` 一致，否则 KUFL 文件无法传输。

### 3.3 高可用（HA）配置（可选）

若需部署高可用集群，需在 `flysync.ini` 和 HA 包 `conf/config.properties` 中分别配置集群信息。

*   <strong>flysync.ini 中</strong>：配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。
*   <strong>config.properties 中</strong>：仅包含 `dataPath`, `groupId`, `nodeId`, `nodeLists` 四个键。

<strong>验证方法</strong>：
确保 `config.properties` 中的 `nodeLists` 与 `flysync.ini` 中的集群列表成员完全一致，不得混列源端和目标端机器。

## 4. 启动与验证

### 步骤 1：启动服务

```bash
# 启动 replicator 服务
./bin/replicator start
```

<strong>预期结果</strong>：服务进程启动，无报错退出。

### 步骤 2：验证同步状态

使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态
./bin/fsrepctl services
```

<strong>预期结果</strong>：
*   状态显示为 `state: ONLINE`。
*   <strong>禁止</strong>使用 `running`、`active` 或 `UP` 等非标准状态词。
*   观察 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否保持在低位。

### 步骤 3：数据一致性验证

1.  在源端执行少量 DML 操作（INSERT/UPDATE/DELETE）。
2.  观察目标端数据是否在 <strong>50ms</strong> 内同步（企业版默认极限延迟指标）。
3.  登录管控平台（默认端口 `8089`），查看“实时同步速度”、“延迟时间”及“成功率”趋势图。

<strong>验证方法</strong>：
若 `state` 为 `ONLINE` 且目标端数据实时变更，则链路部署成功。

## 5. 常见问题（FAQ）

### Q：Extract 进程启动失败，提示日志解析错误？
A：检查源端归档日志是否开启，同步账号是否具备读取日志权限。若为 Oracle，确认 Logminer 组件已安装且配置正确。

### Q：同步延迟高，超过 50ms 基准？
A：检查网络带宽是否饱和，KUFL 文件传输是否受阻。同时检查源端数据库 CPU 占用率，KFS 同步进程对源系统 CPU 占用率应控制在 <strong>5% 以内</strong>，若源端负载过高会导致延迟增加。

### Q：全量搬迁完成后，实时同步未开始？
A：确认全量搬迁任务状态为“完成”，且 Extract 进程已正确切换到增量解析模式。检查 `flysync.ini` 中 `replication-host` 和端口是否正确指向源端。

### Q：管控平台无法查看实时同步速度？
A：检查 RMI 端口（默认 `11000`）是否通畅，KFS 服务是否已注册到管控中心。确认管控平台端口（默认 `8089`）未被防火墙拦截。

### Q：异构源（如 Oracle）同步时报错“DDL not supported”？
A：确认当前 KFS 版本是否支持 DDL 同步。若不支持，需在 `flysync.ini` 中过滤 DDL 操作，或检查源端 DDL 解析配置是否正确。

## 6. 最佳实践

💡 <strong>建议采用“先全量、后增量”策略</strong>：先完成存量数据搬迁，再启动实时同步，可避免大量历史数据冲击实时链路，确保数据一致性。

💡 <strong>利用断点续传特性</strong>：KFS 支持断点续传及自动恢复。在维护窗口重启服务后，无需重新全量同步，系统会自动从断点处继续，<strong>RPO 可控制在秒级</strong>（具体取决于日志保留策略）。

💡 <strong>资源隔离</strong>：确保同步进程与源库业务进程资源隔离，避免同步任务占用过多 I/O 或 CPU，影响核心业务性能。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
