---
title: "math.Mul"
weight: 18
---

# math.Mul

返回第一个数字与一个或多个后续数字的乘积。若其中任意数字是 [`float`](https://gohugo.io/quick-reference/glossary/#float)，结果为 `float`。

语法
:   math.Mul VALUE VALUE...

返回值
:   any

别名
:   mul

## 用法

`math.Mul` 函数返回第一个数字与一个或多个后续数字的乘积。若其中任意数字是 [`float`](https://gohugo.io/quick-reference/glossary/#float)，结果为 `float`。。

## 示例

```
{{ math.Mul 12 3 2 }} → 72
{{ math.Mul 1.5 2 }} → 3
```
