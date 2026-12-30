# 金仓数据库生态｜Kingbase FlySync SSL加密配置与HA故障恢复实操

![文章示意图](https://ewidget.top/media/399feffda6ee8934f151620a.png)

在部署金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html) Kingbase FlySync（简称KFS）的高可用（HA）集群时，运维工程师常面临两大核心挑战：一是如何配置SSL加密以保障异构数据同步链路的安全，二是如何在网络抖动或主机故障时快速验证同步状态并执行标准化恢复。KFS作为独立于数据库运行的数据同步软件，其HA架构具备网络故障与主机故障的自动恢复能力。本指南聚焦于KFS的SSL配置实施与故障恢复演练，帮助运维团队建立明确的故障恢复与回退机制。

## 1. 环境准备与SSL前提条件

在实施KFS的HA部署及SSL加密配置前，确保基础环境的规范性是避免后续故障的关键。本章节聚焦于HA架构下的前置检查与证书准备，确保所有节点在统一的标准下运行。

### 1.1 系统环境与依赖项检查
*   <strong>操作系统</strong>：建议采用CentOS 7.6+或Kylin V10等主流Linux发行版。确保`ntpdate`或`chrony`已安装并同步，KFS各节点间时间偏差需控制在1秒以内，否则SSL证书验证可能因时间戳问题失败。
*   <strong>依赖组件</strong>：确认已安装JDK 8或更高版本（取决于KFS版本要求），并确保`java`命令在环境变量PATH中。
*   <strong>端口规划</strong>：
    *   KFS Manager端口（默认5001/5002）。
    *   KFS Agent数据同步端口（默认5000/5001）。
    *   数据库连接端口（主流关系型数据库默认端口，如5432/3306等）。
    *   <strong>注意</strong>：确保防火墙或安全组已放行上述端口，特别是HA节点间的心跳端口。

### 1.2 SSL证书生成与分发规范
SSL配置的核心在于证书链的完整性与信任关系。
*   <strong>证书类型</strong>：建议使用自签名证书或内部CA签发的证书。
*   <strong>关键文件</strong>：
    *   `keystore.jks`：包含私钥和服务器证书。
    *   `truststore.jks`：包含受信任的CA证书。
*   <strong>分发要求</strong>：
    *   <strong>源端KFS</strong>：需持有完整的Keystore和Truststore。
    *   <strong>目标端KFS</strong>：需持有完整的Keystore和Truststore。
    *   <strong>备节点（Standby）</strong>：在HA架构中，备节点需与主节点共享相同的SSL配置环境，确保证书路径和密码一致。
*   <strong>权限设置</strong>：证书文件权限应设置为`600`或`640`，属主为KFS运行用户（如`kingbase`），严禁其他用户可读。

## 2. KFS SSL加密配置实施

KFS的SSL配置涉及源端、目标端及HA节点间的通信链路。配置需严格遵循“一致性”原则，确保主备节点通信安全。

### 2.1 源端与目标端KFS SSL参数配置
在KFS的安装目录下，找到`conf`文件夹中的`kingbaseflysync.properties`（或类似主配置文件）。

*   <strong>关键参数说明</strong>：
    *   `ssl.enable=true`：启用SSL。
    *   `ssl.keystore.path=/path/to/keystore.jks`：指定Keystore路径。
    *   `ssl.keystore.password=REDACTED`：指定Keystore密码。
    *   `ssl.truststore.path=/path/to/truststore.jks`：指定Truststore路径。
    *   `ssl.truststore.password=REDACTED`：指定Truststore密码。
*   <strong>操作警告</strong>：密码文件中若包含特殊字符，需进行转义或使用配置文件中的变量替换机制，避免解析错误。

### 2.2 备节点（Standby）SSL连接配置
在HA架构中，源端主节点与备节点、源端与目标端之间的同步链路均需加密。

*   <strong>HA密钥前缀配置</strong>：
    *   在源端和所有目标端的配置文件中，必须确保`property=ha.KVPrefix`值一致。这是HA节点识别彼此身份的关键。
    *   示例：`ha.KVPrefix=src_db_prod`
*   <strong>备节点独立配置</strong>：
    *   备节点需独立配置SSL参数，指向相同的证书文件（若共享存储）或各自持有的证书副本。
    *   确保备节点的`ssl.enable=true`，否则主备切换时可能因SSL握手失败导致同步中断。

### 2.3 配置生效验证
修改配置后，<strong>必须重启KFS Agent进程</strong>以使配置生效。
*   <strong>验证命令</strong>：
    ```bash
    ./kfsctl.sh status
    ```
*   <strong>预期结果</strong>：
    *   进程状态显示为`RUNNING`。
    *   查看日志文件（通常位于`log/`目录），搜索关键词`SSL`或`Handshake`，确认无`SSLException`报错。
    *   使用`netstat`或`ss`命令确认KFS端口监听状态正常。

## 3. HA故障恢复机制与阈值

KFS HA架构设计目标是在无人工干预下自动恢复服务。理解其恢复阈值是运维监控的重点。

### 3.1 自动恢复参数详解与调优
以下参数位于KFS的配置文件中，决定了故障恢复的行为：

| 参数名 | 默认值/示例值 | 说明 |
| :--- | :--- | :--- |
| `repl_auto_recovery_max_attempts` | 100 | 自动恢复最大尝试次数。超过此次数仍失败，可能需人工介入。 |
| `repl_auto_recovery_delay_interval` | 10s | 每次恢复尝试前的等待间隔。 |
| `repl_auto_recovery_reset_interval` | 300s | 重置失败计数的间隔时间。若300秒内成功连接，失败计数清零。 |

*   <strong>调优建议</strong>：对于网络环境不稳定的场景，可适当增加`repl_auto_recovery_max_attempts`，但需避免设置过大导致资源浪费。

### 3.2 网络与主机故障的自动处理流程
根据测试与文档验证，KFS具备以下自动恢复能力：

1.  <strong>网络故障恢复</strong>：
    *   <strong>场景</strong>：源端DB与源端KFS之间、目标端DB与目标端KFS之间、或源端KFS与目标端KFS之间发生网络中断（如`iptables DROP`模拟）。
    *   <strong>行为</strong>：KFS检测到连接断开后，会进入重试队列。网络恢复后，KFS会自动重新连接数据库并同步积压数据。
    *   <strong>无需人工回退</strong>：常规网络闪断无需人工干预，KFS会自动重连。

2.  <strong>主机故障恢复</strong>：
    *   <strong>场景</strong>：源端或目标端KFS主机断电、进程被`kill -9`。
    *   <strong>行为</strong>：HA管理器检测到主节点心跳丢失后，会自动将VIP（虚拟IP）或服务端口漂移至备用节点（如源端虚拟机_1）。目标端KFS短暂异常后，通过HA机制恢复正常同步。

## 4. 恢复演练操作卡（标准作业程序）

为确保故障发生时运维团队能有序应对，特制定以下“恢复演练操作卡”。此卡片需打印或固化至运维知识库，每次演练前由责任人签字确认。

### 4.1 故障模拟与恢复确认清单

| 步骤 | 操作内容 | 输入/前提 | 预期输出 | 核验责任 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | <strong>模拟故障</strong> | 源端KFS主机 | 模拟断电或`kill -9` KFS进程 | 运维工程师 |
| 2 | <strong>观察HA切换</strong> | 无 | 备用节点接管服务，VIP漂移成功 | 监控人员 |
| 3 | <strong>验证连接</strong> | 备用节点日志 | 日志显示`Connected to DB`及`SSL Handshake Success` | DBA |
| 4 | <strong>数据一致性验证</strong> | 源端数据库 | <strong>插入1条测试数据</strong>（如`INSERT INTO test_table VALUES (1, 'recovery_test');`） | 运维工程师 |
| 5 | <strong>确认同步</strong> | 目标端数据库 | 目标端`test_table`中查到上述插入的数据 | DBA |
| 6 | <strong>记录报告</strong> | 无 | 填写《HA故障恢复记录表》，签字归档 | 运维主管 |

### 4.2 人工回退触发条件与步骤

<strong>何时需要停止变更并回退？</strong>
KFS HA设计为自动恢复，但在以下极端条件下，需人工介入并考虑回退：
1.  <strong>自动恢复失败</strong>：`repl_auto_recovery_max_attempts`耗尽后，KFS仍无法连接数据库或对方节点。
2.  <strong>数据严重不一致</strong>：恢复后，通过抽样检查发现源端与目标端数据差异超过容忍阈值（如主键冲突、大量数据丢失）。
3.  <strong>SSL证书过期或损坏</strong>：证书失效导致所有节点无法建立SSL连接，且无法在短时间内重新签发证书。

<strong>回退步骤</strong>：
1.  <strong>停止变更</strong>：立即暂停源端业务写入或KFS同步任务（`./kfsctl.sh stop`）。
2.  <strong>隔离故障节点</strong>：将故障KFS节点从HA集群中移除，防止其污染数据。
3.  <strong>数据修复</strong>：在DBA指导下，对目标端数据进行修复或重新初始化同步。
4.  <strong>重新初始化</strong>：若数据损坏严重，需执行全量[备份恢复](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rwc/Database_Operation/Backup_Recovery)，并重新配置KFS同步链路。
5.  <strong>验证上线</strong>：重新执行第4.1节的“数据一致性验证”，确认无误后恢复业务。

## 5. 常见问题与最佳实践

### 5.1 SSL握手失败排查
*   <strong>现象</strong>：KFS日志报错`SSL handshake failed`或`PKIX path building failed`。
*   <strong>排查</strong>：
    1.  检查`keystore.jks`和`truststore.jks`路径是否正确，权限是否为运行用户可读。
    2.  检查密码是否包含特殊字符，配置文件中是否转义正确。
    3.  确认源端和备节点的`ssl.keystore.password`是否一致。
    4.  检查系统时间是否偏差过大，导致证书验证失败。

### 5.2 高可用环境下的运维建议
1.  <strong>定期演练</strong>：建议每季度执行一次HA故障切换演练，验证`恢复演练操作卡`的有效性。
2.  <strong>监控告警</strong>：配置监控对`repl_auto_recovery_max_attempts`计数器进行监控，一旦接近阈值，立即告警。
3.  <strong>证书管理</strong>：建立SSL证书到期提醒机制，提前30天续签证书，避免业务中断。
4.  <strong>日志归档</strong>：定期归档KFS日志，特别是SSL握手和HA切换相关的日志，便于故障回溯。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
