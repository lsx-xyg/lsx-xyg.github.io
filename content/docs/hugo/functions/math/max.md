---
title: "math.Max"
weight: 13
---

# math.Max

返回所有数字中的最大值。每个参数可以是数字或数字切片。

语法
:   math.Max VALUE...

返回值
:   float64

## 用法

`math.Max` 函数返回所有数字中的最大值。每个参数可以是数字或数字[切片](https://gohugo.io/quick-reference/glossary/#slice)。

## 示例

```
{{ math.Max 1 5 3 }} → 5
```

同时传入数字和切片：

```
{{ math.Max 1 (slice 2 3) 4 }} → 4
```
