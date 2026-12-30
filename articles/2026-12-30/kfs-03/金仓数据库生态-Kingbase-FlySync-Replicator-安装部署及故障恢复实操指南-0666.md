# 金仓数据库生态｜Kingbase FlySync Replicator 安装部署及故障恢复实操指南

![文章示意图](https://ewidget.top/media/13d53551627115b8d84c930e.png)

本文档面向已采购<strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，旨在提供Replicator组件的标准安装步骤、可靠性参数配置方法，以及在同步链路异常时的标准化故障恢复操作指南。请严格遵循本文档步骤，确保数据同步链路的稳定性。

## 1. Replicator 安装与环境准备

Replicator 是 KFS 中负责源端数据捕获（CDC）的核心组件。安装前需确保环境满足要求，避免因依赖缺失导致启动失败。

### 1.1 系统依赖与前置检查
- <strong>操作系统</strong>：Linux (CentOS 7+/Ubuntu 18.04+)，建议关闭防火墙或开放相应端口。
- <strong>前置检查</strong>：
  - 确认源端数据库（如多种主流关系型数据库、开源数据库或云数据库）已开启归档日志或 Binlog，并授予同步账号 CDC 权限。
  - 检查磁盘空间，确保 `/data` 或指定安装目录有足够空间存储日志与临时文件。

### 1.2 解压部署与 JDBC 驱动配置
1. <strong>解压安装包</strong>：
   将下载的 Replicator 压缩包（建议 C4 版本及以上）解压至指定目录，例如 `/opt/kfs/replicator`。
   ```bash
   tar -zxvf kingbase-flysync-replicator-C4.tar.gz -C /opt/kfs/
   ```
2. <strong>配置 JDBC 驱动</strong>：
   将源端数据库的 JDBC 驱动 jar 包（如 `kingbase8-8.6.0.jar` 或对应 [Oracle](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)/MySQL 驱动）拷贝至 Replicator 的 lib 目录。
   ```bash
   cp /path/to/your/jdbc-driver.jar /opt/kfs/replicator/lib/
   ```
   *注意：驱动版本需与源端数据库版本严格匹配，否则可能导致连接失败。*
3. <strong>上传 License</strong>：
   将官方提供的 License 文件（通常为 `.lic` 或 `.key`）上传至 Replicator 配置目录或指定路径，并确保文件权限正确（可读）。

### 1.3 服务启动与状态验证
1. <strong>启动服务</strong>：
   ```bash
   cd /opt/kfs/replicator/bin
   ./replicator start
   ```
2. <strong>验证状态</strong>：
   执行状态检查命令，确认服务运行正常。
   ```bash
   ./replicator state
   ```
   - <strong>预期结果</strong>：输出显示 `state: online`。若显示 `offline` 或 `error`，请查看 `logs/replicator.log` 排查原因（常见为 License 无效或 JDBC 驱动缺失）。

## 2. 可靠性配置与自动恢复机制

为确保同步链路的高可用性，需配置 Replicator 的守护进程及自动恢复参数，以应对进程意外终止或短暂的网络/数据库波动。

### 2.1 守护进程与开机自启配置
1. <strong>安装守护服务</strong>：
   执行安装命令，将 Replicator 注册为系统服务，实现开机自启。
   ```bash
   ./replicator install
   ```
2. <strong>验证守护状态</strong>：
   重启服务器后，检查服务是否自动启动。
   ```bash
   systemctl status kfs-replicator
   ```

### 2.2 故障自动恢复参数详解
在 `flysync.ini` 或 `setupCDC.conf` 中配置以下关键参数，以实现故障自愈：
- <strong>`repl_auto_recovery_max_attempts`</strong>：最大自动恢复尝试次数。建议设置为 `3` 或 `5`，避免无限重试导致资源耗尽。
- <strong>`repl_auto_recovery_delay_interval`</strong>：两次恢复尝试之间的等待时间（秒）。
  - *配置建议*：该值必须<strong>大于</strong>源端数据库最大重启时间。例如，若 DB 重启需 60s，则此参数应设置为 `>60`（如 90s），防止 DB 未就绪时 Replicator 连接失败。
- <strong>`repl_auto_recovery_reset_interval`</strong>：重置恢复计数器的时间间隔，用于周期性清理失败状态。

### 2.3 配置生效与状态检查
<strong>警告</strong>：修改配置文件前必须停止服务，否则配置不会生效或导致冲突。
1. <strong>停止服务</strong>：
   ```bash
   ./replicator stop
   ```
2. <strong>修改配置</strong>：编辑 `flysync.ini`，更新上述参数。
3. <strong>更新配置</strong>：执行 `fspm update` 命令，将配置同步至运行时环境。
   ```bash
   fspm update
   ```
4. <strong>重启服务</strong>：
   ```bash
   ./replicator start
   ```
5. <strong>验证</strong>：再次执行 `./replicator state`，确认状态为 `online`。

## 3. 恢复演练操作卡

本章节提供标准化的故障恢复流程。当同步链路出现异常时，请依据故障类型执行相应的回退与恢复操作。

### 3.1 故障回退触发条件与次序
<strong>触发条件</strong>：
- 同步延迟超过阈值（如 >300s）且持续不降。
- 源端数据库或网络故障导致 Replicator 进程频繁重启（超过 `repl_auto_recovery_max_attempts`）。
- 出现数据一致性错误（如主键冲突、类型转换失败）。

<strong>回退次序</strong>：
1. <strong>暂停同步</strong>：停止目标端接收更新，防止错误数据扩散。
2. <strong>隔离故障源</strong>：切断源端与 KFS 的连接。
3. <strong>数据比对</strong>：在业务允许范围内，进行全量或增量数据比对。
4. <strong>执行恢复</strong>：根据故障类型执行恢复流程。

### 3.2 典型故障场景恢复流程

| 故障场景 | 输入条件 | 操作步骤 | 输出结果 | 核验责任 |
| :--- | :--- | :--- | :--- | :--- |
| <strong>源端 DB 故障</strong> | DB 进程宕机、监听端口关闭 | 1. 使用 `srvctl start database` 或 `service db start` 重启源端 DB。2. 确认 DB 状态正常。3. Replicator 自动检测连接恢复并尝试重连。 | DB 状态 `UP`，Replicator 状态 `online` | DBA 确认 DB 启动日志无错；运维确认 Replicator 日志无连接错误。 |
| <strong>源端 DB 到源端 KFS 网络中断</strong> | Ping 不通、端口超时 | 1. 修复网络链路（检查防火墙、路由、交换机）。2. 网络恢复后，Replicator 自动重连（依赖 `repl_auto_recovery_*` 配置）。3. 若自动重连失败，手动执行 `./replicator restart`。 | 网络连通性恢复，Replicator 状态 `online` | 网络工程师确认链路；运维确认 Replicator 日志中无 `Connection refused` 错误。 |
| <strong>目标端 KFS 到目标端 DB 网络中断</strong> | 目标端 DB 无法连接 | 1. 修复网络链路。2. 检查目标端 DB 空间及权限。3. 手动重启 Replicator 或等待自动恢复。 | 目标端 DB 可连接，Replicator 状态 `online` | DBA 确认目标端 DB 写入正常；运维确认同步延迟归零。 |

### 3.3 恢复确认与核验责任
故障恢复后，必须进行以下核验：
1. <strong>状态核验</strong>：`./replicator state` 显示 `online`。
2. <strong>延迟核验</strong>：监控同步延迟指标，确认延迟从峰值回落至正常范围（如 <1s）。
3. <strong>数据一致性核验</strong>：
   - 抽取少量关键表进行行数比对或哈希值比对。
   - 检查错误日志文件，确认无新的 `Error` 或 `Warning` 级别日志产生。

## 4. 常见问题与最佳实践

### 4.1 高频故障排查指南
1. <strong>问题</strong>：启动后状态为 `offline`，日志显示 `License invalid`。
   - <strong>解决</strong>：检查 License 文件路径是否正确，文件是否损坏，以及 License 是否过期。
2. <strong>问题</strong>：启动后状态为 `offline`，日志显示 `JDBC Driver not found`。
   - <strong>解决</strong>：确认 `lib` 目录下是否存在与源端数据库版本匹配的 JDBC 驱动 jar 包，并检查文件权限。
3. <strong>问题</strong>：同步延迟高，且自动恢复参数配置后仍频繁重启。
   - <strong>解决</strong>：检查 `repl_auto_recovery_delay_interval` 是否小于 DB 重启时间；检查源端数据库负载及网络带宽。

### 4.2 运维稳定性建议
- <strong>定期备份配置</strong>：每次修改 `flysync.ini` 前，备份原配置文件。
- <strong>监控告警</strong>：部署监控工具，对 Replicator 进程状态、同步延迟、磁盘空间进行实时监控，设置阈值告警。
- <strong>版本一致性</strong>：确保所有 Replicator 节点与 KFS Server 版本一致，避免兼容性问题。
- <strong>避免高峰操作</strong>：配置修改及重启操作建议在业务低峰期进行，并提前通知相关业务方。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
