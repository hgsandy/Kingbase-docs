# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync 部署指南：从 KFSMC 平台搭建到节点配置

![文章示意图](https://ewidget.top/media/f0e7e1866028214fd9f4c1a2.png)

本文旨在指导 DBA 和运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>及其管理控制平台（KFSMC）的部署与基础配置。通过本文，你将掌握 KFSMC 平台的安装要点、KFS 节点的添加方法以及关键端口参数的配置逻辑。

<strong>操作目标</strong>：部署 KFSMC 管理平台，并在其中成功添加 KFS 同步节点，确保管理链路连通。
<strong>适用环境</strong>：Linux 操作系统，已获取 Kingbase FlySync 安装包。
<strong>前置检查</strong>：确认服务器网络连通性，确保关键端口（如 RMI 11000、KUFL 3112 等）未被占用。

## 1. 部署模式选择与安装准备

KFS 支持两种部署模式，需根据实际基础设施情况选择：

*   <strong>集中部署</strong>：KFS 服务与数据库部署在同一台机器上。这种方式管理简单，适合测试环境或资源受限场景。
*   <strong>分离部署</strong>：KFS 服务与数据库分离部署在不同机器上。这是生产环境推荐模式，可降低同步服务对业务数据库资源的争用。

<strong>💡 建议</strong>：在生产环境中，优先采用<strong>分离部署</strong>模式，将 KFS 部署在独立的中间层服务器上，避免同步过程中的 I/O 和 CPU 开销影响核心业务数据库的性能。

在安装前，请确保已准备好源端和目标端数据库的连接信息（IP、端口、用户名、密码），并确认服务器满足官方安装文档中的硬件与软件要求。

## 2. 安装 KFS 同步程序与管理平台

KFSMC（管理控制台）与 KFS 同步程序需参考官方安装部署手册进行独立部署。以下是标准安装链路的关键步骤：

### 2.1 安装 KFS 同步程序

1.  <strong>解压安装包</strong>：
    ```bash
    tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/
    ```
2.  <strong>配置 flysync.ini</strong>：
    在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。必须包含 `[defaults]` 及对应的源/目标端服务段（如 `[mysql_master]`、`[kes_slave]`）。
    > ⚠️ <strong>警告</strong>：配置文件中的 `install-directory` 必须与实际解压路径一致，否则后续服务启动将失败。

3.  <strong>校验配置</strong>：
    执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无报错信息，提示校验通过。

4.  <strong>执行安装</strong>：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：安装脚本自动更新环境变量，生成启动脚本。

5.  <strong>部署 License</strong>：
    将 `license.dat` 文件复制到 `install-directory` 目录下。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

6.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```

### 2.2 安装 KFSMC 管理平台

KFSMC 作为独立的管理组件，需按照其专属的安装文档进行部署。安装完成后，KFSMC 服务应自动启动。

<strong>验证方法</strong>：
检查 KFSMC 服务进程是否存在，并尝试访问其 Web 界面。具体默认访问端口需查阅官方安装部署手册中关于 KFSMC 安装部分的说明，或检查安装日志中的启动端口信息。

## 3. 配置步骤：节点管理与关键参数

部署完成后，KFSMC 尚无法管理同步任务，必须先在平台中添加 KFS 节点。

### 3.1 登录 KFSMC 平台

使用浏览器访问 KFSMC 地址，使用默认管理员账号登录控制台。

### 3.2 添加 KFS 节点

1.  进入 <strong>部署管理</strong> -> <strong>节点管理</strong>。
2.  点击 <strong>添加节点</strong>，填写 KFS 实例的连接信息。
3.  <strong>关键参数配置</strong>：
    *   <strong>RMI 端口</strong>：默认 <strong>11000</strong>。这是 KFSMC 与 KFS 服务进行管理通信的端口。
    *   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>。这是 KFS 服务用于捕获和传输数据变更日志的端口。
    *   <strong>HA 地址端口</strong>：若配置高可用集群，节点地址格式为 `IP:PORT::PRIORITY`。示例中常使用 <strong>8081</strong> 作为 HA 通信端口（如 `DB_HOST:8081::100`）。

    > ⚠️ <strong>注意</strong>：端口配置必须与 `flysync.ini` 中的 `rmi-port` 和 `kufl-port` 设置完全一致，否则节点状态将显示为离线或连接失败。

### 3.3 同步范围配置（可选）

KFS 默认解析所有表对象的 DML 语句。若需指定同步范围，可在节点配置或任务配置中修改参数：

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

*   `flysync.*`：表示同步 `flysync` 库下的所有表。
*   `flysync.user_table`：表示仅同步指定表。

<strong>💡 建议</strong>：在生产环境中，<strong>不要</strong>默认同步所有表。应通过 `property=replicator.filter.replicate.do` 精确指定需要同步的库和表，以减少网络带宽消耗和数据库解析压力。

## 4. 验证测试：链路连通性与功能验证

添加节点后，需验证 KFS 服务本身是否正常运行，而不仅仅是 KFSMC 界面能打开。

### 4.1 节点状态验证

在 KFSMC 界面查看刚添加的节点状态。
<strong>预期结果</strong>：节点状态应显示为 <strong>正常</strong> 或 <strong>在线</strong>。若显示离线，请检查防火墙是否放行了 11000 和 3112 端口。

### 4.2 端口连通性测试

在 KFSMC 所在服务器或客户端，使用 `telnet` 或 `nc` 测试端口连通性。

```bash
# 测试 RMI 端口
telnet <KFS_IP> 11000

# 测试 KUFL 端口
telnet <KFS_IP> 3112
```

<strong>预期结果</strong>：连接成功，屏幕出现空白或连接提示。若连接超时，请检查服务器防火墙规则。

### 4.3 同步链路验证

配置一个简单的同步任务，观察日志输出。
<strong>验证方法</strong>：检查 KFS 日志文件（如 `fsrepsvc.log`），确认是否有 DML 解析记录以及 `state: ONLINE` 状态输出。

## 5. 常见问题 (FAQ)

### Q：KFSMC 添加 KFS 节点时，RMI 端口填多少？
A：默认情况下，KFS 实例的 RMI 端口为 <strong>11000</strong>。如果在 `flysync.ini` 中修改了 `rmi-port`，则填写修改后的值。

### Q：同步链路不通，KUFL 端口是多少？
A：KFS 服务的 KUFL 端口默认为 <strong>3112</strong>。请确保防火墙放行此端口，且源/目标数据库能访问该端口。

### Q：如何只同步 `flysync` 库下的 `user_table` 表？
A：修改同步任务参数 `property=replicator.filter.replicate.do`，值为 `flysync.user_table`。默认不配置则解析所有表。

### Q：配置 KFS-HA 时，节点地址格式是什么？
A：格式为 `IP:PORT::PRIORITY`。例如：`DB_HOST:8081::100`。注意端口（示例为8081）需与 HA 配置一致。

### Q：KFSMC 部署后，默认访问端口是多少？
A：官方文档中未明确 KFSMC 前端默认端口。请查阅《Kingbase FlySync 安装部署手册》中关于 KFSMC 安装部分的说明，或检查安装日志中的启动端口信息。

## 6. 最佳实践

*   <strong>端口规划</strong>：避免使用默认端口（11000, 3112, 8081 等）与现有服务冲突。若端口冲突，请在 `flysync.ini` 中统一修改，并确保 KFSMC 配置同步更新。
*   <strong>权限最小化</strong>：KFS 连接数据库账号仅授予 CDC（变更数据捕获）所需的最小权限，如 `SELECT`、`REPLICATION` 等，严禁使用 `SUPERUSER` 权限。
*   <strong>资源监控</strong>：关注 KFS 进程内存占用，特别是在大表全量同步期间。若发现内存飙升，可适当调整同步并发度或分批同步。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
