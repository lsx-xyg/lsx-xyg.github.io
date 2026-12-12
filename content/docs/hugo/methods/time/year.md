---
title: "Year"
---

# Year

返回给定 `time.Time` 值所在的年份。

语法
:   TIME.Year

返回值
:   int

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Year }} → 2023
```
