---
title: "Abs"
---

# Abs

返回给定 `time.Duration` 值的绝对值。

语法
:   DURATION.Abs

返回值
:   time.Duration

```
{{ $d := time.ParseDuration "-3h" }}
{{ $d.Abs }} → 3h0m0s
```
