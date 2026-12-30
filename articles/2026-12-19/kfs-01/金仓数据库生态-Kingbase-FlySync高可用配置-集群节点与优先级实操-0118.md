# 金仓数据库生态｜Kingbase FlySync高可用配置：集群节点与优先级实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f39d133a-fdcc-4e1d-afd5-d4092621ce2c.webp)

本文档旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，完成KFS高可用（HA）集群的核心配置。操作目标是在Linux环境下，通过修改配置文件定义集群节点身份、IP端口及选举优先级，确保在主节点故障时系统能自动完成切换。本指南基于 `V002R002Bxxxx-ha` 版本，重点解决节点定义与优先级设置问题，保障同步链路的高可用性。

## 环境准备

在开始配置前，请确保目标服务器满足以下基础条件：
- 操作系统为Linux发行版，具备root或具备sudo权限的安装用户。
- 网络互通：集群内所有节点之间必须能互相ping通，且防火墙已放行KFS所需的通信端口。
- 时间同步：建议配置NTP服务，确保集群内各节点时间误差在秒级以内，避免日志时间戳混乱影响故障排查。

## 安装部署

KFS HA版本的安装通常基于解压后的目录结构进行。请确保已下载对应版本的压缩包 `KingbaseFlySync-V002R002Bxxxx-ha.tar.gz`。

1.  <strong>解压安装包</strong>
    将压缩包解压至目标安装目录，例如 `/opt/kfs/`。
    ```bash
    tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz -C /opt/kfs/
    ```
    预期结果：目录 `/opt/kfs/KingbaseFlySync-V002R002Bxxxx-ha/` 下生成完整的程序文件及配置目录。

2.  <strong>初始化基础配置</strong>
    进入安装目录，确保 `flysync.ini` 文件存在且包含基本的安装路径和RMI端口配置。
    ```bash
    cd /opt/kfs/KingbaseFlySync-V002R002Bxxxx-ha/
    # 检查 flysync.ini 是否存在，若不存在需按标准模板创建
    ```
    ⚠️ <strong>警告</strong>：请勿手动修改 `flysync.ini` 中的 `install-directory`，除非你明确知道该路径与后续HA配置文件的相对路径关系。

3.  <strong>校验配置</strong>
    使用 `fspm validate` 命令校验基础配置文件的语法正确性。
    ```bash
    ./fspm validate
    ```
    预期结果：终端输出 `Validation successful` 或类似成功提示，无报错信息。

## 配置步骤

KFS HA配置的核心在于修改HA包目录下的 `config.properties` 文件。该文件位于 `KingbaseFlySync-V002R002Bxxxx-ha/conf/` 目录下。

### 1. 核心配置文件定位

请导航至HA包的conf目录，找到 `config.properties` 文件。这是控制HA集群行为的关键文件，主要包含 `dataPath`、`groupId`、`nodeId` 和 `nodeLists` 四个核心键值。

```bash
cd /opt/kfs/KingbaseFlySync-V002R002Bxxxx-ha/conf/
ls -l config.properties
```

### 2. 配置节点ID与优先级 (`nodeId`)

`nodeId` 是唯一标识集群中每个节点的身份，格式为 `IP:Port::Priority`。

- <strong>IP</strong>: 节点的实际IP地址。
- <strong>Port</strong>: HA通信端口，默认示例值为 <strong>8081</strong>。
- <strong>Priority</strong>: 优先级数值。<strong>数字越大，优先级越高</strong>，在选举过程中更有可能被选为主节点（Master）。

假设集群有两台机器，IP分别为 `DB_HOST` 和 `DB_HOST`。我们希望 `DB_HOST` 作为主节点，则其优先级应设得更高。

在 `DB_HOST` 上编辑 `config.properties`：
```properties
# 节点1：主节点候选，优先级设为100
nodeId=DB_HOST:8081::100
```

在 `DB_HOST` 上编辑 `config.properties`：
```properties
# 节点2：备节点候选，优先级设为90
nodeId=DB_HOST:8081::90
```

<strong>验证方法</strong>：检查每台机器上的 `nodeId` 是否与其实际IP一致，且优先级符合预期设计。

### 3. 配置集群节点列表 (`nodeLists`)

`nodeLists` 定义了集群中所有参与HA选举的节点 `nodeId` 列表，使用英文逗号分隔。<strong>必须包含集群内的所有节点</strong>，包括当前正在配置的节点本身。

在 `DB_HOST` 和 `DB_HOST` 上，`nodeLists` 的值必须完全一致：

```properties
# 集群节点列表，包含所有节点ID
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

同时配置数据路径，确保HA状态数据持久化：
```properties
# 数据路径，相对或绝对路径均可，建议指向独立磁盘
dataPath=../data
# 集群ID，同一集群内必须唯一
groupId=kfsha_cluster_01
```

⚠️ <strong>警告</strong>：`nodeLists` 中的节点集合必须与 `nodeId` 定义的节点完全对应。如果 `nodeLists` 中遗漏了某个节点，该节点将无法参与选举或同步，可能导致脑裂或选举失败。

## 验证测试

配置完成后，需启动服务并验证HA链路状态。

1.  <strong>启动服务</strong>
    在安装目录下启动KFS服务。
    ```bash
    ./replicator start
    ```

2.  <strong>检查服务状态</strong>
    使用 `fsrepctl` 命令检查服务是否上线，并观察HA状态。
    ```bash
    ./fsrepctl services
    ```
    预期结果：
    - 服务状态显示为 `state: ONLINE`。
    - 若配置正确，HA模块应自动识别主备角色。可通过日志或监控界面查看当前主节点是否为优先级较高的节点。

3.  <strong>故障切换验证（可选）</strong>
    模拟主节点故障，观察备节点是否自动接管。
    - 停止主节点服务：`./replicator stop`
    - 在备节点执行 `fsrepctl services`，确认其状态仍为 `ONLINE` 且角色变为 Master（具体角色标识需参考对应版本的日志输出，如 `master: true` 或类似标识）。
    - 恢复主节点，观察是否重新加入集群并变为 Slave 或根据优先级重新选举。

## 常见问题

### Q：KFS-HA 配置中 `nodeId` 的优先级数值越大代表角色越重要吗？
A：是的。在KFS HA机制中，<strong>数字越大优先级越高</strong>。在发生主节点故障需要重新选举时，系统会优先选择优先级数值更大的节点作为新的主节点。

### Q：`nodeLists` 参数中是否必须包含当前正在配置的这个节点本身？
A：必须包含。`nodeLists` 定义了参与HA集群的所有成员列表，当前节点作为集群的一员，其 `nodeId` 必须出现在 `nodeLists` 中，否则该节点无法正确参与集群共识和选举。

### Q：如果修改了 `nodeId` 中的 IP 地址或端口，需要重启服务吗？
A：需要。`nodeId` 是节点的身份标识，修改后节点将无法与集群其他节点建立正确的HA通信链路。修改配置后，必须重启KFS服务以使新配置生效。

### Q：集群中是否允许存在两个节点优先级相同的情况？
A：不建议。虽然某些HA算法可能通过其他机制（如IP大小）解决平局，但<strong>明确设置不同的优先级</strong>是最佳实践，可避免选举不确定性，确保主节点切换的可预测性。

### Q：如何确认 HA 切换已经成功生效？
A：通过检查服务状态和日志确认。执行 `fsrepctl services` 查看当前节点状态是否为 `ONLINE`，并检查 `fsrepsvc.log` 中是否有主备切换的日志记录（如 `switch to master` 或 `become master`）。同时，观察同步链路是否由新主节点继续提供服务。

## 最佳实践

💡 <strong>建议</strong>：在配置 `nodeLists` 时，务必使用文本编辑器仔细核对逗号分隔符，确保没有多余的空格或遗漏的节点。集群节点列表的完整性是HA正常运行的基础，任何配置不一致都可能导致选举失败或服务不可用。

💡 <strong>建议</strong>：优先选择性能更强、网络更稳定的服务器作为高优先级节点，并将其配置为主节点候选。这样可以确保在正常运维或故障切换时，关键业务流量始终由性能最优的节点承载。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
