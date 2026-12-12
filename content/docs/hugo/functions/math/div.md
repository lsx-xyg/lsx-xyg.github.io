---
title: "math.Div"
weight: 10
---

# math.Div

返回第一个数字除以一个或多个数字的结果。

语法
:   math.Div VALUE VALUE...

返回值
:   any

别名
:   div

## 用法

`math.Div` 函数返回第一个数字除以一个或多个后续数字的结果。若其中任意数字是 [`float`](https://gohugo.io/quick-reference/glossary/#float)，结果为 `float`。否则函数执行整数除法，并去掉结果的小数部分。

## 示例

```
{{ math.Div 12 3 2 }} → 2
```

比较整数除法与浮点除法：

```
{{ math.Div 5 2 }} → 2
{{ math.Div 5 2.0 }} → 2.5
```
