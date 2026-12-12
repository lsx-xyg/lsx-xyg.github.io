---
title: "Hours"
---

# Hours

把 `time.Duration` 值表示为浮点小时数返回。

语法
:   DURATION.Hours

返回值
:   float64

```
{{ $d := time.ParseDuration "3.5h2.5m1.5s" }}
{{ $d.Hours }} → 3.5420833333333333
```
