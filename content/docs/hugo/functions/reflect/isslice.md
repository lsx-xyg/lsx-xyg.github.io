---
title: "reflect.IsSlice"
weight: 8
---

# reflect.IsSlice

报告给定值是否为切片。

语法
:   reflect.IsSlice INPUT

返回值
:   bool

## 用法

`reflect.IsSlice` 函数报告给定值是否为[切片](https://gohugo.io/quick-reference/glossary/#slice)。对[页面集合](https://gohugo.io/quick-reference/glossary/#page-collection)（例如 `Site` 对象上 [`RegularPages`](https://gohugo.io/methods/site/regularpages/) 方法的返回值）函数也返回 `true`。

## 示例

```
{{ reflect.IsSlice (slice 1 2 3) }} → true
{{ reflect.IsSlice (dict "key" "value") }} → false
{{ reflect.IsSlice "yo" }} → false
```

检查其他函数和方法返回的值：

```
{{ reflect.IsSlice (split "a,b,c" ",") }} → true
{{ reflect.IsSlice site.RegularPages }} → true
```
