# 金仓数据库生态｜Kingbase FlySync部署实操：从fspm validate到同步链路搭建

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/97e03b08-cc84-4268-86e8-5687eceda5d3.webp)

本文旨在为已采购<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师提供一份标准化的部署与验证指南。操作目标是通过命令行工具完成KFS的安装、配置及链路搭建，确保源端与目标端的数据同步链路能够稳定运行。适用环境为Linux操作系统，涵盖KFS企业版及标准版的部署场景。

## 1. 环境准备与前置检查

在开始部署前，必须确保源端数据库（如多种主流关系型数据库、开源数据库等）已开启归档日志，这是KFS基于日志解析实现增量同步的基础。同时，需检查网络连通性，确保KFS服务器与源/目标数据库之间的端口互通。

<strong>关键端口白名单</strong>：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于KFS内部服务间的通信。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志文件的传输。

⚠️ <strong>警告</strong>：请确保上述端口未被其他进程占用，否则KFS服务将无法启动。防火墙需放行这些端口，否则会导致同步链路中断。

<strong>💡 建议</strong>：在部署前使用 `telnet` 或 `nc` 命令测试源/目标数据库的连通性，避免因网络策略导致后续配置失败。

## 2. 安装部署流程

KFS的安装采用标准命令行形态，无需复杂的图形化向导。请确保以具备sudo权限的用户执行以下操作。

<strong>步骤 1：解压安装包</strong>
将安装包解压至指定目录，建议规划独立的安装用户。

```bash
# 假设安装包名为 kfs_install.tar.gz
tar -zxvf kfs_install.tar.gz
```
<strong>预期结果</strong>：生成 `kfs_home` 或类似名称的安装目录。

<strong>步骤 2：初始化配置与校验</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。配置文件需包含 `[defaults]` 及具体的源/目标服务段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# ... 其他HA配置 ...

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

执行校验命令，该命令仅校验 `flysync.ini` 的语法正确性，不带任何参数。

```bash
# 进入安装目录下的 bin 目录
cd /opt/kfs/install/bin
./fspm validate
```
<strong>预期结果</strong>：输出 `Validate successful` 或类似成功提示，无错误信息。

<strong>步骤 3：安装与启动</strong>
执行安装命令，随后复制 `license.dat` 到安装目录，最后启动服务。

```bash
./fspm install
cp license.dat /opt/kfs/install/
./replicator start
```
<strong>预期结果</strong>：服务后台启动，无报错日志。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 3. 配置同步链路

KFS的核心能力在于基于Kingbase `xlogical` 或其他数据库物理日志的解析。配置的关键在于正确指向源端和目标端的数据库连接信息，并定义同步范围。

<strong>步骤 1：配置源端连接参数</strong>
在 `flysync.ini` 的源端服务段（如 `[mysql_master]`）中，配置 `replication-host`、`replication-port` 等参数。

- <strong>异构支持</strong>：对于MySQL源端，需配置 `datasource-mysql-conf` 指向其配置文件，并设置 `enable-heterogeneous-master=true` 以避免字符串解析乱码。
- <strong>ServerId冲突</strong>：若源端为MySQL集群，需通过 `property=replicator.extractor.dbms.serverId=1001` 指定唯一的ServerId。

<strong>步骤 2：配置目标端连接参数</strong>
在目标端服务段（如 `[kes_slave]`）中，配置目标数据库的连接信息。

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

<strong>步骤 3：定义同步范围</strong>
使用 `property=replicator.filter.replicate.do` 参数指定同步的对象范围。

- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表的DML操作。
- <strong>DDL支持</strong>：KFS支持DDL操作，具体支持情况视版本而定，企业版支持更丰富的DDL同步。

<strong>验证方法</strong>：
配置完成后，再次运行 `./fspm validate` 确保配置无误。

## 4. 验证测试与监控

部署完成后，需通过多维度手段验证同步链路是否正常工作。

<strong>验证 1：服务状态检查</strong>
检查KFS进程是否存活，并查看日志文件（如 `fsrepsvc.log`、`replicator-user.log`）中是否有 `ERROR` 级别日志。

<strong>验证 2：端口监听检查</strong>
使用 `netstat` 或 `ss` 命令确认关键端口处于监听状态。

```bash
netstat -anp | grep -E '11000|3112'
```
<strong>预期结果</strong>：RMI端口（11000）和KUFL端口（3112）均显示为 `LISTEN` 状态。

<strong>验证 3：同步链路连通性</strong>
启动Extract和Replicator进程后，观察源端产生的日志是否被KFS捕获，并投递至目标端。

- <strong>管控平台监控</strong>：登录KFS可视化管控平台，查看实时同步速度（条数/分钟）、同步成功率、最大延迟时间及物理拓扑。
- <strong>日志验证</strong>：检查 `fsrepsvc.log` 中是否有数据捕获（Capture）和投递（Delivery）的成功记录。

<strong>💡 建议</strong>：利用管控平台监控<strong>实时同步速度</strong>和<strong>同步成功率</strong>，这是判断链路健康度的最直观指标。

## 5. 常见问题 (FAQ)

### Q：KFS的默认RMI端口和KUFL端口是多少？如果冲突如何修改？
A：默认RMI端口为 <strong>11000</strong>，KUFL端口为 <strong>3112</strong>。可在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 和 `kufl-port` 参数，修改后需重启服务。

### Q：如何配置KFS只同步Kingbase数据库中 `flysync` 库下的所有表？
A：在同步规则配置中，设置参数 `property=replicator.filter.replicate.do` 的值为 `flysync.*`。这将指定同步范围为该库下的所有表的DML操作。

### Q：同步MySQL数据时出现乱码，如何解决？
A：在源端或目标端的配置中，添加参数 `enable-heterogeneous-master=true`。这有助于避免MySQL解析字符串时的乱码问题。同时检查 `datasource-mysql-conf` 中的字符集配置。

### Q：KFS在数据库重启或网络中断后，能自动恢复同步吗？
A：是的。KFS支持<strong>断点续传</strong>功能。当数据库重启、主备切换或软件故障后，KFS可以自动重连（默认重试5次），并从断点处继续同步，保证数据不丢失。

### Q：如何监控KFS的实时同步状态和性能？
A：通过KFS提供的<strong>可视化管控平台</strong>进行监控。可以查看实时同步速度、同步成功率、最大延迟时间及物理拓扑。此外，也可通过日志查看Extract和Replicator的实时状态。

## 6. 最佳实践

- <strong>资源配额</strong>：利用企业版资源配额功能，限制同步进程对源系统CPU的占用率，建议保持在 <strong>5% 以内</strong>，避免影响业务性能。
- <strong>断点续传</strong>：充分利用内置的断点续传机制，应对数据库重启、主备切换或软件故障，确保数据一致性。
- <strong>安全连接</strong>：对于Oracle等敏感数据源，建议启用SSL加密连接，提升数据传输安全性。
- <strong>性能监控</strong>：关注<strong>最小数据同步延迟</strong>（通常可达50ms）和<strong>同步成功率</strong>，及时发现并处理延迟过高的问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
