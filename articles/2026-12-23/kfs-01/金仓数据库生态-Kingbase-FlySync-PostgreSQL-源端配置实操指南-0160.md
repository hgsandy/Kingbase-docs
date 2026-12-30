# 金仓数据库生态｜Kingbase FlySync PostgreSQL 源端配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f1efd3c8-b653-450e-8324-727d9e4a7f15.webp)

本文档面向已采购电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的 DBA 和运维工程师，提供在 PostgreSQL 作为源端环境下的完整配置指南。操作目标是通过调整源端数据库参数及配置 KFS 核心文件，建立稳定的数据同步链路。适用环境为 PostgreSQL 单机部署场景，KFS 服务端与 PostgreSQL 源端位于同一或可互通的网络节点。

## 操作目标与环境准备

在开始配置前，需明确 KFS 作为独立于数据库运行的数据同步软件，负责捕获源端变更并同步至目标端，不承载业务数据存储与查询。本次操作旨在配置 KFS 以 PostgreSQL 为源端（Master），确保同步服务能正确解析数据库日志并建立连接。

<strong>准备事项：</strong>
1. 确认 PostgreSQL 数据库服务已正常运行，且版本在 KFS 支持的范围内。
2. 准备具有 root 权限的安装用户，以及具有数据库管理员权限的 PostgreSQL 用户（用于后续同步账号创建）。
3. 确保服务器间网络互通，特别是 KFS 管控端口（默认 8089）与数据库端口之间的连通性。
4. 下载对应版本的 KFS 安装包，并解压至目标服务器。

## PostgreSQL 源端数据库参数调整

KFS 通过解析 PostgreSQL 的 WAL（Write-Ahead Logging）日志来捕获数据变更，因此源端数据库必须开启相应的日志记录功能。虽然具体参数值可能因 PostgreSQL 版本略有差异，但核心原则是确保日志级别足以支持逻辑或物理复制所需的元数据捕获。

<strong>关键配置步骤：</strong>

1.  <strong>修改 `kingbase.conf` 参数</strong>：
    需确保数据库开启了足够的 WAL 记录级别。通常建议将 `wal_level` 设置为 `replica` 或更高，以保留足够的元数据供 KFS 提取。同时，建议开启 `wal_log_hints`，以便 KFS 能更准确地识别数据页变更，减少不必要的同步开销。

    ```ini
    # 在 kingbase.conf 中配置
    wal_level = replica
    wal_log_hints = on
    max_wal_senders = 10  # 确保有足够的发送者连接供 KFS 使用
    ```

2.  <strong>修改 `sys_hba.conf` 认证配置</strong>：
    KFS 需要以特定用户连接数据库进行元数据读取。需在 `sys_hba.conf` 中添加允许 KFS 同步用户从指定 IP 连接的规则。

    ```text
    # 允许 KFS 同步用户从特定网段连接
    host    replication    sync_user    DB_HOST/24    md5
    host    all            sync_user    DB_HOST/24    md5
    ```

3.  <strong>重载配置</strong>：
    修改参数后，无需重启数据库即可生效部分参数，但建议在执行关键配置后重载配置以确保稳定。

    ```bash
    # 执行 SQL 重载配置
    SELECT pg_reload_conf();
    ```

<strong>预期结果</strong>：数据库日志级别已提升，能够记录足够的 WAL 信息，且同步用户具备合法的连接权限。

## KFS 源端服务配置 (`flysync.ini`)

KFS 的核心配置集中在 `flysync.ini` 文件中。在 PostgreSQL 源端场景中，该服务角色必须定义为 `master`，并正确指向源数据库的连接信息。

<strong>配置步骤：</strong>

1.  <strong>定位配置文件</strong>：
    在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 文件。

2.  <strong>填写基础参数</strong>：
    在 `[defaults]` 段中配置安装目录、RMI 端口及 HA 集群模式（若启用高可用）。

    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    repl_ha_cluster_mode=true
    ```

3.  <strong>配置 PostgreSQL 源端段</strong>：
    新建一个段，名称可自定义（如 `[pg_source]`），但必须包含以下关键键值：
    -   `role=master`：标识该服务为源端。
    -   `datasource-type=postgresql`：指定数据源类型为 PostgreSQL。
    -   `replication-host`：填写 PostgreSQL 数据库的实际 IP 地址。
    -   `replication-port`：填写数据库端口，默认为 5432。
    -   `replication-user`：填写具备读取权限的同步用户。
    -   `kufl-port`：KFS 内部通信端口，默认 3112。

    ```ini
    [pg_source]
    role=master
    master=DB_HOST
    members=DB_HOST
    kufl-port=3112
    replication-host=DB_HOST
    replication-port=5432
    replication-user=sync_user
    replication-password=<your_password>
    datasource-type=postgresql
    # 注意：若需指定特定的 pg 配置文件路径，可在此处添加 datasource-pg-conf
    ```

<strong>预期结果</strong>：`flysync.ini` 文件保存成功，语法结构符合 KFS 解析规范，所有必填项均已填写。

## 启动验证与测试

配置完成后，需通过 KFS 提供的管理工具进行校验和启动，确保服务状态正常。

<strong>验证步骤：</strong>

1.  <strong>校验配置文件</strong>：
    使用 `fspm validate` 命令检查 `flysync.ini` 的语法和参数合法性。此命令不带任何安装包或目录参数，仅校验当前环境下的配置。

    ```bash
    # 执行校验
    fspm validate
    ```

    <strong>预期结果</strong>：若输出 `Validation passed` 或类似成功提示，说明配置无误。若有错误，请根据提示修正 `flysync.ini`。

2.  <strong>安装服务</strong>：
    校验通过后，执行安装命令将配置写入系统环境。

    ```bash
    fspm install
    ```

3.  <strong>启动同步服务</strong>：
    复制有效的 `license.dat` 到安装目录后，启动 replicator 服务。

    ```bash
    # 启动服务
    replicator start
    ```

4.  <strong>检查服务状态</strong>：
    使用 `fsrepctl` 命令查看服务状态。重点关注 `state` 字段。

    ```bash
    # 查看服务状态
    fsrepctl services
    ```

    <strong>预期结果</strong>：
    -   服务状态应显示为 `state: ONLINE`。
    -   若显示 `ERROR`，请检查 `fsrepsvc.log` 日志文件，排查网络连接或数据库认证问题。
    -   可通过 `appliedLastSeqno` 的增长和 `appliedLatency` 来确认数据同步是否正在发生。

## 常见问题排查

### Q：KFS 源端配置中 `role` 参数应该填什么？
A：在 PostgreSQL 作为源端的场景下，`role` 必须填写为 <strong>`master`</strong>。这是 KFS 识别源端角色的关键标识，填错会导致服务无法启动或角色冲突。

### Q：PostgreSQL 源端的 `datasource-type` 如何设置？
A：`datasource-type` 应设置为 <strong>`postgresql`</strong>（注意小写，具体以 KFS 当前版本支持的枚举值为准）。这告诉 KFS 使用 PostgreSQL 专用的解析器和日志捕获逻辑。

### Q：配置 `flysync.ini` 时 `replication-user` 需要什么样的数据库权限？
A：该用户需要具有 <strong>`LOGIN`</strong> 权限，并且通常需要具备读取系统目录和 WAL 日志的权限。在 PostgreSQL 中，通常授予 `REPLICATION` 角色或特定的系统表读取权限。建议创建专用的同步用户，避免使用 `postgres` 超级用户。

### Q：修改 PostgreSQL 参数后需要重启数据库吗？
A：不一定。像 `wal_level` 这样的参数在修改 `kingbase.conf` 后，可以通过 `SELECT pg_reload_conf();` 动态重载生效，无需重启数据库进程。但建议在业务低峰期操作，以防万一。

### Q：如何确认 KFS 源端服务已正常启动？
A：执行 `fsrepctl services` 命令，观察输出中对应服务的 `state` 字段。若为 <strong>`state: ONLINE`</strong>，则表明服务已启动且基本连接正常。若为 `OFFLINE` 或 `ERROR`，需结合 `fsrepsvc.log` 日志进一步排查。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
