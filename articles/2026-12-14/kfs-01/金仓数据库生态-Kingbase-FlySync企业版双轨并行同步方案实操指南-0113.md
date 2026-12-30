# 金仓数据库生态｜Kingbase FlySync企业版双轨并行同步方案实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/49497e62-3fb0-4b00-9e43-1d95332390c2.webp)

本文档旨在指导运维工程师使用<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>企业版，搭建“双轨并行”数据同步链路。该方案适用于数据库迁移割接、双活容灾等场景，确保新旧系统或主备节点间数据实时一致。

<strong>操作目标</strong>：通过配置KFS实现双向数据流，保障业务平滑过渡。
<strong>适用环境</strong>：KFS企业版，源端/目标端为多种主流关系型数据库。

## 1. 环境准备

在开始配置前，需确认基础环境满足KFS企业版的运行要求。

<strong>步骤1：检查系统依赖与网络连通性</strong>
确保服务器已安装兼容版本的JDK（通常要求JDK 8或更高，具体以官方文档为准）。检查源端与目标端之间的网络连通性，确保KFS所需的端口（如管控平台8089、服务中心8090等）已开放。

<strong>步骤2：配置数据库同步账号</strong>
在源端和目标端数据库分别创建具有CDC（Change Data Capture）权限的同步账号。该账号需具备读取日志、查询元数据及执行DDL的权限。
*   <strong>预期结果</strong>：账号创建成功，且能通过KFS连接测试。

<strong>步骤3：确认版本兼容性</strong>
*   <strong>预期结果</strong>：确认源端和目标端数据库版本均在KFS支持列表中。

## 2. 安装部署

KFS采用分布式架构，需在源端和目标端分别部署服务端组件。

<strong>步骤1：解压安装包并初始化</strong>
将KFS企业版安装包上传至服务器，解压至指定目录。在安装用户 `$HOME` 下初始化配置文件 `flysync.ini`。
```bash
# 示例：解压安装包
tar -zxvf kfs-enterprise-installer.tar.gz -C /opt/
```

<strong>步骤2：安装KFS服务</strong>
使用 `fspm` 工具进行安装。该命令会自动更新环境变量并初始化基础服务。
```bash
# 执行安装
fspm install
```
*   <strong>预期结果</strong>：安装完成，无报错信息。

<strong>步骤3：启动KFS服务</strong>
复制 `license.dat` 到安装目录，启动Replicator服务。
```bash
# 启动服务
replicator start
# 验证服务状态
fsrepctl services
```
*   <strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。

<strong>步骤4：验证服务健康度</strong>
执行状态检查命令，确认所有组件运行正常。
```bash
fsrepctl -service replicator status
```
*   <strong>预期结果</strong>：输出中包含 `state: ONLINE`，且无Error日志。

## 3. 配置步骤

“双轨并行”在KFS中通常通过配置双向同步或级联拓扑实现。需分别配置源端捕获（Extract）和目标端投递（Replicat）进程。

<strong>步骤1：配置源端Extract进程</strong>
在 `flysync.ini` 中配置源端数据源，指定同步对象和过滤规则。
```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 指定同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
*   <strong>预期结果</strong>：配置保存成功，语法校验通过。

<strong>步骤2：配置目标端Replicat进程</strong>
在目标端配置对应的数据源和同步目标，确保表结构一致。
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
replication-password=<占位符>
datasource-type=kingbase
```
*   <strong>预期结果</strong>：配置保存成功。

<strong>步骤3：配置双向同步拓扑</strong>
为实现双轨并行，需在两端分别搭建KFS实例，互为对方的目标服务器。
*   <strong>源端KFS</strong>：配置Extract从源库读取，Replicat投递到目标库。
*   <strong>目标端KFS</strong>：配置Extract从目标库读取，Replicat投递到源库。
*   <strong>⚠️警告</strong>：务必配置冲突检测机制，避免循环复制导致的数据冲突。建议通过业务层控制写入口，或配置KFS的冲突解决规则（如忽略、以源端为准等）。

<strong>步骤4：验证配置有效性</strong>
使用 `fspm validate` 检查配置文件语法。
```bash
fspm validate
```
*   <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示。

## 4. 验证测试

配置完成后，需进行全面的验证测试，确保数据同步链路正常。

<strong>步骤1：检查进程状态</strong>
确认Extract和Replicat进程均处于运行状态。
```bash
fsrepctl services
```
*   <strong>预期结果</strong>：所有进程状态为 `ONLINE`。

<strong>步骤2：数据一致性验证</strong>
在源端插入测试数据，观察目标端是否实时同步。
*   <strong>预期结果</strong>：目标端立即可见新增数据。

<strong>步骤3：模拟业务流量与延迟监控</strong>
模拟业务写入，监控同步延迟（Lag Time）。
*   <strong>预期结果</strong>：延迟保持在可接受阈值内（如毫秒级）。

<strong>步骤4：冲突检测验证</strong>
尝试在两端同时修改同一条记录，观察KFS的冲突处理机制是否生效。
*   <strong>预期结果</strong>：KFS记录冲突日志或按预设策略处理，无数据覆盖错误。

## 5. 常见问题

### Q：KFS的“双轨并行”和“双向同步”有什么区别？
A：双向同步是技术实现方式（A->B, B->A），而双轨并行是业务场景（如迁移期间新旧系统同时运行）。在KFS中，双轨并行通常利用双向同步或级联拓扑来实现业务层面的双活或平滑迁移，重点在于业务逻辑的隔离和数据一致性的保障。

### Q：双轨并行方案是否支持KFS标准版？
A：不支持。根据官方文档支持矩阵，双轨并行解决方案明确列为<strong>企业版</strong>功能。标准版通常仅支持基础的一单向或简单拓扑。

### Q：在双轨并行期间，如果源端和目标端同时修改同一条记录，KFS如何处理？
A：KFS提供冲突检测机制。在配置Replicat进程时，可设置冲突处理策略（如忽略、以源端为准、以目标端为准或记录冲突日志）。在双轨场景下，建议通过业务层控制写入口，或配置KFS的冲突解决规则以避免数据覆盖错误。

### Q：如何验证双轨同步链路是否正常？
A：1. 检查KFS管理控制台或命令行工具中Extract和Replicat进程状态均为RUNNING。2. 在源端执行DML操作，检查目标端数据是否实时同步。3. 查看KFS日志文件，确认无“Conflict”或“Error”级别的报错。4. 监控同步延迟（Lag Time），确保在可接受范围内。

### Q：双轨并行割接切换时，如何确保数据不丢失？
A：在割接前，确保KFS同步延迟为0或接近0。停止源端业务写入（或只读），等待KFS将剩余日志全部应用到目标端。通过KFS提供的校验工具或自定义SQL比对关键表行数及checksum，确认一致后，再将业务流量切换至目标端。

## 6. 最佳实践

💡 <strong>建议先单向同步验证，再开启双轨</strong>：在正式开启双向同步前，先进行单向同步测试，确保数据链路畅通且无冲突，再配置双向链路，降低风险。

💡 <strong>定期监控KFS队列堆积情况</strong>：通过监控工具定期检查Extract和Replicat的队列堆积情况，及时发现并处理同步延迟问题。

💡 <strong>割接前进行全量校验</strong>：在业务割接前，务必进行全量数据校验，确保源端和目标端数据完全一致，避免割接后出现数据差异。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
