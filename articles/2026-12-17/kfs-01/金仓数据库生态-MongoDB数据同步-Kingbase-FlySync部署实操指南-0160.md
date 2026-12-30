# 金仓数据库生态｜MongoDB数据同步：Kingbase FlySync部署实操指南

本文档旨在指导已采购 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师，完成从 MongoDB 到 KingbaseES 的实时数据同步部署。KFS 目前支持 MongoDB 作为异构数据源，该功能在 V5、V6 版本中处于 POC（概念验证）阶段。

<strong>⚠️ 警告</strong>：由于 MongoDB 同步功能处于 POC 阶段，可能存在未覆盖的边缘 Case 或类型映射限制。请务必在测试环境中充分验证核心业务场景后，再迁移至生产环境。本文提供的配置参数为通用框架，具体 JSON/XML 模板及详细参数请以官方最新技术资料为准。

## 操作目标与适用环境

本指南的操作目标是完成 KFS 对 MongoDB 数据源的接入配置，实现从 MongoDB 到 KingbaseES 的实时数据同步。

<strong>适用环境要求：</strong>
- <strong>KFS 版本</strong>：V5 或 V6 版本。
- <strong>源端数据库</strong>：MongoDB 4.4 及以上版本。
- <strong>目标端数据库</strong>：KingbaseES（KES）。
- <strong>操作系统</strong>：CentOS 7/8 或 Ubuntu 18.04 及以上。

<strong>核心注意</strong>：KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询。在开始部署前，请确保源端 MongoDB 与目标端 KES 的网络连通性，以及 KFS 服务器与两端数据库的端口可达性。

## 环境准备

在部署 KFS 之前，必须完成以下前置检查，以确保同步链路的稳定性。

1.  <strong>系统依赖检查</strong>：
    确保 KFS 服务器已安装 Java 运行环境（通常推荐 JDK 8 或 11）。检查磁盘空间，确保 `/opt/kfs` 目录所在分区有足够的空间用于日志存储和数据缓存。

2.  <strong>源端 MongoDB 配置</strong>：
    KFS 依赖 MongoDB 的 Oplog 实现变更数据捕获（CDC）。
    - <strong>开启 Oplog</strong>：确认 MongoDB 已开启 Oplog 功能（默认开启，但需检查窗口大小）。
    - <strong>网络端口</strong>：确保 KFS 服务器可以访问 MongoDB 的默认端口（如 27017）。
    - <strong>用户权限</strong>：创建一个具有读取 Oplog 权限的同步用户（`sync_user`），避免使用 root 账号。

3.  <strong>目标端 KES 配置</strong>：
    - 创建用于接收同步数据的 Schema 和用户。
    - 确保目标表结构已创建，或配置 KFS 支持自动建表（若支持）。

4.  <strong>KFS 服务安装</strong>：
    确保 KFS Server 端已安装并启动。若 MongoDB 与 KFS 不在同一台机器，需安装并启动 KFS Agent 端。

## 安装部署

KFS 的安装采用标准命令行形态，分为 Server 端和 Agent 端（如需）。

### 步骤1：安装 KFS Server 端

1.  <strong>解压安装包</strong>：
    将安装包解压至安装用户 $HOME 目录。
    ```bash
    tar -zxvf kfs_vX.X.X.tar.gz
    ```
    <strong>预期结果</strong>：解压成功，生成 `kfs` 或类似名称的安装目录。

2.  <strong>编写配置文件</strong>：
    在安装目录下创建或编辑 `flysync.ini` 文件。此文件是 KFS 的核心配置，需包含默认服务、源端（MongoDB）和目标端（KES）的连接信息。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # 其他默认配置...
    ```

3.  <strong>校验配置</strong>：
    执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无报错信息，提示校验通过。

4.  <strong>安装服务</strong>：
    执行安装命令，将配置写入系统环境。
    ```bash
    fspm install
    ```

5.  <strong>部署 License</strong>：
    将 `license.dat` 文件复制到 `install-directory` 下。

6.  <strong>启动服务</strong>：
    启动 replicator 服务。
    ```bash
    replicator start
    ```

7.  <strong>验证服务状态</strong>：
    使用 `fsrepctl` 检查服务状态。
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log`。

### 步骤2：安装 KFS Agent 端（可选）

若 MongoDB 与 KFS Server 同机部署，可跳过此步。若异构部署，需在 MongoDB 所在服务器安装 Agent。
1.  解压 Agent 安装包。
2.  配置 `flysync.ini`，指定 Agent 角色和 Server 端连接地址。
3.  执行 `fspm install` 和启动命令。

## 配置步骤

KFS 的配置核心在于 `flysync.ini` 中的源端和目标端数据源定义，以及同步任务的映射规则。

### 步骤1：配置源端数据源（MongoDB）

在 `flysync.ini` 中定义 MongoDB 数据源。由于 MongoDB 支持处于 POC 阶段，具体参数名称需参考官方模板，以下为通用结构示例：

```ini
[mongodb_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=27017
replication-user=sync_user
replication-password=<占位符>
datasource-type=mongodb
# 注意：具体 MongoDB 特有参数（如 Oplog 窗口配置）需查阅官方文档
enable-heterogeneous-master=true
```

<strong>⚠️ 警告</strong>：密码等敏感信息建议使用加密配置或环境变量，避免明文存储。

### 步骤2：配置目标端数据源（KES）

定义 KingbaseES 目标端连接信息：

```ini
[kes_target]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

### 步骤3：创建同步任务

在管理控制台或通过配置文件定义同步任务（Job）。
- <strong>映射关系</strong>：指定 MongoDB 的 Collection 到 KES 的 Table 的映射。
- <strong>同步模式</strong>：选择 CDC 模式（基于 Oplog 的实时同步）。
- <strong>验证方法</strong>：保存配置后，执行 `fspm validate` 确保无语法错误。

<strong>💡 建议</strong>：对于嵌套 JSON 字段，建议在目标 KES 中使用 `JSONB` 类型接收，或在 ETL 层进行扁平化处理，以避免 POC 阶段可能出现的类型映射错误。

## 验证测试

配置完成后，需进行严格的验证测试，确保同步链路畅通且数据一致。

### 步骤1：启动同步任务

通过管理控制台或命令行启动同步任务。
<strong>预期结果</strong>：任务状态变为 "Running" 或 `state: ONLINE`。

### 步骤2：数据一致性校验

1.  <strong>插入测试数据</strong>：
    在 MongoDB 中插入一条测试文档。
2.  <strong>观察目标端</strong>：
    查询 KES 目标表，确认数据是否实时出现。
3.  <strong>检查延迟</strong>：
    查看 KFS 监控面板或日志，确认同步延迟在毫秒/秒级。
    ```bash
    fsrepctl status -service <服务名>
    ```
    <strong>预期结果</strong>：`appliedLastSeqno` 持续增长，`appliedLatency` 较低。

### 步骤3：故障恢复测试（可选）

模拟 MongoDB 或 KFS 服务重启，观察同步任务是否自动断点续传。
<strong>预期结果</strong>：服务恢复后，同步任务自动从断点继续，无数据丢失。

## 常见问题

### Q: 同步任务启动失败，提示连接 MongoDB 失败？
<strong>A:</strong> 检查 MongoDB Oplog 是否开启，网络防火墙是否放行 27017 端口。确认 `sync_user` 权限正确。

### Q: 数据同步延迟高？
<strong>A:</strong> 检查 MongoDB Oplog 窗口大小，确认 KFS Server 资源（CPU/内存/磁盘IO）是否成为瓶颈。

### Q: 特殊数据类型（如 ObjectId）同步报错？
<strong>A:</strong> POC 阶段可能存在类型映射限制，建议在目标 KES 中使用 String 类型接收，或在 ETL 层转换。

### Q: 如何查看同步日志？
<strong>A:</strong> 查看 `fsrepsvc.log`、`failure_record_file.log` 或 `replicator-user.log` 文件。

### Q: POC 阶段功能是否稳定？
<strong>A:</strong> POC 阶段可能存在未覆盖的边缘 Case，建议先在测试环境充分验证核心业务场景。

## 最佳实践

- <strong>Oplog 监控</strong>：定期监控 MongoDB Oplog 窗口，避免窗口过小导致同步中断。
- <strong>增量同步优先</strong>：首次全量后，确保后续操作依赖 CDC 机制，避免全量重复。
- <strong>测试先行</strong>：由于 MongoDB 支持为 POC，务必在预发环境验证所有数据类型的映射。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
