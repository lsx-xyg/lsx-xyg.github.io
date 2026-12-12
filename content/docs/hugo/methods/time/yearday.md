---
title: "YearDay"
---

# YearDay

返回给定 `time.Time` 值是当年的第几天：平年范围 [1, 365]，闰年范围 [1, 366]。

语法
:   TIME.YearDay

返回值
:   int

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.YearDay }} → 27
```
