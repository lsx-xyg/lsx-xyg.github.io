---
title: "Hour"
---

# Hour

返回给定 `time.Time` 值在一天中的小时，范围 [0, 23]。

语法
:   TIME.Hour

返回值
:   int

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Hour }} → 23
```
