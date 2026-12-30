# 金仓数据库生态｜Kingbase FlySync 配置 Oracle RAC 源端实操指南

本文旨在指导运维工程师在 <strong>Oracle RAC</strong> 或 <strong>Oracle RAC One Node</strong> 环境下，完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的源端配置与验证。操作目标是通过正确的连接参数与解析模式设置，建立稳定、低延迟的实时数据同步链路。适用环境包括 Linux/Unix 操作系统及 Oracle Database 11g/12c/19c 版本。

<strong>注意</strong>：KFS 版本序列与数据库产品相互独立。Oracle RAC One Node 支持始于 V1R6C4 及以上版本；Oracle RAC 支持示例基于 V001R006C003B20211213 等版本。具体版本兼容性建议向厂商确认。

## 环境准备与前置检查

在开始配置前，必须完成以下前置检查，确保网络、用户及系统环境满足 KFS 运行要求。

1.  <strong>系统依赖检查</strong>
    确认操作系统已安装必要的基础库（如 `libaio` 等）。KFS 作为独立运行的数据同步软件，不承载业务数据存储与查询，需确保运行环境稳定。

2.  <strong>网络与 Hosts 配置</strong>
    在 KFS 服务器及 Oracle 数据库服务器上配置 `/etc/hosts` 文件。
    *   <strong>关键要求</strong>：必须确保 KFS 服务器能正确解析 Oracle RAC 的 <strong>SCAN IP</strong> 以及各个节点的 VIP 和 Private IP。
    *   <strong>预期结果</strong>：执行 `ping <SCAN_IP>` 应能通，且无丢包。

3.  <strong>Oracle 用户与权限准备</strong>
    在 Oracle 数据库服务器上创建专用的同步用户（通常命名为 `flysync`）。
    *   <strong>权限要求</strong>：该用户需具备 CDC（变更数据捕获）所需的系统权限，如 `SELECT ANY DICTIONARY`、`EXECUTE_CATALOG_ROLE` 等。
    *   <strong>⚠️ 警告</strong>：请勿使用 `SYS` 或 `SYSTEM` 等高权限账户进行同步配置，以符合最小权限原则，避免安全风险。

4.  <strong>数据库模式检查</strong>
    确保 Oracle 数据库处于 <strong>ARCHIVELOG</strong> 模式，并开启 <strong>FORCE LOGGING</strong>。这是 KFS 通过 Redo 或 LogMiner 解析变更数据的基础前提。

## 安装部署与 HA 配置

KFS 的安装部署需遵循标准命令行形态。若部署高可用（HA）集群，需特别注意端口与节点 ID 的配置。

### 步骤 1：解压与初始化

在安装用户 `$HOME` 目录下解压 KFS 安装包，并初始化基础配置。

```bash
# 解压安装包至指定目录
tar -zxvf kfs_<version>.tar.gz -C /opt/kingbase/

# 进入安装目录
cd /opt/kingbase/install

# 生成默认配置文件 flysync.ini
# 注意：fspm validate 仅校验 flysync.ini，不带安装包或目录参数
./fspm validate
```

<strong>预期结果</strong>：`fspm validate` 执行后无报错，生成 `flysync.ini` 基础文件。

### 步骤 2：HA 集群端口配置（关键）

若部署 KFS HA 集群，需修改配置文件中的节点 ID 格式。在 HA 部署场景下，<strong>默认端口为 8081</strong>。

*   <strong>配置项</strong>：在 `flysync.ini` 或 HA 包 `conf` 目录下的 `config.properties` 中配置 `nodeId`。
*   <strong>格式示例</strong>：`IP:8081::优先级`
*   <strong>⚠️ 警告</strong>：确保防火墙已开放 <strong>8081</strong> 端口。若端口被占用或未开放，HA 节点将无法启动或无法通信。

<strong>预期结果</strong>：HA 节点服务进程启动，监听 8081 端口，且能通过 `fsrepctl services` 查看到服务状态。

## 源端连接与解析配置

KFS 支持 Oracle RAC 和 Oracle RAC One Node 作为源端。配置核心在于使用 SCAN IP 连接，并选择合适的解析方式。

### 步骤 1：源端连接配置

在 KFS 的源端配置文件中，定义连接信息。<strong>务必使用 SCAN IP</strong> 以确保 RAC 节点故障时的连接重定向能力。

```properties
# 源端基础配置示例
source.type=oracle
# 使用 SCAN IP 连接，而非单个节点 IP
source.jdbc.url=jdbc:oracle:thin:@//<SCAN_IP>:<PORT>/<SERVICE_NAME>
source.user=flysync
source.password=<encrypted_password>
```

*   <strong>Oracle RAC</strong>：直接配置 SCAN IP 即可。
*   <strong>Oracle RAC One Node</strong>：需确保 Oracle 端 `remote_listener` 参数值已设置为 SCAN IP，否则连接可能失败。

### 步骤 2：解析方式选择

根据业务需求选择 Redo 或 LogMiner 解析方式。

1.  <strong>Redo 模式</strong>
    *   <strong>适用场景</strong>：Oracle RAC 和 Oracle RAC One Node 均支持。
    *   <strong>配置</strong>：`source.parsing.mode=redo`
    *   <strong>特点</strong>：性能开销相对较低，依赖 Redo Log 文件。

2.  <strong>LogMiner 模式</strong>
    *   <strong>适用场景</strong>：仅 <strong>Oracle RAC</strong> 支持。Oracle RAC One Node 目前已知仅支持 Redo 方式。
    *   <strong>配置</strong>：`source.parsing.mode=logminer`
    *   <strong>特点</strong>：支持更细粒度的解析，资源消耗略高。
    *   <strong>注意</strong>：具体 LogMiner 参数（如挖掘目录等）需参考对应版本的详细配置手册。若证据未提供具体参数，建议联系技术支持获取最新模板。

<strong>💡 建议</strong>：在 Oracle RAC 环境中，若对解析粒度要求不高，优先选择 Redo 模式以降低数据库端负载；若需捕获 DDL 或更细粒度变更，再考虑 LogMiner 模式。

## 验证测试

配置完成后，需通过以下步骤验证源端连通性及同步链路状态。

### 验证 1：KFS 服务状态检查

执行以下命令检查 KFS 服务是否正常运行，以及 HA 节点状态。

```bash
# 查看服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
*   服务状态显示为 `state: ONLINE`。
*   日志文件 `fsrepsvc.log` 或 `replicator-user.log` 中无报错信息。
*   HA 节点监听端口 8081 处于监听状态。

### 验证 2：源端连通性测试

在 KFS 控制台或通过命令行工具测试与 Oracle 源端的连接。

*   <strong>操作</strong>：尝试读取 Oracle 的 `V$DATABASE` 或 `V$LOG` 视图。
*   <strong>预期结果</strong>：KFS 能成功读取视图信息，证明 `flysync` 用户权限正确且网络通畅。

### 验证 3：同步链路端到端测试

1.  在 Oracle 源端插入一条测试数据。
2.  观察 KFS 监控界面或日志。
3.  在目标端数据库查询该数据。

<strong>预期结果</strong>：
*   KFS 监控界面显示“同步正常”。
*   目标端在秒级内同步插入该数据。
*   日志中 `appliedLastSeqno` 增长，`appliedLatency` 处于正常范围。

## 常见问题 (FAQ)

### Q：在 Oracle RAC 环境中，KFS 源端配置连接字符串时，必须使用 SCAN IP 吗？
A：是的，强烈推荐使用 SCAN IP。这能确保当某个 RAC 节点故障时，KFS 连接能自动重定向到其他存活节点，提高同步链路的可用性。

### Q：KFS 对 Oracle RAC One Node 支持哪种解析模式？
A：根据现有证据，Oracle RAC One Node 仅支持 <strong>Redo</strong> 解析方式。若需使用 LogMiner，请升级至 Oracle RAC 环境或确认版本支持情况。

### Q：配置 KFS HA 集群时，节点 ID 中的端口号默认是多少？
A：在 HA 部署场景下，默认端口为 <strong>8081</strong>。请确保 `nodeId` 格式为 `IP:8081::优先级`，并检查防火墙策略。

### Q：Oracle RAC 源端支持 LogMiner 解析吗？如何配置？
A：支持。配置 `source.parsing.mode=logminer` 即可启用。但具体参数（如挖掘目录、日志文件路径等）需参考对应版本的详细配置手册。若缺乏具体参数证据，建议联系技术支持获取最新模板，避免配置错误。

### Q：部署前需要创建什么用户？
A：需要在 Oracle 数据库侧创建专用用户（如 `flysync`），并赋予 CDC 所需的系统权限，如 `SELECT ANY DICTIONARY` 和 `EXECUTE_CATALOG_ROLE`。请勿使用高权限账户。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
