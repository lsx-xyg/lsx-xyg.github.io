---
title: "Day"
---

# Day

返回给定 `time.Time` 值所在月份的日。

语法
:   TIME.Day

返回值
:   int

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Day }} → 27
```
