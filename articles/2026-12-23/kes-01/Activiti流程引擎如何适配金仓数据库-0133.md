# Activiti流程引擎如何适配金仓数据库

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/209895ab-0a54-45ca-a862-2ca63660dcb5.webp)


你是否曾经历过这样的尴尬：一套在 MySQL 上运行流畅的 OA 系统，在迁移到国产数据库时，因为流程引擎突然报错而被迫停机？或者在国产化替代项目中，发现原本依赖的开源工作流框架竟然“不认”金仓数据库？

这并非个例。Activiti 作为广泛使用的开源流程引擎，默认并不直接支持国产数据库。但这并不意味着你需要推倒重来。

<strong>适配的核心在于配置与驱动</strong>。本文将以电科金仓（原人大金仓）的 KingbaseES 数据库为例，详细拆解 Activiti 适配的具体步骤。无论你是正在做技术选型，还是面临迁移任务，了解这一过程都能帮你规避常见的兼容性问题，让流程引擎在国产数据库中平稳运行。

## 为什么 Activiti 会“不认识”金仓数据库？

要解决问题，先要理解问题。Activiti 是一个基于 Java 的工作流引擎，它需要知道当前连接的数据库类型，以便生成正确的 SQL 语句。

当 Activiti 连接 KingbaseES 时，它会根据数据库返回的产品名称来判断类型。由于 KingbaseES 的产品名称是 'KingbaseES'，而 Activiti 默认的配置中可能不包含对该名称的识别映射，因此会抛出 `couldn't deduct database type from database product name 'KingbaseES'` 的错误。

简单来说，Activiti 的“字典”里没有“金仓”这个词条。

<strong>解决方法很直接：告诉 Activiti 把金仓当作 PostgreSQL 来处理。</strong>

KingbaseES 高度兼容 PostgreSQL 生态与语法。这意味着，Activiti 原本为 PostgreSQL 编写的 SQL 语句和驱动，绝大多数可以直接在金仓数据库上运行。我们不需要修改 Activiti 的核心代码，只需在配置层面进行“伪装”即可。

## 适配的关键：驱动与配置修改

适配工作主要分为两个步骤：更换 JDBC 驱动，并修改数据库类型配置。

### 1. 更换 JDBC 驱动

Activiti 运行需要数据库驱动。虽然金仓有自己的驱动，但在适配过程中，我们通常使用 PostgreSQL 形态的驱动包。

*   <strong>驱动包位置</strong>：在 KingbaseES 的安装目录下，通常位于 `$KINGBASE_HOME/Interface/jdbc`。
*   <strong>推荐版本</strong>：根据官方文档示例，`postgresql-42.2.9.jar` 是一个经过验证的稳定版本。
*   <strong>操作</strong>：将驱动包导入项目的 Libraries 中。

如果你使用的是 Spring Boot 集成方式，还需要注意依赖管理。确保项目中没有冲突的数据库驱动，优先加载金仓提供的 PostgreSQL 形态驱动。

### 2. 修改数据库类型配置

这是最关键的一步。你需要显式地将 `databaseType` 设置为 `postgres`。

<strong>方式一：XML 配置文件</strong>

在 `activiti.cfg.xml` 中，找到 `processEngineConfiguration` 配置节点，添加或修改以下属性：

```xml
<bean id="processEngineConfiguration" class="org.activiti.engine.impl.cfg.StandaloneProcessEngineConfiguration">

    <property name="jdbcDriver" value="com.kingbase8.Driver"></property>
    <property name="jdbcUrl" value="jdbc:kingbase8://localhost:54321/test"></property>
    <property name="jdbcUsername" value="test"></property>
    <property name="jdbcPassword" value="test"></property>

    <property name="databaseType" value="postgres"></property>

    <property name="databaseSchemaUpdate" value="true"></property>
</bean>
```

<strong>方式二：Spring Boot 配置文件</strong>

对于 Spring Boot 项目，配置更加简洁。在 `application.yml` 或 `application.properties` 中添加：

```yaml
spring:
  activiti:
    database-type: postgres
```

或者在 `application.properties` 中：

```properties
spring.activiti.database-type=postgres
```

<strong>注意</strong>：如果你使用的是较新版本的 `activiti-spring-boot-starter-basic`，它可能没有直接暴露 `databaseType` 参数。此时，你需要通过自定义配置类来覆盖默认的 `SpringProcessEngineConfiguration`，手动设置 `setDatabaseType("postgres")`。

## 常见问题与排查

在适配过程中，你可能会遇到一些典型问题。以下是基于电科金仓（原人大金仓）官方文档整理的排查指南。

### 问题 1：驱动加载失败

<strong>现象</strong>：启动时报 `ClassNotFoundException` 或 `No suitable driver found`。

<strong>原因</strong>：
1. 驱动包未正确引入项目。
2. 驱动类名写错。金仓提供的 PostgreSQL 形态驱动类名通常为 `com.kingbase8.Driver` 或 `org.postgresql.Driver`，具体取决于你使用的驱动包版本。

<strong>解决</strong>：
确认 `$KINGBASE_HOME/Interface/jdbc` 下的 jar 包已加入 classpath。检查 `jdbcDriver` 配置项的值是否与驱动包中的主类名一致。

### 问题 2：表创建失败

<strong>现象</strong>：报错 `Table already exists` 或 `Table doesn't exist`。

<strong>原因</strong>：
Activiti 默认不会自动创建表，或者在表已存在时拒绝更新。

<strong>解决</strong>：
在配置中设置 `databaseSchemaUpdate` 为 `true`。这会让 Activiti 在启动时检查表结构，如果表不存在则创建，如果存在但结构不一致则尝试更新。

```xml
<property name="databaseSchemaUpdate" value="true"></property>
```

### 问题 3：Spring Boot 集成时配置不生效

<strong>现象</strong>：在 `application.yml` 中设置了 `database-type`，但启动时仍报错。

<strong>原因</strong>：
`activiti-spring-boot-starter-basic` 默认不支持直接读取 `spring.activiti.database-type` 属性。

<strong>解决</strong>：
需要自定义配置类。继承 `AbstractProcessEngineAutoConfiguration`，并重写 `springProcessEngineConfiguration` 方法，手动设置数据库类型。

```java
@Configuration
public class ActivitiConfig extends AbstractProcessEngineAutoConfiguration {
    @Autowired
    private ActivitiDatasourceProperties activitiDatasourceProperties;

    @Bean
    @Override
    public SpringProcessEngineConfiguration springProcessEngineConfiguration(
            DataSource dataSource, PlatformTransactionManager transactionManager, SpringAsyncExecutor springAsyncExecutor) throws Exception {
        SpringProcessEngineConfiguration config = baseSpringProcessEngineConfiguration(dataSource, transactionManager, springAsyncExecutor);
        // 手动设置数据库类型
        config.setDatabaseType(this.activitiDatasourceProperties.getDatabaseType());
        return config;
    }
}
```

同时，确保在 `application.yml` 中正确配置：

```yaml
spring:
  activiti:
    database-type: postgres
```

## 适配后的验证与最佳实践

完成配置修改后，建议进行以下验证：

1.  <strong>启动验证</strong>：启动应用，观察日志。如果看到 Activiti 成功初始化引擎，且没有数据库类型识别错误，说明驱动和类型配置正确。
2.  <strong>表结构验证</strong>：检查数据库中是否生成了 Activiti 所需的 20 多张表（如 `ACT_RE_*`, `ACT_RU_*` 等）。
3.  <strong>流程测试</strong>：部署一个简单的 BPMN 流程，发起一个流程实例，确保流程能正常流转、完成任务。

<strong>最佳实践建议</strong>：

*   <strong>使用金仓提供的驱动</strong>：虽然 Activiti 官方推荐使用 PostgreSQL 驱动，但电科金仓（原人大金仓）提供了专门针对 KingbaseES 优化的 PostgreSQL 形态驱动。这些驱动不仅兼容性好，还能更好地利用金仓数据库的性能特性。
*   <strong>关注版本兼容性</strong>：KingbaseES 已兼容至 Activiti 7。建议在使用时，参考电科金仓（原人大金仓）官方发布的兼容性清单，确认当前使用的 Activiti 版本与 KingbaseES 版本的兼容性。
*   <strong>备份配置</strong>：在修改配置前，备份原始的 `activiti.cfg.xml` 或 `application.yml` 文件。以便在出现问题时快速回滚。

## 结语

适配 Activiti 到金仓数据库，并不是一个复杂的工程。核心在于理解 Activiti 对数据库类型的识别机制，并利用 KingbaseES 对 PostgreSQL 生态的兼容性，通过简单的配置修改即可实现平滑迁移。

<strong>关键步骤总结</strong>：
1.  <strong>换驱动</strong>：使用金仓提供的 PostgreSQL 形态 JDBC 驱动。
2.  <strong>改配置</strong>：将 `databaseType` 设置为 `postgres`。
3.  <strong>验结果</strong>：检查表创建和流程运行是否正常。

通过这种方式，你可以轻松将现有的 Activiti 应用迁移到金仓数据库，享受国产数据库带来的安全、稳定与高性能优势。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
