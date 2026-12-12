---
title: "Milliseconds"
---

# Milliseconds

把 `time.Duration` 值表示为整数毫秒数返回。

语法
:   DURATION.Milliseconds

返回值
:   int64

```
{{ $d := time.ParseDuration "3.5h2.5m1.5s" }}
{{ $d.Milliseconds }} → 12751500
```
