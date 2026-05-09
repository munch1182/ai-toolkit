---
name: kotlin-code-review
description: Kotlin 惯用法、空安全、协程、扩展、命名、注释等语言特性和风格化审查
---

## 规则清单

| rule_id          | check_condition                                                             | level |
| ---------------- | --------------------------------------------------------------------------- | ----- |
| KOTLIN-NAME-001  | 类/接口/对象/枚举名称不符合 PascalCase                                      | 轻    |
| KOTLIN-NAME-002  | 函数/属性/变量名不符合 camelCase                                            | 轻    |
| KOTLIN-NAME-003  | 常量（`const val` 或 Companion 中 `val`）名称未全大写加下划线               | 轻    |
| KOTLIN-NAME-004  | 变量名是单字母（非临时循环变量）或拼音                                      | 轻    |
| KOTLIN-IDIOM-001 | 使用 `if (x != null) { x.foo() }` 而不用安全调用 `?.` 或 Elvis `?:`         | 轻    |
| KOTLIN-IDIOM-002 | 使用非空断言 `!!` 但无注释说明非空理由                                      | 危    |
| KOTLIN-IDIOM-003 | 作用域函数（`let`、`run`、`with`、`apply`、`also`）嵌套超过 2 层            | 中    |
| KOTLIN-IDIOM-004 | `data class` 包含业务逻辑，或依赖 `copy()` 破坏不可变性                     | 中    |
| KOTLIN-IDIOM-005 | `sealed class/interface` 的 `when` 分支中存在 `else` 子句                   | 轻    |
| KOTLIN-IDIOM-006 | `object` 单例内部持有可变状态（`var`）                                      | 危    |
| KOTLIN-IDIOM-007 | `companion object` 用于放置过多工具函数或逻辑（杂物堆）                     | 轻    |
| KOTLIN-FUNC-001  | 简单函数体（单表达式）未使用 `=` 简写                                       | 轻    |
| KOTLIN-FUNC-002  | 使用重载函数实现可选参数，而非默认参数                                      | 轻    |
| KOTLIN-FUNC-003  | 扩展函数与成员函数同名签名，调用时产生歧义                                  | 中    |
| KOTLIN-FUNC-004  | 为 `String`、`Int` 等基础类型定义无实际意义的扩展函数                       | 轻    |
| KOTLIN-FUNC-005  | lambda 中直接 `return`（非标签返回）导致非局部返回                          | 中    |
| KOTLIN-CORO-001  | 使用 `GlobalScope.launch` 或 `GlobalScope.async`                            | 危    |
| KOTLIN-CORO-002  | `Deferred` 实例创建后未调用 `await()` 处理结果                              | 危    |
| KOTLIN-CORO-003  | 使用错误的调度器（如在主线程执行 IO 操作，或在 IO 线程做 CPU 密集计算）     | 中    |
| KOTLIN-CORO-004  | 多个子协程可能抛出异常时未使用 `supervisorScope`                            | 中    |
| KOTLIN-CORO-005  | 为非根协程设置 `CoroutineExceptionHandler`                                  | 中    |
| KOTLIN-CORO-006  | 在 `flow {}` 构建器内部使用 `withContext(Dispatcher.IO)` 切换上下文         | 中    |
| KOTLIN-CORO-007  | 错误选择 `StateFlow` 与 `SharedFlow`（如需要多接收者但用了 StateFlow）      | 中    |
| KOTLIN-COLL-001  | 手动实现 `for` 循环，而可以用 `map`、`filter`、`forEach` 等函数式操作       | 轻    |
| KOTLIN-COLL-002  | 集合链式操作（超过 2 步）未使用 `asSequence()`                              | 轻    |
| KOTLIN-COLL-003  | 对外公开 API 返回或接受 `MutableList` 等可变集合类型                        | 中    |
| KOTLIN-PROP-001  | 使用 `lateinit` 而属性可以在构造时注入                                      | 轻    |
| KOTLIN-PROP-002  | 使用 `by lazy` 但未指定线程安全模式（默认 SYNCHRONIZED）                    | 轻    |
| KOTLIN-PROP-003  | 滥用 `observable` / `vetoable` 委托执行副作用                               | 中    |
| KOTLIN-ANNO-001  | 为 Java 互操作编写的 Kotlin 代码未添加 `@JvmStatic` 或 `@JvmOverloads`      | 轻    |
| KOTLIN-ANNO-002  | 函数上添加不必要的 `@Throws`，未被 Java 调用或无需声明                      | 轻    |
| KOTLIN-DEP-001   | 项目依赖中声明但从未使用的库                                                | 轻    |
| KOTLIN-DEP-002   | 同一依赖出现多个不同版本                                                    | 中    |
| KOTLIN-FILE-001  | 使用通配符导入（`import com.example.*`）                                    | 轻    |
| KOTLIN-FILE-002  | 单个 Kotlin 文件超过 400 行，或单个函数超过 30 行                           | 中    |
| KOTLIN-CONST-001 | 代码中存在硬编码的数字、字符串（魔法值）                                    | 轻    |
| KOTLIN-CONST-002 | Android 布局或资源引用硬编码字符串（如 `"hello"` 而非 `R.string.hello`）    | 轻    |
| KOTLIN-DOC-001   | 公开函数（`public` / `internal`）缺少 KDoc 注释                             | 中    |
| KOTLIN-DOC-002   | KDoc 中未使用 `@throws` 说明可能抛出的异常                                  | 中    |
| KOTLIN-DOC-003   | KDoc 未描述函数的前置条件（如参数非空、取值范围）                           | 中    |
| KOTLIN-DOC-004   | 方法名过于简短（如 `f`、`doIt`）、宽泛（`process`、`handle`）或未说明副作用 | 轻    |
