# 金仓数据库生态｜电科金仓异构数据同步软件 Kingbase FlySync 配置 Oracle RAC One Node 实操指南

本文旨在指导已采购电科[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）的 DBA 和运维工程师，在生产环境中完成从 Oracle RAC One Node 源端到目标端的实时数据同步配置。

<strong>适用环境</strong>：
- 源端：Oracle 11g/12c/19c RAC One Node，启用归档模式，使用 ASM 存储。
- 目标端：支持多种主流关系型数据库（如 KingbaseES、MySQL 等）。
- KFS 版本：企业版 V1R6C4 及以上版本。

## 操作目标与核心策略

在 Oracle RAC One Node 架构中，由于业务实例仅在一个节点上活跃，且存在节点漂移（Failover）的风险，传统的 IP 直连方式极易在切换时导致同步链路中断。

<strong>强烈推荐使用 Redo 日志直接解析方式</strong>。该方式对源端数据库性能影响最小，且允许 KFS 独立部署。配合 Oracle 的 Scan IP 与 `remote_listener` 参数配置，可确保在节点切换后，KFS 无需修改配置即可继续捕获数据，实现真正的<strong>断点续传与高可用同步</strong>。

## 环境准备与前置检查

在部署 KFS 之前，必须确保 Oracle 源端满足以下关键条件，这是保证同步链路稳定性的基础。

1.  <strong>确认归档模式</strong>：
    登录 Oracle 数据库，确认数据库已处于归档模式（Archive Log）。
    ```sql
    SELECT log_mode FROM v$database;
    -- 预期结果：LOG_MODE 显示为 ARCHIVELOG
    ```

2.  <strong>配置 Scan IP 与 remote_listener</strong>：
    这是解决 RAC One Node 节点切换后连接中断的核心步骤。必须配置 Oracle 的 `remote_listener` 参数，使其值为 Scan IP。这样，无论数据库实例漂移到哪个物理节点，客户端（包括 KFS）通过 Scan IP 都能访问到当前的活跃实例。
    ```sql
    ALTER SYSTEM SET remote_listener='scan_ip_address:1521' SCOPE=BOTH;
    -- 注意：scan_ip_address 需替换为实际的 Scan IP
    ```

3.  <strong>验证 ASM 存储挂载</strong>：
    确保 KFS 部署服务器具备访问 Oracle ASM 存储的权限（如通过 ASM 实例或挂载点），以便 KFS 能够读取 Redo 日志文件。建议将 KFS 进程部署在独立的 Linux 服务器上，避免与 Oracle 数据库争抢 CPU 和 IO 资源。

## 安装部署

KFS 的安装遵循标准命令行形态。请确保在安装用户 `$HOME` 目录下操作。

1.  <strong>解压安装包</strong>：
    将 KFS 安装包解压至指定目录。

2.  <strong>编写配置文件</strong>：
    在安装用户 `$HOME` 下创建 `flysync.ini`。对于 Oracle RAC One Node 源端，需重点配置连接信息。虽然具体参数键值可能随版本微调，但核心逻辑如下：
    - 数据源类型指定为 Oracle。
    - 连接地址使用 Scan IP。
    - 解析方式指定为 Redo。

    ⚠️ <strong>警告</strong>：请勿臆造环境变量（如 `KFS_HOME`），KFS 配置主要写入 `flysync.ini`，由安装脚本自动处理环境变量。

3.  <strong>执行安装与验证</strong>：
    使用 `fspm` 工具进行校验和安装。
    ```bash
    # 校验配置文件语法
    fspm validate

    # 执行安装
    fspm install
    ```

4.  <strong>启动服务</strong>：
    复制 `license.dat` 到安装目录，然后启动服务。
    ```bash
    # 启动 replicator 服务
    replicator start

    # 验证服务状态
    fsrepctl services
    # 预期结果：看到 state: ONLINE
    ```

## 关键配置详解

针对 Oracle RAC One Node 的特殊性，配置阶段需重点关注以下三个维度。

### 1. 连接稳定性配置

在 `flysync.ini` 或对应的数据源配置中，<strong>必须使用 Oracle 的 Scan IP</strong> 作为连接地址，严禁使用 VIP 或单个节点的 IP。

```ini
# 示例配置片段（具体键名参考官方文档 KB2-PRD-KFS-00612）
[source_oracle]
type=oracle
host=scan_ip_address  # 必须使用 Scan IP
port=1521
username=sync_user
password=<占位符>
# 其他连接参数...
```

### 2. 解析引擎选择

选择 `redo` 解析模式。KFS 直接解析 Oracle Redo 日志，无需在 Oracle 端部署复杂的 Extract 进程（如 OGG Extract），从而降低源端负载并简化运维。

### 3. 断点续传与恢复参数

KFS 支持断点续传，确保在节点切换或网络抖动导致短暂中断后，能从断点处继续同步，避免全量重传。

⚠️ <strong>警告</strong>：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。手册中的其他数值仅为示例，生产环境请根据实际网络状况调整，但不得盲目承诺 RPO=0 或 RTO=0。

## 验证测试

配置完成后，按以下步骤验证同步链路的有效性。

### 1. 连通性与权限验证

使用 KFS 自带工具测试 Scan IP 连接及同步用户权限。
```bash
# 执行连通性测试命令
fsrepctl test-connection -source source_oracle
# 预期结果：连接成功，无权限报错
```

### 2. 同步链路验证

1.  <strong>源端插入数据</strong>：
    在 Oracle RAC One Node 中插入一条测试记录。
    ```sql
    INSERT INTO test_table (id, name) VALUES (1, 'kfs_test');
    COMMIT;
    ```

2.  <strong>观察 KFS 日志</strong>：
    查看 KFS 日志文件（如 `fsrepsvc.log` 或 `replicator-user.log`），确认是否捕获到对应的 Redo 记录。
    ```bash
    # 预期日志关键字
    grep "Redo Parser started" fsrepsvc.log
    grep "appliedLastSeqno" fsrepsvc.log
    ```

3.  <strong>目标端查询</strong>：
    在目标数据库中查询测试表，确认数据已实时到达。

### 3. 故障切换验证（可选但推荐）

模拟 RAC One Node 实例迁移到另一个节点。
- <strong>操作</strong>：在 Oracle 集群中执行实例迁移命令。
- <strong>观察</strong>：KFS 服务不应重启，同步链路应保持 `state: ONLINE` 或短暂 `OFFLINE` 后自动恢复为 `ONLINE`。
- <strong>验证</strong>：再次插入数据，确认同步正常。

## 常见问题

### Q: 节点切换后 KFS 连接断开怎么办？
<strong>A:</strong> 首先检查 Oracle `remote_listener` 参数是否已正确配置为 Scan IP。确保 Scan IP 能解析到当前活跃节点。如果配置正确，KFS 应能自动重连。若仍断开，请检查网络策略是否允许 KFS 服务器访问所有节点的 Scan IP 端口。

### Q: 为什么建议使用 Redo 解析而不是 OGG 常见的 Extract 方式？
<strong>A:</strong> Redo 解析对源端性能开销更小，因为它直接读取 Redo 日志，无需在 Oracle 端部署和维护复杂的 Extract 进程。此外，KFS 直接解析 Redo 日志，便于断点续传和位置控制，解析效率高。

### Q: KFS 支持哪些 Oracle 版本？
<strong>A:</strong> KFS 企业版支持 Oracle 10g/11g/12c/19c。但需注意，<strong>Oracle RAC One Node 作为源端的支持始于 V1R6C4 版本</strong>。请确认您的 KFS 版本符合要求。

### Q: 如何确认 KFS 正在解析 Redo 日志？
<strong>A:</strong> 查看 KFS 日志文件（`fsrepsvc.log` 或 `replicator-user.log`），寻找 `Redo Parser started` 日志条目，以及 `appliedLastSeqno` 字段的增长记录。

### Q: ASM 存储对 KFS 有什么特殊要求？
<strong>A:</strong> KFS 需具备访问 ASM 存储的权限。这通常意味着 KFS 服务器需要能够读取 ASM 实例暴露的日志文件路径，或者通过挂载点访问。请确保 KFS 运行用户有足够权限读取 Redo 日志文件。

## 最佳实践

1.  <strong>网络优化</strong>：确保 KFS 服务器与 Oracle 集群之间网络低延迟、高带宽，特别是处理 Redo 日志流时，网络抖动可能导致解析延迟。
2.  <strong>资源隔离</strong>：严禁将 KFS 与 Oracle 数据库实例部署在同一物理节点的高负载核心区域。KFS 应独立部署，以避免争抢 IO 和 CPU 资源，影响业务数据库性能。
3.  <strong>监控告警</strong>：配置 KFS 对“解析延迟”和“队列积压”的监控。一旦 `appliedLatency` 超过阈值，应及时告警，防止同步滞后影响下游业务。
4.  <strong>版本一致性</strong>：KFS 版本序列与数据库产品相互独立。请确保使用的 KFS 版本（如 V1R6C4）明确支持目标源端特性（如 RAC One Node）。

💡 <strong>建议</strong>：在生产环境变更前，先在测试环境模拟 RAC One Node 节点漂移，验证 KFS 的自动重连与断点续传能力，确保业务连续性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
