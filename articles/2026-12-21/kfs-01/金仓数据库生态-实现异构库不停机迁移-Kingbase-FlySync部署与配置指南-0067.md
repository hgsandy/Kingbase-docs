# 金仓数据库生态｜实现异构库不停机迁移：Kingbase FlySync部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/be1d6907-35d3-4bd1-af2a-e221683332c6.webp)

本文旨在为DBA和运维工程师提供一份实操指南，指导如何使用电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）配合Kingbase Data Transformation Service（KDTS），实现异构数据库（如Oracle、MySQL至KingbaseES）的<strong>不停机迁移</strong>。核心目标是在不中断业务的前提下，通过存量数据初始搬迁与增量数据实时同步相结合，确保数据一致性和业务连续性。

## 1. 操作目标与环境准备

### 1.1 操作目标
本方案利用KFS的实时同步能力与KDTS的批量传输能力，构建“存量+增量”的无缝迁移链路。
- <strong>核心机制</strong>：以源库日志偏移量（Log Offset/SCN）为断点。KDTS在搬迁存量数据时捕获该断点，KFS随后从该断点开始捕获增量日志并同步至目标库。
- <strong>适用场景</strong>：生产环境业务不中断，源端为异构数据库，目标端为KingbaseES。

### 1.2 环境准备
在开始迁移前，需完成以下基础配置：
- <strong>依赖组件</strong>：确保KFS软件包与KDTS工具包版本兼容。
- <strong>日志策略</strong>：源库必须开启归档日志（如Oracle Archive Log或MySQL Binlog），并确保证明日志保留策略满足迁移周期。
- <strong>前置检查清单</strong>：
    - 网络连通性测试（源库 <-> KFS <-> 目标库）。
    - 用户权限检查（源库只读权限，目标库读写权限）。
    - 存储空间预估：建议源库大小 * 1.2倍作为缓冲。

## 2. 安装部署 Kingbase FlySync

### 2.1 软件安装
KFS作为独立于数据库运行的数据同步软件，其安装过程需严格遵循标准链路。

1.  <strong>解压安装包</strong>：
    ```bash
    tar -zxvf kfs.tar.gz
    ```
2.  <strong>配置初始化文件</strong>：在安装用户 `$HOME` 目录下编写 `flysync.ini`。
3.  <strong>校验配置</strong>：
    ```bash
    fspm validate
    ```
    *预期结果*：校验通过，无语法错误。
4.  <strong>执行安装</strong>：
    ```bash
    fspm install
    ```
5.  <strong>部署许可证</strong>：复制 `license.dat` 到安装目录。
6.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```
7.  <strong>验证状态</strong>：
    ```bash
    fsrepctl services
    ```
    *预期结果*：服务状态显示 `state: ONLINE`。

### 2.2 目录结构确认
- 确认 `bin`, `conf`, `logs`, `data` 目录权限正确。
- ⚠️ <strong>警告</strong>：严禁手动删除 `data` 目录下的运行时文件，否则需重新初始化。

## 3. 配置步骤：存量搬迁与增量同步衔接

### 3.1 存量数据搬迁配置 (KDTS)
使用KDTS将源库存量数据迁移至目标库，并记录迁移断点。

- <strong>关键参数配置</strong>：
    - <strong>源/目标库连接</strong>：配置源库只读账号与目标库读写账号。
    - <strong>断点捕获策略</strong>：配置KDTS在启动时刻获取源库日志偏移量（SCN或Binlog Position）。
    - <strong>错误处理</strong>：配置“忽略错误继续搬迁”，异常数据导出至独立文件，确保主流程不停滞。

### 3.2 增量同步链路配置 (KFS)
KFS负责从断点开始捕获增量日志，经过转换、过滤、序列化处理（KUFL协议），批量载入目标端。

1.  <strong>定义源端Extract</strong>：配置KFS Extract进程，指向源库日志，指定从KDTS记录的断点开始捕获。
2.  <strong>定义目标端Replicat</strong>：配置KFS Replicat进程，连接目标库。
3.  <strong>数据映射与转换</strong>：配置异构类型转换规则（如Oracle VARCHAR2到KES VARCHAR）。
4.  <strong>KUFL协议配置</strong>：启用KFS特有的KUFL协议进行高效日志解析。

⚠️ <strong>警告</strong>：断点设置错误会导致数据重复或丢失，务必双重确认KDTS输出的断点值。

### 3.3 启动迁移流程
1.  启动KDTS执行存量数据搬迁。
2.  待KDTS完成存量加载并记录断点后，立即启动KFS Extract进程。
3.  启动KFS Replicat进程。

*预期结果*：KDTS显示“迁移完成”，KFS日志显示“Starting from checkpoint...”，且同步状态为 `state: ONLINE`。

## 4. 验证测试

### 4.1 存量数据一致性验证
- <strong>方法</strong>：比对源库和目标库的表行数、关键指标字段总和。
- <strong>工具</strong>：使用数据校验工具或自定义SQL脚本。
- <strong>预期结果</strong>：差异率为0（或允许范围内的误差）。

### 4.2 增量同步链路验证
- <strong>方法</strong>：
    1.  在源库插入/更新/删除测试数据。
    2.  观察KFS延迟监控界面，确认延迟时间。
    3.  在目标库查询测试数据，确认数据实时出现。
- <strong>预期结果</strong>：同步延迟处于秒级，数据完全一致。

### 4.3 业务切换演练
- <strong>方法</strong>：模拟将应用数据库连接指向目标库，观察业务是否正常。
- <strong>预期结果</strong>：业务无感切换，无报错。

## 5. 常见问题 (FAQ)

### Q：增量同步出现“Checkpoint not found”错误怎么办？
A：检查KDTS记录的断点是否已过期或被源库日志清理策略清除。需确保源库日志保留时间大于迁移耗时。

### Q：异构类型转换失败如何处理？
A：检查KFS映射规则，确保源库特有类型（如Oracle CLOB）在目标库有对应类型或配置了转换脚本。

### Q：KDTS迁移速度慢怎么办？
A：检查网络带宽，调整KDTS并发线程数，或分批迁移大表。

### Q：如何监控KFS的实时延迟？
A：通过KFS Web控制台查看“Latency”指标，或查询系统表 `v$kfs_sync_status`。

### Q：迁移过程中源库业务中断了怎么办？
A：立即停止KFS进程，重新执行存量搬迁并获取新的断点，再启动增量同步。

## 6. 最佳实践

- <strong>日志保留策略</strong>：源库必须配置足够长的日志保留周期（建议 > 迁移预计耗时 + 24小时）。
- <strong>断点精准捕获</strong>：建议在业务低峰期执行KDTS，以减少断点捕获时的业务冲突。
- <strong>异常数据二次处理</strong>：利用KDTS导出的错误数据文件，进行人工清洗后单独加载，保证主流程不停滞。
- <strong>监控告警</strong>：配置KFS同步延迟超过阈值（如30秒）的邮件/短信告警。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
