# 金仓数据库生态｜Kingbase FlySync在数据分析平台的数据同步搭建指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/bec54023-ab2c-41a7-b21e-c6315e48f8da.webp)

在构建现代化数据分析平台时，<strong>异构数据源的实时同步</strong>是打破数据孤岛、实现数据价值的关键环节。本文档旨在为已采购产品的DBA和运维工程师提供一份实操指南，指导如何部署并配置电科金仓异构数据同步软件Kingbase FlySync（简称KFS），实现从多种主流关系型数据库、开源数据库到金仓数据库（KingbaseES）的高效数据流转。通过本指南，您将掌握环境准备、安装部署、链路配置及一致性验证的全流程操作，确保数据在传输过程中的完整性与时效性。

## 1. 操作目标

### 1.1 适用场景
KFS 专为<strong>数据集中共享与分发</strong>、数据分析平台建设以及异地容灾场景设计。它基于物理日志解析技术，能够跨越异构环境，实现 Oracle、MySQL、SQL Server 等多种数据源与 KingbaseES 之间的任意方向实时增量同步。这种架构特别适用于需要保持源端业务系统稳定运行，同时向分析型目标库持续注入新鲜数据的场景。

### 1.2 预期成果
完成本指南操作后，您将实现以下目标：
1.  <strong>环境就绪</strong>：确认服务器硬件、操作系统及数据库前置条件符合部署标准。
2.  <strong>服务上线</strong>：成功安装并启动 KFS 的核心组件（服务中心、管控平台、比对服务及同步程序）。
3.  <strong>链路畅通</strong>：建立从源端（如 Oracle/MySQL）到目标端（KingbaseES）的实时同步链路。
4.  <strong>数据一致</strong>：通过内置比对工具验证同步数据的准确性，确保<strong>数据不丢失、状态可监控</strong>。

## 2. 环境准备

### 2.1 硬件与操作系统要求
KFS 具有良好的跨平台兼容性，支持多种主流操作系统及 CPU 架构。
-   <strong>操作系统</strong>：支持中标麒麟、银河麒麟、其他 Linux 发行版。
-   <strong>CPU 架构</strong>：支持 X86、龙芯、飞腾、鲲鹏等硬件体系结构。
-   <strong>部署策略</strong>：支持集中部署（KFS 与数据库同机）和分离部署（KFS 与数据库异机）。对于数据分析平台，建议采用<strong>分离部署</strong>以减轻源端/目标端数据库服务器的 I/O 压力。

### 2.2 数据库前置检查
-   <strong>源端</strong>：需开启数据库的归档模式及最小附加日志（Supplemental Logging），确保 KFS 能捕获完整的 DML 及 DDL 变更。
-   <strong>目标端</strong>：需创建专用的同步用户，并赋予必要的表空间权限。

### 2.3 网络与端口规划
在部署前，需确保防火墙或安全组策略开放以下关键端口，避免通信阻塞：
-   <strong>RMI/JMX 端口</strong>：11000/11001（用于组件间通信）。
-   <strong>KUFL 端口</strong>：3112（用于日志采集）。
-   <strong>管控平台端口</strong>：8089。
-   <strong>服务中心端口</strong>：8090。
-   <strong>比对服务端口</strong>：8091。
⚠️ <strong>警告</strong>：请勿将上述端口与其他业务服务冲突，特别是 8089 和 8090，它们是管控平台与服务中心的默认通信入口。

## 3. 安装部署

### 3.1 组件安装步骤（Linux 环境）
KFS 包含图形化安装程序及手动部署包。以下以手动部署为例，展示核心组件的安装逻辑。

1.  <strong>解压安装包</strong>
    将安装包解压至指定目录，例如 `/opt/kfs/`。
    ```bash
    tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
    ```

2.  <strong>配置 flysync.ini</strong>
    在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置，需包含 `[defaults]` 及数据源段。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # 其他默认参数...
    ```

3.  <strong>校验配置</strong>
    使用 `fspm validate` 命令校验配置文件语法，<strong>该命令整行执行，不带额外参数</strong>。
    ```bash
    fspm validate
    ```
    *预期结果*：若配置无误，应返回校验通过提示；若有错，请根据报错修正 `flysync.ini`。

4.  <strong>执行安装</strong>
    ```bash
    fspm install
    ```

5.  <strong>部署 License</strong>
    将购买的 `license.dat` 文件复制到安装目录。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

### 3.2 服务中心（Manager）初始化
服务中心负责集群管理与元数据存储。安装完成后，需确保 `manager` 服务随系统启动或手动启动。

### 3.3 管控平台（Console）部署
管控平台提供可视化界面。启动后，访问 `http://<IP>:8089` 即可进入登录界面。
*预期结果*：浏览器能正常加载登录页，且无端口拒绝连接错误。

## 4. 配置步骤

### 4.1 数据源注册与连接测试
在管控平台界面中，分别添加源端（如 Oracle/MySQL）和目标端（KingbaseES）的数据源信息。
-   <strong>源端配置</strong>：填写 JDBC URL、用户名及密码，并测试连通性。
-   <strong>目标端配置</strong>：填写 KingbaseES 的连接信息。
*验证方法*：点击“测试连接”，返回“成功”即表示网络及认证无误。

### 4.2 同步链路配置（CDC 与实时同步）
创建同步任务时，需配置 `flysync.ini` 中的源端和目标端参数。以下是一个典型的 MySQL 源至 KingbaseES 目标的配置片段：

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
# 过滤规则：仅同步 flysync 库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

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
*注意*：`replication-user` 需具备读取源端日志及写入目标端的权限。

### 4.3 关键参数调优
-   <strong>恢复参数</strong>：默认 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些参数决定了网络抖动时的自动重试策略。
-   <strong>过滤规则</strong>：通过 `property=replicator.filter.replicate.do` 精确控制同步对象范围，避免全表同步带来的性能损耗。

## 5. 验证测试

### 5.1 服务状态验证
启动同步服务后，使用命令行工具检查服务状态。
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service replicator status
```
*预期结果*：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`。

### 5.2 数据同步链路验证
在源端插入测试数据，观察目标端是否实时出现。
*验证方法*：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务稳定，然后检查目标库数据。
*关键指标*：关注 `appliedLastSeqno` 是否增长，以及 `appliedLatency`（同步延迟）是否保持在亚秒级。

### 5.3 数据一致性比对
对于关键业务数据，启用比对服务进行全量或增量校验。
1.  在管控平台创建“数据比对”任务。
2.  选择源端和目标端的表。
3.  执行比对并查看报告。
*预期结果*：比对报告应显示“一致”或差异行数极少（在允许范围内）。

## 6. 常见问题

### Q: 连接超时或权限拒绝
<strong>A:</strong> 检查防火墙是否开放了 RMI (11000)、KUFL (3112) 及数据库端口。确认同步用户是否有读取源端日志及写入目标端的权限。

### Q: 同步延迟较高
<strong>A:</strong> 检查网络带宽及源端数据库 I/O 负载。若源端日志生成慢，KFS 采集也会变慢。建议优化源端 SQL 或增加 KUFL 线程数。

### Q: 异构类型转换失败
<strong>A:</strong> 不同数据库间数据类型映射可能不一致（如 Oracle 的 `NUMBER` 到 KingbaseES 的 `NUMERIC`）。请在管控平台检查“类型映射”配置，或调整源端数据类型。

### Q: 断点续传异常
<strong>A:</strong> KFS 支持断点续传。若网络中断后恢复，服务应自动从最后记录的 `Seqno` 继续。若未恢复，请检查 `failure_record_file.log` 中的错误码，并确认源端日志未被清理。

### Q: 图形化界面无法访问
<strong>A:</strong> 确认 8089 端口是否被占用。若使用反向代理，请检查 Nginx 或 Apache 的配置是否正确转发请求。

## 7. 最佳实践

### 7.1 高可用部署建议
对于关键的数据分析平台，建议部署 <strong>HA（高可用）集群</strong>。
-   <strong>架构要求</strong>：至少 2 台物理机 + 1 个虚拟节点（仲裁节点）。
-   <strong>配置要点</strong>：在 `config.properties` 中配置 `nodeLists` 和 `groupId`，并在 `flysync.ini` 中配置 `repl_ha_local_cluster_*` 参数。
-   <strong>优势</strong>：当主节点故障时，集群能自动选主切换，<strong>保证同步服务不中断</strong>。

### 7.2 监控与告警配置
-   <strong>日志监控</strong>：定期轮转 `fsrepsvc.log` 和 `replicator-user.log`，设置日志大小上限。
-   <strong>延迟告警</strong>：在管控平台配置阈值，当 `appliedLatency` 超过设定值（如 5 秒）时，通过邮件或短信告警。
-   <strong>比对计划</strong>：建议每日凌晨执行一次全量数据比对，确保<strong>数据一致性</strong>，及时发现并修复潜在的数据差异。

💡 <strong>建议</strong>：在生产环境正式同步前，务必先在测试环境进行<strong>全量数据搬迁</strong>验证，确认性能指标满足业务窗口要求后，再开启实时增量同步。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
