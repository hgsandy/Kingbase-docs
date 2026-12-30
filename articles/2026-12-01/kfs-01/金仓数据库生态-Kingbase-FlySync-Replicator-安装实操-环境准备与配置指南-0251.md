# 金仓数据库生态｜Kingbase FlySync Replicator 安装实操：环境准备与配置指南

本文旨在指导运维工程师完成<strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>中 Replicator 组件的安装与配置。Replicator 是 KFS 实现实时数据同步的核心组件，负责解析源端日志并生成同步任务。在实际生产环境中，Replicator 的安装并非简单的解压运行，而是需要严格遵循特定的部署架构与配置规范。本文将详细拆解从环境准备、文件部署、参数配置到最终验证的全流程，帮助读者快速搭建稳定可靠的同步链路。

## 1. 操作目标

### 1.1 本文目标
本次实操的核心目标是完成 KFS Replicator 组件的本地部署与基础配置。通过本文的操作，读者将掌握**同机部署**的规范、关键配置文件 `flysync.ini` 中日志代理参数的设置方法，以及 JDBC 驱动的适配技巧。最终实现 Replicator 服务的正常启动，并通过状态检查确认同步链路已就绪。

### 1.2 适用环境
本指南适用于已采购 KFS 的 DBA 和运维工程师。环境需满足 Linux 操作系统基础要求，且 **Replicator 必须与 Client 部署在同一台机器上，使用同一个系统账户**。源端数据库支持多种主流关系型数据库及数据源，目标端支持金仓数据库等异构数据源。

## 2. 环境准备

### 2.1 系统账户要求
KFS 对运行账户有严格限制。Replicator 进程需要读取源端日志文件，因此运行账户必须具备相应的文件读取权限。**建议创建一个专用的系统账户（如 `kfs_user`）来运行 KFS 所有组件**，避免使用 root 用户以降低安全风险。确保该账户拥有 `flysync-replicator` 安装目录的读写权限。

### 2.2 版本一致性检查
版本兼容性是同步稳定性的基石。**Replicator 的版本必须与源端 KFS 版本保持一致**。例如，若源端 KFS 为 C4 版本，Replicator 也必须使用 C4 版本。版本不一致可能导致协议解析错误或同步中断。请在安装前核对安装包版本号，确保源端与目标端组件版本匹配。

### 2.3 前置依赖项检查
虽然 KFS 封装了大部分底层依赖，但仍需确保操作系统具备基本的网络连通性与文件处理能力。具体 JDK 或 Ruby 版本要求需参考对应版本的官方文档，通常需确保系统已安装基础运行环境。若遇到启动失败，首先检查系统日志中是否有依赖库缺失的报错。

## 3. 安装部署

### 3.1 解压与目录结构
将 KFS 安装包上传至服务器指定目录，并使用专用账户进行解压。解压后，目录结构应包含 `flysync-replicator`、`flysync-client` 等核心目录。

```bash
# 示例：解压KFS安装包
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```

解压后，请确认 `flysync-replicator` 目录存在，且包含 `bin`、`lib`、`conf` 等子目录。

### 3.2 部署位置约束
**Replicator 必须与 Client 部署在同一台机器上**。这是 KFS 架构设计的硬性约束，旨在减少网络延迟并简化日志代理的通信配置。严禁将 Replicator 单独部署在与 Client 不同的服务器上，否则会导致日志代理连接失败，同步任务无法启动。

### 3.3 验证部署位置
部署完成后，检查目录权限。运行账户应拥有 `flysync-replicator` 目录的完全控制权。

```bash
# 检查目录所有者
ls -l /opt/kfs/
```

预期结果：目录所有者应为运行账户（如 `kfs_user`），权限包含读写执行。

## 4. 配置步骤

### 4.1 日志代理参数配置
源端 `flysync.ini` 是 KFS 的核心配置文件。为了实现 CDC（变更数据捕获），必须配置日志代理参数。在 `[defaults]` 或对应服务段中，添加以下关键参数：

```ini
[defaults]
# 日志代理目录，需确保运行账户有写入权限
proxyLogDir=/opt/kfs/logs/proxy
# RMI端口，用于Replicator与Client通信
proxyClientRmiPort=11000
# 其他HA或同步参数...
```

**注意**：`proxyLogDir` 路径需提前创建，并确保目录权限正确。`proxyClientRmiPort` 需与 Client 配置中的端口一致，确保通信畅通。

### 4.2 JDBC 驱动适配
KFS 在连接某些数据源时，需要特定的 JDBC 驱动。以连接金仓数据库为例，需将驱动文件拷贝至 Replicator 的 lib 目录。

```bash
# 拷贝JDBC驱动至Replicator lib目录
cp extensions/jdbc/kingbase8-8.6.0.jar flysync-replicator/lib/
```

不同版本文档中源文件路径可能略有差异，请以实际解压目录为准。**务必确保驱动版本与目标数据库版本兼容**，否则在同步初始化时可能抛出类找不到或驱动不兼容异常。

### 4.3 配置验证
配置完成后，建议先进行配置文件的语法校验。虽然 KFS 主要依赖运行时解析，但提前检查参数格式可避免启动失败。

```bash
# 校验flysync.ini配置
./fspm validate
```

预期结果：命令执行后无报错输出，或显示 `Validation passed`。

## 5. 验证测试

### 5.1 服务状态检查
配置无误后，启动 Replicator 服务。启动命令需根据实际部署方式执行，通常通过 `fspm` 或专用启动脚本。

```bash
# 启动Replicator服务
./fspm install
# 或根据实际环境执行启动脚本
./flysync-replicator/bin/start.sh
```

启动后，立即检查服务状态。

```bash
# 检查服务状态
fsrepctl status
```

**预期结果**：若状态显示为 `online`，则表示部署和启动成功。若显示 `offline` 或 `error`，请检查日志文件 `fsrepsvc.log` 排查原因。

### 5.2 同步链路连通性
状态为 `online` 仅表示服务进程正常，还需验证同步链路是否连通。可通过 KFS 管控平台查看任务状态，或观察日志中是否有数据解析记录。

```bash
# 查看实时日志
tail -f flysync-replicator/logs/replicator-user.log
```

预期结果：日志中出现数据解析或同步相关的 INFO 级别日志，表明链路已打通。

## 6. 常见问题

### 6.1 启动失败排查
**Q: Replicator 启动失败，日志中无明确报错？**
A: 首先检查运行账户权限，确保对 `flysync-replicator` 目录及日志目录有读写权限。其次，检查 `flysync.ini` 中路径配置是否正确，特别是 `proxyLogDir` 是否存在。最后，确认端口是否被占用。

### 6.2 驱动缺失报错
**Q: 启动时报 JDBC 驱动找不到或类加载失败？**
A: 检查 `flysync-replicator/lib/` 目录下是否存在对应的 JDBC 驱动 JAR 包。确认驱动文件名与配置中指定的驱动类名匹配。若版本不匹配，请更换为兼容版本的驱动。

### 6.3 版本不匹配问题
**Q: 启动后同步任务无法创建或报错协议不兼容？**
A: 这通常是由于 Replicator 版本与源端 KFS 版本不一致导致的。请重新下载与源端一致的 Replicator 安装包，并确保解压路径下所有组件版本统一。

### 6.4 日志代理连接超时
**Q: 日志代理参数配置后，Replicator 无法连接 Client？**
A: 检查 `proxyClientRmiPort` 是否与 Client 配置一致。确保防火墙已放行该端口。若使用 HA 架构，还需检查 RMI 通信的网络连通性。

### 6.5 状态显示 offline
**Q: `fsrepctl status` 显示 offline，但进程存在？**
A: 这通常表示服务未完全初始化或配置错误。请检查 `flysync.ini` 中的关键参数是否缺失，特别是日志代理相关参数。查看 `fsrepsvc.log` 中的详细错误堆栈。

## 7. 最佳实践

### 7.1 日志路径规划
**建议**：为 `proxyLogDir` 分配独立的磁盘分区，并设置合理的日志轮转策略。日志文件会随数据量增长而快速膨胀，独立磁盘可避免日志写满系统盘导致服务崩溃。

### 7.2 驱动版本管理
**建议**：建立 JDBC 驱动版本库，不同项目使用不同版本的驱动时，应在配置文件中明确指定驱动路径，避免不同项目间驱动文件冲突。定期更新驱动以修复已知漏洞。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
