---
title: "After"
---

# After

报告 TIME1 是否晚于 TIME2。

语法
:   TIME1.After TIME2

返回值
:   bool

```
{{ $t1 := time.AsTime "2023-01-01T17:00:00-08:00" }}
{{ $t2 := time.AsTime "2010-01-01T17:00:00-08:00" }}

{{ $t1.After $t2 }} → true
```
