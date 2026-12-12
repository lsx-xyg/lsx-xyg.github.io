---
title: "math.Product"
weight: 21
---

# math.Product

返回所有数字的乘积。每个参数可以是数字或数字切片。

语法
:   math.Product VALUE...

返回值
:   float64

## 用法

`math.Product` 函数返回所有数字的乘积。每个参数可以是数字或数字[切片](https://gohugo.io/quick-reference/glossary/#slice)。

## 示例

```
{{ math.Product 2 3 }} → 6
```

传入切片：

```
{{ math.Product (slice 1 2 3 4) }} → 24
```

同时传入数字和切片：

```
{{ math.Product 1 (slice 2 3) 4 }} → 24
```
