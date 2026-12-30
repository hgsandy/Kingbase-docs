# Python如何读取金仓数据库文档数据库数据

![文章示意图](https://ewidget.top/media/dc59809a7dabb4f5e8cf7971.png)

在数字化转型的过程中，许多企业发现传统的表格型数据库已经难以满足复杂业务数据的存储需求。比如，一份包含多层嵌套信息的客户合同，或者一个结构多变的传感器日志，如果强行拆分成行和列，不仅维护困难，查询起来也极其繁琐。这就是文档型数据库大显身手的场景。对于使用电科金仓（原人大金仓）KingbaseES 数据库的用户来说，利用 Python 读取其中的文档数据，是实现应用层与数据层高效交互的关键一步。

本文将聚焦于 KingbaseES V9 中的金仓文档数据库，通过 Python 驱动连接数据库，详细拆解读取文档数据的完整流程。无论你是刚接触 Python 的开发者，还是负责数据对接的业务人员，都能从中找到清晰的操作指引。

## 为什么选择 Python 读取文档数据？

文档数据库的核心优势在于“灵活”。它允许你存储类似 JSON 的结构化数据，而不必预先定义固定的表结构。在 KingbaseES 中，金仓文档数据库提供了这种能力，它支持 MongoDB 原生协议兼容，使得熟悉 MongoDB 操作的用户能够平滑迁移。

对于 Python 开发者而言，读取这些数据通常有两种主流方式：使用适配 KingbaseES 的 Python 驱动（如基于 psycopg2 的驱动），或者通过 PyODBC 进行连接。适配驱动完整实现了 Python DB API 2.0 规范，不仅高效而且线程安全 。这种方式在性能上更具优势，适合对响应速度要求较高的业务场景。

而 PyODBC 则是一种更通用的方式，它封装了 ODBC 接口，使得 Python 能够调用 KingbaseES 的 ODBC 驱动 。这种方式的优势在于跨平台兼容性较好，且如果企业环境中已经部署了 ODBC 环境，配置起来可能更为便捷。

## 准备工作：安装与配置驱动

在开始编写代码之前，你需要确保环境中已经安装了对应的 Python 驱动。

对于使用适配 KingbaseES 的 Python 驱动的方式，你需要从金仓官方下载页获取驱动包 。访问 [https://www.kingbase.com.cn/download.html#drive](https://www.kingbase.com.cn/download.html#drive)，找到 “Python” 分类，根据你的操作系统（Windows 或 Linux）以及 CPU 架构（如 X86、龙芯、ARM 等）下载对应的压缩包 。请注意，驱动需要与 Python 的大版本一致，例如 Python 3.5 的驱动支持 Python 3.5.x 的任意小版本 。目前金仓数据库版本包默认提供支持 Python 2.7 和 Python 3.5 的 64 位驱动包，更高版本的 Python 也可通过官网获取或联系技术支持 。

如果你选择使用 PyODBC，则需要在系统中安装 unixodbc（Linux 下可通过 sudo apt-get install unixodbc 安装）以及 pyodbc 库（通过 pip install pyodbc 安装） 。此外，还需要配置 KingbaseES 的 ODBC 数据源，具体步骤可参考官方文档中关于创建数据源的部分 。

## 核心步骤：使用适配驱动读取文档数据

基于 psycopg2 的驱动作为 C 程序中的 libkci 包装器实现，提供了高效的数据访问能力 。以下是使用它读取金仓文档数据库数据的典型步骤。

### 1. 建立连接

首先，你需要导入库并建立与 KingbaseES 数据库的连接。连接时需要提供主机地址、端口、数据库名以及用户名和密码。

```python
import kingbase

# 建立连接
conn = kingbase.connect(
    host="DB_HOST",
    port=54321,
    database="test",
    user="system",
    password="REDACTED"
)
```

这里假设你的 KingbaseES 数据库运行在标准端口或自定义端口上。金仓文档数据库数据通常存储在特定的表中，其数据类型通常为 JSON 或 JSONB，或使用金仓文档数据库提供的函数/类型处理文档数据。

### 2. 执行查询

使用游标对象执行 SQL 查询语句，获取文档数据。在 KingbaseES V9 中，你可以像查询普通字段一样查询文档字段。

```python
cursor = conn.cursor()
# 假设表名为 documents，文档字段名为 doc_content
cursor.execute("SELECT doc_id, doc_content FROM documents WHERE status = 'active'")
rows = cursor.fetchall()
```

### 3. 解析文档数据

驱动会将查询结果映射为 Python 对象。对于文档类型的数据，它通常返回 Python 的字典（dict）或字符串形式。

- <strong>如果返回的是 JSON 字符串</strong>：你需要使用 Python 标准库 json 进行解析。
- <strong>如果返回的是 Python 字典</strong>：你可以直接通过键值对访问数据。

例如：

```python
import json

for row in rows:
    doc_id = row[0]
    doc_content = row[1]

    # 如果 doc_content 是字符串，需要解析
    if isinstance(doc_content, str):
        data = json.loads(doc_content)
    else:
        # 如果已经解析为字典
        data = doc_content

    print(f"文档 ID: {doc_id}, 内容: {data}")

cursor.close()
conn.close()
```

这种映射机制使得开发者能够自然地利用 Python 丰富的数据处理库（如 Pandas、Pandas-JSON）对文档数据进行后续分析。

## 替代方案：使用 PyODBC 读取数据

对于某些特定场景，或者当企业已经标准化使用 ODBC 连接时，PyODBC 是一个不错的选择。

### 1. 配置 ODBC 数据源

在 Linux 环境下，你需要确保 unixodbc 已安装，并正确配置了 KingbaseES 的 ODBC 驱动 。这通常涉及编辑 /etc/odbc.ini 或 /etc/odbcinst.ini 文件，指定驱动路径和数据源名称。

### 2. 连接与查询

使用 PyODBC 连接时，连接字符串需要包含驱动信息。

```python
import pyodbc

# 非 DSN 方法连接示例
conn = pyodbc.connect(
    "DRIVER={KingbaseES ODBC Driver};"
    "SERVER=DB_HOST;"
    "port=54321;"
    "database=test;"
    "UID=system;"
    "PWD=REDACTED"
)
cursor = conn.cursor()
cursor.execute("SELECT * FROM documents LIMIT 5")
rows = cursor.fetchall()

for row in rows:
    print(row)

conn.commit()
cursor.close()
conn.close()
```

这种方式下，数据返回格式同样取决于驱动的实现，通常也会以 Python 原生类型或字符串形式返回，后续处理逻辑与基于 psycopg2 的驱动类似。

## 实际应用场景与注意事项

### 场景一：动态配置管理

许多企业应用使用 JSON 格式的文档存储动态配置。例如，一个电商平台的活动规则可能每天变化，结构也不同。通过 Python 读取 KingbaseES 中的文档数据，应用可以实时获取最新规则，而无需重启或修改代码。

### 场景二：日志与分析

传感器或系统日志通常具有非结构化或半结构化特征。将日志以文档形式存入金仓文档数据库，Python 脚本可以定期读取并分析异常模式。由于文档支持嵌套结构，你可以直接查询日志中的特定字段，如 sensor_id 或 error_code。

### 注意事项

1. <strong>版本兼容性</strong>：确保驱动版本与 Python 版本匹配 。不同版本的 KingbaseES 可能对 Python 驱动的支持程度略有差异，建议查阅官方文档确认支持列表 。
2. <strong>数据类型映射</strong>：理解 KingbaseES 数据类型与 Python 数据类型的映射关系至关重要。例如，bytea 类型在 Python 中映射为 str（原始字节序列），而 text 类型映射为字符串 。对于文档数据，确保正确处理编码问题。
3. <strong>性能考量</strong>：对于大型文档数据，一次性读取全部数据可能导致内存压力。建议结合 LIMIT 子句或游标分批读取。
4. <strong>错误处理</strong>：在实际应用中，务必添加异常处理机制，以应对网络中断、连接失败或数据解析错误。

通过上述步骤，你可以轻松实现 Python 与 KingbaseES 文档数据库的数据交互。这不仅提升了数据处理的灵活性，也为构建现代化、敏捷的应用系统奠定了基础。

### FAQ

### Q：适配 KingbaseES 的 Python 驱动支持哪些 Python 版本？
A：金仓数据库版本包默认提供支持 Python 2.7 和 Python 3.5 的 64 位驱动包。更高版本的 Python 也可通过官网获取或联系技术支持 。驱动需要与 Python 大版本一致，如 Python 3.5 的驱动支持 Python 3.5.x 的任意小版本 。

### Q：金仓文档数据库数据在 Python 中如何解析？
A：驱动会将文档数据映射为 Python 对象。如果返回的是 JSON 字符串，需使用 json 库解析；如果返回的是字典，可直接访问。具体映射规则取决于数据库驱动的实现，建议参考官方文档中的数据类型映射表 。

### Q：使用 PyODBC 连接 KingbaseES 需要额外安装什么？
A：需要安装 pyodbc 库（通过 pip）以及系统级的 ODBC 管理器（如 Linux 下的 unixodbc） 。此外，还需要配置 KingbaseES 的 ODBC 数据源。

### Q：金仓文档数据库是否兼容 PostgreSQL 的 JSON 操作？
A：KingbaseES 兼容部分 PostgreSQL 语法，但其文档数据库核心特性为 MongoDB 协议兼容，建议优先参考 MongoDB 操作文档或金仓文档数据库专用指南 。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
