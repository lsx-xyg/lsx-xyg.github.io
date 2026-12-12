---
title: "Minute"
---

# Minute

返回给定 `time.Time` 值在一小时中的分钟偏移，范围 [0, 59]。

语法
:   TIME.Minute

返回值
:   int

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Minute }} → 44
```
