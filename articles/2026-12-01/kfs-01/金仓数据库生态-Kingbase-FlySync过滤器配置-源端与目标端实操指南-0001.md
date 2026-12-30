# 金仓数据库生态｜Kingbase FlySync过滤器配置：源端与目标端实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导DBA和运维工程师在电科金仓异构数据同步软件Kingbase FlySync（简称KFS）中高效配置数据过滤器。通过合理的源端与目标端策略，可显著降低网络传输开销并解决异构数据库间的兼容性问题。本文基于KFS标准命令行形态，提供 `dropcolumn`、`skipeventbytype` 等核心过滤器的具体配置方法及验证步骤。

## 1. 操作目标与适用环境

### 1.1 本文目标
KFS作为实时数据同步工具，其核心能力在于对数据变更事件（CDC）进行精细控制。本文的目标是帮助读者掌握过滤器的部署位置选择、具体参数配置以及验证方法，确保在异构数据同步场景中实现**性能优化与数据一致性**的双重保障。

### 1.2 适用版本与环境
本文适用于KFS标准版本，源端和目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。配置前请确保已安装KFS并完成基础链路搭建，环境需满足网络互通及端口白名单要求。

## 2. 过滤器部署策略：源端 vs 目标端

在KFS架构中，过滤器部署位置直接影响同步性能和数据流转效率。源端负责提取（Extract），目标端负责应用（Applier）。

### 2.1 源端过滤器（Reader/Extract）配置建议
源端过滤器的核心逻辑是“减法”，即在数据离开源库前进行拦截，以减少网络传输量和解析开销。
*   **推荐过滤器**：`dropstatementdata`、`skipeventbytype`、`replicate`、`dropcolumn`。
*   **预期效果**：通过提前丢弃无用数据或限制同步类型，**显著降低源库负载和网络带宽消耗**。

### 2.2 目标端过滤器（Applier/Writer）配置建议
目标端过滤器的核心逻辑是“适配”，用于解决异构库之间的语法差异、大小写敏感性及容错需求。
*   **推荐过滤器**：`casetransform`、`rename`、`replicate`、`dropcolumn`、`delay`。
*   **预期效果**：确保数据能正确写入目标库，并支持误操作后的数据补救。

### 2.3 配置位置对性能的影响分析
将 `dropcolumn` 或 `skipeventbytype` 放在源端，可以避免无效数据进入同步链路；若放在目标端，虽然也能生效，但会浪费上游资源。**最佳实践是将过滤逻辑尽可能前置到源端**，仅在异构适配（如大小写转换）时置于目标端。

## 3. 核心过滤器配置实操

KFS过滤器配置主要通过 `flysync.ini` 中的 `svc-remote-filters`（源端）和 `svc-applier-filters`（目标端）参数实现，具体规则通常通过外部JSON文件定义，避免硬编码。

### 3.1 前置准备：JSON 定义文件编写规范
对于需要复杂定义的过滤器（如 `dropcolumn`），需创建JSON文件。
*   **文件位置**：建议存放在KFS安装目录下的 `conf` 或独立配置目录。
*   **JSON结构**：需包含 `schema`、`table` 和 `columns` 列表。

### 3.2 实操一：配置 `dropcolumn` 过滤指定列
`dropcolumn` 用于在解析出的SQL中移除指定列，减少存储和传输量。

1.  **编写JSON定义文件**（例如 `dropcol.json`）：
    ```json
    [
      {
        "schema": "public",
        "table": "employee",
        "columns": ["internal_phone", "id_card"]
      }
    ]
    ```
2.  **在 `flysync.ini` 中配置源端**：
    ```ini
    [mysql_master]
    role=master
    # 配置源端过滤器
    svc-remote-filters=dropcolumn
    # 指向JSON文件
    property=replicator.filter.dropcolumn.definitionsFile=/opt/kfs/conf/dropcol.json
    ```
3.  **验证方法**：执行 `fsrepctl services` 查看状态，检查源端日志 `fsrepsvc.log` 确认过滤规则已加载。

### 3.3 实操二：配置 `skipeventbytype` 过滤操作类型
`skipeventbytype` 支持针对不同表设置仅允许特定操作（如仅 INSERT，或 INSERT 和 UPDATE）进行同步。

1.  **在 `flysync.ini` 中配置**：
    ```ini
    [mysql_master]
    role=master
    svc-remote-filters=skipeventbytype
    # 示例：仅同步INSERT和UPDATE，跳过DELETE
    property=replicator.filter.skipeventbytype.do=INSERT,UPDATE
    ```
2.  **预期结果**：源端Extract进程将忽略DELETE操作生成的Binlog/Redo日志事件，不将其发送至目标端。

### 3.4 实操三：目标端特殊处理（大小写转换与重命名）
针对异构库大小写敏感问题，使用目标端过滤器进行适配。

1.  **在 `flysync.ini` 中配置目标端**：
    ```ini
    [kes_slave]
    role=slave
    # 配置目标端过滤器
    svc-applier-filters=casetransform,rename
    # 大小写转换规则
    property=replicator.filter.casetransform.do=upper
    ```
2.  **验证方法**：在目标端执行查询，确认表名或列名已按规则转换。

## 4. 高级与企业版过滤器功能

[KFS企业版](https://www.kingbase.com.cn/product/details_552_180037.html)提供了更多高级过滤能力，适用于复杂业务场景。

### 4.1 企业版特有：`custompkey` 优化 DML 性能
`custompkey` 允许在Update/Delete时仅保留配置文件中声明的列作为Where条件，而非全表列。
*   **配置方式**：通过 `property=replicator.filter.custompkey.columns` 指定列名。
*   **优势**：大幅减少Update/Delete语句的体积，提升**大表同步性能**。

### 4.2 企业版特有：`delay` 延迟同步与数据补救
`delay` 过滤器支持源端和目标端保持时间差，用于源端误操作后的数据找回。
*   **配置方式**：在 `flysync.ini` 中设置延迟时间参数。
*   **注意**：延迟时间单位需参考具体版本文档，通常用于短时间窗口内的数据回滚。

### 4.3 企业版特有：`specialCharHandle` 字符兼容处理
`specialCharHandle` 专门用于过滤Oracle中 `chr(0)` 等不支持字符，**仅适用于Oracle至KES的组合**。
*   **配置方式**：
    ```ini
    property=replicator.filter.specialCharHandle.do=true
    ```
*   **限制**：该功能不兼容MySQL等其他源端，配置前请确认源库类型。

## 5. 验证测试与排错

配置完成后，必须通过以下步骤验证过滤器是否生效。

### 5.1 配置文件语法检查
使用 `fspm validate` 命令检查 `flysync.ini` 语法。
```bash
fspm validate
```
*   **预期结果**：输出 `Validation passed` 或无错误信息。若JSON文件路径错误，此处会报错。

### 5.2 同步链路验证方法
1.  **启动服务**：
    ```bash
    replicator start
    ```
2.  **检查状态**：
    ```bash
    fsrepctl services
    ```
*   **预期结果**：Extract和Applier的 `state` 均为 `ONLINE`。
3.  **数据验证**：
    *   在源端插入包含被过滤列的数据。
    *   在目标端查询，确认被过滤列未同步或值为空/默认值。
    *   检查目标端日志 `replicator-user.log`，应看到过滤器应用记录。

### 5.3 日志关键字排查
*   **成功标志**：日志中出现 `Filter applied` 或 `Drop column` 相关记录。
*   **失败标志**：日志中出现 `Filter error` 或 `JSON parse error`。
*   **注意**：KFS日志文件包括 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，排查时请综合查看。

## 6. 常见问题 (FAQ)

### Q：如何判断过滤器配置是否生效？
A：通过检查目标端数据是否缺少指定列，或检查 `replicator-user.log` 中是否有过滤器应用日志。

### Q：`dropcolumn` 配置了列名但同步报错，常见原因是什么？
A：常见原因包括JSON文件格式错误、路径权限不足、或列名在源库中不存在。请确保JSON语法正确且文件可读。

### Q：源端和目标端同时配置 `dropcolumn` 有什么区别？
A：源端配置可减少传输量，提高性能；目标端配置仅做最终数据清洗。若两端都配，源端过滤后目标端可能找不到该列，需确保逻辑一致。

### Q：企业版 `custompkey` 对非企业版源端同步非企业版目标端是否可用？
A：`custompkey` 是企业版特有功能，需在两端均支持该特性的环境下使用。非企业版环境可能不支持此高级过滤逻辑。

### Q：`delay` 过滤器的延迟时间单位是多少？
A：具体单位需参考所部署KFS版本的官方文档，通常为秒或毫秒，配置时需严格对照版本说明。

## 7. 最佳实践

### 7.1 过滤器配置原则
1.  **前置过滤**：尽可能在源端使用 `dropcolumn` 和 `skipeventbytype`，以减少无效数据传输。
2.  **外部定义**：复杂过滤规则使用JSON文件管理，便于维护和版本控制。
3.  **最小权限**：同步用户仅授予必要表的SELECT权限，结合过滤器实现最小化数据暴露。

### 7.2 性能监控建议
*   **监控指标**：关注 `appliedLastSeqno` 的增长速率和 `appliedLatency`。
*   **日志分析**：定期分析 `failure_record_file.log`，识别因过滤器配置错误导致的同步中断。
*   **资源观察**：在源端启用 `dropcolumn` 后，观察源库CPU和IO下降情况，验证性能提升效果。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
