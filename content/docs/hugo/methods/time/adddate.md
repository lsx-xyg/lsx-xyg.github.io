---
title: "AddDate"
---

# AddDate

返回在给定 `time.Time` 值上增加指定年、月、日后的时间。

语法
:   TIME.AddDate YEARS MONTHS DAYS

返回值
:   time.Time

```
{{ $d := "2022-01-01" | time.AsTime }}

{{ $d.AddDate 0 0 1 | time.Format "2006-01-02" }} → 2022-01-02
{{ $d.AddDate 0 1 1 | time.Format "2006-01-02" }} → 2022-02-02
{{ $d.AddDate 1 1 1 | time.Format "2006-01-02" }} → 2023-02-02

{{ $d.AddDate -1 -1 -1 | time.Format "2006-01-02" }} → 2020-11-30
```

添加月份或年份时，如果结果日期不存在，Hugo 会规范化最终的 `time.Time` 值。例如，给 1 月 31 日加一个月，会根据年份得到 3 月 2 日或 3 月 3 日。

参见 Go 团队的[这段解释](https://github.com/golang/go/issues/31145#issuecomment-479067967)。

```
{{ $d := "2023-01-31" | time.AsTime }}
{{ $d.AddDate 0 1 0 | time.Format "2006-01-02" }} → 2023-03-03

{{ $d := "2024-01-31" | time.AsTime }}
{{ $d.AddDate 0 1 0 | time.Format "2006-01-02" }} → 2024-03-02

{{ $d := "2024-02-29" | time.AsTime }}
{{ $d.AddDate 1 0 0 | time.Format "2006-01-02" }} → 2025-03-01
```
