---
name: android-code-review
description: Android 专项审查：Manifest、生命周期、内存、线程、安全、Compose、协程等
cascade:
  "*.kt": "kotlin-code-review"
  "*.java": "java-code-review"
---

## 规则清单

| rule_id                  | check_condition                                                                                                           | level |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ----- |
| ANDROID-MANIFEST-001     | `<activity>/<service>/<receiver>/<provider>` 组件未显式声明 `android:exported`                                            | 危    |
| ANDROID-MANIFEST-002     | 申请了不必要的危险权限（如 `READ_CONTACTS` 但未使用）                                                                     | 中    |
| ANDROID-MANIFEST-003     | 对外暴露组件（`exported=true`）无权限保护                                                                                 | 危    |
| ANDROID-MANIFEST-004     | `allowBackup=true` 但未配置有效的备份规则文件                                                                             | 中    |
| ANDROID-MANIFEST-005     | 发布版本中 `debuggable=true`                                                                                              | 重    |
| ANDROID-MANIFEST-006     | 生产环境 `usesCleartextTraffic=true`                                                                                      | 危    |
| ANDROID-MANIFEST-007     | `targetSdkVersion < 33`                                                                                                   | 中    |
| ANDROID-MANIFEST-008     | Android 14+ 前台服务未声明 `foregroundServiceType`                                                                        | 危    |
| ANDROID-MANIFEST-009     | 无必要情况下申请 `android:largeHeap="true"`                                                                               | 中    |
| ANDROID-LIFECYCLE-001    | `onDestroy`/`onStop` 中未释放资源（如订阅、Cursor、监听器）                                                               | 危    |
| ANDROID-LIFECYCLE-002    | Fragment 中观察 LiveData 时使用了 `this` 而非 `viewLifecycleOwner`                                                        | 危    |
| ANDROID-LIFECYCLE-003    | `onSaveInstanceState` 未保存关键 UI 状态或业务数据                                                                        | 中    |
| ANDROID-LIFECYCLE-004    | 动态注册的 `BroadcastReceiver` 未在生命周期配对方法中调用 `unregisterReceiver()`                                          | 危    |
| ANDROID-LIFECYCLE-005    | Fragment 事务使用 `commit()` 而非 `commitAllowingStateLoss()`，且调用时机可能在 `onSaveInstanceState` 后                  | 危    |
| ANDROID-MEM-001          | 内部类（非静态）持有 Activity/Fragment 的隐式引用                                                                         | 危    |
| ANDROID-MEM-002          | Handler 未使用静态内部类，且 `onDestroy` 未调用 `removeCallbacksAndMessages`                                              | 危    |
| ANDROID-MEM-003          | 单例持有 Activity Context                                                                                                 | 危    |
| ANDROID-MEM-004          | WebView 未在 `onDestroy` 中调用 `destroy()`                                                                               | 危    |
| ANDROID-MEM-005          | 静态变量持有 Activity/View 引用                                                                                           | 危    |
| ANDROID-THREAD-001       | 主线程执行网络、IO、数据库操作                                                                                            | 危    |
| ANDROID-THREAD-002       | 开发版未启用 StrictMode                                                                                                   | 轻    |
| ANDROID-THREAD-003       | `BroadcastReceiver.onReceive` 中执行耗时操作                                                                              | 危    |
| ANDROID-THREAD-004       | 使用 `GlobalScope` 启动协程（除非在 Application 类或独立于生命周期的组件中且有明确注释）                                  | 中    |
| ANDROID-THREAD-005       | `Application.onCreate` 中执行网络、磁盘 I/O 或其它耗时操作                                                                | 危    |
| ANDROID-SEC-001          | WebView 启用 JavaScript 但未限制加载来源                                                                                  | 危    |
| ANDROID-SEC-002          | WebView 未调用 `setAllowFileAccess(false)`                                                                                | 中    |
| ANDROID-SEC-003          | 硬编码敏感信息：API 密钥、用户凭证、支付密钥（排除公开可共享密钥如地图公钥）                                              | 重    |
| ANDROID-SEC-004          | 明文存储敏感数据（密码、token、个人信息）                                                                                 | 重    |
| ANDROID-SEC-005          | 发布版未关闭调试日志（`Log.d`/`Log.v`）                                                                                   | 中    |
| ANDROID-SEC-006          | 未强制 HTTPS，或 SSL 证书校验缺失                                                                                         | 危    |
| ANDROID-SEC-007          | 接收外部 Intent 未校验数据                                                                                                | 危    |
| ANDROID-SEC-008          | 发送隐式 Intent 未限制包名                                                                                                | 中    |
| ANDROID-SEC-009          | 使用 `DexClassLoader` 或 `PathClassLoader` 加载外部 dex，但未校验签名或来源                                               | 重    |
| ANDROID-SEC-010          | 使用 `WebView.addJavascriptInterface` 但未将接口方法用 `@JavascriptInterface` 注解（针对 Android 4.2 以下会暴露所有方法） | 危    |
| ANDROID-SEC-011          | Android 12+ 创建 `PendingIntent` 未显式指定 `FLAG_IMMUTABLE` 或错误使用 `FLAG_MUTABLE`                                    | 危    |
| ANDROID-SEC-012          | `ContentProvider` 的 `rawQuery` 或 `update`/`delete`/`insert` 中拼接用户输入                                              | 重    |
| ANDROID-DB-001           | Room DAO 方法非 `suspend` / `LiveData` / `Flow`，且未在后台线程调用                                                       | 危    |
| ANDROID-DB-002           | Room 主键策略不合理或缺少必要索引                                                                                         | 轻    |
| ANDROID-DB-003           | 使用 `SharedPreferences` 进行大量读写或跨进程通信                                                                         | 危    |
| ANDROID-DB-004           | 敏感数据未使用加密持久化                                                                                                  | 重    |
| ANDROID-COMPOSE-001      | Composable 中包含副作用（如非重组触发的状态更新）但未包装在 `LaunchedEffect`/`DisposableEffect` 中                        | 危    |
| ANDROID-COMPOSE-002      | 不必要读取 `var` 状态导致频繁重组                                                                                         | 中    |
| ANDROID-COMPOSE-003      | 未合理使用 `remember` 缓存对象或计算结果                                                                                  | 中    |
| ANDROID-COMPOSE-004      | Compose 版本 ≥ 1.5.0 时，`StateFlow` 使用 `collectAsState()` 而非 `collectAsStateWithLifecycle()`                         | 中    |
| ANDROID-COMPOSE-005      | 列表未使用 `LazyColumn`/`LazyRow` 或未提供稳定 `key`                                                                      | 中    |
| ANDROID-COMPOSE-006      | `Modifier` 顺序错误（如 `clickable` 在 `padding` 之前）                                                                   | 轻    |
| ANDROID-COMPOSE-007      | `AndroidView` 互操作未正确处理生命周期（如未在 `onRelease` 中清理资源）                                                   | 危    |
| ANDROID-COMPOSE-008      | Composable 中直接调用耗时计算                                                                                             | 中    |
| ANDROID-DEP-001          | 未集成 LeakCanary（debugImplementation）                                                                                  | 中    |
| ANDROID-RES-001          | 布局或代码中硬编码字符串（应使用 `@string` 资源）                                                                         | 轻    |
| ANDROID-RES-002          | 可点击元素点击区域小于 48dp，或 `ImageView` 无 `contentDescription`                                                       | 轻    |
| ANDROID-RES-003          | 大图未做缩放处理（如 `BitmapFactory` 直接解码原始尺寸）                                                                   | 中    |
| ANDROID-RES-004          | Android 15+ 未适配边到边（edge-to-edge），导致布局在系统栏下方或内容被裁剪                                                | 中    |
| ANDROID-BUILD-001        | 依赖版本号硬编码在 build.gradle 中                                                                                        | 轻    |
| ANDROID-BUILD-002        | ProGuard/R8 缺少反射/序列化类的保留规则                                                                                   | 中    |
| ANDROID-LOG-001          | 业务代码中直接使用 `android.util.Log` 出现 ≥5 处，且未统一使用日志框架                                                    | 轻    |
| ANDROID-LOG-002          | 日志框架使用频繁（≥50 处），但未实现本地日志文件写入或远程上报，且未提供持久化机制                                        | 中    |
| ANDROID-LOG-003          | 日志文件无大小/保留天数限制                                                                                               | 轻    |
| ANDROID-LOG-004          | 未集成崩溃日志收集                                                                                                        | 轻    |
| ANDROID-NET-001          | 未使用成熟网络库，直接使用 `HttpURLConnection` 或原始 `Socket`                                                            | 中    |
| ANDROID-NET-002          | 缺少必要拦截器（日志、认证、超时）                                                                                        | 轻    |
| ANDROID-NET-003          | API Base URL 硬编码                                                                                                       | 中    |
| ANDROID-NET-004          | 无统一错误处理和重试策略                                                                                                  | 轻    |
| ANDROID-HILT-001         | `@HiltAndroidApp` 未正确标注 Application                                                                                  | 重    |
| ANDROID-HILT-002         | `@Singleton` 作用域持有 Activity/Fragment 引用                                                                            | 危    |
| ANDROID-HILT-003         | `@Module` + `@InstallIn` 作用域不匹配                                                                                     | 中    |
| ANDROID-HILT-004         | `@Provides` 手动构造可以用 `@Binds` 替代的对象                                                                            | 轻    |
| ANDROID-HILT-005         | 存在循环依赖                                                                                                              | 危    |
| ANDROID-HILT-006         | 业务代码中依赖链深度 ≥3（如 A→B→C），且未使用 DI 框架或清晰的 Service Locator                                             | 中    |
| ANDROID-ARCH-001         | 跨页面共享数据或复杂状态管理（多个数据源、需保留的用户输入）但未使用 `ViewModel`                                          | 轻    |
| ANDROID-ARCH-002         | UI 层包含业务逻辑                                                                                                         | 中    |
| ANDROID-ARCH-003         | 存在多种数据源（本地/远程/缓存）或数据转换逻辑但无 `Repository` 层抽象                                                    | 中    |
| ANDROID-ARCH-004         | 数据流向反向依赖（如 `DataSource` 直接调用 `ViewModel`）                                                                  | 危    |
| ANDROID-ARCH-005         | `ViewModel` 通过构造函数直接传递参数（如 `MyViewModel(userId)`），未使用 `SavedStateHandle`                               | 危    |
| ANDROID-PRIVACY-001      | `targetSdkVersion >= 33` 且应用包含通知发送逻辑，但未在 Manifest 中声明 `POST_NOTIFICATIONS` 权限                         | 危    |
| ANDROID-PRIVACY-002      | 申请 `POST_NOTIFICATIONS` 权限前未调用 `shouldShowRequestPermissionRationale` 解释用途                                    | 中    |
| ANDROID-BATTERY-001      | 使用 `PowerManager.WakeLock` 但未在 `finally` 或超时后释放                                                                | 危    |
| ANDROID-BATTERY-002      | 使用 `AlarmManager` 设置精确闹钟（`setExact`/`setAlarmClock`）用于非用户可见任务                                          | 中    |
| ANDROID-BATTERY-003      | `JobScheduler` 或 `WorkManager` 执行频繁后台任务未设置网络/充电约束                                                       | 轻    |
| ANDROID-PERF-001         | 布局嵌套层级 ≥10 层，或使用多层 `LinearLayout` 替代 `ConstraintLayout`/`RelativeLayout`                                   | 中    |
| ANDROID-PERF-002         | 在 `onDraw` 或 `dispatchDraw` 中创建新对象（如 `Paint`、`Path`）                                                          | 中    |
| ANDROID-PERF-003         | 列表 `Adapter` 的 `getView`/`onBindViewHolder` 中包含耗时操作（数据库、IO、Bitmap 解码）                                  | 危    |
| ANDROID-PERM-001         | 危险权限被永久拒绝后，应用未引导用户到设置页手动授权                                                                      | 中    |
| ANDROID-PERM-002         | 首次请求多个危险权限未分组解释                                                                                            | 轻    |
| ANDROID-SERIAL-001       | 自定义类实现 `Parcelable` 但 `describeContents` 或 `writeToParcel` 遗漏字段                                               | 危    |
| ANDROID-SERIAL-002       | 通过 Intent 或 Bundle 传递对象 >1MB                                                                                       | 中    |
| ANDROID-TEST-001         | 核心业务模块（ViewModel/Repository）无单元测试覆盖                                                                        | 轻    |
| ANDROID-TEST-002         | 发布版 build 中遗留 `android:testOnly="true"` 的 Activity                                                                 | 中    |
| ANDROID-RESOURCE-001     | `MediaPlayer`/`ExoPlayer` 未在销毁时调用 `release()`                                                                      | 危    |
| ANDROID-RESOURCE-002     | `Camera` 未在适当生命周期释放                                                                                             | 危    |
| ANDROID-RESOURCE-003     | `SensorManager` 注册 `SensorEventListener` 后未调用 `unregisterListener`                                                  | 危    |
| ANDROID-RESOURCE-004     | `TypedArray`（自定义 View 中 `obtainStyledAttributes`）未调用 `recycle()`                                                 | 中    |
| ANDROID-RESOURCE-005     | `HandlerThread` 或 `IntentService` 未及时调用 `quit()` / `looper.quit()`                                                  | 危    |
| ANDROID-COROUTINE-001    | `Flow.collect` 未在 `repeatOnLifecycle` 中收集，或 `flowOn` 错误导致上游在错误调度器执行                                  | 中    |
| ANDROID-NOTIFICATION-001 | Android 8.0+ 未创建 `NotificationChannel` 直接发送通知                                                                    | 危    |
| ANDROID-NOTIFICATION-002 | 通知使用的 `PendingIntent` 在 Android 12+ 未指定可变性标志                                                                | 危    |
| ANDROID-NOTIFICATION-003 | `targetSdkVersion >= 31` 且通知包含自定义视图时未使用 `setCustomContentView` 等兼容 API                                   | 中    |
| ANDROID-BACKGROUND-001   | `WorkManager` 任务未设置合理约束（网络、充电、存储）                                                                      | 中    |
| ANDROID-BACKGROUND-002   | 紧急任务未使用 `setExpedited()`                                                                                           | 危    |
| ANDROID-BACKGROUND-003   | 未指定 `ExistingWorkPolicy` 或策略错误导致任务重复或冲突                                                                  | 中    |
| ANDROID-BACKGROUND-004   | `Worker` 中未处理 `Result.success()`/`retry()`/`failure()`，或未设置重试退避策略                                          | 中    |
| ANDROID-COMPAT-001       | `targetSdkVersion >= 23` 但危险权限（如 `CAMERA`、`LOCATION`）未在运行时动态请求                                          | 危    |
| ANDROID-COMPAT-002       | 直接调用高版本 API 未做版本判断                                                                                           | 危    |
| ANDROID-COMPAT-003       | `minSdkVersion < 24` 但使用了 `java.time` API                                                                             | 中    |
| ANDROID-COMPAT-004       | Android 10+（`targetSdkVersion >= 29`）未适配分区存储，直接使用 `Environment.getExternalStorageDirectory()`               | 危    |
| ANDROID-COMPAT-005       | Android 10+ 访问照片/视频/音频时未使用 `MediaStore` API 或未请求 `READ_EXTERNAL_STORAGE`                                  | 中    |
| ANDROID-COMPAT-006       | 后台启动 Activity 未针对 Android 10+ 适配                                                                                 | 中    |
| ANDROID-COMPAT-007       | `NotificationChannel` 创建代码未用版本判断包裹                                                                            | 危    |
| ANDROID-COMPAT-008       | 前台服务未针对 Android 8.0+ 调用 `startForegroundService()` 并随后调用 `startForeground`                                  | 危    |
| ANDROID-COMPAT-009       | 蓝牙扫描在 Android 12+ 未声明 `BLUETOOTH_SCAN` 等新权限，或未做版本判断使用旧权限                                         | 危    |
| ANDROID-COMPAT-010       | WiFi 相关操作在 Android 10+ 未声明 `ACCESS_FINE_LOCATION` 或未适配新的 `NEARBY_WIFI_DEVICES` 权限                         | 中    |
