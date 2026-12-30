# 金仓数据库生态｜Kingbase FlySync同步平台部署配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4000b3a2-ea3d-4dec-94ab-cf11a66daf3f.webp)

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供前端管理控制台（KFSMC）与后端同步程序的部署、配置及验证指南。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与KingbaseES（KES）数据库产品互补。

<strong>操作目标</strong>：完成KFSMC（Kingbase FlySync Management Console）的安装与启动，配置KFS后端节点，实现通过Web界面管理异构数据同步任务。
<strong>适用环境</strong>：Linux操作系统（CentOS 7+ / Ubuntu 18.04+），已安装JDK 8或更高版本。

## 1. 核心组件说明

KFS架构分为前端管理控制台（KFSMC）和后端同步程序。KFSMC提供可视化的Web界面，用于任务编排、监控和管理；后端程序负责实际的数据抽取、转换和加载。

部署模式支持两种：
- <strong>集中部署</strong>：KFSMC与KFS后端程序部署在同一台服务器。适用于测试环境或资源受限场景。
- <strong>分离部署</strong>：KFSMC与KFS后端程序部署在不同服务器。适用于生产环境，便于资源隔离和管理。

<strong>关键信息</strong>：KFSMC是管理入口，KFS是执行引擎。两者通过RMI或HTTP协议通信，部署时需确保网络连通性。

## 2. 环境准备

在部署前，需确认服务器满足基础运行环境要求。

### 2.1 系统环境要求
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04）。
- <strong>JDK环境</strong>：需安装JDK 8或更高版本。建议设置 `JAVA_HOME` 环境变量。
- <strong>磁盘空间</strong>：根据同步数据量预留足够空间，建议至少预留 <strong>20GB</strong> 用于安装目录及日志文件。

### 2.2 网络与端口规划
KFS涉及多个关键端口，需在防火墙中放行。以下端口为常见默认值，具体以实际配置为准：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于管理服务间通信。
- <strong>Kufl端口</strong>：默认 <strong>3112</strong>，用于日志采集与同步通信。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于KFSMC Web访问。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：若使用HA（高可用）集群，需额外开放HA通信端口（如示例中的 <strong>8081</strong>）。请确保这些端口未被其他服务占用。

### 2.3 前置检查清单
- [ ] 确认JDK版本符合KFS要求。
- [ ] 确认防火墙已放行上述关键端口。
- [ ] 确认目标数据库（源端/目标端）网络可达。

## 3. 安装部署 KFSMC

### 3.1 获取安装包与解压
从官方渠道获取KFS安装包（通常为 `.tar.gz` 格式）。

```bash
# 解压安装包到指定目录，例如 /opt/kfs
tar -zxvf Kingbase_FlySync_Linux_x64.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs/` 目录下出现 `bin`、`conf`、`lib` 等子目录。

### 3.2 环境变量配置
配置KFS_HOME环境变量，便于后续命令执行。

```bash
# 编辑 ~/.bash_profile
export PATH=<install-directory>/bin:$PATH

# 使配置生效
source ~/.bash_profile
```

### 3.3 启动 KFSMC 服务
KFSMC通常作为Java Web服务运行。启动方式可能因版本而异，常见方式如下：

```bash
# 进入安装目录的bin文件夹
cd <install-directory>/bin

# 启动KFSMC服务（具体脚本名请参考《Kingbase FlySync 安装部署手册》）
# 常见脚本名为 start.sh 或 start-kfsmc.sh
./start-kfsmc.sh
```

<strong>预期结果</strong>：控制台输出“KFSMC started successfully”或类似成功提示，进程列表中出现Java进程。

### 3.4 验证服务启动状态
使用 `jps` 命令查看Java进程。

```bash
jps -l
```

<strong>预期结果</strong>：应看到与KFSMC相关的Java进程ID。同时，使用 `netstat` 检查端口监听状态。

```bash
# 检查管控平台端口（默认8089）是否监听
netstat -tulnp | grep 8089
```

<strong>预期结果</strong>：应看到 `0.0.0.0:8089` 处于 `LISTEN` 状态。

## 4. 配置与初始化

### 4.1 基础参数配置
KFSMC的配置文件通常位于 `conf` 目录下。如需修改默认端口或数据库连接，请编辑 `config.properties` 或 `server.xml`。

<strong>关键信息</strong>：配置文件修改后，需重启KFSMC服务才能生效。

### 4.2 添加 KFS 节点
登录KFSMC Web界面（`http://<IP>:8089`）。

1.  进入 <strong>“部署管理”</strong> > <strong>“节点管理”</strong>。
2.  点击 <strong>“添加节点”</strong>。
3.  输入KFS后端程序的IP地址、RMI端口（默认11000）及管理账号密码。
4.  点击 <strong>“测试连接”</strong>，确认连通性后保存。

<strong>预期结果</strong>：节点状态显示为 <strong>“在线”</strong> 或 <strong>“Active”</strong>。

## 5. 验证测试

### 5.1 前端页面访问验证
在浏览器中输入 `http://<KFSMC_IP>:8089`。

<strong>预期结果</strong>：成功加载KFSMC登录页面。若无法访问，请检查防火墙及端口配置。

### 5.2 后端连通性验证
在KFSMC中创建一个简单的同步任务模板，或查看节点状态。

- <strong>RMI端口检查</strong>：确保KFSMC能访问KFS后端的11000端口。
- <strong>Kufl端口检查</strong>：确保KFS后端能访问源/目标数据库的Kufl监听端口（默认3112）。

<strong>验证命令</strong>：
```bash
# 在KFSMC服务器测试KFS后端RMI端口
telnet <KFS_IP> 11000

# 在KFS后端服务器测试源数据库Kufl端口
telnet <Source_DB_IP> 3112
```

<strong>预期结果</strong>：连接成功，无超时或拒绝访问错误。

## 6. 常见问题

### Q：KFSMC（前端管理控制台）的默认访问端口是多少？
A：默认管控平台端口为 <strong>8089</strong>。若被占用，请在配置文件中修改并重启服务。具体默认值请参考官方《安装部署手册》。

### Q：KFSMC 和 KFS 后端程序必须安装在同一台服务器上吗？
A：否。支持集中部署（同机）和分离部署（异机）。生产环境建议分离部署以提高稳定性和可维护性。

### Q：安装 KFSMC 前需要安装哪些依赖软件？
A：主要依赖JDK环境。建议检查官方《安装部署手册》中的“环境准备”章节，确认JDK版本兼容性。

### Q：如何通过命令行验证 KFSMC 是否启动成功？
A：使用 `jps -l` 查看Java进程，或使用 `netstat -tulnp | grep 8089` 检查端口监听状态。

### Q：在 KFSMC 中添加 KFS 节点时提示连接失败怎么办？
A：检查KFS后端服务的RMI端口（默认11000）和Kufl端口（默认3112）是否开放，以及防火墙策略是否允许KFSMC所在服务器访问KFS后端服务器的这些端口。

## 7. 最佳实践

### 7.1 部署模式选择
- <strong>测试/开发环境</strong>：建议使用 <strong>集中部署</strong>，简化运维，减少网络配置复杂度。
- <strong>生产环境</strong>：建议使用 <strong>分离部署</strong>，将管理流量与同步流量隔离，避免管理操作影响同步性能。

### 7.2 安全加固建议
- <strong>修改默认端口</strong>：生产环境中，建议修改默认的8089、11000等端口，降低被扫描风险。
- <strong>强密码策略</strong>：为KFSMC和KFS后端服务设置强密码，并定期更换。
- <strong>网络隔离</strong>：KFS后端服务器应仅对KFSMC和源/目标数据库开放必要端口，禁止对公网开放。

<strong>关键信息</strong>：安全配置是部署后的首要任务，务必在上线前完成端口加固和访问控制。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
