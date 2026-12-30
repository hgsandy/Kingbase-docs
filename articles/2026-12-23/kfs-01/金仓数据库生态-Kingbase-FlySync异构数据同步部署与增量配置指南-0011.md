# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与增量配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b1c9e982-38a5-4f3e-bc26-1268c9ef5847.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备、安装部署到增量同步配置及验证的完整实操指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于[异构数据平台间的实时、增量数据同步](https://www.kingbase.com.cn/product/details_552_584.html)。通过本指南，您将掌握如何建立源端到目标端的增量同步链路，利用[断点续传与数据校验机制](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)确保数据一致性，并验证同步链路的通畅性。

## 1. 操作目标与适用环境

本指南的操作目标是完成KFS基础环境的部署，建立异构数据库（如Oracle、MySQL等源库迁移至[金仓数据库KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)）间的增量同步链路，并验证数据一致性。

适用环境包括：
- <strong>源端数据库</strong>：多种主流数据库及数据源，需开启归档或Redo日志模式以支持增量捕获。
- <strong>目标端数据库</strong>：金仓数据库KingbaseES（KES）或其他兼容数据库。
- <strong>网络环境</strong>：源端与目标端网络互通，防火墙放行KFS默认通信端口（如`rmi-port` 11000、`kufl-port` 3112）。
- <strong>预期成果</strong>：实现亚秒级增量同步，具备断点续传、高可用自动恢复及端到端数据校验能力。

## 2. 环境准备

在部署KFS前，需确保源端和目标端满足以下前置条件。

### 2.1 系统与环境要求
- <strong>操作系统</strong>：支持CentOS、RedHat、Ubuntu等主流Linux发行版。
- <strong>依赖项</strong>：安装JDK（版本需符合KFS要求，建议JDK 8或更高）。
- <strong>数据库配置</strong>：
    - <strong>源端</strong>：必须开启归档日志（Archive Log）或Redo日志模式，确保KFS能解析增量变更。
    - <strong>目标端</strong>：预置好同步所需的表结构，确保与源端兼容。

### 2.2 前置检查清单
1.  <strong>日志状态</strong>：确认源端数据库处于归档模式，且归档日志可被KFS访问。
2.  <strong>网络连通性</strong>：测试源端与目标端之间默认端口（`rmi-port` 11000、`kufl-port` 3112）的连通性。
3.  <strong>权限检查</strong>：确保KFS运行用户具备对安装目录的读写权限，以及源端日志文件的读取权限。

## 3. 安装部署

KFS部署包括解压安装包、配置参数、安装组件及启动服务。

### 3.1 安装步骤
1.  <strong>解压安装包</strong>：
    将KFS安装包解压至目标目录。
    ```bash
    tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
    ```
2.  <strong>编写配置文件</strong>：
    在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件，定义源端、目标端及HA集群参数。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    repl_ha_cluster_mode=true
    # 其他HA集群配置...

    [mysql_master]
    role=master
    master=DB_HOST
    replication-port=3306
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
    enable-heterogeneous-master=true
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

    [kes_slave]
    role=slave
    master=DB_HOST
    replication-port=54321
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=kingbase
    ```
    ⚠️ <strong>警告</strong>：配置文件中的密码等敏感信息应妥善保管，避免明文泄露。

3.  <strong>校验配置</strong>：
    执行校验命令，确保 `flysync.ini` 语法正确。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无报错信息，提示校验通过。

4.  <strong>安装组件</strong>：
    执行安装命令，部署Manager、Center、Replicator等组件。
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：组件安装成功，生成相应的服务脚本。

5.  <strong>复制License</strong>：
    将 `license.dat` 文件复制到安装目录。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

6.  <strong>启动服务</strong>：
    启动Replicator服务。
    ```bash
    replicator start
    ```
    <strong>预期结果</strong>：服务启动成功，通过 `fsrepctl services` 查看状态。
    ```bash
    fsrepctl services
    ```
    应看到 `state: ONLINE`，表示服务正常运行。

## 4. 配置增量同步

KFS基于增量日志解析技术，通过配置过滤规则实现增量同步，而非全量拷贝。

### 4.1 指定同步范围
在 `flysync.ini` 中，通过 `property=replicator.filter.replicate.do` 参数指定需要同步的库表。
```ini
property=replicator.filter.replicate.do=flysync.*
```
<strong>预期结果</strong>：KFS仅捕获并同步配置中指定的对象变更，减少网络传输和数据库负载。

### 4.2 配置高可用与断点续传
KFS支持节点故障自动恢复及断点续传。在 `flysync.ini` 中配置恢复参数：
```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
<strong>注意</strong>：上述参数为示例值，实际部署中可根据业务容忍度调整。KFS默认最大重试次数为30次，延迟间隔60秒，重置间隔300秒。

### 4.3 验证配置
检查配置文件语法及端口监听状态，确保无冲突。
```bash
fspm validate
netstat -tlnp | grep -E '11000|3112'
```
<strong>预期结果</strong>：`fspm validate` 通过；端口监听正常。

## 5. 验证测试

部署完成后，需进行链路连通性、断点续传及数据一致性验证。

### 5.1 链路连通性测试
在源端写入测试数据，观察目标端是否实时同步。
- <strong>操作</strong>：在源端插入一条测试记录。
- <strong>验证</strong>：在目标端查询该记录，确认是否存在。
- <strong>预期结果</strong>：目标端能迅速同步源端变更，延迟在毫秒级。

### 5.2 增量断点续传测试
模拟网络中断，验证恢复后的数据一致性。
- <strong>操作</strong>：
    1.  启动同步任务。
    2.  在源端持续写入数据。
    3.  模拟网络中断或停止KFS服务。
    4.  恢复网络或服务，重启KFS。
- <strong>验证</strong>：检查同步任务状态是否为 `ONLINE`，并对比源端与目标端的数据总量及最后一条记录。
- <strong>预期结果</strong>：KFS从断点位置继续传输，<strong>数据不丢失、不重复</strong>，状态恢复为 `ONLINE`。

### 5.3 数据校验
使用KFS内置校验工具验证端到端一致性。
- <strong>操作</strong>：执行校验任务，支持大表分片校验。
- <strong>验证</strong>：查看校验结果详情，确认无差异。
- <strong>预期结果</strong>：校验任务完成，显示一致性结果。KFS支持自动修复校验失败任务，可根据策略配置清除策略。

## 6. 常见问题

### Q: KFS的默认网络端口是多少？如果端口被占用如何处理？
A: 默认 `rmi-port` 为11000，`kufl-port` 为3112。若端口被占用，需在 `flysync.ini` 中修改为可用端口，并确保防火墙放行新端口。

### Q: 如何配置才能实现“增量”同步而不是全量拷贝？
A: 需确保源端数据库开启归档/Redo日志模式，并在KFS配置中通过 `replicate.do` 等过滤参数指定同步对象。KFS会自动解析日志进行增量捕获，无需全量拷贝。

### Q: 同步过程中网络中断，恢复后数据会重复或丢失吗？
A: KFS支持断点续传和高可用自动恢复。恢复后，Replicator会从断点位置继续传输，保证数据不丢失且不重复。

### Q: 如何验证源端和目标端的数据一致性？
A: 使用KFS提供的数据校验功能，支持端到端事务级完整性校验、大表分片校验，并可查看详细的校验结果差异报告。

### Q: 异构数据库同步时，表结构差异如何处理？
A: KFS支持异构同步，但建议目标端表结构与源端保持一致或兼容。若存在差异，需在配置中定义映射规则，或确保目标端已预置兼容的表结构。

## 7. 最佳实践

### 💡 建议：同步范围精细化配置
<strong>为什么这样做更好</strong>：通过 `property=replicator.filter.replicate.do` 精确指定需要同步的库表，避免同步无关数据，<strong>显著降低网络带宽消耗和数据库I/O压力</strong>，提升同步效率。

### 💡 建议：定期数据校验与清理
<strong>为什么这样做更好</strong>：配置定期校验任务，利用KFS的大表分片校验功能，及时发现并修复数据不一致问题。同时，配置自定义清除策略，清理过期的校验日志和临时文件，<strong>保持系统资源健康</strong>。

### 💡 建议：监控与告警策略
<strong>为什么这样做更好</strong>：关注同步状态（`state: ONLINE/OFFLINE/ERROR`）、`appliedLastSeqno` 增长及 `appliedLatency`。设置告警阈值，当延迟超过50ms或状态异常时及时通知，<strong>确保业务连续性</strong>。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
