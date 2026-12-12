---
title: "math.Sum"
weight: 27
---

# math.Sum

返回所有数字的和。每个参数可以是数字或数字切片。

语法
:   math.Sum VALUE...

返回值
:   float64

## 用法

`math.Sum` 函数返回所有数字的和。每个参数可以是数字或数字[切片](https://gohugo.io/quick-reference/glossary/#slice)。

## 示例

```
{{ math.Sum 1 2 }} → 3
```

传入切片：

```
{{ math.Sum (slice 1 2 3 4) }} → 10
```

同时传入数字和切片：

```
{{ math.Sum 1 (slice 2 3) 4 }} → 10
```
