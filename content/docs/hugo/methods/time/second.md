---
title: "Second"
---

# Second

返回给定 `time.Time` 值在一分钟中的秒偏移，范围 [0, 59]。

语法
:   TIME.Second

返回值
:   int

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Second }} → 58
```
