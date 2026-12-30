# 金仓数据库生态｜Kingbase FlySync 命令行工具 cmdcompare 实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3cb428fd-560f-4977-8b08-a9c8027b33c7.webp)

本文档旨在为已部署电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的 DBA 和运维工程师提供一套“跟着做就能跑通”的实操指南。核心目标是掌握使用 `cmdcompare` 命令行工具进行数据一致性校验的标准流程。本指南适用于 KFS 管控平台（KFSMC）所在服务器，重点解决如何定位工具、配置校验规则、执行校验命令及验证结果等关键问题。

## 1. 操作目标与适用范围

### 1.1 本文档目标
在异构数据同步场景中，**数据一致性是同步任务成功的最终检验标准**。本文档详细演示如何利用 KFS 内置的 `cmdcompare` 工具，对源端与目标端的数据进行逐行比对。通过本指南，读者将能够独立完成从环境准备、配置修改到执行校验的全流程操作，确保同步后的数据准确无误。

### 1.2 适用环境说明
本指南基于标准命令行形态编写，适用于已安装 KFS 管控平台及同步组件的生产或测试环境。操作需具备服务器 root 或 KFS 安装用户的登录权限。需注意，`cmdcompare` 是独立于同步运行时的校验工具，其执行依赖于 `replicator` 组件及相应的数据库 JDBC 驱动。

## 2. 环境准备与前置检查

### 2.1 系统与服务要求
在执行校验前，请确保 KFS 管控平台服务正常运行。通常，**管控平台默认 HTTP 端口为 8089**，服务中心默认端口为 8090，比对服务默认端口为 8091。请确认这些端口在服务器防火墙中已开放，且服务状态正常。若使用自定义端口，请替换后续步骤中的默认端口号。

### 2.2 依赖组件检查（Replicator 与 JDBC）
`cmdcompare` 工具的功能实现依赖于 `replicator` 组件。请检查 KFS 安装目录下是否存在 `replicator` 相关的压缩文件或目录（如 `KingbaseFlySync-V002R002B20240526-replicator` 等示例路径）。此外，必须确保 `flysync-replicator/lib` 目录下已拷贝对应源端和目标端数据库的 JDBC 驱动包。缺少驱动将导致连接数据库失败。

### 2.3 权限与路径确认
登录到 KFSMC 所在服务器，确认当前用户拥有 KFS 安装目录的读取和执行权限。通常 KFS 安装在 `/opt/kfs` 或类似路径下。请记录安装根目录，以便后续切换至正确的命令目录。

## 3. 安装部署与工具定位

### 3.1 确认 KFSMC 服务器位置
`cmdcompare` 工具位于管控平台的命令目录下。请确认当前操作的服务器即为部署了 KFSMC（Kingbase FlySync Management Console）的节点。若为分布式部署，请确保在管控节点执行此操作，而非同步代理节点。

### 3.2 定位 `cmdcompare` 可执行文件
切换至 KFS 安装目录下的 `console/bin` 路径。该目录下包含 `cmdcompare` 可执行文件。
```bash
# 示例：切换至命令目录
cd /opt/kfs/install/console/bin
ls -l cmdcompare
```
执行后应看到 `cmdcompare` 文件存在且具备执行权限。若权限不足，请执行 `chmod +x cmdcompare`。

### 3.3 关键目录结构说明
- `console/bin/`：存放命令行工具，包括 `cmdcompare`。
- `console/conf/`：存放配置文件，关键文件为 `table.properties`。
- `flysync-replicator/lib/`：存放 JDBC 驱动包。

## 4. 配置步骤：数据校验规则定义

### 4.1 配置文件 `table.properties` 详解
在执行校验前，必须定义需要校验的表结构及连接信息。配置文件位于 `console/conf/table.properties`。**该文件是 `cmdcompare` 的核心配置入口**，用于指定源端和目标端的连接参数及待校验对象。

### 4.2 配置源端与目标端连接信息
编辑 `table.properties` 文件，填入源端数据库（如 MySQL、Oracle 等多种主流数据库）和目标端数据库（如 KingbaseES 等）的连接信息。
```properties
# 示例配置片段（需根据实际环境修改）
source.db.url=jdbc:mysql://<源端IP>:<端口>/<数据库名>
source.db.username=<源端用户名>
source.db.password=<源端密码>

target.db.url=jdbc:kingbase8://<目标端IP>:<端口>/<数据库名>
target.db.username=<目标端用户名>
target.db.password=<目标端密码>
```
⚠️ **警告**：密码等敏感信息请妥善保管，避免明文泄露。生产环境中建议使用加密存储或环境变量注入。

### 4.3 配置待校验的表清单（关键步骤）
在 `table.properties` 中明确指定需要校验的表名。`cmdcompare` 仅对配置列表中定义的表进行比对。
```properties
# 定义待校验的表
tables=table_a,table_b,table_c
```
请确保表名在源端和目标端数据库中均存在，且结构兼容。若表名不一致，需在配置中进行映射（具体映射语法参考 `./cmdcompare help` 输出）。

## 5. 执行校验与验证测试

### 5.1 执行 `cmdcompare` 命令
切换至 `console/bin` 目录，直接执行 `./cmdcompare` 命令。
```bash
./cmdcompare
```
**执行后应看到校验任务开始运行的提示或日志输出**。若配置正确，工具将自动连接源端和目标端，拉取数据并进行比对。

### 5.2 查看帮助信息 (`help`)
若不确定命令用法，可执行帮助命令查看参数说明。
```bash
./cmdcompare help
```
此步骤可获取最新的参数列表及选项说明，建议在执行复杂校验前查阅。

### 5.3 验证校验结果（日志与输出分析）
校验完成后，检查命令行的标准输出或日志文件。
- **一致**：通常输出“Comparison completed. Data is consistent.”或类似成功信息。
- **不一致**：输出差异记录数，或指向差异日志文件。
- **失败**：检查报错信息，常见原因包括连接超时、驱动缺失、表结构不匹配等。

**验证方法**：查看 `console/log/` 目录下生成的校验日志文件，确认 `state` 为 `COMPLETED` 且无错误码。

## 6. 常见问题排查

### 6.1 找不到命令或权限拒绝
**Q:** 执行 `./cmdcompare` 提示“command not found”或“Permission denied”。
**A:** 请确认当前路径是否为 `console/bin`，并检查文件权限。执行 `ls -l cmdcompare` 确认是否有执行权限，若无，请执行 `chmod +x cmdcompare`。

### 6.2 连接源/目标数据库失败
**Q:** 执行校验时提示“Connection refused”或“Driver not found”。
**A:** 检查 `table.properties` 中的 IP、端口、用户名、密码是否正确。确认 `flysync-replicator/lib` 目录下已放置对应的 JDBC 驱动包，且驱动包版本与数据库版本兼容。

### 6.3 配置参数错误导致的启动失败
**Q:** 提示“Invalid configuration”或“Table not found”。
**A:** 检查 `table.properties` 语法，确保键值对格式正确（`key=value`）。确认配置的表名在源端和目标端数据库中真实存在。

## 7. 最佳实践与建议

### 7.1 校验前的数据准备建议
在执行全量校验前，建议先对少量关键表进行抽样校验，以验证配置和环境的正确性。**逐步扩大校验范围**，避免一次性校验海量数据导致超时或资源耗尽。

### 7.2 定期校验策略
建议将 `cmdcompare` 集成到定时任务中，定期（如每日凌晨）对核心业务表进行一致性校验。通过脚本自动化执行，并将结果通过邮件或监控系统告警，确保数据同步的长期可靠性。

### FAQ

### Q：cmdcompare 命令的具体参数有哪些？如何查看？
A：具体参数列表可能随版本迭代更新。建议直接执行 `./cmdcompare help` 查看当前版本的详细参数说明及选项定义。

### Q：修改 table.properties 时，源端和目标端的连接串格式是什么？
A：连接串格式遵循标准 JDBC URL 规范，如 `jdbc:mysql://host:port/db` 或 `jdbc:kingbase8://host:port/db`。具体格式请参考各数据库官方文档及 `help` 输出中的示例。

### Q：执行 cmdcompare 时提示“找不到 JDBC 驱动”怎么办？
A：请检查 `flysync-replicator/lib` 目录下是否已拷贝对应数据库版本的 JDBC 驱动 jar 包。确保 jar 包未被损坏，且文件名符合 KFS 识别规范。

### Q：校验过程中如何监控进度或查看详细日志？
A：校验过程中，命令行会实时输出简要进度信息。详细日志通常位于 `console/log/` 目录下，文件名可能包含 `compare` 或 `cmdcompare` 字样。建议监控日志文件的大小变化及最新输出行。

### Q：cmdcompare 是否支持全量校验和增量校验？
A：`cmdcompare` 主要用于数据一致性比对，通常基于当前时刻的数据快照进行全量比对。增量校验能力取决于同步组件 `replicator` 的日志回放一致性。若需增量数据比对，建议结合同步日志分析工具或特定增量校验功能（如有）使用。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
