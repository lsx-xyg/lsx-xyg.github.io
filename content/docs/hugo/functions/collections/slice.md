---
title: "collections.Slice"
weight: 22
---

# collections.Slice

根据给定值创建切片。

语法
:   collections.Slice [VALUE...]

返回值
:   []any

别名
:   slice

## 用法

`collections.Slice` 函数根据给定值创建[切片](https://gohugo.io/quick-reference/glossary/#slice)。值可以是任意数据类型，同一个切片中可以混用多种数据类型。不传参数调用函数可创建空切片。

## 示例

```
{{ $s := collections.Slice "a" "b" "c" }}
{{ $s }} → [a b c]
```

混用数据类型：

```
{{ $s := collections.Slice "a" 1 true (collections.Slice 2 3) }}
{{ $s }} → [a 1 true [2 3]]
```

创建空切片：

```
{{ $s := collections.Slice }}
{{ $s }} → []
```
