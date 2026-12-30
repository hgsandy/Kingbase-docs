# 金仓数据库生态｜异构数据库同步：Kingbase FlySync部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d1b5ad23-9930-4aa4-8b28-21a2cdca143a.webp)

本文旨在为已采购电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的DBA和运维工程师提供一份“跟着做就能跑通”的实操指南。KFS是一款支持异构数据实时、增量同步的高可靠软件，基于物理日志解析技术，具备事务级一致性、断点续传及可视化监控能力。本文覆盖从环境准备、安装部署、配置验证到常见故障排查的全流程，帮助读者快速建立稳定的异构数据库同步链路。

## 1. 操作目标与适用环境

本指南适用于异构数据库间（如多种主流关系型数据库、开源数据库及云数据库迁移到[金仓数据库/KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/Config_Mgmt/)）的实时同步、容灾备份及数据迁移场景。目标受众为具备基础Linux操作及数据库管理经验的运维工程师。

**核心目标**：通过标准化步骤，完成KFS服务端部署、源/目标端连接配置及同步任务验证。

**适用环境**：
- **操作系统**：主流Linux发行版（如CentOS、RedHat、Ubuntu等）。
- **JDK版本**：需安装JDK 8或更高版本，确保Java运行环境兼容。
- **网络要求**：源数据库、目标数据库及KFS服务器之间需保持低延迟连通，特定端口需开放。

## 2. 环境准备

在正式安装前，必须完成系统依赖检查与端口规划，这是确保同步链路稳定的基础。

### 2.1 系统与环境要求

1.  **检查Java版本**：
    ```bash
    java -version
    ```
    预期结果：输出JDK版本信息，版本不低于1.8。

2.  **检查磁盘空间**：
    确保KFS安装目录及日志目录所在分区有足够空间，建议预留至少10GB以上空间用于日志缓冲。

### 2.2 前置依赖检查

1.  **源端数据库配置**：
    - **Oracle**：需开启归档模式（Archive Log Mode），并开启最小附加日志（Supplemental Logging）。
    - **MySQL**：需开启Binlog，且格式必须为`ROW`模式。
    - **SQL Server**：需开启事务日志备份。

2.  **目标端数据库配置**：
    在目标库（如金仓数据库/KingbaseES）中创建专用同步用户，并授予必要的读写权限。
    ```sql
    CREATE USER sync_user WITH PASSWORD 'REDACTED';
    GRANT CONNECT, RESOURCE, DBA TO sync_user; -- 权限需根据具体数据库类型调整
    ```
    预期结果：用户创建成功，且具备对应数据库的读写权限。

### 2.3 端口规划

KFS实例内部通信依赖特定端口，需在防火墙中提前开放。

| 端口号 | 用途 | 默认值 | 备注 |
| :--- | :--- | :--- | :--- |
| 11000 | RMI/JMX通信端口 | 11000 | 用于管控平台与实例通信 |
| 3112 | KUFL端口 | 3112 | 用于日志解析与传输 |
| 8089 | 管控平台HTTP端口 | 8089 | 可视化监控访问 |
| 8090 | 服务中心端口 | 8090 | 服务管理 |
| 8091 | 比对服务端口 | 8091 | 数据校验服务 |

⚠️ **警告**：请勿随意修改默认端口，若需修改，请确保所有节点配置一致，并同步更新防火墙策略。

## 3. 安装部署

KFS的安装采用命令行形态，流程标准化，便于自动化运维。

### 3.1 解压与初始化

1.  **解压安装包**：
    ```bash
    tar -zxvf kfs-installer.tar.gz -C /opt/
    ```
    预期结果：`/opt/kfs`目录下生成安装文件。

2.  **配置基础参数**：
    在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    ```
    预期结果：配置文件生成，无语法错误。

### 3.2 执行安装校验

1.  **校验配置**：
    ```bash
    fspm validate
    ```
    预期结果：输出`Validation passed`，表示配置合法。

2.  **执行安装**：
    ```bash
    fspm install
    ```
    预期结果：服务进程启动，日志中无ERROR级别报错。

3.  **加载License**：
    将`license.dat`文件复制到`install-directory`目录下。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

4.  **启动服务**：
    ```bash
    replicator start
    ```

### 3.3 验证服务状态

使用`fsrepctl`命令检查服务状态。
```bash
fsrepctl services
```
预期结果：关键组件状态显示为`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`/opt/kfs/install/logs/fsrepsvc.log`。

## 4. 配置步骤

配置的核心在于定义源端与目标端的连接信息，并通过过滤规则精确控制同步范围。

### 4.1 配置源端连接

在`flysync.ini`中配置源端（以MySQL为例）：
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
enable-heterogeneous-master=true
```
**关键配置**：`datasource-type`需与源数据库类型一致（如`oracle`、`mysql`、`sqlserver`）。

### 4.2 配置目标端连接

在`flysync.ini`中配置目标端（以金仓数据库/KingbaseES为例）：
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
预期结果：源端与目标端配置完成，IP、端口、用户信息准确无误。

### 4.3 配置同步任务与过滤规则

通过`property`参数指定同步范围，避免全表同步带来的性能压力。
```ini
[defaults]
# 示例：同步所有以flysync开头的模式
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
⚠️ **警告**：正则表达式配置错误可能导致同步为空或全量污染。建议先在测试环境验证`replicate.do`规则。

### 4.4 启动同步链路

修改配置后，需重启服务以生效。
```bash
replicator restart
```
预期结果：服务重启成功，日志中显示开始解析源端日志。

## 5. 验证测试

部署完成后，需通过多维度验证确保同步链路正常。

### 5.1 基础连通性验证

1.  **检查端口监听**：
    ```bash
    netstat -tlnp | grep -E '11000|3112'
    ```
    预期结果：显示RMI端口（11000）和KUFL端口（3112）处于LISTEN状态。

2.  **检查服务状态**：
    ```bash
    fsrepctl -service replicator status
    ```
    预期结果：输出中包含`state: ONLINE`。

### 5.2 数据同步验证

1.  **源端插入数据**：
    ```sql
    INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
    ```

2.  **目标端查询验证**：
    ```sql
    SELECT * FROM flysync.test_table WHERE id = 1;
    ```
    预期结果：目标端在亚秒级内出现相同数据记录。

3.  **监控指标查看**：
    登录管控平台，查看“同步速率”和“延迟”指标。
    **关键信息**：正常状态下，同步延迟应保持在毫秒级，且`appliedLastSeqno`持续增长。

### 5.3 异常恢复验证（可选）

模拟网络中断或进程停止，恢复后观察是否自动续传。
```bash
# 模拟停止
replicator stop
# 恢复
replicator start
```
预期结果：服务启动后，自动从断点处继续同步，无数据丢失。

## 6. 常见问题

### Q: 连接失败，提示权限不足或网络不通？
A: 检查源/目标数据库用户权限是否正确，以及防火墙是否放行了RMI（11000）和KUFL（3112）端口。

### Q: 同步延迟高，甚至出现堆积？
A: 检查源端数据库日志IO性能，以及网络带宽是否充足。若源端日志生成过快，可适当增加KUFL缓冲区大小。

### Q: 数据不一致，目标端缺少数据？
A: 检查`replicate.do`过滤规则是否配置正确，是否误过滤了目标表。启用KFS的数据校验功能进行差异查看与修复。

### Q: 端口冲突，服务无法启动？
A: 修改`flysync.ini`中的`rmi-port`或`kufl-port`，确保端口未被其他进程占用，然后重启服务。

### Q: 全量搬迁速度慢？
A: 全量搬迁性能受硬件配置影响较大。建议分批次搬迁，并参考官方技术资料优化IO与内存配置。

## 7. 最佳实践

### 💡 建议：启用可视化监控与告警
配置KFS可视化监控，设置同步延迟和速率阈值告警。**关键信息**：实时监控能及时发现同步断点，避免数据不一致问题扩大。

### 💡 建议：安全加固
修改默认端口，使用强密码策略，并定期轮换同步用户密码。若网络环境复杂，建议启用传输加密通道。

### 💡 建议：定期维护
定期清理历史日志，监控磁盘IO及内存占用。KFS基于日志解析，日志堆积可能导致性能下降，建议设置日志轮转策略。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
