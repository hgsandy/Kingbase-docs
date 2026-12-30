# 金仓数据库生态｜Kingbase FlySync同步MongoDB：V5/V6部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8fd92b68-b6bd-4206-a7e7-a4087b724e60.webp)

本指南旨在帮助运维工程师和DBA在 <strong>金仓异构数据同步软件 Kingbase FlySync（简称KFS）</strong> V5/V6 版本环境中，完成从 MongoDB 到金仓数据库（KES）或其他主流关系型数据库的实时数据同步部署。根据官方支持矩阵，KFS 对 MongoDB 的支持目前处于 <strong>POC（概念验证）</strong> 阶段。这意味着官方文档可能缺失详细的变更数据捕获（CDC）原理、性能指标及具体配置示例。因此，本指南将基于异构同步的通用框架提供部署实操建议，强调前置检查、通用拓扑配置逻辑及手动验证方法，而非提供具体的“复制粘贴”式配置代码。用户需特别注意 POC 阶段的不稳定性，并在生产使用前进行充分测试。

## 1. 操作目标

### 1.1 适用场景
本指南适用于需要将 MongoDB 中的实时数据变更同步至金仓数据库（KES）或其他主流关系型数据库的场景。KFS 作为异构数据同步软件，负责在源端捕获变更并在目标端应用，实现数据的实时集成。

### 1.2 版本与环境要求
- <strong>KFS 版本</strong>：V5 或 V6。
- <strong>源端</strong>：MongoDB 实例（需确保网络可达且权限配置正确）。
- <strong>目标端</strong>：KingbaseES（KES）或其他兼容的关系型数据库。
- <strong>硬件环境</strong>：建议参考标准异构同步环境要求，确保 CPU 和内存资源充足以应对 CDC 解析开销。

## 2. 环境准备

### 2.1 系统依赖与前置检查清单
在开始安装前，请确保源端和目标端服务器满足以下基础条件：
1. <strong>网络连通性</strong>：KFS 服务器需能同时访问源 MongoDB 和目标 KES 的数据库端口。
2. <strong>时间同步</strong>：所有节点需配置 NTP 时间同步，避免因时间偏差导致同步断点或数据不一致。
3. <strong>防火墙策略</strong>：开放 KFS 管控平台（默认 8089）、服务中心（默认 8090）及 RMI/JMX 通信端口（默认 11000/11001）。

### 2.2 MongoDB 端权限与日志准备
⚠️ <strong>警告</strong>：创建同步用户时，请仅授予最小必要权限，避免使用 root 或 admin 超级账户。
1. 在 MongoDB 中创建专用的同步用户 `sync_user`。
2. 确保 MongoDB 已启用 <strong>Oplog</strong>（副本集模式）或 <strong>WiredTiger 存储引擎日志</strong>，这是 KFS 进行 CDC 捕获的基础。
3. 确认 Oplog 窗口大小足够大，以支持可能的同步中断后的断点续传。

### 2.3 KFS 服务环境检查
1. 检查 Java 运行环境版本是否符合 KFS V5/V6 的要求。
2. 确保安装目录 `/opt/kfs/install` 具有足够的磁盘空间，用于存放日志和临时数据。
3. 关闭目标数据库的自动垃圾回收或碎片整理功能，以免在同步高峰期影响性能。

## 3. 安装部署

### 3.1 KFS 组件安装（通用步骤）
1. <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
   ```bash
   tar -zxvf kfsv5_install.tar.gz -C /opt/kfs/
   ```
2. <strong>初始化配置</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
   ⚠️ <strong>警告</strong>：配置文件中的敏感信息（如密码）建议使用占位符，并在部署后通过安全方式注入。
3. <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 语法。
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示。
4. <strong>安装服务</strong>：执行安装命令。
   ```bash
   fspm install
   ```

### 3.2 服务启动与状态确认
1. <strong>复制 License</strong>：将 `license.dat` 复制到安装目录的 `conf` 或指定目录。
2. <strong>启动服务</strong>：
   ```bash
   replicator start
   ```
3. <strong>状态检查</strong>：
   ```bash
   fsrepctl services
   ```
   <strong>预期结果</strong>：所有服务状态显示为 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志。

## 4. 配置步骤

### 4.1 源端（MongoDB）连接器配置框架
由于 KFS 对 MongoDB 的支持处于 POC 阶段，具体 CDC 参数需参考内部 POC 文档或联系技术支持。通用配置框架如下：
- <strong>数据源类型</strong>：`datasource-type=mongodb`（需确认 V5/V6 具体标识符）。
- <strong>连接信息</strong>：配置 `replication-host`、`replication-port` 及认证信息。
- <strong>捕获模式</strong>：指定基于 Oplog 或 WiredTiger 的捕获方式。

### 4.2 目标端（KES/异构库）连接器配置框架
- <strong>数据源类型</strong>：`datasource-type=kingbase`。
- <strong>连接信息</strong>：配置 KES 的连接地址、端口、用户名和密码。
- <strong>表映射</strong>：定义 MongoDB 集合到 KES 表的映射关系。

### 4.3 同步任务（Extract/Replicat）通用逻辑配置
1. <strong>定义 Extract 进程</strong>：配置从 MongoDB 捕获变更的进程，指定捕获的集合或数据库范围。
2. <strong>定义 Replicat 进程</strong>：配置在 KES 端应用变更的进程，指定目标表结构。
3. <strong>过滤规则</strong>：使用 `property=replicator.filter.replicate.do` 等参数控制同步对象范围。

### 4.4 参数适配与版本注意事项
- <strong>POC 限制</strong>：V5/V6 版本可能不支持 MongoDB 的所有数据类型（如 GeoJSON、嵌套文档复杂结构），需提前测试兼容性。
- <strong>重试机制</strong>：配置 `repl_auto_recovery_max_attempts` 等参数，以应对网络抖动导致的同步中断。

## 5. 验证测试

### 5.1 链路连通性验证
1. 在 KFS 管控平台或通过命令行工具测试到源 MongoDB 和目标 KES 的连接。
2. 执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务就绪。
   <strong>预期结果</strong>：命令在 60 秒内返回服务在线状态。

### 5.2 数据一致性抽样检查
1. 在源端 MongoDB 插入测试数据。
2. 等待同步延迟消除后，在目标端 KES 查询对应记录。
3. 比对关键字段（如 `_id`、时间戳、业务字段）的一致性。

### 5.3 延迟与吞吐量监控（通用方法）
- <strong>监控指标</strong>：关注 `appliedLastSeqno` 的增长情况和 `appliedLatency`。
- <strong>性能评估</strong>：由于缺乏具体的 POC 性能指标，建议通过压测工具模拟高并发写入，观察 KFS 的 CPU 和内存占用，评估是否满足业务需求。

## 6. 常见问题

### Q：KFS V5/V6 对 MongoDB 的支持是正式生产级还是 POC 阶段？
A：根据官方支持矩阵，KFS 对 MongoDB 的支持目前处于 <strong>POC（概念验证）</strong> 阶段，并非正式生产级支持。建议在非核心业务或测试环境中使用，生产环境使用前需进行充分验证。

### Q：为什么找不到 MongoDB 具体的 CDC 参数配置示例？
A：由于处于 POC 阶段，详细的 CDC 捕获参数（如 Oplog 窗口大小、Resume 偏移量等）可能未完全公开或标准化。具体配置需参考内部 POC 文档或联系金仓技术支持获取。

### Q：在 POC 阶段，如何评估 MongoDB 同步的性能是否满足需求？
A：建议通过模拟业务高峰期的写入负载，观察 KFS 进程的 CPU、内存使用率以及同步延迟（Latency）。由于缺乏官方性能阈值，需结合具体硬件资源和数据量级进行基准测试。

### Q：如果同步链路中断，通用的排查步骤是什么？
A：1. 检查网络连通性；2. 查看 `fsrepsvc.log` 和 `failure_record_file.log` 获取错误码；3. 确认源端 MongoDB 权限和 Oplog 状态；4. 检查目标端 KES 表结构是否与源端映射一致。

### Q：是否支持 MongoDB 到 KES 的双向同步？
A：KFS 支持多种拓扑结构，但双向同步涉及复杂的冲突解决机制。在 POC 阶段，建议先验证单向同步的稳定性，双向同步需确认具体版本是否已交付该能力。

## 7. 最佳实践

### 7.1 生产环境迁移建议
- <strong>灰度发布</strong>：先在非核心业务上验证同步链路，确认数据一致性和性能达标后，再逐步迁移核心业务。
- <strong>数据校验</strong>：定期执行全量数据比对，确保同步过程中的数据完整性。

### 7.2 监控与告警设置
- <strong>关键指标监控</strong>：对同步延迟、错误率、资源利用率设置阈值告警。
- <strong>日志轮转</strong>：配置日志文件大小限制和轮转策略，避免磁盘占满。

### 7.3 故障恢复策略
- <strong>断点续传</strong>：利用 KFS 的断点续传机制，确保网络中断后能从断点继续同步，减少数据丢失风险。
- <strong>快速回滚</strong>：制定详细的回滚计划，一旦同步出现严重问题，能快速切换回原有业务模式。

💡 <strong>建议</strong>：鉴于 MongoDB 支持处于 POC 阶段，<strong>务必在测试环境中进行充分验证</strong>，并保留好源端数据备份，以防同步异常导致数据不一致。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
