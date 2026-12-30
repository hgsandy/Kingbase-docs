# 金仓数据库生态｜Kingbase FlySync列值过滤实战，精准同步数据

在数据集成项目中，架构师常面临一个棘手问题：全量同步源库数据不仅消耗大量网络带宽，还会将敏感字段或无用日志写入目标库。当业务场景要求<strong>只同步特定列</strong>或<strong>按条件过滤行数据</strong>时，传统方案往往需要开发复杂的ETL脚本，维护成本高且容易出错。

此时，<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 提供的列过滤与值过滤能力，能直接在生产环境中实现精准的数据抽取。这不仅减少了无效数据的传输，还通过<strong>秒级捕获变化</strong>的机制，确保目标端数据的一致性与实时性。

## 场景一：屏蔽敏感列，保障数据安全

<strong>场景</strong>：
某金融机构需要将用户交易流水从业务库同步至数据仓库。业务表中包含“用户身份证哈希”、“银行卡号”等敏感PII（个人身份信息）。

<strong>问题</strong>：
全量同步会导致敏感数据暴露，增加合规风险；而在应用层或中间件层做脱敏，又增加了系统耦合度与延迟。

<strong>KFS方案</strong>：
通过KFS的<strong>列过滤（Column Filtering）</strong>功能，可以在同步配置中直接指定目标端需要“丢弃”的列。

1.  <strong>配置方式</strong>：
    *   <strong>文件配置</strong>：修改 `flysync.ini` 文件，设置 `svc-remote-filters=dropcolumn`，并指定 `definitionsFile` 指向 `dropcolumn.json`。
    *   <strong>图形化界面</strong>：在KFS控制台的目标端配置中添加 `dropcolumn` 过滤器。
2.  <strong>JSON定义示例</strong>：
    在 `dropcolumn.json` 中，可以精确指定Schema、表名（支持通配符 `*`）以及需要过滤的列名数组。

    ```json
    {
      "schema": "public",
      "table": "transaction_log",
      "columns": ["id_card_hash", "bank_card_no"]
    }
    ```

<strong>价值</strong>：
*   <strong>安全合规</strong>：敏感数据在同步链路中即被剔除，无需进入目标库，从源头降低泄露风险。
*   <strong>降低存储成本</strong>：目标库中不包含无用的大字段或敏感列，节省存储空间。
*   <strong>解耦业务逻辑</strong>：数据清洗逻辑下沉至同步层，业务代码无需感知数据脱敏细节。

## 场景二：按需抽取，减少无效数据传输

<strong>场景</strong>：
某电商企业需要将订单库中的“已取消”或“已退款”订单同步至报表系统。这些订单对实时经营分析无价值，但占用了大量I/O资源。

<strong>问题</strong>：
同步所有订单包括无效数据，导致带宽浪费、同步延迟增加，且报表系统需额外处理脏数据。

<strong>KFS方案</strong>：
利用KFS的<strong>值过滤（Value Filtering）</strong>功能，基于字段值进行行级过滤，仅同步符合条件的数据。

1.  <strong>配置方式</strong>：
    *   <strong>文件配置</strong>：修改 `flysync.ini`，设置 `svc-remote-filters=skipeventbyvalue`，并指定 `definitionsFile` 指向 `skipeventbyvalue.json`。
2.  <strong>JSON定义示例</strong>：
    支持指定 schema.table、column、function（如 `<>`, `equals`）及 value（如 `9`, `null`）。

    ```json
    {
      "schema": "public",
      "table": "orders",
      "conditions": [
        {
          "column": "status",
          "function": "equals",
          "value": "cancelled"
        },
        {
          "column": "status",
          "function": "equals",
          "value": "refunded"
        }
      ]
    }
    ```

<strong>价值</strong>：
*   <strong>精准数据</strong>：目标报表系统仅接收有效订单数据，提升分析准确性。
*   <strong>提升性能</strong>：减少无效数据的网络传输与写入，显著降低同步延迟。
*   <strong>灵活配置</strong>：支持通配符与多表配置，适应动态变化的业务规则。

## 性能与边界：理解过滤能力的限制

<strong>场景</strong>：
某大型制造企业尝试对包含数百列的大型宽表进行列过滤，并担心性能影响。

<strong>问题</strong>：
列过滤是否会影响CDC捕获性能？是否支持所有数据类型？

<strong>KFS方案</strong>：
KFS企业版明确支持“过滤列”和“过滤表”功能，但在实际应用中需注意以下边界：

1.  <strong>性能影响</strong>：
    *   列过滤在解析阶段执行，对CDC捕获的核心链路影响较小。
    *   但过滤大量列或特定类型列（如LOB类型）时，可能存在性能开销，建议在生产环境前进行小规模验证。
2.  <strong>配置灵活性</strong>：
    *   支持通配符 `*`，可批量配置多表过滤规则。
    *   支持自定义JSON配置，便于版本控制与自动化部署。

<strong>价值</strong>：
*   <strong>可预期性能</strong>：明确告知用户过滤操作的边界，避免盲目配置导致性能瓶颈。
*   <strong>企业级支持</strong>：KFS企业版提供稳定可靠的过滤能力，满足大规模生产环境需求。

## 实施建议：如何高效配置过滤规则

<strong>步骤1：评估需求</strong>
*   确定需要过滤的列（如ID、时间戳、敏感字段）。
*   确定需要过滤的行条件（如状态、时间范围、空值）。

<strong>步骤2：编写JSON配置</strong>
*   使用 `dropcolumn.json` 配置列过滤。
*   使用 `skipeventbyvalue.json` 配置值过滤。
*   确保Schema、表名、列名准确无误。

<strong>步骤3：验证配置</strong>
*   在测试环境执行同步任务，检查目标端数据是否符合预期。
*   监控同步延迟与资源使用情况。

<strong>步骤4：生产部署</strong>
*   将配置应用于生产环境，并纳入版本管理。
*   建立监控告警，当过滤规则异常时及时通知。

<strong>价值</strong>：
*   <strong>标准化流程</strong>：通过标准化配置与验证流程，降低人为错误风险。
*   <strong>快速迭代</strong>：JSON配置便于快速修改与部署，适应业务变化。

## FAQ

### Q：KFS的列过滤和值过滤支持哪些数据库版本？
A：KFS企业版明确支持“过滤列”和“过滤表”功能，具体兼容性建议联系厂商确认，因为不同源数据库版本可能存在差异。

### Q：值过滤支持哪些操作符？
A：当前证据明确展示支持 `<>` 和 `equals` 操作符，其他常见SQL操作符（如 `=`, `!=`, `>`, `<`, `IN`, `LIKE`）需结合具体版本确认。

### Q：列过滤会影响CDC性能吗？
A：列过滤在解析阶段执行，对CDC捕获的核心链路影响较小，但过滤大量列或LOB类型列时可能存在性能开销，建议验证。

### Q：如何配置通配符过滤多表？
A：在 `dropcolumn.json` 中，表名字段支持通配符 `*`，可批量配置多表过滤规则，便于自动化部署。

### Q：KFS的值过滤支持复杂逻辑组合（AND/OR）吗？
A：当前证据中 `conditions` 字段为空数组，需确认是否支持嵌套或组合条件，具体需结合版本/组件确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
