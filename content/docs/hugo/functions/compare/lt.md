---
title: "compare.Lt"
weight: 7
---

# compare.Lt

报告第一个参数是否小于所有后续参数。

语法
:   compare.Lt ARG1 ARG2 [ARG...]

返回值
:   bool

别名
:   lt

## 用法

`compare.Lt` 函数报告第一个参数是否小于所有后续参数。数字按值比较，与类型无关。你也可以用它比较字符串、布尔值、日期等可比较的数据类型。

[`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值按其所代表的时刻比较，与时区无关。要比较日期字符串（例如 front matter 中的[自定义日期参数](https://gohugo.io/content-management/front-matter/#parameters)），请先用 [`time.AsTime`](https://gohugo.io/functions/time/astime/) 函数转换。

## 示例

```
{{ compare.Lt 1 1 }} → false
{{ compare.Lt 1 2 }} → true
{{ compare.Lt 2 1 }} → false

{{ compare.Lt 1 1 1 }} → false
{{ compare.Lt 1 1 2 }} → false
{{ compare.Lt 1 2 1 }} → false
{{ compare.Lt 1 2 2 }} → true

{{ compare.Lt 2 1 1 }} → false
{{ compare.Lt 2 1 2 }} → false
{{ compare.Lt 2 2 1 }} → false
```

比较不同类型的数字：

```
{{ compare.Lt 1 1.0 }} → false
```

比较其他数据类型：

```
{{ compare.Lt "ab" "a" }} → false
{{ compare.Lt now (time "1964-12-30") }} → false
{{ compare.Lt true false }} → false
```

比较处于不同时区的同一时刻：

```
{{ $utc := time.AsTime "2023-07-19T17:42:36Z" }}
{{ $tokyo := time.AsTime "2023-07-20T02:15:09" "Asia/Tokyo" }}
{{ compare.Lt $tokyo $utc }} → true
```
