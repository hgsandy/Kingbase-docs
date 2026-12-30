# 金仓数据库生态｜Kingbase FlySync命令行工具：校验任务创建与查询实操

本文旨在指导运维工程师和DBA在<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>环境中，通过命令行工具高效执行数据校验任务。我们将详细说明如何利用 `console/bin` 目录下的核心命令创建详细校验任务、查询任务状态，以及如何通过配置文件精确控制校验范围。操作前请确保已具备KFSMC（管控平台）所在服务器的访问权限。

## 1. 操作目标

### 1.1 本文目标
本指南的核心目标是帮助用户掌握KFS命令行工具（CLI）中数据校验模块的操作方法。通过本文，读者将学会：
- 在服务器端直接创建并执行名为“compare_01”的详细校验任务。
- 查询系统中所有已创建的校验任务及其当前状态。
- 通过修改配置文件调整校验的数据对象范围，避免全量校验带来的性能开销。

### 1.2 适用场景与环境
- <strong>适用环境</strong>：已部署KFS管控平台（KFSMC）的生产或测试环境。
- <strong>适用角色</strong>：DBA、运维工程师。
- <strong>前置条件</strong>：用户需拥有KFSMC所在服务器的root或安装用户权限，且KFS服务已正常运行。

## 2. 环境准备

### 2.1 前置检查清单
在执行任何校验命令前，请确认以下环境要素：
1. <strong>服务器连接</strong>：能够SSH登录至部署了KFSMC的服务器。
2. <strong>用户权限</strong>：使用KFS安装用户（通常为 `kingbase` 或自定义用户）登录，避免使用root直接运行业务命令。
3. <strong>路径确认</strong>：确认KFS安装目录下的 `console/bin` 和 `console/conf` 目录存在且可访问。

### 2.2 配置文件准备 (`table.properties`)
KFS的校验范围并非通过命令行参数直接指定，而是依赖配置文件。
- <strong>配置文件路径</strong>：`<KFS_HOME>/console/conf/table.properties`
- <strong>作用</strong>：定义哪些库、哪些表参与同步和校验。

## 3. 安装部署与工具定位

### 3.1 KFS命令行工具目录结构
KFS的命令行工具集中位于安装目录的 `console/bin` 子目录下。该目录包含用于任务创建、状态查询、服务管理等核心CLI命令。

### 3.2 权限与路径确认
在执行命令前，建议将当前工作目录切换至 `console/bin`，以减少路径输入错误。
<strong>预期结果</strong>：执行 `ls` 命令后，应能看到 `cmdcompare` 及其他相关脚本文件。

## 4. 配置步骤：定义校验范围

### 4.1 修改 `table.properties` 文件
校验任务默认解析所有表对象的DML语句，这可能导致校验范围过大。建议通过修改 `table.properties` 来精确指定校验范围。

<strong>操作步骤</strong>：
1. 使用文本编辑器打开配置文件：
   ```bash
   vi <KFS_HOME>/console/conf/table.properties
   ```
2. 找到同步范围配置项。

### 4.2 参数详解：同步与校验范围控制
关键配置参数如下：
- <strong>参数名</strong>：`property=replicator.filter.replicate.do`
- <strong>默认值</strong>：`flysync.*`
- <strong>含义</strong>：表示同步并校验 `flysync` 逻辑库下的所有表对象。

<strong>关键信息</strong>：若需指定特定表，请将值修改为具体表名，例如 `flysync.table_a`。若需指定多个表，通常使用逗号分隔或正则表达式（具体语法参考版本文档）。

## 5. 实操步骤：创建与执行校验任务

### 5.1 执行详细校验任务 (`cmdcompare`)
KFS提供了 `cmdcompare` 命令用于创建并执行详细校验任务。

<strong>操作步骤</strong>：
1. 切换至命令目录：
   ```bash
   cd <KFS_HOME>/console/bin
   ```
2. 执行创建并运行校验任务的命令。根据证据，该操作将创建一个名为“compare_01”的任务。
   ```bash
   ./cmdcompare create --task-name compare_01
   ```
   *注：若需立即执行，请结合执行参数（具体参数请通过 `./cmdcompare help` 确认）。*

### 5.2 验证任务创建成功
<strong>验证方法</strong>：
- 执行命令后，终端应输出任务创建成功的提示信息，包含任务ID或名称。
- 可通过后续查询步骤确认任务已存在于任务列表中。

## 6. 实操步骤：查询校验任务

### 6.1 查询所有校验任务列表
KFS命令行工具支持查询系统中所有的校验任务。虽然具体子命令名称需通过帮助文档确认（如 `cmdcompare list` 或独立查询命令），但操作逻辑一致。

<strong>操作步骤</strong>：
1. 在 `console/bin` 目录下执行查询命令。
   ```bash
   ./cmdcompare query --all
   ```
   *注意：由于知识库未提供具体查询子命令，请执行 `./cmdcompare help` 查看可用的查询子命令（如 `list`、`status` 等）。*

### 6.2 验证任务状态
<strong>预期结果</strong>：
- 输出应包含任务列表，显示任务名称（如 `compare_01`）、创建时间、当前状态。
- 状态字段应明确标识任务是否完成或正在运行。

## 7. 常见问题 (FAQ)

### Q：如何查看 `cmdcompare` 命令的详细参数和用法？
A：在 `console/bin` 目录下执行 `./cmdcompare help` 即可查看该命令的所有可用子命令及参数说明。

### Q：如何通过命令行指定只校验某张特定表？
A：需修改 `console/conf/table.properties` 文件，调整 `property=replicator.filter.replicate.do` 参数。将默认的 `flysync.*` 修改为具体表名，如 `flysync.table_a`，保存后重新执行校验命令即可生效。

### Q：命令行创建的校验任务会在Web控制台中显示吗？
A：是的。命令行操作与Web控制台共享后端配置与任务状态库。在命令行创建的任务，刷新KFSMC管控平台页面后即可在任务列表中看到。

### Q：执行 `cmdcompare` 前需要登录KFSMC吗？
A：是的。必须在部署了KFSMC的服务器上操作，确保环境变量正确，且配置文件路径指向当前实例的配置。

### Q：如何查询当前系统中所有的校验任务？
A：在 `console/bin` 目录下使用支持查询所有任务的命令。具体命令格式请通过 `./cmdcompare help` 查看，通常涉及 `query` 或 `list` 子命令。

## 8. 最佳实践

### 8.1 校验范围最小化原则
<strong>💡 建议</strong>：在生产环境执行校验时，<strong>务必通过 `table.properties` 指定具体的库或表</strong>，避免使用默认的 `*` 通配符。全量校验会消耗大量I/O和CPU资源，影响业务同步性能。

### 8.2 自动化校验脚本建议
<strong>💡 建议</strong>：将 `cmdcompare` 命令封装为Shell脚本，结合 `crontab` 实现定期校验。脚本中应包含执行后的状态检查逻辑（如检查返回值或查询任务状态），以便在任务失败时及时告警。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
