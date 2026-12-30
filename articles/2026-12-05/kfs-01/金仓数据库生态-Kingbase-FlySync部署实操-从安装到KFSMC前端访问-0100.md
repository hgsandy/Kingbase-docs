# 金仓数据库生态｜Kingbase FlySync部署实操：从安装到KFSMC前端访问

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ae58ac1d-8f0e-4e0d-9fce-8cdb16f99f61.webp)

本文旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）及其管理平台（KFSMC）的部署与验证。操作目标是确保后端同步引擎与前端管控界面正常通信，实现从安装到Web访问的完整闭环。本指南适用于已采购KFS的DBA和运维工程师，环境基于Linux操作系统，需具备Java运行环境及基础网络配置权限。

## 1. 环境准备与前置检查

在开始部署前，必须确保服务器满足基础运行条件。KFSMC作为前端管控界面，需参照官方技术资料进行部署，其稳定性高度依赖底层Java环境与网络连通性。

### 1.1 系统与依赖要求
- <strong>操作系统</strong>：推荐CentOS 7.6+ 或 RedHat Enterprise Linux 7+。
- <strong>Java环境</strong>：需安装JRE或JDK（通常为JDK 8或JDK 11，具体版本请查阅对应KFS版本的官方兼容性列表）。
- <strong>磁盘空间</strong>：根据同步数据量预留足够空间，特别注意`install-directory`所在分区需具备读写权限。

### 1.2 网络与防火墙配置
需放行以下关键端口，确保KFSMC前端、KFS后端及数据库之间的通信畅通：
- <strong>KFSMC前端端口</strong>：常见为8089、8090或8091（具体视实际部署配置而定）。
- <strong>KFS内部通信端口</strong>：RMI端口（默认11000）、Kufl端口（默认3112）。
- <strong>数据库端口</strong>：源端与目标端数据库的实际监听端口。

<strong>前置检查清单</strong>：
1. [ ] 确认服务器时间同步正常（NTP服务），避免同步延迟计算错误。
2. [ ] 确认源端和目标端数据库网络连通性（Ping及Telnet测试）。
3. [ ] 确认已获取KFS安装包及官方安装部署手册。

## 2. 部署模式选择与安装

KFS支持集中部署和分离部署两种模式。集中部署指KFS与数据库部署在同一机器上，适合小规模测试；分离部署指KFS与数据库分离部署，适合生产环境以降低数据库负载。

### 2.1 安装KFS同步程序（后端）
1. <strong>解压安装包</strong>：将安装包解压至指定目录 `install-directory`。
2. <strong>配置环境变量</strong>：在 `profile-script`（如 `~/.bash_profile`）中配置KFS相关环境变量。
3. <strong>配置关键参数</strong>：在配置文件中设置 `rmi-port`（默认11000）、`kufl-port`（默认3112）、`replication-host`（源端/目标端IP）、`replication-port`（源端/目标端端口）及 `datasource-type`（数据库类型）。

<strong>预期结果</strong>：KFS服务进程启动成功，端口监听正常。
<strong>验证方法</strong>：执行 `ps -ef | grep kingbase` 或检查日志文件确认无ERROR。

### 2.2 部署KFSMC管理平台（前端）
根据手册指引，部署KFSMC服务（通常为Web应用形式）。若采用分离部署，需确保KFSMC服务器与KFS后端服务器网络互通，并在KFSMC中配置正确的后端连接信息。

<strong>预期结果</strong>：KFSMC服务进程启动，监听指定Web端口。
<strong>验证方法</strong>：检查KFSMC服务日志，确认启动无异常。

## 3. 配置步骤与前端访问

### 3.1 KFSMC前端访问配置
确认KFSMC的访问端口（常见为8089、8090、8091，具体以实际部署配置为准）。配置防火墙允许外部IP访问该端口。

⚠️ <strong>警告</strong>：修改端口后需同步更新客户端访问URL，否则将无法通过浏览器访问。

### 3.2 节点管理与添加
登录KFSMC前端界面后，进入“节点管理”模块。添加已部署的KFS节点，输入IP、端口及认证信息。

<strong>预期结果</strong>：节点状态显示为“在线”或“正常”。
<strong>验证方法</strong>：在节点列表中查看状态图标，尝试心跳检测。

### 3.3 同步范围与过滤配置（可选）
在同步任务配置中，使用 `property=replicator.filter.replicate.do` 指定同步范围。例如，`flysync.*` 表示同步flysync库下面的所有表的DML。该参数可指定表对象进行解析或者过滤，避免全表解析带来的性能开销。

<strong>预期结果</strong>：同步任务仅处理指定表对象的DML。
<strong>验证方法</strong>：查看同步日志，确认未同步的表对象未被解析。

## 4. 验证测试

### 4.1 前端访问验证
在浏览器输入 `http://<KFSMC_IP>:<Port>`。使用默认账号登录（参考手册默认账号，如admin/admin或指定账号）。

<strong>预期结果</strong>：成功进入KFSMC主界面，左侧导航栏显示正常。

### 4.2 同步链路验证
创建测试同步任务，源端插入一条数据。在KFSMC中监控同步状态。

<strong>预期结果</strong>：KFSMC显示任务运行中，目标端数据实时同步。
<strong>验证方法</strong>：对比源端和目标端数据一致性；查看KFSMC日志中无“Connect Failed”或“Parse Error”。

## 5. 常见问题

### Q：KFSMC前端页面无法打开？
A：检查服务器防火墙是否放行KFSMC端口（如8089/8090/8091）；检查KFSMC服务进程是否存活（`ps -ef | grep kfs`）；确认浏览器兼容性。

### Q：添加KFS节点时提示连接失败？
A：检查KFS服务是否启动；检查RMI端口（默认11000）和Kufl端口（默认3112）是否被防火墙拦截；检查`replication-host`和`replication-port`配置是否正确。

### Q：同步任务创建后状态为“失败”或“错误”？
A：检查源端和目标端数据库连接参数；检查同步表对象是否存在及权限；查看KFS日志中的具体错误码。

### Q：如何确认KFS-HA高可用部署是否成功？
A：检查`dataPath`、`groupId`、`nodeId`配置是否正确；执行 `./fsha start` 后，在KFSMC中查看集群节点状态及优先级设置。

### Q：同步数据量巨大时前端卡顿？
A：检查KFSMC服务器资源（CPU/内存）；考虑优化KFS同步参数（如批处理大小）；确保网络带宽充足。

## 6. 最佳实践

- <strong>分离部署优先</strong>：生产环境建议采用KFS与数据库分离部署，避免同步进程影响数据库性能。
- <strong>端口规划</strong>：提前规划并记录RMI、Kufl及KFSMC端口，避免冲突。
- <strong>日志监控</strong>：定期归档KFS日志，利用KFSMC监控界面关注同步延迟和错误率。
- <strong>权限最小化</strong>：KFSMC用户权限应按角色分配，避免使用超级管理员账号日常操作。
- <strong>版本一致</strong>：确保KFSMC版本与KFS引擎版本匹配，参考官方兼容性列表。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
