# 金仓数据库生态｜Kingbase FlySync通用参数配置与默认端口实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/13367946-2bfe-4fc8-a7ee-eeb755de7abf.webp)

本文档旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，完成KFS核心通用参数的配置。重点解决HA高可用切换参数、基础服务端口（RMI/Kufl）及同步过滤范围的配置问题，确保同步链路稳定及HA切换正常。适用环境为Linux操作系统，基于KFS标准部署流程。

## 1. 环境准备与端口规划

在开始配置前，需确认系统前置条件并规划端口资源。KFS作为独立于数据库运行的数据同步软件，依赖特定的内部通信端口。

<strong>预期结果</strong>：确认防火墙已开放必要端口，Java环境就绪，源/目标数据库实例可连通。

<strong>操作步骤</strong>：

1.  <strong>检查Java环境</strong>：确保系统已安装兼容版本的JDK。
2.  <strong>规划端口</strong>：根据KFS架构，需预留以下端口供内部通信使用。
    *   <strong>RMI端口</strong>：默认 <strong>11000</strong>。用于KFS内部服务间的远程调用通信。
    *   <strong>Kufl端口</strong>：默认 <strong>3112</strong>。用于捕获源端变更数据日志（Change Data Capture）。
    *   <strong>HA节点通信端口</strong>：示例中常使用 <strong>8081</strong>，用于HA集群节点间的心跳与状态同步。注意：此端口为示例值，实际部署需根据 `nodeLists` 配置调整。

⚠️ <strong>警告</strong>：修改端口需确保集群所有节点配置一致，且防火墙放行对应端口。若端口被占用，服务将无法启动。

<strong>验证方法</strong>：
执行 `netstat -anp | grep <端口号>` 或 `ss -tlnp | grep <端口号>`，确认端口未被其他进程占用，或确认当前状态为 `LISTEN` 前，需确保配置已更新。

## 2. 安装部署与基础配置

KFS的安装与配置遵循标准命令行形态。在 `$HOME` 目录下编写 `flysync.ini`，并通过 `fspm` 工具进行校验和安装。

<strong>预期结果</strong>：`flysync.ini` 校验通过，服务安装成功，License加载正常。

<strong>操作步骤</strong>：

1.  <strong>编写配置文件</strong>：在 `$HOME` 下创建 `flysync.ini`。需包含 `[defaults]` 及源/目标端配置段。
2.  <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数），检查语法错误。
3.  <strong>安装服务</strong>：执行 `fspm install`。
4.  <strong>加载License</strong>：复制 `license.dat` 到安装目录。
5.  <strong>启动服务</strong>：执行 `replicator start`。

<strong>关键配置示例</strong>：

在 `flysync.ini` 中，基础服务端口配置如下：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，观察输出中 `state: ONLINE`。若状态为 `ERROR` 或 `OFFLINE`，需检查日志 `fsrepsvc.log` 中的端口绑定信息。

## 3. HA高可用参数配置

KFS支持高可用（HA）集群部署，需配置恢复参数以确保在节点故障时能自动切换。

<strong>预期结果</strong>：HA集群模式启用，节点间心跳正常，故障时能自动触发恢复机制。

<strong>操作步骤</strong>：

1.  <strong>启用HA模式</strong>：在 `[defaults]` 段设置 `repl_ha_cluster_mode=true`。
2.  <strong>配置恢复参数</strong>：
    *   `repl_auto_recovery_max_attempts`：默认 <strong>100</strong>。设置自动恢复最大尝试次数。
    *   `repl_auto_recovery_delay_interval`：默认 <strong>10s</strong>（示例值）。失败后重试延迟时间。
    *   `repl_auto_recovery_reset_interval`：默认 <strong>300s</strong>。重置计数器间隔。
3.  <strong>配置集群节点列表</strong>：
    *   目标端本地集群列表：`repl_ha_local_cluster_server_lists`
    *   源端主集群列表：`repl_ha_master_cluster_server_lists`
    *   节点格式：`IP:PORT::PRIORITY`。例如：`DB_HOST:8081::100`。

⚠️ <strong>警告</strong>：HA至少需要2台机器加1个可ping通的虚拟节点。未达到半数节点在线时，HA不会选主。虚拟节点的端口通常设为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

<strong>验证方法</strong>：
重启服务后，检查日志 `fsrepsvc.log`，确认HA握手成功。可通过 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪。

## 4. 同步过滤与一致性配置

为确保数据同步的准确性和HA切换的安全性，需配置同步过滤规则及集群标识。

<strong>预期结果</strong>：仅同步指定库表，HA切换时源端与目标端标识一致，避免数据冲突。

<strong>操作步骤</strong>：

1.  <strong>配置同步范围</strong>：
    *   使用 `property=replicator.filter.replicate.do` 指定同步对象。例如：`flysync.*`。
    *   此参数控制同步范围，而非仅指定解析库。
2.  <strong>配置键前缀一致性</strong>：
    *   `property=ha.KVPrefix`：<strong>必须</strong>在源端和目标端保持一致。若不一致，HA切换时可能导致状态混乱或失败。
3.  <strong>配置性能参数</strong>：
    *   `property=replicator.applier.dbms.maxRowBatchSize`：示例值为 <strong>5000</strong>。用于调整批量写入大小，提升性能。
    *   `property=replicator.extractor.dbms.serverId`：设置源端服务器ID，确保唯一性。

<strong>验证方法</strong>：
在源端插入测试数据，观察目标端是否实时出现。检查 `replicator-user.log`，确认过滤规则生效，未同步的表无日志记录。

## 5. 常见问题 (FAQ)

### Q：HA 切换时提示 KVPrefix 不一致，如何解决？
A：检查源端和目标端 `flysync.ini` 中的 `property=ha.KVPrefix` 配置，确保两者字符串完全一致。修改后需重启 KFS 服务并重新初始化 HA 状态。

### Q：启动 KFS 服务时报端口 11000 或 3112 被占用，如何排查？
A：使用 `netstat -anp | grep 11000` 或 `3112` 查看占用进程。确认是否为其他 KFS 实例或冲突服务。若为冲突，需在配置文件中修改 `rmi-port` 或 `kufl-port` 为空闲端口，并同步更新 `nodeLists` 中的端口信息。

### Q：生产环境同步延迟高，能否调整 `maxRowBatchSize`？
A：可以。默认值可能较低。尝试增大 `property=replicator.applier.dbms.maxRowBatchSize`（如示例中的 5000）。注意：过大的值会增加内存消耗，需根据服务器内存逐步调整并压测。

### Q：`repl_auto_recovery_max_attempts` 设为 0 有什么风险？
A：设为 0 通常意味着禁用自动恢复或立即停止重试。在网络抖动或短暂故障时，可能导致 HA 节点无法自动恢复连接，需人工介入或导致服务状态僵死。建议保持默认值 100 或根据网络稳定性适当调高。

### Q：如何确认 Kufl 端口 3112 配置生效？
A：服务启动后，执行 `netstat -tlnp | grep 3112`。如果看到 LISTEN 状态，说明配置生效。同时检查 KFS 启动日志，确认无端口绑定错误。

## 6. 最佳实践

💡 <strong>建议</strong>：生产环境建议显式配置 `ha.KVPrefix`，不要依赖默认值，以避免因配置遗漏导致的HA切换失败。

💡 <strong>建议</strong>：定期监控 `repl_auto_recovery` 相关日志，避免频繁重试消耗系统资源。若发现频繁重试，需排查网络稳定性或源端负载。

💡 <strong>建议</strong>：端口规划时，建议将 RMI/Kufl 端口与非标准端口区分，便于安全审计和故障排查。确保防火墙规则仅允许必要的IP访问这些端口。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
