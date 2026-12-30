# 金仓数据库生态｜Kingbase FlySync部署前评估与同步配置实操指南

本文档面向已采购金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的 DBA 和运维工程师。操作目标是明确 KFS 部署前的环境评估流程及基础同步配置步骤，帮助用户快速搭建可靠的异构数据同步链路。适用场景包括异地容灾数据同步、多数据中心数据集中共享以及异构数据库间的数据集成。

## 1. 环境准备与前置检查

在开始安装前，必须确认服务器操作系统版本符合官方支持列表（通常为 Linux CentOS/RedHat 系列）。<strong>[资源预估方面](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/start_quickly_deploy)，典型场景下 1C2G 环境可处理较小规模同步，大吞吐量场景需独立评估资源</strong>，具体性能基线建议参考官方规格清单。网络层面，需确保源库、目标库与 KFS 节点间网络互通，并提前规划防火墙端口白名单。

### 1.1 数据库前置检查清单

- <strong>源/目标端兼容性</strong>：确认源库和目标库版本在 KFS 支持矩阵内。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列，<strong>具体兼容性建议联系厂商确认</strong>。
- <strong>权限配置</strong>：
  - 源端：需具备 CDC 捕获权限（如 Oracle 的 LogMiner 权限，MySQL 的 Binlog 读取权限）。
  - 目标端：需具备 INSERT/UPDATE/DELETE 及 DDL 执行权限。
- <strong>字符集一致性</strong>：建议源端与目标端字符集保持一致，避免转换开销或乱码。

## 2. 安装部署与评估

### 2.1 安装包获取与解压

从官方渠道获取对应版本的 KFS 安装包。在安装用户 `$HOME` 目录下解压安装包，检查目录结构完整性。

### 2.2 部署前评估（关键步骤）

KFS 提供内置的部署前评估功能，用于检查同步程序和数据源配置是否符合安装要求。

1. <strong>执行评估</strong>：使用评估工具对同步程序和数据源配置进行扫描。
2. <strong>查看评估报告</strong>：
   - 检查是否有“阻断性”错误（如版本不支持、权限不足）。
   - 检查“可忽略项”（如非关键参数缺失），评估风险后决定是否继续。
3. <strong>导出报告</strong>：保存评估报告以备审计或后续排查。
4. <strong>验证方法</strong>：评估通过后，系统应显示“配置合规”或类似成功状态。

⚠️ <strong>警告</strong>：若评估报告存在阻断性错误，严禁直接忽略。必须解决所有阻断项后方可进入配置阶段，否则可能导致同步链路启动失败或数据不一致。

## 3. 核心配置步骤

### 3.1 配置文件 `flysync.ini` 编辑

KFS 的核心配置通过 `flysync.ini` 文件完成。该文件需包含 `defaults`、源端服务段（如 `mysql_master`）和目标端服务段（如 `kes_slave`）。

<strong>关键配置项说明：</strong>
- `install-directory`：KFS 安装目录。
- `rmi-port`：RMI 通信端口，默认 11000。
- `kufl-port`：KUFL 日志传输端口，默认 3112。
- `replication-host/port/user/password`：目标端数据库连接信息。
- `datasource-type`：数据源类型（如 mysql, kingbase）。
- `property=replicator.filter.replicate.do`：控制同步对象范围。

### 3.2 同步任务配置

- <strong>同步模式选择</strong>：根据业务需求选择全量+增量、纯增量或实时同步。
- <strong>对象映射</strong>：通过 `property=replicator.filter.replicate.do` 定义需要同步的表、视图或 Schema。
- <strong>冲突解决策略</strong>：根据业务逻辑选择覆盖、忽略或自定义规则。

### 3.3 端口配置规范

- <strong>RMI 端口</strong>：默认 11000，用于服务间通信。
- <strong>KUFL 端口</strong>：默认 3112，用于日志传输。
- <strong>管控平台端口</strong>：常见默认值为 8089（管控平台）、8090（服务中心）、8091（比对服务）。
- <strong>警告</strong>：修改默认端口需确保防火墙同步开放，并避免与其他服务冲突。<strong>8088 并非官方默认端口，请勿误用</strong>。

## 4. 验证测试

### 4.1 链路状态验证

启动同步服务后，需通过命令行工具验证链路健康状态。

```bash
# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：服务状态应显示 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 和 `failure_record_file.log`。

### 4.2 数据一致性验证

- <strong>初始数据校验</strong>：对比源端和目标端关键表的行数及哈希值。
- <strong>实时同步验证</strong>：
  - 在源端插入/更新测试数据。
  - 在目标端观察数据是否在规定延迟内（如秒级）同步。
- <strong>断点续传测试</strong>：模拟服务中断后重启，检查是否从断点继续同步而非全量重跑。

<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60`，若 60 秒内状态变为 ONLINE，则链路正常。同时观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围内。

## 5. 常见问题（FAQ）

### Q：部署评估时报“版本不支持”错误怎么办？
A：检查源/目标数据库的具体小版本是否在 KFS 当前版本的兼容列表中；若不在，需升级 KFS 或降级数据库版本。

### Q：同步链路状态显示“连接失败”，如何排查？
A：优先检查防火墙端口（RMI/KUFL 及 DB 端口）是否放行；其次检查 `flysync.ini` 中的 IP、端口、账号密码是否正确；最后检查数据库端监听状态。

### Q：异构同步出现乱码或类型转换错误？
A：检查源端与目标端的字符集配置是否一致；检查数据类型映射规则，特别是特殊类型（如 JSON、XML）的映射配置。

### Q：如何确认增量同步是否正常工作？
A：在源端执行少量 DML 操作，观察目标端数据变更延迟；同时查看 KFS 日志中是否有“Apply”或“Commit”相关的成功记录。

### Q：评估报告中显示“可忽略项”，是否可以直接忽略？
A：需谨慎。仅当确认该参数缺失不影响数据一致性和同步性能时可忽略；建议先查阅该参数在官方文档中的默认行为，或联系技术支持确认。

## 6. 最佳实践

💡 <strong>建议定期评估</strong>：在数据库版本升级或网络变更后，重新运行部署评估，确保配置始终合规。

💡 <strong>建议配置监控告警</strong>：配置同步延迟监控，当延迟超过阈值时及时告警，避免数据积压。

💡 <strong>建议遵循最小权限原则</strong>：同步账号仅授予必要的 CDC 和 DDL 权限，避免使用 DBA 账号，降低安全风险。

💡 <strong>建议完善备份策略</strong>：在首次全量同步前，对源端和目标端进行备份，以防配置错误导致数据误操作。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
