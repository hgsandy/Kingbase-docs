# 金仓数据库生态｜电科金仓异构数据同步软件KFS配置指南：Oracle RAC One Node源端部署与优化

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师在 **Oracle RAC One Node** 架构下，完成 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 源端捕获进程（Capture Agent）的安装、配置与验证。RAC One Node 是运行在 Oracle RAC 集群上的单实例数据库，其架构特殊性要求我们在配置同步链路时，必须关注集群资源漂移对日志路径的影响，并确保 KFS 能稳定读取归档日志。

**适用环境**：
- 源端数据库：Oracle RAC One Node（版本 10g/11g/12c/19c）
- 同步软件：**电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 企业版 V1R6C4 及以上版本
- 操作系统：Linux（CentOS 7/RedHat 7 及以上）

## 1. 操作目标与环境准备

### 1.1 本文适用范围

在异构数据同步场景中，Oracle RAC One Node 因其“单实例运行在集群上”的特性，常被用于需要高可用但负载相对集中的业务场景。KFS 企业版自 **V1R6C4** 版本起正式支持 Oracle RAC One Node 作为源端或目标端数据源。在此之前，KFS 主要支持标准 RAC 多实例或单机模式，因此版本兼容性是首要确认项。

本文档适用于以下场景：
1. 将 Oracle RAC One Node 中的业务数据实时同步至金仓数据库（KingbaseES）或其他异构数据库。
2. 在 Oracle 11.2.0.4 及以上版本环境中，基于 ASM 存储或文件系统存储进行日志捕获配置。
3. 需要确保在 RAC One Node 发生资源漂移（Failover）时，同步链路仍能通过服务名（Service Name）自动重连，减少人工干预。

### 1.2 系统与环境前置检查清单

在开始安装前，请逐项核对以下环境条件，确保源端 Oracle 数据库满足 KFS 捕获进程的运行要求。

- **Oracle 版本检查**：确认源端 Oracle 版本在支持矩阵内（10g/11g/12c/19c）。
- **归档模式检查**：数据库必须处于 `ARCHIVELOG` 模式。
- **补充日志检查**：必须启用最小补充日志（Minimal Supplemental Logging），以确保捕获进程能识别行变更。
- **用户权限检查**：KFS 安装用户需具备对 Oracle 归档日志目录的读取权限，或属于 `oinstall`/`dba` 组以访问 ASM 实例。
- **网络连通性**：确保 KFS 服务器与 Oracle 数据库服务器之间的网络互通，特别是 RMI 和 KUFL 端口。

## 2. 安装部署：源端捕获进程配置

### 2.1 创建 KFS 运行用户及目录

在 Linux 系统上创建专用的 KFS 运行用户，并规划好安装目录。建议避免使用 root 用户直接运行 KFS 服务，以符合安全最佳实践。

```bash
# 1. 创建用户组
groupadd kfs

# 2. 创建用户，指定家目录
useradd -g kfs -d /home/kfs -s /bin/bash kfs

# 3. 设置密码
passwd kfs

# 4. 创建安装目录
mkdir -p /opt/kfs/install
chown -R kfs:kfs /opt/kfs
chmod -R 755 /opt/kfs
```

### 2.2 安装 KFS 源端组件（Capture Agent）

使用 `kfs` 用户登录，解压安装包并执行安装脚本。此步骤将部署捕获进程所需的二进制文件及基础配置框架。

```bash
# 切换到 kfs 用户
su - kfs

# 进入安装包所在目录
cd /path/to/installer

# 解压安装包（假设文件名为 KFS_Enterprise_Linux_x64.tar.gz）
tar -zxvf KFS_Enterprise_Linux_x64.tar.gz -C /opt/kfs/install/

# 执行安装脚本
cd /opt/kfs/install/bin
./install.sh
```

**预期结果**：
- 安装脚本执行完毕，无报错信息。
- `/opt/kfs/install` 目录下生成完整的程序文件结构，包括 `bin`、`conf`、`lib` 等目录。

### 2.3 验证安装完整性

安装完成后，通过检查关键二进制文件是否存在来验证安装状态。

```bash
# 检查关键命令是否存在
ls -l /opt/kfs/install/bin/fspm
ls -l /opt/kfs/install/bin/fsrepctl
```

**预期结果**：
- `fspm` 和 `fsrepctl` 文件存在且可执行。
- 执行 `./fspm --version` 应返回正确的版本号，确认是否为 V1R6C4 或更高版本。

## 3. 配置步骤：RAC One Node 专项适配

### 3.1 关键配置文件 `flysync.ini` 参数说明

KFS 的核心配置通过 `flysync.ini` 文件管理。在 RAC One Node 环境下，需特别注意 `replication-host` 和 `replication-port` 的配置，建议优先使用服务名解析，以应对节点漂移。

以下是一个典型的源端捕获进程配置片段示例（基于 Oracle 11.2.0.4 + ASM 场景）：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
# RMI 端口默认 11000，用于 KFS 内部组件通信
rmi-port=11000
# KUFL 端口默认 3112，用于捕获进程与源数据库交互
kufl-port=3112

[oracle_source]
role=master
# 源端数据库 IP 或服务名
master=DB_HOST
members=DB_HOST
# 捕获进程监听端口
kufl-port=3112
# 源数据库连接信息
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<your_password>
datasource-type=oracle
# 指定 Oracle 配置文件路径（如 tnsnames.ora 所在目录）
datasource-oracle-conf=/opt/oracle/product/11.2.0/dbhome_1/network/admin/tnsnames.ora
# 启用异构主库支持
enable-heterogeneous-master=true
# 过滤规则：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 服务器 ID，需唯一
property=replicator.extractor.dbms.serverId=1001
```

### 3.2 Oracle 侧前置配置（归档与日志权限）

在 Oracle 数据库中执行以下 SQL 语句，确保数据库处于正确的归档和日志模式。

```sql
-- 1. 检查归档模式
SELECT log_mode FROM v$database;
-- 预期结果：ARCHIVELOG

-- 2. 启用补充日志（Minimal Supplemental Logging）
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;

-- 3. 创建同步用户并授权
CREATE USER sync_user IDENTIFIED BY <password>;
GRANT CONNECT, RESOURCE TO sync_user;
GRANT SELECT ANY TABLE TO sync_user;
GRANT SELECT ANY DICTIONARY TO sync_user;
-- 若使用 ASM，需确保 sync_user 能通过 ASM 实例访问日志，或通过文件系统权限配置
```

**⚠️ 警告**：
- 修改 Oracle 数据库参数（如 `archive_log_dest`）前，请务必备份当前配置。
- 确保 `sync_user` 的密码符合 Oracle 复杂度要求，并在 `flysync.ini` 中使用占位符或加密方式存储，避免明文泄露。

### 3.3 端口规划与防火墙策略

KFS 在 RAC One Node 环境下主要涉及两个关键端口：**RMI 端口（默认 11000）** 和 **KUFL 端口（默认 3112）**。请确保防火墙允许这些端口的通信。

- **RMI 端口 (11000)**：用于 KFS 管控平台、服务中心与捕获进程之间的通信。
- **KUFL 端口 (3112)**：用于捕获进程与源数据库之间的日志读取交互。

**防火墙配置示例（iptables）**：

```bash
# 允许 KFS 服务器访问 Oracle 源端的 RMI 和 KUFL 端口
iptables -A INPUT -p tcp --dport 11000 -j ACCEPT
iptables -A INPUT -p tcp --dport 3112 -j ACCEPT

# 若 KFS 管控平台在其他服务器，需确保源端能访问管控平台的 8089 端口
iptables -A INPUT -p tcp --dport 8089 -j ACCEPT
```

**预期结果**：
- 使用 `telnet <oracle_ip> 11000` 和 `telnet <oracle_ip> 3112` 测试连通性，应显示连接成功。
- 注意：HA 部署示例中可能涉及 8081 等端口，那是节点 ID 通信端口，非 KFS 默认通信端口，请勿混淆。

## 4. 验证测试：同步链路连通性检查

### 4.1 检查捕获进程状态

配置完成后，启动捕获进程并检查其状态。

```bash
# 切换到 kfs 用户
su - kfs

# 启动捕获进程
cd /opt/kfs/install/bin
./fsrepctl start -service oracle_source

# 检查服务状态
./fsrepctl status -service oracle_source
```

**预期结果**：
- 命令输出中应包含 `state: ONLINE`。
- 若状态为 `OFFLINE` 或 `ERROR`，请检查 `/opt/kfs/install/logs/fsrepsvc.log` 日志文件，排查网络或权限问题。

### 4.2 验证数据同步延迟

通过 KFS 管控平台或命令行工具，观察同步进度和延迟。

```bash
# 查看同步进度
./fsrepctl show -service oracle_source
```

**预期结果**：
- `appliedLastSeqno` 字段应随 Oracle 日志生成而递增。
- `appliedLatency` 应保持在较低水平（具体数值取决于网络和业务负载）。
- 在管控平台“源端管理”页面，应看到源端状态为“已就绪”或“同步中”。

## 5. 常见问题与快速解决方案

### Q: 我的 KFS 版本是 V1R5C2，能否直接支持 Oracle RAC One Node 源端？
**A:** 不支持。根据官方文档，KFS 从 **V1R6C4** 版本开始才正式支持 Oracle RAC One Node 架构。请升级至 V1R6C4 或更高版本，或查阅该版本的特定兼容性补丁说明。

### Q: 在 RAC One Node 环境中，KFS 捕获进程的 RMI 和 KUFL 端口默认是多少？需要手动修改吗？
**A:** 默认情况下，KFS 的 **RMI 端口为 11000**，**KUFL 端口为 3112**。除非您的环境中这两个端口已被其他服务占用，否则无需手动修改。请注意，某些 HA 部署示例中可能提及 8081 等端口，那是节点 ID 通信端口，非 KFS 默认通信端口，请勿混淆。

### Q: Oracle RAC One Node 使用 ASM 存储，KFS 安装用户需要具备哪些特殊权限才能读取日志？
**A:** KFS 安装用户（通常为 `kfs` 用户）需要被添加到 Oracle 的 `oinstall` 或 `dba` 组中，或者显式授予对 ASM 磁盘组或 ASM 实例的读取权限。具体需确保该用户能访问 Oracle 的归档日志路径（如果是文件系统）或通过 ASM 实例访问 Redo/Archive 日志。建议在 Oracle 侧执行 `chown` 和 `chmod` 确保 KFS 用户有读取权限。

### Q: 如何验证 KFS 已经成功连接到 RAC One Node 的日志流并准备开始同步？
**A:** 启动 KFS 捕获进程后，登录 KFS 管控平台，查看“源端管理”或“捕获进程”列表。如果状态显示为 **“已就绪”** 或 **“Running”**，且“最后读取 SCN/位置”随 Oracle 日志生成而递增，则说明连接正常。也可通过命令行执行 `fsrepctl status` 相关命令查看实时日志读取指针。

### Q: RAC One Node 发生资源漂移（Failover）到新节点时，KFS 同步会中断吗？如何配置以减少影响？
**A:** RAC One Node 的漂移可能导致日志路径变化。KFS 通常配置为监听 Oracle 实例而非固定 IP。建议确保 KFS 配置中使用的连接字符串（TNS）指向服务名（Service Name）而非固定实例名，以便在漂移后自动解析到新节点。同时，建议在 Oracle 侧配置 `log_archive_dest` 为集群共享存储，避免漂移后 KFS 因找不到本地日志路径而报错。

## 6. 最佳实践建议

### 6.1 RAC One Node 故障转移期间的同步连续性建议

为确保在 RAC One Node 发生资源漂移时同步链路的连续性，建议采取以下措施：

1.  **使用服务名连接**：在 `flysync.ini` 中，`replication-host` 应配置为 Oracle 的服务名（Service Name），而非具体的实例名或固定 IP。这样当资源漂移到新节点时，TNS 解析会自动指向新节点的 IP。
2.  **共享存储归档**：确保 Oracle 的归档日志存储在集群共享存储（如 ASM 磁盘组或 NFS）上，而非本地磁盘。这样无论实例运行在哪台节点，KFS 都能通过共享存储访问到最新的归档日志。
3.  **监控与告警**：配置 KFS 管控平台对同步延迟和状态进行监控。一旦检测到 `state` 变为 `OFFLINE` 或延迟超过阈值，立即触发告警，以便运维人员快速介入。
4.  **定期验证**：定期执行同步链路验证测试，模拟节点故障，确认 KFS 能否自动重连并继续同步。

**💡 建议**：在生产环境部署前，务必在测试环境中模拟 RAC One Node 的 Failover 场景，验证 KFS 的自动重连能力，确保同步业务的高可用性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
