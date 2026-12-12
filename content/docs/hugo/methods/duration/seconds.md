---
title: "Seconds"
---

# Seconds

把 `time.Duration` 值表示为浮点秒数返回。

语法
:   DURATION.Seconds

返回值
:   float64

```
{{ $d := time.ParseDuration "3.5h2.5m1.5s" }}
{{ $d.Seconds }} → 12751.5
```
