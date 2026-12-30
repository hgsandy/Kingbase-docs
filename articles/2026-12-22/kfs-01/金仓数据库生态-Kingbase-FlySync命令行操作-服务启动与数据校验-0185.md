# 金仓数据库生态｜Kingbase FlySync命令行操作：服务启动与数据校验

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c1b94b1e-513c-4460-953e-44326a52f275.webp)

本文旨在指导运维工程师通过命令行方式快速启动电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的核心服务组件，并完成数据校验任务的创建、执行与状态查询。该操作适用于Linux环境下的KFS运维场景，特别是在自动化脚本集成或无图形化界面（GUI）受限的环境中，命令行是保障服务生命周期管理与数据一致性验证的高效手段。

## 环境准备

在执行任何KFS命令行操作前，需确保运行环境满足以下基础条件。

<strong>操作系统要求</strong>
KFS的命令行工具主要基于Linux环境设计。服务启动脚本 `fs.sh` 为Shell脚本，校验工具 `cmdcompare` 也依赖Linux下的执行环境。

<strong>用户权限配置</strong>
- <strong>服务启动</strong>：启动管控平台（Console）和比对服务（Compare）需要 <strong>root 用户权限</strong>，因为服务启动涉及系统进程的管理。
- <strong>校验操作</strong>：执行 `cmdcompare` 命令通常需要在KFS安装目录下的 `console/bin` 目录中操作，执行用户需具备该目录及脚本的执行权限。

<strong>前置检查</strong>
确认KFS已完成安装，并已知晓KFS的安装根目录（下文以 `<安装目录>` 表示）。

## 服务启动与停止

KFS的管控平台（Console）和比对服务（Compare）是数据同步与校验的基础支撑组件。通过 `fs.sh` 脚本可以便捷地管理服务生命周期。

### 启动管控平台

管控平台负责KFS集群的管理与监控。

```bash
# 切换至 root 用户
su - root

# 执行启动命令
<安装目录>/scripts/fs.sh console start
```

<strong>预期结果</strong>
管控平台服务进程启动，监听默认端口（通常为8089）。

<strong>验证方法</strong>
执行 `ps -ef | grep console` 查看进程是否存在，或检查日志文件确认无报错。

### 启动比对服务

比对服务负责执行数据校验任务。

```bash
# 切换至 root 用户
su - root

# 执行启动命令
<安装目录>/scripts/fs.sh compare start
```

<strong>预期结果</strong>
比对服务进程启动，监听默认端口（通常为8091）。

<strong>验证方法</strong>
执行 `ps -ef | grep compare` 确认进程状态。

⚠️ <strong>警告</strong>
在生产环境中，建议将 `fs.sh` 脚本集成到系统服务管理（如systemd）或编写自动化监控脚本，以确保服务异常退出时能自动恢复，避免手动重启带来的运维风险。

## 数据校验任务操作

KFS提供 `cmdcompare` 命令行工具，支持在不依赖图形界面的情况下，对数据校验任务进行全生命周期管理，包括创建、执行和查询。

### 进入命令目录

首先切换到KFS控制台命令目录。

```bash
cd <安装目录>/console/bin
```

### 查看帮助信息

在执行具体操作前，建议先查看帮助文档以了解可用子命令及参数格式。

```bash
./cmdcompare help
```

<strong>预期结果</strong>
终端输出 `cmdcompare` 的用法说明，列出支持的子命令（如创建、执行、查询等）及通用参数。

### 创建校验任务

校验任务的具体表结构配置需在 `console/conf/table.properties` 文件中预先定义。

1.  <strong>配置表信息</strong>：编辑 `<安装目录>/console/conf/table.properties`，添加需要同步校验的源端与目标端表映射关系。
2.  <strong>创建任务</strong>：使用 `cmdcompare` 创建名为 `compare_01` 的校验任务。

```bash
# 示例：创建校验任务
./cmdcompare create -t compare_01
```

<strong>预期结果</strong>
系统提示任务 `compare_01` 创建成功。

<strong>验证方法</strong>
执行查询命令，确认任务列表中已包含 `compare_01`。

### 执行与查询任务

任务创建后，可手动触发执行并查询其状态。

<strong>执行任务</strong>
```bash
# 执行指定任务
./cmdcompare execute -t compare_01
```

<strong>查询所有任务</strong>
```bash
# 查询所有校验任务列表
./cmdcompare list
```

<strong>查询特定任务状态</strong>
```bash
# 查询任务执行详情
./cmdcompare status -t compare_01
```

<strong>预期结果</strong>
- 执行后，任务状态变为“执行中”，随后根据数据量大小变为“完成”。
- 查询结果应显示任务ID、创建时间、当前状态及校验结果摘要。

## 验证测试

完成上述操作后，建议通过以下步骤验证KFS命令行工具的功能正常性。

1.  <strong>服务状态验证</strong>
    确认 `console` 和 `compare` 进程均处于运行状态，且端口监听正常。
    ```bash
    netstat -tlnp | grep -E '8089|8091'
    ```

2.  <strong>任务流程验证</strong>
    - 创建任务后，立即执行 `list` 命令，确认任务已注册。
    - 执行 `execute` 命令后，观察 `status` 输出，确认状态从“执行中”变为“完成”。
    - 检查校验结果，确认源端与目标端数据一致性符合预期（如无差异或差异在容忍范围内）。

3.  <strong>日志验证</strong>
    查看KFS安装目录下的日志文件（如 `fsrepsvc.log` 或比对服务专用日志），确认无异常报错，且有关键任务执行记录。

## 常见问题

### Q：启动服务失败，提示权限不足？
<strong>A：</strong> 确保使用 `root` 用户执行 `fs.sh` 脚本。如果非root用户执行，请尝试使用 `sudo` 提权，或检查KFS安装目录的权限归属。

### Q：`cmdcompare` 命令找不到？
<strong>A：</strong> 请确认当前工作目录是否为 `<安装目录>/console/bin`。如果不在该目录下，请使用绝对路径执行，或检查该目录下是否有执行权限（`chmod +x cmdcompare`）。

### Q：校验任务创建后无法执行？
<strong>A：</strong> 检查 `<安装目录>/console/conf/table.properties` 配置是否正确，确保源端与目标端的数据库连接信息无误，且源/目标库网络连通。

### Q：如何查看任务执行的详细日志？
<strong>A：</strong> 查看KFS安装目录下的日志文件。比对服务的详细执行日志通常位于 `<安装目录>/logs` 或 `console/logs` 目录下，文件名可能包含 `compare` 或 `replicator` 字样。

### Q：HA 模式下命令行操作有何不同？
<strong>A：</strong> HA（高可用）模式下的命令行操作方式基本一致。但需注意，HA配置涉及 `config.properties` 文件中的 `nodeId` 和 `nodeLists` 参数。在HA环境中，确保命令行操作指向的节点与HA集群配置一致，且虚拟节点（端口为-1）仅参与仲裁，不承载同步任务。

## 最佳实践

- <strong>服务管理自动化</strong>：建议将 `fs.sh` 启动/停止命令封装为系统服务或监控脚本，实现服务的自动启停与状态监控，减少人工干预。
- <strong>任务配置前置</strong>：在命令行创建任务前，先在 `table.properties` 中规划好表映射结构，避免频繁修改配置文件导致服务重启或任务冲突。
- <strong>权限最小化</strong>：生产环境中，严格限制 `console/bin` 目录的访问权限，仅允许授权的运维账号执行 `cmdcompare` 命令，防止误操作导致数据校验任务异常。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
