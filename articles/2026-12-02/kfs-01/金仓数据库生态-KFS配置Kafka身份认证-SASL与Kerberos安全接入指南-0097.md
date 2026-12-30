# 金仓数据库生态｜KFS配置Kafka身份认证：SASL与Kerberos安全接入指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6ed95db5-58a5-4706-9ae6-c7d3aea40004.webp)

本文档旨在指导运维工程师在 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 环境中，针对已开启身份认证的 Kafka 集群进行安全接入配置。随着数据集成场景对安全合规要求的提升，直接明文连接 Kafka 已不再满足生产环境标准。本文将详细阐述如何利用 KFS 的配置文件，完成 SASL 和 Kerberos 两种主流认证方式的参数配置，确保数据同步链路的安全性与稳定性。

## 1. 操作目标与适用环境

**适用场景**：
本指南适用于 Kafka 集群已启用 SASL 或 Kerberos 身份认证机制，且 KFS 需要作为数据源或目标端接入该 Kafka 集群的场景。

**预期结果**：
完成配置并重启服务后，KFS 能够成功通过 Kafka 的身份验证，建立稳定的同步链路，并在日志中无认证拒绝报错。

**前置检查清单**：
- 确认 Kafka 集群状态正常，且已开启身份认证。
- 获取有效的 Kafka 认证账号（SASL 用户或 Kerberos Principal）。
- 若使用 Kerberos 认证，需准备 `jaas.conf` 文件，并确保 KFS 运行用户拥有读取权限。
- 确认 KFS 服务已安装，且配置文件位于默认路径。

## 2. 环境准备与配置文件定位

在进行任何配置修改前，必须明确 KFS 的核心配置文件位置。KFS 的配置文件默认位于安装用户的家目录下。

**预期结果**：
找到并备份配置文件，确保后续修改有据可查。

配置文件默认路径为：
```bash
$HOME/flysync.ini
```

> 💡 **建议**：在修改配置前，务必对配置文件进行备份。命令示例：`cp $HOME/flysync.ini $HOME/flysync.ini.bak`。这能防止因配置错误导致服务无法启动，便于快速回滚。

## 3. 配置步骤

KFS 通过配置文件中的 `[replicator.applier.dbms]` 相关参数段来配置 Kafka 的连接属性。以下是针对 SASL 和 Kerberos 认证的具体配置步骤。

### 3.1 基础连接配置

无论使用何种认证方式，首先需指定 Kafka 的地址和端口。KFS 默认使用 **9092** 端口与 Kafka 通信。

在配置文件中配置 Kafka 的连接信息：
```ini
[replicator.applier.dbms]
# 示例：配置 Kafka 地址和端口
replication-host=kafka-node-1.example.com
replication-port=9092
```

**预期结果**：
KFS 能够解析 Kafka 主机名并尝试连接 9092 端口。

### 3.2 启用 SASL 认证配置

当 Kafka 启用 SASL 认证时，需在配置文件中开启验证开关，并指定认证方法、用户名和密码。

**关键配置项**：
- `userLogin`：开启身份验证功能。
- `loginMethod`：指定认证方式，通常填 `SASL`。
- `username` / `password`：Kafka 认证账号。

配置示例：
```ini
[replicator.applier.dbms]
# 开启验证功能
replicator.applier.dbms.userLogin=true
# 指定认证方法为 SASL
replicator.applier.dbms.loginMethod=SASL
# 配置认证账号
replicator.applier.dbms.username=sync_user
replicator.applier.dbms.password=REDACTED
```

**预期结果**：
KFS 在连接 Kafka 时，会自动携带 SASL 凭据进行握手。

### 3.3 启用 Kerberos 认证配置

若 Kafka 集群采用 Kerberos 认证，除了基础的用户名（Principal）外，还需指定 JAAS 配置文件路径，用于 Kerberos 票据获取和加密配置。

**关键配置项**：
- `loginMethod`：指定为 `KERBEROS`。
- `clientConfig`：指向 `jaas.conf` 文件的绝对路径。

配置示例：
```ini
[replicator.applier.dbms]
# 开启验证功能
replicator.applier.dbms.userLogin=true
# 指定认证方法为 Kerberos
replicator.applier.dbms.loginMethod=KERBEROS
# 配置 Kerberos Principal (用户名)
replicator.applier.dbms.username=kafka_client@EXAMPLE.COM
# 关键：指定 JAAS 配置文件路径
replicator.applier.dbms.clientConfig=/opt/kfs/conf/jaas.conf
```

> ⚠️ **注意**：`clientConfig` 指向的 `jaas.conf` 文件必须存在，且路径正确。如果文件缺失或权限不足，KFS 将无法完成 Kerberos 票据获取，导致同步中断。

**预期结果**：
KFS 读取 `jaas.conf` 中的 Kerberos 配置，成功获取 TGT 票据并与 Kafka 建立安全连接。

## 4. 验证测试

配置完成后，必须通过以下步骤验证认证链路是否打通。

### 4.1 配置文件语法检查

在重启服务前，建议先检查配置文件的语法是否正确。虽然 KFS 主要依赖运行时解析，但检查关键键值对是否存在拼写错误是必要的。

**验证方法**：
检查配置文件中 `userLogin` 是否为 `true`，且 `loginMethod` 值与 Kafka 端配置一致。

### 4.2 重启服务并观察日志

修改配置后，需重启 KFS 的相关同步进程以使配置生效。

**操作步骤**：
1. 重启 KFS 服务：
   ```bash
   # 根据实际部署方式重启，例如：
   systemctl restart kfssvc
   ```
2. 查看日志文件，重点监控认证相关错误。

**验证方法**：
检查日志文件（如 `fsrepsvc.log` 或 `replicator-user.log`），确认无 `Authentication failed`、`Invalid credentials` 或 `Kerberos error` 等报错。若日志中出现 `state: ONLINE` 或同步任务正常启动，则表明认证配置成功。

**预期结果**：
日志中无认证错误，同步任务状态显示为正常运行。

### 4.3 数据同步验证

发送一条测试数据到 Kafka，观察 KFS 端是否能正常消费或生产，且 Kafka 端未因权限问题拒绝请求。

**预期结果**：
Kafka 端收到数据，且 KFS 端同步延迟（appliedLatency）正常增长，无中断现象。

## 5. 常见问题 (FAQ)

### Q：配置了用户名密码但连接被拒绝，如何排查？
**A：** 首先检查 `replicator.applier.dbms.loginMethod` 是否与 Kafka 实际开启的认证方式一致（如 SASL_PLAINTEXT, SASL_SSL 等）；其次确认用户名密码在 Kafka 端是否正确；最后检查 KFS 日志中是否有 `Authentication failed` 或 `Invalid credentials` 相关报错。

### Q：Kerberos 模式下 `clientConfig` 指向文件不存在会怎样？
**A：** KFS 启动或尝试连接 Kafka 时会因找不到 JAAS 配置文件而报错，导致连接建立失败。需确保 `replicator.applier.dbms.clientConfig` 指定的路径下 `jaas.conf` 文件存在且 KFS 运行用户有读取权限。

### Q：默认端口 9092 被占用或 Kafka 使用非标准端口怎么办？
**A：** 在配置文件中修改对应的 Kafka 地址配置项，将端口号更改为 Kafka 实际监听的端口号。默认配置中通常显式或隐式指向 9092，需根据实际环境调整。

### Q：如何确认当前使用的是 SASL 还是 Kerberos 认证？
**A：** 查看 `replicator.applier.dbms.loginMethod` 参数值。若值为 `SASL`，则使用 SASL 认证；若值为 `KERBEROS`，则使用 Kerberos 认证。

### Q：配置文件修改后是否立即生效？
**A：** 通常 KFS 需要在修改配置文件后重启相关同步进程或服务才能使新配置生效。建议在业务低峰期进行配置变更并重启验证。

## 6. 最佳实践

### 6.1 安全建议
- **密码保护**：避免在配置文件中明文存储敏感密码。若 KFS 版本支持，建议使用加密存储或环境变量注入方式管理凭据。
- **权限控制**：确保配置文件和 `jaas.conf` 文件的访问权限最小化，仅允许 KFS 运行用户读取。

### 6.2 运维建议
- **定期轮换**：定期轮换 Kafka 认证密钥或密码，并在 KFS 配置中同步更新。
- **版本兼容性**：不同 KFS 版本在 Kafka 认证配置上可能存在细微差异。具体版本兼容性建议查阅官方技术资料，升级前请确认对应版本的支持情况。

### 6.3 日志监控
- 重点关注 `fsrepsvc.log` 和 `replicator-user.log` 中的认证相关错误码。
- 监控同步状态指标，如 `state: ONLINE` 和 `appliedLatency`，确保认证配置未引入额外延迟或连接不稳定。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
