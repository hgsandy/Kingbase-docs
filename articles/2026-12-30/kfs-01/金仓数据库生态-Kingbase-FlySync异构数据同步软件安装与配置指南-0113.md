# 金仓数据库生态｜Kingbase FlySync异构数据同步软件安装与配置指南

![文章示意图](https://ewidget.top/media/dc7a5b5769c1fec01685af67.png)

本文档旨在指导运维工程师在主流操作系统（如麒麟、Linux、Windows）下完成<strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong>的安装与配置。KFS是一款面向异构数据平台间实现实时、增量数据同步的工具类产品，主要采用物理日志解析技术，解决不同数据平台间的数据任意方向按需流转问题。通过本文，您将掌握从环境准备、组件安装、参数配置到链路验证的全流程操作，确保数据同步环境稳定运行。

## 1. 操作目标

### 1.1 文档适用范围
本指南适用于已采购KFS的DBA和运维工程师，用于在<strong>中标麒麟、银河麒麟、其他Linux及[Windows](https://docs.kingbase.com.cn/cn/KES-V9R1C10/quick_start/install/IOS-INSTALL)</strong>操作系统上搭建异构数据同步环境。KFS支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构，具备与这些版本服务器和管理工具之间的无缝互操作能力。

### 1.2 核心能力简述
KFS具备数据初始搬迁能力和实时数据复制能力，支持断点续传。其核心能力包括：
- <strong>异构同步</strong>：支持多种同步拓扑结构（一对一、一对多、多对一、级联等），覆盖同城/异地容灾、数据平滑升级替换、数据集中共享与分发等场景。
- <strong>一致性保障</strong>：支持数据一致性比对和修复，同步结果自动校验，提供可视化管控平台监控拓扑、状态及速率。
- <strong>高性能解析</strong>：企业版支持多处理器、多线程并行解析与入库，同步进程对源系统CPU占用率在5%以内，支持最小数据同步延迟50ms。

## 2. 环境准备

### 2.1 操作系统与硬件要求
在开始安装前，请确认目标服务器已安装以下操作系统之一：
- <strong>国产操作系统</strong>：中标麒麟、银河麒麟（需确认为兼容版本）。
- <strong>通用操作系统</strong>：主流Linux发行版（如CentOS、Ubuntu等）、Windows Server。
- <strong>硬件架构</strong>：X86系列、龙芯、飞腾、鲲鹏等国产CPU架构。

### 2.2 依赖项与前置检查清单
- <strong>用户权限</strong>：建议使用非root用户（如`kfs_user`）进行安装，并确保该用户对安装目录具有读写权限。
- <strong>网络连通性</strong>：确保KFS各组件之间（管控平台、服务中心、同步程序）以及KFS与源/目标数据库之间的网络端口畅通。
- <strong>资源预留</strong>：若计划进行大规模全量搬迁，需评估磁盘空间与内存。全量搬迁对外口径为<strong>文档给出的全量搬迁口径</strong>（具体性能需结合版本/组件确认），增量同步能力在1C2G环境下约为<strong>文档给出的吞吐口径/天</strong>。

### 2.3 部署模式选择
KFS支持两种部署方式，请根据实际架构选择：
- <strong>集中部署</strong>：KFS与数据库部署在同一台机器上。适用于测试环境或资源受限场景。
- <strong>分离部署</strong>：KFS与数据库分离部署，即不部署在同一机器上。<strong>推荐生产环境使用此模式</strong>，以减少同步进程对生产数据库CPU和IO资源的竞争。

## 3. 安装部署

KFS安装包分为<strong>图形化安装程序</strong>（Linux/Windows一体化安装包）和<strong>手动部署包</strong>。对于生产环境，推荐使用手动部署包以获取更精细的控制。

### 3.1 图形化安装流程（推荐用于测试）
1. 下载一体化安装包（如`KingbaseFlySync-Installer.exe`或`.sh`）。
2. 双击运行或执行`./KingbaseFlySync-Installer.sh`。
3. 按照向导提示选择安装路径、组件（manager, console, compare, replicator）及端口。
4. 安装完成后，系统会自动启动相关服务。

### 3.2 手动部署流程（高级）
手动部署需按顺序解压并安装以下四个核心组件包：
1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf KingbaseFlySync-...-manager.tar.gz -C /opt/kfs/
   tar -zxvf KingbaseFlySync-...-console.tar.gz -C /opt/kfs/
   tar -zxvf KingbaseFlySync-...-compare.tar.gz -C /opt/kfs/
   tar -zxvf KingbaseFlySync-...-replicator.tar.gz -C /opt/kfs/
   ```
2. <strong>配置环境变量</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件，写入基础配置（见第4节）。
3. <strong>校验配置</strong>：
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ```
   <strong>预期结果</strong>：无错误输出，提示配置校验通过。
4. <strong>安装服务</strong>：
   ```bash
   ./fspm install
   ```
5. <strong>复制License</strong>：将 `license.dat` 复制到安装目录的 `license` 文件夹下。
6. <strong>启动同步程序</strong>：
   ```bash
   ./replicator start
   ```

### 3.3 组件安装验证
安装完成后，需确认各组件状态。执行以下命令检查服务状态：
```bash
./fsrepctl services
# 或检查特定服务
./fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：关键服务（如replicator, manager, console）的 `state` 应显示为 <strong>`ONLINE`</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`。

## 4. 配置步骤

### 4.1 关键配置文件说明
KFS的核心配置集中在 `flysync.ini` 文件中。每个服务段必须包含以下键值对，以确保高可用（HA）和同步链路正常：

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
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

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

### 4.2 同步范围与过滤配置
默认情况下，KFS会解析所有表对象的DML语句。若需指定同步范围，可通过参数 `property=replicator.filter.replicate.do` 进行配置。
- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。
- <strong>高级过滤</strong>：企业版支持模式名/表名大小写转换、前缀/后缀映射、列名映射及DDL过滤等。

### 4.3 端口配置与修改
KFS各组件默认端口如下，若端口冲突需在配置文件中修改：
- <strong>管控平台（console）</strong>：8089
- <strong>服务中心（manager）</strong>：8090
- <strong>比对服务（compare）</strong>：8091
- <strong>RMI/JMX通信</strong>：11000/11001
- <strong>[KUFL](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)日志传输</strong>：3112/3113

⚠️ <strong>警告</strong>：修改默认端口后，需确保防火墙已开放新端口，且各组件间的配置指向一致，否则会导致心跳检测失败或日志传输中断。

## 5. 验证测试

### 5.1 组件状态检查
执行 `fsrepctl services`，确认所有组件状态为 `ONLINE`。重点关注 `replicator` 服务的 `state`。

### 5.2 管控平台可视化验证
登录管控平台（默认端口8089），检查以下信息：
- <strong>拓扑视图</strong>：源端与目标端连接是否正常。
- <strong>同步状态</strong>：查看同步任务是否处于“运行中”状态。
- <strong>速率进度</strong>：观察 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否在合理范围内。

### 5.3 同步链路端到端测试
1. <strong>初始搬迁</strong>：在源库插入测试数据，观察目标库是否同步。
2. <strong>实时增量</strong>：修改源库数据，检查目标库是否实时变更。
3. <strong>断点续传</strong>：模拟KFS进程停止或数据库重启，恢复后检查是否从断点继续同步，数据是否丢失。

## 6. 常见问题

### 6.1 端口冲突处理
Q: 启动时报端口已被占用错误？
A: 检查 `flysync.ini` 中的 `rmi-port`、`kufl-port` 及组件默认端口（8089/8090/8091）。使用 `netstat -tlnp` 查看占用情况，修改配置文件中的端口并重启服务。

### 6.2 权限不足问题
Q: 同步进程无法读取源库日志或写入目标库？
A: 确保运行KFS的用户对安装目录有读写权限，且数据库同步账号（`replication-user`）拥有源库的 `REPLICATION` 权限和目标库的 `INSERT/UPDATE/DELETE` 权限。

### 6.3 日志解析失败排查
Q: 管控平台显示日志解析错误？
A: 检查源库归档日志或WAL/XLOG是否完整。对于Oracle，确认是否配置了无侵入式远程日志解析；对于Kingbase，确认V7归档日志或V8 xlog路径配置正确。查看 `fsrepsvc.log` 获取详细错误码。

### 6.4 进程异常退出处理
Q: replicator 进程频繁重启？
A: 检查系统内存是否不足，或磁盘IO是否瓶颈。KFS支持自动恢复，默认最大尝试次数为30次，间隔60秒。若持续失败，请检查目标库连接配置及网络稳定性。

### 6.5 管控平台无法登录
Q: 浏览器访问8089端口超时？
A: 确认服务中心（manager）和管控平台（console）服务均已启动且状态为 `ONLINE`。检查服务器防火墙是否拦截了8089端口。

## 7. 最佳实践

### 7.1 资源配额管理
在生产环境中，建议为KFS进程设置资源配额。企业版支持资源配额限制，防止同步进程占用过多CPU或内存影响生产数据库。建议将同步进程对源系统的CPU占用率控制在<strong>5%以内</strong>。

### 7.2 断点续传机制优化
KFS支持数据库重启、主备切换及软件故障后的断点续传。为确保数据一致性，建议开启 `repl_auto_recovery` 相关参数。默认恢复参数为：最大尝试次数30次，延迟间隔60秒，重置间隔300秒。这些参数可根据网络稳定性进行调整。

### 7.3 数据一致性保障
- <strong>大事务处理</strong>：企业版支持大事务分片同步和长事务同步，避免大事务导致同步延迟。
- <strong>无主键表</strong>：对于无主键表，KFS支持虚拟主键机制，确保更新和删除操作能准确定位目标行。
- <strong>审计与冲突</strong>：开启同步记录审计，配置数据冲突时的处理策略（如忽略、覆盖或告警），确保数据流转的可追溯性。

💡 <strong>建议</strong>：在首次全量同步后，务必使用KFS自带的比对服务进行数据一致性校验，确认无误后再开启实时增量同步，以保障数据零丢失。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
