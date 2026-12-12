---
title: "Unix"
---

# Unix

返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的秒数。

语法
:   TIME.Unix

返回值
:   int64

参见 [Unix 纪元](https://en.wikipedia.org/wiki/Unix_time)。

```
{{ $t := time.AsTime "2023-01-27T23:44:58-08:00" }}
{{ $t.Unix }} → 1674891898
```
