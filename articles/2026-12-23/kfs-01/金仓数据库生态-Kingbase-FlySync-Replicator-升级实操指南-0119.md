# 金仓数据库生态｜Kingbase FlySync Replicator 升级实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/53e80b9b-4afb-4d78-9111-c2450f89310c.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，完成 KFS Replicator 组件的版本升级操作。KFS 作为独立于数据库运行的数据同步软件，其核心组件 Replicator 的升级需严格遵循“源端优先”原则，并确保源端与目标端版本完全一致。

<strong>操作目标</strong>：在保持同步链路稳定的前提下，将 Replicator 升级至新版本。
<strong>适用环境</strong>：KFS 已部署生产环境，且源端数据库版本明确。

## 升级前环境准备

在开始升级前，必须完成以下三项关键检查，以确保升级过程的可控性。

### 1. 版本一致性校验
KFS 的版本序列与数据库产品相互独立，但 Replicator 组件在升级时，<strong>目标端的 Replicator 版本必须与源端 KFS 版本保持一致</strong>。建议优先使用 C4 版本序列，且严禁源端与目标端混用不同版本，否则可能导致解析失败或同步中断。

### 2. JDBC 驱动包匹配
Replicator 需要连接源端数据库，因此必须根据源端数据库的兼容模式准备对应的 JDBC 驱动包。
- 若源端为 <strong>Oracle 兼容模式</strong>：需使用 `kingbase8-8.6.0.jar`（具体版本号需根据实际环境确认）。
- 若源端为 <strong>SQL Server 兼容模式</strong>：需使用 `kingbase8-8.6.0-sqlserver.jar`。

<strong>严禁混用驱动包</strong>，错误的驱动类型将导致连接初始化失败。

### 3. 备份原版本
⚠️ <strong>警告</strong>：升级涉及二进制文件替换，存在服务不可用的风险。
在操作前，请完整备份当前的 Replicator 安装目录（原版本文件夹），以便在升级失败时快速回退。

## 安装部署：升级步骤

请按照以下顺序执行升级操作。每一步均需验证预期结果，确认无误后再进行下一步。

### 步骤 1：停止 Replicator 服务

首先停止当前正在运行的 Replicator 服务，确保文件未被占用。

```bash
# 停止 replicator 服务
fsrepctl stop replicator
```

<strong>预期结果</strong>：
执行后应看到服务停止的确认信息，且进程列表中不再包含 replicator 相关进程。

### 步骤 2：替换新版本文件

删除旧版本的安装文件夹，并解压新版本的 Replicator 压缩包。

```bash
# 假设新版本包为 flysync-replicator-new.tar.gz
# 1. 删除旧版本文件夹（请确保已备份）
rm -rf /opt/kfs/install/flysync-replicator

# 2. 解压新版本
tar -zxvf flysync-replicator-new.tar.gz -C /opt/kfs/install/
```

<strong>预期结果</strong>：
`/opt/kfs/install/flysync-replicator` 目录下应包含新版本的二进制文件及目录结构。

### 步骤 3：更新 JDBC 驱动

将准备好的 JDBC 驱动包拷贝至新版本的 `lib` 目录中，覆盖或替换旧驱动。

```bash
# 示例：拷贝 Oracle 兼容模式的驱动
cp /path/to/kingbase8-8.6.0.jar /opt/kfs/install/flysync-replicator/lib/
```

<strong>验证方法</strong>：
检查 `lib` 目录下是否存在对应版本的 `.jar` 文件，且文件大小与源文件一致。

### 步骤 4：更新 fspm 组件

更新 KFS 的服务管理器（fspm），以识别新的 Replicator 组件版本。

```bash
# 执行 fspm 更新命令
./fspm update
```

<strong>预期结果</strong>：
命令执行成功，无报错信息，fspm 内部组件列表已更新。

### 步骤 5：启动 Replicator 服务

启动升级后的 Replicator 服务。

```bash
# 启动 replicator 服务
fsrepctl start replicator
```

<strong>验证方法</strong>：
执行 `fsrepctl status replicator` 或查看日志，确认服务状态为 `state: ONLINE`。

## 配置步骤：源端优先升级策略

Replicator 启动顺序直接影响同步链路的稳定性。必须遵循<strong>源端优先</strong>原则，确保源端能正常解析后，再启动目标端。

### 场景 A：源端与目标端在同一 KFS 实例

若源端和目标端的 Replicator 部署在同一台 KFS 实例上：

1.  <strong>先启动源端服务</strong>：确保源端 Replicator 正常启动并能解析源端数据库。
2.  <strong>后启动目标端服务</strong>：在源端确认可解析后，再启动目标端 Replicator。

### 场景 B：源端与目标端不在同一 KFS 实例

若源端和目标端部署在不同的 KFS 实例上（分布式部署）：

1.  <strong>先升级并启动源端</strong>：在源端 KFS 实例上完成升级并启动 Replicator。
2.  <strong>验证源端解析</strong>：确认源端 Replicator 状态正常，且能连接到源数据库。
3.  <strong>再升级并启动目标端</strong>：在目标端 KFS 实例上完成升级并启动 Replicator。

<strong>💡 建议</strong>：在跨实例升级时，建议在业务低峰期操作，并提前通知相关业务方，以防短暂同步延迟。

### License 文件处理

在标准升级流程中，License 文件通常无需替换。但如果涉及大版本跨越或特定合规要求，且启动时报错提示 License 无效，请参考官方最新文档进行更新。一般情况下，保持原有 `license.dat` 即可。

## 验证测试

升级完成后，必须执行以下验证步骤，确保同步链路健康。

### 1. 版本验证

检查 Replicator 服务启动日志或执行命令，确认版本信息已更新。

```bash
# 查看服务状态及版本信息
fsrepctl services
```

<strong>预期结果</strong>：
输出中应显示 Replicator 组件的版本号为最新升级的版本，且 `state` 为 `ONLINE`。

### 2. 链路验证

检查同步链路的实时状态，确认数据正在正常同步。

- 查看 `appliedLastSeqno` 是否持续增长。
- 查看 `appliedLatency` 是否在正常范围内。
- 检查 `fsrepsvc.log` 或 `replicator-user.log` 是否有报错信息。

### 3. 回退验证（预案）

若升级后服务无法启动或出现严重解析错误，需立即回退。

<strong>回退步骤</strong>：
1.  停止当前 Replicator 服务。
2.  删除新版本文件夹。
3.  恢复备份的原版本文件夹。
4.  重新启动服务。

## 常见问题

### Q：升级后链路不通怎么办？
A：首先检查源端是否已优先启动并正常解析。若源端与目标端不在同一实例，请确认是否已按照“源端优先”顺序启动。其次，检查 JDBC 驱动是否与源端兼容模式匹配。

### Q：JDBC 驱动报错如何解决？
A：确认选择的 `.jar` 包是否与源端数据库的兼容模式一致。Oracle 兼容模式使用 `kingbase8-8.6.0.jar`，SQL Server 兼容模式使用 `kingbase8-8.6.0-sqlserver.jar`。严禁混用。

### Q：如何回退升级？
A：删除新版本文件夹，恢复备份的原版本文件夹，然后重启 Replicator 服务。

### Q：源端和目标端版本不一致会怎样？
A：可能导致同步失败、解析错误或数据不一致。<strong>必须保持版本一致</strong>，这是 KFS 升级的核心要求。

### Q：fspm 更新失败如何处理？
A：检查执行权限及网络连接，确保 `./fspm update` 命令在正确的目录下执行，且环境配置（如 `flysync.ini`）未被意外修改。

## 最佳实践

- <strong>严格遵循版本一致性</strong>：避免跨大版本升级带来的未知兼容性问题。除非官方明确支持，否则建议在同一版本序列内升级。
- <strong>分步验证</strong>：每完成一步（特别是源端启动后）进行验证，再推进下一步。不要一次性启动所有组件。
- <strong>保留备份</strong>：始终保留原版本文件夹直至确认新环境稳定运行至少 24 小时。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
