# 金仓数据库生态｜Oracle Redo日志解析机制与Kingbase FlySync部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在大型金融机构或核心业务系统的数据库升级场景中，源端通常运行着多年的 Oracle 数据库，而目标端则迁移至金仓数据库 KingbaseES。任务的核心挑战在于如何将海量业务数据从 Oracle “搬运”到 KingbaseES，同时确保业务几乎不停机。

传统的同步方式往往通过扫描全表或监听数据库内部 SQL 语句（如 LogMiner 方式），这不仅会拖慢源库速度，还可能导致业务中断。<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 提供了一套成熟的 Oracle Redo 日志解析机制，通过旁路读取物理日志文件，让数据同步变得高效且对源端性能影响极小。

## 什么是 Redo 日志解析？

要理解 KFS 的工作原理，首先需要明确“Redo 日志”的概念。

Oracle 数据库中的 <strong>Redo Log（重做日志）</strong> 记录了数据库所有物理变更的细节。每一笔存款、取款或转账操作，在反映到最终账户余额之前，都会先在“操作日志本”上记录一笔流水。

<strong>Redo 日志解析，就是 KFS 通过直接读取并解析这份“操作日志本”，提取出数据变更指令的过程。</strong>

与传统的“监听数据库内部 SQL 语句”不同，Redo 解析方式直接作用于更底层的物理日志文件。KFS 像一位外部的审计员，在旁路读取这些日志文件，而不需要侵入 Oracle 数据库的内部运行线程。这种机制带来了两个核心优势：
1.  <strong>低性能影响</strong>：不占用数据库主线程，对源端 Oracle 的性能冲击极小。
2.  <strong>高可靠性</strong>：日志文件是持久化存储的，即使同步中断，KFS 也能从上次断点继续读取，实现<strong>断点续传</strong>。

## KFS 的两种 Oracle 解析路径

根据官方技术资料，KFS 针对 Oracle 源端提供了两种主要的解析路径：Redo 方式和 LogMiner 方式。理解它们的区别是选型的关键。

### 1. Redo 方式：旁路解析，轻量高效

这是 KFS 在 Oracle 场景下推荐的高性能路径。

<strong>Redo 方式的核心逻辑是：直接解析 redo 日志文件。</strong>

在这种模式下，KFS 的解析进程独立于 Oracle 数据库运行。它直接读取 Oracle 生成的归档日志或在线日志文件。由于避开了数据库内核的复杂逻辑，这种方式具有以下显著特点：

*   <strong>解析效率高</strong>：直接处理二进制日志格式，减少了中间转换开销。
*   <strong>可控性强</strong>：KFS 允许用户控制解析的位置和速度，避免突发流量打垮源库。
*   <strong>便于断点续传</strong>：日志文件是按顺序生成的，KFS 可以精准定位到上次读取的日志序列号，断点恢复极其稳定。

<strong>但是，这种“旁路读取”对部署架构有特定要求。</strong> 因为 Redo 日志通常存储在 Oracle 服务器的本地磁盘或 ASM 存储中，KFS 的解析进程必须能够访问这些文件。

### 2. LogMiner 方式：库内解析，灵活兼容

LogMiner 是 Oracle 自带的一个工具，用于分析数据库日志。

<strong>LogMiner 方式的核心逻辑是：基于解析在线日志，由 LogMiner 在数据库内部做日志解析。</strong>

在这种模式下，KFS 通过 Oracle 的 LogMiner 接口获取变更数据。它更像是一个“内部顾问”，通过数据库提供的 API 接口来获取信息。

*   <strong>部署灵活</strong>：由于是通过数据库接口获取数据，对源端服务器的文件路径依赖较小，适合某些特殊的隔离环境。
*   <strong>资源占用较高</strong>：因为涉及数据库内部操作，会消耗一定的 CPU 和内存资源。

## 部署模式：分离 vs 集中

理解了解析原理，我们来看看在实际落地时，KFS 如何与 Oracle 源端进行部署搭配。这是很多架构师容易混淆的地方。

KFS 支持<strong>分离部署</strong>和<strong>集中部署</strong>两种模式：

*   <strong>分离部署</strong>：KFS 解析进程运行在与 Oracle 源端不同的物理机器上。
*   <strong>集中部署</strong>：KFS 解析进程运行在与 Oracle 源端相同的物理机器上。

这里有一个关键的技术约束：<strong>若采用 Redo 方式进行数据同步，通常需要采用集中部署的方式。</strong>

为什么？因为 Redo 解析需要直接读取本地的 redo 日志文件。如果 KFS 和 Oracle 不在同一台机器上，通过网络远程读取大量的二进制日志文件，效率极低且存在权限和安全风险。因此，<strong>Redo 方式默认建议集中部署</strong>，即 KFS 的解析模块安装在 Oracle 服务器本地。

<strong>例外情况：Oracle RAC 环境</strong>

在 Oracle RAC（实时应用集群）环境下，情况变得复杂。RAC 使用 ASM（自动存储管理）来存储数据文件和日志文件。

*   在 RAC 场景下，由于 ASM 的特殊性，即使使用 Redo 方式，也可以实现<strong>分离部署</strong>。
*   这是因为 RAC 环境下的 ASM 实例提供了统一的访问接口，使得跨机器访问日志成为可能。
*   尽管 RAC 允许分离部署，但官方一般仍建议使用 Redo 方式解析，以获得更好的性能表现。

## 支持的环境与版本

KFS 的 Oracle 解析能力覆盖了广泛的部署形态。

根据技术资料，KFS 支持基于以下 Oracle 源端的数据同步：
*   Oracle 单机（Single Instance）
*   Oracle RAC
*   Oracle RAC One Node
*   Oracle DG（Data Guard）主机
*   Oracle ADG（Active Data Guard）主机

这意味着，无论你的 Oracle 是单点运行，还是高可用集群，亦或是容灾架构，KFS 都能提供一致的解析体验。

关于 Oracle 的具体版本号，只要 Oracle 版本支持标准的 Redo 日志格式和 LogMiner 接口，KFS 即可支持。

## 性能与资源消耗：客观评估

在数据同步项目中，性能指标是客户最关心的。

<strong>增量同步能力</strong>

根据测试数据，在 1 核 2G 的 KFS 解析进程中，一天可以处理约 50G 的增量数据。

<strong>请注意，这是增量同步的能力指标，而非全量搬迁指标。</strong> 全量搬迁的对外口径通常为 200G/小时。

<strong>资源消耗量化</strong>

关于 Redo 解析对源端 Oracle 的具体资源消耗（CPU、内存、IO），技术资料未提供精确的量化数据（如“CPU 占用低于 5%”）。

<strong>因此，我们无法给出绝对的百分比承诺。</strong> 实际消耗取决于 Oracle 源端的日志生成频率（即业务交易量）。对于高并发交易场景，日志生成量大，解析进程的资源占用会相应增加。

<strong>建议：</strong> 在生产环境部署前，务必进行小规模的压力测试，监控源端 Oracle 的日志文件大小增长速度和解析进程的资源占用情况，以制定合适的扩容计划。

## 总结：如何选择？

面对 Oracle 到 KingbaseES 的同步需求，KFS 提供了成熟且灵活的解决方案。

| 特性 | Redo 方式 | LogMiner 方式 |
| :--- | :--- | :--- |
| <strong>解析原理</strong> | 直接解析本地 redo 日志文件 | 通过 LogMiner 接口解析在线日志 |
| <strong>性能影响</strong> | 极小（旁路读取） | 中等（占用数据库资源） |
| <strong>部署建议</strong> | <strong>集中部署</strong>（RAC 除外） | 分离/集中均可 |
| <strong>断点续传</strong> | 支持，基于日志序列号 | 支持，基于 SCN 号 |
| <strong>适用场景</strong> | 高性能、大规模同步首选 | 特殊隔离环境或 RAC 分离部署 |

对于大多数追求高性能、低侵入性的 Oracle 迁移或同步项目，<strong>KFS 的 Redo 解析方式是更优的选择</strong>。它让数据同步变得透明、高效且可靠，真正实现了“静默”的数据流转。

无论是单机还是 RAC 集群，KFS 都能通过适配不同的部署模式，满足复杂的现网架构需求。对于技术管理者而言，选择 KFS 意味着选择了一种<strong>经过验证的、对源端业务干扰最小的数据集成方案</strong>。

在实际落地时，建议优先评估源端 Oracle 的日志存储路径和权限，确定采用集中部署的 Redo 方式，并预留足够的磁盘空间以应对日志生成高峰。通过合理的架构设计，KFS 将成为你数据现代化之旅中坚实可靠的桥梁。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
