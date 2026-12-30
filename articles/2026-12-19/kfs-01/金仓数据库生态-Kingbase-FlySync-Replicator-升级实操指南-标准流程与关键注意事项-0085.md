# 金仓数据库生态｜Kingbase FlySync Replicator 升级实操指南：标准流程与关键注意事项

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/467f94fb-6784-412f-bfde-1b9dc6c9bfd6.webp)

电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的 Replicator 组件是数据同步链路的核心。当需要升级 Replicator 时，必须严格遵循<strong>“先停止服务、替换文件、更新配置、重启服务”</strong>的标准流程，以确保同步链路的稳定性。本文档针对已部署 KFS 的 DBA 和运维工程师，提供从环境准备到验证回退的完整实操指南。

## 1. 操作目标与环境准备

### 1.1 升级目标与适用范围
本次操作旨在将现有的 KFS Replicator 组件升级至新版本，以获取最新的修复补丁或功能增强。操作适用于所有已部署 KFS 的生产或测试环境。在升级前，请确保您拥有目标服务器的 root 或具有 sudo 权限的运维账户，并具备对 KFS 安装目录的读写权限。

### 1.2 前置检查清单
在开始任何文件替换之前，必须完成以下关键检查：
1. <strong>版本一致性检查</strong>：解压的新版 Replicator 压缩文件建议为 <strong>C4 版本</strong>，且该版本必须与<strong>源端 KFS 版本保持一致</strong>。版本不一致可能导致解析异常或同步中断。
2. <strong>磁盘空间确认</strong>：确认目标服务器有足够的空间存放新版本包及解压后的文件，通常建议预留原版本大小的 2 倍以上空间，以防升级失败时保留回退路径。
3. <strong>业务低峰期选择</strong>：建议在业务数据同步量较小的低峰期进行操作，以降低对同步延迟的影响。

## 2. 安装部署：服务停止与文件替换

### 2.1 停止并注销现有 Replicator 服务
首先，必须安全地停止当前的 Replicator 服务，防止在文件替换过程中发生数据写入冲突。

1. 停止 Replicator 服务：
   ```bash
   # 假设当前用户为 kfs，路径根据实际安装目录调整
   ./replicator stop
   ```
2. <strong>⚠️ 警告</strong>：如果 Replicator 已注册为系统服务（Systemd Service），在停止服务前，<strong>必须先注销系统服务注册</strong>。否则，直接替换文件可能导致系统服务指向失效的二进制文件，引发启动失败。
   ```bash
   # 注销系统服务示例
   systemctl disable flysync-replicator
   ```

### 2.2 解压新版本包与文件替换
1. 将新的 Replicator 安装包上传至服务器指定目录。
2. 解压安装包：
   ```bash
   tar -zxvf KingbaseFlySync-Vxxx-replicator.tar.gz
   ```
3. 将解压后的新文件覆盖至原安装目录。请确保保留原有的 `flysync.ini` 配置文件，除非您需要调整参数。

### 2.3 更新 JDBC 驱动依赖
KFS 连接源端和目标端数据库依赖 JDBC 驱动。新版本可能包含更新的驱动包，必须手动替换。

1. 进入新版解压目录，找到 `extension/jdbc` 文件夹。
2. 将 `extension/jdbc` 下的所有 `.jar` 驱动包，<strong>拷贝</strong>到新版解压目录下的 `flysync-replicator/lib` 目录中。
   ```bash
   cp -r extension/jdbc/*.jar flysync-replicator/lib/
   ```
   <strong>预期结果</strong>：`flysync-replicator/lib` 目录下应包含与新版 KFS 兼容的最新 JDBC 驱动文件。

## 3. 配置步骤：配置更新与服务启动

### 3.1 执行 fspm 配置更新
文件替换后，必须通过 `fspm` 工具更新内部配置索引，确保服务能识别新的文件结构。

1. 进入 `fspm` 工具所在目录：
   ```bash
   cd /path/to/your/KingbaseFlySync-Vxxx-replicator/tools/
   ```
2. 执行更新命令：
   ```bash
   ./fspm update
   ```
   <strong>预期结果</strong>：终端应输出更新成功的提示信息，无报错。

### 3.2 启动服务与顺序规范（关键）
启动顺序是升级成功的关键，<strong>若源端和目标端在同一 KFS 实例下，必须先启动源端服务，确认源端能正常解析后，再启动目标端服务</strong>。若源端和目标端不在同一实例，则遵循“先升级并启动源端，待正常后再升级目标端”的原则。

1. 启动源端 Replicator 服务：
   ```bash
   ./replicator start
   ```
2. 观察日志，确认源端解析正常（无连接报错）。
3. 启动目标端 Replicator 服务（若为同一实例）：
   ```bash
   ./replicator start
   ```

<strong>⚠️ 警告</strong>：严禁在未确认源端状态的情况下直接启动目标端，这可能导致元数据解析错误，进而引发同步链路中断。

## 4. 验证测试：服务状态与链路检查

### 4.1 服务状态验证
启动服务后，需验证 Replicator 是否处于正常运行状态。

1. 使用 `fsrepctl` 命令检查服务状态：
   ```bash
   fsrepctl status
   ```
2. <strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请立即停止服务并检查日志 `fsrepsvc.log` 或 `replicator-user.log`。

### 4.2 同步链路连通性验证
1. 检查同步任务状态，确认 `appliedLastSeqno` 是否在持续增长，`appliedLatency` 是否处于合理范围。
2. 观察日志文件，确保没有新的连接异常或解析错误。
   ```bash
   tail -f replicator-user.log
   ```

## 5. 常见问题与最佳实践

### 5.1 升级失败的回退操作
如果在升级过程中遇到无法解决的错误，或新服务启动后出现严重异常，请执行回退操作。

1. <strong>不要立即删除旧版本文件夹</strong>。在升级成功并稳定运行一段时间前，旧版本文件夹应保留。
2. 若新服务启动失败，直接停止新服务，并重新启动旧版本的 Replicator 服务：
   ```bash
   # 停止新服务
   ./replicator stop
   # 启动旧版本服务（假设旧版本目录仍保留）
   cd /path/to/old/version/tools
   ./replicator start
   ```
3. 待业务恢复正常后，再清理新版本文件夹。

### 5.2 项目经验建议
- <strong>版本匹配</strong>：始终确保解压的 Replicator 包版本与源端 KFS 版本一致，这是避免兼容性问题的第一道防线。
- <strong>驱动更新</strong>：JDBC 驱动的更新容易被忽略，建议在每次升级后，强制检查 `flysync-replicator/lib` 目录下的驱动版本。
- <strong>日志监控</strong>：升级后的前 24 小时是观察期，建议重点监控 `fsrepsvc.log` 和 `failure_record_file.log`，及时发现潜在隐患。

### FAQ

### Q：升级 Replicator 时，新版本包有什么版本要求？
A：建议解压的 Replicator 压缩文件使用 <strong>C4 版本</strong>，且该版本必须与<strong>源端 KFS 版本保持一致</strong>，以避免兼容性冲突。

### Q：升级过程中，源端和目标端的启动顺序有什么讲究？
A：若源端和目标端在同一 KFS 实例下，需<strong>先启动源端服务</strong>，待源端能正常解析后，再启动目标端服务；若不在同一实例下，需先升级源端，待源端正常解析后，再启动目标端。

### Q：升级后 JDBC 驱动包需要手动处理吗？
A：需要。升级后，必须将 KFS 解压目录下的 `extension/jdbc` 中的 jar 驱动包，拷贝到新版解压目录下的 `flysync-replicator/lib` 目录中，否则可能导致连接异常。

### Q：配置更新是通过什么命令完成的？
A：需执行 `fspm update` 命令（例如：`./home/kfs/KingbaseFlySync-V002R002B20240829-replicator/tools/fspm update`）来更新配置信息。

### Q：如果升级后服务启动失败，如何回退？
A：升级过程中<strong>不要立即删除旧版本文件夹</strong>。若新服务启动失败，可直接停止新服务，并重新启动旧版本的 Replicator 服务即可实现回退。待新服务确认无误后，再执行 `rm -r` 删除原版本文件夹。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
