---
title: "math.Min"
weight: 15
---

# math.Min

返回所有数字中的最小值。每个参数可以是数字或数字[切片](https://gohugo.io/quick-reference/glossary/#slice)。

语法
:   math.Min VALUE...

返回值
:   float64

## 用法

`math.Min` 函数返回所有数字中的最小值。每个参数可以是数字或数字[切片](https://gohugo.io/quick-reference/glossary/#slice)。。

## 示例

```
{{ math.Min 3 1 5 }} → 1
```

同时传入数字和切片：

```
{{ math.Min 1 (slice 2 3) 4 }} → 1
```
