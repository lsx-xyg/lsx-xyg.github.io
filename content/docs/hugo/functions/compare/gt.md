---
title: "compare.Gt"
weight: 5
---

# compare.Gt

报告第一个参数是否大于所有后续参数。

语法
:   compare.Gt ARG1 ARG2 [ARG...]

返回值
:   bool

别名
:   gt

## 用法

`compare.Gt` 函数报告第一个参数是否大于所有后续参数。数字按值比较，与类型无关。你也可以用它比较字符串、布尔值、日期等可比较的数据类型。

[`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值按其所代表的时刻比较，与时区无关。要比较日期字符串（例如 front matter 中的[自定义日期参数](https://gohugo.io/content-management/front-matter/#parameters)），请先用 [`time.AsTime`](https://gohugo.io/functions/time/astime/) 函数转换。

## 示例

```
{{ compare.Gt 1 1 }} → false
{{ compare.Gt 1 2 }} → false
{{ compare.Gt 2 1 }} → true

{{ compare.Gt 1 1 1 }} → false
{{ compare.Gt 1 1 2 }} → false
{{ compare.Gt 1 2 1 }} → false
{{ compare.Gt 1 2 2 }} → false

{{ compare.Gt 2 1 1 }} → true
{{ compare.Gt 2 1 2 }} → false
{{ compare.Gt 2 2 1 }} → false
```

比较不同类型的数字：

```
{{ compare.Gt 1 1.0 }} → false
```

比较其他数据类型：

```
{{ compare.Gt "ab" "a" }} → true
{{ compare.Gt now (time "1964-12-30") }} → true
{{ compare.Gt true false }} → true
```

比较处于不同时区的同一时刻：

```
{{ $utc := time.AsTime "2023-07-19T17:42:36Z" }}
{{ $tokyo := time.AsTime "2023-07-20T02:15:09" "Asia/Tokyo" }}
{{ compare.Gt $utc $tokyo }} → true
```
