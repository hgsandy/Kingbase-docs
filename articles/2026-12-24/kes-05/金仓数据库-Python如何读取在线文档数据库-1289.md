# 金仓数据库｜Python如何读取在线文档数据库

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ec4d58b1-1dec-4065-856c-bb90b0842b81.webp)


你是否遇到过这样的场景：业务部门通过网页表单、小程序或API接口，把非结构化的文档（如PDF、Word、图片）上传到了“在线文档数据库”或对象存储中，而你的数据分析团队需要在 Python 脚本中读取这些文件，进行内容提取或 OCR 识别。

对于非技术人员来说，"在线文档数据库"听起来像是一个神秘的黑盒。但实际上，它通常由两部分组成：一部分是存储文件本身的"仓库"（对象存储），另一部分是管理文件元数据（如谁传的、什么时间、文件名）的关系型数据库。

Python 作为数据处理的主力语言，读取这些"在线"文档的关键，不在于直接去"偷看"数据库的内部结构，而在于通过<strong>接口（API）</strong>或<strong>驱动（Driver）</strong>与数据库服务器建立连接。

本文将带你理清思路，解释 Python 如何与金仓数据库（KingbaseES）这类后端存储交互，读取其中的文档数据。

## 核心概念：文档在数据库中是怎么存的？

首先，我们要明确一个概念：在关系型数据库（如金仓 KingbaseES）中，"文档"通常不是以 `.docx` 或 `.pdf` 的文件形式直接躺在硬盘上的，而是以<strong>二进制大对象（BLOB）</strong>或<strong>文本字符串（CLOB/TEXT）</strong>的形式存储在数据库表的一个字段里。

想象一下，数据库就像一个大仓库。普通的数字数据（如订单金额）放在整齐的货架上；而文档数据（如合同扫描件）则被压缩打包，放在一个巨大的密封箱子里。Python 要读取这个"箱子"，就需要一把特定的"钥匙"——也就是数据库驱动。

金仓数据库兼容 PostgreSQL 生态，提供了多种 Python 连接方式：
1. <strong>psycopg2</strong>：金仓数据库兼容 PostgreSQL 生态，可使用标准的 psycopg2 驱动（需注意版本兼容性）进行连接。
2. <strong>PyODBC</strong>：这是一种通用的 ODBC 接口方式，需要在操作系统层面安装金仓数据库的 ODBC 驱动及配置数据源，适合跨平台或快速原型开发。

## 准备工作：安装必要的"钥匙"

在开始写代码之前，你需要在 Python 环境中安装对应的驱动包。这一步就像去五金店买钥匙。

### 方式一：使用标准 PostgreSQL 驱动 psycopg2（推荐）

这是与金仓数据库兼容较好的方式。它实现了 Python DB API 2.0 规范，支持线程安全、异步通信等高级特性。

1. <strong>获取驱动</strong>：
   请前往金仓官网下载中心，查找与您数据库版本匹配的 Python 驱动程序或客户端工具包，确保驱动版本与你安装的 Python 大版本（如 Python 3.8、3.10）一致。

2. <strong>安装驱动</strong>：
   如果你使用的是 pip 环境，通常可以直接安装预编译的 wheel 包，或者从源码编译。

### 方式二：使用通用 ODBC 驱动 PyODBC

如果你选择使用 ODBC 接口，这需要系统层面先安装 ODBC 管理器以及金仓特定的 ODBC 驱动。

1. <strong>安装系统依赖</strong>：
   在 Linux 系统中，你需要先安装 unixodbc：
   ```bash
   sudo apt-get install unixodbc
   ```

2. <strong>安装 Python 包</strong>：
   使用 pip 安装 pyodbc：
   ```bash
   pip install pyodbc
   ```

3. <strong>配置数据源（DSN）</strong>：
   你需要在系统的 ODBC 配置文件中，添加金仓数据库的驱动信息，指定服务器 IP、端口、数据库名等。这一步是为了让 pyodbc 知道"去哪里找金仓数据库"。

## 实战演示：Python 读取文档数据

假设你的数据库里有一张表 `documents`，其中有一个字段 `content` 存储了文档的二进制数据或文本内容。

### 场景 A：使用 psycopg2 读取文本型文档

如果文档内容较小，以文本形式存储（如 JSON、XML、纯文本合同），你可以直接查询。

```python
import psycopg2

# 1. 建立连接
conn = psycopg2.connect(
    host="DB_HOST",
    port=54321,
    dbname="test_db",
    user="system",
    password="REDACTED"
)

# 2. 创建游标
cursor = conn.cursor()

# 3. 执行查询
# 假设 content 字段存储的是文本格式的文档内容
cursor.execute("SELECT id, title, content FROM documents WHERE id = 1001")

# 4. 获取结果
row = cursor.fetchone()
if row:
    doc_id, title, content = row
    print(f"文档标题: {title}")
    print(f"文档内容前100字: {content[:100]}...")

    # 如果是二进制数据，可能需要解码
    # if isinstance(content, bytes):
    #     content = content.decode('utf-8')

# 5. 清理资源
cursor.close()
conn.close()
```

<strong>关键点</strong>：psycopg2 会自动将数据库中的 `text` 类型映射为 Python 的 `str`，将 `bytea` 类型映射为 `bytes`。你只需要根据实际存储类型做简单的解码即可。

### 场景 B：使用 PyODBC 读取二进制大对象（BLOB）

如果文档是 PDF 或图片，通常以二进制形式存储。使用 PyODBC 时，你需要通过 ODBC 连接字符串指定驱动。

```python
import pyodbc

# 1. 建立连接（非 DSN 方式，直接指定驱动）
conn_str = (
    "DRIVER={KingbaseES ODBC Driver};"
    "SERVER=DB_HOST;"
    "PORT=54321;"
    "DATABASE=test_db;"
    "UID=system;"
    "PWD=REDACTED;"
)

conn = pyodbc.connect(conn_str)
cursor = conn.cursor()

# 2. 执行查询
cursor.execute("SELECT id, file_data FROM documents WHERE id = 1001")
row = cursor.fetchone()

if row:
    doc_id = row[0]
    file_data = row[1]  # 这是一个二进制对象

    # 3. 将二进制数据写入本地文件
    if file_data:
        with open(f"doc_{doc_id}.pdf", "wb") as f:
            f.write(file_data.read())  # 注意：某些驱动可能需要调用 .read() 方法获取完整字节流
        print(f"文档已保存为 doc_{doc_id}.pdf")

cursor.close()
conn.close()
```

<strong>注意</strong>：PyODBC 处理 BLOB 数据时，可能需要根据具体的 ODBC 驱动文档来调用 `read()` 或 `getvalue()` 方法，以获取完整的二进制流。

## 实际应用中的注意事项

在实际业务中，读取在线文档数据库不仅仅是写几行代码，还需要考虑以下因素：

### 1. 大文件处理的性能问题

如果文档非常大（如几百 MB 的 PDF），一次性加载到 Python 内存中可能会导致内存溢出或响应超时。

*   <strong>解决方案</strong>：
    *   <strong>分页读取</strong>：如果数据库支持，可以只读取文件的前几 KB 用于预览。
    *   <strong>流式传输</strong>：使用支持流式读取的驱动或库，将数据分块写入本地磁盘，而不是一次性加载到内存。
    *   <strong>异步处理</strong>：使用 `asyncio` 或线程池，避免阻塞主业务线程。

### 2. 编码与解码

数据库中的文本数据可能使用不同的字符集（如 UTF-8、GBK）。如果 Python 环境默认编码与数据库不一致，可能会出现乱码。

*   <strong>建议</strong>：
    *   在连接字符串中明确指定字符集参数（如果驱动支持）。
    *   在 Python 代码中显式指定解码方式，如 `content.decode('utf-8')`。

### 3. 安全性

*   <strong>凭证管理</strong>：不要在代码中硬编码数据库用户名和密码。使用环境变量、密钥管理服务（KMS）或配置文件（权限受限）来存储敏感信息。
*   <strong>SQL 注入</strong>：永远不要使用字符串拼接来构造 SQL 查询。使用驱动提供的参数化查询（Parameterized Queries），如 `cursor.execute("SELECT * FROM documents WHERE id = %s", (doc_id,))`。

### 4. 金仓数据库的兼容性

金仓数据库兼容 PostgreSQL 生态与语法，因此许多针对 PostgreSQL 的 Python 最佳实践同样适用于金仓。例如，使用 `psycopg2` 的方式与使用 `psycopg2` 的方式非常相似，迁移成本低。

## 结语

Python 读取在线文档数据库，本质上是与数据库服务器进行数据交换的过程。无论是使用金仓兼容的 `psycopg2` 还是通用的 `PyODBC`，核心步骤都是：<strong>建立连接 -> 执行查询 -> 获取数据 -> 处理数据 -> 关闭连接</strong>。

对于非技术人员来说，理解"文档在数据库中是以二进制或文本形式存储的"这一概念，比纠结于具体的代码细节更重要。当你需要读取这些文档时，只需确保你的 Python 环境安装了正确的驱动，并掌握了基本的连接参数配置，就能轻松实现数据的自动化处理。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
