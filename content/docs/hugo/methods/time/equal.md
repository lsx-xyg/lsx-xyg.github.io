---
title: "Equal"
---

# Equal

报告 TIME1 与 TIME2 是否相等。

语法
:   TIME1.Equal TIME2

返回值
:   bool

```
{{ $t1 := time.AsTime "2023-01-01T17:00:00-08:00" }}
{{ $t2 := time.AsTime "2023-01-01T20:00:00-05:00" }}

{{ $t1.Equal $t2 }} → true
```
