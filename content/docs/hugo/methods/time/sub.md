---
title: "Sub"
---

# Sub

返回 TIME1 减去 TIME2 得到的时长。

语法
:   TIME1.Sub TIME2

返回值
:   time.Duration

```
{{ $t1 := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t2 := time.AsTime "2023-01-26T22:34:38-08:00" }}

{{ $t1.Sub $t2 }} → 25h10m20s
```
