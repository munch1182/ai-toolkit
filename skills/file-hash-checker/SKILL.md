---
name: file-hash-checker
description: 计算文件列表的 SHA256 哈希，返回 { 相对路径: 哈希 } 映射
---

## 用法

- 接收一个 JSON 数组（文件绝对路径列表），输出一个 JSON 对象（键为相对于项目根目录的路径，值为十六进制 SHA256 哈希）。
- 若文件读取失败，对应值设为空字符串或跳过（保证输出结构完整）。

### 内嵌实现（Node.js）

```javascript
const fs = require('fs');
const crypto = require('crypto');
const path = require('path');

function sha256(filePath) {
  return crypto.createHash('sha256').update(fs.readFileSync(filePath)).digest('hex');
}

const root = process.cwd();
// 输入：通过命令行第一个参数或标准输入
let input;
if (process.argv[2]) {
  input = JSON.parse(process.argv[2]);
} else {
  input = JSON.parse(fs.readFileSync('/dev/stdin', 'utf8'));
}

const result = {};
input.forEach(absPath => {
  const rel = path.relative(root, absPath).replace(/\\/g, '/');
  try {
    result[rel] = sha256(absPath);
  } catch (e) {
    // 读取失败时跳过或标记为空
    result[rel] = '';
  }
});
console.log(JSON.stringify(result));
return result;
```

### 调用方式

1. 主流程判断 `.skills/file-hash-checker.skill.md` 存在且含有效代码块。
2. 将内嵌的 Node.js 代码提取并写入 `.code/hash-checker.js`。
3. 构建当前待审查文件的绝对路径 JSON 数组，通过命令行参数传入：
```bash
  node .code/hash-checker.js '["/abs/path/a.kt","/abs/path/b.java"]'
```
4. 脚本输出一个 JSON 对象：{ "src/a.kt": "abc123...", "src/b.java": "def456..." }。
5. 删除 `.code/hash-checker.js`文件。