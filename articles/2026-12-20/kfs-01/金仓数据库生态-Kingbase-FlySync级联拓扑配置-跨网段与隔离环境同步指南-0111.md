# 金仓数据库生态｜Kingbase FlySync级联拓扑配置：跨网段与隔离环境同步指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/38e4453a-669b-449e-b146-848de3b91b53.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份<strong>跟着做就能跑通</strong>的级联拓扑部署指南。操作目标是在跨网段、防火墙或单向光闸等复杂网络环境下，搭建“源端(Oracle) -> 中间端(KES+KFS) -> 目标端(MySQL)”的级联数据同步链路。本文基于Kingbase FlySync V001R006C003B20220107版本编写，其他版本配置逻辑一致，但具体参数需结合版本说明确认。

## 1. 操作目标

在金融、政务等高安全等级场景中，源端数据库与目标数据库往往位于不同的安全域，甚至物理隔离。KFS通过多个独立的1:1数据链路串联，天然支持这种级联拓扑。

<strong>核心场景定义</strong>：
*   <strong>源端</strong>：Oracle数据库（位于内网核心区）。
*   <strong>中间端</strong>：KingbaseES数据库 + KFS服务（部署在隔离区或DMZ区，作为数据中转站）。
*   <strong>目标端</strong>：MySQL数据库（位于互联网区或应用区）。

<strong>关键能力</strong>：
*   <strong>链路隔离</strong>：级联由两个独立的同步链路组成（源->中，中->目标），互不干扰。
*   <strong>中间节点控制</strong>：支持控制中间节点是否持久化存储数据，仅做转发或按需落盘。
*   <strong>网络穿透</strong>：支持跨网段、防火墙、单向光闸等复杂网络环境。

## 2. 环境准备与前置检查

在开始配置前，必须确保网络连通性和数据库前置条件满足要求。<strong>网络连通性是级联部署成败的关键</strong>，任何一端端口不通都会导致链路中断。

### 2.1 系统要求与依赖项

*   <strong>操作系统</strong>：Linux（CentOS 7/8, Ubuntu 18.04/20.04等）。
*   <strong>内存与CPU</strong>：中间节点需同时运行KFS服务和KingbaseES，建议至少4C8G，若仅做转发且数据量大，建议8C16G以上。
*   <strong>磁盘空间</strong>：中间节点需预留足够的磁盘空间用于KFS日志、Checkpoint文件及可能的临时数据缓冲。

### 2.2 网络连通性检查清单

请逐项检查以下端口和策略，确保源、中、目标三端互通：

1.  <strong>KFS内部通信端口</strong>：
    *   RMI/JMX端口（默认11000/11001）：用于KFS组件间通信。
    *   KUFL端口（默认3112/3113）：用于数据抽取和推送。
2.  <strong>管理服务端口</strong>：
    *   管控平台：默认8089。
    *   服务中心：默认8090。
    *   比对服务：默认8091。
    *   *注意*：HA集群节点间通信可能使用其他端口（如示例中的8081），请确保防火墙允许这些特定端口在集群节点间互通，但<strong>8088不是默认端口，请勿配置</strong>。
3.  <strong>数据库端口</strong>：
    *   源端Oracle：默认1521。
    *   中间端KingbaseES：默认54321。
    *   目标端MySQL：默认3306。
4.  <strong>网络设备策略</strong>：
    *   <strong>防火墙</strong>：需放行上述所有TCP端口。
    *   <strong>单向光闸</strong>：若存在单向光闸，需配置数据摆渡策略，确保KFS数据包能通过光闸的MTU限制，且光闸日志需开启以排查丢包。

### 2.3 数据库前置准备

*   <strong>源端(Oracle)</strong>：
    *   开启归档模式（Archive Log）。
    *   创建同步用户，赋予`SELECT ANY TABLE`, `FLASHBACK ANY TABLE`, `EXECUTE DBMS_LOGMNR`等权限。
*   <strong>目标端(MySQL)</strong>：
    *   创建目标Schema。
    *   确保MySQL开启Binlog，且格式为`ROW`。
*   <strong>中间端(KingbaseES)</strong>：
    *   安装并启动KingbaseES。
    *   创建用于KFS中转的Schema（若中间节点需要持久化数据）。

## 3. 安装部署（级联节点部署）

级联拓扑中，<strong>中间节点</strong>是最关键的环节，它既作为源端的“目标”接收数据，又作为“源”向目标端推送数据。

### 3.1 中间节点KFS服务安装

1.  <strong>解压安装包</strong>：
    将KFS安装包上传至中间节点，解压至指定目录。
    ```bash
    tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/
    ```
2.  <strong>配置flysync.ini</strong>：
    在安装用户`$HOME`目录下创建`flysync.ini`。中间节点需要配置两个服务段：一个作为源端（Extractor）接收Oracle数据，一个作为目标端（Receiver）接收源端数据并转发给MySQL。

    ⚠️ <strong>警告</strong>：配置文件中严禁出现`kingbase flysync`全小写或`Flysync`等错误拼写。首次出现时请使用全称“电科金仓异构数据同步软件Kingbase FlySync”，后续简称KFS。

    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # HA配置示例，若不使用HA可忽略或按实际配置
    repl_ha_cluster_mode=false

    # 第一链路：作为Oracle的Receiver
    [kes_receiver]
    role=slave
    master=DB_HOST  # 源端KFS IP
    members=DB_HOST  # 本节点IP
    kufl-port=3112
    replication-host=DB_HOST # Oracle IP
    replication-port=1521
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=kingbase
    datasource-kingbase-conf=/etc/kingbase/kingbase.conf

    # 第二链路：作为MySQL的Extractor
    [mysql_extractor]
    role=master
    master=DB_HOST  # 本节点IP
    members=DB_HOST  # 目标端KFS IP
    kufl-port=3113
    replication-host=DB_HOST # MySQL IP
    replication-port=3306
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=mysql
    datasource-mysql-conf=/etc/my.cnf
    ```

3.  <strong>校验与安装</strong>：
    ```bash
    cd /opt/kfs/install
    ./fspm validate
    ./fspm install
    ```
    预期结果：`fspm validate`输出`Validation passed`，`fspm install`输出`Installation completed successfully`。

4.  <strong>启动服务</strong>：
    复制`license.dat`到安装目录，启动KFS服务。
    ```bash
    cp license.dat /opt/kfs/install/
    ./replicator start
    ```

### 3.2 中间节点KFS服务启动与状态验证

启动后，检查服务状态。

```bash
./fsrepctl services
```

预期结果：所有服务状态应显示为`state: ONLINE`。若显示`ERROR`，请检查`fsrepsvc.log`日志。

<strong>验证方法</strong>：执行`fsrepctl -service <服务名> status`，确认`state: ONLINE`且`appliedLastSeqno`在持续增长。

### 3.3 源端与目标端KFS Agent简要部署提示

*   <strong>源端(Oracle)</strong>：安装KFS，配置`flysync.ini`为`role=master`，指向中间节点IP。启动后，数据将推送到中间节点。
*   <strong>目标端(MySQL)</strong>：安装KFS，配置`flysync.ini`为`role=slave`，指向中间节点IP。启动后，从中间节点拉取数据。

## 4. 级联拓扑配置步骤

级联的核心在于<strong>链路的串联</strong>。中间节点必须同时具备“接收”和“发送”能力。

### 4.1 配置第一链路：源端 -> 中间端

1.  <strong>源端Extractor配置</strong>：
    在源端`flysync.ini`中，配置`replication-host`为中间节点的IP，`replication-port`为中间节点KUFL端口（如3112）。
2.  <strong>中间端Receiver配置</strong>：
    在中间节点`flysync.ini`的`[kes_receiver]`段中，配置`master`为源端IP，`replication-host`为Oracle IP。

### 4.2 配置第二链路：中间端 -> 目标端

1.  <strong>中间端Extractor配置</strong>：
    在中间节点`flysync.ini`的`[mysql_extractor]`段中，配置`master`为目标端IP，`replication-host`为MySQL IP。
2.  <strong>目标端Receiver配置</strong>：
    在目标端`flysync.ini`中，配置`replication-host`为中间节点的KUFL端口（如3113）。

### 4.3 关键参数说明与版本适配性

*   <strong>`enable-heterogeneous-master`</strong>：在源端配置中设为`true`，以支持异构数据库同步。
*   <strong>`property=replicator.filter.replicate.do`</strong>：控制同步对象范围，如`flysync.*`。
*   <strong>版本适配</strong>：V001R006C003B20220107及以上版本支持上述级联配置。若使用更早版本，需确认是否支持跨网段同步特性。

## 5. 验证测试

### 5.1 链路连通性验证

在配置完成后，先测试网络连通性。

```bash
telnet <中间节点IP> 3112
telnet <目标节点IP> 3113
```

预期结果：连接成功，无超时。

### 5.2 同步状态监控

在KFS管控平台或命令行监控同步状态。

```bash
./fsrepctl status
```

预期结果：
*   源端->中间端链路：`state: ONLINE`，`appliedLatency`在合理范围内（如<1s）。
*   中间端->目标端链路：`state: ONLINE`，`appliedLatency`在合理范围内。

<strong>关键信息</strong>：若`appliedLatency`持续升高，说明网络带宽不足或中间节点资源瓶颈。

### 5.3 端到端数据一致性校验

1.  在源端Oracle插入测试数据。
2.  等待同步完成后，在目标端MySQL查询相同数据。
3.  使用KFS内置的比对工具或手动比对行数、关键字段。

预期结果：源端与目标端数据完全一致。

## 6. 常见问题 (FAQ)

### Q：在级联拓扑中，如果中间节点（KingbaseES+KFS）宕机，源端的数据会丢失吗？
A：取决于源端配置。若源端Extractor配置了事务持久化或缓冲区足够大，数据可暂存；否则可能影响。KFS支持断点续传，中间节点恢复后需重新建立链路并补传数据。

### Q：跨网段同步时，网络延迟对KFS性能影响有多大？
A：暂无具体性能指标。建议在实际环境中进行小规模数据压测，关注Checkpoint间隔和网络带宽占用。

### Q：配置HA集群时，端口8081和8089有什么区别？
A：8089是管控平台默认端口，8081在特定HA集群节点通信配置中出现。需根据实际部署架构（是管控面还是数据面）区分，避免端口冲突。

### Q：级联场景下，如何确保中间节点只转发数据而不产生本地持久化负担？
A：KFS支持控制中间节点的数据是否同步。可通过配置中间节点的Receiver/Extractor参数，优化内存使用，避免磁盘I/O瓶颈。

### Q：通过光闸同步时，常见报错是什么？
A：常见为连接超时或数据包截断。需确保光闸配置为透明传输，且KFS的包大小（Packet Size）适配光闸MTU限制。

## 7. 最佳实践

### 7.1 级联链路性能优化建议

*   <strong>调整Checkpoint间隔</strong>：在网络带宽充足时，可适当减小Checkpoint间隔，提高实时性；在网络拥塞时，增大间隔以减少网络负载。
*   <strong>批量提交</strong>：在源端应用层适当增加事务提交频率，减少小事务带来的网络开销。

### 7.2 中间节点资源隔离建议

*   <strong>CPU隔离</strong>：若中间节点同时运行KingbaseES和KFS，建议使用cgroups或系统级CPU隔离，防止KFS同步进程占用过多CPU导致数据库响应变慢。
*   <strong>内存限制</strong>：为KFS进程设置最大内存限制，防止内存泄漏影响操作系统稳定性。

### 7.3 监控告警配置要点

*   <strong>链路状态告警</strong>：配置当`state: OFFLINE`或`ERROR`时，立即发送告警。
*   <strong>延迟告警</strong>：配置当`appliedLatency`超过阈值（如5秒）时，发送告警。
*   <strong>磁盘空间告警</strong>：监控中间节点磁盘使用率，防止因日志堆积导致磁盘满。

💡 <strong>建议</strong>：在生产环境部署前，务必在测试环境模拟网络中断、节点宕机等故障，验证级联拓扑的自愈能力和数据一致性，确保业务连续性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
