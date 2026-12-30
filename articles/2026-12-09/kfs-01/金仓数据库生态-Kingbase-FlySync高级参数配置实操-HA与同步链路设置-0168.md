# 金仓数据库生态｜Kingbase FlySync高级参数配置实操：HA与同步链路设置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e686c296-7b27-4faf-b19e-23286e724d4a.webp)

本文旨在指导运维工程师配置电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的高级参数，重点涵盖HA集群模式开启、节点优先级定义、自动恢复策略、序列化检查及同步范围过滤。适用环境为已部署KFS基础服务的生产或测试环境，需提升高可用性或精细化控制同步链路稳定性的场景。

## 操作目标与环境准备

操作目标是通过修改核心配置文件，实现KFS的高可用集群部署及同步行为的精细化控制。<strong>关键配置包括开启HA模式、定义节点优先级、设置自动恢复策略以及配置数据一致性KV前缀。</strong>

在开始配置前，请确保满足以下环境要求：
1.  <strong>系统环境</strong>：Linux操作系统（如CentOS 7+或Ubuntu 18.04+），且已安装Java运行环境。
2.  <strong>前置检查</strong>：确认KFS基础服务已安装且进程运行正常。
3.  <strong>网络连通性</strong>：确保源端与目标端数据库网络互通，且防火墙已开放关键默认端口。

<strong>关键端口白名单</strong>：
*   <strong>HTTP/管控端口</strong>：8081（HA示例端口，具体以配置为准，管控平台默认8089，服务中心8090，比对服务8091，此处以HA示例8081为准进行配置参考）。
*   <strong>RMI/JMX端口</strong>：11000（默认）。
*   <strong>KUFL端口</strong>：3112（默认）。

## 安装部署与配置备份

本文聚焦于高级参数配置，假设基础软件已通过 `fspm install` 完成安装。若需重新部署，请参照官方部署手册。在进行任何高级参数修改前，必须执行备份操作，以防配置错误导致服务不可用。

<strong>步骤 1：备份原有配置文件</strong>

在Linux终端中，备份当前的配置文件。假设安装目录为 `/opt/kfs/install`，配置文件位于 `conf` 目录下。

```bash
# 进入配置目录
cd /opt/kfs/install/conf

# 备份 server.conf 或 flysync.ini（根据实际文件名）
cp server.conf server.conf.bak_$(date +%Y%m%d)
```

<strong>预期结果</strong>：
生成带有时间戳的备份文件，无报错信息。

<strong>验证方法</strong>：
执行 `ls -l server.conf.bak_*`，确认备份文件存在且大小与原文件一致。

⚠️ <strong>警告</strong>：
直接修改配置文件可能导致服务启动失败或数据同步中断。务必先备份，并在测试环境验证通过后再应用于生产环境。

<strong>步骤 2：编辑核心配置文件</strong>

使用文本编辑器（如 `vi` 或 `nano`）打开配置文件。KFS的高级参数主要分布在 `flysync.ini` 或 `server.conf` 中，具体取决于部署版本和模式。以下以通用的INI格式为例进行说明。

```ini
# 示例：编辑 flysync.ini 或 server.conf
[defaults]
# 其他基础配置...
```

<strong>预期结果</strong>：
文件打开成功，光标位于可编辑状态。

## 高级参数配置步骤

### 1. 开启HA集群模式与节点定义

KFS支持通过配置参数开启高可用（HA）集群模式，并定义节点优先级以支持主备选举。

<strong>步骤 1：配置HA模式开关</strong>

在 `[defaults]` 或对应服务段中，设置 `repl_ha_cluster_mode` 为 `true`。

```ini
[defaults]
# 开启HA集群模式
repl_ha_cluster_mode=true
```

<strong>预期结果</strong>：
服务识别到HA模式已启用，准备进行集群通信初始化。

<strong>步骤 2：定义节点ID与优先级</strong>

配置 `nodeId` 参数，格式为 `IP:端口::优先级`。例如，节点IP为 `DB_HOST`，端口为 `8081`，优先级为 `100`。

```ini
[defaults]
# 节点ID格式：IP:端口::优先级
nodeId=DB_HOST:8081::100
```

<strong>预期结果</strong>：
节点成功注册到集群，优先级数字越大，在选举中通常越优先（具体逻辑需参考版本说明，通常高优先级用于主节点选举）。

<strong>验证方法</strong>：
重启KFS服务后，查看日志文件 `fsrepsvc.log`，确认HA模式已加载，无节点ID冲突报错。

### 2. 配置自动恢复策略

为确保同步链路在网络抖动或临时故障时的稳定性，KFS支持配置自动恢复尝试次数及间隔。

<strong>步骤 1：设置恢复参数</strong>

在 `[defaults]` 或对应服务段中，配置以下三个关键参数：
*   `repl_auto_recovery_max_attempts`：最大尝试次数。
*   `repl_auto_recovery_delay_interval`：初始重试间隔。
*   `repl_auto_recovery_reset_interval`：重置间隔。

```ini
[defaults]
# 最大尝试次数（示例值：100）
repl_auto_recovery_max_attempts=100
# 初始重试间隔（示例值：10s）
repl_auto_recovery_delay_interval=10s
# 重置间隔（示例值：300s）
repl_auto_recovery_reset_interval=300s
```

<strong>预期结果</strong>：
当同步链路中断时，KFS将根据设定的次数和间隔自动尝试重连，避免人工干预。

<strong>验证方法</strong>：
模拟网络中断，观察日志中是否出现自动重连记录，并确认重连次数未超过 `repl_auto_recovery_max_attempts` 限制。

### 3. 配置数据一致性KV前缀

为确保源端和目标端数据的一致性判断，KFS支持配置 `ha.KVPrefix` 参数。

<strong>步骤 1：设置KV前缀</strong>

在 `[defaults]` 或对应服务段中，配置 `property=ha.KVPrefix`。源端和目标端必须配置相同的前缀名。

```ini
[defaults]
# 设置KV前缀，用于一致性判断
property=ha.KVPrefix=my_sync_prefix
```

<strong>预期结果</strong>：
存储和比对数据时，KFS将使用该前缀判断数据归属，确保源端和目标端的一致性。

<strong>验证方法</strong>：
检查源端和目标端的配置文件，确认 `ha.KVPrefix` 值完全一致。

### 4. 配置序列化检查与重试

KFS支持配置序列化检查及最大重试次数，以处理数据传输过程中的序列化问题。

<strong>步骤 1：设置序列化检查参数</strong>

在 `[defaults]` 或对应服务段中，配置以下参数：
*   `property=replicator.extractor.kufl-remote.checkSerialization`：是否检查序列化。
*   `property=replicator.extractor.kufl-remote.maxAttempts`：最大重试次数。

```ini
[defaults]
# 是否检查序列化（true/false）
property=replicator.extractor.kufl-remote.checkSerialization=false
# 最大重试次数
property=replicator.extractor.kufl-remote.maxAttempts=2
```

<strong>预期结果</strong>：
当提取器遇到序列化问题时，将根据配置决定是否检查及重试次数。

<strong>验证方法</strong>：
模拟序列化错误，观察日志中是否触发重试机制，并确认重试次数不超过 `maxAttempts`。

### 5. 配置同步范围过滤

KFS支持通过 `replicator.filter.replicate.do` 参数指定同步范围，默认解析所有表对象DML。

<strong>步骤 1：设置同步范围</strong>

在 `[defaults]` 或对应服务段中，配置 `property=replicator.filter.replicate.do`，指定需要同步的表名。

```ini
[defaults]
# 指定同步范围，例如只同步 table1 和 table2
property=replicator.filter.replicate.do=table1,table2
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：
KFS仅同步指定的表对象，减少不必要的网络传输和负载。

<strong>验证方法</strong>：
在源端插入测试数据到 `table1` 和 `table2`，以及非指定表 `table3`。在目标端查询，确认仅 `table1` 和 `table2` 有数据同步。

## 验证测试

完成配置后，需进行全面的验证测试，确保HA集群、自动恢复及同步过滤功能正常。

### 1. 服务启动验证

<strong>步骤 1：重启KFS服务</strong>

```bash
# 重启KFS服务（具体命令视部署方式而定）
systemctl restart kfs
# 或执行启动脚本
/opt/kfs/install/bin/replicator start
```

<strong>预期结果</strong>：
服务启动成功，无报错信息。

<strong>验证方法</strong>：
执行 `systemctl status kfs` 或查看日志 `fsrepsvc.log`，确认服务状态为 `ONLINE`。

### 2. HA状态验证

<strong>步骤 1：查看HA状态</strong>

```bash
# 查看KFS管理控制台或通过命令行工具
fsrepctl services
```

<strong>预期结果</strong>：
确认 `repl_ha_cluster_mode` 状态为 `Active`，且节点优先级显示正确。

<strong>验证方法</strong>：
检查日志中是否有HA选举成功的信息，确认节点ID和优先级配置生效。

### 3. 同步链路验证

<strong>步骤 1：插入测试数据</strong>

在源端数据库中，向指定表插入测试数据。

```sql
-- 在源端执行
INSERT INTO table1 (id, name) VALUES (1, 'test1');
INSERT INTO table2 (id, name) VALUES (1, 'test2');
INSERT INTO table3 (id, name) VALUES (1, 'test3');
```

<strong>预期结果</strong>：
数据插入成功。

<strong>步骤 2：验证目标端数据</strong>

在目标端数据库中，查询同步表。

```sql
-- 在目标端执行
SELECT * FROM table1;
SELECT * FROM table2;
SELECT * FROM table3;
```

<strong>预期结果</strong>：
`table1` 和 `table2` 中有同步的数据，`table3` 中无数据。

<strong>验证方法</strong>：
对比源端和目标端数据，确认同步范围过滤生效。

## 常见问题

### Q：配置HA后节点无法选举？
<strong>A：</strong> 检查 `nodeId` 格式是否为 `IP:8081::优先级`，且端口 `8081` 是否被防火墙拦截。确保源端和目标端的 `nodeId` 唯一。

### Q：自动恢复未生效？
<strong>A：</strong> 检查 `repl_auto_recovery_max_attempts` 是否设置为 `0`（禁用），并确保 `repl_auto_recovery_delay_interval` 配置合理。确认网络连通性正常。

### Q：数据不一致报错？
<strong>A：</strong> 检查源端和目标端的 `ha.KVPrefix` 是否完全一致。确保前缀名拼写无误，且包含在同步范围内。

### Q：同步范围未过滤？
<strong>A：</strong> 检查 `replicator.filter.replicate.do` 参数是否已正确加载，注意逗号分隔符和表名大小写。确认参数位于正确的配置段中。

### Q：端口冲突怎么办？
<strong>A：</strong> 默认端口 `8081`/`11000`/`3112` 已被占用时，需在配置文件中修改对应端口参数并重启，同时更新防火墙规则。确保新端口在防火墙白名单中。

## 最佳实践

💡 <strong>建议</strong>：
在生产环境中，建议显式配置 `repl_auto_recovery_max_attempts` 为大于 `0` 的值，以增强链路韧性，避免因临时网络抖动导致同步中断。

💡 <strong>建议</strong>：
对于大数据量场景，务必配置 `replicator.filter.replicate.do` 进行白名单过滤，避免全表同步造成的性能瓶颈和网络拥塞。

💡 <strong>建议</strong>：
定期监控KFS的RMI（11000）和KUFL（3112）端口连接状态，确保底层传输通道稳定。同时，关注 `fsrepsvc.log` 中的 `state: ONLINE` 状态，及时发现并处理同步异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
