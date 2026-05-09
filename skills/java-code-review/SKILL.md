---
name: java-code-review
description: Java 风格与正确性审查
---

## 规则清单

| rule_id          | check_condition                                         | level |
| ---------------- | ------------------------------------------------------- | ----- |
| JAVA-NAME-001    | 类/接口/枚举/注解名称不符合 PascalCase                  | 轻    |
| JAVA-NAME-002    | 方法名不符合 camelCase                                  | 轻    |
| JAVA-NAME-003    | 常量名不符合 UPPER_SNAKE_CASE                           | 轻    |
| JAVA-NAME-004    | 包名包含大写字母或下划线                                | 轻    |
| JAVA-NAME-005    | 布尔返回值方法缺少 is/has/can/should 前缀               | 轻    |
| JAVA-NAME-006    | 变量名是单字母（非循环变量）或拼音                      | 轻    |
| JAVA-STRUCT-001  | 大括号未按 K&R 风格放置（左大括号不换行）               | 轻    |
| JAVA-STRUCT-002  | 缩进不是 4 个空格                                       | 轻    |
| JAVA-STRUCT-003  | 使用通配符 import（如 `import java.util.*`）            | 轻    |
| JAVA-STRUCT-004  | 单个文件 >500 行 或 单个方法 >40 行                     | 中    |
| JAVA-STRUCT-005  | 方法参数数量 >4 个                                      | 中    |
| JAVA-STRUCT-006  | if/for/while 嵌套层级 >3 层                             | 中    |
| JAVA-ACCESS-001  | 实例字段不是 private                                    | 中    |
| JAVA-ACCESS-002  | 类/方法/字段未使用最严格的访问修饰符                    | 轻    |
| JAVA-ACCESS-003  | 不应被继承的类未声明 final                              | 轻    |
| JAVA-ACCESS-004  | 接口方法过多，职责不单一（胖接口）                      | 中    |
| JAVA-EX-001      | 存在空 catch 块                                         | 危    |
| JAVA-EX-002      | catch 了泛化的 `Exception`                              | 中    |
| JAVA-EX-003      | catch 块仅调用 `e.printStackTrace()`                    | 中    |
| JAVA-EX-004      | 资源（Stream、Connection 等）未使用 try-with-resources  | 危    |
| JAVA-EX-005      | Connection/Stream/Reader 显式 close() 存在风险          | 危    |
| JAVA-NULL-001    | 公开方法参数或返回值缺少 `@Nullable` / `@NonNull` 注解  | 轻    |
| JAVA-NULL-002    | 方法返回 `null` 而非 `Optional<T>`                      | 中    |
| JAVA-NULL-003    | 直接调用 `Optional.get()` 而未先 `isPresent()`          | 危    |
| JAVA-NULL-004    | `equals()` 方法未处理参数为 null 的情况                 | 中    |
| JAVA-COLL-001    | 使用了裸类型（如 `List` 而非 `List<String>`）           | 中    |
| JAVA-COLL-002    | 未使用钻石操作符（`new ArrayList<>()`）                 | 轻    |
| JAVA-COLL-003    | 集合类型选择不合理（如频繁随机访问用 LinkedList）       | 中    |
| JAVA-COLL-004    | 使用了 `Stream.parallel()` 而未评估性能开销             | 轻    |
| JAVA-PATTERN-001 | 重写 `equals()` 但未重写 `hashCode()`                   | 危    |
| JAVA-PATTERN-002 | 循环中使用 `+` 拼接字符串                               | 中    |
| JAVA-PATTERN-003 | 使用 `new BigDecimal(double)` 构造                      | 中    |
| JAVA-PATTERN-004 | 代码中存在魔法数值/字符串                               | 轻    |
| JAVA-PATTERN-005 | 单例实现非线程安全或未用双重检查锁+volatile             | 危    |
| JAVA-DEP-001     | 声明了未使用的依赖（import 或 Maven/Gradle scope 不当） | 轻    |
| JAVA-DEP-002     | 同一依赖存在多个版本（依赖冲突）                        | 中    |
| JAVA-DOC-001     | public API（类、public 方法）缺少 JavaDoc 注释          | 中    |
| JAVA-DOC-002     | TODO/FIXME 注释未关联 issue 或负责人                    | 轻    |
| JAVA-DOC-003     | 存在被注释掉的代码块                                    | 轻    |
| JAVA-DOC-004     | `@Deprecated` 注解未提供替代方案                        | 中    |
