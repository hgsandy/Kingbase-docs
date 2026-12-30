# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7ef1d51d-037c-41a6-9080-8c057f65be5d.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师。目标是提供一份从环境准备、安装部署到链路验证的标准化操作指南，确保用户能够按照步骤完成异构数据同步环境的搭建，并具备基础的故障排查能力。KFS基于CDC技术，支持实时增量同步、断点续传及数据校验，适用于数据库平滑升级、容灾备份及数据集中分发等场景。

## 1. 操作目标

### 1.1 适用场景
KFS主要解决异构数据平台间的数据流动问题。其核心适用场景包括：
*   <strong>数据库平滑升级替换</strong>：在源库升级或替换为目标库时，保持业务连续性。
*   <strong>同城/异地容灾</strong>：通过实时复制实现数据级容灾，降低RPO。
*   <strong>数据集中共享</strong>：将分散在各业务库的数据实时分发至数据分析平台或数据仓库。
*   <strong>应用上云迁移</strong>：配合迁移工具完成从传统数据库到云数据库或金仓数据库的数据搬迁与同步。

### 1.2 核心能力简述
KFS具备以下关键能力，部署时需重点关注：
*   <strong>高可靠同步</strong>：支持断点续传，网络抖动或服务重启后无需从头开始。
*   <strong>数据一致性保障</strong>：内置比对服务，支持同步结果的自动校验与差异修复。
*   <strong>可视化监控</strong>：通过管控平台实时查看拓扑结构、同步速率及延迟状态。
*   <strong>异构支持</strong>：底层基于物理日志解析，支持多种主流关系型数据库及开源数据库间的同步。

## 2. 环境准备

### 2.1 系统要求与依赖项
在Linux环境下部署KFS前，需确保操作系统满足基本运行要求。
<strong>预期结果</strong>：系统内核版本符合兼容性列表，且具备足够的磁盘空间用于日志和数据存储。

### 2.2 前置检查清单
1.  <strong>网络连通性</strong>：确保源数据库、目标数据库与KFS服务器之间的网络互通，特别是同步端口（如KUFL端口、数据库监听端口）的防火墙策略已放行。
2.  <strong>时间同步</strong>：所有节点需配置NTP服务，确保时间误差在秒级以内，避免日志解析出现时间戳混乱。
3.  <strong>用户权限</strong>：建议创建专用用户（如`kfs_user`）运行KFS进程，避免使用root用户。该用户需对安装目录及数据目录拥有读写权限。

### 2.3 数据库源端准备
<strong>⚠️ 警告</strong>：修改源端数据库配置可能影响业务性能，请在低峰期操作。
1.  <strong>开启归档/日志</strong>：源端数据库必须开启归档模式或Binlog/WAL日志，这是CDC解析的基础。
2.  <strong>创建同步账号</strong>：在源端创建具有只读权限的同步账号，并授予其查看日志相关的系统视图权限。
3.  <strong>最小化日志级别</strong>：确保数据库日志级别至少为`MINIMAL`或`REPLICATION`，以捕获足够的变更数据。

## 3. 安装部署

### 3.1 安装前准备
下载KFS安装包及License文件。将安装包解压至指定目录，并在安装用户 `$HOME` 下准备 `flysync.ini` 配置文件。

### 3.2 图形化安装步骤
1.  <strong>校验配置</strong>：执行整行不带参数的校验命令，确保配置文件语法正确。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：输出`Validation passed`或类似成功提示。若失败，请检查 `flysync.ini` 中的路径和端口配置。

2.  <strong>执行安装</strong>：运行安装命令，将组件部署到指定目录。
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：安装脚本自动创建目录结构，并更新 `profile-script` 环境变量。

3.  <strong>授权License</strong>：将获取的 `license.dat` 文件复制到安装目录下的 `license` 文件夹中。
    ```bash
    cp license.dat /opt/kfs/install/license/
    ```

### 3.3 组件启动验证
启动Replicator服务，并检查服务状态。
```bash
replicator start
fsrepctl services
```
<strong>预期结果</strong>：执行 `fsrepctl services` 后，应看到关键服务的 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请查看 `fsrepsvc.log` 日志排查。

## 4. 配置步骤

### 4.1 管控平台配置
KFS提供统一的可视化管控平台。默认情况下，管控平台端口为8089，服务中心端口为8090，比对服务端口为8091。
<strong>预期结果</strong>：浏览器访问 `http://<KFS_IP>:8089` 可进入登录界面。若无法访问，请检查防火墙是否放行了8089端口。

### 4.2 同步任务配置逻辑
在 `flysync.ini` 中定义源端（Master）和目标端（Slave）的连接信息。
*   <strong>源端配置</strong>：指定 `datasource-type` 为对应的数据库类型（如 `mysql` 或 `kingbase`），并填写 `replication-host`、`replication-port` 及认证信息。
*   <strong>目标端配置</strong>：指定目标库的连接信息，确保 `role=slave`。
*   <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 参数指定同步的库表范围，例如 `flysync.*` 表示同步所有表。

### 4.3 关键参数说明
*   <strong>恢复参数</strong>：默认 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些参数控制断点续传的尝试次数和间隔，<strong>示例值</strong>可根据网络稳定性调整，但建议保持默认以平衡性能与可靠性。
*   <strong>KUFL端口</strong>：用于KFS内部组件间通信，默认通常为3112/3113，需在防火墙中开放。

## 5. 验证测试

### 5.1 服务状态验证
启动同步任务后，使用以下命令等待服务进入在线状态。
```bash
fsrepctl wait -state ONLINE -limit 300
```
<strong>预期结果</strong>：命令在300秒内返回成功，表示Replicator服务已就绪并在线。

### 5.2 同步链路连通性测试
在管控平台创建同步任务并启动。观察 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency`（延迟）保持在较低水平。
<strong>预期结果</strong>：源端插入测试数据后，目标端应在秒级内可见相同数据。

### 5.3 数据一致性校验
利用KFS内置的比对服务进行数据校验。
1.  在管控平台配置比对任务，指定源库和目标库的连接信息。
2.  执行比对任务，查看差异报告。
<strong>预期结果</strong>：比对服务应输出 `Consistency Check Passed` 或显示具体的差异行数。若存在差异，可使用修复功能进行同步修复。

## 6. 常见问题

### 6.1 连接源端失败排查
<strong>Q:</strong> 启动Replicator时报错“Connection refused”或“Authentication failed”。
<strong>A:</strong> 1. 检查源端数据库监听地址是否包含KFS服务器IP；2. 确认同步账号密码是否正确；3. 检查防火墙是否放行了源库端口（如3306/54321）。

### 6.2 同步延迟较高处理
<strong>Q:</strong> 同步延迟超过预期阈值。
<strong>A:</strong> 1. 检查源端数据库的日志生成量，是否因大事务导致日志堆积；2. 检查KFS服务器CPU和磁盘IO是否满载；3. 适当增加 `replicator.thread.count` 并行度（需评估源端负载）。

### 6.3 断点续传机制说明
<strong>Q:</strong> 服务重启后数据是否重复？
<strong>A:</strong> KFS基于LSN/Seqno进行断点续传。重启后，Replicator会从上次提交的最后序列号继续读取，<strong>不会</strong>重复同步已提交的数据。

### 6.4 权限不足错误解决
<strong>Q:</strong> 日志提示“Permission denied”。
<strong>A:</strong> 确保运行KFS的用户对安装目录、日志目录（`fsrepsvc.log` 所在处）及数据目录拥有完全读写权限。

### 6.5 监控数据不显示
<strong>Q:</strong> 管控平台拓扑图中节点显示灰色。
<strong>A:</strong> 检查KFS服务器与管控平台之间的网络连通性，确认8089/8090端口未被拦截。同时检查 `replicator` 服务是否已启动且状态为 `ONLINE`。

## 7. 最佳实践

### 7.1 高可用架构建议
<strong>💡 建议</strong>：在生产环境中，建议部署KFS的高可用（HA）集群。至少配置2台物理机加1个虚拟仲裁节点。配置 `repl_ha_cluster_mode=true`，并确保 `repl_ha_local_cluster_server_lists` 中包含所有目标端节点，`repl_ha_master_cluster_server_lists` 中包含所有源端节点。当主节点故障时，集群能自动选主切换，保障同步不中断。

### 7.2 性能优化注意事项
<strong>💡 建议</strong>：对于大表同步，建议在源端和目标端建立合适的索引，并避免在同步高峰期执行大规模DDL操作。合理设置 `replicator.filter.replicate.do` 范围，避免同步不必要的系统表或日志表，减少网络带宽和CPU消耗。

### 7.3 安全合规建议
<strong>💡 建议</strong>：定期轮换同步账号密码。在 `flysync.ini` 中，敏感信息如密码建议使用加密存储或环境变量注入（若版本支持）。管控平台应配置强密码策略，并限制访问IP白名单，防止未授权访问。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
