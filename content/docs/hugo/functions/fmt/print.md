---
title: "fmt.Print"
weight: 3
---

# fmt.Print

返回给定参数的默认字符串表示。

语法
:   fmt.Print INPUT

返回值
:   string

别名
:   print

## 用法

`fmt.Print` 函数返回给定参数的默认字符串表示。当两个相邻参数都不是字符串时，函数在它们之间加一个空格。

## 示例

```
{{ fmt.Print "foo" }} → foo
{{ fmt.Print "foo" "bar" }} → foobar
{{ fmt.Print 1 2 }} → 1 2
{{ fmt.Print (slice 1 2 3) }} → [1 2 3]
```
