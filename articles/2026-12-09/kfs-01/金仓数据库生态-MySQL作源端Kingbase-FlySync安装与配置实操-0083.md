# 金仓数据库生态｜MySQL作源端Kingbase FlySync安装与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导 DBA 和运维工程师完成 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 作为 MySQL 源端的安装、配置及同步链路验证。通过本文，您可以掌握基于 binlog 的增量同步原理、关键参数配置（如 `serverId` 唯一性、binlog 路径）以及“先离线启动、后在线同步”的安全操作流程，实现 MySQL 到目标库的实时数据同步。

## 1. 操作目标与适用环境

### 1.1 操作目标
明确本文旨在指导 DBA 和运维工程师完成 KFS 作为 MySQL 源端的安装、配置及同步链路验证，实现 MySQL 到目标库的实时数据同步。

### 1.2 适用环境
- <strong>KFS 版本</strong>：V001R006C003B20220107 及以上版本。
- <strong>MySQL 版本</strong>：示例基于 MySQL 8.0.26，需确认兼容性。
- <strong>操作系统</strong>：Linux（通用）。
- <strong>角色</strong>：KFS 源端服务配置。

## 2. 环境准备与前置检查

### 2.1 系统依赖与端口规划
- <strong>RMI 端口</strong>：默认 11000（KFS 实例间通信）。
- <strong>KUFL 端口</strong>：默认 3112（KFS 服务与代理通信）。
- <strong>MySQL 要求</strong>：源端 MySQL 必须开启 binlog 日志，且格式为 ROW 或 MIXED（基于主从同步机制）。

### 2.2 前置检查清单
- [ ] 确认 MySQL 服务器已开启 binlog：`show variables like 'log_bin';`
- [ ] 确认 MySQL 服务器有唯一的 `server_id`。
- [ ] 确认 KFS 安装目录存在，且拥有读写权限。
- ⚠️ <strong>警告</strong>：若之前运行过 KFS 源端，务必先执行重置操作，避免状态冲突。

## 3. KFS 源端安装部署

### 3.1 安装 KFS 源端组件
- 执行 KFS 源端安装脚本或部署包。
- <strong>预期结果</strong>：KFS 源端服务进程启动，监听 11000 和 3112 端口。
- <strong>验证方法</strong>：`ps -ef | grep replicator` 或检查端口监听状态。

### 3.2 初始化服务状态
- 将服务状态设置为 `offline`，以便进行配置修改而不立即产生同步流量。
- <strong>命令</strong>：`replicator start offline`
- <strong>预期结果</strong>：服务进入离线就绪状态，未开始读取 binlog。

## 4. 关键配置步骤

### 4.1 核心配置文件参数说明
在 KFS 源端配置文件中，需配置以下关键参数：

1. <strong>数据源类型识别</strong>
   - 参数：`datasource-type`
   - 值：`mysql`
   - 说明：告知 KFS 源端数据库类型。

2. <strong>MySQL 配置文件路径</strong>
   - 参数：`datasource-mysql-conf`
   - 值：`/path/to/my.conf`（替换为实际路径）
   - 说明：KFS 通过读取此文件获取 MySQL 连接信息及 binlog 基础配置。

3. <strong>Server ID 唯一性约束</strong>
   - 参数：`property=replicator.extractor.dbms.serverId`
   - 值：唯一整数（如 1001）
   - <strong>警告</strong>：必须与 MySQL 主库及现有从库的 `server_id` 不重复，否则会导致主从同步冲突。

4. <strong>字符集与乱码处理</strong>
   - 参数：`enable-heterogeneous-master`
   - 值：`true`
   - 说明：用于避免 MySQL 解析字符串时出现乱码问题，建议开启。

5. <strong>同步范围过滤</strong>
   - 参数：`property=replicator.filter.replicate.do`
   - 值：`flysync.*`（示例：同步 flysync 库下所有表的 DML）
   - 说明：按需指定同步的 Schema 和 Table，避免全表同步带来的性能开销。

6. <strong>Binlog 读取配置</strong>
   - 参数：`property=replicator.extractor.dbms.binlog_dir`
   - 值：`/path/to/relay`（KFS 安装路径下的 relay 目录）
   - 说明：KFS 存储中继日志的目录。
   - 参数：`property=replicator.extractor.dbms.binlog_file_pattern`
   - 值：`mysql-bin`
   - 说明：指定 binlog 文件名的前缀模式。
   - 参数：`property=replicator.extractor.dbms.binlogReadTimeout`
   - 值：`120`
   - 说明：读取 binlog 的超时时间（秒）。

### 4.2 配置生效验证
- <strong>操作</strong>：检查配置文件语法是否正确。
- <strong>验证方法</strong>：重启 KFS 源端服务（在 offline 状态下），查看启动日志是否有报错。

## 5. 启动与验证测试

### 5.1 重置旧状态（如适用）
- 若之前运行过源端，必须先重置所有任务状态。
- <strong>命令</strong>：`fsrepctl -service mysql reset -all -y`
- <strong>预期结果</strong>：清除之前的检查点和日志偏移量记录。

### 5.2 启动在线同步任务
- <strong>命令</strong>：`fsrepctl -service mysql online -from-event mysql-bin.000016:154`
- <strong>参数解析</strong>：
  - `mysql-bin.000016`：指定从哪个 binlog 文件开始同步。
  - `154`：指定在该文件中的偏移量（Position）。
- <strong>预期结果</strong>：KFS 开始读取指定位置的 binlog 事件，并封装成 DBMS 数据流通过 KUFL 发送至目标端。

### 5.3 同步链路验证
- <strong>验证方法 1</strong>：在源端执行 `fsrepctl -service mysql status`，确认服务状态为 `online` 且无报错。
- <strong>验证方法 2</strong>：在 MySQL 源端进行少量 DML 操作（INSERT/UPDATE），观察目标端数据库是否在秒级内出现相同数据变更。
- <strong>验证方法 3</strong>：查看 KFS 源端日志，确认是否有 `binlog` 读取成功的日志条目。

## 6. 常见问题 (FAQ)

### Q：配置中 `serverId` 冲突会导致什么后果？
A：会导致 MySQL 主从同步报错，KFS 作为“伪从库”无法获取 binlog，同步链路中断。务必确保唯一性。

### Q：为什么开启 `enable-heterogeneous-master=true` 能解决乱码？
A：该参数优化了异构环境下的字符集处理逻辑，防止 MySQL 特殊字符在解析过程中因编码不一致导致乱码。

### Q：指定 `-from-event` 的偏移量如何获取？
A：可通过 MySQL 命令 `SHOW BINLOG EVENTS IN 'mysql-bin.000016' LIMIT 1;` 查看当前最新事件位置，或从备份恢复后的 binlog 位置获取。

### Q：KFS 源端同步对 MySQL 业务性能有影响吗？
A：KFS 基于增量日志同步，本身无锁表操作，对线上业务影响极小。但若利用从库做全量迁移中间库，需暂停主从同步，可能导致从库数据延迟，需评估业务容忍度。

### Q：默认端口 11000 和 3112 被占用怎么办？
A：需在配置文件中修改对应的 RMI 端口和 KUFL 端口，并确保防火墙开放新端口。具体自定义限制需参考产品手册端口管理章节。

## 7. 最佳实践

- <strong>离线启动原则</strong>：始终在 `offline` 状态下完成所有配置修改，确认无误后再执行 `online` 启动，避免配置错误导致服务震荡。
- <strong>最小化同步范围</strong>：通过 `replicate.do` 精确指定同步的库和表，避免同步大量无关表造成的网络和存储浪费。
- <strong>监控 Binlog 目录</strong>：定期清理过期的 binlog 文件，但需确保 KFS 已读取完毕，否则会导致同步中断。
- <strong>Server ID 管理规范</strong>：建立统一的 Server ID 分配表，防止多套 KFS 实例与 MySQL 集群 ID 冲突。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
