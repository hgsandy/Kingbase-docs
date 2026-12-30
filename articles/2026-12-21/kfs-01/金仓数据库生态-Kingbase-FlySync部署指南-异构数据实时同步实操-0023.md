# 金仓数据库生态｜Kingbase FlySync部署指南：异构数据实时同步实操

本指南面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操手册。我们将以<strong>Oracle迁移至金仓数据库（KingbaseES）</strong>为例，演示如何搭建实时CDC（Change Data Capture）同步链路。

<strong>操作目标</strong>：完成KFS基础环境安装、服务组件启动，并配置从Oracle源端到KingbaseES目标端的异构数据实时同步。
<strong>适用场景</strong>：数据库平滑迁移、同城/异地灾备、应用上云数据同步。
<strong>适用环境</strong>：Linux操作系统（CentOS/RedHat/Ubuntu等），确保源端与目标端网络互通。

## 环境准备与前置检查

在开始安装前，需确认源端数据库已开启必要的日志解析功能，这是KFS实现增量同步的技术基础。

1.  <strong>源端配置（以Oracle为例）</strong>：
    *   确认数据库处于<strong>归档模式（Archive Log）</strong>。
    *   开启<strong>最小附加日志（Supplemental Logging）</strong>，确保KFS能解析出完整的变更数据。
    *   创建专用的同步用户（如`sync_user`），并授予相应的查询和日志读取权限。

2.  <strong>目标端配置（以KingbaseES为例）</strong>：
    *   确保目标库版本兼容（如V8R3或V9R1）。
    *   准备足够的存储空间以接收全量搬迁数据及后续增量数据。

3.  <strong>网络与端口检查</strong>：
    *   确保KFS服务器能访问源端数据库端口（如Oracle 1521）。
    *   <strong>关键端口白名单</strong>：
        *   <strong>11000</strong>：RMI服务默认端口，用于服务间通信。
        *   <strong>3112</strong>：KUFL服务默认端口，用于日志解析传输。
        *   <strong>8089</strong>：管控平台默认HTTP端口。
        *   <strong>8090</strong>：服务中心默认端口。
        *   <strong>8091</strong>：比对服务默认端口。
    *   ⚠️ <strong>警告</strong>：请确保防火墙已放行上述端口，避免服务启动后无法监听或跨节点通信失败。

## 安装部署流程

KFS采用解压即用模式，核心组件包括管理服务（Manager）、管控平台（Console）和比对服务（Compare）。请严格按照以下顺序执行。

### 步骤1：解压安装包

将安装包上传至服务器，并在安装用户（如`kfs`）的 `$HOME` 目录下执行解压。

```bash
# 假设安装包名为 kfs_install_package.tar.gz
tar -zxvf kfs_install_package.tar.gz
```

<strong>预期结果</strong>：当前目录下生成 `bin`、`conf`、`lib` 等标准目录结构。

### 步骤2：编写基础配置文件

KFS的核心配置位于 `flysync.ini`。在安装目录下创建该文件，并配置默认参数。这是后续服务启动的基础。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112
```

<strong>预期结果</strong>：`flysync.ini` 文件生成，包含基本的安装路径和通信端口配置。

### 步骤3：校验配置

使用官方工具 `fspm` 对配置文件进行语法和逻辑校验。此步骤不带任何额外参数，仅校验当前目录下的 `flysync.ini`。

```bash
cd /opt/kfs/install/bin
./fspm validate
```

<strong>预期结果</strong>：控制台输出 `Validation passed` 或类似成功提示。若失败，请根据报错信息修正 `flysync.ini`。

### 步骤4：执行安装与服务初始化

执行安装命令，将配置写入系统环境，并启动核心服务。

```bash
# 执行安装，更新 profile-script
./fspm install

# 启动 Replicator 核心同步服务
./replicator start
```

<strong>预期结果</strong>：
1. `fspm install` 执行后，`~/.bash_profile` 中应包含 KFS 的环境变量。
2. `replicator start` 执行后，后台进程启动。

### 步骤5：验证服务状态

使用 `fsrepctl` 工具检查服务是否正常运行。

```bash
./fsrepctl services
```

<strong>预期结果</strong>：输出列表中，核心服务的 `state` 字段应显示为 <strong>ONLINE</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log`。

## 配置异构同步链路

以 <strong>Oracle 19c (源) -> KingbaseES V9 (目标)</strong> 为例，配置具体的同步拓扑。

### 步骤1：配置源端（Oracle Master）

在 `flysync.ini` 中新增 `[oracle_master]` 段，定义源端连接信息及日志解析参数。

```ini
[oracle_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<您的密码>
datasource-type=oracle
enable-heterogeneous-master=true
# 指定同步范围，例如同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 设置源端 ServerId，需唯一
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：配置完成，定义了源端连接串及同步对象范围。

### 步骤2：配置目标端（KES Slave）

新增 `[kes_slave]` 段，定义目标端连接信息。

```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<您的密码>
datasource-type=kingbase
```

<strong>预期结果</strong>：配置完成，定义了目标端连接及与源端的关联关系。

### 步骤3：启动同步任务

配置完成后，重启 Replicator 服务以加载新配置。

```bash
./replicator restart
```

<strong>预期结果</strong>：服务重启成功，日志中应出现初始化连接源端和目标端的记录。

## 验证与测试

部署完成后，必须通过以下步骤验证同步链路的连通性和数据一致性。

### 1. 链路连通性验证

在管控平台（Console，默认访问 http://<KFS_IP>:8089）或命令行中测试连接。

*   <strong>操作</strong>：在 Console 界面点击“数据源管理”，分别测试 Oracle 和 KingbaseES 的连接。
*   <strong>预期结果</strong>：显示“连接成功”。若失败，请检查 `replication-host` 和 `replication-port` 是否正确，以及防火墙策略。

### 2. 全量搬迁与增量同步验证

KFS 支持<strong>全量初始搬迁与增量同步无缝衔接</strong>。

*   <strong>操作</strong>：
    1.  在 Console 创建同步任务，选择“全量+增量”模式。
    2.  在源端 Oracle 插入测试数据。
    3.  观察目标端 KingbaseES 数据是否实时出现。
*   <strong>预期结果</strong>：
    *   全量数据搬迁过程中，新产生的增量数据会被 KFS 捕获并追加到目标端。
    *   在 `fsrepctl services` 输出中，看到 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

### 3. 一致性比对验证

利用 KFS 内置的比对服务（Compare，默认端口 8091）验证数据一致性。

*   <strong>操作</strong>：运行一次比对任务。
*   <strong>预期结果</strong>：比对结果显示“一致”，无差异记录。若存在差异，KFS 支持将出错数据单独保存，便于二次修复和搬迁。

## 常见问题排查

<strong>Q: 同步服务启动失败，日志报错端口占用？</strong>
<strong>A:</strong> 检查 `rmi-port` (默认11000) 和 `kufl-port` (默认3112) 是否被其他进程占用。修改 `flysync.ini` 中的端口配置，并重启服务。

<strong>Q: 源端是 Oracle，提示无法解析日志？</strong>
<strong>A:</strong> 确认 Oracle 是否开启归档模式及最小附加日志。同时检查 KFS 版本是否支持当前 Oracle 版本（如 10g-19c）。

<strong>Q: 全量搬迁完成后，增量数据未同步？</strong>
<strong>A:</strong> 检查 `replication-port` 配置是否正确，确认源端日志未过期。尝试重启同步任务，观察 `fsrepsvc.log` 中的错误码。

<strong>Q: 管控平台（Console）无法访问？</strong>
<strong>A:</strong> 检查防火墙是否放行 Console 默认端口（8089）。确认 `fsconsole` 服务是否已成功启动（`state: ONLINE`）。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议启用<strong>高可用（HA）部署</strong>模式。

*   <strong>原因</strong>：KFS 支持多节点集群部署，通过 `repl_ha_cluster_mode=true` 启用 HA。当主节点故障时，备用节点可自动接管，避免单点故障导致同步中断。
*   <strong>注意</strong>：HA 配置需确保至少 2 台机器 + 1 个虚拟节点，且节点间网络低延迟。

💡 <strong>建议</strong>：定期运行<strong>一致性比对任务</strong>。

*   <strong>原因</strong>：KFS 具备断点续传和高容错能力，但在网络抖动或极端故障下，定期比对能确保数据零丢失。比对服务（Compare）能发现细微差异并支持修复，保障数据质量。

💡 <strong>建议</strong>：监控同步延迟与吞吐量。

*   <strong>原因</strong>：通过管控平台实时监控 `appliedLatency` 和流转数据量。若延迟突然升高，可能是源端日志解析压力大或网络拥塞，需及时介入排查，避免数据积压影响业务实时性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
