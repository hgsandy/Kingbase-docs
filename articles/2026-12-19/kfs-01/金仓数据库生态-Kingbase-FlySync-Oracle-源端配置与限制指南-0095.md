# 金仓数据库生态｜Kingbase FlySync Oracle 源端配置与限制指南

本文档指导运维工程师将 Oracle 数据库配置为电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的源端。KFS 支持基于 Oracle 的实时数据同步，配置核心在于确保 Oracle 端日志挖掘开启及 KFS 源端服务（master 角色）参数正确。需注意，KFS 对 Oracle 源端存在特定的功能边界，包括不支持超过 110 列的无主键宽表、不支持压缩表解析以及表名长度限制。

## 1. 适用场景与环境

本指南适用于需要将 Oracle 数据库数据实时同步至目标库（如 KingbaseES 或其他主流数据库）的场景。操作环境需满足以下基础条件：

1.  <strong>网络连通性</strong>：运行 KFS 源端服务的服务器必须与 Oracle 数据库服务器网络互通，且能访问 Oracle 监听端口。
2.  <strong>权限要求</strong>：需具备 Oracle 数据库的系统管理员权限（如 `sysdba`）以开启归档和日志挖掘；同时需具备 KFS 安装目录的读写权限。
3.  <strong>版本适配</strong>：KFS 支持 Oracle 作为源端，但不同版本对源端表结构的解析能力存在差异。需确保源端表结构符合当前版本的解析能力要求。

## 2. 环境准备与前置检查

在开始配置之前，必须对源端环境进行严格检查，以避免因环境不满足导致同步链路启动失败或数据解析异常。

### 2.1 版本适配性与功能限制

KFS 对 Oracle 源端存在明确的功能边界。若源端包含以下类型的表，KFS 可能无法正确解析或同步：

*   <strong>宽表限制</strong>：不支持超过 <strong>110 列</strong> 的无主键宽表解析。若源端存在此类表，需评估是否需要在同步前进行表结构拆分或调整同步策略。
*   <strong>压缩表限制</strong>：不支持 Oracle 压缩表的解析。若源端大量使用压缩表，需确认目标端是否接受全量数据或考虑在同步前解压缩。
*   <strong>表名长度限制</strong>：不支持表名长度超过 <strong>30 字符</strong> 的表。Oracle 允许更长的标识符，但 KFS 在此类场景下存在解析瓶颈。

<strong>建议</strong>：在规划同步任务前，先对 Oracle 源端进行对象扫描，识别出上述三类“受限对象”。对于受限对象，可考虑通过视图映射、物化视图或应用层改造等方式规避，或在 KFS 配置中排除这些对象。

### 2.2 Oracle 源端数据库配置要求

KFS 通过读取 Oracle 的 Redo Log 或 Archive Log 实现 CDC（变更数据捕获）。因此，Oracle 数据库必须处于以下状态：

1.  <strong>归档模式</strong>：Oracle 数据库必须运行在 ARCHIVELOG 模式下，确保 Redo Log 能自动归档供 KFS 读取。
2.  <strong>补充日志</strong>：建议开启最小补充日志（Minimum Supplemental Logging），以确保捕获的数据包含足够的行标识信息。
3.  <strong>用户授权</strong>：需为 KFS 创建一个专用的同步用户，并授予必要的查询权限。

### 2.3 前置检查清单

在执行任何配置前，请确认以下事项：

*   [ ] Oracle 数据库已开启归档模式。
*   [ ] 网络防火墙已放行 KFS 服务器到 Oracle 服务器的数据库端口。
*   [ ] 已确认源端无超过 110 列的无主键宽表、无压缩表、无超长表名（或已制定规避方案）。

## 3. 安装部署（源端 KFS 服务）

KFS 源端服务通常以 `master` 角色运行。以下为标准命令行形态的安装步骤。

### 3.1 KFS 源端服务安装

1.  <strong>解压安装包</strong>：
    将 KFS 安装包解压至指定目录，例如 `/opt/kfs/install`。

2.  <strong>编写配置文件</strong>：
    在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 文件。<strong>注意：KFS 的配置写在 `flysync.ini` 的 `[defaults]` 段，由 `fspm install` 更新 profile-script，无需手动 export 环境变量。</strong>

    以下是一个基础的 `flysync.ini` 模板，需根据实际环境修改 IP、端口及认证信息：

    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    repl_ha_cluster_mode=true
    # 此处仅展示源端 master 集群相关配置示例，实际 HA 配置需严格遵循拓扑约束
    repl_ha_master_cluster_group_id=kfsha_source
    repl_ha_master_cluster_server_lists=DB_HOST:8081::100

    [oracle_master]
    role=master
    master=DB_HOST
    members=DB_HOST
    kufl-port=3112
    replication-host=DB_HOST
    replication-port=1521
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=oracle
    # 其他 Oracle 特定配置项需根据版本文档补充
    ```

    ⚠️ <strong>警告</strong>：`replication-password` 为敏感信息，生产环境中建议通过加密存储或环境变量注入方式管理，避免明文硬编码在配置文件中。

3.  <strong>校验配置</strong>：
    执行以下命令校验 `flysync.ini` 语法是否正确：

    ```bash
    fspm validate
    ```

    预期结果：命令执行后无报错信息，提示校验通过。

4.  <strong>安装服务</strong>：
    执行安装命令，将配置写入系统并创建服务脚本：

    ```bash
    fspm install
    ```

5.  <strong>部署 License</strong>：
    将获取的 `license.dat` 文件复制到 KFS 的安装目录：

    ```bash
    cp license.dat /opt/kfs/install/
    ```

6.  <strong>启动服务</strong>：
    启动 KFS 源端服务：

    ```bash
    replicator start
    ```

### 3.2 验证 KFS 服务状态

启动后，需验证服务是否成功上线并处于在线状态。

执行以下命令查看服务状态：

```bash
fsrepctl services
```

或针对特定服务名查看状态：

```bash
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
在输出中应能看到对应服务的 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log` 获取详细错误原因。

## 4. 配置步骤

### 4.1 Oracle 数据库级配置（日志挖掘与授权）

由于不同 Oracle 版本及 KFS 版本的细微差异，具体的 SQL 语句可能有所不同。以下列出<strong>通用配置原则</strong>，具体命令请参照 [Oracle 官方文档](https://docs.kingbase.com.cn/cn/KES-V9R1C10/application/application-develop-guide/kes-vs-oracle/)及 KFS 对应版本的部署手册。

1.  <strong>开启归档模式</strong>（若未开启）：
    需以 `sysdba` 登录，将数据库置于 mount 状态并开启归档。

2.  <strong>创建同步用户并授权</strong>：
    创建一个用于 KFS 连接 Oracle 的用户，并授予必要的权限。通常包括：
    *   `CONNECT` 角色
    *   `RESOURCE` 角色
    *   对 `V_$DATABASE`, `V_$ARCHIVED_LOG`, `V_$LOGMNR_CONTENTS` 等动态性能视图的 `SELECT` 权限。
    *   对需要同步的表或 Schema 的 `SELECT` 权限。

    <strong>建议</strong>：遵循最小权限原则，仅授予 KFS 同步所需的最低权限，避免授予 `DBA` 等高危权限。

3.  <strong>开启补充日志</strong>：
    执行以下命令开启最小补充日志：

    ```sql
    ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
    ```

### 4.2 KFS 源端服务参数配置

在 `flysync.ini` 中，源端服务的角色必须配置为 `master`。关键参数说明如下：

*   `role=master`：标识该服务为源端主节点。
*   `replication-host`：Oracle 数据库的主机 IP 或域名。
*   `replication-port`：Oracle 数据库的监听端口（默认通常为 1521）。
*   `replication-user`：在 Oracle 中创建的同步专用用户名。
*   `replication-password`：同步用户的密码。
*   `datasource-type=oracle`：指定数据源类型为 Oracle。

<strong>建议</strong>：若源端 Oracle 数据库位于内网，且 KFS 服务器与 Oracle 之间经过代理，需在 `replication-host` 中配置代理地址，或在网络层确保直连可达。

## 5. 验证测试

配置完成后，需进行连通性和同步链路的验证。

### 5.1 连通性验证

1.  <strong>检查服务状态</strong>：
    确保 KFS 源端服务状态为 `ONLINE`。

2.  <strong>检查日志</strong>：
    查看 `fsrepsvc.log`，确认是否有与 Oracle 数据库建立连接的日志记录。若出现连接拒绝或认证失败，请检查 `replication-host`、`replication-port` 及用户密码是否正确。

### 5.2 同步链路验证

1.  <strong>创建同步任务</strong>：
    在 KFS 管控平台或通过命令行创建同步任务，指定源端为 Oracle，目标端为 KingbaseES（或其他目标库）。

2.  <strong>启动同步</strong>：
    启动同步任务，观察同步进度。

3.  <strong>验证数据一致性</strong>：
    *   <strong>全量同步</strong>：确认全量数据是否完整迁移至目标端。
    *   <strong>增量同步</strong>：在 Oracle 源端插入测试数据，观察目标端是否实时出现相同数据。
    *   <strong>延迟监控</strong>：通过 KFS 监控界面或 `fsrepctl` 命令查看 `appliedLatency`，确认同步延迟在可接受范围内。

<strong>预期结果</strong>：
*   目标端能成功接收来自 Oracle 的全量及增量数据。
*   同步状态稳定，无频繁报错。
*   数据延迟低，符合业务预期。

## 6. 常见问题

### Q：KFS 对 Oracle 源端的表结构有哪些硬性限制？
A：在 V002R002C004 等版本中，KFS 不支持超过 110 列的无主键宽表解析，不支持压缩表解析，且不支持表名长度超过 30 字符的表。若源端存在此类表，同步任务可能会报错或跳过。

### Q：配置 KFS 源端时，`replication-host` 等参数分别代表什么含义？
A：`replication-host` 是 Oracle 数据库的 IP 地址；`replication-port` 是 Oracle 监听端口；`replication-user` 和 `replication-password` 是用于连接 Oracle 进行日志挖掘的专用用户名和密码。

### Q：为什么 KFS 无法解析超过 110 列的 Oracle 表？
A：这是 KFS 当前版本在解析 Oracle Redo Log 时的技术限制。超过 110 列的宽表可能导致解析器内存溢出或元数据解析失败。建议对宽表进行拆分或仅在目标端使用宽表结构，源端同步时排除该表。

### Q：Oracle 源端开启日志挖掘需要哪些最低权限用户？
A：需要创建一个具有 `CONNECT`, `RESOURCE` 角色的用户，并授予其对动态性能视图（如 `V_$DATABASE`, `V_$ARCHIVED_LOG` 等）的 `SELECT` 权限。具体权限要求请参考 KFS 官方文档。

### Q：如何验证 KFS 源端服务已成功连接至 Oracle 数据库？
A：首先通过 `fsrepctl services` 确认服务状态为 `ONLINE`。其次，检查 `fsrepsvc.log` 日志中是否有“Connected to Oracle”或类似成功连接的信息。最后，通过执行一个简单的同步任务并观察目标端数据变化来验证端到端链路。

## 7. 最佳实践

<strong>建议</strong>：
1.  <strong>定期清理归档日志</strong>：KFS 依赖 Oracle 归档日志进行同步，需确保 Oracle 归档目录空间充足，并配置合理的归档保留策略，避免因磁盘满导致同步中断。
2.  <strong>监控同步延迟</strong>：在生产环境中，务必配置对 `appliedLatency` 的监控告警。若延迟超过阈值，应及时排查网络、源端负载或目标端写入性能问题。
3.  <strong>灰度发布同步任务</strong>：对于核心业务，建议先对少量非关键表进行同步测试，验证链路稳定性和数据一致性后，再逐步扩大同步范围。
4.  <strong>备份配置</strong>：定期备份 `flysync.ini` 和 `license.dat` 文件，以便在服务器故障时快速恢复同步服务。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
