---
title: "Nanosecond"
---

# Nanosecond

返回给定 `time.Time` 值在一秒中的纳秒偏移，范围 [0, 999999999]。

语法
:   TIME.Nanosecond

返回值
:   int

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Nanosecond }} → 0
```
