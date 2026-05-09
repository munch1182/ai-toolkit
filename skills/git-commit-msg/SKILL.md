---
name: git-commit-msg
description: 自动生成约定式提交消息，支持 conventional/simple/detailed 风格，中英文输出
---

## 功能
- 自动执行 `git diff --staged` 获取暂存区变更，若空则用 `git diff HEAD`。
- 用户说“重新生成最后一次提交消息”时，用 `git diff HEAD~1..HEAD`。
- 生成的消息需要进行提交, 重新生成要使用`--amend`提交。

## 参数（可选）
- `style`: `conventional` | `simple` | `detailed`
- `language`: `zh`(中文 默认) | `en`(英文)
- `scope`: 手动指定范围，如 `auth`
- `issue`: 关联编号，如 `#123`

## 规则
- 标题≤72字符，祈使语气，首字母小写。
- 生成的类型尽可能简洁，并尽可能有归纳性。
- 识别变动类型：feat/fix/docs/style/refactor/test/chore 等。
- 包含破坏性变更或 issue 时自动加脚注。
- 无变更时提示“无变更”；避免写入敏感信息。
- body格式：`- [type]: description`。
- 如果git命令执行失败，则提示“执行失败”并结束。

## 使用
在 Git 仓库目录下直接说：“生成commit消息” 或 “重新生成最后一次提交消息”，可追加风格/语言要求。