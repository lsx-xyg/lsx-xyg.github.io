---
title: "math.Add"
weight: 3
---

# math.Add

返回把一个或多个数字加到第一个数字上的结果。

语法
:   math.Add VALUE VALUE...

返回值
:   any

别名
:   add

## 用法

`math.Add` 函数返回把一个或多个数字加到第一个数字上的结果。若其中任意数字是 [`float`](https://gohugo.io/quick-reference/glossary/#float)，结果为 `float`。

也可以用本函数连接字符串。

## 示例

```
{{ math.Add 12 3 2 }} → 17
{{ math.Add 12 3.5 }} → 15.5
```

连接字符串：

```
{{ math.Add "hu" "go" }} → hugo
```
