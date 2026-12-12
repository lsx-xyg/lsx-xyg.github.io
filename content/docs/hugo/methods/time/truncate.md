---
title: "Truncate"
---

# Truncate

返回把 TIME 向下截断到自 0001 年 1 月 1 日 00:00:00 UTC 起 DURATION 整数倍的结果。

语法
:   TIME.Truncate DURATION

返回值
:   time.Time

`Truncate` 方法把 TIME 当作自[零时刻](https://gohugo.io/quick-reference/glossary/#zero-time)起的绝对持续时间进行操作，而不是时间的表示形式。如果 DURATION 是一小时的整数倍，根据时区的不同，`Truncate` 可能返回分钟非零的时间。

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $d := time.ParseDuration "1h" }}

{{ ($t.Truncate $d).Format "2006-01-02T15:04:05-00:00" }} → 2023-01-27T23:00:00-00:00
```
