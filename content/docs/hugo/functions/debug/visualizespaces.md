---
title: "debug.VisualizeSpaces"
weight: 3
---

# debug.VisualizeSpaces

把字符串中的空格与其他空白字符替换为可见占位符。

语法
:   debug.VisualizeSpaces STRING

返回值
:   string

## 用法

`debug.VisualizeSpaces` 函数把给定字符串中的空格与其他空白字符替换为可见占位符，用来排查字符串中意料之外的空白。

函数会替换下列字符：

| 字符 | 占位符 |
| --- | --- |
| 空格 | `[SPACE]` |
| 制表符 | `[TAB]` |
| 换行 | `[NEWLINE]` |
| 回车 | `[CR]` |
| 垂直制表符 | `[VTAB]` |
| 空字符 | `[NUL]` |
| Unicode 替换字符（U+FFFD） | `[U+FFFD]` |

`[NEWLINE]` 占位符后面会保留原来的换行，因此输入的每一行在输出中仍各自独占一行。

## 示例

```
{{ debug.VisualizeSpaces "foo  bar" }} → foo[SPACE][SPACE]bar
{{ debug.VisualizeSpaces "foo\tbar" }} → foo[TAB]bar
```
