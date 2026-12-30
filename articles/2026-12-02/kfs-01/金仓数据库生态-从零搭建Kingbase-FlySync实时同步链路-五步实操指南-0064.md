# 金仓数据库生态｜从零搭建Kingbase FlySync实时同步链路：五步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1e144fe7-5a1d-40e1-8e31-73dffcd36e4a.webp)

本指南旨在帮助 DBA 和运维工程师从零开始搭建<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实时同步链路。KFS 是一款基于 [Kingbase xlogical 日志解析](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)的异构数据同步软件，支持实时复制、断点续传及可视化管控。通过本文档，读者将掌握环境准备、安装部署、配置同步链路及验证数据一致性的完整流程。

**操作目标**
构建一个从源端数据库到目标端数据库的稳定数据同步通道，实现增量数据的实时捕获与传输。

**适用环境**
- 操作系统：主流 Linux 发行版（如 CentOS 7+/Ubuntu 18.04+）
- 源端：KingbaseES 或其他支持日志解析的关系型数据库
- 目标端：KingbaseES 或其他主流关系型数据库
- 网络：源端与目标端之间网络互通，防火墙已开放必要端口

## 1. 环境准备

### 1.1 系统与环境要求
在开始安装前，请确保服务器满足以下基本条件。**KFS 是数据同步工具，与 KingbaseES 数据库是不同产品**，因此无需在数据库内部安装，而是作为独立进程运行。

- **资源要求**：建议至少 2 核 CPU、4GB 内存。若源端数据变更量大，需预留更多内存以处理缓存。
- **Java 环境**：安装 JDK 1.8 或更高版本，并配置 `JAVA_HOME` 环境变量。
- **磁盘空间**：确保安装目录及日志目录所在分区有足够空间，建议预留 10GB 以上用于软件包、配置文件及运行日志。

### 1.2 前置检查清单
- [ ] 确认源端数据库已开启归档日志（Archive Log）及补充日志（Supplemental Log），这是 KFS 解析 xlogical 日志的前提。
- [ ] 确认源端与目标端之间的网络延迟在可接受范围内（通常建议 < 50ms），以保证实时同步效果。
- [ ] 检查防火墙或安全组规则，确保源端、目标端及 KFS 服务端之间的通信端口未被拦截。

## 2. 安装部署

### 2.1 服务端安装
KFS 的服务端负责日志解析、数据转换及传输。请按照以下步骤在 KFS 服务器上执行安装。

1.  **解压安装包**：将下载的安装包解压至指定目录。
    ```bash
    tar -zxvf KFS_Linux_x86_64.tar.gz -C /opt/kfs/
    ```
2.  **初始化配置**：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了 KFS 的运行参数、数据源连接信息及 HA 集群配置。
3.  **校验配置**：运行 `fspm validate` 命令检查配置文件语法是否正确。
    ```bash
    <安装包解压目录>/tools/fspm validate
    ```
    **预期结果**：若配置无误，命令应返回 `Validation passed` 或类似成功提示；若有误，请根据报错信息修正 `flysync.ini`。
4.  **执行安装**：运行 `fspm install` 命令完成服务注册。
    ```bash
    <安装包解压目录>/tools/fspm install
    ```
5.  **部署许可证**：将 `license.dat` 文件复制到安装目录的 `conf` 或指定目录下。
6.  **启动服务**：执行 `replicator start` 启动同步服务。
    ```bash
    <安装包解压目录>/tools/replicator start
    ```

### 2.2 客户端/代理安装
若源端或目标端为远程数据库，通常无需在数据库服务器上安装 KFS 客户端，KFS 服务端通过 JDBC 或日志接口直接连接即可。若涉及特定异构源（如 Oracle 无侵入式远程日志解析），需确保网络可达及必要的驱动包已放置在 KFS 的 `lib` 目录下。

### 2.3 端口与网络配置
KFS 运行依赖多个端口，请确保防火墙已放行。

- **RMI 端口**：默认 **11000**，用于服务间远程调用。
- **KUFL 端口**：默认 **3112**，用于 Kingbase xlogical 日志解析通信。
- **管控平台端口**：默认 **8089**，用于 Web 界面访问。
- **服务中心端口**：默认 **8090**，用于管理服务。
- **比对服务端口**：默认 **8091**，用于数据一致性比对。

⚠️ **警告**：若上述端口被占用，请在 `flysync.ini` 的 `[defaults]` 段中修改对应端口号，并重启服务。

## 3. 配置步骤

### 3.1 源端数据源配置
在 `flysync.ini` 中定义源端数据源。以 KingbaseES 为例：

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
```
**关键配置说明**：
- `replication-host/port/user/password`：源端数据库的连接信息。
- `kufl-port`：需与源端数据库配置的 KUFL 监听端口一致。
- `enable-heterogeneous-master=true`：启用异构主库支持。

### 3.2 目标端数据源配置
定义目标端数据源，用于接收同步数据。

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

### 3.3 同步链路创建与映射
通过可视化管控平台或命令行创建同步任务，并配置同步范围。

- **指定同步范围**：使用 `property=replicator.filter.replicate.do` 参数指定需要同步的表或模式。例如，同步 `flysync` 模式下的所有表：
  ```ini
  property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
  ```
- **模式/表映射**：在管控平台中配置源表与目标表的映射关系，支持列名映射及大小写转换。

**预期结果**：配置保存后，KFS 应能识别源端结构并准备建立连接。

## 4. 验证测试

### 4.1 服务状态检查
启动服务后，需确认 KFS 服务状态为在线。

```bash
<安装包解压目录>/tools/fsrepctl services
```
**预期结果**：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

### 4.2 同步链路验证
1.  **启动同步任务**：在管控平台中启动同步任务。
2.  **监控实时状态**：观察管控平台的“实时速度”和“今日同步量”。
    **预期结果**：若源端有数据变更，**同步速度应大于 0**，且“成功率”显示为 100%。
3.  **检查延迟**：查看“最大延迟”指标。企业版支持最小同步延迟 **50ms**，实际延迟取决于网络及数据量。

### 4.3 数据一致性比对
KFS 提供数据一致性比对修复功能，用于确保源端与目标端数据最终一致。

1.  在管控平台中运行“数据比对”任务。
2.  比对完成后，查看比对报告。
    **预期结果**：若数据完全一致，报告应显示“比对通过”；若存在差异，KFS 支持自动修复校验失败的任务，修复后应显示“已修复”。

## 5. 常见问题

### Q: KFS 部署默认需要开放哪些关键端口？如果端口被占用怎么办？
A: 默认 RMI 端口为 **11000**，KUFL 端口为 **3112**。管控平台默认 **8089**，服务中心默认 **8090**，比对服务默认 **8091**。若端口冲突，需在 `flysync.ini` 中修改对应端口并重启服务。

### Q: 如何指定只同步特定的表或模式，避免全量同步压力？
A: 使用 `property=replicator.filter.replicate.do` 参数指定同步范围。例如，同步 `flysync` 模式下的所有表可配置为 `flysync.*`，或指定具体表名 `flysync.table1,flysync.table2`。

### Q: 源端数据库重启或网络中断后，同步会丢失数据吗？
A: 不会。KFS 支持**断点续传**。当数据库重启、主备切换或软件故障后，KFS 会自动从断点处继续同步，确保数据一致性。恢复参数默认值为：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`（示例值，可根据实际调整）。

### Q: 如何确认同步链路已经成功建立且正在工作？
A: 通过可视化管控平台查看“今日同步量”、“实时速度”和“成功率”。若同步量在增长、实时速度大于 0 且成功率保持 100%，则链路正常。同时，可通过 `fsrepctl services` 确认服务状态为 `state: ONLINE`。

### Q: 源端 Kingbase/ES 的 CPU 占用率会很高吗？
A: 通常控制在 **5% 以内**。KFS 通过解析 xlogical 日志进行增量捕获，对源系统性能影响极小。企业版支持单个数据源日增归档量 ≤5TB，具备多线程并行解析及小事务合并入库能力，进一步优化性能。

## 6. 最佳实践

### 6.1 性能优化建议
- **启用压缩传输**：在配置中开启数据传输压缩，减少网络带宽占用。
- **合理配置并行度**：根据服务器 CPU 核心数，调整并行解析线程数，避免单线程瓶颈。
- **小事务合并**：启用小事务合并入库功能，减少目标端数据库的写入压力。

### 6.2 监控与告警配置
- **配置告警**：在管控平台中配置告警规则，当同步延迟超过阈值（如 1 秒）或成功率低于 99% 时，发送通知。
- **定期比对**：建议每周运行一次全量数据比对任务，确保数据一致性。
- **日志监控**：定期检查 `fsrepsvc.log` 和 `failure_record_file.log`，及时发现并处理同步异常。

💡 **建议**：在生产环境中，建议部署 KFS 的高可用（HA）集群，至少包含 2 台机器加 1 个虚拟节点，以确保服务的高可用性。虚拟节点只参与仲裁，不承载同步任务，从而在节点故障时实现快速切换。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
