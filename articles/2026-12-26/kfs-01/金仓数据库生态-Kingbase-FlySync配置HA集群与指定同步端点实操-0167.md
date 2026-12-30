# 金仓数据库生态｜Kingbase FlySync配置HA集群与指定同步端点实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6f55892a-43da-4bd6-8c0a-944d59f3403e.webp)

本文旨在指导已采购 <strong>电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，完成高可用（HA）集群的部署配置，并精确指定源端与目标端的数据库连接端点及同步范围。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，其核心能力在于异构数据源的[实时同步](https://www.kingbase.com.cn/product/details_552_584.html)、断点续传与校验修复。

操作环境要求：
- <strong>操作系统</strong>：Linux（CentOS 7+ / RedHat 8+ / Kylin V10 等主流发行版）。
- <strong>前置依赖</strong>：确保源端与目标端数据库网络互通，防火墙已放行 KFS 服务端口及数据库监听端口。
- <strong>权限要求</strong>：使用具备 sudo 权限的安装用户（如 `kfsadmin`）执行操作。

## 操作目标与环境准备

本章节明确操作目标，并列出环境检查清单，确保后续 HA 集群配置与端点指定顺利执行。

### 1.1 操作目标：配置 KFS HA 集群及指定同步端点

本次操作的核心目标包括：
1.  <strong>部署 HA 集群</strong>：配置至少 2 台物理节点加 1 个虚拟节点的 HA 集群，确保在节点故障时自动切换，保障同步链路高可用。
2.  <strong>指定同步端点</strong>：在配置文件中精确填写源端和目标端的数据库 IP、端口及认证信息。
3.  <strong>控制同步范围</strong>：通过过滤参数指定需要同步的数据库或表，避免全量同步带来的性能损耗。

### 1.2 环境要求：系统依赖与前置检查清单

在开始安装前，请执行以下检查：
- <strong>网络连通性</strong>：确保 KFS 各节点间、KFS 与源/目标数据库间 TCP 连接正常。
- <strong>端口规划</strong>：
    - <strong>管控平台默认端口</strong>：8089
    - <strong>服务中心默认端口</strong>：8090
    - <strong>比对服务默认端口</strong>：8091
    - <strong>RMI/JMX 端口</strong>：11000/11001
    - <strong>KUFL 端口</strong>：3112/3113
    - ⚠️ <strong>注意</strong>：示例配置中出现的 <strong>8081</strong> 仅为 HA 集群通信的示例端口，并非官方默认端口。实际部署中若使用 8081，需确保该端口未被其他服务占用，并在配置中保持一致。

## 安装部署与 HA 集群配置

本章节介绍 KFS 软件的安装流程及 HA 集群的核心配置。

### 2.1 解压与安装 KFS 软件

使用 `tar` 命令解压 HA 安装包到指定目录。

```bash
# 假设安装包名为 KingbaseFlySync-V002R002Bxxxx-ha.tar.gz
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz -C /opt/kfs/
```

解压后，进入安装目录，创建配置文件 `flysync.ini`。

```bash
cd /opt/kfs/install
vi flysync.ini
```

⚠️ <strong>警告</strong>：请勿随意修改 `install-directory` 路径，否则可能导致服务启动失败。

### 2.2 配置 HA 集群节点列表 (`nodeLists`)

HA 集群配置分为源端集群和目标端集群。需确保 `config.properties` 中的 `nodeLists` 与 `flysync.ini` 中的 `repl_ha_*_cluster_server_lists` 保持一致。

<strong>目标端 `flysync.ini` 配置示例（[defaults] 段）：</strong>

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式开启
repl_ha_cluster_mode=true
# 目标端本地集群配置
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群节点列表：IP:PORT::PRIORITY
# 示例端口 8081 仅为示例，实际请根据规划配置
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
# 目标端节点 ID
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置（用于发现源端 HA 节点）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>目标端 `config.properties` 配置示例（位于 HA 包 conf 目录）：</strong>

```properties
dataPath=../data
groupId=kfsha_target
# 当前节点 ID
nodeId=DB_HOST:8081::100
# 集群所有节点列表，必须与 flysync.ini 中的 local 列表一致
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

💡 <strong>建议</strong>：HA 集群至少需要 2 台物理机器加 1 个虚拟节点（端口写 `-1`，如 `DB_HOST:-1::0`）参与仲裁。虚拟节点只参与选主，不承载同步任务。若未达到半数节点在线，HA 不会发生主备切换。

### 2.3 关键参数说明与版本适配性

- <strong>`repl_ha_local_cluster_server_lists`</strong>：目标端 HA 集群成员列表。
- <strong>`repl_ha_master_cluster_server_lists`</strong>：源端 HA 集群成员列表。
- <strong>`nodeId` / `nodeLists`</strong>：仅出现在 `config.properties` 中，用于 HA 内部通信标识。

<strong>版本适配提示</strong>：
KFS 版本序列与数据库产品相互独立。本文配置适用于 V002R002B 及以上版本。具体兼容性建议向厂商确认，不同版本间配置语法可能略有差异，请以官方文档为准。

## 指定同步端点与范围配置

本章节详细讲解如何配置源端和目标端的数据库连接信息，以及同步范围的过滤规则。

### 3.1 配置源端数据库连接端点 (IP/Port)

在 `flysync.ini` 中定义源端数据库实例。以 MySQL 为例：

```ini
[mysql_master]
role=master
# 源端主库 IP
master=DB_HOST
# 源端集群成员 IP
members=DB_HOST
# KUFL 端口，用于源端捕获数据
kufl-port=3112
# 数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
# 源端数据库配置文件路径
datasource-mysql-conf=/etc/my.cnf
# 开启异构主库支持
enable-heterogeneous-master=true
```

### 3.2 配置目标端数据库连接端点 (IP/Port)

在 `flysync.ini` 中定义目标端数据库实例。以 KingbaseES 为例：

```ini
[kes_slave]
role=slave
# 关联的源端 master 节点
master=DB_HOST
# 源端 KUFL 端口
master-kufl-port=3112
# 目标端集群成员 IP
members=DB_HOST
# 目标端 KUFL 端口
kufl-port=3113
# 数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

💡 <strong>建议</strong>：`replication-host` 和 `replication-port` 是 KFS 同步线程连接目标库的实际地址。若目标库为 HA 架构，建议指向 VIP 或负载均衡地址，以确保故障切换后同步链路不断。

### 3.3 指定同步范围 (库/表过滤)

KFS 支持通过 `property` 参数精确控制同步范围。默认情况下，KFS 可能同步所有库表，建议显式指定。

```ini
[mysql_master]
# ... 其他配置 ...
# 指定同步范围：flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

- <strong>`property=replicator.filter.replicate.do`</strong>：控制同步的对象范围。
    - `flysync.*`：同步 `flysync` 库下的所有表。
    - `flysync.t_user`：仅同步 `t_user` 表。
    - `flysync.t_*`：同步 `flysync` 库下以 `t_` 开头的表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围必须通过 `replicator.filter.replicate.do` 配置。

## 验证测试与链路确认

配置完成后，需按步骤验证 HA 状态及同步链路。

### 4.1 验证 HA 集群状态

1.  <strong>启动服务</strong>：

    ```bash
    cd /opt/kfs/install
    # 复制 license.dat 到 install-directory
    cp license.dat /opt/kfs/install/
    # 启动 replicator
    ./bin/replicator start
    ```

2.  <strong>检查服务状态</strong>：

    ```bash
    # 查看服务状态，应显示 state: ONLINE
    ./bin/fsrepctl services
    ```

    预期输出示例：
    ```text
    service_name: replicator
    state: ONLINE
    appliedLastSeqno: 12345
    appliedLatency: 0ms
    ```

    💡 <strong>建议</strong>：若状态为 `OFFLINE` 或 `ERROR`，请检查 `/opt/kfs/install/log/fsrepsvc.log` 和 `/opt/kfs/install/log/replicator-user.log` 获取详细错误信息。

3.  <strong>等待状态稳定</strong>：

    ```bash
    # 等待 replicator 进入 ONLINE 状态，最长等待 300 秒
    ./bin/fsrepctl wait -state ONLINE -limit 300
    ```

### 4.2 验证数据同步链路

1.  <strong>源端插入测试数据</strong>：

    ```sql
    -- 在源端 MySQL flysync 库中插入测试数据
    INSERT INTO flysync.t_test (id, name) VALUES (1, 'test_kfs');
    ```

2.  <strong>目标端查询验证</strong>：

    ```sql
    -- 在目标端 KingbaseES flysync 库中查询
    SELECT * FROM flysync.t_test WHERE id = 1;
    ```

    预期结果：应能查询到 `id=1, name='test_kfs'` 的记录。

3.  <strong>检查延迟</strong>：

    通过 `fsrepctl services` 查看 `appliedLatency`，正常同步延迟应在毫秒级。

## 常见问题与最佳实践

### 5.1 高频问题解答 (FAQ)

### Q：KFS HA 集群节点配置格式是什么？
A：节点格式为 `IP:PORT::PRIORITY`。例如 `DB_HOST:8081::100`。其中 `PORT` 为示例端口 8081 或实际规划端口，`PRIORITY` 为优先级数字，越大越优先。

### Q：配置源端/目标端数据库连接时，IP和端口参数分别是什么？
A：源端使用 `master` 和 `kufl-port` 定义集群节点，使用 `replication-host` 和 `replication-port` 定义数据库连接。目标端同理，使用 `replication-host` 和 `replication-port` 连接目标库。

### Q：如何指定只同步特定的数据库或表？
A：在对应数据源段（如 `[mysql_master]`）添加参数 `property=replicator.filter.replicate.do=库名.表名`。例如 `property=replicator.filter.replicate.do=flysync.t_user`。

### Q：配置文件中使用的 8081 端口是默认端口吗？
A：不是。8081 仅为 HA 集群通信的示例端口。KFS 管控平台默认端口为 8089，服务中心为 8090，比对服务为 8091。KUFL 端口默认通常为 3112/3113。请根据实际规划配置端口，并确保防火墙放行。

### Q：如何验证 HA 集群是否正常工作？
A：执行 `fsrepctl services` 查看服务状态是否为 `ONLINE`，并检查 `appliedLastSeqno` 是否持续增长。若状态为 `ERROR`，请检查日志文件 `fsrepsvc.log`。

### 5.2 项目经验最佳实践

1.  <strong>HA 节点数量</strong>：务必保证 HA 集群满足多数派原则。至少 2 台物理节点 + 1 个虚拟节点（仲裁节点），确保在单点故障时仍能选主。
2.  <strong>端口一致性</strong>：`flysync.ini` 中的 `repl_ha_*_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出<strong>完全相同</strong>的节点集合，不得一处 1 台、另一处 2 台。
3.  <strong>源/目标隔离</strong>：目标端 `local` 列表仅放目标集群成员，`master` 列表仅放源集群成员，两者不得混列。
4.  <strong>恢复参数调整</strong>：默认恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。若网络抖动频繁，可适当增加 `repl_auto_recovery_delay_interval`，但需根据实际场景调整，手册中的 100/10s/300s 仅为示例值。
5.  <strong>日志监控</strong>：定期监控 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，及时发现同步异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
