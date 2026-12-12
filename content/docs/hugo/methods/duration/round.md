---
title: "Round"
---

# Round

返回把 DURATION1 舍入到 DURATION2 最近整数倍的结果。

语法
:   DURATION1.Round DURATION2

```
{{ $d := time.ParseDuration "3.5h2.5m1.5s" }}

{{ $d.Round (time.ParseDuration "2h") }} → 4h0m0s
{{ $d.Round (time.ParseDuration "3m") }} → 3h33m0s
{{ $d.Round (time.ParseDuration "4s") }} → 3h32m32s
```
