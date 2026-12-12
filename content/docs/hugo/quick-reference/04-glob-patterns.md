---
title: "Glob 模式"
weight: 4
---

# Glob 模式

查阅通配符、字符集和分隔符的 glob 模式语法与匹配规则，并附示例。

*glob 模式*（glob pattern）是用来匹配一组值的模式。它是一种一次指定多个目标的简写，便于处理数据组或配置组。

下表详列了支持的 glob 模式语法及其匹配行为。每个示例都展示了一种具体匹配类型、使用的模式，以及针对测试字符串求值时的预期布尔结果。

| 匹配类型 | Glob 模式 | 测试字符串 | 是否匹配 |
| --- | --- | --- | --- |
| 简单通配符 | `images/*.jpg` | `images/a.jpg` | 是 |
| 字面匹配 | `images/a\*.jpg` | `images/a*.jpg` | 是 |
| 单层通配符 | `images/*/a.jpg` | `images/foo/a.jpg` | 是 |
| 单层通配符 | `images/*/a.jpg` | `images/foo/bar/a.jpg` | 否 |
| 多层通配符 | `images/**/a.jpg` | `images/foo/bar/a.jpg` | 是 |
| 多层通配符 | `images/**/a.jpg` | `images/a.jpg` | 否 |
| 单个字符 | `image.???` | `image.jpg` | 是 |
| 单个字符 | `image.???` | `image.avif` | 否 |
| 分隔符排除 | `?at` | `f/at` | 否 |
| 字符列表 | `images/a.[jp]pg` | `images/a.jpg` | 是 |
| 否定列表 | `images/a.[!p]pg` | `images/a.jpg` | 是 |
| 字符范围 | `images/a-[a-c].jpg` | `images/a-b.jpg` | 是 |
| 字符范围 | `images/a-[a-c].jpg` | `images/a-z.jpg` | 否 |
| 否定范围 | `images/a-[!a-c].jpg` | `images/a-z.jpg` | 是 |
| 模式候选 | `images/*.{jpg,png}` | `images/logo.png` | 是 |
| 不匹配 | `images/*.{jpg,png}` | `images/logo.webp` | 否 |

匹配逻辑遵循以下规则：

- 标准通配符（`*`）匹配除分隔符之外的任意字符。
- 超级通配符（`**`）匹配包括分隔符在内的任意字符，但当它位于两个分隔符之间时，要求中间至少有一个字符；它不匹配零层目录。
- 单个字符（`?`）精确匹配一个字符，不含分隔符。
- 否定（`!`）在方括号内使用时，匹配列表中或范围中指定字符**之外**的任意字符。
- 字符范围（`[a-z]`）匹配指定范围内的任意单个字符。

分隔符是斜杠（`/`），但在匹配语义化版本字符串时，分隔符是点（`.`）。
