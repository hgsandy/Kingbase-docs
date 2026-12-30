# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync 部署与可视化监控实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d92f16cf-3538-4439-aae7-d2ba57599ae2.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的用户完成系统的安装部署、核心参数配置及可视化监控验证。KFS 是一款面向异构数据平台间实现实时、增量数据同步的工具，具备物理日志解析、断点续传、数据校验修复及可视化监控能力，适用于异地容灾、数据集中共享及云迁移等场景。

## 环境准备与前置检查

在开始部署前，请确认运行环境满足以下要求。KFS 支持在中标麒麟、银河麒麟及主流 Linux 发行版上运行，兼容 X86、龙芯、飞腾、鲲鹏等多种硬件架构。

1.  <strong>系统依赖</strong>：确保服务器已安装 JDK（若使用图形化安装程序或特定组件需依赖 Java 环境）。
2.  <strong>网络连通性</strong>：
    *   确保源端与目标端数据库之间网络互通。
    *   <strong>⚠️ 警告</strong>：请提前在防火墙中开放管控平台、服务中心及同步通信所需端口。具体端口策略需参考官方部署文档或联系厂商确认，避免安装后因端口拦截导致服务启动失败。
3.  <strong>数据库权限</strong>：
    *   源端数据库用户需具备读取物理日志（CDC）的权限。
    *   目标端数据库用户需具备 DML 及 DDL 操作权限。

## 安装部署步骤

KFS 提供图形化安装程序（适用于 Linux/Windows）及手动部署包。手动部署包包含 Manager 服务中心、Console 管控平台、Compare 比对服务及 Replicator 同步程序。

### 步骤 1：解压与初始化配置

以 Linux 手动部署为例，将安装包解压至指定目录，并在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件。

```bash
# 解压安装包（示例）
tar -zxvf kfs-install-package.tar.gz

# 创建配置文件
vi ~/flysync.ini
```

<strong>预期结果</strong>：目录结构完整，配置文件创建成功。

### 步骤 2：执行安装命令

使用 `fspm` 工具进行校验和安装。`fspm validate` 用于校验 `flysync.ini` 配置合法性，`fspm install` 执行实际安装。

```bash
# 校验配置
fspm validate

# 执行安装
fspm install
```

<strong>预期结果</strong>：控制台输出安装成功日志，各组件目录初始化完成。

### 步骤 3：部署 License 与启动服务

将 `license.dat` 文件复制到安装目录的指定位置，随后启动 Replicator 服务。

```bash
# 复制 License
cp license.dat /opt/kfs/install/

# 启动同步服务
replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 核心参数配置

配置的核心在于定义同步拓扑、连接信息及同步范围。请编辑 `flysync.ini` 文件。

### 关键配置 1：定义同步范围

通过 `replicator.filter.replicate.do` 参数指定同步的库和表。默认情况下，若未配置此参数，系统可能解析所有表对象，生产环境建议精确指定。

```ini
[mysql_master]
# ... 其他连接配置 ...
# 示例：同步 flysync 库下的所有表 DML 操作
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：Replicator 仅捕获并同步配置范围内对象的变更。

### 关键配置 2：HA 集群配置（若启用高可用）

若部署高可用（HA）集群，需在 `flysync.ini` 和 HA 包的 `config.properties` 中分别配置源端与目标端集群信息。<strong>注意：源端和目标的集群列表不得混用。</strong>

*   <strong>flysync.ini</strong>：配置 `repl_ha_local_cluster_*`（目标端）和 `repl_ha_master_cluster_*`（源端）。
*   <strong>config.properties</strong>：配置 `groupId`、`nodeId`、`nodeLists` 和 `dataPath`。

<strong>⚠️ 警告</strong>：HA 集群至少需要 2 台物理机器加 1 个虚拟节点。虚拟节点的端口应设置为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步数据。若在线节点未达到半数，HA 不会进行主节点切换。

## 可视化监控与验证

KFS 提供可视化 Web 管理平台（Console），支持多用户并发，可细粒度监控同步链路状态。

### 验证 1：服务状态与链路连通性

登录 Web 控制台，进入“同步任务”页面。

1.  创建同步任务，配置源端与目标端连接信息。
2.  启动任务，观察任务状态。

<strong>预期结果</strong>：任务状态显示为“运行中”，无报错信息。若失败，检查“故障统计”及日志。

### 验证 2：监控指标验证

在“监控大屏”或“链路监控”页面，查看以下关键指标：

*   <strong>实时速度/成功率/延迟 TOP10</strong>：确认同步速率稳定，延迟处于亚秒级或毫秒级（具体数值视数据源性能而定）。
*   <strong>同步数据量</strong>：确认“今日/昨日同步量”随源端数据写入而增长。
*   <strong>应用延迟（Applied Latency）</strong>：观察 `appliedLastSeqno` 是否持续增长，延迟值是否保持在低位。

<strong>验证方法</strong>：在源端执行 `INSERT` 操作，观察 Web 控制台延迟指标是否有瞬时波动后迅速回落，并检查目标端数据是否一致。

### 验证 3：告警功能测试

配置邮件、短信或微信/钉钉告警规则。模拟同步中断或延迟过高场景，确认是否收到告警通知。

<strong>💡 建议</strong>：在生产环境中，务必配置告警机制，以便在同步链路异常（如源端宕机、网络中断）时第一时间介入处理，避免数据积压。

## 常见问题 (FAQ)

### Q：部署后 Web 控制台无法访问？
A：首先检查防火墙是否放行 Console 管控平台端口（默认通常为 8089，具体以实际配置为准）；其次检查 Manager 服务中心（默认 8090）和比对服务（默认 8091）是否正常运行；最后确认浏览器兼容性，建议使用 Chrome 或 Firefox 最新版。

### Q：同步任务启动失败，提示连接源端失败？
A：请依次排查：1. 源端数据库网络是否可达；2. 同步账号权限是否包含 CDC 读取权限；3. `flysync.ini` 中的 IP、端口及密码配置是否正确；4. 源端数据库是否开启了归档日志或物理日志解析功能。

### Q：如何查看详细的同步延迟和吞吐量？
A：登录 Web 监控平台，进入“链路监控”页面。可查看“实时速度”柱状图、“延迟”折线图以及“历史/今日同步量”统计。对于细粒度分析，可查看“表级操作分析”和“性能耗时分析”。

### Q：配置同步范围时，`replicator.filter.replicate.do` 参数怎么写？
A：格式为 `库名.表名`。例如 `flysync.*` 表示同步 `flysync` 库下所有表的 DML 操作；`flysync.table1` 表示仅同步 `table1` 表。默认解析所有表对象，生产环境建议精确指定以避免性能损耗。

### Q：同步过程中出现异常或延迟过高，如何利用断点续传和比对服务进行恢复？
A：KFS 支持断点续传和事务级完整性保障。若出现异常，首先检查监控告警及 `failure_record_file.log` 日志。若数据不一致，可启用 Compare 比对服务进行数据校验与修复。Replicator 组件支持连接失败自动重连（默认 5 次），若网络短暂中断，通常可自动恢复。若需手动干预，可重启 Replicator 服务，系统将基于断点续传机制从上次检查点继续同步。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
