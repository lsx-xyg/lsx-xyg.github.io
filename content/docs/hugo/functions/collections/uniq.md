---
title: "collections.Uniq"
weight: 26
---

# collections.Uniq

删除给定切片中的重复元素，返回新切片。

语法
:   collections.Uniq SLICE

返回值
:   []any

别名
:   uniq

## 用法

`collections.Uniq` 函数删除给定切片中的重复元素，返回新切片。函数保留每个元素第一次出现的位置，不会排序返回的切片。

[`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值按其所代表的时刻比较，与时区无关。要比较日期字符串（例如 front matter 中的[自定义日期参数](https://gohugo.io/content-management/front-matter/#parameters)），请先用 [`time.AsTime`](https://gohugo.io/functions/time/astime/) 函数转换。

## 示例

```
{{ slice 1 3 2 1 | collections.Uniq }} → [1 3 2]
{{ slice "b" "a" "b" "c" "a" | collections.Uniq }} → [b a c]
```

比较处于不同时区的同一时刻：

```
{{ $utc := time.AsTime "2023-07-19T17:42:36Z" }}
{{ $tokyo := $utc | time.In "Asia/Tokyo" }}
{{ slice $utc $tokyo | collections.Uniq | len }} → 1
```
