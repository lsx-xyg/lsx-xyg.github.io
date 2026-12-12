---
title: "collections.In"
weight: 10
---

# collections.In

报告给定值是否存在于给定切片或字符串中。

语法
:   collections.In SLICE|STRING VALUE

返回值
:   bool

别名
:   in

## 用法

`collections.In` 函数报告给定值是否存在于给定切片或字符串中。传入切片时，函数报告是否有任意元素等于 `VALUE`；传入字符串时，函数报告 `VALUE` 是否为子串。

数字按值比较，与类型无关。数字与包含相同数字的字符串不相等。

[`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值按其所代表的时刻比较，与时区无关。要比较日期字符串（例如 front matter 中的[自定义日期参数](https://gohugo.io/content-management/front-matter/#parameters)），请先用 [`time.AsTime`](https://gohugo.io/functions/time/astime/) 函数转换。

## 示例

```
{{ $s := slice "a" "b" "c" }}
{{ collections.In $s "b" }} → true
{{ collections.In $s "d" }} → false
```

传入字符串：

```
{{ collections.In "abc" "b" }} → true
{{ collections.In "abc" "bc" }} → true
```

比较数字：

```
{{ $s := slice 1 2 3 }}
{{ collections.In $s 1.0 }} → true
{{ collections.In $s "1" }} → false
```

比较处于不同时区的同一时刻：

```
{{ $utc := time.AsTime "2023-07-19T17:42:36Z" }}
{{ $tokyo := $utc | time.In "Asia/Tokyo" }}
{{ collections.In (slice $utc) $tokyo }} → true
```
