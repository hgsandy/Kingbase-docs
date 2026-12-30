# 金仓数据库生态｜Kingbase FlySync连接SQL Server源端配置与部署指南

本文旨在指导DBA和运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>连接Microsoft SQL Server作为源端的部署与配置。通过本文，读者将掌握从环境准备、CDC初始化到关键参数配置的全流程操作，确保实现从SQL Server到目标库的实时数据同步链路搭建。

## 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是帮助技术人员快速搭建KFS与SQL Server之间的同步通道。KFS支持将Microsoft SQL Server配置为源端进行<strong>在线不停机迁移</strong>，通过捕获数据变更实现增量同步。

### 1.2 适用环境
*   <strong>源端数据库</strong>：Microsoft SQL Server。具体版本兼容性建议向厂商确认，确保SQL Server已启用事务日志读取权限。
*   <strong>目标端数据库</strong>：KingbaseES (KES) 或其他支持的目标库。
*   <strong>KFS版本</strong>：依据具体项目部署版本，保持与数据库产品版本独立配置。

## 前置检查清单

在开始配置前，请确保满足以下前置条件，这是同步链路稳定的基础。

### 2.1 网络连通性
确保运行KFS的服务主机能够访问SQL Server实例。
*   <strong>默认端口</strong>：1433
*   <strong>自定义端口</strong>：若使用非默认端口，需在防火墙中放行，并在配置文件中指定。

### 2.2 数据库权限准备
SQL Server端需要特定的账户权限以完成CDC（Change Data Capture）初始化及后续同步。
*   <strong>高权限账户（sa）</strong>：用于运行KFS自带的CDC初始化脚本，创建CDC表和作业。
*   <strong>同步业务账户</strong>：用于日常数据同步读取，建议遵循<strong>最小权限原则</strong>，仅授予CDC日志读取权限。

### 2.3 依赖组件
确认SQL Server已启用CDC功能。KFS通过读取SQL Server的CDC日志来捕获变更，因此源端数据库必须开启此功能。

## 安装部署与CDC初始化

### 3.1 部署KFS服务端
按照标准流程解压安装包，并在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。执行 `fspm validate` 校验配置，随后执行 `fspm install` 安装服务。

### 3.2 执行CDC配置脚本
KFS提供自带脚本以自动化配置SQL Server源端的CDC环境。
1.  修改 `setupCDC.conf` 配置文件，填入SQL Server连接信息及高权限凭证。
2.  运行脚本，该脚本将在SQL Server中创建必要的CDC对象。

⚠️ <strong>警告</strong>：CDC初始化脚本可能会修改数据库配置或创建系统对象，请务必在测试环境先行验证，确认无误后再在生产环境执行。

### 3.3 预期结果
执行成功后，SQL Server数据库中应出现KFS相关的CDC表及日志读取作业。

## 关键配置文件详解

配置的正确性是同步链路连通的关键。以下是核心配置文件的参数详解。

### 4.1 `setupCDC.conf` 配置详解
该文件用于指导CDC脚本如何连接SQL Server。

```ini
# setupCDC.conf 示例配置
service=SQLServerSource
db_host=DB_HOST
db_port=1433
db_name=TargetDB
sa_user=sa
sa_pass=<sa密码占位符>
source_user=sync_user
source_password=<同步用户密码占位符>
delete_user=false
specific_path=/opt/kfs/data/flysync.tables
file_group_size=16
```

*   <strong>db_host / db_port</strong>：SQL Server的地址和端口，默认 localhost, 1433。
*   <strong>sa_user / sa_pass</strong>：SQL Server的高权限账户凭证，用于初始化CDC。
*   <strong>source_user / source_password</strong>：同步业务账户凭证，用于日常读取CDC日志。
*   <strong>specific_path</strong>：`flysync.tables` 文件的存储路径，需确保KFS进程对该路径有读写权限。
*   <strong>file_group_size</strong>：文件组最大值，默认16GB。该参数控制文件滚动大小，<strong>设置过大会占用过多磁盘空间，过小可能导致频繁IO压力</strong>，建议根据数据增长速度调整。

### 4.2 `flysync.tables` 表映射配置
此文件定义了具体需要同步的对象。
*   <strong>格式</strong>：通常按 `库名.表名` 格式编写。
*   <strong>路径关联</strong>：路径需在 `setupCDC.conf` 的 `specific_path` 中正确指向。若路径配置错误，KFS将无法读取同步对象列表，导致同步任务启动失败。

### 4.3 同步服务参数配置
在 `flysync.ini` 中，需配置KFS内部通信及源端数据库连接参数。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112

[sqlserver_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1433
replication-user=sync_user
replication-password=<同步用户密码>
datasource-type=sqlserver
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

*   <strong>rmi-port</strong>：KFS实例RMI端口，默认11000。用于KFS内部或客户端与服务端的通信。
*   <strong>kufl-port</strong>：KFS服务Kufl端口，默认3112。用于服务间协议通信。
*   <strong>replication-host/port</strong>：源端数据库的连接信息。
*   <strong>datasource-type</strong>：指定源端数据库类型，此处为 `sqlserver`。

💡 <strong>建议</strong>：若 `rmi-port` 或 `kufl-port` 被占用，需在配置文件中修改为未被占用的端口，并确保防火墙放行新端口。

## 验证测试

配置完成后，需通过以下步骤验证链路连通性及同步状态。

### 5.1 链路连通性验证
启动KFS服务后，检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。
*   <strong>验证方法</strong>：执行后应看到日志中无连接SQL Server的报错信息，且服务状态显示为 `ONLINE`。

### 5.2 CDC状态验证
在SQL Server端检查CDC捕获实例的状态。
*   <strong>验证方法</strong>：查询系统视图，确认CDC捕获作业处于运行状态，且无积压错误。

### 5.3 数据同步验证
1.  在SQL Server源端插入测试数据。
2.  在目标端查询对应表。
3.  <strong>验证方法</strong>：目标端应能实时或准实时看到新增数据，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

## 常见问题 (FAQ)

### Q：KFS配置SQL Server源端时，`setupCDC.conf` 中的 `sa_user` 是必须的吗？生产环境能否使用普通用户？
A：初始化CDC脚本通常需要高权限（如sa或具备sysadmin权限）以创建CDC表和作业。生产环境建议初始化后，在 `source_user` 中配置具备最小必要权限（读取CDC日志）的专用账户，具体权限集需参考SQL Server官方文档及KFS兼容性列表。

### Q：配置文件中 `rmi-port` 和 `kufl-port` 的作用是什么？如果端口冲突怎么办？
A：`rmi-port` (默认11000) 是KFS实例间或客户端与服务端的RMI通信端口；`kufl-port` (默认3112) 是KFS服务内部Kufl协议端口。若冲突，需在配置文件中修改为未被占用的端口，并确保防火墙放行。

### Q：`file_group_size` 参数默认是16GB，这个值设置过大或过小会有什么影响？
A：该参数控制文件组最大值。设置过大会占用过多磁盘空间，过小可能导致频繁的文件滚动和IO压力。建议根据SQL Server源端数据增长速度和磁盘容量进行调整，具体最大支持值需参考版本文档。

### Q：在 `flysync.tables` 中如何指定需要同步的表？路径错误会导致什么后果？
A：需在文件中按特定格式写入库名.表名。`specific_path` 配置错误会导致KFS无法读取同步对象列表，从而启动同步任务失败或无数据同步。

### Q：KFS HA部署中提到的端口8081与管控平台默认端口8089有何区别？
A：8081在示例中作为HA节点间的通信端口（格式 `IP:PORT::PRIORITY`），而8089通常是管控平台的HTTP默认端口。两者功能不同，互不冲突，但在配置时需确保各自端口未被占用。

## 最佳实践与注意事项

### 7.1 权限最小化原则
生产环境中，初始化CDC完成后，应尽快将 `setupCDC.conf` 中的高权限账户切换为具备最小必要权限的同步专用账户，避免长期使用 `sa` 带来的安全风险。

### 7.2 性能调优提示
关注 `file_group_size` 对磁盘IO的影响。若源端数据写入量极大，可适当调整该值以平衡磁盘占用与IO频率。

### 7.3 监控建议
建议监控SQL Server CDC捕获作业的延迟情况，以及KFS服务端的 `appliedLatency` 指标，以便及时发现同步瓶颈。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
