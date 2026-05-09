---
name: gitignore-filter
description: 读取 .gitignore 规则并过滤文件列表，支持简单通配符匹配和内置默认排除规则
---

## 概述

本技能指导如何读取、解析 `.gitignore` 文件，并用其规则过滤待审查的文件列表。采用简单匹配策略。

## 使用方式

将本技能加载后，按以下步骤操作：

### 第 1 步：定位 .gitignore

1. 使用 `git rev-parse --show-toplevel` 获取 git 仓库根目录（如果在 git 仓库中）。
2. 读取根目录的 `.gitignore` 文件。
3. 如果审查特定子目录，也读取子目录中的 `.gitignore`。

### 第 2 步：解析规则

逐行解析 `.gitignore`：

- 跳过空行。
- 跳过以 `#` 开头的注释行。
- 去掉每行尾部的空白字符。
- 取反规则（以 `!` 开头）本技能忽略，不做处理。

### 第 3 步：追加内置默认排除

将以下规则始终追加到排除列表中：

```
.git/
node_modules/
dist/
build/
target/
.next/
__pycache__/
*.pyc
.class
.DS_Store
*.min.js
*.min.css
vendor/
.venv/
venv/
.conda/
coverage/
.nyc_output/
*.log
*.lock
package-lock.json
yarn.lock
pnpm-lock.yaml
Cargo.lock
*.exe
*.dll
*.so
*.dylib
*.wasm
*.o
*.obj
*.pyo
*.pyd
*.class
*.jar
*.war
*.aar
*.apk
*.dex
.code/
```

### 第 4 步：过滤文件列表

对每个待审查文件，逐一检查是否命中任意排除规则。

**匹配规则（简单匹配）：**

| Pattern | 匹配效果 |
|---------|---------|
| `*.log` | 任意深度下所有 `.log` 文件 |
| `logs/` | 目录 `logs/` 及其所有内容 |
| `build/` | 目录 `build/` 及其所有内容 |
| `temp` | 任意深度下名为 `temp` 的文件或目录 |
| `src/*.js` | 仅 `src/` 下的一级 `.js` 文件 |
| `**/test/**` | 任意 `test/` 目录下的所有内容 |
| `.env` | 任意深度下名为 `.env` 的文件 |

**通配符规则：**
- `*` — 匹配除 `/` 以外的任意字符
- `**` — 匹配包含 `/` 在内的任意字符
- `?` — 匹配除 `/` 以外的单个字符
- 以 `/` 结尾的 pattern 仅匹配目录
- 路径分隔符统一使用 `/`

**校验逻辑（伪代码）：**

```
function isExcluded(filePath, patterns):
    for each pattern in patterns:
        if matchPattern(filePath, pattern):
            return true, pattern
    return false, null

function matchPattern(filePath, pattern):
    dirPattern = pattern 以 "/" 结尾
    normPattern = pattern 去尾部 "/"
    将 normPattern 按 "/" 分割成段
    fileSegments = filePath 按 "/" 分割
    逐段匹配（处理 *, **, ?）
    if dirPattern:
        只要 filePath 以 pattern 对应路径开头就算命中
    else:
        必须完整路径匹配
```

### 第 5 步：输出排除信息

在最终报告中标明：
- 被排除文件的数量
- 每个被排除文件的路径及其命中的规则
