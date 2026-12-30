# 金仓数据库生态｜Kingbase FlySync不停机迁移：存量搬迁与增量同步实操

本指南面向已采购[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）的 DBA 和运维工程师，旨在提供一套<strong>生产环境平滑迁移</strong>的实操方案。KFS 作为实时数据同步产品，其核心价值在于通过“存量数据快照搬迁”与“增量数据实时同步”相结合，实现业务无感知的数据库迁移或升级。

操作目标明确为：在不中断应用业务运行的前提下，将源端多种主流关系型数据库、开源数据库、云数据库及消息队列中的存量数据迁移至目标端，并确保后续产生的增量数据无缝衔接。本指南涵盖从环境准备、安装部署到配置验证的全流程，重点解决异构迁移中的断点续传与容错处理问题。

## 1. 操作目标与适用环境

### 1.1 核心目标
实现<strong>不停机迁移</strong>，即业务应用无需停机即可将数据从源系统迁移至目标系统。KFS 通过捕获源数据库在搬迁开始时的时间点标识（如 SCN 或日志偏移量），确保增量同步从该精确点开始，从而保证数据零丢失。

### 1.2 适用环境
- <strong>同构迁移</strong>：如金仓数据库/KingbaseES 到金仓数据库/KingbaseES。
- <strong>异构迁移</strong>：支持从多种主流数据库及数据源迁移至金仓数据库/KingbaseES。
- <strong>网络环境</strong>：源端与目标端之间网络连通，且具备足够的带宽以支撑存量数据的全量传输。

## 2. 环境准备

在开始迁移前，必须完成以下前置检查，以确保 KFS 能够正常捕获日志并执行数据加载。

### 2.1 系统与环境要求
- <strong>KFS 节点</strong>：建议至少部署一台 KFS 服务器，用于运行管控平台及同步服务。
- <strong>源数据库</strong>：需开启归档日志或 Redo Log，确保 KFS 能够解析增量数据。
- <strong>目标数据库</strong>：需创建对应的数据库实例及同步用户，并赋予相应的读写权限。

### 2.2 前置检查清单
1. <strong>网络连通性</strong>：确保 KFS 服务器与源/目标数据库之间的端口（如数据库默认端口、KFS 管控端口等）互通。
2. <strong>权限配置</strong>：源端需具备读取日志的权限，目标端需具备 DDL/DML 执行权限。
3. <strong>SCN/日志可用性</strong>：确认源数据库当前处于归档状态，且日志文件未被清理。

## 3. 安装部署

### 3.1 KFS 软件安装与初始化
使用标准命令行形态进行安装，确保环境一致性。

1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf kfs-install-package.tar.gz
   ```
2. <strong>编写配置文件</strong>：在安装用户 `$HOME` 下创建 `flysync.ini`，填入源端与目标端的连接信息及 HA 集群配置。
3. <strong>校验配置</strong>：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：命令执行后无报错输出，提示配置校验通过。

4. <strong>执行安装</strong>：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装程序自动更新 profile 脚本，并在指定目录生成服务文件。

5. <strong>复制 License</strong>：
   将 `license.dat` 复制到安装目录的 `conf` 或指定目录下。
   ⚠️ <strong>警告</strong>：License 文件缺失或过期将导致服务无法启动，请确保文件路径正确且权限为只读。

6. <strong>启动服务</strong>：
   ```bash
   replicator start
   ```

### 3.2 验证 KFS 服务状态
执行以下命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：关键服务（如 Extract, Pump, Replicat）的 `state` 字段显示为 `ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查 `fsrepsvc.log` 日志排查原因。

## 4. 配置步骤：不停机迁移实战

### 4.1 策略一：使用 KDTS 进行同构存量搬迁（推荐）
适用于金仓数据库/KingbaseES 到金仓数据库/KingbaseES 的同构迁移场景。

1. <strong>获取源库 SCN</strong>：
   在源端金仓数据库/KingbaseES 数据库中执行 SQL，获取当前系统改变号（SCN）。
   ```sql
   SELECT dbms_flashback.get_system_change_number FROM dual;
   ```
   <strong>预期结果</strong>：获取到一个整数 SCN 值，例如 `12345678`。

2. <strong>配置 KDTS 任务</strong>：
   使用金仓数据迁移工具 KDTS 创建迁移任务，指定源库和目标库连接信息。

3. <strong>指定断点</strong>：
   在 KDTS 任务配置中，将上一步获取的 SCN 值填入“起始 SCN”或“断点”字段。

4. <strong>执行全量搬迁</strong>：
   启动 KDTS 任务，将存量数据加载至目标库。

### 4.2 策略二：使用 Kingbase Flysync loader 进行异构存量搬迁
适用于 Oracle、MySQL 等异构数据库迁移至金仓数据库/KingbaseES 的场景。

1. <strong>配置 Loader 连接</strong>：
   在 KFS 管控平台或配置文件中，配置 Loader 组件的源端（如 Oracle）和目标端（金仓数据库/KingbaseES）连接参数。

2. <strong>执行全量加载</strong>：
   启动 Loader 任务，将存量数据从源库抽取并转换加载至目标库。

3. <strong>记录偏移量</strong>：
   在 Loader 执行过程中或完成后，记录源数据库的日志偏移量（Log Offset）或 SCN，作为后续 KFS 增量同步的起点。

### 4.3 配置 KFS 增量同步链路
无论使用何种工具进行存量搬迁，KFS 均需配置增量同步链路。

1. <strong>配置 Extract（源端捕获）</strong>：
   在 `flysync.ini` 的源端服务段中，配置 `datasource-type` 及连接信息。

2. <strong>配置 Replicat（目标端应用）</strong>：
   在 `flysync.ini` 的目标端服务段中，配置目标库连接信息。

3. <strong>指定起始 SCN/Offset</strong>：
   在 Extract 配置中，指定从步骤 4.1 或 4.2 中获取的时间点开始捕获。
   ```ini
   # 示例：指定起始 SCN
   property=replicator.extractor.dbms.startScn=12345678
   ```
   <strong>预期结果</strong>：KFS 将从该 SCN 之后的日志开始解析，确保不遗漏搬迁期间产生的数据。

## 5. 验证测试

### 5.1 验证存量数据加载完整性
- <strong>检查目标库数据</strong>：对比源库与目标库的关键表行数，确保数据一致。
- <strong>检查 KFS 统计信息</strong>：通过管控平台查看搬迁模式、表信息及源表数据条目数。

### 5.2 验证增量同步链路连通性
执行以下命令检查同步状态：
```bash
fsrepctl -service replicat status
```
<strong>预期结果</strong>：
- `state: ONLINE`
- `appliedLastSeqno` 持续增长
- `appliedLatency` 保持在较低水平（如毫秒级）

### 5.3 业务切换前的数据一致性检查
在业务切换前，建议暂停应用写入，等待 KFS 同步延迟归零，并进行最终的数据一致性校验。

## 6. 常见问题

### Q: 在异构数据库（如 Oracle 到金仓数据库/KingbaseES）迁移中，KFS 推荐使用哪种工具进行存量数据搬迁？
A: 推荐使用 <strong>Kingbase Flysync loader</strong>。根据技术资料，异构迁移场景下，借助中间库加同步程序 Kingbase Flysync loader 实现存量数据迁移至异构库中，随后由 KFS 接管增量同步。

### Q: 如果使用的是同构迁移（如金仓数据库/KingbaseES 到金仓数据库/KingbaseES），存量数据搬迁的最佳实践是什么？
A: 推荐使用 <strong>KDTS（金仓数据迁移工具）</strong> 配合 KFS。通过查询源数据库的 SCN（系统改变号），在 KDTS 中指定断点，将存量数据全量搬迁至目标系统，确保增量同步从该 SCN 开始。

### Q: 在全量搬迁过程中如果发生数据错误，KFS 会中断迁移吗？
A: 不会。KFS 具备强大的历史数据搬迁容错处理能力，支持<strong>忽略错误继续搬迁</strong>。出错的数据会被单独保存，便于后续进行二次搬迁或人工修正，从而保障迁移任务的最终完成。

### Q: 如何确保增量同步不会遗漏搬迁期间产生的数据？
A: 关键在于<strong>时间点对齐</strong>。在开始存量搬迁前，必须获取源库当前的 SCN（同构）或日志偏移量标识（异构）。存量数据加载完成后，KFS 的 Extract 进程需配置为从该精确时间点开始捕获增量日志，从而实现“零丢失”衔接。

### Q: 迁移完成后，如何验证数据是否一致且同步正常？
A: KFS 提供统计及展现功能，可查看搬迁模式、表信息、源表数据条目数、搬迁结果状态及异常错误信息。建议对比源库与目标库的关键表行数，并检查 KFS 监控界面中 Replicat 进程的状态是否为 RUNNING，且无延迟报警。

## 7. 最佳实践

### 7.1 迁移窗口期的业务影响评估
虽然 KFS 支持不停机迁移，但全量搬迁阶段仍可能占用一定的网络带宽和 I/O 资源。建议在业务低峰期启动全量搬迁，并监控源库和 KFS 服务器的资源使用情况。

### 7.2 数据一致性校验建议
在业务切换前，务必进行全量数据的一致性校验。可以使用 KFS 提供的统计功能，或借助第三方数据比对工具，确保源库与目标库的数据完全一致。

### 7.3 回退方案准备
尽管 KFS 具备高可靠性，但仍需准备回退方案。若迁移失败，应能够迅速将业务切回源库，并确保源库数据不受影响。建议定期备份源库数据，以便在极端情况下恢复。

💡 <strong>建议</strong>：在生产环境执行迁移前，务必在测试环境中完整演练一遍迁移流程，包括存量搬迁、增量同步及业务切换，以验证所有配置的正确性和流程的可行性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
