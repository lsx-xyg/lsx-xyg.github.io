---
title: "Minutes"
---

# Minutes

把 `time.Duration` 值表示为浮点分钟数返回。

语法
:   DURATION.Minutes

返回值
:   float64

```
{{ $d := time.ParseDuration "3.5h2.5m1.5s" }}
{{ $d.Minutes }} → 212.525
```
