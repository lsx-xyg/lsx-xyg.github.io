---
title: "Microseconds"
---

# Microseconds

把 `time.Duration` 值表示为整数微秒数返回。

语法
:   DURATION.Microseconds

返回值
:   int64

```
{{ $d := time.ParseDuration "3.5h2.5m1.5s" }}
{{ $d.Microseconds }} → 12751500000
```
