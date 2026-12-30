# 金仓数据库生态｜从零搭建DB2到Kingbase数据同步：KFS源端部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本指南旨在指导运维工程师完成<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)</strong>在DB2源端的部署与配置。操作目标是将DB2数据库作为数据源，通过KFS实现实时数据同步至目标端（如KingbaseES等）。适用环境为Linux操作系统，DB2单机实例，以及已采购KFS软件许可的生产或测试环境。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是建立DB2到目标数据库的稳定同步链路。KFS支持基于DB2作为源端的数据同步，需配置CDC（Change Data Capture）以捕获增量数据。通过本指南，您将完成从软件安装、基础配置到CDC初始化及同步验证的全流程。

### 1.2 环境要求与前置检查
在开始之前，请确保满足以下前置条件：
*   <strong>DB2环境</strong>：DB2单机实例运行正常，具备足够的磁盘空间用于CDC日志。
*   <strong>权限要求</strong>：执行CDC初始化脚本的用户需具备DBA权限；若使用非DBA权限账户，需额外执行初始化命令。
*   <strong>网络连通性</strong>：KFS服务器需能访问DB2数据库的IP及端口。
*   <strong>业务影响评估</strong>：<strong>配置CDC时尽量暂停业务数据</strong>，若无法暂停，后续需通过比对修复确保数据一致性。

## 2. KFS软件安装与基础配置

### 2.1 安装部署步骤
请按照标准命令行形态进行安装：

1.  <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下编写 `flysync.ini` 文件。
3.  <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验配置文件语法。
4.  <strong>执行安装</strong>：执行 `fspm install` 完成基础组件安装。
5.  <strong>部署许可</strong>：复制 `license.dat` 到安装目录。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。
7.  <strong>验证状态</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看状态，预期结果应显示 `state: ONLINE`。

### 2.2 关键配置文件 `flysync.ini` 参数详解
`flysync.ini` 是KFS的核心配置文件。源端配置需包含以下关键参数：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

[db2_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=50000
replication-user=sync_user
replication-password=<占位符>
datasource-type=db2
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

*   <strong>role=master</strong>：指定该服务为源端主节点。
*   <strong>replication-host/port</strong>：指定DB2数据库的地址和端口。
*   <strong>datasource-type=db2</strong>：明确数据源类型为DB2。
*   <strong>repl_auto_recovery_</strong>*：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`（手册里的其他数值为示例，需按实际标注）。

## 3. DB2源端CDC配置实操

### 3.1 CDC初始化脚本执行
KFS依赖DB2的CDC机制捕获增量数据。请在DB2服务器或具备DB2 CLI权限的节点执行以下操作：

1.  <strong>进入CDC目录</strong>：
    ```bash
    cd {KFS解压目录}/flysync-replicator/extractors/db2-cdc
    ```
2.  <strong>执行初始化脚本</strong>：
    运行 `setupCDC.sh` 脚本。该脚本会生成 `ALTER_CAPTURE_CHANGES.sql` 文件。
3.  <strong>执行SQL脚本</strong>：
    执行生成的 `ALTER_CAPTURE_CHANGES.sql`，对需要同步的表开启 `DATA CAPTURE CHANGES` 属性。SQL示例如下：
    ```sql
    ALTER TABLE "模式名"."表名" DATA CAPTURE CHANGES;
    ```
4.  <strong>非DBA权限处理</strong>：
    ⚠️ <strong>警告</strong>：若当前用户不是DBA权限，需额外执行 `asnccmd` 命令进行初始化，否则CDC捕获可能失败。

### 3.2 KFS源端提取器配置
在KFS安装目录下，配置提取器相关的文件：

1.  <strong>setupCDC.conf</strong>：位于 `{KFS解压目录}/flysync-replicator/extractors/db2-cdc` 目录下，需根据实际环境配置连接信息。
2.  <strong>flysync.tables</strong>：同样位于上述目录，用于定义需要同步的表对象映射。

<strong>预期结果</strong>：执行完脚本后，DB2表中应包含CDC所需的元数据标记，且KFS能识别这些配置。

## 4. 同步范围指定与服务启动

### 4.1 配置同步对象范围
KFS默认解析所有表对象的DML语句，但建议通过参数明确同步范围，以减少不必要的网络开销。在 `flysync.ini` 的源端服务段中配置：

```ini
property=replicator.filter.replicate.do=flysync.*
```

*   `flysync.*` 表示同步 `flysync` 库下的所有表。
*   可根据实际需求修改为特定表名，如 `flysync.table_a, flysync.table_b`。

### 4.2 启动同步服务与验证
配置完成后，需更新配置并启动服务：

1.  <strong>更新配置</strong>：
    执行 `fspm update` 命令，使 `flysync.ini` 中的新配置生效。
2.  <strong>启动服务</strong>：
    若服务未运行，执行 `replicator start`。
3.  <strong>验证链路</strong>：
    执行以下命令检查服务状态：
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：输出中应包含 `state: ONLINE`。同时检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`，确认无报错且 `appliedLastSeqno` 持续增长。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查
*   <strong>Q: 在DB2源端执行CDC初始化时，如果当前用户不是DBA权限，需要额外执行什么命令？</strong>
    A: 需额外执行 `asnccmd` 命令进行初始化。
*   <strong>Q: KFS源端配置中，`flysync.ini` 文件里的 `role` 参数应该设置为多少？</strong>
    A: 源端服务角色应设置为 `master`。
*   <strong>Q: 如何指定KFS只同步DB2中特定库下的表？</strong>
    A: 在 `flysync.ini` 中通过 `property=replicator.filter.replicate.do` 参数指定，例如设置为 `flysync.*`。
*   <strong>Q: DB2源端CDC配置涉及哪些关键脚本和文件？</strong>
    A: 需执行 `setupCDC.sh` 脚本及生成的 `ALTER_CAPTURE_CHANGES.sql`；在KFS端配置 `setupCDC.conf` 和 `flysync.tables`。
*   <strong>Q: 如果在配置CDC时无法暂停业务数据，应该如何处理数据一致性问题？</strong>
    A: 后续需通过比对修复来确保数据一致性。

### 5.2 运维最佳实践
💡 <strong>建议</strong>：在生产环境首次同步或大规模数据迁移时，<strong>务必在低峰期或暂停业务时执行CDC初始化</strong>。若业务无法中断，建议在同步启动后，立即运行KFS的比对工具，对源端和目标端数据进行全量比对，并执行修复任务，以消除因CDC捕获延迟导致的数据不一致风险。

💡 <strong>建议</strong>：定期检查 `fsrepsvc.log` 中的 `appliedLatency` 指标。若延迟持续升高，需检查DB2日志空间是否充足，或网络带宽是否成为瓶颈。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
