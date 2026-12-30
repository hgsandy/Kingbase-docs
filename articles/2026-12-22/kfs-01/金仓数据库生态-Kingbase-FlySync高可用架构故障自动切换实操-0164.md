# 金仓数据库生态｜Kingbase FlySync高可用架构故障自动切换实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ae65e029-9f6d-4dc3-9a07-03799800eb45.webp)

本文旨在指导运维工程师在 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)高可用（HA）架构下，完成故障自动切换配置、验证及恢复操作。适用场景包括单向主备实时容灾、双中心双活等架构。操作前需确保已部署好底层数据库主备集群，并确认 KFS 许可证包含 HA 功能模块。

## 1. 环境准备与前置检查

在开始配置前，必须确保源端与目标端的基础环境满足高可用要求。

- <strong>系统一致性</strong>：检查源端与目标端操作系统版本及内核参数，确保 Linux/Windows 环境一致。
- <strong>数据库主备就绪</strong>：确认底层数据库主备集群同步状态正常，VIP（虚拟 IP）漂移测试已通过。
- <strong>网络连通性</strong>：确保 KFS 服务端口与数据库端口之间防火墙策略允许通信，特别是 HA 集群节点间及 KFS 与数据库间的网络互通。
- <strong>许可证检查</strong>：确认 KFS 许可证已激活 HA 相关功能模块。

## 2. 安装部署高可用节点

[KFS 的高可用能力依赖于多节点部署](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)。请严格按照以下步骤安装源端与目标端 KFS 服务。

<strong>步骤 1：解压与初始化配置</strong>

在安装用户 `$HOME` 目录下解压安装包，并编写 `flysync.ini` 配置文件。

```ini
# flysync.ini 示例片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

> ⚠️ <strong>警告</strong>：`repl_ha_local_cluster_server_lists` 必须列出目标端集群成员，`repl_ha_master_cluster_server_lists` 必须列出源端集群成员，两者不得混列。HA 至少需要 2 台物理机器加 1 个虚拟节点，未达半数节点在线时不会触发切换。

<strong>步骤 2：校验与安装</strong>

执行校验命令，确保配置无误后安装服务。

```bash
# 校验配置
fspm validate

# 安装服务
fspm install
```

<strong>步骤 3：启动服务</strong>

复制 `license.dat` 到安装目录，并启动 replicator 服务。

```bash
# 启动服务
replicator start

# 验证服务状态，应看到 state: ONLINE
fsrepctl services
```

## 3. 配置故障自动恢复与断点续传

KFS 企业版支持同步软件故障自动恢复及主备切换后的断点续传。核心机制是通过配置恢复参数和日志保留策略，确保在故障发生后能自动重连并继续同步。

<strong>步骤 1：配置自动恢复参数</strong>

在 `flysync.ini` 的对应数据源段（如 `[mysql_master]` 或 `[kes_slave]`）中，配置自动恢复参数。默认值通常为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。

```ini
[mysql_master]
role=master
master=DB_HOST
# ... 其他配置 ...
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

> 💡 <strong>建议</strong>：`repl_auto_recovery_max_attempts` 设置为 30 次可覆盖大多数短暂网络抖动场景，避免频繁人工干预。

<strong>步骤 2：配置日志保留策略</strong>

为确保断点续传有效，必须保证同步日志保留时间覆盖故障恢复窗口。

```ini
[mysql_master]
# ... 其他配置 ...
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

> ⚠️ <strong>警告</strong>：若日志清理时间超过保留策略，可能导致无法断点续传，需进行全量初始化。请根据业务数据量调整日志保留策略。

<strong>步骤 3：验证配置生效</strong>

重启 KFS 服务，检查日志是否有连接成功记录。

```bash
# 重启服务
replicator restart

# 查看日志，确认无报错
tail -f /opt/kfs/install/logs/fsrepsvc.log
```

## 4. 验证故障自动切换与断点续传

通过模拟数据库主备切换和网络故障，验证 KFS 的自动恢复能力。

<strong>测试 1：数据库主备自动切换验证</strong>

1.  <strong>操作</strong>：在主库执行 `kill -9` 模拟故障，观察 VIP 漂移及备库升主。
2.  <strong>预期结果</strong>：备库升主成功，KFS 日志显示连接断开后重新连接至新主库。
3.  <strong>验证方法</strong>：检查 KFS 进程状态，确认同步线程重新启动，且无数据丢失告警。

<strong>测试 2：断点续传验证</strong>

1.  <strong>操作</strong>：在主备切换期间，源端持续写入数据。
2.  <strong>预期结果</strong>：切换完成后，目标端数据与源端最终一致，中间缺失数据通过断点续传补齐。
3.  <strong>验证方法</strong>：对比切换前后源端与目标端的表记录数或关键业务数据一致性。

<strong>测试 3：网络故障恢复验证</strong>

1.  <strong>操作</strong>：使用 `iptables` 阻断 KFS 与数据库间网络。
2.  <strong>预期结果</strong>：KFS 进入重试状态；网络恢复后，KFS 自动恢复同步。
3.  <strong>验证方法</strong>：检查 `fsrepsvc.log` 中的连接恢复时间戳，确认同步状态恢复为 `state: ONLINE`。

## 5. 常见问题

### Q：主备切换后，KFS 同步延迟增加怎么办？
A：断点续传期间，KFS 可能需追赶大量积压日志，导致短暂延迟。建议优化日志保留策略确保日志完整，并监控同步线程状态。

### Q：切换后 KFS 进程崩溃，如何恢复？
A：检查 KFS 服务日志，确认是否为连接数据库失败。若配置了 VIP，确保 VIP 在新主库上正确绑定。必要时重启 KFS 服务。

### Q：如何确认断点续传是否生效？
A：查看 KFS 日志，搜索 "resume" 或 "checkpoint" 关键字，确认同步位点是否从断点处继续。

### Q：网络中断时间过长，日志被清理怎么办？
A：若日志清理时间超过保留策略，可能导致无法断点续传。需调整日志保留策略或进行全量初始化。

### Q：自动切换是否支持多中心多活架构？
A：是的，KFS 支持多中心多活实时容灾，但需确保各中心间的网络延迟在允许范围内，并正确配置各中心的 KFS 实例。

## 6. 最佳实践

- <strong>网络稳定性优先</strong>：确保源端、目标端与 KFS 之间的网络高可用，使用专线或冗余链路。
- <strong>监控告警集成</strong>：将 KFS 同步状态、延迟、队列长度纳入监控体系，设置断连告警。
- <strong>定期演练</strong>：定期进行主备切换演练，验证断点续传功能及数据一致性。
- <strong>参数调优</strong>：根据业务数据量调整日志保留时间和重试参数，平衡资源占用与恢复能力。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
