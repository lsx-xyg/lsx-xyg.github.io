---
title: "Month"
---

# Month

返回给定 `time.Time` 值所在的月份。

语法
:   TIME.Month

返回值
:   time.Month

把 `time.Month` 值转换为字符串：

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Month.String }} → January
```

把 `time.Month` 值转换为整数。

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Month | int }} → 1
```
