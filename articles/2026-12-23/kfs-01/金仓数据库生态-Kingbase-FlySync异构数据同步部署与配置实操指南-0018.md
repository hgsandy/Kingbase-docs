# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，完成KFS服务端的安装、基础配置及一条基本同步链路的搭建。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，基于物理日志解析技术，实现[异构数据平台间任意方向按需流转](https://www.kingbase.com.cn/product/details_552_584.html)。本文以Linux环境为例，演示从解压安装到链路验证的标准操作流程。

## 1. 环境准备与前置检查

在开始安装前，请确保服务器环境满足基础运行要求，并完成源端数据库的配置。

### 1.1 系统与环境检查
*   <strong>操作系统</strong>：主流Linux发行版（如CentOS 7+/Ubuntu 18.04+）。
*   <strong>网络连通性</strong>：确保KFS服务器与源端数据库、目标端数据库之间的网络互通，且防火墙已开放所需端口。
*   <strong>源端配置</strong>：
    *   <strong>Oracle</strong>：必须开启归档模式（Archive Log），并配置好日志解析所需的权限。
    *   <strong>MySQL</strong>：必须开启Binlog，并设置唯一的 `serverId`。
    *   <strong>SQL Server</strong>：需启用CDC（变更数据捕获）并配置文件组。

⚠️ <strong>警告</strong>：若源端未开启归档或Binlog，KFS将无法捕获增量数据，导致同步链路无法启动。

### 1.2 端口预检
KFS核心组件依赖特定端口进行通信。请在安装前确认以下默认端口未被占用：
*   <strong>RMI 端口</strong>：默认 `11000`（用于服务间通信）
*   <strong>KUFL 端口</strong>：默认 `3112`（用于日志传输）

执行以下命令检查端口占用情况：
```bash
netstat -tlnp | grep 11000
netstat -tlnp | grep 3112
```
若端口被占用，需在后续配置步骤中修改 `flysync.ini` 中的对应端口值。

## 2. 安装部署流程

KFS的安装采用标准命令行形态，无需复杂的环境变量导出。

### 2.1 解压安装包
将安装包上传至服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 示例命令，具体包名请以实际文件名为准
tar -zxvf kfs_install.tar.gz
```
<strong>预期结果</strong>：当前目录下生成 `kfs` 或类似名称的安装目录。

### 2.2 初始化基础配置
在安装目录下创建或编辑 `flysync.ini` 配置文件。该文件是KFS的核心配置入口，所有服务参数均在此定义。

<strong>关键配置项说明</strong>：
*   `install-directory`：KFS的安装路径。
*   `rmi-port`：RMI通信端口，默认 `11000`。
*   `kufl-port`：KUFL日志传输端口，默认 `3112`。

⚠️ <strong>警告</strong>：请勿使用 `export KFS_HOME` 或 `RMI_PORT` 等环境变量方式配置KFS，KFS配置完全依赖 `flysync.ini` 文件，由安装脚本自动更新用户Profile。

### 2.3 执行安装与启动
使用 `fspm` 工具进行校验、安装并启动服务。

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 执行安装（自动更新profile-script）
fspm install

# 3. 复制License文件
# 将获取的 license.dat 复制到 install-directory 目录下
cp /path/to/license.dat /opt/kfs/install/

# 4. 启动Replicator服务
replicator start
```

<strong>验证方法</strong>：
执行以下命令检查服务状态，应看到 `state: ONLINE`。
```bash
fsrepctl services
# 或
fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`，且 `appliedLastSeqno` 数值随时间增长，`appliedLatency` 保持在较低水平。

## 3. 配置同步链路

配置的核心在于定义源端（Master）和目标端（Slave）的连接信息及同步规则。以下以 <strong>MySQL源端</strong> 同步至 <strong>[KingbaseES目标端](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/Config_Mgmt/)</strong> 为例。

### 3.1 配置源端（MySQL Master）
在 `flysync.ini` 中配置 `[mysql_master]` 段。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<您的密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 确保MySQL binlog格式为ROW，且serverId唯一
property=replicator.extractor.dbms.serverId=1001
```

<strong>关键点</strong>：
*   `datasource-type` 必须与源库类型一致。
*   `replication-user` 需具备读取Binlog的权限。
*   `serverId` 必须全局唯一，避免冲突。

### 3.2 配置目标端（KingbaseES Slave）
在 `flysync.ini` 中配置 `[kes_slave]` 段。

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
replication-password=<您的密码>
datasource-type=kingbase
```

<strong>关键点</strong>：
*   `master-kufl-port` 必须与源端的 `kufl-port` 一致。
*   `replication-port` 为目标库KingbaseES的实际监听端口。

### 3.3 配置同步范围
通过 `property` 参数控制同步对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `replicator.filter.replicate.do` 控制。

## 4. 验证测试

配置完成后，需通过管控平台和日志双重验证链路通畅性。

### 4.1 管控平台验证
1.  登录KFS可视化管控平台（默认端口通常为8089，具体以实际配置为准）。
2.  进入“同步任务”页面，查看任务状态。
3.  <strong>关键指标检查</strong>：
    *   <strong>同步状态</strong>：应为“运行中”。
    *   <strong>同步成功率</strong>：应持续为 <strong>100%</strong>。
    *   <strong>同步延迟</strong>：企业版环境下，最小延迟可达 <strong>50ms</strong> 级别。
    *   <strong>数据量趋势</strong>：监控面板应显示数据量随源端写入实时增长。

### 4.2 数据一致性验证
1.  在源端MySQL执行插入操作：
    ```sql
    INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
    ```
2.  在目标端KingbaseES查询：
    ```sql
    SELECT * FROM flysync.test_table WHERE id = 1;
    ```
<strong>预期结果</strong>：目标端能立即查询到该条记录，且数据内容与源端完全一致。

### 4.3 日志验证
检查服务端日志文件，确认无报错。
*   <strong>日志路径</strong>：通常为 `install-directory/logs/`
*   <strong>关键日志文件</strong>：
    *   `fsrepsvc.log`：服务核心日志。
    *   `replicator-user.log`：同步任务执行日志。
    *   `failure_record_file.log`：失败记录日志。

执行以下命令查看实时日志：
```bash
tail -f /opt/kfs/install/logs/replicator-user.log
```
<strong>预期结果</strong>：日志中应出现 `Extracting...`, `Applying...` 等正常流转信息，无 `ERROR` 或 `Exception`。

## 5. 常见问题与最佳实践

### Q: RMI或KUFL端口冲突如何处理？
<strong>A:</strong> 修改 `flysync.ini` 中对应的 `rmi-port` 或 `kufl-port` 值，确保新端口未被占用。修改后需重启KFS服务：`replicator restart`。

### Q: 源端日志解析失败怎么办？
<strong>A:</strong> 1. 检查源端数据库是否开启归档（Oracle）或Binlog（MySQL）。2. 检查KFS连接源端的用户权限是否足够。3. 检查 `serverId`（MySQL）或 `log_archive_dest`（Oracle）配置是否正确。

### Q: 同步延迟高如何排查？
<strong>A:</strong> 1. <strong>网络</strong>：检查KFS与源/目标库之间的带宽和延迟。2. <strong>大事务</strong>：若存在未分片的大事务，会导致延迟飙升。企业版支持大事务分片同步，建议开启。3. <strong>资源</strong>：检查KFS进程CPU占用率，标准应 <strong><5%</strong>；若过高，需优化源端查询或增加KFS资源。

### 💡 建议：高可用与容错配置
在生产环境中，建议配置HA（高可用）集群以实现故障自动恢复。
*   <strong>HA拓扑</strong>：至少2台机器 + 1个虚拟节点。虚拟节点仅参与仲裁，不承载同步。
*   <strong>断点续传</strong>：KFS支持断点续传，数据库重启、主备切换或软件故障后，同步可从断点继续，无需全量重传。
*   <strong>恢复参数</strong>：默认自动恢复尝试次数为30次，间隔60秒。若需调整，可在配置中修改 `repl_auto_recovery_max_attempts` 等参数。

### 💡 建议：性能监控与告警
利用管控平台的监控功能，配置关键指标告警：
*   <strong>延迟告警</strong>：当 `appliedLatency` 超过阈值（如10秒）时触发告警。
*   <strong>成功率告警</strong>：当同步成功率低于100%时触发告警。
*   <strong>数据量异常</strong>：监控数据量变化趋势，若出现停滞或异常波动，立即排查网络或源端问题。

通过上述步骤，您可以完成KFS的基础部署与链路验证。对于更复杂的拓扑（如级联、多对一）或高级特性（如数据一致性比对修复），请参考官方技术资料进行进阶配置。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
