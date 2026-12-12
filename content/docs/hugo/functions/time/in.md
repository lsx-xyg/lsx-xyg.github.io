---
title: "time.In"
weight: 4
---

# time.In

把给定的日期时间返回为指定 IANA 时区中的表示。

> 该函数自 v0.146.0 起可用。

语法
:   time.In TIMEZONE INPUT

返回值
:   time.Time

## 用法

`time.In` 函数把给定的日期时间返回为指定 [IANA](https://gohugo.io/quick-reference/glossary/#iana) 时区中的表示。

## 参数

`TIMEZONE`
:   （`string`）[时区](https://gohugo.io/quick-reference/glossary/#time-zone)。要表示 [UTC](https://gohugo.io/quick-reference/glossary/#utc)，传空字符串或 `UTC`；要表示系统本地时区，传 `Local`；也可以传任意合法的 IANA [时区名](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List)。

`INPUT`
:   （`time.Time`）日期时间值。如果手上是日期时间值的字符串表示，例如 front matter 中的[自定义日期参数](https://gohugo.io/content-management/front-matter/#parameters)，请先用 [`time.AsTime`](https://gohugo.io/functions/time/astime/) 函数转换。

## 示例

```
{{ $layout := "2006-01-02T15:04:05-07:00" }}
{{ $t := time "2025-03-31T14:45:00-00:00" }}

{{ $t | time.In "America/Denver" | dateFormat $layout }}     → 2025-03-31T08:45:00-06:00
{{ $t | time.In "Australia/Adelaide" | dateFormat $layout }} → 2025-04-01T01:15:00+10:30
{{ $t | time.In "Europe/Oslo" | dateFormat $layout }}        → 2025-03-31T16:45:00+02:00
```
