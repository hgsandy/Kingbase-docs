# 金仓数据库生态｜Kingbase FlySync升级实操：同步服务与KFSMC部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/29513047-3263-4410-8aef-e5d00e670814.webp)

本文档面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，提供KFS同步服务（Replicator）与管理控制台（KFSMC）的标准升级与部署操作指南。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询。升级的核心在于确保源端与目标端版本严格一致，并正确配置JDBC驱动与License文件，以维持同步链路的稳定性。

## 1. 操作目标与环境准备

### 1.1 升级目标与适用范围
本次操作旨在完成KFS同步服务及KFSMC管理控制台的平滑升级。适用范围包括所有通过KFS进行异构数据实时同步的场景。升级前，请确保您已阅读官方安装部署手册，该手册是完成KFS同步链路及KFSMC安装部署的基础依据。

<strong>关键前提</strong>：必须确保升级后的KFS版本与源端保持一致。例如，若源端为C4版本，目标端也必须部署C4版本，否则可能导致同步链路中断或兼容性问题。

### 1.2 环境前置检查清单
在执行任何升级操作前，请完成以下检查：
- <strong>磁盘空间</strong>：确认安装目录所在分区有足够空间解压新版本包及存储日志。
- <strong>权限确认</strong>：确保当前操作用户拥有对安装目录、日志目录及配置文件的读写权限。
- <strong>网络连通性</strong>：验证源库、目标库及KFS各节点间的网络连通性，特别是RMI端口（默认11000/11001）和KUFL端口（默认3112）是否畅通。
- <strong>备份策略</strong>：虽然KFS本身不存储业务数据，但需备份现有的 `flysync.ini` 配置文件及 `license.dat` 文件，以防升级过程中配置丢失。

## 2. 同步服务（Replicator）升级实操

### 2.1 升级前备份与停止服务
⚠️ <strong>警告</strong>：停止服务将导致当前同步任务中断，请在业务低峰期操作，并确保已备份配置文件。

1.  <strong>备份配置文件</strong>：
    将现有的 `flysync.ini` 和 `license.dat` 复制到备份目录。
    ```bash
    cp /opt/kfs/install/flysync.ini /opt/kfs/backup/flysync.ini.bak
    cp /opt/kfs/install/license.dat /opt/kfs/backup/license.dat.bak
    ```
2.  <strong>停止同步服务</strong>：
    使用 `fsrepctl` 命令停止正在运行的同步服务。
    ```bash
    fsrepctl stop
    ```
    <strong>预期结果</strong>：执行后应看到服务停止成功的提示，且通过 `fsrepctl services` 查看状态应为 `OFFLINE` 或 `STOPPED`。

### 2.2 新版本解压与文件替换
1.  <strong>解压安装包</strong>：
    将新的KFS replicator压缩文件上传至服务器，并在安装用户 `$HOME` 目录下解压。
    ```bash
    tar -zxvf KFS_Replicator_C4.tar.gz -C /opt/kfs/install/
    ```
    <strong>注意</strong>：建议版本与源端保持一致（如C4版本）。

2.  <strong>清理旧文件（可选）</strong>：
    若采用覆盖升级，可直接解压覆盖；若采用全新部署，请确保旧服务已完全停止且无残留进程。

### 2.3 JDBC驱动与License更新
KFS需要特定的JDBC驱动来连接源端和目标数据库。

1.  <strong>更新JDBC驱动</strong>：
    将对应数据库版本的JDBC驱动JAR文件拷贝至同步服务的 `lib` 目录。
    ```bash
    cp mysql-connector-java.jar /opt/kfs/install/lib/
    cp kingbasejdbc4.jar /opt/kfs/install/lib/
    ```
    <strong>预期结果</strong>：`lib` 目录下应包含所有需要同步链路使用的数据库驱动文件。

2.  <strong>更新License</strong>：
    将新的 `license.dat` 文件上传至同步服务安装目录。
    ```bash
    cp /path/to/new/license.dat /opt/kfs/install/license.dat
    ```
    ⚠️ <strong>警告</strong>：License文件过期或版本不匹配将导致服务无法启动或同步功能受限。

### 2.4 启动服务与状态验证
1.  <strong>启动服务</strong>：
    使用 `replicator start` 命令启动同步服务。
    ```bash
    replicator start
    ```

2.  <strong>验证状态</strong>：
    使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查服务状态。
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：
    - 服务状态显示为 `state: ONLINE`。
    - 若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`。

    💡 <strong>建议</strong>：启动后建议执行 `fsrepctl wait -state ONLINE -limit 60`，该命令会等待服务进入ONLINE状态，超时则返回错误，便于脚本自动化判断升级是否成功。

## 3. KFSMC管理控制台升级指南

KFSMC（Kingbase FlySync Management Console）是KFS的管理控制台。其升级逻辑与标准部署类似，需参考官方安装部署手册完成安装部署。

### 3.1 管理控制台升级步骤
1.  <strong>停止旧版KFSMC服务</strong>：
    若KFSMC作为独立进程运行，需先停止旧版本服务。
    ```bash
    # 具体停止命令请参考安装手册中的KFSMC章节
    systemctl stop kfsmc
    ```

2.  <strong>部署新版本</strong>：
    解压KFSMC安装包，并覆盖原有文件。确保 `config.properties` 中的 `dataPath`、`groupId` 等关键配置项与后端同步服务配置一致。
    ```properties
    # 示例：确保groupId与同步服务一致
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    ```

3.  <strong>启动KFSMC服务</strong>：
    ```bash
    systemctl start kfsmc
    ```

### 3.2 连通性验证
登录KFSMC管理界面，检查以下项：
- <strong>服务列表</strong>：确认能看到已注册的同步服务节点。
- <strong>配置同步</strong>：检查同步链路的配置信息是否与升级后的 `flysync.ini` 一致。
- <strong>端口连通</strong>：确认管控平台默认端口（8089）、服务中心默认端口（8090）及比对服务默认端口（8091）可正常访问。

💡 <strong>建议</strong>：升级KFSMC后，建议立即执行一次配置校验，确保管理端与数据同步端的状态同步正常。

## 4. 验证测试与链路检查

### 4.1 服务状态确认
升级完成后，必须确认所有相关服务的状态。
- <strong>同步服务</strong>：`state: ONLINE`
- <strong>KFSMC服务</strong>：Web界面可正常访问，无报错。

### 4.2 同步链路连通性测试
仅服务Online不足以证明数据同步正常，需进行业务级验证。

1.  <strong>源端数据变更</strong>：
    在源数据库执行简单的INSERT/UPDATE操作。
    ```sql
    INSERT INTO test_table (id, name) VALUES (1, 'upgrade_test');
    ```

2.  <strong>目标端数据核对</strong>：
    在目标数据库查询相同记录。
    ```sql
    SELECT * FROM test_table WHERE id = 1;
    ```
    <strong>预期结果</strong>：目标端应在短时间内（取决于网络及配置）同步到该条记录，且数据内容一致。

3.  <strong>延迟监控</strong>：
    在KFSMC或命令行中监控 `appliedLatency` 指标，确保延迟在可接受范围内。

## 5. 常见问题与最佳实践

### 5.1 高频问题排查（FAQ）

### Q：升级前是否必须停止源端和目标端的同步服务？如何安全停止？
A：是的，必须停止。建议先停止目标端（Slave）同步，再停止源端（Master）或Extract服务。使用 `fsrepctl stop` 命令停止，并确认状态变为 `OFFLINE` 后再进行文件替换，避免文件占用导致升级失败。

### Q：如果源端是旧版本，目标端升级后出现版本不匹配报错如何处理？
A：KFS要求源端和目标端的Replicator版本严格一致。请检查源端KFS版本，并将目标端降级或源端升级至相同版本。版本不一致可能导致协议不兼容，无法建立KUFL连接。

### Q：升级后KFSMC登录失败或无法连接后端服务，可能的原因有哪些？
A：常见原因包括：1. KFSMC服务未启动；2. `config.properties` 中的 `nodeId` 或 `groupId` 配置错误；3. 防火墙阻断了管控平台（8089）或服务中心（8090）端口。请检查服务状态及网络连通性。

### Q：同步服务启动后状态不是“Online”，而是“Stopped”或“Error”，如何查看日志定位？
A：请查看 `fsrepsvc.log` 和 `replicator-user.log`。`fsrepsvc.log` 记录服务框架状态，`replicator-user.log` 记录同步任务详细错误。常见错误包括License无效、JDBC驱动缺失或数据库连接失败。

### Q：升级过程中是否需要重新配置同步链路（Extract/Replicator参数）？
A：通常情况下，升级文件覆盖后，原有的 `flysync.ini` 配置会保留，无需重新配置。但需确认 `flysync.ini` 中的 `install-directory` 和 `profile-script` 路径在新版本中依然有效。若升级涉及大版本跨越，建议对比新旧版本的配置模板，检查是否有新增或废弃的参数。

### 5.2 升级最佳实践建议

💡 <strong>建议</strong>：在正式环境升级前，务必在测试环境中进行全流程演练，包括备份、停止、升级、启动及数据验证，确保升级脚本和步骤的可行性。

💡 <strong>建议</strong>：升级后，建议保留旧版本的安装包和配置文件备份至少一周，以便在出现严重兼容性问题时能快速回滚。虽然本文档未提供具体回滚脚本，但通过恢复备份的 `flysync.ini` 和 `license.dat` 并重启旧版本服务，通常可实现快速恢复。

💡 <strong>建议</strong>：定期检查 `failure_record_file.log`，该文件记录了同步过程中失败的数据记录，有助于在升级后快速定位数据一致性问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
