# 金仓数据库生态｜Oracle到金仓实时同步：Kingbase FlySync支持RAC与DG架构

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


当核心业务系统运行在 Oracle 数据库上，且随着业务量激增，传统的全量备份或夜间批量同步已无法满足对数据时效性的严苛要求时，架构师们往往面临两难：既要保持 Oracle 生产库的极致稳定，又要让下游的数据仓库、数据湖或新的金仓数据库（KingbaseES）能实时获取最新数据。

在这种场景下，<strong>电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）</strong> 提供了一条低侵入、高可靠的链路。它不仅仅是一个传输管道，更是连接传统关系型数据库与现代数据架构的桥梁。特别是在 Oracle 复杂的部署形态中——无论是单实例、RAC 集群还是 DG 容灾环境，KFS 都能以“旁路”方式实时捕获变更，确保数据在毫秒级内同步至目标端，助力企业实现异构数据源的无缝融合。

## 场景一：高可用 Oracle RAC 集群的实时数据捕获

<strong>场景</strong>：金融或电信级核心系统通常部署在 Oracle RAC（Real Application Clusters）环境中，利用多节点负载均衡和高可用性保障业务连续性。
<strong>问题</strong>：在 RAC 架构下，数据分散在多个节点，且可能使用 ASM（Automatic Storage Management）存储。传统监听端口捕获方式容易引发单点故障或性能瓶颈，且难以追踪跨节点的事务一致性。
<strong>KFS 方案</strong>：KFS 针对 Oracle RAC 架构提供了深度的适配能力。它支持两种核心的解析机制：<strong>Redo 日志解析</strong>和 <strong>LogMiner 解析</strong>。
*   <strong>Redo 方式</strong>：直接解析 Redo 日志流，对源端性能影响极小。由于不依赖数据库内部进程，它在高并发场景下表现稳定。
*   <strong>LogMiner 方式</strong>：基于在线日志解析，由 Oracle 自身的 LogMiner 引擎完成解析工作。

当您的 RAC 环境使用 ASM 存储时，建议将 KFS 与 Oracle 数据库<strong>分离部署</strong>，并优先采用 Redo 方式进行解析，以避免资源争用。若采用 LogMiner 方式，则无需配置复杂的 ASM 相关参数，降低了运维复杂度。

<strong>价值</strong>：通过灵活的解析策略，KFS 确保了在 Oracle RAC 高负载状态下，同步链路不会成为系统的瓶颈。这种非侵入式的捕获方式，意味着生产库的事务响应时间几乎不受影响，实现了业务运行与数据同步的<strong>零干扰共存</strong>。

## 场景二：Oracle 单机与 DG 环境的差异化同步

<strong>场景</strong>：部分边缘业务或容灾节点可能采用 Oracle 单机或 Data Guard (DG) 架构。在 DG 环境中，主库负责写，备库负责读或灾备，但有时需要将备库数据同步至分析系统。
<strong>问题</strong>：在 DG 环境中，如果直接从备库（Standby）进行捕获，可能会面临日志归档延迟或角色切换带来的链路中断风险。此外，单机环境虽然简单，但如何保证在数据库升级或维护期间的数据不丢失也是关键。
<strong>KFS 方案</strong>：
*   <strong>Oracle 单机</strong>：KFS 同样支持基于 Redo 和 LogMiner 两种模式。对于单机环境，配置相对简单，主要关注解析效率与断点续传能力。
*   <strong>Oracle DG 主机</strong>：KFS 明确支持以 <strong>Oracle DG 主机（Primary）</strong> 作为源端进行同步。在配置时，连接 IP 需填写为 DG 主机的 IP 地址。
    *   *注意*：KFS 不支持直接从备机（Standby）进行同步捕获，需确保从主库获取变更数据，以保证数据的实时性和一致性。

<strong>价值</strong>：这种设计确保了数据源的<strong>唯一性与权威性</strong>。通过直接对接主库，避免了因备库角色切换或日志应用滞后导致的数据延迟。同时，KFS 具备断点续传功能，即使在网络抖动或数据库短暂重启后，同步任务也能从断点继续，<strong>确保数据完整性</strong>。

## 场景三：断点续传与高性能解析

<strong>场景</strong>：在长周期的数据同步任务中，网络波动、服务器重启或维护窗口是不可避免的。
<strong>问题</strong>：如果同步任务意外中断，重新启动后是从头全量同步，还是能从断点继续？全量重传不仅消耗带宽，更会导致目标端数据更新延迟，影响下游业务决策。
<strong>KFS 方案</strong>：
1.  <strong>解析位置可控</strong>：无论是 Redo 还是 LogMiner 模式，KFS 都支持精确控制解析位置和速度。
2.  <strong>断点续传机制</strong>：KFS 内置了断点续传能力。当同步任务中断后，系统会自动记录当前已捕获的日志序列号（LSN）或 SCN。任务恢复时，直接从该位点继续捕获，无需重新扫描历史数据。

<strong>价值</strong>：这一机制极大地提升了数据同步的<strong>鲁棒性</strong>。对于拥有海量历史数据的场景，断点续传将恢复时间从小时级缩短至分钟级，显著降低了运维成本和对生产环境的冲击。

## 部署建议与注意事项

为了确保 Oracle 到金仓的实时同步达到最佳效果，以下部署细节至关重要：

1.  <strong>资源隔离</strong>：在 Oracle RAC 且使用 ASM 的场景下，务必将 KFS 进程与 Oracle 数据库进程<strong>分离部署</strong>。这可以避免同步任务在解析大量日志时占用过多的 CPU 或 I/O 资源，从而保障核心业务的稳定性。
2.  <strong>端口配置</strong>：KFS 的管理控制台（Console）默认 HTTP 端口为 <strong>8089</strong>，HTTPS 端口为 <strong>8088</strong>；Manager 默认 HTTP 端口为 <strong>8090</strong>。请确保防火墙已放行这些端口，避免连接失败。
3.  <strong>版本兼容性</strong>：KFS 支持多种主流 Oracle 版本。源端 Oracle 数据库需开启归档日志（Archive Log）模式，并开启补充日志（Supplemental Log），以支持 Redo 和 LogMiner 的解析需求。
4.  <strong>目标端适配</strong>：KFS 将捕获的变更数据转换为通用格式或金仓原生格式，写入目标库。金仓数据库（KingbaseES）在异构数据兼容性方面表现优异，能自动处理大部分数据类型映射，减少应用层改造工作量。

### 关键能力总结

| 特性 | 描述 | 适用场景 |
| :--- | :--- | :--- |
| <strong>解析模式</strong> | Redo / LogMiner | Redo 适合高吞吐、低侵入；LogMiner 适合配置简化场景 |
| <strong>架构支持</strong> | Oracle 单机、RAC、DG 主机 | RAC 需分离部署；DG 仅支持主库 |
| <strong>可靠性</strong> | 断点续传、解析位置可控 | 应对网络波动、计划内维护 |
| <strong>性能影响</strong> | 低侵入、旁路捕获 | 对生产库 TPS/QPS 影响极小 |

### 常见问题解答 (FAQ)

### Q：KFS 支持从 Oracle DG 备库（Standby）进行实时同步吗？
A：不支持。KFS 目前仅支持以 Oracle DG 主机（Primary）作为源端进行同步。这是因为备库的数据可能因日志应用滞后而存在延迟，且角色切换可能导致同步链路不稳定。建议直接从主库捕获数据以确保实时性。

### Q：在 Oracle RAC 环境中，应该选择 Redo 还是 LogMiner 解析方式？
A：这取决于您的存储架构和运维偏好。如果 RAC 使用 ASM 存储，建议<strong>分离部署</strong> KFS 并优先使用 <strong>Redo 方式</strong>，以获得更高的解析效率和更低的源端干扰。如果希望简化配置，不想处理 ASM 相关参数，可以选择 LogMiner 方式，它不需要配置 ASM 参数，但需注意其对数据库内部进程的轻微依赖。

### Q：KFS 的断点续传功能在什么情况下生效？
A：当同步任务因网络中断、服务器重启、KFS 进程异常退出或手动暂停而中断时，断点续传功能生效。重启后，KFS 会自动从上次记录的日志位点（LSN/SCN）继续捕获，无需全量重传。这保证了数据的一致性，并大幅缩短了恢复时间。

### Q：同步过程中，Oracle 的大对象（如 CLOB, BLOB）支持情况如何？
A：KFS 能够识别并同步 Oracle 中的多种数据类型，包括大对象类型。具体转换规则和性能表现可能因数据大小和网络带宽而异。对于超大文件，建议评估网络带宽和磁盘 I/O 能力。

### Q：KFS 默认的管理端口是多少？如何修改？
A：KFS Console 默认 HTTP 端口为 <strong>8089</strong>，HTTPS 为 <strong>8088</strong>；Manager 默认 HTTP 端口为 <strong>8090</strong>。这些端口是默认配置，您可以根据实际环境的安全策略进行修改。请确保修改后的端口在防火墙中开放，并在配置文件中正确引用。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
