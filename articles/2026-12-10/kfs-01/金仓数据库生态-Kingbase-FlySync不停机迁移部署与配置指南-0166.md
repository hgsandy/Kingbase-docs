# 金仓数据库生态｜Kingbase FlySync不停机迁移部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/bda4e3de-5108-41ec-8b89-9aea852dd2a7.webp)

本文档旨在为DBA和运维工程师提供基于 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 实现数据库“不停机迁移”的完整操作指南。核心目标是理解如何利用KFS的CDC（变更数据捕获）能力，结合存量数据迁移工具，在业务不中断的情况下完成从源库到目标库的平滑切换。KFS通过“存量数据初始搬迁 + 增量数据实时同步”机制，确保业务连续性和数据最终一致性。

## 1. 操作目标

### 1.1 适用场景
本指南适用于需要将多种主流关系型数据库平滑迁移至金仓数据库（KingbaseES）的场景。通过KFS的实时同步能力，可以在不停止源端业务写入的前提下，完成数据的全量搬迁与增量追平，最终实现业务无感切换。

### 1.2 迁移策略概述
迁移过程分为两个核心阶段：
1. <strong>存量数据初始搬迁</strong>：使用KDTS或Kingbase Flysync Loader等工具进行历史数据的批量传输。
2. <strong>增量数据实时同步</strong>：KFS基于物理日志解析技术，捕获源库的增量变更并实时同步至目标库，确保数据最终一致性。

<strong>关键信息</strong>：KFS支持断点续传和数据一致性比对修复，具备强大的历史数据搬迁容错处理能力，这是保障迁移成功率的核心机制。

## 2. 环境准备

### 2.1 系统与环境要求
确保源端和目标端服务器网络互通，防火墙已开放KFS所需端口。
- <strong>管控平台默认端口</strong>：8089
- <strong>服务中心默认端口</strong>：8090
- <strong>比对服务默认端口</strong>：8091
- <strong>RMI/JMX端口</strong>：11000/11001
- <strong>KUFL端口</strong>：3112（示例值，具体视配置而定）

⚠️ <strong>警告</strong>：请勿将8088端口配置为默认管控端口，官方无此依据。自定义端口需确保两端配置一致。

### 2.2 前置检查清单
- <strong>源库</strong>：开启WAL/Redo日志，确保日志格式支持解析。
- <strong>目标库</strong>：KingbaseES V9，确保兼容模式设置正确。
- <strong>权限</strong>：同步用户需具备源库读取权限及目标库写入权限。

### 2.3 网络与权限准备
确保KFS组件所在服务器与源、目标数据库之间网络延迟低且稳定。建议在同一内网环境下部署，以减少同步延迟。

## 3. 安装部署

### 3.1 KFS组件安装
1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf kfs_install_package.tar.gz -C /opt/
   ```
2. <strong>初始化配置</strong>：
   在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

3. <strong>校验配置</strong>：
   执行整行不带参数的校验命令：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：输出校验通过信息，无报错。

4. <strong>安装服务</strong>：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：服务安装成功，生成相关配置文件。

5. <strong>部署License</strong>：
   将 `license.dat` 复制到安装目录：
   ```bash
   cp license.dat /opt/kfs/install/
   ```

6. <strong>启动服务</strong>：
   ```bash
   replicator start
   ```

### 3.2 可视化管控平台部署
KFS提供统一的可视化管控平台，支持监控同步状态、速率进度等信息。部署后，访问 `http://<IP>:8089` 进入管理界面。

### 3.3 安装验证
使用 `fsrepctl` 命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：
- 查看输出中的 `state` 字段。
- 正常状态应为 `state: ONLINE`。
- 若状态为 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

<strong>验证方法</strong>：执行 `fsrepctl -service <服务名> status`，确认服务在线。

## 4. 配置步骤

### 4.1 源端Collector配置
在 `flysync.ini` 中配置源端（Master）信息。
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
```
<strong>关键参数</strong>：
- `enable-heterogeneous-master=true`：启用异构主库支持。
- `datasource-type`：指定源端数据库类型。

### 4.2 目标端Replicator配置
配置目标端（Slave）信息，指向源端。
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

### 4.3 存量数据迁移工具配置
KFS支持通过KDTS或Kingbase Flysync Loader进行存量数据搬迁。
- <strong>工具选型</strong>：两者均为KFS生态内工具。具体使用KDTS-plus还是Flysync Loader，需根据实际部署版本和配置确认。
- <strong>操作</strong>：启动存量迁移任务，将历史数据导入目标库。

### 4.4 关键参数说明
- <strong>同步范围控制</strong>：
  通过参数 `property=replicator.filter.replicate.do` 指定同步范围。
  示例：`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
svc-extractor-filters=replicate

- <strong>恢复参数（示例值）</strong>：
  ```ini
  repl_auto_recovery_max_attempts=30
  repl_auto_recovery_delay_interval=60s
  repl_auto_recovery_reset_interval=300s
  ```
  <strong>说明</strong>：以上为示例值，实际部署可根据业务容忍度调整。默认值通常为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。

## 5. 验证测试

### 5.1 链路连通性验证
配置完成后，启动同步任务。
<strong>验证方法</strong>：
执行 `fsrepctl wait -state ONLINE -limit 60`，等待服务状态变为 `ONLINE`。

### 5.2 增量同步实时性验证
在源库执行少量DML操作，观察目标库是否实时反映。
<strong>监控指标</strong>：
- 登录管控平台，查看 `appliedLastSeqno` 是否增长。
- 观察 `appliedLatency`（应用延迟），确保延迟在可接受范围内。

### 5.3 数据一致性比对与断点续传测试
1. <strong>一致性比对</strong>：
   利用KFS内置的数据一致性比对功能，对关键表进行抽样或全量比对。
2. <strong>断点续传测试</strong>：
   模拟网络中断或服务重启，观察同步任务是否自动恢复并从断点继续同步，而非重新全量同步。

## 6. 常见问题

### 6.1 存量迁移工具选型困惑（KDTS vs Flysync Loader）
<strong>Q:</strong> 存量数据迁移阶段，应该选择KDTS还是Kingbase Flysync Loader？
<strong>A:</strong> 两者均为KFS生态内的存量迁移工具。具体使用哪一个，需根据实际部署的版本和配置确认。无论选择哪一个，都不影响KFS整体支持不停机迁移的能力结论。

### 6.2 异构数据类型映射失败处理
<strong>Q:</strong> 迁移过程中遇到数据类型不兼容怎么办？
<strong>A:</strong> KFS支持丰富的数据类型及相关操作。若出现映射失败，请检查源库与目标库的类型定义差异，并在KFS配置中调整字段映射规则。具体兼容性建议联系厂商确认。

### 6.3 同步链路中断后的恢复操作
<strong>Q:</strong> 如果同步链路中断，KFS支持断点续传吗？
<strong>A:</strong> 支持。KFS具备强大的历史数据搬迁容错处理能力，支持断点续传。重启服务后，同步任务会自动从上次检查点继续，无需重新全量同步。

### 6.4 监控平台显示延迟过高排查
<strong>Q:</strong> 管控平台显示同步延迟过高，如何排查？
<strong>A:</strong> 1. 检查网络带宽是否瓶颈；2. 检查源库日志生成速度是否过快；3. 检查目标库写入性能；4. 查看 `fsrepsvc.log` 是否有报错。

### 6.5 DDL同步失败原因分析
<strong>Q:</strong> DDL同步失败常见原因是什么？
<strong>A:</strong> 1. 源库DDL语法与目标库不兼容；2. 目标库对象已存在；3. 权限不足。KFS支持DDL同步，但需确保语法兼容。

## 7. 最佳实践

### 7.1 高并发下的性能调优建议
💡 <strong>建议</strong>：在高并发场景下，关注网络带宽和日志解析开销。建议调整 `replicator.filter.replicate.do` 以仅同步必要库表，减少无效数据传输。

### 7.2 异构迁移中的特殊注意事项
💡 <strong>建议</strong>：异构迁移时，务必先进行小范围数据验证，确认数据类型映射无误后再全量迁移。对于大表，建议分批次进行存量搬迁，避免对源库造成过大压力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
