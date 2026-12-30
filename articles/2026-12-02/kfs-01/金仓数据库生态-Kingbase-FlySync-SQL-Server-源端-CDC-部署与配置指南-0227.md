# 金仓数据库生态｜Kingbase FlySync SQL Server 源端 CDC 部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师在 **电科[金仓异构数据同步软件Kingbase FlySync](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)（简称KFS）** 环境中，完成 SQL Server 源端的变更数据捕获（CDC）部署与配置。通过本指南，您将掌握从环境准备、脚本执行到链路验证的完整流程，确保异构数据同步链路的稳定运行。

## 1. 操作目标

### 1.1 适用场景与版本支持
KFS 支持将 **SQL Server 2008 至 2022** 版本作为源端进行在线不停机迁移。该方案基于数据库增量日志同步技术，**对线上业务无影响**，适用于高可用性要求的生产环境。同时，KFS 支持 SQL Server 集群环境，确保在复杂架构下的兼容性。

### 1.2 预期成果
完成配置后，您将实现以下目标：
1. 成功部署 SQL Server CDC 组件，建立源端到 KFS 的日志捕获通道。
2. 正确配置 `setupCDC.conf` 关键参数，确保同步用户权限与路径识别无误。
3. 验证 CDC 链路状态为 `ONLINE`，确认增量数据可被正常捕获。

## 2. 环境准备

### 2.1 系统与环境要求
在执行部署前，请确保运行 KFS 的服务器满足基础资源要求。虽然具体 CPU/内存指标需参考通用安装文档，但需保证 **网络端口畅通**，特别是 RMI 端口（默认 11000）及 SQL Server 默认端口（1433）。

### 2.2 前置检查清单
- [ ] 确认 SQL Server 版本在 2008-2022 范围内。
- [ ] 确认拥有 SQL Server `sa` 账号及密码，用于初始化 CDC 环境。
- [ ] 确认目标数据库已开启 CDC 功能（具体 SQL 语句请参考 SQL Server 官方文档或 KFS 通用数据源配置章节）。
- [ ] 确保 KFS 安装用户具备写入 `flysync-replicator` 目录的权限。

## 3. 安装部署

### 3.1 准备配置文件
进入 KFS 安装目录下的提取器配置路径：
```bash
cd flysync-replicator/extractors/mssql-cdc
```
复制并编辑配置文件 `setupCDC.conf`。该文件定义了源端连接信息及同步范围。

### 3.2 执行部署脚本
使用 `setupCDC.sh` 脚本进行部署。该脚本会自动完成 CDC 表的创建及同步用户的初始化。
```bash
# 执行部署脚本
./setupCDC.sh
```
**预期结果**：脚本执行完毕，无报错信息，并在日志中显示 CDC 组件初始化成功。

### 3.3 验证部署结果
检查部署日志，确认没有权限错误或连接超时。若部署成功，SQL Server 中将新增 CDC 相关的系统表及同步用户。

## 4. 配置步骤

### 4.1 关键参数详解
在 `setupCDC.conf` 中，以下参数至关重要，请务必准确填写：

| 参数名 | 说明 | 默认值/示例 |
| :--- | :--- | :--- |
| `db_host` | SQL Server 机器地址和端口 | `localhost,1433` |
| `db_name` | 要同步的表所在的数据库 | `your_database` |
| `sa_user` | sa 用户账号 | `sa` |
| `sa_pass` | sa 用户密码 | `<您的密码>` |
| `source_user` | 同步用户名称（脚本自动创建） | `sync_user` |
| `source_password` | 同步用户密码 | `<您的密码>` |
| `specific_path` | `flysync.tables` 文件所在路径 | `/opt/kfs/conf/tables` |
| `file_group_size` | 创建文件组最大值 | `16GB` |

**注意**：`specific_path` 必须指向 KFS 能够读取的 `flysync.tables` 文件路径，该文件定义了需要同步的表结构及映射关系。

### 4.2 版本适配性说明
KFS 的 CDC 提取器适配了 SQL Server 的增量日志格式。对于不同版本的 SQL Server，**无需修改提取器代码**，仅需在配置文件中指定正确的连接信息即可。

## 5. 验证测试

### 5.1 链路状态检查
部署完成后，通过 KFS 管控平台或命令行工具检查提取器状态。
```bash
# 检查服务状态
fsrepctl services
```
**预期结果**：SQL Server 源端提取器状态应显示为 `state: ONLINE`。若显示 `ERROR`，请检查 `fsrepsvc.log` 日志。

### 5.2 数据同步验证
1. 在 SQL Server 源端执行少量 DML 操作（INSERT/UPDATE/DELETE）。
2. 观察 KFS 日志 `replicator-user.log`，确认是否有对应的 CDC 事件被捕获。
3. 若使用增量补偿机制，KFS 支持基于 `eventId` 或 `LSN` 删除过期 CDC 数据，确保存储可控。

## 6. 常见问题

### Q: KFS 支持哪些版本的 SQL Server 作为源端？
A: KFS 支持 SQL Server 2008 至 2022 的所有主流版本，包括标准版和企业版，且支持集群环境部署。

### Q: 部署 SQL Server CDC 需要修改数据库本身的哪些配置？
A: 根据现有证据，需确保数据库开启 CDC 功能并配置相应的日志级别（具体 SQL 语句请参考 SQL Server 官方文档或 KFS 通用数据源配置章节）。部署脚本会自动创建同步用户，但需确保 `sa` 账号权限正确。

### Q: `setupCDC.conf` 中的 `specific_path` 参数指什么？
A: 该参数指定 `flysync.tables` 文件所在的路径，KFS 依赖此文件识别需要同步的表结构及映射关系。

### Q: 在集群环境下部署 SQL Server CDC 有何特殊注意事项？
A: KFS 支持集群环境，但需确保 `db_host` 指向正确的集群虚拟 IP 或负载均衡地址，并确认网络端口（如 1433 及 KFS 内部通信端口）在集群节点间畅通。

### Q: 如果需要同步存量数据，应该使用什么模式？
A: 若使用 KDTS-PLUS 迁移存量数据，可参考附录三。在搬迁类型参数 `-mgType` 中，0 代表极速模式，1 代表平滑模式，2 代表特殊模式，默认值为 0。

## 7. 最佳实践

### 7.1 性能调优建议
- **合理配置文件组大小**：`file_group_size` 默认 16GB，若源端数据量极大，可根据磁盘空间适当调整，避免频繁轮转。
- **监控 LSN 延迟**：定期检查 `appliedLatency`，确保增量同步延迟在可接受范围内。

### 7.2 运维注意事项
- **权限最小化**：虽然部署需要 `sa` 权限，但日常同步建议使用专用的 `source_user`，并限制其权限。
- **配置备份**：`flysync.ini` 及 `setupCDC.conf` 是关键配置文件，建议纳入版本管理，**修改配置前务必备份**。
- **日志轮转**：定期清理 `fsrepsvc.log` 等日志文件，避免磁盘占满影响同步服务。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
