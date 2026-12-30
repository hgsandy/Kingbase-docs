# 金仓数据库生态｜Kingbase FlySync实现不停机迁移的部署配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/69a6f19e-d02f-4571-abc1-8b9d08b3726d.webp)

本文旨在指导 DBA 和运维工程师使用电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）完成[异构数据库的不停机迁移](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)。适用场景涵盖同城/异地灾备、数据库平滑升级、应用上云迁移及数据集中共享。通过结合存量数据全量搬迁与增量数据实时同步，**确保在业务零停机的情况下实现源端与目标端数据的最终一致**。

## 1. 环境准备

在启动迁移流程前，需完成基础环境检查，确保 KFS 能够正常解析源端日志并连接目标端。

1.  **系统资源预留**：KFS 的 Extract 进程（捕获进程）依赖物理日志解析，需确保服务器 CPU 和内存资源充足，以应对高并发日志解析压力。
2.  **源端配置**：
    *   确保源数据库已开启归档日志或物理日志，这是 KFS 捕获增量数据的基础。
    *   创建专用的同步账号，赋予读取日志及查询数据表的权限。
3.  **目标端配置**：
    *   创建与源端结构对应的 Schema 和用户，确保具备写入权限。
    *   若涉及异构转换，需确认目标端数据库类型与版本兼容性（具体兼容性建议联系厂商确认）。
4.  **网络连通性**：
    *   确保 KFS 服务端、源数据库、目标数据库之间的网络互通。
    *   开放必要的端口，包括 RMI 端口（默认 11000/11001）、KUFL 端口（默认 3112）以及管控平台端口（默认 8089）。

**验证方法**：在 KFS 服务端执行 `ping` 测试源端和目标端 IP，并使用 `telnet` 或 `nc` 命令测试关键端口连通性。

## 2. 安装部署

KFS 的安装基于命令行工具 `fspm`，需遵循标准链路进行部署。

1.  **解压安装包**：
    将安装包解压至目标目录。
    ```bash
    # 假设安装包为 kfs.tar.gz
    tar -zxvf kfs.tar.gz -C /opt/kfs/
    ```

2.  **配置初始化文件**：
    在安装用户 $HOME 目录下创建 `flysync.ini` 文件。该文件定义了安装路径、HA 集群信息及源/目标端连接参数。
    ⚠️ **警告**：配置文件中的密码等敏感信息需妥善保管，避免明文泄露。

3.  **校验与安装**：
    执行校验命令检查配置合法性，随后执行安装命令生成服务脚本。
    ```bash
    # 校验配置
    fspm validate

    # 执行安装
    fspm install
    ```
    **预期结果**：命令执行无报错，并在指定目录生成服务脚本。

4.  **启动服务**：
    复制 License 文件至安装目录，并启动复制器服务。
    ```bash
    # 复制 License
    cp license.dat /opt/kfs/install/

    # 启动服务
    replicator start
    ```
    **验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 3. 配置步骤

配置核心在于定义同步链路，包括存量数据迁移策略和增量同步规则。

### 3.1 定义同步链路

在 `flysync.ini` 中配置源端（Master）和目标端（Slave）的基本信息。

```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000

[mysql_master]
role=master
master=DB_HOST
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 过滤规则：仅同步 flysync 库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

[kes_slave]
role=slave
master=DB_HOST
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

**预期结果**：KFS 识别到源端为 MySQL，目标端为 KingbaseES，并建立逻辑连接。

### 3.2 存量数据迁移配置

KFS 支持两种存量数据迁移方式，具体取决于版本和配置：

*   **方案 A：使用 Kingbase FlySync Loader**
    这是集成在 KFS 中的 ETL 工具。需在配置中指定加载规则，从源系统读取数据并转换后导入目标端。适用于大多数标准迁移场景。
*   **方案 B：使用 KDTS-plus**
    对于复杂迁移或特定版本，可能需借助独立的 KDTS-plus 工具配合中间库进行断点迁移。需通过查询数据库 SCN 指定断点。

⚠️ **注意**：具体使用哪种工具需结合当前 KFS 版本确认。若未明确指定，通常默认使用集成的 Loader 机制。

### 3.3 增量同步配置

增量同步由 KFS 核心引擎完成，基于物理日志解析。

1.  **日志解析**：KFS 自动捕获源库的物理日志。
2.  **转换与过滤**：通过 `KUFL` 协议将日志转换为中间格式，并根据 `property=replicator.filter.replicate.do` 进行过滤。
3.  **容错策略**：
    *   配置 `repl_auto_recovery_max_attempts=30` 等参数，确保网络抖动时的自动重试。
    *   启用错误隔离，出错数据单独保存，不影响后续数据同步。

**验证方法**：检查 `fsrepsvc.log` 日志，确认 Extract 进程状态为 `ONLINE` 且无频繁报错。

## 4. 验证测试

迁移完成后，需通过多维度验证确保数据一致性和业务连续性。

### 4.1 全量迁移验证

1.  **数据行数对比**：
    统计源端和目标端关键表的行数，确保一致。
    ```sql
    -- 源端执行
    SELECT COUNT(*) FROM flysync.test_table;

    -- 目标端执行
    SELECT COUNT(*) FROM flysync.test_table;
    ```
2.  **日志检查**：
    检查 Loader 或 KDTS 的迁移日志，确认无“连接超时”或“权限不足”等报错。

### 4.2 增量同步验证

1.  **业务操作测试**：
    在源端执行 DML 操作（Insert/Update/Delete）。
    ```sql
    INSERT INTO flysync.test_table VALUES (1, 'test_data');
    ```
2.  **延迟监控**：
    登录 KFS 管控平台，观察同步延迟。
    **预期结果**：`appliedLatency` 应迅速降低至毫秒级，`appliedLastSeqno` 持续增长。

### 4.3 容错测试

1.  **模拟错误数据**：
    插入一条违反目标端约束的数据（如主键冲突或类型不匹配）。
2.  **验证隔离**：
    检查管控平台是否记录了该错误，并确认后续正常数据仍能同步。
    **预期结果**：错误数据被隔离，同步链路未中断，状态仍为 `ONLINE`。

## 5. 常见问题

### Q：存量迁移后，增量同步开始延迟大？
A：检查网络带宽是否充足，以及 Extract 进程所在服务器的 CPU 占用率。若解析压力大，可考虑增加 Extract 进程的并行度或优化日志解析配置。

### Q：异构数据类型转换失败？
A：检查 KUFL 转换规则配置，确认源端与目标端的字段类型兼容性。例如，MySQL 的 `DATETIME` 与 KingbaseES 的 `TIMESTAMP` 可能存在细微差异，需手动映射或调整目标端类型。

### Q：如何查看同步断点？
A：通过 KFS 可视化管控平台查看。平台会显示当前的 SCN 或事务号进度，以及已同步的数据条目数。

### Q：Loader 迁移报错“连接超时”？
A：检查中间库（如有）的网络连通性及权限配置。确保 KFS 服务端能访问源库和目标库的端口，且防火墙未拦截相关流量。

### Q：如何恢复断点续传？
A：确认目标端未删除已同步数据。在管控平台中，KFS 支持断点续传，只需重新指向断点位置，系统会自动从断点处继续同步增量数据。

## 6. 最佳实践

💡 **建议**：
1.  **性能调优**：根据数据量大小，调整 Extract 进程的缓冲区大小及并行线程数，以最大化日志解析吞吐量。
2.  **监控告警**：配置同步延迟阈值告警（如延迟超过 5 秒），及时发现链路阻塞或数据积压问题。
3.  **回退方案**：在增量同步稳定运行前，保持应用的双写机制或快速切换预案，确保在极端情况下可回退至源库。

通过上述步骤，您可以利用电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）实现平滑、可靠的不停机迁移，保障业务连续性与数据完整性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
