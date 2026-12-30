# 金仓数据库生态｜异构数据源实时同步：Kingbase FlySync部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/10e3a0b7-6aca-4013-87cd-15b59fce0c4b.webp)

本文档旨在指导运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的安装、配置与验证。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，基于物理日志解析技术，支持丰富的[异构数据源](https://www.kingbase.com.cn/product/details_552_584.html)、多种同步拓扑结构及断点续传。通过本指南，您将掌握如何建立从源数据库到目标数据库的实时同步链路，确保数据不丢失、状态可监控、流转数据量可统计、数据一致性可保障。

## 1. 操作目标与适用环境

### 1.1 操作目标
本指南的核心目标是帮助DBA和运维工程师快速搭建KFS同步环境。KFS对标传统异构数据同步方案，具备<strong>亚秒级同步</strong>能力，最小数据同步延迟可达50ms，极限同步性能为单个数据源日增归档量≤5TB。同步进程对源系统的CPU占用率控制在5%以内，确保业务系统性能不受显著影响。

### 1.2 适用场景与环境要求
KFS适用于同城/异地容灾、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设、应用上云迁移及数据库负载均衡等场景。
*   <strong>部署架构</strong>：支持集中部署（KFS与数据库部署在同一机器上）和分离部署（KFS与数据库分离部署）。
*   <strong>兼容性</strong>：支持中标麒麟、银河麒麟及其他Linux发行版；支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。
*   <strong>组件构成</strong>：包含图形化安装程序、服务中心（Manager）、管控平台（Console）、比对服务（Compare）、同步程序（Replicator）。

## 2. 环境准备与前置检查

### 2.1 系统兼容性检查
在开始安装前，请确认操作系统和CPU架构符合KFS要求。KFS已适配主流国产操作系统及芯片架构，确保底层运行环境的稳定性。

### 2.2 数据库源端准备
源数据库需开启日志归档模式，以便KFS进行物理日志解析。
*   <strong>多种主流关系型数据库</strong>：需开启相应的日志归档模式（如Oracle的ARCHIVELOG、MySQL的Binlog、KingbaseES的WAL等），并配置好归档路径。
*   <strong>权限要求</strong>：需创建专用的同步用户，赋予其读取日志及同步相关表的权限。

### 2.3 依赖项与端口规划
请确保目标服务器已安装JDK（版本需符合KFS要求，通常JDK 8或更高）。规划以下默认端口，确保未被占用：
*   <strong>管控平台（Console）</strong>：HTTP端口 <strong>8089</strong>
*   <strong>服务中心（Manager）</strong>：默认端口 <strong>8090</strong>
*   <strong>比对服务（Compare）</strong>：默认端口 <strong>8091</strong>
*   <strong>RMI/JMX</strong>：11000/11001
*   <strong>KUFL</strong>：3112/3113

⚠️ <strong>警告</strong>：若端口被占用，请在安装前修改端口或在配置文件中自定义端口，避免后续启动失败。

## 3. KFS安装部署指南

### 3.1 解压与目录规划
将KFS安装包上传至服务器，建议安装目录为 `/opt/kfs/install`。
```bash
# 解压安装包
tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/
```

### 3.2 图形化/命令行安装执行
KFS提供图形化安装程序（适用于Linux/Windows）。在Linux环境下，也可通过命令行执行安装脚本。
1.  进入解压后的目录。
2.  执行安装脚本，按照提示输入安装路径、管理账号等信息。
3.  安装过程中，系统会自动创建必要的目录结构和配置文件。

### 3.3 启动服务中心（Manager）
安装完成后，需启动服务中心以管理同步任务。
```bash
# 进入安装目录的bin文件夹
cd /opt/kfs/install/bin

# 启动服务中心
./manager.sh start
```
启动后，检查日志 `/opt/kfs/install/logs/manager.log` 确认无ERROR级别日志。

## 4. 关键配置步骤

### 4.1 配置文件详解
KFS的核心配置位于安装目录下的 `flysync.ini` 文件中。该文件定义了源端、目标端及HA集群信息。
*   <strong>[defaults]</strong>：定义安装路径、RMI端口、HA集群模式等全局参数。
*   <strong>[source_db]</strong>：定义源数据库连接信息，包括`replication-host`、`replication-port`、`replication-user`等。
*   <strong>[target_db]</strong>：定义目标数据库连接信息。

⚠️ <strong>警告</strong>：配置文件中涉及密码的字段（如`replication-password`）建议使用占位符或加密存储，避免明文泄露。

### 4.2 管控平台（Console）访问配置
启动管控平台服务后，可通过浏览器访问：
`http://<服务器IP>:8089`
默认账号通常为 `admin`，首次登录需修改密码。

### 4.3 同步任务参数适配
在管控平台创建同步任务时，需选择同步拓扑结构（一对一、一对多、多对一、级联等）。
*   <strong>异构同步</strong>：选择对应的源库类型和目标库类型。
*   <strong>DDL支持</strong>：勾选“支持DDL同步”以同步表结构变更。
*   <strong>断点续传</strong>：默认开启，确保网络中断后能从断点继续同步。

## 5. 验证测试与链路监控

### 5.1 组件状态验证
通过命令行工具检查各组件状态：
```bash
# 检查服务中心状态
./fsrepctl services

# 检查特定同步任务状态
./fsrepctl -service <任务名> status
```
预期结果：组件状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

### 5.2 同步链路连通性测试
在管控平台中，创建同步任务前，点击“连通性测试”。
*   若测试通过，说明KFS能正确解析源库日志并连接目标库。
*   若失败，检查网络防火墙、源库权限及配置文件中的IP/端口。

### 5.3 数据一致性与延迟验证
*   <strong>延迟监控</strong>：在管控平台监控面板查看 `appliedLatency`，正常情况应低于50ms。
*   <strong>一致性比对</strong>：KFS提供比对服务（Compare），可在业务低峰期执行全量数据比对，确保源端与目标端数据一致。若发现不一致，可使用修复功能自动修复。

## 6. 常见问题排查

### 6.1 端口冲突或服务启动失败
<strong>Q：</strong> 启动Manager时报端口占用错误？
<strong>A：</strong> 检查8089、8090、8091等端口是否被其他进程占用。可使用 `netstat -tlnp | grep <端口号>` 查看。若被占用，修改 `flysync.ini` 中的端口配置并重启服务。

### 6.2 源库日志解析失败
<strong>Q：</strong> 同步任务启动后，日志显示“无法解析日志”？
<strong>A：</strong> 1. 检查源库是否开启归档/Binlog；2. 检查同步用户是否有读取日志权限；3. 确认 `flysync.ini` 中的源库连接信息正确。

### 6.3 同步延迟高或中断
<strong>Q：</strong> 同步延迟突然升高？
<strong>A：</strong> 1. 检查网络带宽；2. 检查源库CPU和IO负载（KFS占用源库CPU应<5%）；3. 检查是否有大事务或大量DDL操作。若中断，KFS支持断点续传，重启任务即可从断点恢复。

## 7. 最佳实践建议

### 7.1 高可用部署建议
对于关键业务，建议采用<strong>分离部署</strong>模式，并将KFS部署在HA集群中。
*   <strong>HA配置</strong>：在 `flysync.ini` 中配置 `repl_ha_cluster_mode=true`，并指定主备节点列表。
*   <strong>仲裁节点</strong>：HA集群至少包含2台物理机器加1个虚拟节点（不参与选主，仅参与仲裁），确保脑裂时数据一致性。

### 7.2 性能调优与资源控制
*   <strong>并发控制</strong>：根据源库性能，合理调整同步并发度。高并发写入场景下，建议监控源库资源，必要时降低同步线程数。
*   <strong>批量提交</strong>：在目标端配置合适的批量提交大小，减少IO开销。
*   <strong>定期比对</strong>：建议每周执行一次全量数据比对，及时发现并修复潜在的数据不一致问题。

💡 <strong>建议</strong>：在生产环境中，务必定期备份 `flysync.ini` 和日志文件，以便在故障时快速恢复配置和排查问题。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
