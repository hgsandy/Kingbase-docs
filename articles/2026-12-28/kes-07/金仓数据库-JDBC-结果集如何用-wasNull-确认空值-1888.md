# 金仓数据库 JDBC 结果集如何用 wasNull 确认空值

金仓数据库（KingbaseES）本例用 JDBC 结果集验证空值。第二行读取文本返回 null，随即调用 wasNull 得到真，确认该列为空。此时已经取到一行，不能据此判断结果集已读完。

## KingbaseES V9R2C16 · Oracle 兼容模式

getXXX 方法读取结果集中当前行或列的值。

在生成结果集之后，用户还可以获取结果集的元数据（MetaData），即对结果集中各列的描述信息。

结果集并发类型为 CONCUR_UPDATABLE 时，对结果集的更新同时作用于数据源。

JDBC 用 CONCUR_READ_ONLY 和 CONCUR_UPDATABLE 区分只读与可更新结果集。

## 机制与前提

本例通过对比不同列值的读取行为，揭示区分空值与行尾的关键机制。当获取特定列数据后，若返回空引用，需立即调用辅助方法确认是否为数据库层面的空值。这一操作能有效避免将物理上的行结束误判为逻辑上的空字段，从而在工程实践中准确识别数据状态，防止因状态混淆导致的业务逻辑错误。

前提条件中事务隔离级别与保存点设置直接影响推理的可靠性。本例在写入中间设置保存点，使得后续回滚操作仅撤销部分变更。这种设计允许在不完全重置连接的情况下，验证特定语句对数据可见性的影响。通过控制事务边界，可以清晰界定哪些数据变更对当前查询可见，从而确保空值判断基于正确的数据快照，排除未提交或已回滚数据的干扰。

需要隔离的变量主要包括结果集并发类型与底层驱动实现细节。本例采用只读模式执行查询，确保读取操作不会引发意外的更新冲突或锁竞争。同时，忽略不同数据库版本在元数据返回上的细微差异，聚焦于标准接口行为。通过固定连接参数与语句类型，排除外部因素对空值检测逻辑的干扰，使分析结果仅反映当前实验设定的输入映射与事务控制效果，保证结论的针对性。

排错时假设空值判断失败源于状态未重置，需通过重复读取与校验来检验。若连续读取同一列，第二次调用可能返回非空或引发异常，这提示需关注结果集指针位置。本例通过顺序读取不同行，验证了每次获取后状态的正确性。通过观察辅助方法的返回值变化，可以推断驱动是否正确维护了空值标志位，进而调整代码以增强对异常数据输入的鲁棒性，确保工程实现的稳定性。

## 隔离开发库示例

仅在隔离开发库使用脱敏数据和一次性账号，按示例中的环境变量注入连接参数，实验结束后由环境管理员清理测试对象。

```java
import java.sql.*;
public class Main {
 public static void main(String[] args) throws Exception {
  try(Connection c=DriverManager.getConnection(System.getenv("KES_URL"),
          System.getenv("KES_USER"),System.getenv("KES_PASSWORD"));
      Statement s=c.createStatement()){
   c.setAutoCommit(false);
   s.execute("create table payload(id int primary key, txt varchar(50))");
   c.commit();
   try(PreparedStatement p=c.prepareStatement("insert into payload values (?,?)")){
    p.setInt(1,1);p.setString(2,"O'Reilly");
    System.out.println("first "+p.executeUpdate());
    Savepoint sp=c.setSavepoint();
    p.setInt(1,2);p.setNull(2,Types.VARCHAR);
    System.out.println("second "+p.executeUpdate());
    try(ResultSet r=s.executeQuery("select txt from payload order by id")){
     if(!r.next()) throw new SQLException();
     System.out.println("literal "+r.getString(1));
     if(!r.next()) throw new SQLException();
     String v=r.getString(1);
     System.out.println("null "+(v==null)+" "+r.wasNull()+" "+r.next());
    }
    c.rollback(sp);
    c.commit();
    try(ResultSet r=s.executeQuery("select count(*),min(id) from payload")){
     r.next();System.out.println("kept "+r.getInt(1)+" "+r.getInt(2));
    }
   }
  }
 }
}
```

## 示例的核验基准

本次 JDBC 实验复用同一 PreparedStatement 写入两行，分别绑定带单引号的文本和 SQL 空值，两次更新计数都是 1。

按主键回读时第一行文本为 O'Reilly，第二行的 getString 结果为 null，紧接着调用 wasNull 得到 true。

本次保存点设在两次写入之间，回滚到该位置并提交后，只剩主键为 1 的一行。

## 结果解读

本例中读取第二行文本字段返回空引用，需立即调用空值标记方法确认该列确实为空而非未读取。若忽略此步骤，可能将空值误判为数据缺失或程序异常，导致业务逻辑错误。通过对比第一行正常文本与第二行空值，可明确区分有效数据与数据库空值，避免后续处理时因空指针引发运行时错误，确保数据解析的准确性。

实验显示获取空值后再次尝试移动光标返回假，证明当前行已被消费且无后续记录。若未先验证空值状态，可能误以为结果集已耗尽而提前终止遍历，遗漏潜在数据。通过先读值再查空值标记，能准确判断当前列内容，同时利用光标移动结果确认行边界，防止因混淆列空值与行结束状态而导致的数据截断或重复处理问题。

保存点设置在两次写入之间，回滚后仅保留第一行，验证了事务边界对数据可见性的控制。若未正确设置保存点，回滚操作可能影响非预期数据，导致数据一致性破坏。通过对比回滚前后的计数与主键值，可确认保存点有效隔离了部分更新，确保事务回滚仅作用于指定范围，维持数据库状态的完整性，避免脏数据残留或逻辑冲突。

本实验通过具体读数验证了空值检测与事务控制的逻辑联系。若未结合光标移动结果，可能误判数据完整性；若未利用保存点，可能无法精确控制回滚范围。通过逐项核对读取值、空值标记及回滚后计数，可构建可靠的数据验证流程，确保在复杂事务场景下，既能准确识别空值，又能精准管理数据变更边界，提升系统健壮性。

## 边界与排错

本例中需区分列值为空与结果集耗尽两种情形。假设读取返回空，先核查 wasNull 状态以确认是否为数据库空值而非遍历结束。若未调用该方法，可能误判为无后续数据。通过对比两次读取后的布尔返回值，可验证当前行是否有效。此步骤旨在排除因迭代器越界导致的误读，确保逻辑分支正确。

针对保存点回滚后的数据一致性，假设事务边界处理不当会导致残留记录。复查时先检查提交前的计数，再比对回滚后的最小主键。若计数与预期不符，则需排查自动提交设置。通过观察 kept 输出的一行一列，可推断回滚操作成功截断了后续插入。此过程用于验证事务隔离级别对局部更新的影响范围。

在排查空值判断逻辑时，假设 getString 返回空字符串而非空对象。此时需重点审查 wasNull 的调用时机，确保其在读取后立即执行。若先检查下一行存在性，可能掩盖当前列的空值属性。通过对比 literal 与 null 的输出差异，可确认字符串解析器未将空值转为空串。此检验方法有助于识别驱动程序的类型转换行为。

停止判断的条件是当所有证据指向单一解释且无矛盾时。若 wasNull 为真且下一行返回假，则确认为有效空值行。若出现其他异常，需重新审视连接状态与参数绑定。本例通过逐步排除非空值干扰，锁定故障根源。最终结论依赖于对元数据与业务逻辑的双重校验，确保诊断过程严谨且可复现。

## 官方参考资料

[KingbaseES V9R2C16 JDBC 编程接口](https://docs.kingbase.com.cn/cn/KES-V9R2C16/application/client_interface/Java/Jdbc/)

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
