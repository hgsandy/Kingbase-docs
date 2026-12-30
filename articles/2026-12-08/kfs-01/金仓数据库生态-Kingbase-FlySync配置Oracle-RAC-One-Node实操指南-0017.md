# 金仓数据库生态｜Kingbase FlySync配置Oracle RAC One Node实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/77f42e57-6417-406f-8b48-5a55cfb4cbfd.webp)

本文旨在指导运维工程师在 <strong>电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 中配置以 Oracle RAC One Node 为源端的数据同步链路。针对 RAC One Node 节点漂移导致 IP 变更的痛点，本指南重点解决如何通过 SCAN IP 连接与 Redo 解析配置，实现 <strong>节点切换不中断</strong> 的高可用同步。

## 1. 操作目标与适用环境

### 1.1 本文目标
本指南的核心目标是建立一条稳定、高效的异构数据同步链路。通过配置 KFS 以 Oracle RAC One Node 作为源端，利用 <strong>Redo 解析方式</strong> 降低对源端数据库的性能干扰，并借助 SCAN IP 机制确保在 RAC 节点切换时同步链路自动跟随，无需人工干预。

### 1.2 适用环境与版本要求
本方案适用于已采购 KFS 企业版的 DBA 和运维工程师。根据兼容性矩阵，<strong>KFS 企业版明确支持 Oracle RAC One Node 作为数据源</strong>（涵盖 10g/11g/12c/19c 等版本）。建议在生产环境中使用较新的企业版版本，以获得对 RAC One Node 场景的最佳兼容性支持。

## 2. 环境准备与前置检查

### 2.1 系统要求与依赖项
确保 KFS 部署服务器与 Oracle 源端、金仓目标端之间的网络连通性。检查操作系统内核参数，确保满足 KFS 运行所需的文件描述符限制及内存配置要求。

### 2.2 网络与主机名配置（Hosts）
在 KFS 安装服务器上，必须配置 `/etc/hosts` 文件，将源端 Oracle 服务器、目标端数据库服务器以及 KFS 各组件节点的 IP 与主机名进行映射。这是避免 DNS 解析延迟或失败导致同步中断的基础步骤。

### 2.3 Oracle 源端关键参数检查
在 Oracle 源端，需确认 `remote_listener` 参数已正确配置为 SCAN IP。此配置确保当 RAC One Node 发生节点漂移时，监听器能自动将服务注册到新的节点，从而保证 KFS 通过 SCAN IP 连接时 <strong>无需更改 IP 即可访问</strong>。

## 3. KFS 安装与基础部署

### 3.1 KFS 服务安装步骤
1. 解压 KFS 安装包至指定目录。
2. 在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. 执行 `fspm validate` 校验配置完整性（整行不带参数）。
4. 执行 `fspm install` 完成服务安装。
5. 将 `license.dat` 复制到安装目录。
6. 启动服务 `replicator start`。

### 3.2 HA 模式节点 ID 配置规范
若 KFS 自身部署为高可用（HA）模式，节点 ID 必须遵循 `IP:PORT::PRIORITY` 格式。例如：`DB_HOST:8081::100`。其中，端口 8081 为示例端口，优先级数字越大表示优先级越高。需确保 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 中列出的集群成员集合完全一致，不得混列源端与目标端节点。

## 4. Oracle RAC One Node 同步配置

### 4.1 创建同步任务源端配置
在 KFS 管控平台创建同步任务时，源端类型选择 Oracle。在连接配置中，<strong>必须使用 Oracle 的 SCAN IP 作为连接地址</strong>，而非具体的节点 VIP 或 Physical IP。这确保了无论 RAC One Node 漂移至哪个物理节点，KFS 的连接地址均保持不变。

### 4.2 核心配置：SCAN IP 与 Remote Listener
在 `flysync.ini` 的源端配置段中，确认 `replication-host` 指向 SCAN IP。同时，需确保 Oracle 源端的 `remote_listener` 参数值已设置为该 SCAN IP。此配置是 <strong>实现节点切换后无需更改 IP 即可访问</strong> 的关键技术保障。

### 4.3 解析方式选择：启用 Redo 解析
在同步任务的解析方式中，<strong>强烈推荐使用 Redo 解析方式</strong>。相比 LogMiner，Redo 解析直接读取 Redo 日志文件，不查询数据字典，对源端 CPU 和 IO 的压力显著降低。此外，Redo 解析支持断点续传，KFS 可控制解析位置和速度，便于在异常恢复后快速追上同步进度。

## 5. 验证测试与高可用演练

### 5.1 基础连通性验证
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态显示为 `state: ONLINE`。检查日志文件 `fsrepsvc.log`，确认无连接拒绝或解析错误。

### 5.2 Redo 解析效率与断点续传验证
观察同步状态中的 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency` 是否保持在合理范围。可通过模拟源端写入大量数据，验证 KFS 的解析效率及断点续传能力。

### 5.3 RAC One Node 节点切换模拟测试
在测试环境中，模拟 RAC One Node 的节点切换操作。观察 KFS 同步链路是否因节点 IP 变更而中断。若配置正确，<strong>KFS 应能自动跟随虚拟 IP 漂移，同步链路保持连续</strong>，无需重启服务或修改配置。

## 6. 常见问题 (FAQ)

### Q：节点切换后同步中断怎么办？
A：首先检查是否使用了 SCAN IP 连接。若已配置但仍中断，请检查 Oracle 监听器状态及 KFS 网络连接。确保 `remote_listener` 参数正确指向 SCAN IP，且防火墙允许 KFS 服务器访问 Oracle 的监听端口。

### Q：Redo 解析对源端性能影响有多大？
A：相比 LogMiner，Redo 解析直接读取日志文件，不查询数据字典，对源端 CPU 和 IO 压力显著降低。它适合生产环境，尤其是高并发场景，能有效避免解析过程对业务查询造成阻塞。

### Q：如何确认 KFS 已正确识别 RAC One Node？
A：通过 KFS 控制台查看源端连接状态，确认连接使用的是 SCAN IP 而非具体节点 VIP/Physical IP。若连接状态稳定且日志中无节点切换相关的错误记录，则表明配置正确。

### Q：端口配置错误导致连接失败如何处理？
A：检查 Oracle 监听端口（默认 1521）及 KFS 服务端口（如示例中的 8081，需根据实际规划确认）是否在防火墙中开放。确保 KFS 服务器能解析 SCAN IP 并访问对应的监听端口。

### Q：历史版本是否支持 RAC One Node？
A：KFS 企业版自 V1R6C4 版本开始支持 RAC One Node 场景。建议升级至最新企业版以获得最佳兼容性。若使用旧版本，需向厂商确认具体版本的支持情况。

## 7. 最佳实践与注意事项

### 7.1 监控与告警建议
建议启用 KFS 的监控功能，重点监控 `appliedLatency` 和同步状态。若发现延迟持续升高或状态变为 `OFFLINE`，应立即排查网络及源端数据库状态。

### 7.2 性能调优建议
在生产环境中，建议根据源端数据库的性能瓶颈，适当调整 KFS 的解析线程数。对于高并发场景，<strong>Redo 解析的高效性</strong> 能显著降低同步延迟，建议结合业务低峰期进行初始全量同步，以减少对生产环境的影响。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
