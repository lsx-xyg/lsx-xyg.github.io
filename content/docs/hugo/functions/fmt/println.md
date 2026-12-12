---
title: "fmt.Println"
weight: 5
---

# fmt.Println

返回给定参数的默认字符串表示，并在末尾加一个换行。

语法
:   fmt.Println INPUT

返回值
:   string

别名
:   println

## 用法

`fmt.Println` 函数返回给定参数的默认字符串表示，并在末尾加一个换行。函数总是在相邻参数之间加一个空格。

## 示例

```
{{ fmt.Println "foo" }} → foo\n
{{ fmt.Println "foo" "bar" }} → foo bar\n
{{ fmt.Println 1 2 }} → 1 2\n
```
