# 金仓数据库生态｜Kingbase FlySync Replicator 升级指南：顺序、驱动与版本一致性

本文档旨在为运维工程师提供一套<strong>低风险、可回退、步骤清晰</strong>的 Kingbase FlySync（简称 KFS）Replicator 组件升级指南。在异构数据同步场景中，Replicator 作为核心同步引擎，其版本一致性直接决定链路的稳定性。操作核心在于遵循“先源后目标”的启动铁律，特别是在源端与目标端部署于同一 KFS 实例时，必须<strong>先启源端服务</strong>，待其正常解析后，再启动目标端，以防止版本协商错误。同时，升级过程中必须严格处理 JDBC 驱动包的替换，确保目标端 Replicator 版本与源端 KFS 版本保持一致，从而保障数据同步链路的连续性与一致性。

## 1. 操作目标与环境准备

### 1.1 升级目标与适用场景

本次升级操作针对电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）中的 Replicator 组件。升级的主要目标是修复已知缺陷、提升同步性能或适配新的数据库源/目标类型。适用环境包括生产环境及预发环境，涉及源端数据库（如多种主流关系型数据库、开源数据库等）与目标端数据库之间的实时同步链路。

<strong>关键前提</strong>：升级前需确认源端与目标端的网络连通性，并评估业务低峰期窗口。由于升级过程涉及服务重启，<strong>必然存在短暂停机时间</strong>，需提前通知业务方。

### 1.2 前置检查清单与依赖确认

在执行升级前，请完成以下检查：
1.  <strong>权限确认</strong>：确保操作账户拥有 KFS 安装目录的读写权限及系统服务管理权限。
2.  <strong>版本核对</strong>：确认新版本的 Replicator 安装包，并记录目标端建议使用的版本，以确保与源端 KFS 版本一致。
3.  <strong>驱动准备</strong>：根据目标数据库类型，提前下载对应的 JDBC 驱动 jar 包（例如 SQL Server 兼容模式所需的特定 jar 包）。
4.  <strong>环境隔离</strong>：若源端和目标端在同一台服务器且属于同一 KFS 实例，需特别注意启动顺序；若分属不同实例，则按独立实例流程操作。

## 2. 升级前准备：备份与服务注销

### 2.1 全量备份：原版本文件夹与配置保留

<strong>安全边界</strong>：升级失败时，数据一致性保障依赖于快速回退机制。因此，升级前务必备份原版本文件夹。

请执行以下操作备份现有安装目录：
```bash
# 假设 KFS 安装目录为 /opt/kfs/install
# 将原版本文件夹重命名或复制备份
cp -rp /opt/kfs/install /opt/kfs/install_backup_$(date +%Y%m%d)
```
<strong>预期结果</strong>：`/opt/kfs/install_backup_YYYYMMDD` 目录生成，包含完整的旧版本二进制文件、配置文件及日志目录。

### 2.2 安全停止 Replicator 服务

在停止服务前，建议确认当前无正在进行的增量同步任务或全量搬迁任务，以避免数据截断。

执行停止命令：
```bash
# 停止 replicator 服务
# 根据实际部署方式，可能使用 systemctl 或 KFS 提供的脚本
systemctl stop kfs-replicator
# 或
/opt/kfs/install/bin/replicator stop
```
<strong>预期结果</strong>：服务进程终止，`fsrepctl services` 或相关状态检查命令显示服务已停止。

### 2.3 注销现有系统服务

若 KFS 服务已注册为系统服务（如通过 systemd 管理），在升级前需先注销旧服务，防止新服务注册时产生冲突或残留。

<strong>⚠️ 警告</strong>：注销服务不会删除数据，但会移除服务自启动配置。升级完成后必须重新注册，否则服务器重启后服务不会自动拉起。

执行注销操作（具体命令需参考部署时的注册脚本，通常为 `unregister` 或 `disable`）：
```bash
# 示例：注销系统服务
systemctl disable kfs-replicator
# 或执行 KFS 提供的注销脚本
/opt/kfs/install/bin/unregister-service.sh
```
<strong>预期结果</strong>：系统服务列表中不再包含旧的 KFS Replicator 服务项。

## 3. 执行升级：解压、驱动替换与服务注册

### 3.1 解压新版本 Replicator 包

下载新的 KFS Replicator 安装包（通常为 `.tar.gz` 或 `.zip` 格式），并解压至安装目录。

```bash
# 进入安装目录
cd /opt/kfs/install

# 解压新版本包
# 假设安装包名为 kfs-replicator-vX.X.X.tar.gz
tar -zxvf /path/to/kfs-replicator-vX.X.X.tar.gz
```
<strong>预期结果</strong>：解压后的目录结构包含 `bin`、`lib`、`conf` 等标准 KFS 目录结构。

### 3.2 关键步骤：JDBC 驱动包替换与验证

<strong>关键依赖</strong>：不同兼容模式对应不同的驱动。若目标端为 SQL Server 或其他特定数据库，必须替换对应的 JDBC jar 包，否则会导致连接失败或数据解析错误。

1.  找到解压目录下的 `extension/jdbc` 目录。
2.  将所需的 JDBC jar 包拷贝到 `flysync-replicator/lib` 目录下。

```bash
# 示例：拷贝 SQL Server JDBC 驱动
cp /opt/kfs/install/extension/jdbc/sqljdbc*.jar /opt/kfs/install/flysync-replicator/lib/

# 验证文件是否拷贝成功
ls -l /opt/kfs/install/flysync-replicator/lib/ | grep sqljdbc
```
<strong>预期结果</strong>：`lib` 目录下存在对应版本的 JDBC jar 包，且文件权限正确（可读）。

### 3.3 更新 FSPM 并重新注册系统服务

KFS 使用 `fspm` 进行服务包管理。升级后需更新 FSPM 并重新注册系统服务，确保守护进程指向新的二进制文件。

```bash
# 进入 KFS 安装目录
cd /opt/kfs/install

# 更新 fspm（具体命令可能因版本略有差异，通常包含 update 或 install 参数）
./fspm update

# 重新注册系统服务
./fspm register
```
<strong>预期结果</strong>：`fspm` 命令执行成功，无报错信息；系统服务列表中重新出现 KFS Replicator 服务项。

## 4. 启动验证：同实例与跨实例的特殊处理

### 4.1 同实例场景：先启源端，后启目标端

<strong>升级顺序铁律</strong>：若源端和目标端在同一个 KFS 实例下，必须<strong>先启动源端服务</strong>。

1.  启动源端 Replicator 服务。
2.  等待源端服务正常启动，并确认其能正常解析源端数据库日志。
3.  启动目标端 Replicator 服务。

```bash
# 启动源端服务
./replicator start source_service_name

# 检查源端状态
fsrepctl status source_service_name
# 预期看到 state: ONLINE

# 启动目标端服务
./replicator start target_service_name

# 检查目标端状态
fsrepctl status target_service_name
# 预期看到 state: ONLINE
```
<strong>预期结果</strong>：源端先于目标端进入 `state: ONLINE` 状态，随后目标端也进入 `ONLINE` 状态，同步链路建立。

### 4.2 跨实例场景：先升级源端，验证后再升级目标端

若源端和目标端不在同一 KFS 实例，建议按以下顺序操作以最小化风险：
1.  先升级并启动源端实例。
2.  验证源端解析正常。
3.  再升级并启动目标端实例。

此流程确保源端先就绪，目标端接入时能获取最新的元数据信息，避免版本协商异常。

### 4.3 服务启动后的链路状态检查

启动完成后，需通过以下命令验证同步状态：
```bash
# 查看服务状态
fsrepctl services

# 检查 appliedLastSeqno 是否增长
# 检查 appliedLatency 是否在正常范围
```
<strong>预期结果</strong>：所有服务状态显示为 `state: ONLINE`，`appliedLastSeqno` 持续增加，表明数据正在正常同步。

## 5. 常见问题与最佳实践

### 5.1 升级失败如何快速回退？

若升级后服务无法启动或同步异常，可执行回退操作：
1.  停止当前新版本服务。
2.  删除新版本安装目录（或重命名）。
3.  将备份的原版本文件夹恢复至安装目录。
4.  重新注册系统服务并启动。

<strong>建议</strong>：回退操作需确保原版本配置文件 `flysync.ini` 未被修改，否则需手动恢复配置。

### 5.2 版本不一致导致的同步中断排查

<strong>关键结论</strong>：目标端 Replicator 的版本必须与源端 KFS 版本保持一致。

若出现同步中断，首先检查两端版本号是否匹配。版本不一致可能导致元数据解析错误、同步链路中断或性能问题。请确保解压的 Replicator 包版本与源端部署的 KFS 版本一致。

### 5.3 来自项目的最佳实践建议

💡 <strong>建议</strong>：在生产环境升级前，务必在测试环境进行完整演练，包括<strong>备份、停止、替换、启动、回退</strong>全流程。特别要注意 JDBC 驱动的兼容性，不同数据库版本可能需要不同版本的驱动 jar 包。此外，升级窗口应选择在业务低峰期，并预留足够的停机时间用于服务启动和链路恢复。

### FAQ

### Q：如果源端和目标端安装在同一个 KFS 实例下，升级后启动服务时，应该先启动源端还是目标端？
<strong>A：</strong> 必须<strong>先启动源端</strong>服务。等待源端服务正常启动并能正常解析后，再启动目标端服务。这是为了避免同实例下版本协商冲突导致的启动失败或同步异常。

### Q：升级过程中，JDBC 驱动包需要手动替换吗？不替换会有什么后果？
<strong>A：</strong> <strong>需要手动替换</strong>。解压新 Replicator 后，需将对应数据库类型的 JDBC jar 包（如 SQL Server 兼容模式下的特定 jar）拷贝到 `flysync-replicator/lib` 目录下。若不替换或版本不匹配，可能导致连接数据库失败或数据解析错误，特别是涉及特定兼容模式时。

### Q：升级失败后，如何保证数据不丢失并快速回退？
<strong>A：</strong> 升级前务必<strong>备份原版本文件夹</strong>。若升级后服务无法启动或同步异常，直接删除当前新版本文件夹，将备份的原版本文件夹恢复原位，然后重新注册系统服务并启动即可回退到升级前状态。

### Q：目标端的 Replicator 版本必须和源端完全一致吗？
<strong>A：</strong> <strong>是的，建议严格一致</strong>。根据最佳实践，目标端 Replicator 的版本应与源端 KFS 版本保持一致。版本不一致可能导致元数据解析错误、同步链路中断或性能问题。

### Q：升级过程中，业务需要停机多久？是否有平滑升级方案？
<strong>A：</strong> 由于需要停止服务、替换文件、重启服务，<strong>必然存在短暂停机时间</strong>（通常为分钟级，取决于服务启动和链路恢复时间）。目前标准操作为停机升级。若需最小化停机，建议在业务低峰期操作，并提前评估源端解析和链路重连所需时间。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
