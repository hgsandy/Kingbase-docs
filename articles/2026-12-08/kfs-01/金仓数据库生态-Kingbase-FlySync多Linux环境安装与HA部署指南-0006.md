# 金仓数据库生态｜Kingbase FlySync多Linux环境安装与HA部署指南

本文旨在为运维工程师提供<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>在多种 Linux 发行版上的标准化安装与高可用（HA）部署指南。KFS 作为独立的数据同步工具，与 KingbaseES 数据库互补运行，不承载业务数据存储。本指南涵盖从环境兼容性检查、核心端口配置到 HA 集群搭建的全流程操作，确保用户能够根据实际环境快速完成部署并验证链路连通性。

## 1. 操作目标与环境准备

### 1.1 适用场景与目标
本次部署的目标是构建一个稳定、高可用的数据同步链路。KFS 支持广泛的国产及主流 Linux 发行版，适用于需要跨异构数据源进行实时同步的场景。操作前请确认目标服务器已具备基础网络连通性，并预留足够的磁盘空间用于日志存储与数据缓冲。

### 1.2 系统与环境兼容性检查清单
在开始安装前，请务必核对操作系统与源端数据库版本是否在支持列表中。<strong>兼容性是部署成功的前提</strong>，若环境不在支持范围内，可能导致同步异常或性能瓶颈。

*   <strong>Linux 发行版支持列表</strong>：
    KFS 支持在 64 位架构的多种发行版上部署，包括但不限于：
    *   CentOS 6.X、CentOS 7.X
    *   银河麒麟 Kylin 4.0、湖南麒麟 3.x
    *   统信 UOS 20
    *   普华 5.0、凝思 6.0
    *   中科方德 OS（海光 CPU 环境）
*   <strong>源端数据库支持</strong>：
    若源端为异构数据库，KFS 明确支持以下版本：
    *   DB2：V9.X、V10.X、V11.X
    *   SQL Server：2008、2014、2016、2017

请根据实际环境选择对应的安装包，并确认源端数据库已开启必要的日志记录模式以支持同步。

## 2. 安装部署步骤

### 2.1 前置依赖与目录规划
KFS 的安装依赖于标准的 Linux 运行环境。建议以非 root 用户（如 `kfs` 或 `deploy`）进行安装，以避免权限冲突。

1.  <strong>创建安装目录</strong>：规划统一的安装路径，例如 `/opt/kfs/install`。
2.  <strong>解压安装包</strong>：将 KFS 安装包解压至目标目录。
3.  <strong>配置文件生成</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置载体，所有服务参数均在此定义。

### 2.2 执行安装命令与预期结果
KFS 使用内置的 `fspm` 工具进行服务管理。请严格按照以下顺序执行命令，确保每一步的预期结果均得到满足。

<strong>步骤 1：校验配置文件</strong>
```bash
# 进入安装目录
cd /opt/kfs/install

# 执行校验，检查 flysync.ini 语法及参数合法性
./fspm validate
```
*   <strong>预期结果</strong>：若无错误，命令应返回成功提示；若存在配置错误，请根据报错信息修正 `flysync.ini`。

<strong>步骤 2：安装服务</strong>
```bash
# 执行安装，将服务注册到系统
./fspm install
```
*   <strong>预期结果</strong>：服务安装脚本执行完毕，系统环境变量及 profile 脚本已更新。

<strong>步骤 3：部署 License</strong>
```bash
# 将获取的 license.dat 文件复制到安装目录
cp /path/to/license.dat /opt/kfs/install/
```
*   <strong>预期结果</strong>：License 文件存在于安装根目录，确保同步服务可正常授权启动。

### 2.3 关键端口配置验证
KFS 的核心通信依赖于 RMI 和 Kufl 端口。正确配置这些端口是链路连通的基础。

*   <strong>RMI 端口</strong>：默认值为 <strong>11000</strong>。用于服务间的远程调用与状态同步。
*   <strong>Kufl 端口</strong>：默认值为 <strong>3112</strong>。用于捕获源端数据库日志。

<strong>验证方法</strong>：
安装完成后，检查端口监听状态。执行 `netstat -tlnp | grep 11000` 和 `netstat -tlnp | grep 3112`，应看到端口处于 `LISTEN` 状态。若端口被占用，需在 `flysync.ini` 中修改对应端口并重启服务。

## 3. 配置步骤：同步范围与 HA 部署

### 3.1 同步范围过滤配置
KFS 默认会解析所有表对象的 DML 语句。若只需同步特定库或表，必须配置过滤规则。<strong>配置不当会导致不必要的网络带宽消耗或目标库性能压力</strong>。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.2 HA 集群节点配置
为实现高可用，需配置 HA 集群。HA 部署至少需要 <strong>2 台物理机器</strong> 加 <strong>1 个虚拟节点</strong>（仅参与仲裁，不承载同步）。

<strong>关键配置项说明</strong>：
*   <strong>nodeId 格式</strong>：`IP:PORT::PRIORITY`。例如 `DB_HOST:8081::100`。
    *   `IP`：当前机器 IP。
    *   `PORT`：HA 服务端口（示例中为 8081，非默认 HTTP 端口）。
    *   `PRIORITY`：优先级编号，数字越大优先级越高。
*   <strong>虚拟节点</strong>：若需配置不参与选主的仲裁节点，端口可写为 `-1`，如 `DB_HOST:-1::0`。

<strong>HA 配置文件 `config.properties` 示例</strong>：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
*   <strong>注意</strong>：`nodeLists` 必须列出同一集群的全部节点，源端与目标端的集群列表不得混列。

<strong>⚠️ 警告</strong>：HA 切换依赖于半数以上节点在线。若在线节点不足半数，系统将不会进行主备切换，请确保集群节点数量配置正确。

## 4. 验证测试

### 4.1 服务进程与端口监听检查
安装并配置完成后，需启动服务并验证状态。

<strong>步骤 1：启动服务</strong>
```bash
# 启动 replicator 服务
./replicator start
```

<strong>步骤 2：检查服务状态</strong>
```bash
# 查看服务状态，确认 state 为 ONLINE
./fsrepctl services
```
*   <strong>预期结果</strong>：
    *   服务状态显示 `state: ONLINE`。
    *   日志文件 `fsrepsvc.log`、`failure_record_file.log` 中无 ERROR 级别报错。
    *   若需等待服务完全就绪，可使用 `./fsrepctl wait -state ONLINE -limit 60` 命令等待最多 60 秒。

### 4.2 基础同步链路连通性验证
1.  <strong>源端操作</strong>：在源端数据库中插入一条测试数据。
2.  <strong>目标端观察</strong>：观察目标端数据库是否在规定延迟内出现该数据。
3.  <strong>日志检查</strong>：查看 `replicator-user.log`，确认 `appliedLastSeqno` 持续增长，且 `appliedLatency` 在合理范围内。

<strong>验证方法</strong>：若源端插入数据后，目标端在 10 秒内同步成功，且日志中无过滤或解析错误，则链路验证通过。

## 5. 常见问题 (FAQ)

### Q：KFS 支持哪些 Linux 操作系统和数据库版本？
A：支持 CentOS 6/7, Kylin 4.0, 普华 5.0, UOS 20, 凝思 6.0, 湖南麒麟 3.x, 中科方德等 64 位发行版。源端支持 DB2 (V9-V11) 和 SQL Server (2008-2017)。具体版本请以官方最新文档为准。

### Q：KFS 默认的 RMI 和 Kufl 端口是多少？可以修改吗？
A：默认 RMI 端口为 11000，Kufl 端口为 3112。用户可在 `flysync.ini` 配置文件中自行定义这些端口号，修改后需重启服务生效。

### Q：在 HA 部署中，`nodeId` 应该如何配置？
A：格式为 `IP:PORT::PRIORITY`。例如 `DB_HOST:8081::100`。其中 IP 为当前机器 IP，PORT 为服务端口，PRIORITY 为优先级编号。虚拟节点端口可设为 -1。

### Q：如何限制 KFS 只同步特定数据库下的表？
A：使用配置参数 `property=replicator.filter.replicate.do`。例如设置为 `flysync.*` 表示仅同步 flysync 库下的所有表。默认情况下会解析所有表对象的 DML。

### Q：安装完成后，如何验证服务是否启动成功？
A：检查关键端口（如 11000, 3112）是否处于 LISTEN 状态。查看 KFS 安装目录下的日志文件，确认无 ERROR 级别启动报错，且服务进程状态为 `state: ONLINE`。

## 6. 最佳实践

💡 <strong>建议</strong>：在生产环境中，<strong>务必对 RMI 和 Kufl 端口进行防火墙白名单限制</strong>，仅允许受信任的 KFS 节点间通信，防止未授权访问导致的数据同步风险。

💡 <strong>建议</strong>：同步范围配置应遵循<strong>最小权限原则</strong>。初期部署时，建议先配置精确的 `replicator.filter.replicate.do` 规则，避免全量同步带来的性能损耗。随着业务稳定，再逐步调整同步粒度。

💡 <strong>建议</strong>：HA 集群部署时，<strong>确保物理节点间的网络延迟低于 10ms</strong>，并定期监控 `appliedLatency`。若延迟持续升高，需检查网络带宽或源端数据库日志生成速度。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
