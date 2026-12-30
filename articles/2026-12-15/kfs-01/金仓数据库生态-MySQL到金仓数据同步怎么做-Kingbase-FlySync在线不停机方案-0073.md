# 金仓数据库生态｜MySQL到金仓数据同步怎么做？Kingbase FlySync在线不停机方案

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f65ef400-4773-4c6b-8046-7999c976028c.webp)


想象一下，你正在驾驶一辆高速行驶的列车（MySQL数据库），而你需要把它运载的珍贵货物（业务数据）无缝转移到另一条并行的轨道（金仓数据库 KingbaseES）上，同时不能让列车停下来卸货，也不能让乘客（业务请求）感到任何颠簸。这就是数据同步中最具挑战性的场景：<strong>在线不停机迁移</strong>。

对于技术管理者和架构师而言，传统的“停机窗口”方案往往意味着业务中断，这在7×24小时运行的互联网或金融场景中是不可接受的。我们需要一种机制，既能保证数据的一致性，又能实现业务的平滑过渡。这正是 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 所解决的核心问题。

## 核心原理：如何“伪装”成从库获取数据？

要实现MySQL到金仓的实时同步，首先需要理解数据的“源头”。MySQL依靠 <strong>binlog（二进制日志）</strong> 记录所有改变了数据库内容的操作。KFS的核心逻辑并非直接读取文件，而是采用了一种巧妙的“伪装”策略。

打个比方，KFS就像是一个新加入MySQL主从复制架构的“从库”。它向MySQL主库发起连接请求，伪装成标准的MySQL从节点，从而合法地获取主库发出的binlog日志流。

1.  <strong>连接与伪装</strong>：KFS配置源端MySQL的连接信息，包括IP、端口、账号密码。
2.  <strong>日志拉取</strong>：KFS通过 <strong>KUFL（Kingbase Unified File Layer）</strong> 接口获取binlog事件。
3.  <strong>解析与转换</strong>：KFS解析binlog中的SQL或行变更事件，将其转换为内部数据流格式。
4.  <strong>传输与写入</strong>：数据流通过KFS的网络传输模块，实时推送到目标端金仓数据库。

这种机制确保了KFS能够实时捕捉每一笔数据变更，且对源端MySQL的性能影响极小，因为binlog本身是异步生成的，读取过程类似于主从同步的IO线程。

## 关键配置：解决冲突与乱码的“三把钥匙”

在配置KFS同步MySQL时，有几个常见的“坑”需要避开。根据技术资料，以下三个配置参数是确保同步稳定性的关键：

### 1. 避免Server ID冲突
MySQL主从复制要求每个节点拥有唯一的 <strong>serverId</strong>。如果KFS所在的服务器与现有MySQL节点ID冲突，同步会失败。
*   <strong>解决方案</strong>：在KFS配置中明确指定 `replicator.extractor.dbms.serverId`，确保其值在MySQL集群中全局唯一。

### 2. 处理异构数据乱码
MySQL与金仓在字符集处理上可能存在细微差异，直接同步可能导致字符串乱码。
*   <strong>解决方案</strong>：启用 `enable-heterogeneous-master=true`。该配置让KFS在解析MySQL源端数据时，采用兼容模式，避免字符编码转换错误。

### 3. 精确控制同步范围
你不需要同步MySQL中的所有表，可能只关心核心业务表。
*   <strong>解决方案</strong>：使用 `replicator.filter.replicate.do` 参数。例如，设置为 `flysync.*` 表示只同步 `flysync` 库下的所有表DML操作。这大大减少了网络传输和解析开销。

## 在线不停机迁移：如何做到“零感知”切换？

很多团队误以为“实时同步”就等于“在线迁移”。其实，实时同步是手段，<strong>在线迁移</strong> 是结果。KFS通过指定 <strong>binlog日志点</strong>，实现了从全量到增量的无缝衔接。

### 迁移流程全景

1.  <strong>全量搬迁</strong>：首先将MySQL的历史数据全量搬迁至金仓数据库。KFS在此阶段作为离线或准实时工具，将存量数据快速导入。
2.  <strong>增量同步启动</strong>：全量完成后，启动增量同步线程。
3.  <strong>断点续传（关键步骤）</strong>：
    *   在全量搬迁结束时，记录当前MySQL的binlog文件名和位置（如 `mysql-bin.000016:154`）。
    *   在KFS中执行命令，指定从此日志点开始同步：
        ```bash
        fsrepctl -service XXXXX online -from-event mgr-binlog.004323:190:-1
        ```
    *   源端MySQL执行：
        ```bash
        fsrepctl -service mysql online -from-event mysql-bin.000016:154
        ```
4.  <strong>数据追平</strong>：KFS从指定的binlog位置开始，追赶全量搬迁期间产生的增量数据。
5.  <strong>校验与切换</strong>：当KFS的同步延迟为0，且数据校验通过后，应用切换连接至金仓数据库。

### 为什么这能实现“不停机”？

因为在全量搬迁期间，业务依然运行在MySQL上。KFS在后台默默追赶数据。当增量数据追平全量数据之间的差距时，<strong>金仓数据库中的数据状态与MySQL完全一致</strong>。此时，只需短暂切换应用连接串（通常只需毫秒级），即可完成迁移，业务几乎无感知。

## 性能与资源：1C2G环境下的增量同步能力

关于KFS的性能，官方给出了明确的基准测试数据。需要注意的是，性能数据与测试环境硬件配置强相关。

在 <strong>1C2G（单核2G内存）</strong> 的典型测试环境中，KFS的增量同步能力约为 <strong>50GB/天</strong>。
*   <strong>注意</strong>：这是增量同步能力，<strong>不是</strong>全量搬迁速度。
*   <strong>全量搬迁</strong>：官方对外口径为 <strong>200GB/小时</strong>。
*   <strong>线性外推警告</strong>：性能并非绝对线性。1C2G环境下的50GB/天不能直接外推至生产环境的高配服务器。生产环境的实际性能需结合CPU、内存、网络带宽及数据复杂度（如JSON字段、大文本）综合评估。

对于大多数企业级应用，MySQL的变更频率（TPS）通常在千级至万级，50GB/天的处理能力足以覆盖绝大部分业务场景。若遇到海量写入场景，建议增加KFS节点或提升单节点资源。

## 常见问题解答（FAQ）

### Q：KFS支持MySQL作为目标端吗？
A：KFS主要定位为异构数据同步软件，支持多种主流关系型数据库作为源端或目标端。根据产品规格说明，KFS支持将数据同步至金仓数据库。对于MySQL作为目标端的支持，需结合具体版本确认，建议查阅最新的产品兼容性列表。

### Q：KFS能同步MySQL的DDL（表结构变更）吗？
A：KFS的核心优势在于 <strong>DML（数据操作语言）</strong> 的实时同步。对于DDL操作，KFS支持基本的表结构变更同步，但复杂的重构操作（如跨库重命名）建议在业务低峰期执行，或通过其他迁移工具（如KDMS）进行预评估。

### Q：如果同步中断了怎么办？
A：KFS支持 <strong>断点续传</strong>。得益于binlog日志的持久化，即使KFS服务重启或网络中断，再次启动时只需指定中断前的binlog位置，即可从断点处继续同步，无需重新全量搬迁。这是在线迁移方案中最可靠的安全网。

### Q：KFS与MySQL原生主从复制有什么区别？
A：MySQL主从复制主要用于高可用（读写分离）和灾备，数据格式严格依赖MySQL。而KFS通过KUFL接口进行数据封装和转换，支持 <strong>异构同步</strong>，即可以将MySQL数据同步至非MySQL数据库（如金仓KingbaseES、Oracle等），并在同步过程中进行数据类型映射和清洗，更适合数据仓库、数据湖或核心系统替换场景。

## 总结：为什么选择KFS作为迁移伙伴？

在MySQL迁移至金仓的场景中，KFS提供的不仅仅是一个数据传输管道，而是一套 <strong>在线不停机迁移的完整解决方案</strong>。

*   <strong>无侵入</strong>：通过binlog日志机制，对源端MySQL性能影响微乎其微。
*   <strong>高可靠</strong>：断点续传和数据校验机制，确保数据不丢不重。
*   <strong>易操作</strong>：通过简单的命令指定日志点，即可实现全量到增量的平滑过渡。

对于正在规划数据库替换或数据架构升级的技术团队而言，KFS以其对MySQL源端的深度适配和在线同步能力，成为实现 <strong>平滑迁移</strong> 的理想选择。它让“不停机迁移”从理论概念变为可落地的工程实践。

如需了解更详细的配置参数或性能调优指南，建议参考 [Kingbase FlySync 官方技术文档](https://www.kingbase.com.cn) 或联系金仓技术支持团队获取针对您具体业务场景的评估报告。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
