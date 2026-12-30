# 金仓数据库｜KingbaseES Oracle 兼容模式常用命令详解

在维护遗留业务系统时，你是否遇到过这样的场景：明明在 Oracle 数据库里跑得飞起的存储过程，迁移到基于 PostgreSQL 生态的数据库后，却频频报出“标识符大小写不匹配”或“函数未定义”的错误？又或者，当你试图在命令行里执行一条简单的查询，却因为连接字符串的细微差别，导致应用层直接抛出连接拒绝异常？对于很多从 Oracle 迁移过来的开发者或 DBA 来说，这种“水土不服”是最令人头疼的技术债。

这并非你的操作有误，而是不同数据库内核在语法解析和连接协议上的底层差异所致。KingbaseES 数据库通过其独特的 Oracle 兼容模式，试图在保持 PostgreSQL 高性能内核的同时，无缝承接 Oracle 的业务逻辑。理解并掌握这些兼容模式下的常用命令与参数配置，是平滑过渡、消除兼容痛点的关键。本文将深入解析 KingbaseES 在 Oracle 兼容模式下的核心命令、连接参数及运维技巧，帮助你构建一套稳定、高效的数据库运维体系。

## 命令行直连与基础参数配置

在 KingbaseES 中，你可以通过多种方式连接到数据库，其中命令行工具 `ksql` 是最直接且最常用的交互接口。对于习惯了 Oracle `sqlplus` 的用户来说，`ksql` 的操作逻辑有着异曲同工之妙，但参数体系有所不同。

连接数据库最基础的方式是通过命令行参数直连。在启动 `ksql` 时，你需要指定服务器地址、端口、用户名以及数据库名称。默认情况下，KingbaseES 的监听端口为 `54321`，这与 PostgreSQL 默认的 `5432` 不同，也是许多初次使用者容易忽略的细节。

```bash
ksql -h DB_HOST -p 54321 -U system -d test -W
```

在上述命令中，`-h` 指定数据库服务器的主机名或 IP 地址，如果不指定 `-h`，默认使用 Local Socket 方式连接本地数据库，这能显著提升本地连接速度，因为避免了网络协议栈的开销。`-p` 指定端口，若使用默认端口 `54321`，可省略该参数。`-U` 指定连接用户名，默认使用当前操作系统用户名。`-d` 指定目标数据库名称，默认为 `kingbase`。`-W` 强制提示输入密码，这在脚本自动化场景中尤为重要，可以避免因密码错误导致的连接失败重试，确保脚本的确定性执行。

除了基础连接参数，环境变量在批量操作中也扮演着重要角色。例如，设置 `KINGBASE_PORT` 环境变量后，在命令行中即可省略 `-p` 参数；同理，设置 `KINGBASE_USER` 后可省略 `-U` 参数。这种设计使得运维脚本更加简洁，同时也降低了因硬编码参数导致的维护成本。

在 Oracle 兼容模式下，你还需要特别注意连接字符串的构建。在应用程序中，JDBC 驱动的连接 URL 通常包含数据库模式、主机、端口和数据库名。例如：`jdbc:kingbase8://host:54321/dbname?currentSchema=public`。在 Oracle 兼容模式下，KingbaseES 提供对 Oracle 连接字符串及驱动别名的兼容支持，确保应用层代码无需大幅修改即可连接。

## Oracle 兼容模式的核心参数详解

KingbaseES 的 Oracle 兼容模式并非简单的语法翻译，而是通过一系列服务器配置参数来精细控制兼容行为。这些参数决定了数据库如何处理标识符、大小写、分区语法以及系统包。

要启用或调整 Oracle 兼容特性，你需要编辑 `kingbase.conf` 配置文件。该文件位于数据库的数据目录中，是 KingbaseES 的核心配置入口。与 PostgreSQL 的 `kingbase.conf` 类似，但针对 Oracle 兼容做了大量增强。

常用的兼容性参数包括：

*   <strong>`default_with_oids`</strong>：在早期 Oracle 兼容版本中，为了兼容某些依赖 OID（对象标识符）的应用，可能需要开启此参数。但在高版本中，建议关闭以提升性能，因为 Oracle 本身并不依赖 OID 机制。
*   <strong>`sql_inheritance`</strong>：控制是否继承父表的约束和索引。在 Oracle 中，分区表的行为类似于继承表，但在标准 SQL 中有所不同。KingbaseES 通过此参数模拟 Oracle 的分区表行为。
*   <strong>`standard_conforming_strings`</strong>：控制字符串字面量中的转义字符处理。Oracle 默认将 `\` 视为普通字符，而 PostgreSQL 默认将其视为转义符。在 Oracle 兼容模式下，KingbaseES 通常默认将此参数设为 `off`，以模拟 Oracle 的行为，避免应用中的字符串解析错误。
*   <strong>`server_encoding`</strong> 和 <strong>`client_encoding`</strong>：字符集设置至关重要。Oracle 常用 `AL32UTF8` 或 `ZHS16GBK`，KingbaseES 需确保编码一致，否则会导致乱码或数据截断。

此外，KingbaseES 还支持通过 `ALTER SYSTEM` 命令动态修改部分参数，无需重启数据库。例如：

```sql
ALTER SYSTEM SET standard_conforming_strings = 'off';
SELECT pg_reload_conf();
```

这条命令会将 `standard_conforming_strings` 设置为 `off`，并重新加载配置。这对于在线调整兼容行为非常有用，特别是在迁移过程中，你可以逐步调整参数，观察应用表现，直到完全兼容。

在容器化部署场景中，你可以通过配置 `kingbase.conf` 中的兼容模式参数启用 Oracle 兼容模式。例如，通过指定编码参数来确保字符集一致。这种声明式配置方式，使得环境管理更加清晰和可追溯。

## 存储过程、函数与系统包兼容命令

Oracle 数据库的核心竞争力之一在于其丰富的 PL/SQL 生态，包括存储过程、函数、触发器和包。对于许多企业应用来说，这些逻辑已经深度嵌入业务中，迁移成本极高。KingbaseES 通过兼容引擎，对这些对象提供了深度的支持。

在 KingbaseES 的 Oracle 兼容模式下，你可以直接使用 `CREATE PROCEDURE`、`CREATE FUNCTION` 等语句来创建存储过程和函数。这些语句的语法与 Oracle 高度相似，使得迁移评估工具（如 KES DMS）在扫描兼容性时，能够识别出大部分对象为“高兼容”。

例如，创建一个简单的存储过程：

```sql
CREATE OR REPLACE PROCEDURE sp_test (p_id IN NUMBER, p_name IN VARCHAR2) AS
BEGIN
    INSERT INTO test_table (id, name) VALUES (p_id, p_name);
    COMMIT;
END;
/
```

在 Oracle 中，`/` 用于执行存储过程定义。在 KingbaseES 的 `ksql` 中，同样支持这种执行方式。需要注意的是，Oracle 中的 `COMMIT` 在事务控制中与 PostgreSQL 的行为略有不同，KingbaseES 在兼容模式下会模拟 Oracle 的自动提交行为，具体取决于 `autocommit` 参数的设置。

对于系统包，KingbaseES 兼容了 `DBMS_OUTPUT`、`DBMS_RANDOM`、`DBMS_METADATA` 等常用包。例如，你可以使用 `DBMS_OUTPUT.PUT_LINE` 来打印调试信息：

```sql
EXEC DBMS_OUTPUT.PUT_LINE('Hello, KingbaseES Oracle Mode');
```

在应用程序中，通过 `CallableStatement` 接口调用存储过程也是常见场景。KingbaseES 的 JDBC 驱动完全支持 `oracle.jdbc.OracleCallableStatement`，使得应用层无需修改代码即可调用存储过程。

然而，并非所有 Oracle 特性都能完美兼容。例如，Oracle 特有的 `RAW` 类型在 KingbaseES 中无直接对应，需转换为 `BYTEA` 类型。系统时间作为默认值的行为也需手动调整。这些差异在迁移评估阶段就会被 KES DMS 识别出来，并生成详细的改造建议报告。

## 数据迁移与同步实战命令

在实际项目中，从 Oracle 迁移到 KingbaseES 通常分为两个阶段：结构迁移和数据迁移。KingbaseES 提供了完善的工具链来支持这一过程，包括 KES DMS（迁移评估）和 KDTS（数据迁移）。

KES DMS 是一款专业的迁移评估工具。它通过扫描源 Oracle 数据库的对象，分析其兼容性，评估改造工作量和成本。你可以通过 KES DMS 的图形化界面或命令行接口，执行扫描任务：

```bash
dms --source-type oracle --source-url jdbc:oracle:thin:@//host:1521/orcl --target-type kingbase --target-url jdbc:kingbase8://localhost:54321/test --output report.html
```

这条命令会连接源 Oracle 数据库和目标 KingbaseES 数据库，生成一份详细的兼容性报告 `report.html`。报告中会列出所有不兼容的对象，如存储过程、视图、数据类型等，并提供改造建议。

在结构迁移完成后，你可以使用 KDTS 进行数据搬迁。KDTS 支持增量同步、断点续传和失败对象二次迁移。你可以配置同步任务，指定需要同步的表或 schema：

```bash
kdt --config sync_config.json --execute
```

`sync_config.json` 文件中定义了源端和目标端的连接信息、同步对象列表、转换规则等。KDTS 会智能地处理数据类型映射、主键冲突等问题，确保数据的一致性。

对于实时同步需求，Kingbase FlySync（KFS）提供了基于日志的增量同步能力。KFS 独立于数据库运行，不承载业务数据存储，而是作为数据同步软件，支持基于日志的增量同步，并应用到 KingbaseES 中。这使得你可以在不停机的情况下，逐步将业务流量从 Oracle 切换到 KingbaseES。

## 运维监控与故障排查

数据库上线后，运维监控和故障排查是保障业务连续性的关键。KingbaseES 提供了完善的运维工具链，包括 KES OPS（集中运维管控平台）和命令行监控命令。

在命令行中，你可以使用 `ksql` 连接数据库后，查询系统视图来获取实时监控信息。例如，查询当前活跃的连接数：

```sql
SELECT count(*) FROM sys_stat_activity WHERE state = 'active';
```

或者，查询慢查询日志，分析性能瓶颈：

```sql
SELECT query, now() - query_start as duration
FROM sys_stat_activity
WHERE state = 'active'
AND now() - query_start > interval '1 second'
ORDER BY duration DESC;
```

KingbaseES 还支持 `kbinspect` 健康检查工具，可以对数据库实例进行全面的健康诊断，包括配置参数、表空间使用情况、锁等待情况等。这对于预防潜在故障非常有用。

在 Oracle 兼容模式下，你还需要特别注意兼容参数对性能的影响。例如，`standard_conforming_strings` 设置为 `off` 后，数据库会对每个字符串字面量进行额外的转义检查，这在大量字符串操作的场景下可能会带来轻微的性能损耗。因此，在迁移完成后，建议根据应用的实际表现，逐步调整兼容参数，以优化性能。

此外，KingbaseES 提供了详细的审计日志功能，可以记录所有 DDL 和 DML 操作，满足等保三级和密评的合规要求。通过 KES OPS 平台，你可以集中管理多个数据库实例的审计日志，进行统一分析和告警。

## 结语

掌握 KingbaseES Oracle 兼容模式的常用命令与参数配置，是解决迁移痛点、保障业务连续性的关键。从基础的命令行连接到复杂的存储过程兼容，再到数据迁移与同步实战，每一步都需要细致的规划与执行。通过合理运用 KES DMS、KDTS 和 KFS 等工具链，你可以实现从 Oracle 到 KingbaseES 的平滑过渡，享受 PostgreSQL 高性能内核带来的红利。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
