---
title: "Nanoseconds"
---

# Nanoseconds

把 `time.Duration` 值表示为整数纳秒数返回。

语法
:   DURATION.Nanoseconds

返回值
:   int64

```
{{ $d := time.ParseDuration "3.5h2.5m1.5s" }}
{{ $d.Nanoseconds }} → 12751500000000
```
