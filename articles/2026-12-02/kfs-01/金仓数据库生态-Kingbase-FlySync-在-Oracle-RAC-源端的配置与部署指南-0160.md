# 金仓数据库生态｜Kingbase FlySync 在 Oracle RAC 源端的配置与部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3524a848-795d-4540-8834-a689db392535.webp)

本文旨在指导 DBA 和运维工程师在 Oracle RAC 环境下完成电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)源端的部署与基础配置。适用场景包括异构数据同步、实时数据迁移以及从多种主流关系型数据库到异构库的数据集成。通过本文，您可以确认 KFS 对 Oracle RAC 的支持情况，掌握前置配置要求，并学会选择正确的解析方式以验证同步链路连通性。

## 1. 环境准备

在开始安装之前，必须确保源端 Oracle RAC 环境满足 KFS 的安装前置要求。KFS 支持基于 Oracle RAC 和 Oracle RAC One Node 作为源端的数据同步，但正确的用户权限和网络配置是稳定运行的基石。

### 1.1 系统与环境要求

请确保操作系统兼容，并确认 Oracle 数据库版本符合 RAC 架构要求。网络方面，源端 RAC 节点必须与 KFS 管理节点及目标端服务器保持双向连通。

### 1.2 前置检查清单

**步骤 1：创建安装用户及组**

创建专用安装用户 `flysync`，并将其加入 `flysync` 用户组及 `mysql` 附加组。这是官方前置检查清单中的强制要求，旨在兼容潜在的依赖组件或权限需求。

```bash
# 创建用户组
groupadd flysync
groupadd mysql

# 创建用户并加入组
useradd -g flysync -G mysql flysync
```

**预期结果**：执行 `id flysync` 应显示用户属于 `flysync` 主组和 `mysql` 附加组。

**步骤 2：准备目录与文件**

将 KFS 安装文件包和 `license.dat` 文件上传至 `/home/flysync` 目录下。同时，配置 `/etc/hosts` 文件，确保包含源端和目标端服务器的 IP 映射，以便各节点间能正确解析主机名。

**预期结果**：`/home/flysync` 目录下存在安装包和 License 文件，且 `ping` 目标端主机名可通。

## 2. 安装部署

KFS 的安装采用标准命令行形态，无需复杂的图形化向导。核心在于正确解压、验证配置并启动服务。

### 2.1 上传与解压

**步骤 3：解压安装包**

切换到 `flysync` 用户，在 `/home/flysync` 目录下执行解压命令。

```bash
# 假设安装包名为 flysync.tar.gz
tar -zxvf flysync.tar.gz
```

**预期结果**：解压后生成 `install` 目录及相关脚本文件。

**验证方法**：检查解压后的目录结构，确认 `fspm` 等核心脚本存在且可执行。

### 2.2 源端服务初始化

**步骤 4：配置 flysync.ini**

在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。对于 Oracle RAC 源端，**关键配置是指定同步服务角色为 `master`**。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 相关配置（若需高可用）
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
# ... 其他 HA 参数

[oracle_rac_source]
role=master
master=DB_HOST
members=DB_HOST
# 源端具体配置...
```

**预期结果**：配置文件语法正确，角色明确标识为 `master`。

**步骤 5：验证与安装**

执行 `fspm validate` 校验配置文件，然后执行 `fspm install` 进行安装。

```bash
cd /home/flysync/install
./fspm validate
./fspm install
```

**预期结果**：校验通过，安装完成，生成相应的服务脚本。

**步骤 6：启动服务**

复制 `license.dat` 到安装目录，然后启动复制服务。

```bash
cp /home/flysync/license.dat /opt/kfs/install/
cd /opt/kfs/install
./replicator start
```

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。若状态为 `ERROR` 或 `OFFLINE`，请检查日志 `fsrepsvc.log`。

## 3. 配置步骤

在 RAC 环境下，解析方式的选择和同步范围的过滤是配置的核心。

### 3.1 解析方式配置

KFS 支持基于 Oracle RAC 作为源端的两种解析方式：**Redo** 和 **Logminer**。

*   **Oracle RAC 场景**：支持 Redo 和 Logminer 两种方式。
*   **Oracle RAC One Node 场景**：建议优先使用 **Redo** 方式解析。

**最佳实践**：在 Oracle RAC 环境下，若性能允许，优先测试 **Redo** 解析，因其通常更轻量且对源库影响较小；若需更细粒度或特定场景，再考虑 Logminer。

具体配置参数需根据 Oracle 版本和实际性能需求在 `flysync.ini` 中设定。由于具体解析参数键值对因版本和场景而异，建议参考对应版本的官方配置模板。

### 3.2 同步范围过滤

默认情况下，KFS 解析所有表对象的 DML 语句。若只需同步特定表，需配置过滤参数。

**步骤 7：配置同步范围**

在 `[defaults]` 或对应服务段中配置 `property=replicator.filter.replicate.do`。

```ini
# 示例：仅同步 flysync 模式下的特定表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：KFS 仅捕获符合过滤规则的表变更。

**验证方法**：在源端执行 DML 操作，检查 KFS 日志 `replicator-user.log`，确认仅目标表有捕获记录。

### 3.3 HA 部署注意事项

若部署高可用（HA）集群，需正确配置节点 ID。

**步骤 8：配置节点 ID**

节点 ID 格式为 `IP:PORT::PRIORITY`，数字越大优先级越高。

```ini
# 在 flysync.ini 中配置 HA 集群列表
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```

**预期结果**：集群成员集合一致，优先级规划合理。

## 4. 验证测试

配置完成后，必须通过链路连通性和数据捕获测试来确认源端工作正常。

### 4.1 源端链路连通性验证

**步骤 9：检查进程状态**

再次确认源端服务状态。

```bash
fsrepctl -service oracle_rac_source status
```

**预期结果**：状态显示为 `state: ONLINE`，且 `appliedLastSeqno` 有增长。

### 4.2 数据捕获验证

**步骤 10：插入测试数据**

在源端 Oracle RAC 数据库中插入一条测试记录。

```sql
INSERT INTO test_table (id, name) VALUES (1, 'kfs_test');
COMMIT;
```

**验证方法**：在 KFS 监控界面或查看日志 `fsrepsvc.log`，确认捕获到了该插入操作。若日志中出现解析器启动信息及 SCN 推进，则说明 **KFS 已正确读取 Oracle RAC 的 Redo 日志**。

## 5. 常见问题

### Q: KFS 支持 Oracle RAC 作为源端的最低版本要求是什么？

A: 官方文档明确标注 **V1R6C4** 版本开始支持 Oracle RAC One Node。对于标准 Oracle RAC 的支持起始版本，文档未明确给出单一版本号，但表明当前主流版本均支持。建议升级至最新稳定版以获得最佳兼容性。

### Q: 在 Oracle RAC 环境下，我应该选择 Redo 还是 Logminer 解析方式？

A: KFS 支持这两种方式。一般建议优先使用 **Redo** 解析，因为它通常性能更好且对源库影响更小。Logminer 可用于特定需要解析 SQL 文本的场景，但资源消耗相对较高。

### Q: Oracle RAC One Node 场景下，是否可以使用 Logminer 解析？

A: 官方建议 RAC One Node 使用 **Redo** 方式解析。虽然未明确禁止 Logminer，但 Redo 是官方推荐的最佳实践。

### Q: 配置 KFS 源端服务时，`role` 参数应该填什么？

A: 源端必须配置为 `master`，目标端配置为 `slave`。这是 KFS 同步链路的基础角色定义。若源端配置为 `slave` 而非 `master`，将无法作为源端发起数据捕获，导致同步失败。

### Q: 安装用户 `flysync` 的附加组 `mysql` 是必须的吗？

A: 根据官方前置检查清单，建议将 `flysync` 用户加入 `mysql` 组，以兼容潜在的依赖组件或权限需求。严格遵循此配置以避免启动失败。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
