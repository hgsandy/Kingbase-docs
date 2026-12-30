# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署实操指南：安装部署

## 1. 操作目标

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA及运维工程师提供标准化的部署与验证指南。通过本文，您将掌握在Linux环境下安装KFS后端程序与管理平台、配置异构数据源同步链路的方法，并完成基础连通性与数据一致性的验证。

<strong>适用场景</strong>：
- 数据库平滑升级替换
- 同城/异地容灾搭建
- 数据集中共享与分发
- 应用上云迁移

<strong>适用环境</strong>：
- 操作系统：主流Linux发行版（如CentOS 7+, Ubuntu 18.04+）
- 软件版本：Kingbase FlySync 企业版/标准版（具体版本请以实际交付版本为准）
- 前置条件：源库与目标库网络互通，且已开通相应同步权限。

## 2. 环境准备

在开始安装前，请确保满足以下基础要求，以避免后续配置报错。

### 2.1 系统要求
- <strong>CPU/内存</strong>：建议同步进程所在服务器CPU占用率控制在源库5%以内。若源库日增归档量极大（接近5TB/日），请评估服务器资源配额。
- <strong>磁盘空间</strong>：KFS运行需要临时空间存储日志及中间文件（KUFL）。建议预留源库日增数据量1.5倍的磁盘空间用于缓冲。
- <strong>网络</strong>：确保源库、目标库与KFS服务器之间低延迟（目标延迟<50ms）且高带宽互通。

### 2.2 前置检查清单
1. <strong>数据库日志模式</strong>：
   - Oracle：必须开启归档模式（Archive Mode）及补充日志（Supplemental Logging）。
   - MySQL：必须开启Binlog，且格式为ROW。
   - KingbaseES：需开启WAL日志及相应解析权限。
2. <strong>账号权限</strong>：
   - 创建专用的同步账号，授予`SELECT`权限及必要的日志读取权限。
   - <strong>警告</strong>：请勿使用`sysdba`或`root`等高权限账号运行同步进程，遵循最小权限原则。
3. <strong>防火墙配置</strong>：
   - 开放KFS后端程序端口（默认RMI端口：<strong>11000</strong>）。
   - 开放KUFL数据传输端口（默认端口：<strong>3112</strong>）。
   - 开放管控平台Web端口（*注：具体端口请参照交付包内的`conf`目录下的默认配置文件，若无明确文档支持，请勿自行假设常见端口*）。

## 3. 安装部署

KFS采用集中部署或分离部署模式。本文以<strong>分离部署</strong>（KFS与数据库异机）为例进行说明。

### 3.1 软件解压与初始化
将KFS安装包上传至目标服务器，并解压至指定目录（例如 `/opt/kfs`）。

```bash
# 示例命令，具体以交付包为准
tar -zxvf KingbaseFlySync_Linux_x64.tar.gz -C /opt/kfs
```

<strong>预期结果</strong>：
- `/opt/kfs` 目录下出现 `bin` (执行脚本), `conf` (配置文件), `lib` (依赖库), `logs` (日志目录) 等子目录。

### 3.2 环境变量配置
为确保命令全局可用，建议配置环境变量。

```bash
# 编辑 /etc/profile 或 ~/.bashrc
export PATH=<install-directory>/bin:$PATH
source /etc/profile
```

<strong>验证方法</strong>：
执行 `kfs --version` 或查看 `bin` 目录下是否有可执行文件（如 `kfs-start.sh` 等，具体命令名依版本而定）。

## 4. 配置步骤

KFS的核心配置集中在 `conf` 目录下的XML或Properties文件中。

### 4.1 配置数据源连接
编辑源库和目标库的连接配置文件（通常命名为 `source.conf` 和 `target.conf` 或在统一配置文件中指定）。

<strong>关键参数说明</strong>：
- <strong>连接地址</strong>：源/目标库的IP及端口。
- <strong>认证信息</strong>：用户名、密码（建议使用加密存储或环境变量注入，避免明文硬编码）。
- <strong>类型标识</strong>：明确指定数据库类型（如 `oracle`, `mysql`, `kingbase`）。

<strong>示例片段（参考KB2-PRD-KFS-00602）</strong>：
```properties
# 源库配置示例
source.type=oracle
source.url=jdbc:oracle:thin:@//host:port/sid
source.user=sync_user
source.password=***
```

### 4.2 配置同步拓扑与过滤规则
定义数据流转的方向（一对一、一对多、级联等）及同步范围。

<strong>关键配置项</strong>：
- <strong>同步范围</strong>：使用 `property=replicator.filter.replicate.do` 指定需要同步的Schema或表。
- <strong>转换规则</strong>：如需将UPDATE/DELETE转换为带标记的INSERT，需在转换配置中启用相应选项。
- <strong>大事务处理</strong>：若涉及大事务分片同步，需配置 `max_transaction_size` 等参数。

<strong>⚠️ 警告</strong>：
- 配置过滤规则时，请确保源库中存在对应表结构，否则同步任务可能启动失败。
- 修改配置后，必须重启后端同步进程以生效。

### 4.3 启动同步服务
使用管理脚本启动后端同步程序。

```bash
# 示例命令，具体路径依安装目录而定
<安装包解压目录>/tools/kfs-start.sh --config /opt/kfs/conf/sync-config.xml
```

<strong>预期结果</strong>：
- 进程列表中出现KFS相关Java或本地进程。
- `logs` 目录下生成以当前时间命名的日志文件，且无 `ERROR` 级别报错。

## 5. 验证测试

部署完成后，需通过以下三个维度验证同步链路是否正常。

### 5.1 链路连通性验证
登录KFS统一可视化管控平台（Web界面）。
- <strong>操作</strong>：在“数据源管理”中测试连接。
- <strong>预期结果</strong>：显示“连接成功”，且延迟显示在正常范围内（通常<100ms）。

### 5.2 数据同步验证
- <strong>操作</strong>：
  1. 在源库插入一条测试数据（含唯一标识）。
  2. 观察管控平台上的“同步延迟”指标。
  3. 在目标库查询该条数据。
- <strong>预期结果</strong>：
  - <strong>延迟</strong>：从插入到目标库可见，耗时应在 <strong>50ms</strong> 左右（亚秒级）。
  - <strong>一致性</strong>：目标库数据与源库完全一致（包括类型、大小写、特殊字符）。
  - <strong>操作标记</strong>：若配置了转换规则，目标库记录应包含操作类型标记（如INSERT/UPDATE/DELETE）。

### 5.3 断点续传与容错验证（可选但推荐）
- <strong>操作</strong>：在同步过程中，手动重启源库或断开网络10秒后恢复。
- <strong>预期结果</strong>：
  - 网络恢复后，KFS应自动重连（默认重试5次）。
  - 同步进程自动从断点处继续，未发生的数据缺失，已传输的数据不重复。
  - 管控平台显示“恢复成功”，无数据一致性告警。

## 6. 常见问题

### Q1: 同步进程启动失败，提示端口占用？
<strong>解决方案</strong>：检查默认端口 <strong>11000</strong> (RMI) 和 <strong>3112</strong> (KUFL) 是否被其他进程占用。使用 `netstat -tlnp | grep 11000` 查看。若被占用，请在配置文件中修改端口或终止占用进程。

### Q2: 目标库数据与源库不一致？
<strong>解决方案</strong>：
1. 检查管控平台的“数据一致性比对”工具，查看差异行数。
2. 确认源库是否开启了必要的日志解析模式（如Oracle的补充日志）。
3. 检查同步配置中的过滤规则是否误排除了某些列或表。

### Q3: 同步延迟超过50ms？
<strong>解决方案</strong>：
1. 检查网络带宽是否饱和。
2. 检查源库CPU占用率，若超过5%，考虑优化源库SQL或增加KFS服务器资源。
3. 确认是否开启了数据压缩功能，压缩会增加CPU开销但减少网络传输，需平衡配置。

### Q4: 如何支持无主键表的同步？
<strong>解决方案</strong>：KFS支持在无主键表上生成“虚拟主键”进行同步。请在配置中启用 `virtual_primary_key` 相关选项，并确保表数据唯一性约束由业务层保证。

### Q5: 同步过程中数据库重启，数据会丢失吗？
<strong>解决方案</strong>：KFS支持断点续传。重启后，进程会自动从最后提交的LSN（日志序列号）或SCN（系统变更号）处继续同步，不会丢失已捕获但未传输的数据。

## 7. 最佳实践

基于项目经验，建议遵循以下操作规范：

1. <strong>资源隔离</strong>：
   - 建议将KFS部署在独立服务器，或使用Cgroups对KFS进程进行CPU和内存限制，避免同步进程占用过多源库资源（目标：源库CPU增加<5%）。

2. <strong>小批量初始同步</strong>：
   - 对于海量数据（>100GB），建议先使用“全量搬迁”功能进行初始数据拷贝，再开启“增量同步”链路，避免长时间大事务导致日志膨胀。

3. <strong>监控告警配置</strong>：
   - 利用KFS可视化管控平台，配置“同步延迟>1s”或“同步队列积压>1000条”的告警规则，确保故障早发现。

4. <strong>定期一致性校验</strong>：
   - 对于核心业务数据，建议每周执行一次全量数据一致性比对，并启用自动修复功能（需谨慎评估数据冲突策略）。

5. <strong>配置版本管理</strong>：
   - KFS的配置文件（XML/Properties）应纳入Git等版本控制系统管理，任何配置变更需经过测试环境验证后方可上线生产环境。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
