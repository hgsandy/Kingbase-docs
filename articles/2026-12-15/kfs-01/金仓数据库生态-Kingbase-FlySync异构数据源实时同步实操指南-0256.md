# 金仓数据库生态｜Kingbase FlySync异构数据源实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为 DBA 和运维工程师提供一份<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>从安装到验证的实操指南。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询。通过物理日志解析技术，KFS 能够实现异构平台间的实时增量同步，适用于同城/异地容灾、平滑升级及数据共享场景。

操作环境基于 Linux 系统，假设已具备 root 或 sudo 权限。本文以 MySQL 为源端、金仓数据库（KingbaseES）为目标端的异构同步为例，演示核心配置流程。

## 1. 操作目标

### 1.1 本文目的
本文档指导用户完成 KFS 的安装部署、链路配置及验证。核心目标是建立低延迟、高可用的数据同步链路，确保数据在异构数据库间<strong>不丢失、状态可监控、一致性可保障</strong>。

### 1.2 适用场景与环境
KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。本文以 MySQL 至 KingbaseES 的实时同步为例，展示如何配置 RMI 和 KUFL 端口，利用过滤规则精准控制同步范围，并通过管控平台监控同步拓扑与延迟。

## 2. 环境准备

### 2.1 系统与环境要求
在开始安装前，请确保目标服务器满足以下基础要求：
- <strong>操作系统</strong>：支持主流 Linux 发行版（如 CentOS 7.9+、Ubuntu 20.04+）。
- <strong>网络</strong>：源端数据库、目标端数据库及 KFS 服务端之间网络互通，防火墙需放行相关端口。
- <strong>资源</strong>：建议部署 KFS 服务的服务器具备足够的 CPU 和内存资源。KFS 同步进程对源系统 CPU 占用率通常控制在 <strong>5% 以内</strong>，但需根据实际数据量评估资源分配。

### 2.2 前置检查清单
- [ ] 确认源端数据库已开启归档日志或 Binlog（如 MySQL 开启 binlog，Oracle 开启归档）。
- [ ] 确认源端数据库已创建同步专用用户，并赋予读取日志及查询权限。
- [ ] 确认目标端数据库已创建同步专用用户，并具备 DDL/DML 执行权限。
- [ ] 检查服务器端口占用情况，确保默认端口未被占用。

## 3. 安装部署

### 3.1 安装包获取与解压
1. 从官方渠道获取 KFS 安装包（通常为 `.tar.gz` 格式）。
2. 将安装包上传至服务器指定目录，例如 `/opt/kfs/`。
3. 执行解压命令：
   ```bash
   tar -zxvf KFS_Linux_x86_64.tar.gz -C /opt/kfs/
   ```
4. 进入解压后的安装目录，确认 `fspm` 工具存在：
   ```bash
   cd /opt/kfs/install
   ls -l fspm
   ```

### 3.2 服务启动与进程验证
1. <strong>配置环境变量</strong>：KFS 配置写在 `flysync.ini` 的 `[defaults]` 段，由 `fspm install` 更新 profile-script，无需手动 export 环境变量。
2. <strong>验证配置文件</strong>：
   ```bash
   ./fspm validate
   ```
   <strong>预期结果</strong>：若无错误输出，说明 `flysync.ini` 格式正确。
3. <strong>安装服务</strong>：
   ```bash
   ./fspm install
   ```
4. <strong>复制 License</strong>：将 `license.dat` 复制到安装目录。
5. <strong>启动服务</strong>：
   ```bash
   ./replicator start
   ```
6. <strong>验证状态</strong>：
   ```bash
   ./fsrepctl services
   ```
   <strong>预期结果</strong>：看到各服务状态为 `state: ONLINE`。

## 4. 配置步骤

### 4.1 关键端口配置
KFS 依赖 RMI 和 KUFL 端口进行通信。默认端口如下，若冲突需在 `flysync.ini` 中修改：
- <strong>RMI 端口</strong>：默认 `11000`（用于服务间通信）。
- <strong>KUFL 端口</strong>：默认 `3112`（用于日志解析传输）。

### 4.2 同步链路配置（源端与目标端）
在 `flysync.ini` 中配置源端（MySQL）和目标端（KingbaseES）的连接信息。

<strong>源端配置示例（[mysql_master]）</strong>：
```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
```

<strong>目标端配置示例（[kes_slave]）</strong>：
```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

### 4.3 同步范围过滤配置
为避免全量同步带来的性能压力，需通过过滤规则指定同步对象。
在 `flysync.ini` 中添加以下配置：
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
此配置表示<strong>仅同步 `flysync` 模式下的对象</strong>。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 5. 验证测试

### 5.1 服务状态验证
执行 `fsrepctl services`，确认所有服务状态为 `state: ONLINE`。若出现 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

### 5.2 同步链路连通性测试
1. 在源端 MySQL 创建测试表并插入数据。
2. 登录管控平台，查看<strong>同步拓扑结构</strong>。
3. 观察<strong>实时同步速度</strong>和<strong>最大延迟</strong>。企业版最小数据同步延迟为 <strong>50ms</strong>，正常同步时延迟应保持稳定。

### 5.3 数据一致性校验
1. 在管控平台触发<strong>数据一致性比对</strong>。
2. 支持分区子表校验和大表分片校验。
3. 若发现不一致，系统支持<strong>自动修复失败任务</strong>，可配置自定义清除策略。

## 6. 常见问题

### Q: 同步延迟过高怎么办？
A: 检查源端数据库负载。KFS 支持多线程并行解析和小事务合并入库，若延迟持续高于 50ms，建议检查网络带宽及源端 CPU 占用率（应 <5%）。

### Q: 断点续传失效？
A: 确认是否为企业版。企业版支持数据库重启、主备切换后的断点续传。检查 `flysync.ini` 中的 `repl_auto_recovery_max_attempts` 等恢复参数配置。

### Q: 端口冲突如何处理？
A: 修改 `flysync.ini` 中的 `rmi-port` 和 `kufl-port`，并确保防火墙放行新端口。重启服务后生效。

### Q: 异构源日志解析失败？
A: 确认源端数据库日志格式已正确配置（如 MySQL binlog 格式为 ROW）。检查同步用户是否有读取日志权限。

### Q: 数据过滤未生效？
A: 检查 `property=replicator.filter.replicate.do` 配置是否正确。注意 `dbselector.db` 仅指定逻辑库，不控制对象过滤。

## 7. 最佳实践

### 7.1 性能调优建议
- <strong>并行解析</strong>：利用 KFS 的多线程并行解析能力，提升大表同步效率。
- <strong>压缩传输</strong>：启用数据传输压缩，降低网络带宽占用。
- <strong>日增归档量</strong>：企业版极限同步性能支持单个数据源日增归档量 <strong>≤ 5TB</strong>，请根据实际数据量规划资源。

### 7.2 高可用运维规范
- <strong>HA 部署</strong>：建议部署 KFS 高可用集群，确保服务故障时自动切换。
- <strong>监控告警</strong>：配置管控平台告警，监控同步延迟、成功率及故障信息。
- <strong>定期校验</strong>：定期执行数据一致性比对，确保异构数据间的最终一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
