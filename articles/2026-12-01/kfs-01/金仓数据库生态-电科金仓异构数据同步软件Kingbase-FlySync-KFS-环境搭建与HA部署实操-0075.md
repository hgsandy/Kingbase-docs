# 金仓数据库生态｜电科金仓异构数据同步软件Kingbase FlySync（KFS）环境搭建与HA部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9e8f9cde-d3e8-4c12-9123-c8b465dfc7a9.webp)

本文旨在为DBA和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操指南。通过本文，您将掌握在Linux环境下完成KFS安装、HA高可用集群配置及验证同步链路的方法。KFS是一款基于增量日志解析技术的异构数据同步软件，支持从多种主流关系型数据库、开源数据库、云数据库及消息队列进行实时数据复制与初始搬迁。其核心优势在于支持端到端的事务级数据完整性、高容错断点续传以及丰富的同步拓扑结构。

## 1. 操作目标

### 1.1 本文目标与适用场景
本文档适用于已采购KFS的企业级用户，主要解决以下场景下的部署难题：
*   **同城/异地灾备**：构建高可用数据同步链路，确保业务连续性。
*   **数据库平滑迁移/升级**：实现源数据库到目标数据库的无感迁移。
*   **数据集中共享与分发**：支持一对多、多对一等复杂拓扑结构的数据流转。

**适用环境**：Linux操作系统，已安装Java运行环境（JRE/JDK），网络互通，且源端与目标端数据库已开启必要日志（如WAL/Redo Binlog）。

### 1.2 前置条件检查清单
在开始安装前，请确保满足以下条件：
1.  **服务器资源**：建议至少2台服务器用于HA部署，每台服务器需具备足够的CPU和内存资源。
2.  **用户权限**：使用具有sudo权限的非root用户（如`kfs_user`）进行操作，避免使用root直接运行服务。
3.  **网络端口**：确保防火墙已开放关键端口（详见第4节），包括RMI端口、KUFL端口、管控平台端口及HA通信端口。
4.  **数据库配置**：源端数据库需开启归档日志，并创建专用的同步账号，赋予读取日志及DDL/DML权限。

## 2. 环境准备

### 2.1 系统与环境要求
KFS对操作系统内核版本有一定要求，建议使用CentOS 7.6+、RedHat 7.6+或Ubuntu 18.04+。确保系统时区一致，且NTP时间同步正常，以避免同步延迟计算误差。

### 2.2 数据库源端/目标端配置要求
KFS支持多种异构数据源。源端需开启日志解析功能：
*   **主流关系型数据库**：需开启相应的日志模式（如Archive Log、Binlog或WAL），并配置 supplemental log data 或逻辑复制参数。
*   **开源数据库**：需开启Binlog或WAL日志，格式为ROW或MIXED。

**目标端**需确保表结构一致，若为异构同步，KFS会自动进行类型映射，但建议手动校验关键字段的兼容性。

### 2.3 依赖项检查
安装前请确认系统已安装`unzip`、`tar`等基础解压工具，以及`netstat`或`ss`用于端口检查。

## 3. 安装部署

### 3.1 下载与解压安装文件
从官方渠道获取KFS安装包（如`flysync-xxxx-ha.tar.gz`），并将其上传至目标服务器。

```bash
# 创建安装目录
mkdir -p /opt/kfs/install

# 解压安装包
tar -zxvf flysync-xxxx-ha.tar.gz -C /opt/kfs/install/
```

### 3.2 初始化KFS用户与环境变量
创建专用用户并配置环境变量，确保后续命令可执行。

```bash
# 创建用户（若不存在）
useradd -m kfs_user
passwd kfs_user

# 配置环境变量
cat >> ~/.bash_profile << EOF
export PATH=<install-directory>/bin:$PATH
EOF

source ~/.bash_profile
```

### 3.3 安装KFS基础服务
使用`fspm`工具进行安装。此步骤会初始化基础目录结构。

```bash
# 进入安装目录
cd /opt/kfs/install

# 执行安装
fspm install
```

**预期结果**：安装程序自动创建`bin`、`conf`、`data`等目录，并生成默认配置文件。

## 4. 配置步骤（含HA部署）

### 4.1 关键配置文件解析与修改
KFS的核心配置位于`flysync.ini`。需根据实际网络环境修改以下关键参数：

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

**关键点**：
*   `rmi-port`：RMI服务端口，默认11000。
*   `repl_ha_local_cluster_server_lists`：目标端集群节点列表，格式为`IP:端口::优先级`。
*   `repl_ha_master_cluster_server_lists`：源端集群节点列表。

### 4.2 HA高可用集群配置（KFS-HA）
HA部署需配置`config.properties`，该文件位于HA包的`conf`目录下。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**⚠️ 警告**：
1.  **端口冲突**：HA节点间通信默认使用**8081**端口（示例值），请确保该端口未被其他服务占用。管控平台默认HTTP端口为8089，服务中心为8090，比对服务为8091，请勿混淆。
2.  **节点数量**：HA集群至少需要2台物理机器加1个虚拟节点。虚拟节点端口应设为`-1`（如`DB_HOST:-1::0`），仅参与仲裁，不承载同步。
3.  **成员一致性**：`nodeLists`必须列出集群全部节点，且与`flysync.ini`中的`repl_ha_*_server_lists`成员集合完全一致，不得混列源端和目标端节点。

### 4.3 同步拓扑与过滤规则配置
在`flysync.ini`中定义源端和目标端角色。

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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**说明**：
*   `kufl-port`：KUFL服务端口，默认3112。
*   `property=replicator.filter.replicate.do`：用于控制同步范围。示例中`flysync.*`表示仅同步`flysync`库下的所有表。默认解析所有表对象的DML，可通过此参数精确过滤。

### 4.4 启动服务与端口验证
配置完成后，需验证配置合法性并启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 复制License文件
cp license.dat /opt/kfs/install/

# 3. 启动同步服务
replicator start

# 4. 验证服务状态
fsrepctl services
```

**预期结果**：执行`fsrepctl services`后，应看到各服务的`state: ONLINE`。

## 5. 验证测试

### 5.1 基础服务状态检查
通过`fsrepctl`命令检查服务状态。

```bash
fsrepctl -service replicator status
```

**预期结果**：输出中包含`state: ONLINE`，且`appliedLastSeqno`数值持续增长，表示同步正在工作。

### 5.2 可视化管控平台登录验证
访问管控平台地址：`http://<KFS_IP>:8089`。使用默认管理员账号登录，查看“同步链路”页面。

**关键点**：若页面加载缓慢，请检查服务器带宽及管控平台端口（8089）是否被防火墙拦截。

### 5.3 端到端数据同步链路验证
在源端插入测试数据，观察目标端是否实时出现。

```sql
-- 源端执行
INSERT INTO test_table (id, name) VALUES (1, 'test_kfs');

-- 目标端查询
SELECT * FROM test_table WHERE id = 1;
```

**预期结果**：目标端应在秒级内返回插入的数据。若使用异构同步，请检查字段类型映射是否正确。

## 6. 常见问题

### Q：KFS HA部署中，节点间通信端口默认是多少？如果与其他服务冲突如何修改？
**A**：HA节点间通信端口在配置示例中为**8081**（格式`IP:8081::优先级`）。若冲突，需在`flysync.ini`的`repl_ha_*_server_lists`及`config.properties`的`nodeLists`中统一修改为可用端口，并确保防火墙开放。

### Q：如何配置KFS仅同步特定库或特定表的DML变更，而不同步全量数据？
**A**：修改`flysync.ini`中的`property=replicator.filter.replicate.do`参数。例如，设置为`property=replicator.filter.replicate.do=db1.table1,db2.*`，即可仅同步指定库表。

### Q：安装KFS时，RMI端口（11000）和KUFL端口（3112）的作用及修改方法是什么？
**A**：RMI端口用于服务间远程调用，KUFL端口用于日志捕获服务通信。修改方法是在`flysync.ini`的`[defaults]`段修改`rmi-port`，在各数据源段修改`kufl-port`。

### Q：如何登录KFS可视化管控平台？默认端口是多少？
**A**：默认管控平台HTTP端口为**8089**。浏览器访问`http://<IP>:8089`，使用默认管理员账号登录。

### Q：在异构同步中，DDL语句是否默认支持？如何验证同步链路正常？
**A**：KFS支持丰富的数据类型及相关操作（包括DDL）。验证链路正常的方法是检查`fsrepsvc.log`日志是否有报错，并通过`fsrepctl services`查看`state: ONLINE`及`appliedLatency`延迟值。

## 7. 最佳实践

### 7.1 性能调优建议
*   **恢复参数**：默认恢复尝试次数为30次，延迟间隔60秒，重置间隔300秒。若网络不稳定，可适当增加`repl_auto_recovery_max_attempts`。
*   **带宽管理**：在`flysync.ini`中配置带宽限制，避免同步流量冲击业务网络。

### 7.2 安全与权限管理
*   **密码安全**：`replication-password`建议使用环境变量或加密存储，避免明文硬编码。
*   **最小权限**：同步账号仅授予读取日志及目标端写入权限，禁止授予`DROP`或`TRUNCATE`等高危权限。

### 7.3 监控与告警配置
*   **日志监控**：重点监控`fsrepsvc.log`和`failure_record_file.log`，设置错误级别告警。
*   **延迟告警**：监控`appliedLatency`，若延迟超过阈值（如10秒），触发告警通知运维人员。

**💡 建议**：在生产环境部署前，务必在测试环境进行**全链路压测**，验证不同数据量下的同步延迟及HA切换时间，确保满足业务RTO/RPO要求。具体兼容性建议向厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
