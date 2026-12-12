---
title: "Local"
---

# Local

返回时区设为本地时间的给定 `time.Time` 值。

语法
:   TIME.Local

返回值
:   time.Time

```
{{ $t := time.AsTime "2023-01-28T07:44:58+00:00" }}
{{ $t.Local }} → 2023-01-27 23:44:58 -0800 PST
```
