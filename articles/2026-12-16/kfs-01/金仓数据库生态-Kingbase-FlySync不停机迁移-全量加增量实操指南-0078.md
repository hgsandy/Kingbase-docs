# 金仓数据库生态｜Kingbase FlySync不停机迁移：全量加增量实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/419ade9a-e8be-4a22-bddb-54e30d2d4147.webp)

本文档旨在为运维工程师提供一套基于电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的<strong>不停机迁移实操指南</strong>。本指南适用于异构数据源（多种主流关系型数据库、开源数据库、云数据库及消息队列）向金仓数据库迁移的场景，通过“存量数据全量搬迁 + 增量数据实时同步”的组合策略，确保业务系统在迁移过程中无需停机，实现数据零丢失与平滑过渡。

## 1. 操作目标与适用环境

### 1.1 迁移场景定义
本方案的核心目标是实现源数据库到目标数据库的业务零感知迁移。
- <strong>适用环境</strong>：异构数据源（多种主流关系型数据库、开源数据库、云数据库及消息队列）至金仓数据库。
- <strong>核心逻辑</strong>：利用KDTS工具（或Kingbase FlySync Loader）进行存量数据的快照式搬迁；利用KFS引擎基于物理日志解析技术，实时捕获并同步搬迁期间产生的增量数据。
- <strong>关键能力</strong>：支持DDL操作、丰富数据类型、断点续传、数据一致性比对与修复。

### 1.2 预期结果
- 业务系统无需停机，迁移过程对前端应用透明。
- 源端全量数据完整迁移至目标端，且迁移期间的增量数据实时同步，无丢失。
- 迁移结束后，源端与目标端数据完全一致，支持一键切换。

## 2. 环境准备与前置检查

在开始部署前，请确保满足以下基础条件：

1.  <strong>网络连通性</strong>：源库、目标库与KFS服务器之间网络通畅，低延迟。
2.  <strong>日志配置</strong>：源库必须开启归档日志或Redo Log，因为KFS基于物理日志解析技术进行增量同步。
3.  <strong>同步范围规划</strong>：确定需要同步的库和表。KFS支持通过参数指定同步范围，例如使用`flysync.*`表示同步指定库下的所有表DML。
4.  <strong>工具准备</strong>：准备KDTS工具或Kingbase FlySync Loader安装包。
    - <strong>注意</strong>：不同版本或配置场景下，存量迁移工具可能有所差异。部分场景使用KDTS的“指定断点迁移”或“中间库”模式，部分场景使用Kingbase FlySync Loader。请根据实际安装版本选择对应工具，避免混淆。

## 3. KFS 服务端安装与部署

### 3.1 安装 KFS 服务端

1.  <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2.  <strong>配置 flysync.ini</strong>：在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3.  <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验配置文件语法。
4.  <strong>安装服务</strong>：执行 `fspm install` 完成服务注册。
5.  <strong>部署 License</strong>：复制 `license.dat` 到安装目录 `install-directory`。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动核心同步进程。

<strong>预期结果</strong>：KFS服务进程启动，管控平台、服务中心及比对服务端口监听正常。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state: ONLINE`。

### 3.2 可视化管控平台部署

KFS提供统一的可视化管控平台，用于监控同步拓扑、状态及速率。
- <strong>访问地址</strong>：默认HTTP端口为8089。
- <strong>验证方法</strong>：浏览器访问管控平台地址，登录成功并看到监控看板，显示拓扑图及同步状态。

## 4. 配置步骤：全量与增量协同

### 4.1 配置存量数据搬迁（全量）

全量搬迁是迁移的第一步，建议由KDTS工具或KFS Loader执行。

1.  <strong>启动全量任务</strong>：使用KDTS工具配置源库与目标库连接信息，启动全量搬迁任务。
2.  <strong>监控进度</strong>：在管控平台或工具界面观察搬迁进度。
3.  <strong>完成标志</strong>：全量数据迁移完成，系统记录当前日志位点（Checkpoint）。

<strong>预期结果</strong>：源库历史数据完整迁移至目标库，目标库数据量与源库一致。

### 4.2 配置增量数据同步（实时）

全量搬迁完成后，立即启动KFS增量同步任务，捕获搬迁期间产生的增量数据。

1.  <strong>源端配置</strong>：配置日志解析器，指定源库类型及连接信息。
2.  <strong>目标端配置</strong>：配置Replicator进程，指向目标库。
3.  <strong>同步范围过滤</strong>：
    - 在配置文件中设置 `property=replicator.filter.replicate.do=flysync.*`。
svc-extractor-filters=replicate
    - 该参数控制同步范围，仅同步指定库下的表DML，避免同步无关数据。
4.  <strong>启动同步</strong>：执行启动命令，开始解析源库日志并实时同步。

<strong>预期结果</strong>：目标库实时接收源库的增量变更，同步延迟保持在秒级或毫秒级（具体取决于网络与数据量）。

<strong>验证方法</strong>：
在源库执行少量DML操作（增删改），观察目标库是否实时出现相同变化。检查管控平台同步速率指标，确认数据已应用。

## 5. 容错机制与一致性验证

### 5.1 断点续传与故障恢复

KFS具备高容错能力，支持断点续传。

1.  <strong>模拟故障</strong>：模拟网络中断或KFS进程重启。
2.  <strong>恢复操作</strong>：网络恢复或进程重启后，KFS会自动从断点位置继续同步。
3.  <strong>验证方法</strong>：检查同步任务状态，确认 `state: ONLINE` 且 `appliedLastSeqno` 持续增长，无需重新全量搬迁。

### 5.2 数据一致性比对与修复

迁移完成后，需验证源端与目标端数据完全一致。

1.  <strong>触发比对</strong>：在管控平台或命令行触发数据一致性比对任务。
2.  <strong>自动校验</strong>：KFS自动扫描源端与目标端数据差异。
3.  <strong>修复差异</strong>：若发现不一致，KFS提供自动修复手段，确保最终一致性。

<strong>预期结果</strong>：比对任务完成，无差异或差异已修复，确认迁移数据完整准确。

## 6. 常见问题 (FAQ)

### Q：全量搬迁时，业务产生的增量数据会丢失吗？
A：不会。KFS机制是先全量搬迁，随后解析日志捕获搬迁期间产生的增量数据并同步，确保数据无丢失。

### Q：迁移过程中如果网络中断，如何恢复？
A：KFS支持断点续传。网络恢复后，同步任务会自动从断点位置继续执行，无需重新全量搬迁。

### Q：如何只同步部分表或库，而不影响其他数据？
A：通过配置 `replicator.filter.replicate.do` 参数指定同步范围，例如 `flysync.*`。

### Q：迁移完成后，如何确认源端和目标端数据完全一致？
A：KFS提供数据一致性比对和修复功能。迁移结束后可触发自动校验，系统会提供修复手段以确保最终一致性。

### Q：KDTS 和 KFS Loader 有什么区别？我该用哪个？
A：两者均用于存量数据迁移，但适用于不同版本或配置场景。KDTS常用于“指定断点”或“中间库”模式；KFS Loader用于特定版本配置。请根据您安装的KFS版本文档选择对应工具。

## 7. 最佳实践

- <strong>版本适配</strong>：务必确认KDTS/KFS Loader与KFS主程序版本匹配，避免因工具差异导致迁移失败。
- <strong>范围最小化</strong>：在配置增量同步时，仅指定必要的 `replicator.filter.replicate.do` 范围，减少不必要的日志解析开销。
- <strong>监控先行</strong>：利用可视化管控平台实时监控同步拓扑和速率，发现延迟过高时及时排查网络或日志解析瓶颈。
- <strong>一致性后置校验</strong>：在业务切换前，务必执行一次完整的数据一致性比对，利用KFS的自动修复功能处理潜在差异。

💡 <strong>建议</strong>：在生产环境执行迁移前，建议在测试环境完整演练一次“全量+增量+切换”流程，熟悉管控平台操作及故障恢复步骤，以降低生产风险。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
