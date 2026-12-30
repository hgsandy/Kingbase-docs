# 金仓数据库生态｜Kingbase FlySync高可用集群配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

## 1. 操作目标

本文档旨在指导已获得电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)授权的用户，完成 KFS 高可用（HA）集群的搭建与基础配置。

- <strong>适用场景</strong>：多节点部署 KFS 以实现服务的高可用性，确保在主节点故障时，备用节点能自动接管服务。
- <strong>适用环境</strong>：Linux 操作系统，已安装 JDK 环境（具体版本参考安装文档）。
- <strong>核心目标</strong>：掌握 `config.properties` 中 HA 相关参数的配置方法，理解优先级机制，并完成集群连通性验证。

## 2. 环境准备

在开始配置 HA 集群前，请确保满足以下前置条件：

1. <strong>网络互通</strong>：所有参与 HA 集群的服务器节点之间必须网络互通，且防火墙已开放 KFS 默认通信端口 <strong>8081</strong>。
2. <strong>时间同步</strong>：确保所有集群节点系统时间误差在秒级以内，避免日志混乱或心跳检测误判。
3. <strong>资源预留</strong>：
   - 每个节点需分配足够的磁盘空间用于存放同步日志和元数据。
   - 建议每个节点至少预留 4GB 内存供 KFS 进程使用。
4. <strong>前置检查清单</strong>：
   - [ ] 确认各节点主机名解析正常（`/etc/hosts` 或 DNS）。
   - [ ] 确认 `java -version` 可用。
   - [ ] 确认解压后的 KFS 安装包（如 `KingbaseFlySync-V002R002Bxxxx-ha.tar.gz`）已分发至所有目标节点。

## 3. 安装部署

*注：本节为通用安装框架，具体解压路径请根据实际规划调整。*

### 步骤 1：解压安装包

在所有目标节点上执行解压操作。

```bash
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz -C /opt/kingbasefs/
```

<strong>预期结果</strong>：`/opt/kingbasefs/` 目录下出现 KFS 的可执行脚本和配置目录结构。

### 步骤 2：创建运行用户（推荐）

为了安全起见，建议创建专用用户运行 KFS 服务。

```bash
useradd -m kingbasefs
chown -R kingbasefs:kingbasefs /opt/kingbasefs/
```

<strong>预期结果</strong>：文件权限归属于 `kingbasefs` 用户。

<strong>验证方法</strong>：
```bash
ls -l /opt/kingbasefs/
```
确认目录所有者为 `kingbasefs`。

## 4. 配置步骤

HA 集群的核心在于 `config.properties` 文件的配置。请根据官方部署手册中的规范进行以下关键参数设置。

### 步骤 1：定位配置文件

找到每个节点安装目录下的 `config.properties` 文件。

### 步骤 2：配置节点标识与列表

HA 集群通过 `nodeId` 和 `nodeLists` 两个参数定义集群成员及其优先级。

<strong>关键参数说明</strong>：
- <strong>端口</strong>：固定使用 <strong>8081</strong>。
- <strong>地址格式</strong>：`IP:PORT::PRIORITY`
- <strong>优先级规则</strong>：数值越大，优先级越高，越优先被选举为活跃主机（Leader）。

<strong>配置示例</strong>：
假设集群包含 3 个节点，IP 分别为 `DB_HOST`, `DB_HOST`, `DB_HOST`。

1. <strong>节点 A (主节点候选，最高优先级)</strong>：
   ```properties
   # 当前节点的身份标识
   nodeId=DB_HOST:8081::100

   # 集群中所有节点的列表
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:8081::0
   ```

2. <strong>节点 B (备节点候选，中等优先级)</strong>：
   ```properties
   nodeId=DB_HOST:8081::90
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:8081::0
   ```

3. <strong>节点 C (备节点候选，最低优先级)</strong>：
   ```properties
   nodeId=DB_HOST:8081::0
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:8081::0
   ```

> <strong>注意</strong>：`nodeLists` 在所有节点上必须保持一致，且包含当前节点自身。如果配置不一致，可能导致集群脑裂或无法选举。

### 步骤 3：配置其他 HA 相关参数

- <strong>心跳与超时</strong>：通常无需修改默认值，除非网络环境极不稳定。
- <strong>数据目录</strong>：确保 `dataDir` 指向有足够空间的独立磁盘。

<strong>验证方法</strong>：
对比所有节点的 `config.properties`，确认 `nodeLists` 内容完全一致，且 `nodeId` 的 IP 地址与本机 IP 匹配。

## 5. 验证测试

### 步骤 1：启动集群

按照优先级从高到低的顺序启动节点（先启动高优先级节点有助于快速形成主节点，但非强制）。

```bash
# 在每个节点执行
sh /opt/kingbasefs/bin/start.sh
```

### 步骤 2：检查进程状态

```bash
ps -ef | grep kingbasefs
```

<strong>预期结果</strong>：所有节点上的 KFS 进程均处于运行状态。

### 步骤 3：验证 HA 选举结果

查看高优先级节点（如 `DB_HOST`）的日志或管理界面。

- <strong>日志验证</strong>：在 `logs/` 目录下搜索关键字 `Leader` 或 `Active`。
- <strong>预期现象</strong>：优先级最高的节点（`PRIORITY=100`）应被识别为活跃主机。

### 步骤 4：故障转移测试（可选）

1. 停止优先级最高的节点（Leader）：`sh stop.sh`。
2. 观察日志，确认次高优先级节点（`PRIORITY=90`）是否自动切换为新的 Leader。
3. 恢复原 Leader 节点，观察其是否以 Follower 身份重新加入集群。

## 6. 常见问题

### Q：KFS HA 集群中，如果优先级相同的节点同时存活，会发生什么？
A：KFS 依赖优先级数值决定主备关系。如果配置了相同优先级，可能导致选举冲突或行为不可预测。建议每个节点设置唯一的优先级数值（如 100, 90, 80）。

### Q：节点地址格式中的端口号可以修改吗？
A：根据现有配置规范，KFS HA 内部通信默认使用 <strong>8081</strong> 端口。除非经过特殊定制开发或文档明确说明支持自定义端口映射，否则建议保持 8081 不变，以确保兼容性。

### Q：如何判断当前集群中哪个节点是活跃的主节点（Leader）？
A：检查各节点 `logs` 目录下的日志文件，搜索 "Leader elected" 或类似关键字。通常优先级最高的节点在正常状态下会显示为 Leader。

### Q：如果某个节点宕机，集群多久能完成故障转移？
A：故障转移时间取决于心跳检测间隔和超时设置。默认情况下，通常在几十秒内完成。若需优化此时间，需调整心跳相关参数（具体参数值需参考详细配置手册）。

### Q：`nodeLists` 中配置的节点数量有硬性限制吗？
A：文档未明确给出最大节点数限制，但通常 HA 集群建议采用奇数个节点（如 3 或 5）以避免脑裂并保证仲裁。最小节点数通常建议至少 3 个以实现可靠的高可用（基于通用 HA 实践，具体限制请查阅版本特定文档）。

## 7. 最佳实践

1. <strong>优先级规划</strong>：在生产环境中，建议将核心业务所在的节点设置为最高优先级（如 100），其他节点按重要性递减（90, 80...），确保核心服务可用性。
2. <strong>网络隔离</strong>：KFS 节点间通信端口 8081 仅对内网开放，严禁对公网暴露，防止未授权访问导致集群配置被篡改。
3. <strong>日志监控</strong>：配置外部日志收集系统（如 ELK），重点监控包含 "Error", "Failover", "Leader" 关键字的日志，以便快速发现 HA 切换事件。
4. <strong>配置备份</strong>：每次修改 `config.properties` 后，务必备份原文件。HA 配置错误可能导致集群无法启动，备份是快速回退的关键。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
