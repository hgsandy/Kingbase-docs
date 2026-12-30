# 金仓数据库生态｜Kingbase FlySync增量同步：fspm校验与启动实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e729ad0c-baa4-4511-8e2e-fd02f065954d.webp)

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份可落地的增量数据同步实操指南。我们将深入解析基于物理日志的增量捕获机制，并重点演示如何通过 `fspm` 工具进行配置校验与服务启动，确保同步链路在低延迟、低资源占用的前提下稳定运行。

## 1. 操作目标与环境准备

### 1.1 本文目标
本文档的核心目标是帮助运维人员快速掌握KFS增量同步的部署与验证流程。通过标准化的操作步骤，确保用户在启动同步任务前能准确识别配置错误，<strong>通过 `fspm` 预校验机制消除潜在风险</strong>，从而保障生产环境的数据一致性。

### 1.2 适用版本与环境要求
本指南适用于KFS企业版。KFS企业版支持高可用特性，适用于对数据实时性和可用性有较高要求的场景。

### 1.3 前置检查清单
在开始安装与配置前，请确保满足以下基础条件：
*   <strong>源端日志开启</strong>：源数据库（如KingbaseES）必须开启物理日志归档功能，这是KFS解析增量数据的源头。
*   <strong>网络连通性</strong>：确保源端、目标端及KFS管理节点之间的网络端口通畅，特别是RMI端口（默认11000）和KUFL端口（默认3112）。
*   <strong>用户权限</strong>：执行安装的用户需具备对安装目录的读写权限。

## 2. 增量同步原理与关键参数

### 2.1 基于物理日志的增量捕获机制
KFS的核心优势在于其高效的增量同步能力。它不依赖全量扫描，而是<strong>通过解析源端数据库的物理日志（如Kingbase xlogical日志）来识别增量变化</strong>。这种机制使得KFS能够以极低的资源开销捕获数据变更，并通过内部加密跟踪文件（KUFL）进行端到端的安全传输。

在性能方面，KFS的最小数据同步延迟可控制在 <strong>50ms</strong> 以内，单个数据源的极限同步性能可达日增归档量 <strong>≤5TB</strong>。同时，同步进程对源系统的CPU占用率严格控制在 <strong>5% 以内</strong>，确保不影响源库核心业务的稳定性。

### 2.2 关键配置参数说明
在 `flysync.ini` 配置文件中，同步范围的控制至关重要。通过参数 `property=replicator.filter.replicate.do`，运维人员可以精确指定需要同步的Schema或表。例如，设置为 `flysync.*` 表示同步该Schema下的所有对象。此外，恢复参数如 `repl_auto_recovery_max_attempts`（默认30次）、`repl_auto_recovery_delay_interval`（默认60s）等，定义了同步中断后的自动恢复策略，确保在数据库重启或主备切换后能自动续传。

## 3. fspm 校验与启动实操

本章节提供标准的命令行操作链路。请严格遵循以下步骤，每一步均有明确的预期结果。

### 3.1 启动前：fspm 状态检查与配置校验

在启动同步服务前，必须使用 `fspm` 工具对配置文件进行完整性校验。

<strong>步骤 1：执行校验命令</strong>
在安装目录下，执行以下命令检查 `flysync.ini` 的语法和逻辑正确性：

```bash
# 进入KFS安装目录
cd /opt/kfs/install

# 执行整行不带参数的校验命令
fspm validate
```

<strong>预期结果</strong>：
命令执行后，若配置无误，终端应无报错信息返回；若配置有误，系统将提示具体的错误行及原因。

<strong>验证方法</strong>：
观察输出结果，确保无 `ERROR` 或 `WARN` 级别的提示。

### 3.2 启动同步进程

校验通过后，即可启动同步服务。

<strong>步骤 2：复制许可证文件</strong>
将获取的 `license.dat` 文件复制到安装目录的指定位置（通常为 `install-directory` 下）。

<strong>步骤 3：启动 Replicator 服务</strong>
执行以下命令启动同步核心进程：

```bash
# 启动 replicator 服务
replicator start
```

<strong>预期结果</strong>：
服务启动命令执行后，进程应被创建。

<strong>验证方法</strong>：
使用以下命令检查服务状态，确认状态为 `ONLINE`：

```bash
# 查看服务状态
fsrepctl services
```

<strong>关键检查点</strong>：
在输出列表中，找到对应的服务名，确认其 `state` 字段显示为 <strong>`state: ONLINE`</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log` 排查原因。

### 3.3 验证同步链路状态

启动成功后，需通过实际数据变更来验证增量同步链路是否连通。

<strong>步骤 4：插入测试数据</strong>
在源数据库的指定Schema中插入一条测试记录。

<strong>步骤 5：观察目标端数据</strong>
在目标端数据库中查询该记录。

<strong>预期结果</strong>：
目标端应在短时间内（通常小于50ms）出现该测试记录。

<strong>验证方法</strong>：
检查目标端数据是否实时同步，并观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否保持在低水平。同时，确认源端生成了对应的KUFL跟踪文件。

## 4. 常见问题与最佳实践

### 4.1 常见问题排查 (FAQ)

### Q：KFS 增量同步的技术原理是什么？它对源数据库有什么特殊要求？
A：KFS通过解析源端数据库（如KingbaseES）的物理日志（xlogical）来捕获增量变更数据，并利用内部加密跟踪文件 (KUFL) 进行端到端传输。源数据库必须开启归档日志功能，否则无法捕获增量变化。

### Q：启动同步前，如何确认配置是否正确？是否有预检查工具？
A：建议使用 `fspm validate` 命令进行配置校验。该命令会检查 `flysync.ini` 的语法及参数逻辑。确保校验无报错且进程状态正常后再启动同步服务。

### Q：增量同步的性能指标和资源占用情况如何？
A：KFS的最小数据同步延迟为 <strong>50ms</strong>，极限同步性能为单个数据源日增归档量 <strong>≤5TB</strong>。同步进程对源系统的CPU占用率控制在 <strong>5% 以内</strong>，资源占用极低，适合高并发场景。

### Q：如何指定需要同步的表或 Schema？
A：可以通过配置参数 `property=replicator.filter.replicate.do` 来指定同步范围。例如，设置为 `flysync.*` 可同步指定Schema下的所有对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### Q：如果同步过程中源数据库重启或网络中断，KFS 能恢复吗？
A：可以。KFS支持数据库重启、主备集群切换以及同步软件故障后的断点续传及自动恢复功能。通过配置 `repl_auto_recovery_max_attempts` 等参数，系统会自动尝试恢复连接并继续同步。

### 4.2 运维最佳实践

💡 <strong>建议</strong>：在生产环境中，建议定期监控 `appliedLatency` 指标。若延迟持续超过100ms，需检查源端日志生成速度或网络带宽是否成为瓶颈。

💡 <strong>建议</strong>：对于高可用集群部署，务必确保HA节点数量满足半数以上在线的要求。在切换前，使用 `fsrepctl -service <服务名> status` 确认各节点状态，避免因节点离线导致选主失败。

💡 <strong>建议</strong>：配置 `replication-password` 时，建议使用环境变量或加密存储，避免明文密码直接暴露在配置文件中，提升安全性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
