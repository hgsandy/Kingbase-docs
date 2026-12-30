# 金仓数据库 KDTS Docker 部署实战：异构数据迁移怎么搞

你是否遇到过这种尴尬：业务系统要迁移，源端是 MySQL，目标端是 KingbaseES，但两边的网络环境截然不同，甚至在容器化部署的测试环境中，传统的迁移工具连不上、配不通，最后只能手动导出数据再导入？

这种“环境隔离”带来的连接断层，往往是异构数据迁移项目中最大的隐形杀手。你不仅要在源端和目标端之间打通网络，还要确保迁移工具本身在一个干净、隔离且易复用的环境中运行。今天，我们就来拆解这个痛点：如何利用 Docker 部署金仓 KDTS（Kingbase Data Transformation Service），在隔离容器中搞定 MySQL 到金仓 KES 的异构数据迁移。

## 一、为什么异构迁移需要“容器化”思维

在传统的数据库迁移场景中，DBA 或运维人员最常遇到的问题是“环境依赖地狱”。

<strong>容器化的核心价值在于“隔离”与“可移植”。</strong>

想象一下，Docker 容器就像是一个个标准化的“集装箱”。无论宿主机是 Linux 还是 Windows，无论底层操作系统版本如何，只要里面装了相同的镜像，KDTS 就能以完全一致的方式运行。

对于异构迁移而言，这意味着：
1.  <strong>驱动隔离</strong>：KDTS 容器内预置了 MySQL 和 KingbaseES 的 JDBC 驱动，无需在宿主机安装。
2.  <strong>配置隔离</strong>：迁移任务的配置文件、日志文件通过挂载卷（Volume）与容器分离，容器销毁后数据不丢失。
3.  <strong>环境一致性</strong>：开发、测试、生产环境使用同一个镜像，消除“在我机器上是好的”这种玄学问题。

在电科金仓的架构设计中，KDTS 作为专业的数据库迁移工具，其核心能力包括智能翻译、并行迁移和完善的容错机制。而 Docker 部署方式，则是将这些能力封装在标准化环境中，让迁移过程更加可控。

## 二、KDTS 容器化部署的核心逻辑

要理解 KDTS 的 Docker 部署，首先要明白 KDTS 本身的定位。KDTS 是金仓官方提供的专业数据库迁移工具，支持 Oracle、MySQL、SQL Server、PostgreSQL、国产数据库等多种主流数据库作为源端或目标端。

它的核心能力有这么几个：
*   <strong>智能翻译</strong>：自动处理源库与目标库之间的数据类型映射和语法转换，不用你一行行改 SQL。
*   <strong>并行迁移</strong>：支持多线程并行处理，可根据资源情况配置并发线程数以提升迁移效率。
*   <strong>完善容错</strong>：支持断点续传、二次迁移、出错继续/终止等策略，网络闪断了也不怕。
*   <strong>双形态支持</strong>：有 BS 版（Web 界面）和 SHELL 版（命令行）两种，爱点鼠标还是爱敲命令都行。

在 Docker 环境下，我们通常部署的是 KDTS 的服务端组件或独立的迁移代理容器。虽然 KDTS 本身没有像 KingbaseES 那样提供单一的“一键启动”镜像，但 KDTS 的部署逻辑遵循标准的容器化原则：<strong>镜像标准化 + 数据持久化 + 网络映射</strong>。

以金仓数据库 KingbaseES 的 Docker 部署为例，其标准命令如下：

```bash
docker run -idt --privileged -p ${hostport}:${containerport} \
-v ${hostpath}:${containerpath} \
--restart=always \
-e DB_USER=${username} \
-e DB_PASSWORD=${passwd} \
-e DB_MODE=${dbmode} \
-e ENCODING=${encoding} \
--name kingbase \
kingbase:v1
```

虽然这是 KingbaseES 的命令，但 KDTS 容器的部署逻辑与之高度相似。你需要：
1.  <strong>指定镜像</strong>：使用包含 KDTS 运行环境的独立镜像（具体镜像名称需参考官方发布说明）。
2.  <strong>端口映射</strong>：将 KDTS 的服务端口（具体端口号请参考官方文档或实际配置）映射到宿主机。
3.  <strong>数据卷挂载</strong>：将迁移任务的配置文件、日志目录、以及待迁移的数据文件挂载到宿主机目录，确保容器重启后配置不丢失。
4.  <strong>环境变量配置</strong>：通过 `-e` 参数配置 KDTS 的运行参数，如日志级别、并发线程数等。

这种部署方式，让 KDTS 变成了一个“即插即用”的迁移引擎。你不需要关心宿主机安装了什么版本的 JDK，只需要确保容器能启动，就能开始执行迁移任务。

## 三、从 MySQL 到金仓 KES 的迁移实战

假设你的业务场景是：将一台生产环境的 MySQL 5.7 数据库，迁移到金仓 KingbaseES V9 数据库中。

### 1. 准备阶段：环境与数据准备

首先，你需要确保源端 MySQL 和目标端 KingbaseES 网络互通。在 Docker 环境中，这通常意味着 KDTS 容器和 KingbaseES 容器需要在同一个 Docker Network 中，或者通过宿主机 IP 进行通信。

<strong>步骤1：启动目标端 KingbaseES 容器</strong>

```bash
docker run -tid --privileged \
-p 54321:54321 \
-v /opt/kingbase/data:/home/kingbase/userdata \
--restart=always \
-e DB_USER=kingbase \
-e DB_PASSWORD=123456 \
--name kingbase \
kingbase:v1
```

这里我们启动了 KingbaseES V9，并开启了 MySQL 兼容模式（具体参数视版本而定），这有助于减少部分 SQL 语法的转换难度。同时，我们将数据目录挂载到了宿主机的 `/opt/kingbase/data`，确保数据持久化。

<strong>步骤2：启动 KDTS 容器</strong>

```bash
docker run -tid \
-p ${kdts_host_port}:${kdts_container_port} \
-v /opt/kdts/config:/config \
-v /opt/kdts/logs:/logs \
--name kdts-agent \
kingbase/kdts:latest
```

这里假设 KDTS 的 Web 管理端口为特定端口。我们将配置目录和日志目录挂载到宿主机，方便后续查看日志和修改配置。

### 2. 创建迁移任务

启动容器后，你可以通过浏览器访问 `http://<宿主机IP>:${kdts_host_port}` 进入 KDTS 的 Web 管理界面。

<strong>步骤3：配置数据源</strong>

在 KDTS 界面中，首先配置两个数据源：
*   <strong>源数据源</strong>：选择 MySQL，填入 MySQL 的 IP、端口、用户名和密码。
*   <strong>目标数据源</strong>：选择 KingbaseES，填入 KingbaseES 的 IP（可以是容器 IP 或宿主机映射 IP）、端口（54321）、用户名和密码。

<strong>步骤4：新建迁移任务</strong>

进入「迁移任务管理」→「新建任务」：

*   <strong>任务名称</strong>：`MySQL_to_KES_迁移任务`
*   <strong>源数据源</strong>：选择上一步创建的 `MySQL_业务库`
*   <strong>目标数据源</strong>：选择上一步创建的 `KES_目标库`

![新建迁移任务配置](https://docs.kingbase.com.cn/uploads/0b8a2220-d3c3-4fd4-b817-701d515d521e.png)

### 3. 执行迁移与校验

<strong>步骤5：保存并执行</strong>

点击「保存并迁移」，系统开始执行迁移任务。KDTS 将按以下顺序执行：

1.  <strong>结构迁移</strong>：创建表结构、索引、约束。
2.  <strong>数据搬迁</strong>：抽取源端数据并写入目标端。
3.  <strong>校验验证</strong>：迁移完成后自动生成校验报告。KDTS 会对比源端和目标端的记录数、校验和等指标，确保数据一致性。

![迁移完成校验报告](https://docs.kingbase.com.cn/uploads/b7375e29-0fe0-4b03-4b03-4b03-4b03-4b03-4b03-4b03.png)

## 四、常见问题与最佳实践

在实际项目中，Docker 部署 KDTS 可能会遇到一些挑战。以下是基于行业经验的建议：

### 1. 网络连通性问题

<strong>问题</strong>：容器内无法连接源端或目标端数据库。
<strong>原因</strong>：Docker 默认使用 NAT 网络，容器内的 IP 与宿主机不同。
<strong>解决</strong>：
*   使用 `docker network` 创建自定义网络，将 KingbaseES 容器和 KDTS 容器加入同一网络，通过容器名进行通信。
*   或者，使用 `--network host` 模式（仅限 Linux），使容器共享宿主机的网络栈，直接通过 `localhost` 或宿主机 IP 访问。

### 2. 数据持久化

<strong>问题</strong>：容器重启后，迁移任务配置和日志丢失。
<strong>原因</strong>：未正确挂载数据卷。
<strong>解决</strong>：务必使用 `-v` 参数挂载配置目录和日志目录。对于大规模迁移，建议也将迁移过程中的临时数据文件挂载到高性能存储上。

### 3. 性能调优

<strong>问题</strong>：迁移速度慢，CPU 或内存占用高。
<strong>原因</strong>：默认并发线程数过低，或容器资源限制过严。
<strong>解决</strong>：
*   在 KDTS 配置文件中调整并行线程数参数，根据 CPU 核心数设置合适的线程数。
*   在 Docker 启动命令中，通过 `--memory` 和 `--cpus` 限制容器资源，避免影响宿主机其他业务。

### 4. 异构兼容性

<strong>问题</strong>：迁移后，部分存储过程或触发器报错。
<strong>原因</strong>：MySQL 和 KingbaseES 的 PL/SQL 语法差异较大。
<strong>解决</strong>：
*   KDTS 提供智能翻译功能，辅助处理数据类型映射和常见 SQL 语法转换。
*   对于复杂的存储过程，建议先在 KingbaseES 中开启 MySQL 兼容模式，这能显著减少语法转换的错误率。
*   迁移完成后，务必进行业务验证，对于失败的复杂对象，可参考 KDTS 生成的迁移报告，人工修正后使用 KDTS 的“二次迁移”功能重新迁移。

## 结语

通过 Docker 部署金仓 KDTS，你不仅获得了一个隔离、可复用的迁移环境，更借助 KDTS 的智能翻译和并行迁移能力，将异构数据迁移从“手工活”变成了“流水线作业”。记住，<strong>容器化是手段，数据一致性才是目的</strong>。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
