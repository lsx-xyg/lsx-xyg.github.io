---
title: "UTC"
---

# UTC

返回时区设为 UTC 的给定 `time.Time` 值。

语法
:   TIME.UTC

返回值
:   time.Time

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.UTC }} → 2023-01-28 07:44:58 +0000 UTC
```
