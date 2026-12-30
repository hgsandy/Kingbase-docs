# 金仓数据库生态｜Oracle到Kingbase实时同步：KFS部署实操指南

## 1. 操作目标
本指南旨在指导运维工程师在 <strong>Oracle (源端)</strong> 与 <strong>Kingbase (目标端)</strong> 异构环境下，完成 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的安装、配置及验证。
*   <strong>适用场景</strong>：Oracle到Kingbase的实时数据同步、增量数据捕获（CDC）、数据库迁移。
*   <strong>核心能力利用</strong>：利用KFS的无侵入式远程日志解析能力，获取Oracle物理日志变更，并实时同步至Kingbase。
*   <strong>预期结果</strong>：在Oracle端插入/更新/删除数据后，Kingbase端能在秒级内看到相同变更。

## 2. 环境准备
在开始部署前，请确保满足以下基础条件，以避免因环境差异导致的部署失败。

### 2.1 系统与环境要求
*   <strong>源端数据库</strong>：Oracle 10g / 11g / 12c / 19c（支持 RAC, DataGuard主备, Active DataGuard, RAC OneNode）。
*   <strong>目标端数据库</strong>：KingbaseES (KES)。
*   <strong>KFS组件</strong>：
    *   <strong>Manager</strong>：管理控制台（建议部署在独立服务器）。
    *   <strong>Agent</strong>：采集与执行代理（需部署在Oracle服务器或能访问Oracle日志的第三方服务器，以及Kingbase服务器）。
*   <strong>网络连通性</strong>：
    *   KFS Manager与所有Agent之间双向TCP通信（默认端口18800-18899，需确认防火墙开放）。
    *   Agent到Oracle数据库的网络连通性（用于连接Oracle实例或读取日志）。
    *   Agent到Kingbase数据库的网络连通性。

### 2.2 前置检查清单
1.  <strong>Oracle归档模式</strong>：确认Oracle数据库已开启归档模式（Archive Log Mode）。
    *   *验证命令*：`archive log list;` 或在SQL*Plus中查询 `SELECT log_mode FROM v$database;` 返回 `ARCHIVELOG`。
2.  <strong>Oracle补充日志</strong>：为确保同步完整性，建议开启最小补充日志（Minimal Supplemental Logging）。
    *   *验证命令*：`SELECT supplemental_log_data_min FROM v$database;` 返回 `YES`。
3.  <strong>Kingbase兼容性</strong>：确认目标库版本与KFS Agent版本兼容。
4.  <strong>权限准备</strong>：
    *   Oracle端：需要能够访问Redo Log的用户权限（通常由KFS Agent自动处理，但需确保网络可达）。
    *   Kingbase端：需要同步用户具备目标表的 `INSERT`, `UPDATE`, `DELETE`, `SELECT` 权限。

> <strong>警告</strong>：修改Oracle数据库参数（如开启归档、补充日志）属于高危操作，请在维护窗口进行，并确认已备份控制文件。

## 3. 安装部署

### 3.1 安装 KFS Manager
*   <strong>适用环境</strong>：Linux (CentOS/Ubuntu/麒麟等)
*   <strong>步骤</strong>：
    1.  解压安装包：
        ```bash
        tar -zxvf kfs-manager-<version>.tar.gz
        cd kfs-manager-<version>
        ```
    2.  执行安装脚本：
        ```bash
        ./install.sh
        ```
    3.  <strong>预期结果</strong>：提示安装成功，并显示Manager默认访问地址（如 `http://<IP>:18800`）。
    4.  <strong>验证方法</strong>：浏览器访问 `http://<IP>:18800`，能登录管理界面。

### 3.2 安装 KFS Agent
*   <strong>适用环境</strong>：需分别部署在Oracle服务器（或日志采集服务器）和Kingbase服务器。
*   <strong>步骤</strong>：
    1.  解压并进入目录：
        ```bash
        tar -zxvf kfs-agent-<version>.tar.gz
        cd kfs-agent-<version>
        ```
    2.  配置 `agent.conf`：
        *   修改 `manager.ip` 为Manager服务器IP。
        *   修改 `manager.port` 为Manager端口（默认18800）。
    3.  执行安装：
        ```bash
        ./install.sh
        ```
    4.  <strong>预期结果</strong>：Agent服务启动，并在Manager控制台显示“在线”状态。
    5.  <strong>验证方法</strong>：
        *   检查进程：`ps -ef | grep kfs-agent`
        *   检查日志：`tail -f logs/agent.log` 看到 `Agent started successfully`。

## 4. 配置步骤

### 4.1 创建同步任务（Manager控制台操作）
1.  <strong>添加数据源</strong>：
    *   在“数据源管理”中，添加Oracle源端连接信息（IP, Port, Service Name/SID, 用户密码）。
    *   添加Kingbase目标端连接信息。
2.  <strong>创建同步任务</strong>：
    *   选择“异构同步”或“实时同步”类型。
    *   源端选择Oracle，目标端选择Kingbase。
    *   <strong>映射配置</strong>：选择需要同步的Schema和表。
        *   *注意*：若需过滤特定表，可在高级配置中使用参数 `property=replicator.filter.replicate.do` 指定白名单，或配置黑名单排除不需要的表。

### 4.2 关键配置详解（针对Oracle日志补全）
由于KFS基于增量日志解析，需确保以下配置生效：

1.  <strong>日志解析模式</strong>：
    *   在Agent配置或任务高级参数中，确认启用 <strong>Log Mining</strong> 或 <strong>Redo Log Parsing</strong> 模式。
    *   *证据支持*：KFS支持无侵入式远程日志解析，将Oracle日志传输到第三方服务器解析，减少生产库压力。

2.  <strong>日志补全与一致性</strong>：
    *   KFS通过解析物理日志实现任意方向的大规模增量数据流转。无需手动配置复杂的“日志补全”脚本，KFS Agent会自动处理日志断点续传和缺失日志的获取（前提是Oracle归档日志保留完整）。
    *   *参数建议*：确保Oracle归档日志保留策略（Archive Log Retention）足够长，避免KFS在重连时因日志丢失而中断。

3.  <strong>版本适配性</strong>：
    *   本配置适用于 Oracle 10g 至 19c 版本。
    *   *注意*：不同Oracle版本日志格式可能有细微差异，KFS通常自动适配，若遇到解析报错，请检查Agent版本是否为最新。

## 5. 验证测试

### 5.1 连通性验证
*   <strong>操作</strong>：在Manager控制台点击“测试连接”。
*   <strong>预期结果</strong>：显示“连接成功”。

### 5.2 同步链路验证（端到端）
1.  <strong>启动任务</strong>：在控制台启动刚创建的同步任务。
2.  <strong>源端操作</strong>：
    *   登录Oracle数据库。
    *   执行以下DML操作：
        ```sql
        INSERT INTO test_table (id, name) VALUES (1, 'KFS_Test');
        COMMIT;
        UPDATE test_table SET name='KFS_Update' WHERE id=1;
        COMMIT;
        DELETE FROM test_table WHERE id=1;
        COMMIT;
        ```
3.  <strong>目标端验证</strong>：
    *   登录Kingbase数据库。
    *   查询目标表：`SELECT * FROM test_table;`
    *   <strong>预期结果</strong>：
        *   插入后：Kingbase中应出现一行数据 `1, 'KFS_Test'`。
        *   更新后：数据变为 `1, 'KFS_Update'`。
        *   删除后：Kingbase中该行消失。
    *   *时间窗口*：通常在秒级内完成同步。

4.  <strong>日志解析验证</strong>：
    *   查看KFS Agent日志或Manager监控界面。
    *   <strong>预期结果</strong>：看到对应的Insert/Update/Delete操作被捕获并应用，无报错信息。

## 6. 常见问题

### Q1: 同步中断，提示“日志缺失”或“无法解析日志”？
*   <strong>原因</strong>：Oracle归档日志被清理，而KFS Agent未同步到最新SCN。
*   <strong>解决</strong>：
    1.  检查Oracle归档日志保留策略。
    2.  在KFS中检查任务状态，尝试“重置同步位置”或重新指定起始SCN（需确保该SCN对应的日志仍存在）。
    3.  若数据一致性要求极高，建议重新全量同步后开启增量同步。

### Q2: 如何过滤不同步某些表？
*   <strong>原因</strong>：默认解析所有DML，数据量过大或无需同步。
*   <strong>解决</strong>：在任务高级配置或Replicat配置中，使用参数 `property=replicator.filter.replicate.do` 指定需要同步的表名，或使用黑名单参数排除特定表。

### Q3: Oracle RAC环境下同步异常？
*   <strong>原因</strong>：多实例日志分布复杂。
*   <strong>解决</strong>：确保KFS Agent能访问所有节点的Redo Log，或在配置中指定特定的Instance Name。KFS支持Oracle RAC作为源端，需确保网络策略允许跨节点日志访问。

### Q4: 延迟较高，如何优化？
*   <strong>原因</strong>：网络带宽、Oracle日志生成量大、Kingbase写入性能瓶颈。
*   <strong>解决</strong>：
    1.  检查网络带宽。
    2.  在KFS中调整批量提交大小（Batch Size）。
    3.  确保Oracle端开启了最小补充日志，减少解析开销。

### Q5: 如何确认KFS正在解析Oracle日志？
*   <strong>解决</strong>：查看Agent日志文件，搜索关键字 `Log Mining` 或 `Redo Parse`。若看到“Successfully parsed log”等字样，说明解析正常。

## 7. 最佳实践

1.  <strong>无侵入式部署</strong>：优先采用KFS的远程日志解析模式，将日志采集与生产Oracle库分离，避免对生产库CPU和IO造成额外压力。
2.  <strong>日志保留策略</strong>：务必与DBA协作，设置Oracle归档日志的合理保留时间（如至少保留24-48小时），以应对KFS Agent可能的重启或网络抖动。
3.  <strong>监控告警</strong>：利用KFS Manager的监控功能，对同步延迟、队列长度、错误率设置阈值告警，实现主动运维。
4.  <strong>异构字段映射</strong>：Oracle与Kingbase数据类型存在差异（如DATE vs TIMESTAMP），建议在配置映射时手动指定类型转换规则，避免数据截断或格式错误。
5.  <strong>定期验证</strong>：定期执行源端与目标端的数据比对脚本，确保同步链路的长期可靠性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
