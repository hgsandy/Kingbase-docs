# 金仓数据库生态｜Kingbase FlySync异构数据源CDC同步部署指南

本文旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，在Linux或Windows环境下完成KFS基础组件的安装与配置，建立一条基础的异构数据CDC（Change Data Capture）同步链路，并完成连通性及数据一致性验证。KFS是一款基于增量日志解析技术的异构数据同步产品，支持多种主流数据库及数据源间的实时同步，适用于同城/异地灾备、数据库平滑迁移、数据集中共享等场景。

## 1. 操作目标与环境准备

在开始部署前，需确认运行环境满足KFS的基础要求，并规划好同步拓扑结构。

### 1.1 环境准备清单

*   <strong>操作系统支持</strong>：KFS支持中标麒麟、银河麒麟、其他主流Linux发行版，以及Windows平台（提供一体化安装包）。
*   <strong>硬件架构兼容</strong>：支持X86系列及国产龙芯、飞腾、鲲鹏等CPU硬件体系结构。
*   <strong>前置检查</strong>：
    *   <strong>日志模式确认</strong>：确认源端数据库已开启必要的日志模式。例如，若源端为关系型数据库，需确保Archive Log或Redo Log处于开启状态；若为开源数据库，需开启Binlog。
    *   <strong>网络连通性</strong>：确认KFS服务器与源端、目标端数据库服务器之间网络互通，防火墙已放行KFS服务端口（如管控平台、服务中心等，具体以实际配置为准）。
    *   <strong>权限准备</strong>：拥有源端和目标端数据库的DBA权限，以便创建同步用户及查看日志。

## 2. 安装部署

KFS支持分离部署和集中部署两种模式。推荐采用<strong>分离部署</strong>，将管理节点、采集节点、投递节点分散部署，适用于大多数异构同步场景。若采用Redo方式同步数据，或目标端为特定兼容模式，则必须采用集中部署。

### 2.1 Linux环境安装步骤

1.  <strong>解压安装包</strong>
    将安装包上传至服务器，解压至指定目录。
    ```bash
    # 示例：解压KFS安装包
    tar -zxvf kfs-installer-linux.tar.gz
    cd kfs-install
    ```
    <strong>预期结果</strong>：生成包含`bin`、`conf`、`lib`等核心子目录的安装目录。

2.  <strong>执行安装脚本</strong>
    进入安装目录，执行安装脚本。
    ```bash
    ./install.sh
    ```
    <strong>预期结果</strong>：脚本执行完毕，无报错信息，安装目录结构完整。

3.  <strong>验证安装</strong>
    检查安装目录结构及核心文件是否存在。
    ```bash
    ls -l kfs_home/bin/
    ls -l kfs_home/conf/flysync.ini
    ```
    <strong>预期结果</strong>：`bin`目录下存在启动脚本，`conf`目录下存在配置文件`flysync.ini`。

### 2.2 Windows环境安装步骤

1.  <strong>运行安装向导</strong>
    双击运行`.exe`安装包，按照向导提示选择安装路径。
2.  <strong>服务注册</strong>
    安装过程中会自动注册Windows服务。
    <strong>预期结果</strong>：在Windows服务管理器中可见Kingbase FlySync相关服务，状态为“已停止”或“手动”。

## 3. 配置步骤

KFS的核心配置集中在`flysync.ini`文件中，需根据同步拓扑（源端/目标端）进行详细配置。

### 3.1 基础配置与HA设置

在`flysync.ini`中配置默认参数及高可用（HA）集群信息。若需启用HA，需配置`repl_ha_cluster_mode=true`及相关集群节点列表。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 示例HA配置，需根据实际IP修改
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```
<strong>预期结果</strong>：配置文件语法正确，无冲突的IP或端口配置。

### 3.2 源端CDC捕获配置（以关系型数据库为例）

当源端为关系型数据库时，KFS支持通过Logminer等工具解析日志获取增量数据。

1.  <strong>配置源端连接</strong>
    在`flysync.ini`中定义源端节点，指定`datasource-type`为对应数据库类型。
    ```ini
    [source_db]
    role=master
    master=DB_HOST
    members=DB_HOST
    kufl-port=3112
    replication-host=DB_HOST
    replication-port=1521
    replication-user=sync_user
    replication-password=<your_password>
    datasource-type=oracle
    ```
2.  <strong>启用日志解析</strong>
    确保源端数据库已开启附加日志（Supplemental Logging），并在KFS配置中指定相关参数。
    <strong>预期结果</strong>：KFS能成功连接源端数据库，并检测到日志变化。

### 3.3 同步范围过滤配置

为避免全表同步导致性能下降，建议通过参数指定同步范围。KFS解析DML时，默认解析所有表对象，可通过`property=replicator.filter.replicate.do`指定特定库或表。

```ini
# 示例：仅同步 flysync 库下的所有表的 DML
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
<strong>⚠️警告</strong>：错误配置可能导致同步数据不全或性能严重下降。请根据业务需求精确配置正则表达式。

### 3.4 目标端投递配置

定义目标端节点，指定目标数据库类型及连接信息。

```ini
[target_db]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<your_password>
datasource-type=kingbase
```
<strong>预期结果</strong>：目标端配置无误，KFS具备向目标库写入数据的能力。

## 4. 验证测试

配置完成后，需启动服务并验证同步链路是否畅通。

### 4.1 服务启动与状态检查

1.  <strong>启动服务</strong>
    ```bash
    # 启动KFS replicator服务
    replicator start
    ```
2.  <strong>检查服务状态</strong>
    使用`fsrepctl`命令检查服务状态。
    ```bash
    fsrepctl services
    # 或检查特定服务状态
    fsrepctl -service replicator status
    ```
    <strong>预期结果</strong>：输出中显示`state: ONLINE`，表示服务正常运行。若显示`OFFLINE`或`ERROR`，请检查日志。

### 4.2 同步链路连通性验证

1.  <strong>源端插入测试数据</strong>
    在源端数据库插入一条测试记录。
    ```sql
    INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_cdc');
    COMMIT;
    ```
2.  <strong>观察目标端数据</strong>
    在目标端数据库查询该表。
    ```sql
    SELECT * FROM flysync.test_table WHERE id = 1;
    ```
    <strong>预期结果</strong>：目标端应能实时（或低延迟）看到插入的数据。

3.  <strong>管控平台验证</strong>
    登录KFS可视化管控平台，查看“拓扑图”中链路状态是否为绿色（正常），并观察“同步状态”面板中的速率进度信息是否增长。

### 4.3 数据一致性校验

KFS支持数据一致性比对和修复功能。

1.  <strong>执行比对任务</strong>
    在管控平台创建并执行“数据一致性比对”任务。
2.  <strong>查看比对报告</strong>
    检查比对结果，确认无差异或差异已自动修复。
    <strong>预期结果</strong>：比对任务完成，报告指出“数据一致”或差异已修复。

## 5. 常见问题

### Q：同步链路中断，无法自动恢复？
A：KFS具备高容错能力，支持断点续传。节点故障重启后，通常会自动恢复同步。若未恢复，请检查源端数据库日志是否归档完整，或检查网络连通性。查看`fsrepsvc.log`或`failure_record_file.log`获取具体断点信息。

### Q：如何指定只同步特定表？
A：修改`flysync.ini`中的`property=replicator.filter.replicate.do`参数，使用正则表达式指定库名和表名。例如：`db1.table1,db2.table.*`。

### Q：关系型数据库作为源端时，日志解析失败？
A：常见原因包括：1. 数据库未开启附加日志（Supplemental Logging）；2. 日志解析工具参数配置与数据库版本不匹配；3. 同步用户权限不足。请确认数据库配置及KFS参数设置正确。

### Q：可视化管控平台无法访问？
A：检查防火墙是否放行管控平台默认端口（如8089）。检查`flysync.ini`中管控平台IP配置是否正确，以及服务是否已启动。

### Q：异构数据源类型报错？
A：KFS支持丰富的异构数据源。请确认目标数据库版本在KFS支持列表中，并安装对应的JDBC驱动到KFS的`lib`目录下。具体兼容性建议联系厂商确认。

## 6. 最佳实践

*   <strong>拓扑设计</strong>：对于大规模数据同步，建议采用“一对多”或“级联”拓扑结构，避免源端压力过大。KFS支持一对一、一对多、多对一、级联等多种拓扑任意组合。
*   <strong>监控告警</strong>：充分利用KFS统一的可视化管控平台，配置同步速率、延迟的告警阈值，及时发现同步滞后。
*   <strong>定期校验</strong>：对于核心业务数据，建议定期运行数据一致性比对任务，确保源端和目标端数据完全一致。
*   <strong>资源隔离</strong>：若采用分离部署，建议将采集节点（Capture）和投递节点（Replicator）部署在独立服务器上，避免资源争抢影响同步性能。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
