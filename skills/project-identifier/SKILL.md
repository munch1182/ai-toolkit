---
name: project-identifier
description: 根据目录下的特征文件识别项目类型，支持嵌套项目和混合项目检测
---

## 概述

本技能指导如何根据目录中的特征文件来识别项目类型。支持检测单个项目、嵌套项目（monorepo 子项目）和混合项目（同一目录下存在多种语言）。

## 使用方式

收到"识别项目类型"请求时，按以下步骤操作：

### 第 1 步：收集特征文件

在当前工作目录（项目根目录）及一级子目录中，使用 `glob` 搜索以下特征文件：

```
**/pom.xml
**/build.gradle
**/build.gradle.kts
**/settings.gradle
**/settings.gradle.kts
**/AndroidManifest.xml
**/Cargo.toml
**/Cargo.lock
**/go.mod
**/package.json
**/tsconfig.json
**/requirements.txt
**/setup.py
**/pyproject.toml
**/Pipfile
**/CMakeLists.txt
**/Makefile
**/Gemfile
**/composer.json
**/*.csproj
**/*.sln
**/Package.swift
**/build.sbt
**/pubspec.yaml
**/rebar.config
**/mix.exs
**/stack.yaml
**/*.cabal
**/DESCRIPTION
```

### 第 2 步：按特征文件匹配项目类型

| 特征文件 | 项目类型 | 备注 |
|---------|---------|------|
| `AndroidManifest.xml` | android | 必定是 Android 项目 |
| `build.gradle(.kts)` 中含 `com.android.application` 或 `com.android.library` | android | Gradle 声明的 Android 插件 |
| `pom.xml` 或 `build.gradle` 且非 Android | java | Java 项目 |
| `build.gradle.kts` 且非 Android，或目录含 `.kt` 文件 | kotlin | Kotlin 项目 |
| `Cargo.toml` | rust | Rust 项目 |
| `go.mod` | go | Go 项目 |
| `package.json` + `.ts`/`.tsx` 文件 >50% | typescript | TypeScript 主导 |
| `package.json` + `.js` 文件为主 | javascript | JavaScript 主导 |
| `requirements.txt` / `setup.py` / `pyproject.toml` / `Pipfile` | python | Python 项目 |
| `CMakeLists.txt` + `.c`/`.cpp`/`.h` 文件 | cpp | C/C++ 项目 |
| `Gemfile` + `.rb` 文件 | ruby | Ruby 项目 |
| `composer.json` + `.php` 文件 | php | PHP 项目 |
| `*.csproj` / `*.sln` | csharp | C# 项目 |
| `Package.swift` + `.swift` 文件 | swift | Swift 项目 |
| `build.sbt` | scala | Scala 项目 |
| `pubspec.yaml` | flutter | Flutter/Dart 项目 |

### 第 3 步：嵌套项目检测

如果一级子目录中存在独立项目特征文件，将其识别为嵌套子项目：

```
示例结构：
  /project-root/
    android/              → 子项目: android
      build.gradle
      AndroidManifest.xml
    backend/              → 子项目: rust
      Cargo.toml
    frontend/             → 子项目: typescript
      package.json
```

**嵌套项目输出格式：**

```
- 根项目: [类型]（目录: /path/root）
- 子项目: [类型]（目录: /path/root/android/）
- 子项目: [类型]（目录: /path/root/backend/）
- 子项目: [类型]（目录: /path/root/frontend/）
```

### 优先原则

当同一目录下同时检测到 Android 特征（AndroidManifest.xml 或 Android 插件 gradle）和其他语言特征时：
- Android 作为主项目类型，其他语言**仅通过级联技能覆盖**，不作为独立项目重复审查。
- 例如：一个目录既有 AndroidManifest.xml 又有 Cargo.toml，只识别为 android 项目；后端 Rust 子项目若位于独立子目录，应识别为嵌套子项目。

### 第 4 步：混合项目检测

同一目录下同时存在多种语言的源文件时，标记为混合项目：

```
示例：一个目录既有 .java 又有 .kt 文件 → [java, kotlin]
示例：既有 .rs 又有 .py 文件 → [rust, python]
```

**输出格式：**

```
{类型列表}: [java, kotlin]（目录: /path/to/dir，主要类型: kotlin）
```

"主要类型"按源文件数量占比判定，占比最高的作为主要类型。

### 第 5 步：输出最终结果

将所有识别结果汇总为结构化输出：

```
## 项目识别结果

- 项目 1: rust（目录: C:/project/rust-backend/, 特征: Cargo.toml）
- 项目 2: android（目录: C:/project/android-app/, 特征: AndroidManifest.xml, build.gradle）
- 项目 3: [java, kotlin]（目录: C:/project/shared-lib/, 主要类型: kotlin, 特征: build.gradle.kts, *.java, *.kt）
```

如果未识别出任何已知项目类型，输出：

```
## 项目识别结果

未检测到已知项目类型。当前目录特征文件：
- [列出找到但未匹配的特征文件，或提示"无"]
- [列出主要文件扩展名统计]
```

### 第 6 步：生成后续审查可用技能名称

根据检测到的项目类型，生成对应的代码审查技能名称，供 `code-reviewer` 代理使用：

| 项目类型 | 对应审查技能 |
|---------|------------|
| android | `android-code-review` |
| rust | `rust-code-review` |
| java | `java-code-review` |
| kotlin | `kotlin-code-review` |
| python | `python-code-review`（暂无） |
| typescript | `typescript-code-review`（暂无） |
| javascript | `javascript-code-review`（暂无） |
| go | `go-code-review`（暂无） |
| cpp | `cpp-code-review`（暂无） |
| csharp | `csharp-code-review`（暂无） |

标记"暂无"的技能当前不可用，`code-reviewer` 代理应跳过对应项目。
