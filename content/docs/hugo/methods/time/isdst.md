---
title: "IsDST"
---

# IsDST

报告给定 `time.Time` 值是否处于夏令时。

语法
:   TIME.IsDST

返回值
:   bool

```
{{ $t1 := time.AsTime "2023-01-01T00:00:00-08:00" }}
{{ $t2 := time.AsTime "2023-07-01T00:00:00-07:00" }}

{{ $t1.IsDST }} → false
{{ $t2.IsDST }} → true
```
