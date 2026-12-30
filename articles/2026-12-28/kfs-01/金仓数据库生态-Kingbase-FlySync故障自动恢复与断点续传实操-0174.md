# 金仓数据库生态｜Kingbase FlySync故障自动恢复与断点续传实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7b6e774a-53d2-470e-bc40-d01d9e3852ea.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，通过具体的配置与验证步骤，实现KFS在数据库宕机、网络抖动或硬件故障后的<strong>故障自动恢复</strong>与<strong>断点续传</strong>。通过正确配置，确保在故障恢复后同步链路自动重建，<strong>最小化数据同步延迟和数据丢失</strong>，保障业务连续性。

适用环境：Linux操作系统（CentOS 7+ / Ubuntu 18.04+），Kingbase FlySync <strong>V1R2及以上版本</strong>（企业版推荐）。

## 1. 操作目标与环境准备

在开始配置前，需明确操作目标：利用KFS内置[的可靠性](https://bbs.kingbase.com.cn/knowledge/kes/运维与故障诊断/故障排查与处理/Kingbase故障诊断标准化方案)增强功能，实现源端或目标端数据库故障重启后的自动重连，以及同步进程中断后的断点续传。

<strong>适用版本与环境要求：</strong>
*   <strong>软件版本</strong>：Kingbase FlySync <strong>V1R2及以上</strong>。该版本显著增强了可靠性，明确包含故障自动恢复功能。
*   <strong>操作系统</strong>：Linux (CentOS 7+/Ubuntu 18.04+)，需具备 `systemd` 服务管理工具。
*   <strong>数据库</strong>：多种主流数据库及数据源（如关系型数据库、开源数据库、云数据库等），具体兼容性需结合版本确认。
*   <strong>网络</strong>：源数据库、目标数据库与KFS Server之间需保持网络连通性。

## 2. 安装部署与前置检查

### 2.1 依赖项检查清单

在安装KFS前，请确保满足以下前置条件：
1.  <strong>系统服务管理</strong>：确认系统已安装并启用 `systemd`，用于配置KFS服务开机自启。
2.  <strong>网络连通性</strong>：测试源DB、目标DB与KFS Server之间的端口连通性（如RMI端口11000、KUFL端口3112等）。
3.  <strong>磁盘空间</strong>：确保KFS安装目录及持久化数据目录（`dataPath`）有足够空间存放同步位点信息和日志。

### 2.2 安装部署步骤

1.  <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
    ```bash
    # 示例：解压至 /opt/kfs
    tar -zxvf kfs-install-package.tar.gz -C /opt/kfs
    ```
2.  <strong>初始化工作目录</strong>：确保安装目录权限正确，通常由安装用户拥有。
3.  <strong>验证安装</strong>：执行版本检查命令，确认版本符合V1R2及以上要求。
    ```bash
    # 验证KFS版本
    <安装包解压目录>/tools/kfs --version
    ```
    <strong>预期结果</strong>：输出版本号，主版本号及修订号应表明支持V1R2及以上特性。

## 3. 故障自动恢复与断点续传配置

KFS的故障自动恢复与断点续传能力主要依赖于 `flysync.ini` 配置文件中的连接重试参数、HA集群配置以及服务守护机制。

### 3.1 关键配置文件解析

KFS的核心配置位于 `$HOME/flysync.ini`。对于故障恢复，重点关注 `[defaults]` 段及数据源配置段（如 `[mysql_master]`、`[kes_slave]`）。

<strong>关键配置项说明：</strong>
*   <strong>连接重试机制</strong>：KFS支持连接数据源失败时的自动重连，<strong>默认重试次数为5次</strong>。
*   <strong>恢复参数</strong>：支持配置自动恢复的最大尝试次数、延迟间隔和重置间隔。
    *   `repl_auto_recovery_max_attempts`：最大恢复尝试次数（默认示例值为30）。
    *   `repl_auto_recovery_delay_interval`：恢复延迟间隔（默认示例值为60s）。
    *   `repl_auto_recovery_reset_interval`：恢复重置间隔（默认示例值为300s）。
    *   *注意：手册中的100/10s/300s为示例值，实际部署请根据业务容忍度调整，并标注为“示例”。*

### 3.2 配置自动重连与重试

在数据源配置段（如 `[mysql_master]`）中，确保以下参数正确设置：

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
# ... 其他配置 ...

# 自动恢复参数配置
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>验证方法</strong>：修改配置后，执行 `fspm validate` 检查配置语法是否正确。
```bash
# 校验 flysync.ini 配置
fspm validate
```
<strong>预期结果</strong>：无报错信息，提示配置校验通过。

### 3.3 配置断点续传机制

KFS通过持久化同步位点信息实现断点续传。
1.  <strong>持久化目录</strong>：确保 `dataPath` 指向的目录（如 `../data`）具有写权限，且不被系统自动清理。
2.  <strong>位点记录</strong>：KFS在同步过程中会自动记录检查点（Checkpoint）信息。当同步进程重启时，会自动读取该位点，从断点处继续同步，无需全量重传。

### 3.4 服务守护与开机自启配置

为确保硬件故障或服务器重启后KFS能自动恢复，需配置服务守护与开机自启。

<strong>⚠️ 警告</strong>：修改系统服务配置前，请备份原配置文件，避免误操作导致服务无法启动。

1.  <strong>配置开机自启</strong>：
    ```bash
    # 启用KFS服务开机自启
    systemctl enable kfssvc
    ```
2.  <strong>服务守护</strong>：KFS通过服务守护机制处理进程崩溃（如内存溢出、运行时异常）。当进程异常退出时，systemd可自动重启服务，配合KFS内部的断点续传逻辑，实现故障恢复。

## 4. 验证测试：模拟故障与自动恢复

### 4.1 验证自动重连能力

1.  <strong>操作</strong>：在KFS同步过程中，暂停源端数据库服务（模拟数据库故障）。
2.  <strong>预期</strong>：KFS日志中应显示连接失败，并开始自动重试（默认5次）。
3.  <strong>恢复</strong>：重启源端数据库服务。
4.  <strong>验证</strong>：观察KFS状态。
    ```bash
    # 查看同步服务状态
    fsrepctl services
    ```
    <strong>预期结果</strong>：KFS自动重新连接数据库，状态变为 `state: ONLINE`，并继续同步数据，无需人工干预。

### 4.2 验证断点续传能力

1.  <strong>操作</strong>：停止KFS同步进程，记录当前同步位点（可通过日志或管理界面查看）。
2.  <strong>恢复</strong>：重启KFS进程。
3.  <strong>验证</strong>：检查KFS是否从记录的位点继续同步。
    ```bash
    # 查看同步状态及序列号
    fsrepctl -service replicator status
    ```
    <strong>预期结果</strong>：KFS读取持久化位点，`appliedLastSeqno` 从断点处继续增长，未丢失数据。

### 4.3 HA场景下的故障恢复验证

在HA部署场景下，验证源端或目标端DB故障恢复后的自动连接机制。

1.  <strong>操作</strong>：模拟HA环境中源端DB主节点故障。
2.  <strong>验证</strong>：
    *   若源端DB故障恢复（重启），KFS应自动连接数据库并同步数据。
    *   若目标端DB故障恢复，KFS亦可自动连接并同步。
    *   <strong>注意</strong>：KFS本身不执行DB主备切换，它依赖DB连接配置的自动重连机制。需确保KFS配置了高可用连接串或VIP，以应对DB主备切换场景。

## 5. 常见问题排查 (FAQ)

### Q：KFS的故障自动恢复具体依赖什么机制？是操作系统级还是应用级？
A：结合服务守护机制（OS级，如systemd）处理进程崩溃，结合应用层逻辑（重试5次、断点记录）处理网络/DB连接故障。

### Q：如果数据库故障时间过长，KFS的断点续传会失效吗？
A：需确认源端归档日志是否被清理。若源端日志被覆盖，断点续传可能失败，需全量重传。

### Q：自动重连的默认次数是多少？可以修改吗？
A：默认重试次数为5次。可通过配置文件调整。

### Q：如何在HA部署中配置KFS以支持源端DB故障后的自动切换？
A：KFS本身不执行DB主备切换，它依赖DB连接配置的自动重连机制。需确保KFS配置了高可用连接串或VIP。

### Q：V1R2之前的版本支持断点续传吗？
A：故障自动恢复与断点续传增强功能明确从V1R2版本开始。旧版本可能不支持或支持有限，建议升级至V1R2及以上版本。

## 6. 最佳实践与建议

### 6.1 监控与告警配置建议
建议配置KFS服务的监控告警，重点关注 `state: ONLINE / OFFLINE / ERROR` 状态变化及 `appliedLatency` 延迟指标。当检测到频繁重连或状态为ERROR时，及时介入排查。

### 6.2 定期检查持久化位点文件完整性
定期检查 `dataPath` 目录下的位点文件，确保其未被损坏或误删。若位点文件丢失，KFS可能无法从断点续传，需重新全量同步。

### 6.3 避免长时间停机导致位点过期
若源端数据库长时间停机，可能导致源端归档日志被清理，进而影响断点续传。建议监控源端日志保留策略，确保在KFS故障恢复期间，源端日志仍可用。

---
*注：本文所述配置参数及行为基于Kingbase FlySync V1R2及以上版本。具体兼容性、端口及性能指标建议结合官方最新文档或向厂商确认。*

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
