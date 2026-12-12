---
title: "collections.Reverse"
weight: 19
---

# collections.Reverse

反转给定切片中的元素顺序，返回新切片。

语法
:   collections.Reverse SLICE

返回值
:   []any

## 用法

`collections.Reverse` 函数反转给定切片中的元素顺序，返回新切片。

要反转页面集合的顺序，也可以使用 `Pages` 对象的 [`Reverse`](https://gohugo.io/methods/pages/reverse/) 方法。

## 示例

```
{{ slice 2 1 3 | collections.Reverse }} → [3 1 2]
```
