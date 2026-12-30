# 金仓数据库生态｜Kingbase FlySync命令行工具部署与HA配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a8c29136-9266-4d49-861f-0c027f34a049.webp)

本文旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，通过命令行工具完成KFS的部署、高可用（HA）集群配置及基础功能验证。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，其核心能力在于异构数据源的实时同步与校验。本指南适用于Linux操作系统环境，重点解决“如何不依赖图形界面完成KFS部署与核心功能配置”的问题。操作前请确保Java运行环境就绪，并确认目标端口未被占用。

## 操作目标与环境准备

在执行任何安装或配置操作前，必须明确操作目标与适用环境。本指南的操作目标是<strong>通过命令行完成KFS安装、HA配置及基础功能验证</strong>。适用环境为Linux操作系统，源端与目标端需部署多种主流数据库及数据源（作为数据源或目标库，非KFS本体）。

<strong>前置检查清单</strong>：
1.  <strong>Java环境</strong>：KFS依赖Java运行时，请确保已安装兼容版本的JDK。
2.  <strong>端口占用</strong>：检查管控平台默认端口（如8081等）是否被其他服务占用。具体端口配置需参考实际规划，避免冲突。
3.  <strong>安装包完整性</strong>：确认KFS安装包已下载至服务器，且文件未被损坏。

## KFS命令行安装部署

KFS支持图形界面安装和命令行安装两种模式。在无图形界面的生产服务器环境中，推荐使用命令行模式进行安装。

### 命令行安装模式

执行以下命令进入文本交互安装界面：

```bash
sh setup.sh -i console
```

<strong>预期结果</strong>：终端进入KFS安装向导，提示输入安装路径、JDK路径等配置信息。

<strong>验证方法</strong>：安装完成后，检查安装目录结构是否生成，确认关键脚本（如`fs.sh`）是否存在。

### 关键安装参数说明

`setup.sh` 脚本支持 `-i console` 模式用于命令行安装，也支持 `-i swing` 模式用于图形界面安装。在生产环境中，由于服务器通常无桌面环境，<strong>必须使用 `console` 模式</strong>。安装过程中需根据提示准确输入路径，确保后续服务能正确读取配置文件。

## 服务启停与HA配置

KFS的服务生命周期管理通过命令行脚本实现，高可用（HA）集群配置则需修改特定配置文件。

### 服务启停命令

KFS提供了统一的服务管理脚本，通常位于安装目录下的 `scripts` 文件夹中。

```bash
# 进入脚本目录
cd <安装目录>/scripts

# 启动管控平台
./fs.sh console start

# 启动比对服务
./fs.sh compare start
```

<strong>预期结果</strong>：服务启动后，终端应返回启动成功提示，或通过状态检查命令确认服务处于运行状态。

<strong>验证方法</strong>：执行 `./fs.sh console status` 查看管控平台状态，或检查进程列表中是否存在KFS相关进程。

### HA集群配置步骤

HA集群配置是确保KFS高可用性的关键。需修改 `config.properties` 或 `fsha` 文件来定义节点ID与优先级。

<strong>⚠️ 警告</strong>：修改HA配置后必须重启相关服务才能生效。配置错误可能导致集群无法选举主节点或同步中断。

关键参数 `nodeId` 的格式为 `IP:端口::优先级`。例如：

```properties
# config.properties 示例片段
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
groupId=kfsha_target
dataPath=../data
```

<strong>验证方法</strong>：修改配置并重启服务后，检查服务启动日志，确认HA节点注册状态正常，无报错信息。

## 验证测试

安装与配置完成后，需通过以下步骤验证KFS的功能是否正常。

### 安装成功验证

1.  检查服务进程是否存在：`ps -ef | grep kfs`（具体进程名视版本而定）。
2.  访问管控平台Web界面（若配置了前端）或检查API端口连通性。

### HA高可用验证

模拟主节点故障，观察备节点是否接管。检查 `config.properties` 中优先级配置是否生效，确保在节点数达到半数以上时集群能正常选举。

### 数据校验任务验证

KFS提供命令行工具进行数据一致性校验。

1.  进入校验命令目录：
    ```bash
    cd <安装目录>/console/bin
    ```
2.  执行校验命令：
    ```bash
    ./cmdcompare
    ```
    <strong>注意</strong>：具体校验参数需根据实际业务需求配置，此处仅演示命令入口。

<strong>预期结果</strong>：命令执行后生成校验任务日志及结果报告。

<strong>验证方法</strong>：查看校验任务日志，确认任务状态为完成，且数据差异符合预期。

## 常见问题排查

### Q: KFS命令行安装时，`setup.sh -i console` 和 `setup.sh -i swing` 有什么区别？
A: `console` 为命令行交互模式，适合无图形界面的服务器环境；`swing` 为图形界面模式，适合有桌面环境的开发测试机。生产环境推荐使用 `console` 模式。

### Q: 如何通过命令行重启KFS的管控平台？
A: 进入KFS安装目录下的 `scripts` 文件夹，执行命令 `./fs.sh console stop` 停止服务，再执行 `./fs.sh console start` 启动服务。

### Q: HA配置中的 `nodeId` 格式中，端口号代表什么？
A: 端口号通常代表管控平台的通信端口。在配置HA节点时，需确保该端口在节点间可用且未被其他服务占用。优先级数字越大，通常代表在主节点故障时接管的可能性越高（具体需参考版本文档）。

### Q: 执行 `cmdcompare` 命令时报“command not found”怎么办？
A: 请确认当前工作目录是否正确。该命令通常位于 `console/bin` 目录下，需先执行 `cd <KFS安装目录>/console/bin` 后再执行 `./cmdcompare`（注意可能需要加 `./` 或确保有执行权限）。

### Q: KFS HA集群配置修改后，如何验证配置是否生效？
A: 修改 `config.properties` 或 `fsha` 后，需重启KFS相关服务。验证方法包括：检查服务启动日志中是否有HA节点注册成功的提示；查看管控平台界面（如有）中的集群状态；或通过命令行查询集群节点列表。

## 最佳实践

💡 <strong>建议</strong>：定期备份 `config.properties` 等核心配置文件，以便在配置出错时快速恢复。

💡 <strong>建议</strong>：在生产环境HA部署前，先在测试环境验证故障切换逻辑，确保集群在节点故障时能正确选举主节点。

💡 <strong>建议</strong>：使用日志监控工具实时查看KFS服务日志，及时发现并处理潜在问题，保障数据同步的稳定性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
