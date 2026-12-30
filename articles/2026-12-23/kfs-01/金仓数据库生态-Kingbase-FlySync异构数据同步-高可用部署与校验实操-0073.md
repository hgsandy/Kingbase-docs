# 金仓数据库生态｜Kingbase FlySync异构数据同步：高可用部署与校验实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/abc6b621-e356-4c54-9cba-7207f7f1d858.webp)

本文档面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。我们将完成KFS高可用集群的部署配置，并验证异构数据同步链路的稳定性与数据一致性。

<strong>适用环境</strong>：
- 源端与目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- 网络互通，具备操作系统root/sudo权限及数据库同步账号权限。

## 1. 环境准备

在正式安装前，必须确保源端数据库已开启必要的日志捕获能力，这是实现增量同步的基础。

- <strong>源端配置</strong>：
    - 开启归档日志及补充日志（Supplemental Logging），确保CDC（变更数据捕获）能力。
    - 创建专用的同步账号，并赋予读取归档日志及系统表的权限。
- <strong>网络与系统检查</strong>：
    - 确认防火墙已开放关键端口：默认RMI端口 `11000`，KUFL端口 `3112`，管控平台默认端口 `8089`。
    - <strong>注意</strong>：HA管理界面示例端口为 `8081`，实际部署中若使用自定义端口，请确保配置文件中保持一致。
    - 检查源端与目标端的系统时区是否一致，避免时间戳同步错误导致的数据偏差。

## 2. 安装部署

KFS的安装过程标准化，需严格遵循解压、配置、校验、启动的流程。

### 步骤1：解压与初始化

将安装包解压至指定目录，并在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件。

```bash
# 解压安装包（示例）
tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install
```

<strong>预期结果</strong>：`/opt/kfs/install` 目录下生成完整的KFS运行文件。

### 步骤2：配置与校验

在 `flysync.ini` 中配置基础参数，包括安装目录、RMI端口及HA集群信息。配置完成后，执行 `fspm validate` 校验配置文件的语法正确性。

<strong>⚠️ 警告</strong>：生产环境务必修改默认密码，禁止使用弱口令，确保管理服务的安全性。

```bash
# 校验配置文件
./fspm validate
```

<strong>预期结果</strong>：命令行输出 `Validate success`，无报错信息。

### 步骤3：安装与启动

执行安装命令，将配置写入系统环境，复制 `license.dat` 到安装目录，最后启动服务。

```bash
# 执行安装
./fspm install

# 复制License文件
cp license.dat /opt/kfs/install/

# 启动Replicator服务
./replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，确认输出中包含 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志排查原因。

## 3. 高可用（HA）配置步骤

KFS支持高可用部署，确保在主节点故障时自动切换，保障同步链路不中断。HA配置涉及源端集群与目标端集群的独立配置，严禁混淆。

### 关键配置项

在 `flysync.ini` 的 `[defaults]` 段中，需配置HA集群模式及节点列表。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>注意</strong>：
- `repl_ha_local_cluster_*` 对应目标端集群成员。
- `repl_ha_master_cluster_*` 对应源端集群成员。
- 节点格式为 `IP:端口::优先级`，虚拟节点端口可设为 `-1` 仅参与仲裁。

### 启动与验证

修改HA配置文件 `config.properties`（位于HA包conf目录），确保 `groupId`、`nodeId` 与 `nodeLists` 一致。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>验证方法</strong>：
1. 重启KFS服务。
2. 访问管控平台 `http://<IP>:8089`，确认HA管理界面可登录。
3. 执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全上线。
4. 检查日志 `fsrepsvc.log`，确认主备节点注册成功，且HA状态显示为Active/Standby。

<strong>💡 建议</strong>：HA至少需要2台机器加1个虚拟节点。未达到半数节点在线时，HA不会进行选主切换，请确保集群节点数量满足要求。

## 4. 异构同步配置与验证测试

配置同步拓扑（如一对一、一对多），并验证数据同步的一致性与延迟。

### 同步范围控制

通过 `property` 参数精确控制同步对象范围，避免全库同步带来的性能开销。

```ini
[mysql_master]
role=master
# 指定同步的库.表，支持通配符
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 数据一致性校验实操

KFS提供多种校验模式，确保异构数据同步后无丢失、无差异。

<strong>方法一：图形化界面校验</strong>
在KFS控制台发起校验任务，系统自动比对源端与目标端数据。
<strong>预期结果</strong>：生成校验报告，显示差异数据行数。若差异为0，则数据一致。

<strong>方法二：命令行/MD5模式校验</strong>
使用命令工具对指定库表进行MD5比对，适用于自动化脚本集成。
<strong>预期结果</strong>：返回校验结果码，`0` 表示一致，非 `0` 表示存在差异。

<strong>自动修复</strong>：
开启“校验后自动修复”选项，KFS将自动同步差异数据。

<strong>⚠️ 警告</strong>：执行自动修复前，请务必备份目标端数据，防止误修复导致的数据覆盖。

### 链路验证

1. 在源端插入测试数据。
2. 观察目标端是否在亚秒级内同步完成。
3. 检查KFS监控界面，确认 `appliedLastSeqno` 持续增长，`appliedLatency` 保持低位。

## 5. 常见问题

### Q：HA节点无法注册？
A：检查防火墙是否开放 `11000`（RMI）和 `8081`（HA示例端口）端口，确认 `hosts` 文件解析正确，且节点IP与配置一致。

### Q：异构同步报错“源端日志不足”？
A：检查源端（如Oracle/MySQL）是否开启补充日志（Supplemental Logging）及归档日志。重启捕获进程后重试。

### Q：数据校验显示不一致，但自动修复失败？
A：检查目标端表结构是否与源端完全一致（字段类型、长度、字符集）。结构不一致时，需先同步DDL结构，再重试数据修复。

### Q：同步延迟突然升高？
A：检查网络带宽及目标端数据库负载。大批量DDL操作或长事务可能阻塞同步链路，建议避开业务高峰期执行。

### Q：如何监控同步状态？
A：通过KFS控制台“监控”页面查看实时吞吐量、延迟及队列堆积情况。命令行可使用 `fsrepctl status` 查看服务状态。

## 6. 最佳实践

- <strong>配置优化</strong>：根据数据量调整Extract和Delivery的线程数，避免资源争用。
- <strong>校验策略</strong>：生产环境建议每日执行一次精简模式校验，每周执行一次全量MD5校验，确保数据长期一致性。
- <strong>备份机制</strong>：在配置自动修复前，务必对目标端进行快照或备份，建立数据恢复的安全底线。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
