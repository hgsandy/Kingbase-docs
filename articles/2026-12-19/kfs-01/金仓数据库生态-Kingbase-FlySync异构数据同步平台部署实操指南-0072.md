# 金仓数据库生态｜Kingbase FlySync异构数据同步平台部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/fe072e2c-3768-4724-a4e6-d14263c124ed.webp)

## 1. 操作目标

本指南旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的数据库管理员（DBA）和运维工程师提供一套标准化的部署与验证流程。

<strong>适用场景</strong>：
- 异构数据库间的实时/增量数据同步（如 Oracle 到 KingbaseES，MySQL 到 PostgreSQL 等）。
- 同城/异地容灾搭建。
- 数据分析平台的数据集中分发。
- 数据库平滑升级替换或云迁移。

<strong>前置条件</strong>：
- 读者需具备目标源端数据库（Source）和目标端数据库（Target）的管理权限。
- 读者需拥有操作服务器的 root 或 sudo 权限。
- <strong>注意</strong>：KFS 是独立软件产品，不同于 KingbaseES 数据库，请勿混淆安装路径或配置项。

## 2. 环境准备

在开始安装前，请确保基础环境满足 KFS 的运行要求。KFS 基于 Java 运行环境，并依赖特定的系统库。

### 2.1 操作系统与 CPU 架构支持

KFS 具有良好的跨平台兼容性，支持以下主流环境：

| 类别 | 支持列表 |
| :--- | :--- |
| <strong>操作系统</strong> | 中标麒麟、银河麒麟、RedHat/CentOS、Ubuntu、Windows Server |
| <strong>CPU 架构</strong> | x86_64、龙芯 (LoongArch/MIPS)、飞腾 (ARM)、鲲鹏 (ARM) |

> <strong>注意</strong>：请确认操作系统内核版本符合 KFS 安装包内的依赖要求。若使用国产操作系统，建议优先使用官方认证的兼容版本。

### 2.2 软件依赖检查

KFS 核心组件（管控平台 Console、服务中心 Manager 等）通常依赖 Java 运行环境。

<strong>检查命令</strong>：
```bash
# 检查 Java 版本 (通常要求 JDK 1.8 或以上，具体以安装介质说明为准)
java -version
```

<strong>前置检查清单</strong>：
- [ ] 服务器时间同步正常（NTP 已配置），时区建议统一设置为 UTC 或 Asia/Shanghai。
- [ ] 防火墙已放行 KFS 组件间通信端口（具体端口见配置章节，若知识库召回不足，请预留常见 Java 应用端口段，如 8080-8090, 9090-9100 等，或参考具体部署手册）。
- [ ] 源端数据库已开启必要的日志模式（如 Oracle 需开启 Archive Log 和 Supplemental Logging）。

## 3. 安装部署

KFS 采用组件化架构，主要包含以下组件：
- <strong>Console</strong>：管控平台，提供 Web 管理界面。
- <strong>Manager</strong>：服务中心，负责任务调度、元数据管理。
- <strong>Replicator</strong>：同步程序，负责实际的数据抽取和投递。
- <strong>Compare</strong>：比对服务，负责数据一致性校验。

### 3.1 上传与解压

将 KFS 安装包上传至服务器指定目录（建议 `/opt/kingbase/flysync`）。

```bash
# 创建安装目录
mkdir -p /opt/kingbase/flysync
cd /opt/kingbase/flysync

# 解压安装包 (假设文件名为 flysync.tar.gz)
tar -zxvf flysync.tar.gz
```

<strong>预期结果</strong>：
目录中出现 `bin`, `conf`, `lib`, `logs` 等子目录。

### 3.2 初始化数据库元数据

KFS 需要依赖一个关系型数据库存储元数据（如任务配置、同步状态等）。虽然 KFS 可连接多种数据库，但通常建议使用 KingbaseES 或 MySQL 作为其元数据存储库。

<strong>操作步骤</strong>：
1. 准备元数据库账号 `kfs_meta_user`，密码 `StrongPassword123!`。
2. 执行 KFS 提供的初始化 SQL 脚本（位于 `scripts/db_init/` 目录下）。

```bash
# 示例命令 (请根据实际元数据库类型调整驱动和连接串)
java -cp lib/kfs-meta-client.jar com.kingbase.flysync.meta.InitMeta \
  -url jdbc:kingbase8://localhost:54321/flysync_meta \
  -username kfs_meta_user \
  -password StrongPassword123!
```

<strong>验证方法</strong>：
登录元数据库，检查是否存在 `kfs_` 开头的表结构。若表创建成功，则元数据初始化完成。

## 4. 配置步骤

### 4.1 关键配置文件说明

主要配置文件位于 `conf/` 目录下。

| 文件 | 用途 | 关键参数示例 |
| :--- | :--- | :--- |
| `manager.conf` | 服务中心配置 | 元数据库连接信息、管理端口 |
| `console.conf` | 管控平台配置 | Web 访问端口、管理员账号 |
| `replicator.conf` | 同步程序配置 | 源/目标连接信息、同步模式 |

### 4.2 配置服务中心 (Manager)

编辑 `conf/manager.conf`，配置元数据库连接。

```properties
# 元数据库连接
meta.db.url=jdbc:kingbase8://<元数据库IP>:<端口>/flysync_meta
meta.db.username=kfs_meta_user
meta.db.password=REDACTED

# 服务端口 (若知识库召回不足，请检查默认端口或自定义)
server.port=9090
```

### 4.3 配置管控平台 (Console)

编辑 `conf/console.conf`，设置 Web 访问地址。

```properties
# Web 访问端口
server.port=8080

# 管理员账号
admin.username=admin
admin.password=REDACTED
```

> <strong>警告</strong>：生产环境务必修改默认管理员密码，并配置 HTTPS。

### 4.4 版本适配性说明

- <strong>源端适配</strong>：KFS 支持 Oracle (10g-19c), MySQL (5.5-8.0), SQL Server, KingbaseES 等。请确保源端数据库驱动包（`lib/` 目录下）与源端版本匹配。
- <strong>目标端适配</strong>：支持 KingbaseES, 国产数据库, PostgreSQL, MySQL 等。
- <strong>注意</strong>：不同版本的 JDBC 驱动可能存在细微差异，建议从 KFS 官方提供的 `lib` 目录中选取对应版本的驱动。

## 5. 验证测试

部署完成后，通过以下步骤验证链路是否通畅。

### 5.1 服务启动验证

```bash
# 启动 Manager
./bin/start-manager.sh

# 启动 Console
./bin/start-console.sh

# 启动 Replicator (同步引擎)
./bin/start-replicator.sh
```

<strong>预期结果</strong>：
- 查看 `logs/manager.log`, `logs/console.log`, `logs/replicator.log`。
- 日志中无 `ERROR` 或 `Exception` 关键字，且出现 `Started successfully` 或 `Server started` 字样。

<strong>验证方法</strong>：
访问 `http://<服务器IP>:8080`，若能打开登录页面，说明管控平台启动成功。

### 5.2 同步链路验证

1. 登录管控平台，创建同步任务。
2. 配置源端和目标端连接信息。
3. 启动任务，观察任务状态。

<strong>关键检查点</strong>：
- <strong>状态</strong>：任务状态应为 `RUNNING`。
- <strong>延迟</strong>：监控面板显示同步延迟在秒级或亚秒级（取决于网络和数据量）。
- <strong>断点续传</strong>：模拟停止 Replicator 进程，重启后观察是否从断点继续，而非从头开始。

### 5.3 数据一致性比对

使用 KFS 内置的比对服务验证数据是否一致。

```bash
# 执行比对任务 (通过管控平台 UI 触发或调用 API)
# 示例：对比源表和目标表记录数及关键列哈希值
```

<strong>预期结果</strong>：
- 比对报告显示 `Consistency Check: Passed`。
- 不一致记录数为 0。

## 6. 常见问题

### Q1: 启动时报错 "Java version not supported"?
<strong>解决方案</strong>：检查 `java -version`。KFS 通常要求 JDK 1.8+。若安装了 OpenJDK 或 Oracle JDK，请确保主版本兼容。若使用国产操作系统，请确认安装了兼容的 JDK 包。

### Q2: 同步任务启动后，状态卡在 "INIT" 或 "STOPPED"?
<strong>解决方案</strong>：
1. 检查 `logs/replicator.log` 中的详细错误信息。
2. 确认源端数据库日志模式（Archive Log/Redo Log）已开启。
3. 确认网络防火墙是否放行了源/目标数据库端口及 KFS 组件端口。

### Q3: 如何查看同步延迟和吞吐量?
<strong>解决方案</strong>：
登录管控平台 (Console)，进入“监控”或“任务详情”页面。KFS 提供实时的延迟时间（秒/毫秒）和吞吐量（条/秒 或 KB/秒）图表。*注：具体数值受网络带宽和硬件配置影响，无固定标准值。*

### Q4: 比对服务报错 "Connection refused"?
<strong>解决方案</strong>：
检查 Compare 服务是否已启动。在 `conf/compare.conf` 中确认 Compare 服务的监听端口是否被占用，并检查元数据库连接是否正常。

### Q5: 异构同步中，目标表结构不一致如何处理?
<strong>解决方案</strong>：
KFS 支持 DDL 同步，但建议在首次同步前，手动或在管控平台中配置“表结构自动创建”或“目标表预创建”策略。若目标表不存在，需检查同步任务配置中的“目标表策略”选项。

## 7. 最佳实践

### 7.1 性能优化建议
- <strong>批量提交</strong>：在 `replicator.conf` 中调整 `commit.batch.size`，根据网络带宽调整批量大小，平衡延迟与吞吐量。
- <strong>并行抽取</strong>：对于大表同步，启用 KFS 的多线程抽取功能（若版本支持），分散源端读取压力。

### 7.2 高可用配置
- <strong>Manager 高可用</strong>：建议部署双节点 Manager，通过负载均衡器访问。
- <strong>Replicator 集群</strong>：对于大规模同步场景，部署多个 Replicator 实例，通过管控平台进行负载均衡或分片同步。

### 7.3 监控与告警
- 集成 KFS 的监控指标（JMX 或 HTTP API）到现有监控平台（如 Prometheus/Zabbix）。
- 重点监控：同步延迟、队列堆积数、错误日志增长率。

> <strong>免责声明</strong>：本指南基于 Kingbase FlySync 产品通用架构编写。具体端口号、性能指标及版本兼容性矩阵可能随软件发行版本更新而变化，请以官方最新发布的《KFS 安装部署手册》为准。在进行生产环境操作前，建议在测试环境充分验证。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
