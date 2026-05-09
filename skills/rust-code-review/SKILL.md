---
name: rust-code-review
description: Rust 项目专项代码审查技能，覆盖 unsafe、错误处理、并发、性能、依赖等
---

## 规则表

| rule_id             | check_condition                                                    | level |
| ------------------- | ------------------------------------------------------------------ | ----- |
| RUST-UNSAFE-001     | 存在可安全替代的 unsafe 块                                         | 中    |
| RUST-UNSAFE-002     | FFI 调用中 C 字符串/内存所有权未使用 CStr/CString 或手动 drop 处理 | 重    |
| RUST-UNSAFE-003     | 裸指针解引用前无 `// SAFETY:` 注释说明                             | 危    |
| RUST-UNSAFE-004     | 读取 `MaybeUninit` 未调用 `assume_init()` 或未确保初始化           | 重    |
| RUST-UNSAFE-005     | unsafe trait/impl 未用文档说明调用者需满足的安全条件               | 危    |
| RUST-ERR-001        | 生产路径使用 `unwrap()` / `expect()` 且消息无意义                  | 危    |
| RUST-ERR-002        | 自定义 Error 类型未实现 `std::error::Error` / `Display` / `Debug`  | 中    |
| RUST-ERR-003        | 库代码 `pub` 函数返回下游依赖的错误类型                            | 中    |
| RUST-ERR-004        | `#[must_use]` 类型（如 `Result`）返回值被忽略                      | 中    |
| RUST-ERR-005        | `match` 未覆盖 `Option`/`Result` 所有分支                          | 中    |
| RUST-OWNER-001      | 热路径中可通过引用传递却调用 `clone()`                             | 中    |
| RUST-OWNER-002      | 非必要使用 `&'static` 导致数据无法释放                             | 中    |
| RUST-OWNER-003      | 局部变量的引用或指针通过返回/通道逃逸出作用域                      | 危    |
| RUST-OWNER-004      | `Rc`/`Arc` 之间非弱引用造成循环链                                  | 危    |
| RUST-OWNER-005      | 单线程场景使用 `Arc` 而非 `Rc`                                     | 轻    |
| RUST-OWNER-006      | 多个 `Arc<Mutex<T>>` 获取锁的顺序不一致                            | 重    |
| RUST-OWNER-007      | `RefCell::borrow_mut()` 存在运行时重复借用可能                     | 危    |
| RUST-CONCUR-001     | 自定义类型不安全实现 `Send`/`Sync`                                 | 重    |
| RUST-CONCUR-002     | 异步函数内调用 `std::thread::sleep` 或阻塞 I/O                     | 危    |
| RUST-CONCUR-003     | 异步上下文使用同步 `Mutex`（`std::sync::Mutex`）                   | 危    |
| RUST-CONCUR-004     | CPU 密集任务直接运行在异步任务上                                   | 中    |
| RUST-CONCUR-005     | `channel` 发送端未设置有界容量且无背压机制                         | 中    |
| RUST-CONCUR-006     | `JoinHandle` 未 `.await` 或丢弃，任务被静默终止                    | 中    |
| RUST-PERF-001       | `Vec` 在循环中反复 push 却无预分配                                 | 轻    |
| RUST-PERF-002       | 循环内重复调用 `to_string()` / `format!()`                         | 中    |
| RUST-PERF-003       | 函数参数用 `String` 而内部只需 `&str`                              | 轻    |
| RUST-PERF-004       | 手动 `for` 循环替代迭代器组合器（如 `map`/`filter`/`fold`）        | 轻    |
| RUST-PERF-005       | 过多 `dyn Trait` 或泛型单态化膨胀                                  | 中    |
| RUST-PERF-006       | 深度递归或大型栈变量未使用 `Box`                                   | 危    |
| RUST-API-001        | 公共 API 项缺少 Rustdoc                                            | 中    |
| RUST-API-002        | `pub` 函数参数使用具体类型而非泛型约束                             | 中    |
| RUST-API-003        | trait 职责过多 / 关联类型滥用                                      | 中    |
| RUST-API-004        | 单文件超 500 行 / `mod.rs` pub use 暴露内部模块                    | 中    |
| RUST-API-005        | doctest 无可编译运行的示例                                         | 轻    |
| RUST-DEP-001        | `Cargo.toml` 中声明了未使用的 crate                                | 轻    |
| RUST-DEP-002        | `Cargo.lock` 中同名 crate 存在多个 semver 不兼容版本               | 中    |
| RUST-DEP-003        | 声明了未被使用的 feature flag                                      | 轻    |
| RUST-DEP-004        | 未使用 `default-features = false` 引入不必要的传递依赖             | 轻    |
| RUST-PROFILE-001    | `[profile.release]` 缺少 lto/opt-level 等优化                      | 轻    |
| RUST-PROFILE-002    | `#[allow(clippy::*)` 或 `#[allow(warnings)]` 全 crate 关闭 lint    | 中    |
| RUST-MACRO_TEST-001 | 简单的函数逻辑被 `macro_rules!` 替代                               | 轻    |
| RUST-MACRO_TEST-002 | 不必要的 proc macro 增加编译时间                                   | 中    |
| RUST-MACRO_TEST-003 | 核心业务逻辑缺少单元测试或集成测试                                 | 中    |

## 输出

主 agent 调用时返回 JSON 数组，每个问题包含 `rule_id`, `file`, `line`, `level`。未发现问题时返回空数组。
