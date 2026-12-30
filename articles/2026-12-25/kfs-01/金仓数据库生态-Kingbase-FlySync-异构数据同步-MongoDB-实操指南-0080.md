# 金仓数据库生态｜Kingbase FlySync 异构数据同步 MongoDB 实操指南

本文档旨在指导运维工程师在 Kingbase FlySync（简称 KFS）环境中，完成从 MongoDB 到 KingbaseES 的数据同步配置。KFS 对 MongoDB 的支持目前处于 POC（概念验证）阶段，核心架构已打通，但具体实现细节（如 CDC 机制、拓扑结构、性能指标、具体小版本兼容性）在现有知识库中证据不足。因此，本文提供基于通用异构同步逻辑的操作框架和注意事项，而非具体的“一键式”命令。用户需在实际环境中进行充分测试，<strong>建议在测试或特定场景下使用，暂不作为全功能生产级稳定支持方案</strong>。

## 1. 操作目标

### 1.1 目标说明
本指南的目标是搭建一条从 MongoDB 源端到 KingbaseES 目标端的异构数据同步链路。通过配置 KFS 服务，实现数据的实时捕获与同步。由于处于 POC 阶段，<strong>重点在于验证连通性、基础数据一致性以及同步链路的稳定性</strong>，而非追求极致的性能指标或复杂的拓扑结构。

### 1.2 适用环境
- <strong>KFS 版本</strong>：V5 或 V6（依据产品手册支持矩阵）。
- <strong>源端</strong>：MongoDB 数据库（具体小版本兼容性需自行验证，建议优先测试主流稳定版本如 4.4、5.0、6.0）。
- <strong>目标端</strong>：KingbaseES（KES）数据库，默认版本 V9。
- <strong>网络环境</strong>：源端与目标端之间网络互通，相关端口（如 MongoDB 默认 27017、KFS 管控端口等）已开放。

## 2. 环境准备

### 2.1 系统与环境要求
在开始安装 KFS 之前，请确保满足以下通用前置条件：
- <strong>操作系统</strong>：支持的主流 Linux 发行版（如 CentOS 7+、Ubuntu 18.04+ 等），确保内核版本兼容。
- <strong>资源要求</strong>：根据预期同步数据量规划 CPU 和内存资源。虽然 POC 阶段无官方性能基准，但建议至少预留足够的 I/O 带宽以应对同步负载。
- <strong>依赖组件</strong>：确保系统已安装 Java 运行环境（JRE），KFS 依赖 Java 运行同步服务。

### 2.2 前置检查清单
- [ ] 确认 MongoDB 源端已开启必要的日志记录（如 Oplog 或 WiredTiger 日志），以便 KFS 进行变更数据捕获（CDC）。
- [ ] 确认 KES 目标端已创建用于接收数据的数据库和表结构，或确保 KFS 具备自动建表权限（若支持）。
- [ ] 准备具有读取权限的 MongoDB 用户账号，以及具有写入权限的 KES 用户账号。
- [ ] 检查防火墙策略，确保 KFS 服务器与源/目标数据库之间的通信端口畅通。

## 3. 安装部署

### 3.1 KFS 服务安装
KFS 的安装遵循标准命令行形态，请在安装用户 $HOME 目录下执行以下步骤：

1. <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
2. <strong>编写配置文件</strong>：在安装用户 $HOME 下编写 `flysync.ini`。由于 MongoDB 支持处于 POC 阶段，<strong>配置项可能随版本迭代变化，请以实际界面或最新文档为准</strong>。基础配置需包含源端 MongoDB 连接信息和目标端 KES 连接信息。
3. <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法正确性。
4. <strong>安装服务</strong>：执行 `fspm install` 安装 KFS 服务组件。
5. <strong>部署 License</strong>：复制 `license.dat` 到 `install-directory` 目录下。

⚠️ <strong>警告</strong>：请勿修改 `install-directory` 下的核心二进制文件，否则可能导致服务无法启动。

### 3.2 服务启动与验证
安装完成后，启动同步服务并验证状态：

1. <strong>启动服务</strong>：执行 `replicator start` 启动同步引擎。
2. <strong>验证状态</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
   - <strong>预期结果</strong>：服务状态应显示为 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log` 排查原因。

## 4. 配置步骤

### 4.1 源端 MongoDB 配置
在 `flysync.ini` 中配置源端 MongoDB 连接信息：
- <strong>role</strong>：设置为 `master`。
- <strong>datasource-type</strong>：设置为 `mongodb`（若支持）或根据 POC 阶段的具体适配器类型配置。
- <strong>replication-host/port</strong>：填写 MongoDB 服务器的 IP 和端口（默认 27017）。
- <strong>replication-user/password</strong>：填写具备读取权限的账号密码。

### 4.2 目标端 KES 配置
在 `flysync.ini` 中配置目标端 KingbaseES 连接信息：
- <strong>role</strong>：设置为 `slave`。
- <strong>master</strong>：指向源端 KFS 节点 IP。
- <strong>replication-host/port</strong>：填写 KES 服务器的 IP 和端口（默认 54321 或实际配置端口）。
- <strong>replication-user/password</strong>：填写具备写入权限的账号密码。

### 4.3 同步链路配置框架
由于缺乏具体的 JSON/XML 映射文件模板，<strong>配置的核心要素在于源端连接信息、目标端映射关系以及同步范围控制</strong>。
- <strong>同步范围</strong>：通过 `property=replicator.filter.replicate.do` 控制需要同步的集合（Collection）。
- <strong>数据类型映射</strong>：MongoDB 的 BSON 类型与关系型数据库存在差异。建议在配置阶段仔细核对字段类型，<strong>重点验证复杂类型（如数组、嵌套文档）的同步效果</strong>。

## 5. 验证测试

### 5.1 基础连通性验证
在启动同步服务前，先进行基础连通性测试：
1. 使用 MongoDB 客户端工具连接源端，确认账号权限正常。
2. 使用 KES 客户端工具连接目标端，确认账号权限正常。
3. 检查 KFS 日志，确认服务启动时无网络连接报错。

### 5.2 数据同步功能验证
1. <strong>插入测试数据</strong>：在 MongoDB 源端插入少量测试文档（包含基本类型和复杂嵌套类型）。
2. <strong>检查目标端</strong>：在 KES 目标端查询对应表，确认数据已同步且格式正确。
3. <strong>增量同步测试</strong>：修改源端数据或删除数据，观察目标端是否实时更新。
   - <strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务稳定，并监控 `appliedLastSeqno` 的增长与 `appliedLatency`。

## 6. 常见问题

### 6.1 连接失败排查
- <strong>Q: 同步链路无法建立，提示连接超时？</strong>
  - <strong>A:</strong> 检查防火墙策略，确保 KFS 服务器能访问 MongoDB 和 KES 的端口。同时确认 `flysync.ini` 中的 IP 和端口配置正确。

### 6.2 数据格式差异处理
- <strong>Q: 同步过程中出现数据类型不匹配怎么办？</strong>
  - <strong>A:</strong> MongoDB 的 BSON 类型与关系型数据库存在差异。由于缺乏具体的映射规则文档，建议在配置阶段仔细核对字段类型，并在测试环境中重点验证复杂类型（如数组、嵌套文档）的同步效果。

### 6.3 同步延迟监控
- <strong>Q: 如何监控同步延迟？</strong>
  - <strong>A:</strong> 通过 `fsrepctl services` 查看 `appliedLatency` 指标。POC 阶段建议用户自行构建压测场景，监控同步延迟、CPU/内存占用，以评估其在实际业务负载下的表现。

### 6.4 版本兼容性确认
- <strong>Q: 目前支持哪些版本的 MongoDB？</strong>
  - <strong>A:</strong> 现有证据仅标明支持 MongoDB 作为数据源，未列出具体小版本兼容列表。鉴于 POC 状态，建议用户在非生产环境优先测试主流稳定版本（如 4.4, 5.0, 6.0），并关注官方后续发布的兼容性公告。

### 6.5 权限不足处理
- <strong>Q: 同步报错提示权限不足？</strong>
  - <strong>A:</strong> 检查 MongoDB 源端账号是否具备读取 Oplog 或日志的权限，以及 KES 目标端账号是否具备写入数据的权限。

## 7. 最佳实践

### 7.1 POC 阶段测试建议
- <strong>小批量测试</strong>：由于是 POC 阶段，<strong>建议先进行小规模增量同步测试</strong>，验证数据一致性和链路稳定性，再逐步扩大数据量。
- <strong>数据一致性校验</strong>：定期使用 KFS 的校验功能或手动比对源端与目标端的数据记录数和关键字段，确保同步准确。

### 7.2 性能调优注意事项
- <strong>资源监控</strong>：监控 KFS 服务器的 CPU、内存和 I/O 使用情况。虽然无官方性能基准，但需关注同步延迟是否随数据量增加而显著上升。
- <strong>拓扑结构</strong>：知识库未明确 KFS 对 MongoDB 的具体拓扑支持（如 1对1, 1对N）。作为异构同步组件，KFS 通常支持标准的主从或发布-订阅模式，但针对 MongoDB 的特殊性，<strong>建议先配置最简单的点对点同步进行验证</strong>。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
