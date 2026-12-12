---
title: "IsZero"
---

# IsZero

报告给定 `time.Time` 值是否为零值时刻，即 0001 年 1 月 1 日 00:00:00 UTC。

语法
:   TIME.IsZero

返回值
:   bool

```
{{ $t1 := time.AsTime "2023-01-01T00:00:00-08:00" }}
{{ $t2 := time.AsTime "0001-01-01T00:00:00-00:00" }}

{{ $t1.IsZero }} → false
{{ $t2.IsZero }} → true
```

```
