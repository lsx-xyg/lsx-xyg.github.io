---
title: "Before"
---

# Before

报告 TIME1 是否早于 TIME2。

语法
:   TIME1.Before TIME2

返回值
:   bool

```
{{ $t1 := time.AsTime "2023-01-01T17:00:00-08:00" }}
{{ $t2 := time.AsTime "2030-01-01T17:00:00-08:00" }}

{{ $t1.Before $t2 }} → true
```
