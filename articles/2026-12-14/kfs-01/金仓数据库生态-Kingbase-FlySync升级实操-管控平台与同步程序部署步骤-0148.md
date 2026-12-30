# 金仓数据库生态｜Kingbase FlySync升级实操：管控平台与同步程序部署步骤

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/55993308-29fe-4591-ab38-6491f0f54242.webp)

本文档旨在为已部署电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供标准化的版本升级操作指南。KFS作为独立的数据同步工具，其架构分为管控平台（KFSMC）与同步程序（Replicator）两部分。升级过程需严格区分这两层，遵循特定的停止、替换、配置更新及启动顺序，以确保异构数据同步链路在版本迭代期间的平滑过渡与数据一致性。

## 操作目标与适用环境

本次升级操作的目标是将现有的KFS环境从旧版本平滑过渡至新版本。操作适用于Linux环境下的生产或测试集群，特别是涉及高可用（HA）部署的场景。

<strong>核心原则</strong>：
1. <strong>管控层与同步层分离</strong>：管控平台（Manager/Console/Compare）与同步程序（Replicator）的升级逻辑独立，但存在依赖关系。
2. <strong>配置迁移优先</strong>：新版本必须兼容旧版配置文件，特别是HA集群的`config.properties`及`flysync.ini`中的节点标识。
3. <strong>数据安全第一</strong>：升级前必须完成关键配置文件与二进制文件的备份，确保具备快速回退能力。

## 环境准备与前置检查

在开始任何升级操作前，必须完成环境检查与数据备份，这是防止升级失败导致业务中断的关键防线。

1. <strong>系统与环境确认</strong>
   确认当前操作系统版本及Java运行环境符合新版KFS的要求。基于官方文档，KFS通常依赖特定的JDK版本，请提前验证`java -version`输出。

2. <strong>数据备份清单</strong>
   执行以下备份操作，建议将备份文件存储于KFS安装目录之外：
   - <strong>管控平台配置</strong>：备份`/opt/kfs/manager/conf`、`/opt/kfs/console/conf`等目录下的配置文件。
   - <strong>同步程序配置</strong>：备份`/opt/kfs/install/conf/config.properties`（HA环境关键）及`flysync.ini`。
   - <strong>二进制文件备份</strong>：将整个`/opt/kfs`目录打包备份，以便在升级失败时快速恢复。

3. <strong>前置状态检查</strong>
   使用`status`命令检查各服务当前状态，确认无异常告警。
   ⚠️ <strong>警告</strong>：在升级同步程序前，<strong>必须确保目标端KFS处于`offline`状态</strong>。若目标端处于`online`状态，升级期间可能导致数据写入冲突或元数据损坏。

## 管控平台升级步骤

管控平台包括Manager（管控中心）、Console（控制台）和Compare（比对服务）。升级管控层主要涉及二进制文件的替换与服务的重启。

1. <strong>停止管控服务</strong>
   按顺序停止服务，避免端口占用或资源锁定。
   ```bash
   # 停止管控中心
   /opt/kfs/manager/bin/fsmanager stop

   # 停止控制台
   /opt/kfs/console/bin/fsconsole stop

   # 停止比对服务
   /opt/kfs/compare/bin/fscompare stop
   ```
   <strong>预期结果</strong>：所有服务进程退出，端口释放。

2. <strong>替换新版文件</strong>
   解压新版KFS安装包，将新的二进制文件覆盖至对应目录。
   ```bash
   # 示例：替换Manager二进制文件
   cp new_version/fsmanager /opt/kfs/manager/bin/
   # 同理替换Console和Compare的可执行文件
   ```
   <strong>注意</strong>：不要覆盖配置文件（如`conf`目录下的xml/properties文件），除非官方文档明确说明配置格式变更。

3. <strong>启动服务与验证</strong>
   按顺序启动服务，并验证端口监听情况。
   ```bash
   /opt/kfs/manager/bin/fsmanager start
   /opt/kfs/console/bin/fsconsole start
   /opt/kfs/compare/bin/fscompare start
   ```
   <strong>验证方法</strong>：
   - 检查端口：确认<strong>管控平台默认端口8089</strong>、<strong>服务中心默认端口8090</strong>、<strong>比对服务默认端口8091</strong>处于监听状态。
   - 访问Web控制台：登录控制台，查看“关于”或“版本信息”，确认版本号已更新。

## 同步程序（Replicator）升级步骤

同步程序的升级涉及核心同步引擎的替换及HA配置的更新。此步骤对数据一致性影响最大，需谨慎操作。

1. <strong>准备阶段</strong>
   确保目标端KFS已处于`offline`状态。若未停止，请先执行停止操作。

2. <strong>版本包替换</strong>
   解压新版Replicator压缩文件，替换`/opt/kfs/install`目录下的核心组件。
   <strong>关键约束</strong>：解压的Replicator版本<strong>建议与源端KFS版本保持一致</strong>。版本不一致可能导致CDC协议解析错误或数据同步中断。

3. <strong>配置更新与HA参数校验</strong>
   在HA部署中，必须检查`config.properties`文件中的关键参数：
   - `repl_ha_cluster_mode`：确认HA模式未因升级而重置。
   - `nodeId`：格式为`IP:PORT::PRIORITY`，确保IP与端口配置正确。
   - `nodeLists`：确保包含集群所有节点。

   若配置文件有变更，需执行更新命令：
   ```bash
   cd /opt/kfs/install/bin
   ./fspm update
   ```
   <strong>预期结果</strong>：系统提示配置更新成功，无报错信息。

4. <strong>启动同步程序</strong>
   启动Replicator服务，并观察日志确认链路建立。
   ```bash
   /opt/kfs/install/bin/replicator start
   ```
   <strong>验证方法</strong>：
   - 执行`fsrepctl services`或`fsrepctl -service <服务名> status`。
   - 检查输出中`state`字段是否为`ONLINE`。若为`ERROR`，请检查`fsrepsvc.log`日志。

## HA集群配置与验证

高可用（HA）环境的升级核心在于`config.properties`中节点信息的正确性。HA至少需要2台机器加1个虚拟节点，虚拟节点端口写-1（如`DB_HOST:-1::0`），仅参与仲裁。

1. <strong>HA配置要点</strong>
   - <strong>端口区分</strong>：HA配置示例中使用的端口（如8081）通常指HA集群内部节点间通信的特定端口，<strong>非默认管理端口</strong>。默认管理端口仍为8089/8090/8091，请勿混淆。
   - <strong>节点一致性</strong>：`repl_ha_local_cluster_server_lists`（目标端）与`repl_ha_master_cluster_server_lists`（源端）必须分别列出正确的集群成员，不得混列。
   - <strong>半数法则</strong>：未达到半数节点在线时，HA不会进行选主切换。升级后需确认所有节点状态正常。

2. <strong>验证测试</strong>
   - <strong>链路验证</strong>：在源端执行小批量数据同步任务，观察目标端数据是否准确落盘。
   - <strong>HA切换测试</strong>：在测试环境中，模拟主节点宕机，验证备节点是否能自动接管并恢复`state: ONLINE`。
   - <strong>日志检查</strong>：检查`failure_record_file.log`，确认无同步失败记录。

## 常见问题与回退方案

### Q: 升级后控制台无法登录？
A: 首先检查Manager服务状态（`fsmanager status`），确认端口8089未被占用。其次检查`conf`目录下配置文件权限是否正确。若服务未启动，查看`fsmanager.log`排查启动失败原因。

### Q: 同步链路报错“版本不匹配”？
A: 检查源端与目标端Replicator版本是否一致。若不一致，请重新解压与源端匹配的版本包进行替换，并执行`./fspm update`。

### Q: HA节点状态异常？
A: 检查`config.properties`中`nodeId`格式是否正确（IP:PORT::PRIORITY）。同时确认防火墙是否放行了HA内部通信端口（如示例中的8081）及管理端口（8089/8090/8091）。

### 回退方案
若升级失败且无法快速修复，请执行以下回退步骤：
1. 停止所有KFS相关服务（Manager, Console, Compare, Replicator）。
2. 将升级前备份的`/opt/kfs/`目录下的二进制文件恢复为旧版本。
3. 恢复备份的`config.properties`及`flysync.ini`配置文件。
4. 按顺序重启服务，验证业务是否恢复正常。

## 最佳实践

💡 <strong>建议</strong>：在生产环境执行升级前，<strong>务必先在非核心业务链路进行小规模测试</strong>。KFS的升级涉及底层同步协议，建议在测试环境中完整复现生产环境的HA拓扑，验证数据一致性后再推广至生产环境。同时，对`config.properties`等关键配置文件进行Git或文件版本控制，确保每次变更可追溯。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
