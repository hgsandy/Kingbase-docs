# 金仓数据库生态｜KFS HA集群搭建指南：节点优先级与自动恢复参数配置

本文旨在指导已采购 <strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_180037.html)</strong> 的DBA和运维工程师，完成KFS高可用（HA）集群的搭建与配置。操作核心在于理解节点优先级的选举机制以及自动恢复参数的调优，<strong>确保在主节点发生故障时，集群能够依据预设优先级自动切换，并具备稳定的容错恢复能力</strong>。适用环境为Linux操作系统下的KFS HA安装包部署场景，要求节点间网络互通且 <strong>8081</strong> 端口可用。

## 1. 环境准备

在开始部署前，需确保基础环境满足KFS HA的运行要求。虽然KFS兼容多种主流关系型数据库，但HA集群本身的运行依赖于独立的Linux环境和Java运行库。

### 1.1 系统要求与依赖

*   <strong>操作系统</strong>：主流Linux发行版（如CentOS、RedHat、Ubuntu等）。
*   <strong>网络环境</strong>：集群内所有节点（包括源端和目的端HA集群）之间必须保持低延迟互通。
*   <strong>端口规划</strong>：KFS-HA 节点间通信及注册使用的默认端口为 <strong>8081</strong>。请确保该端口未被其他进程占用。管控平台默认端口8089、服务中心默认端口8090、比对服务默认端口8091也需保持开放。
*   <strong>安装包</strong>：获取对应的HA版本安装包，例如 `KingbaseFlySync-V002R002Bxxxx-ha.tar.gz`。

### 1.2 前置检查清单

1.  检查各节点时间是否同步，建议配置NTP服务。
2.  确认防火墙已放行 <strong>8081</strong> 端口及其他KFS相关端口。
3.  确保安装目录所在磁盘有足够的空间存放日志和数据。

## 2. 安装部署

KFS HA的安装过程相对标准化，主要涉及解压、服务注册和启动。

### 2.1 解压与初始化

使用具有安装权限的用户（如 `kfs` 或 `root`）登录服务器。

```bash
# 1. 解压HA安装包
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz

# 2. 进入解压后的安装目录
cd /path/to/installation/directory
```

<strong>预期结果</strong>：解压成功，目录下出现 `bin`、`conf`、`lib` 等标准KFS目录结构。

### 2.2 服务注册与启动

KFS-HA 提供了专用的脚本用于管理HA服务。

<strong>步骤 1：注册系统服务</strong>

```bash
# 在HA安装目录下执行
./fsha install
```

<strong>预期结果</strong>：系统提示服务注册成功，生成相应的系统服务配置。

<strong>步骤 2：启动服务</strong>

```bash
# 启动源端KFS-HA服务
./fsha start
```

<strong>预期结果</strong>：服务启动无报错，进程正常运行。

⚠️ <strong>警告</strong>：执行 `./fsha install` 前，请确认当前目录为HA解压后的根目录，否则可能导致服务注册路径错误。

## 3. 配置步骤

配置是KFS HA的核心，主要涉及节点列表的优先级定义和自动恢复策略。

### 3.1 节点优先级配置

KFS-HA 集群通过配置文件定义节点列表。<strong>格式为 `IP:端口::优先级`，数字越大优先级越高</strong>。KFS-HA会自动选择优先级最高的节点作为主机（Master）。

在 `flysync.ini` 或HA专属配置文件中，找到 `repl_ha_local_cluster_server_lists` 参数。

```ini
# 示例配置：IP:端口::优先级
# 假设节点1 IP为DB_HOST，优先级设为100
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
```

<strong>关键配置说明</strong>：
*   <strong>端口</strong>：默认使用 <strong>8081</strong>。
*   <strong>优先级</strong>：`::100` 中的 `100` 为优先级数值。若需设置另一台备用节点，可配置为 `DB_HOST:8081::50`，此时 `DB_HOST` 将优先成为Master。

<strong>预期结果</strong>：配置保存后，KFS启动时会解析该列表，并尝试与列表中的节点建立HA通信。

### 3.2 自动恢复参数配置

为了应对网络抖动或短暂故障，KFS提供了[自动恢复机制](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/haoverview/haoverview-05)。通过配置以下参数，可以优化故障恢复行为：

```ini
# 最大重试次数：示例配置中设置为100
repl_auto_recovery_max_attempts = 100

# 延迟间隔：示例配置中设置为10s
repl_auto_recovery_delay_interval = 10s

# 重置间隔：示例配置中设置为300s
repl_auto_recovery_reset_interval = 300s
```

<strong>参数详解</strong>：
*   `repl_auto_recovery_max_attempts`：定义自动恢复的最大尝试次数。<strong>示例配置中设置为100</strong>，实际生产环境建议根据业务容忍度调整，避免无限重试。
*   `repl_auto_recovery_delay_interval`：每次重试之间的等待时间。<strong>示例配置中设置为10s</strong>，网络不稳定时可适当增加。
*   `repl_auto_recovery_reset_interval`：重置恢复计数的间隔时间。<strong>示例配置中设置为300s</strong>。

<strong>预期结果</strong>：当主节点失联时，备用节点将依据这些参数尝试重新连接或选举，避免因瞬时故障导致频繁切换。

## 4. 验证测试

配置完成后，必须验证HA链路是否生效及优先级是否按预期工作。

### 4.1 服务状态验证

检查服务是否在线，以及HA状态是否正常。

```bash
# 查看服务状态
./fsha status
```

<strong>预期结果</strong>：
*   服务状态显示为 `ONLINE` 或 `Running`。
*   查看日志（通常在KFS安装目录的 `log` 文件夹下），应能看到节点成功加入集群的消息。

### 4.2 HA 切换逻辑验证

<strong>步骤 1：确认当前Master</strong>

查看日志或监控面板，确认当前哪个IP的节点被识别为Master。根据优先级配置，<strong>优先级最高的节点应成为Master</strong>。

<strong>步骤 2：模拟故障切换</strong>

1.  停止当前Master节点上的KFS服务。
2.  观察备用节点日志。

<strong>预期结果</strong>：
*   备用节点日志中出现Master选举成功的记录。
*   原备用节点（优先级次高）提升为新的Master，继续提供服务。
*   验证同步链路未中断或快速恢复。

## 5. 常见问题

### Q: 配置了优先级，但故障切换后主节点没变？
A: 检查 `repl_ha_local_cluster_server_lists` 中的优先级数字，确认是否配置错误（数字越大优先级越高）。同时检查节点IP和端口是否正确。

### Q: 自动恢复一直重试，如何调整？
A: 调整 `repl_auto_recovery_max_attempts` 减小重试次数，或增加 `repl_auto_recovery_delay_interval` 拉大间隔，避免频繁重试造成资源浪费。

### Q: 启动服务报端口占用错误？
A: 检查 <strong>8081</strong> 端口是否被其他进程占用，KFS-HA 默认使用此端口进行节点通信。可使用 `netstat -tlnp | grep 8081` 排查。

### Q: `./fsha install` 执行后服务未注册？
A: 检查执行权限及当前目录是否正确，确保在解压后的HA安装目录下执行。

### Q: 如何查看HA详细的切换日志？
A: 查看KFS安装目录下的日志文件，重点关注HA模块日志，通常包含节点选举和状态变更的详细记录。

## 6. 最佳实践

### 6.1 优先级规划建议

建议主节点优先级设为最高（如1000），备用节点依次降低（如100, 50），避免平级导致选举震荡。<strong>确保优先级配置清晰，便于后期维护</strong>。

### 6.2 恢复参数调优建议

根据网络稳定性调整 `repl_auto_recovery_delay_interval`。网络抖动大时适当增加延迟，避免频繁重试造成资源浪费。同时，<strong>合理设置最大重试次数</strong>，防止在不可恢复的故障下无限重试。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
