---
title: "math.Sub"
weight: 26
---

# math.Sub

返回从第一个数字中减去一个或多个后续数字的结果。若其中任意数字是 [`float`](https://gohugo.io/quick-reference/glossary/#float)，结果为 `float`。

语法
:   math.Sub VALUE VALUE...

返回值
:   any

别名
:   sub

## 用法

`math.Sub` 函数返回从第一个数字中减去一个或多个后续数字的结果。若其中任意数字是 [`float`](https://gohugo.io/quick-reference/glossary/#float)，结果为 `float`。。

## 示例

```
{{ math.Sub 12 3 2 }} → 7
{{ math.Sub 12 3.5 }} → 8.5
```
