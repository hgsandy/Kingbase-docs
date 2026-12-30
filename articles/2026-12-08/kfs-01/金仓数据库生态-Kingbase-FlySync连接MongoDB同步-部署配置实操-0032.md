# 金仓数据库生态｜Kingbase FlySync连接MongoDB同步：部署配置实操

本文旨在帮助运维工程师在电科金仓异构数据同步软件Kingbase FlySync（简称KFS）V5/V6版本环境下，完成KFS与MongoDB的连通性配置与基础同步验证。适用场景包括异构数据迁移、实时同步（POC阶段）。KFS通过物理日志解析或特定适配器实现实时/增量同步，支持多种拓扑结构（1对1、1对N等）。部署需关注 `rmi-port` (11000) 和 `kufl-port` (3112)。配置时需指定同步范围（如 `flysync.*`）。

## 1. 环境准备

在开始部署前，需确保系统满足基础要求。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列，MongoDB作为开源文档数据库，其同步能力在V5/V6版本中处于POC支持状态。

- <strong>系统要求</strong>：Linux操作系统，建议CentOS 7+或Ubuntu 18.04+。
- <strong>软件依赖</strong>：KFS V5或V6安装包、MongoDB驱动/客户端工具。
- <strong>前置检查</strong>：
  - <strong>网络连通性</strong>：确保KFS服务器与MongoDB服务器之间端口互通。
  - <strong>权限检查</strong>：MongoDB账号需具备读取权限（源端）或写入权限（目标端）。
  - <strong>资源配额</strong>：确保源系统CPU占用率可控制在5%以内，KFS支持资源配额功能，同步进程对源系统的CPU占用率默认控制在5%以内。

## 2. 安装部署

KFS的安装链路遵循标准命令行形态，无需臆造环境变量。

<strong>步骤1：解压并安装KFS软件包</strong>
```bash
tar -zxvf KFS_Vx.x.x.tar.gz
cd KFS_install_dir
```
<strong>预期结果</strong>：目录结构生成，包含bin、conf、lib等子目录。

<strong>步骤2：初始化KFS服务</strong>
```bash
# 根据官方文档执行初始化脚本，通常涉及配置基础路径
./install.sh
```
<strong>预期结果</strong>：服务进程启动，日志显示 `Started`。

<strong>步骤3：配置网络端口</strong>
KFS默认端口包括 `rmi-port` (11000) 和 `kufl-port` (3112)。
```bash
netstat -tlnp | grep -E '11000|3112'
```
<strong>预期结果</strong>：端口处于LISTEN状态。

## 3. 配置步骤

<strong>步骤1：配置数据源连接信息</strong>
在KFS管理界面或配置文件中添加MongoDB数据源。由于证据仅提及“支持异构数据源”，具体MongoDB JDBC/驱动配置需参考对应版本的《用户手册》中的“数据源配置”章节。

<strong>步骤2：配置同步任务（Replicator/Extractor）</strong>
创建同步链路，指定源端为MongoDB，目标端为KES/Oracle/其他。
- <strong>关键参数</strong>：`property=replicator.filter.replicate.do` 用于指定同步范围，例如 `flysync.*`。
- ⚠️ <strong>警告</strong>：若配置错误可能导致全表扫描或同步风暴，请谨慎指定 `do` 或 `ignore` 规则。

<strong>步骤3：配置断点续传与自动重连</strong>
启用自动重连机制，默认重试5次。
<strong>预期结果</strong>：网络抖动时同步不中断。

## 4. 验证测试

<strong>测试1：连通性验证</strong>
使用KFS测试连接功能，Ping MongoDB数据源。
<strong>预期结果</strong>：显示“连接成功”。

<strong>测试2：初始数据搬迁</strong>
执行初始同步任务。
<strong>验证</strong>：比对源端与目标端数据量。

<strong>测试3：实时同步验证</strong>
在MongoDB插入测试数据。
<strong>验证</strong>：查看KFS监控平台，确认延迟在可接受范围（参考“最小数据同步延迟50ms”通用指标，但需确认MongoDB场景具体表现）。
<strong>监控指标</strong>：查看“实时同步速度”、“成功率”、“延迟时间”。

## 5. 常见问题

### Q：KFS V5/V6是否正式支持MongoDB同步？
A：KFS V5/V6版本支持MongoDB异构数据同步，当前状态标记为POC。

### Q：部署KFS时，默认的网络端口有哪些？
A：默认端口包括 `rmi-port` (11000) 和 `kufl-port` (3112)。

### Q：如何配置KFS仅同步MongoDB中的特定集合（Collection）？
A：使用 `property=replicator.filter.replicate.do` 参数指定同步范围，例如 `flysync.*`。

### Q：同步过程中出现网络中断，KFS能否自动恢复？
A：KFS支持故障自动恢复和断点续传，默认重试5次，通常不会丢失已捕获的数据。

### Q：如何监控MongoDB同步的实时延迟和数据量？
A：通过KFS可视化管控平台查看“实时同步速度”、“成功率”、“延迟时间”等指标。

## 6. 最佳实践

- <strong>POC阶段验证</strong>：鉴于MongoDB支持状态为POC，建议先在测试环境验证DDL/DML同步的兼容性。
- <strong>范围精准控制</strong>：利用 `replicator.filter.replicate.do` 精确指定需要同步的集合（Collection），避免同步无关数据。
- <strong>监控常态化</strong>：利用KFS可视化平台监控“历史表同步量排行”和“实时同步延迟”，及时发现异常。
- <strong>压缩传输</strong>：启用KUFL中间文件存储/传输压缩，减少网络带宽占用。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
