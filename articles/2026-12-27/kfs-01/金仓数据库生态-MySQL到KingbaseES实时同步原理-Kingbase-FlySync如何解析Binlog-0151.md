# 金仓数据库生态｜MySQL到KingbaseES实时同步原理：Kingbase FlySync如何解析Binlog

想象一下，你正在运营一家繁忙的连锁超市。MySQL 就像是后厨的“实时订单录入系统”，每一笔交易瞬间发生；而 KingbaseES（KES）则是前厅的“总账与报表系统”，需要汇总数据供管理层决策。如果每次交易都要等超市关门后再手动录入报表，不仅效率低下，数据还会严重滞后。

<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 扮演的角色，就像是一位不知疲倦的“数据搬运工”。它站在后厨（MySQL）和前厅（KES）之间，实时捕捉每一笔订单的变化，并瞬间传递到总账系统中。这种“实时同步”能力，确保了你的总账永远是最新的，而不用打断后厨的正常炒菜（业务运行）。

### 核心原理：伪装成“学徒”读取日志

要理解 KFS 如何工作，我们需要先聊聊 MySQL 的 <strong>binlog（二进制日志）</strong>。

打个比方，MySQL 数据库就像一位记忆力超群但只记得“结果”的厨师。他炒完菜（执行完 SQL 语句）后，会在一张长长的清单（binlog）上记录下：“10:05，加了盐；10:06，加了糖”。这张清单是 MySQL 原生生成的，用于数据恢复和主从复制。

KFS 的原理，就是<strong>伪装成 MySQL 的一个新来的“学徒”（从机）</strong>。

1.  <strong>建立连接</strong>：KFS 向 MySQL 发起连接，告诉 MySQL：“我是你的新徒弟，我想学习你的炒菜过程。”
2.  <strong>获取日志</strong>：MySQL 很高兴，于是把那张“炒菜清单”（binlog）发给 KFS。
3.  <strong>解析事件</strong>：KFS 仔细研读清单，把“加盐”、“加糖”这些动作（即数据库的写操作事件）提取出来。
4.  <strong>转换投递</strong>：KFS 将这些动作翻译成 KES 听得懂的语言（DBMS 数据流），并通过高速通道（KUFL）投递到 KES。

这种方式被称为<strong>基于日志的增量同步</strong>。因为它只记录“变化”的部分，而不是把整个仓库搬过去，所以<strong>对线上业务系统的性能影响极小</strong>，几乎无感。

### 支持范围与版本兼容性

在实际落地中，企业使用的 MySQL 版本可能参差不齐。KFS 提供了广泛的兼容性支持，确保无论你的源端是较老的系统还是最新的应用，都能平滑对接。

根据官方技术资料，KFS 支持基于 MySQL 作为源端的数据同步，可支持的 MySQL 版本包括 <strong>5.5、5.7 以及 8.0</strong>。这一覆盖范围满足了绝大多数存量系统的迁移需求。

| 源数据库类型 | 支持版本 | 同步机制 | 目标数据库 |
| :--- | :--- | :--- | :--- |
| MySQL | 5.5, 5.7, 8.0 | Binlog 事件解析 | KingbaseES (KES) |

*注：源端与目标端的具体配置参数需根据实际部署环境调整，上述版本为官方文档明确支持的主流版本。*

### 部署与配置：精准控制同步范围

虽然 KFS 自动化程度很高，但为了确保数据同步的准确性，我们需要在配置文件中明确“从哪里取”、“取哪些”、“送到哪里”。

#### 1. 基础连接配置
在 KFS 的配置文件中，我们需要定义源端（MySQL）和目标端（KES）的基本信息。例如，通过 `[mysql_master]` 服务名指定源端角色，配置 `master` 为源端 IP，`replication-host` 和 `replication-port` 指向目标 KES 数据库。

同时，KFS 通过 <strong>KUFL（Kingbase Unified Fast Link）</strong> 作为中间传输通道。默认情况下，KUFL 的监听端口为 <strong>3112</strong>。这个通道负责在源端和目标端之间高效传输序列化后的数据块（KUFL 文件）。

#### 2. 精准同步：指定库表
在实际场景中，我们通常不需要同步 MySQL 中的所有数据，可能只需要同步特定的业务库或表。

KFS 提供了灵活的过滤机制。通过配置参数 `property=replicator.filter.replicate.do`，你可以精确指定同步范围。
*   例如，设置为 `flysync.*`，表示仅同步 `flysync` 库下的所有表的 DML（数据操作语言，如 INSERT、UPDATE、DELETE）操作。
*   默认情况下，KFS 会解析所有表对象的 DML 语句，通过该参数可以实现<strong>细粒度的对象级同步控制</strong>，避免无效数据占用目标库资源。

#### 3. Binlog 路径与文件模式
KFS 需要知道去哪里找 MySQL 的日志文件。
*   <strong>目录指定</strong>：通过 `property=replicator.extractor.dbms.binlog_dir` 参数指定 binlog 的存储路径（如安装路径下的 relay 目录）。
*   <strong>文件模式</strong>：通过 `property=replicator.extractor.dbms.binlog_file_pattern` 指定文件匹配模式，默认值为 `mysql-bin`。
*   <strong>超时设置</strong>：若日志文件较大或网络波动，可通过 `property=replicator.extractor.dbms.binlogReadTimeout` 设置读取超时时间（如 120 秒），确保同步稳定性。

<strong>关键提示</strong>：如果 MySQL 的 `log-bin` 参数被自定义为非标准前缀（如 `on`），而 KFS 仍默认查找 `mysql-bin` 前缀的文件，会导致 KFS 找不到日志文件而报错。因此，<strong>确保源端 binlog 文件前缀与 KFS 配置一致</strong>是部署成功的关键。

### 同步工作流：从日志到入库

为了理解数据是如何流动的，我们将 KFS 的工作流分为源端和目标端两个部分。这就像是一个高效的物流分拣中心。

#### 源端工作流：捕获与封装
在 MySQL 端，KFS 的工作分为三个阶段：
1.  <strong>binlog-to-q（解析阶段）</strong>：KFS 从 MySQL 日志中抽取增量数据，解析封装为 `DBMSEvent`，并存入内存队列。
2.  <strong>q-to-kufl（持久化阶段）</strong>：将内存中的数据转化为外存文件 <strong>KUFL</strong> 进行持久化存储。这一步保证了即使同步中断，数据也不会丢失，支持<strong>断点续传</strong>。
3.  <strong>kufl-to-q（传输准备）</strong>：将 KUFL 文件读入内存，准备通过网络传输到目标端。

#### 目标端工作流：传输与回放
在 KES 端，工作流同样分为三个阶段：
1.  <strong>remote-to-kufl（传输阶段）</strong>：从源端获取 KUFL 文件并序列化存储到本地。
2.  <strong>kufl-to-q（反序列化）</strong>：将本地 KUFL 反序列化为 `KUFLEvent`，再解析为 `DBMSEvent` 存入内存队列。
3.  <strong>q-to-dbms（入库阶段）</strong>：Applier 组件从内存队列中取出 `DBMSEvent`，将其翻译为 KES 能执行的 SQL 语句，并应用到目标数据库中。

这种<strong>基于日志解析而非 SQL 捕获</strong>的机制，使得 KFS 能够处理复杂的业务逻辑，只要这些逻辑最终反映在 MySQL 的 binlog 中，KFS 就能准确还原。

### 启动与状态监控：确保数据追平

同步任务的启动和状态监控是保证数据一致性的最后一道防线。

#### 启动步骤：从存量到增量
如果这是一个全新的同步任务，或者之前有过中断，启动过程需要严谨：
1.  <strong>源端离线准备</strong>：先启动 KFS 源端到 offline 状态（`replicator start offline`）。
2.  <strong>指定起点</strong>：使用 `online` 命令启动同步，并必须指定 `-from-event` 参数。该参数的值为数据迁移操作步骤中查询到的 binlog 日志文件及其偏移量（Offset）。
    *   *为什么需要偏移量？* 这是为了<strong>增量数据补偿</strong>的关键。它告诉 KFS：“从这张清单的第 X 行开始记录”，确保不会漏掉之前已迁移的存量数据，也不会重复同步。
3.  <strong>目标端启动</strong>：启动目标端 KFS，等待数据追平。

#### 状态监控：如何判断同步完成？
在同步初期，目标端 KES 会快速追赶源端 MySQL 的历史数据。如何知道“追平”了吗？

执行命令 `fsrepctl services` 查看状态：
*   若 `appliedLatency`（应用延迟）为 <strong>0</strong>，且 `role` 为 <strong>master</strong>（源端角色），则说明目标端已追上源端，实时同步通道已建立。
*   若之前 KFS 已运行过，需先执行重置命令 `fsrepctl –service XXX reset -all -y`，清除中间表和 KUFL 文件，确保干净启动。

### 业务影响与注意事项

对于大多数企业而言，<strong>“不影响线上业务”</strong>是同步工具的核心诉求。

KFS 基于数据库增量日志同步，本身对线上业务无影响。但是，如果在部署过程中采用了<strong>主从复制模式</strong>，且利用从库作为中间库迁移存量数据，需要注意：
*   在从库进行全量数据迁移期间，可能需要<strong>临时暂停 MySQL 主从集群的同步</strong>。
*   若业务系统采用了<strong>读写分离</strong>架构，暂停主从同步会导致从库数据滞后，进而影响查询业务获取最新数据。因此，<strong>建议在业务低峰期进行存量迁移操作</strong>，或采用其他不影响主从链路的迁移策略。

### 总结

从 MySQL 到 KingbaseES 的实时同步，并非简单的数据拷贝，而是一场精密的“日志翻译与回放”过程。

<strong>电科金仓异构数据同步软件Kingbase FlySync（KFS）</strong> 通过伪装成 MySQL 从机、解析 binlog 日志、利用 KUFL 高速通道传输，实现了低延迟、高可靠的数据同步。它支持 MySQL 5.5/5.7/8.0 版本，提供灵活的库表级过滤配置，并能通过状态监控确保数据最终一致性。

对于需要构建实时数据仓库、实现读写分离或进行数据库平滑迁移的企业架构师而言，KFS 提供了一个<strong>独立于数据库运行的、非侵入式的</strong>数据集成解决方案。它不承载业务数据存储，仅作为数据流动的“血管”，确保信息在异构系统间实时、准确地流转。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
