# 金仓数据库生态｜Kingbase FlySync Replicator 安装部署与启动指南

本文指导电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）中 Replicator 组件的安装、配置与启动。Replicator 是 KFS 数据同步链路中的核心中间件，负责源端日志采集与传输。操作目标是完成 Replicator 的解压、环境配置、License 部署及启动验证，确保其与 Client 协同工作，为后续异构数据同步链路搭建基础。

<strong>KFS Replicator 必须与 Client 部署在同一台机器的同一系统账户下</strong>，这是部署成功的关键前提。核心流程包括：解压安装包（建议与源端保持一致版本）、拷贝 JDBC 驱动、上传 License、执行 `replicator start` 启动服务，并通过状态检查命令确认服务已在线。

## 1. 操作目标与环境准备

### 1.1 操作目标

本次操作的目标是完成 KFS Replicator 组件在异构数据同步链路中的部署。Replicator 作为数据同步链路中的关键中间件，承担着从源数据库捕获日志并传输至目标端的重要职责。通过规范的解压、配置与启动流程，确保 Replicator 能够与 Client 组件高效协同，为后续的数据同步任务提供稳定的底层支撑。

### 1.2 环境要求与前置检查

在开始安装前，需确认操作系统兼容性。KFS 通常运行在 Linux 环境下，具体版本要求建议参考官方文档或向厂商确认。

<strong>账户要求</strong>：必须使用统一的系统账户运行 Replicator 和 Client。严禁使用 root 用户直接运行，建议使用专用的运维账户以提高安全性。

<strong>版本一致性</strong>：Replicator 的版本需与源端保持一致。证据显示，建议采用 C4 版本（具体视源端版本而定），以避免因版本差异导致的兼容性问题。

<strong>依赖项准备</strong>：需提前准备对应源数据库类型的 JDBC 驱动文件，以便后续拷贝至 Replicator 目录中。

## 2. 安装部署步骤

### 2.1 解压安装包

将 Replicator 的压缩安装包上传至目标服务器，并在指定目录下进行解压。

```bash
# 假设安装包名为 kfs-replicator.tar.gz，解压至 /opt/kfs 目录
tar -zxvf kfs-replicator.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：解压完成后，`/opt/kfs` 目录下应生成包含可执行脚本、库文件及配置模板的标准目录结构。

### 2.2 配置依赖与 License

#### 拷贝 JDBC 驱动

将所需的 JDBC 驱动文件拷贝至 Replicator 的 lib 目录下。这是确保 Replicator 能够连接源数据库进行日志解析的前提。

```bash
# 示例：将 MySQL JDBC 驱动拷贝至 lib 目录
cp mysql-connector-java.jar /opt/kfs/lib/
```

#### 部署 License 文件

将获取的 License 文件放置于 Replicator 指定的配置或 license 目录下。

⚠️ <strong>警告</strong>：License 文件缺失或路径错误将导致服务无法启动或功能受限。请务必确认 License 文件的有效性及其存放路径符合 KFS 规范要求。

### 2.3 启动服务

配置完成后，执行启动命令启动 Replicator 服务。

```bash
# 进入安装目录或确保 PATH 包含可执行文件
replicator start
```

<strong>预期结果</strong>：命令执行后，进程应成功启动，终端无报错信息输出，后台进程已生成。

## 3. 验证测试

### 3.1 状态检查

启动服务后，需立即验证 Replicator 的运行状态。

```bash
# 方式一：使用 replicator 自带命令
replicator status

# 方式二：使用 fsrepctl 命令
fsrepctl status
```

<strong>验证标准</strong>：输出信息显示 Replicator 状态为 <strong>"online"</strong>。若显示为 "offline" 或 "error"，则表明启动失败或配置有误，需检查日志排查。

### 3.2 连通性初步验证

确认 Replicator 与 Client 在同一主机且账户一致。由于 Replicator 需与 Client 协同工作，部署在同一机器和账户下可确保后续配置 `flysync.ini` 时，代理端口（如 `proxyClientRmiPort`）可达，避免网络或权限导致的通信故障。

## 4. 常见问题 (FAQ)

### Q：启动后状态不是 online 怎么办？

A：首先检查 License 文件是否存在及路径是否正确；其次检查服务端口是否被其他进程占用；最后查看日志文件（如 `fsrepsvc.log` 或相关日志目录）获取详细错误码进行排查。

### Q：Replicator 必须和 Client 部署在一起吗？

A：是的。根据官方规范，Replicator 需要和 Client 部署在同一台机器上，且使用同一个系统账户。这是为了确保组件间的高效通信和权限管理。

### Q：不同版本的 Replicator 可以混用吗？

A：不建议混用。应保持 Replicator 版本与源端数据库同步软件版本一致（如均为 C4 版本），以避免因内部协议或数据结构差异导致的兼容性问题。

### Q：JDBC 驱动需要手动拷贝吗？

A：是的。KFS 不内置所有数据库的 JDBC 驱动，用户需根据源数据库类型（如 MySQL、Oracle、SQL Server 等），将对应的 JDBC 驱动文件手动拷贝到 Replicator 的 lib 目录中。

### Q：如何确认 Replicator 已成功启动？

A：使用 `replicator status` 或 `fsrepctl status` 命令。若输出结果中明确显示状态为 <strong>"online"</strong>，则表明启动成功且服务正常。

## 5. 最佳实践

<strong>版本对齐</strong>：始终保持 Replicator 版本与源端数据库同步软件版本一致，减少未知兼容风险。在异构数据同步场景中，版本一致性是保障数据链路稳定性的基础。

<strong>账户隔离</strong>：使用专用的运维账户运行 KFS 组件，避免使用 root 直接运行。这符合最小权限原则，有助于提高系统安全性，防止因权限过大导致的安全隐患。

<strong>日志监控</strong>：部署后务必检查日志目录，确保 `flysync.ini` 中日志代理参数（如 `proxyLogDir`）配置正确。规范的日志配置便于故障排查与性能监控，是运维工作的关键环节。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
