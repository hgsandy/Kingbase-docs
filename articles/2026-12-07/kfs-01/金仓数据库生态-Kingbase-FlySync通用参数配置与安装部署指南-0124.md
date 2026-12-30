# 金仓数据库生态｜Kingbase FlySync通用参数配置与安装部署指南

本文档旨在为DBA和运维工程师提供一份“跟着做就能跑通”的实操指南。我们将围绕电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的安装链路、通用参数配置及验证方法展开。通过本文，读者将掌握核心端口规范、同步范围控制及高可用集群的关键配置，确保异构数据同步链路稳定运行。

## 1. 操作目标

### 1.1 本文档适用范围
本指南适用于已采购KFS的DBA和运维工程师。重点解决部署过程中的配置困惑，特别是<strong>端口白名单管理</strong>与<strong>同步链路验证</strong>。文中涉及的参数配置基于官方标准实践，适用于多种主流关系型数据库、开源数据库、云数据库及消息队列的异构同步场景。

### 1.2 预期成果
完成本指南操作后，您将能够：
1. 独立完成KFS的标准命令行安装与初始化。
2. 准确配置RMI、KUFL及HA集群端口，避免网络冲突。
3. 通过`flysync.ini`实现源端到目标端的实时同步控制。
4. 快速验证服务状态，确认同步链路处于`ONLINE`状态。

## 2. 环境准备

### 2.1 系统与环境要求
确保目标服务器运行主流Linux发行版。安装用户需具备sudo权限，且`$HOME`目录下有写入权限。<strong>KFS版本序列与数据库产品相互独立</strong>，请确保操作系统内核版本符合安装包要求。

### 2.2 前置检查清单
- [ ] 确认防火墙已开放必要端口（详见第4节）。
- [ ] 确认源端与目标端数据库网络互通。
- [ ] 准备`license.dat`文件，确保其位于安装目录可访问路径。
- [ ] 检查磁盘空间，确保`/opt/kfs`目录所在分区有足够空间存放日志与数据。

## 3. 安装部署

### 3.1 解压与目录结构
使用安装用户登录服务器，解压安装包至指定目录。
```bash
# 假设安装包名为 kfs-installer.tar.gz
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```
预期结果：`/opt/kfs`目录下生成`install`、`conf`等子目录。

### 3.2 环境变量配置
KFS不依赖`KFS_HOME`等环境变量，配置信息直接写入`flysync.ini`。安装过程中，`fspm install`命令会自动更新用户的`profile-script`（如`~/.bash_profile`）。
⚠️ <strong>警告</strong>：请勿手动导出`RMI_PORT`或`KUFL_PORT`等环境变量，这可能导致服务启动异常。

### 3.3 服务启动与验证
安装完成后，需复制`license.dat`到安装目录，并启动服务。
```bash
# 复制许可证文件
cp license.dat /opt/kfs/install/

# 启动Replicator服务
replicator start
```
预期结果：服务启动无报错。

## 4. 通用参数配置

KFS的核心配置集中在`flysync.ini`文件中。每个服务段（如`[mysql_master]`、`[kes_slave]`）必须包含角色、连接信息及HA相关参数。

### 4.1 核心通信端口配置
KFS依赖RMI和KUFL端口进行内部通信。
- <strong>RMI端口</strong>：默认`11000`，用于服务间通信。
- <strong>KUFL端口</strong>：默认`3112`，用于日志捕获与传输。
- <strong>HA集群端口</strong>：示例中常使用`8081`，需确保集群节点间该端口互通。

⚠️ <strong>警告</strong>：`8088`并非官方默认端口，管控平台默认端口为`8089`，服务中心为`8090`，比对服务为`8091`。

### 4.2 同步与过滤参数配置
通过`property=replicator.filter.replicate.do`控制同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.3 高可用 (HA) 专属参数配置
HA模式下，需配置`repl_ha_cluster_mode=true`及集群节点列表。
```ini
[defaults]
# HA集群模式开关
repl_ha_cluster_mode=true
# 目标端本地集群列表
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端主集群列表
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
<strong>关键信息</strong>：HA至少需要2台机器加1个虚拟节点。虚拟节点`nodeId`端口写`-1`（如`DB_HOST:-1::0`），仅参与仲裁，不承载同步。

### 4.4 自动恢复与性能参数
配置自动重连策略，避免源端短暂抖动导致同步中断。
```ini
# 最大重试次数：示例值30
repl_auto_recovery_max_attempts=30
# 重试间隔：示例值60s
repl_auto_recovery_delay_interval=60s
# 重置间隔：示例值300s
repl_auto_recovery_reset_interval=300s
```
<strong>关键信息</strong>：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`为默认值，手册中的`100`、`10s`为示例值，请根据实际网络稳定性调整。

## 5. 验证测试

### 5.1 基础服务验证
使用`fsrepctl`命令检查服务状态。
```bash
fsrepctl services
```
预期结果：输出中应包含`state: ONLINE`。若显示`ERROR`或`OFFLINE`，请检查`fsrepsvc.log`日志。

### 5.2 同步链路验证
执行等待命令，确保服务稳定在线。
```bash
fsrepctl wait -state ONLINE -limit 60
```
预期结果：命令在60秒内返回成功，表明服务已稳定启动。

## 6. 常见问题

### Q：端口冲突如何处理？
A：检查`flysync.ini`中的`rmi-port`和`kufl-port`，确保未被其他进程占用。修改后需重启服务。

### Q：同步未启动如何排查？
A：检查`replicator-user.log`，确认`replication-user`权限是否正确，以及`datasource-type`是否与源端数据库类型匹配。

### Q：HA节点无法加入集群？
A：检查`repl_ha_local_cluster_server_lists`与`config.properties`中的`nodeLists`是否一致。确保半数以上节点在线，否则不会选主。

### Q：乱码问题如何处理？
A：启用`enable-heterogeneous-master=true`，并检查源端与目标端的字符集配置是否一致。

### Q：自动恢复失败？
A：检查`repl_auto_recovery_max_attempts`是否设置过小，以及网络延迟是否超过`repl_auto_recovery_delay_interval`。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，<strong>务必开启HA模式</strong>，并配置至少2台物理节点加1个虚拟节点，以确保高可用性。

💡 <strong>建议</strong>：定期监控`appliedLatency`，若延迟持续升高，需检查源端数据库性能及网络带宽，而非盲目调整KFS参数。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
