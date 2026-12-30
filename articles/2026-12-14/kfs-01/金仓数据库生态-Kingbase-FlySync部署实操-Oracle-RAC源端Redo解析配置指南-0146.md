# 金仓数据库生态｜Kingbase FlySync部署实操：Oracle RAC源端Redo解析配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b64c8465-ff48-43be-adc3-9bd39dd4fa68.webp)

本文旨在指导DBA和运维工程师完成<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>对接Oracle RAC源端的部署与配置。适用环境为已采购KFS，源端为Oracle RAC（含RAC OneNode），目标端为KingbaseES（KES）或其他主流关系型数据库。通过本文，您将掌握Oracle RAC环境下的网络连通性配置、KFS源端代理部署及Redo解析模式的配置验证，确保异构数据同步链路稳定运行。

## 操作目标与适用环境

在Oracle RAC高可用架构中，节点切换和ASM存储特性给数据同步带来了挑战。KFS通过<strong>Redo解析</strong>方式，直接解析Redo日志，对源端数据库性能影响极小，且天然支持断点续传，是RAC环境下的首选方案。

<strong>适用环境：</strong>
1.  <strong>源端</strong>：Oracle RAC集群（包括RAC OneNode模式）。
2.  <strong>目标端</strong>：KingbaseES（KES）或其他兼容数据库。
3.  <strong>网络</strong>：KFS Agent服务器需具备访问Oracle RAC所有节点及ASM存储的网络权限。

## 环境准备与前置检查

在正式安装KFS之前，必须完成Oracle源端的网络与参数配置，这是确保RAC节点切换后同步不中断的关键。

1.  <strong>确认归档模式</strong>：确保Oracle数据库已开启归档模式（Archive Mode），这是Redo解析的前提。
2.  <strong>配置Scan IP</strong>：Oracle监听器必须配置Scan IP对外提供服务。连接数据库必须使用Oracle的Scan IP，以确保客户端通过虚拟IP访问集群，实现负载均衡和故障转移。
3.  <strong>配置`remote_listener`参数</strong>：
    *   在Oracle数据库中，需设置`remote_listener`参数，其值应指向Scan IP地址。
    *   <strong>目的</strong>：确保在RAC节点发生故障切换时，KFS仍能通过固定的Scan IP访问到新的活跃节点和ASM存储，无需手动更改连接配置。
    *   <strong>注意</strong>：具体配置语句需参考Oracle官方文档，通常涉及`ALTER SYSTEM`命令，请谨慎在生产环境操作，建议先在测试环境验证。
4.  <strong>权限检查</strong>：确保运行KFS Agent的系统用户拥有读取Oracle Redo日志或访问ASM磁盘组的必要权限。

⚠️ <strong>警告</strong>：修改Oracle数据库参数（如`remote_listener`）属于高危操作，可能影响监听器行为。务必先在非生产环境验证配置生效情况，并确认对业务无负面影响后再实施。

## 安装部署KFS源端Agent

KFS的源端组件（Agent）负责采集源端日志并传输给管控平台。

<strong>步骤1：解压安装包</strong>
在部署KFS Agent的服务器上，解压KFS安装包。

<strong>步骤2：配置Agent连接信息</strong>
在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。针对Oracle RAC源端，需重点配置以下项：
*   指定 `datasource-type` 为 `oracle`。
*   配置 `replication-host` 为Oracle RAC的 <strong>Scan IP</strong>。
*   配置 `replication-port` 为Oracle监听端口。
*   配置 `replication-user` 和 `replication-password` 为具有日志读取权限的同步账号。

<strong>步骤3：安装与启动</strong>
执行 `fspm install` 完成安装。将 `license.dat` 复制到安装目录。启动Agent服务后，通过 `fsrepctl services` 查看状态。

<strong>预期结果</strong>：
Agent服务状态显示为 `state: ONLINE`，且能成功连接至Oracle Scan IP。

## 配置Redo解析同步任务

在KFS管控平台或命令行中配置同步任务，选择<strong>Redo解析</strong>模式以适配RAC环境。

<strong>步骤1：新建同步任务</strong>
在KFS控制台创建新的同步任务，源端类型选择Oracle。

<strong>步骤2：选择解析方式</strong>
在解析方式选项中，明确选择 <strong>Redo解析</strong>。
*   <strong>优势</strong>：Redo解析直接读取Redo日志，无需像Logminer那样在线解析，对源端性能影响更小，且能更好地控制解析位置和速度，便于断点续传。
*   <strong>适用性</strong>：特别适合RAC OneNode等节点会来回切换的场景。

<strong>步骤3：配置过滤与映射</strong>
根据业务需求配置 `property=replicator.filter.replicate.do` 以指定需要同步的表或模式。确保源端与目标端的对象映射正确。

<strong>验证方法</strong>：
在KFS控制台点击“测试连接”，确认无报错，且能成功读取到源端当前的Redo日志位点。

## 验证测试与故障模拟

配置完成后，需进行全面的验证，确保在RAC节点切换场景下同步链路的稳定性。

<strong>验证1：基础连通性与同步测试</strong>
在源端Oracle插入测试数据，观察目标端是否实时同步。
<strong>预期结果</strong>：数据毫秒级同步至目标端，KFS状态显示 `appliedLatency` 正常增长。

<strong>验证2：节点切换模拟（关键）</strong>
模拟Oracle RAC节点故障，观察KFS是否因`remote_listener`配置而自动重连成功。
<strong>预期结果</strong>：节点切换后，KFS通过Scan IP自动连接到新的活跃节点，同步链路未中断，或能在极短时间内自动恢复。

<strong>💡 建议</strong>：在生产环境进行节点切换测试前，务必确认目标端数据一致性，并准备好回滚方案。

## 常见问题

### Q：KFS连接Oracle RAC时提示“无法连接”或“监听错误”，如何处理？
A：首先检查是否使用了Scan IP进行连接；其次检查Oracle的`remote_listener`参数是否已正确配置为Scan IP；最后检查防火墙是否放行了Scan IP对应的端口。

### Q：为什么推荐使用Redo解析而非Logminer？
A：Redo解析直接读取Redo日志，对源端数据库性能影响更小，且天然支持断点续传，特别适合RAC环境。Logminer基于在线日志解析，在RAC高并发场景下可能带来额外的性能开销。

### Q：RAC节点切换后，同步中断怎么办？
A：如果配置了正确的`remote_listener`指向Scan IP，KFS应能通过Scan IP自动重连到新活跃节点。若仍中断，请检查Agent服务器到Scan IP的网络连通性，以及Oracle监听器在切换后的注册状态。

### Q：KFS支持哪些Oracle版本作为RAC源端？
A：具体支持的Oracle版本范围请查阅官方技术资料中的“版本支持矩阵”章节。不同KFS版本对Oracle源端的支持范围可能不同，切勿自行编造版本兼容性，需以官方文档为准。

### Q：ASM存储模式下，KFS如何访问Redo日志？
A：KFS Agent需具备访问ASM磁盘组的权限，或通过RDBMS接口读取。确保Agent服务器能解析ASM实例，并正确配置了ASM相关的连接参数。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
