# 金仓数据库生态｜Kingbase FlySync断点续传配置与故障恢复实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ec6700a2-d71f-45b5-bf9b-ea045c205288.webp)

本文档旨在指导已采购<strong>电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师，在生产环境中配置并验证断点续传功能。适用场景涵盖网络波动、数据库计划内/外重启、主备集群切换等导致的同步中断恢复。通过本指南，您可以掌握KFS在故障发生后的自动重连与手动断点启动操作，确保源端与目标端数据的一致性。

## 1. 环境准备与前置检查

在开始配置前，请确保运行环境满足以下基础要求。KFS作为独立于数据库运行的数据同步软件，其稳定性依赖于底层操作系统及源/目标数据库的日志状态。

1.  <strong>系统权限检查</strong>：确保KFS服务账户对安装目录及配置文件目录拥有完整的读写权限。
2.  <strong>数据库日志状态</strong>：
    *   源端数据库必须开启归档日志或事务日志（CDC基础依赖）。若日志被过早清理，断点续传将无法找到起始位点。
    *   目标端数据库需确保网络互通，且KFS同步用户具备相应的写入权限。
3.  <strong>版本确认</strong>：请确认当前部署的KFS版本为企业版，因为企业版明确支持数据库重启、主备切换及软件故障后的断点续传功能。
4.  <strong>进程清理</strong>：检查系统中是否存在残留的僵尸KFS进程，避免端口冲突或状态异常。

## 2. 安装部署与初始化

KFS的安装链路需严格遵循标准命令行形态，确保服务组件正确注册。

<strong>步骤1：解压与安装</strong>
将安装包解压至指定目录，并在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。执行以下命令进行校验和安装：

```bash
# 校验配置文件语法
fspm validate

# 执行安装
fspm install
```

<strong>预期结果</strong>：安装过程无报错，服务组件注册成功。
<strong>验证方法</strong>：执行 `fspm list` 查看已安装的服务列表。

<strong>步骤2：License部署</strong>
将 `license.dat` 文件复制到安装目录（`install-directory`）。
<strong>⚠️警告</strong>：License文件缺失或过期会导致KFS服务无法启动或同步任务挂起，请务必确认文件路径正确。

<strong>步骤3：启动服务</strong>
执行以下命令启动同步服务：

```bash
replicator start
```

<strong>验证方法</strong>：使用以下命令检查服务状态，确保所有关键服务状态为 `ONLINE`：

```bash
fsrepctl services
# 或针对特定服务检查
fsrepctl -service <服务名> status
```

输出中应包含 `state: ONLINE`，若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志排查原因。

## 3. 关键配置：断点续传参数

断点续传的核心在于KFS能够记录解析位点，并在故障恢复后从该位点继续。配置主要涉及 `flysync.ini` 中的恢复参数及同步过滤策略。

<strong>步骤1：配置自动恢复参数</strong>
在 `flysync.ini` 的对应服务段（如 `[mysql_master]` 或 `[kes_slave]`）中，配置自动恢复的重试次数与间隔。这些参数决定了KFS在遇到网络抖动或数据库短暂不可用时，尝试重连的频率。

```ini
[mysql_master]
# ... 其他配置 ...
# 自动恢复最大尝试次数，默认30次
repl_auto_recovery_max_attempts=30
# 自动恢复延迟间隔，默认60秒
repl_auto_recovery_delay_interval=60s
# 自动恢复重置间隔，默认300秒
repl_auto_recovery_reset_interval=300s
```

<strong>预期结果</strong>：KFS在连接中断后，会按照上述间隔自动尝试重连，并在重连成功后从断点处继续解析数据，避免重复传输。

<strong>步骤2：配置同步范围与过滤</strong>
断点续传依赖于准确的位点记录，因此需确保同步任务的范围明确。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

```ini
# 示例：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>验证方法</strong>：检查 `flysync.ini` 中上述参数是否存在且值符合预期。重启服务后，观察日志中是否记录初始位点。

## 4. 故障恢复实操

当发生严重故障（如数据库宕机、网络长时间中断）时，KFS支持自动重连或手动干预。

<strong>场景A：数据库/网络短暂故障后的自动恢复</strong>
KFS单个实例在检测到源端/目的端数据库故障或网络故障时，会自动重启或重连，并支持断点续传，避免数据重新传输，确保数据不丢失。

1.  <strong>操作</strong>：无需人工干预，等待KFS自动重试机制生效。
2.  <strong>验证</strong>：执行 `fsrepctl services`，确认状态由 `OFFLINE` 恢复为 `state: ONLINE`。
3.  <strong>日志检查</strong>：查看 `replicator-user.log`，确认是否有“Resuming from checkpoint”或类似位点恢复的日志记录。

<strong>场景B：手动断点启动操作</strong>
对于源端服务，KFS支持“断点启动操作”，允许DBA在故障排除后，手动指定从特定断点继续同步。

1.  <strong>操作</strong>：使用KFS提供的服务管理命令，对源端服务执行断点启动。
2.  <strong>预期结果</strong>：同步任务从指定位点重新开始，不重复解析已确认提交的数据。
3.  <strong>验证方法</strong>：对比故障发生前的最后一条同步记录与恢复后的第一条记录，确认位点连续。

<strong>⚠️警告</strong>：在执行手动断点启动前，务必确认源端数据库日志未被清理，否则可能导致位点丢失，进而引发数据不一致。

## 5. 验证数据一致性

断点续传生效后，必须验证源端与目标端的数据一致性。

<strong>测试1：模拟网络中断并恢复</strong>
1.  <strong>操作</strong>：在同步进行中，断开网络或暂停源端数据库写入。
2.  <strong>恢复</strong>：恢复网络或数据库，KFS应自动重连。
3.  <strong>验证</strong>：
    *   检查KFS进程状态为 `Running`。
    *   监控同步延迟（`appliedLatency`）逐渐降低至0。
    *   对比中断前后源端和目标端的记录数增量，确认无数据丢失或重复。

<strong>测试2：主备集群切换后的续传</strong>
1.  <strong>操作</strong>：执行源端数据库主备切换。
2.  <strong>恢复</strong>：KFS应支持自动识别新主库并断点续传。若配置了HA集群，需确保 `repl_ha_master_cluster_server_lists` 包含新主库地址。
3.  <strong>验证</strong>：确认同步链路未中断，且 `appliedLastSeqno` 持续增长。

## 6. 常见问题与最佳实践

### Q: 断点续传失败，提示位点丢失？
<strong>A:</strong> 通常是因为源端数据库日志被清理或归档策略过严。请检查源端数据库的日志保留策略，确保在断点续传期间日志不被删除。同时确认KFS配置文件中的位点存储路径权限正确。

### Q: 网络恢复后，同步速度极慢？
<strong>A:</strong> 这可能是由于大量积压事务导致。KFS在处理积压数据时，CPU和IO使用率可能短暂升高。建议检查网络带宽，或分批处理积压数据。查看 `replicator-user.log` 是否有错误堆积。

### Q: 如何确认断点续传是否真的生效？
<strong>A:</strong> 通过对比源端和目标端在故障期间的数据增量。检查KFS日志中的位点记录是否连续，且 `appliedLastSeqno` 在故障恢复后没有回退或跳跃式异常增长。

### 💡 建议
*   <strong>定期备份KFS位点文件</strong>：防止位点文件损坏导致无法断点续传。
*   <strong>监控同步延迟</strong>：设置告警，及时发现网络或数据库故障。
*   <strong>测试主备切换流程</strong>：在生产环境切换前，先在测试环境验证断点续传功能，确保配置无误。
*   <strong>合理设置日志保留策略</strong>：确保源端数据库日志在断点续传期间不被清理，这是断点续传成功的基础。

通过上述配置与验证步骤，您可以确保KFS在复杂网络环境和数据库故障场景下，依然能够提供稳定、一致的数据同步服务。具体兼容性建议联系厂商确认，以确保与您的源端数据库版本完全匹配。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
