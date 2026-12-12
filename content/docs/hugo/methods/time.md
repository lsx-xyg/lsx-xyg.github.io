---
title: "时间 time"
bookCollapseSection: true
---

Hugo 文档



[### Add

TIME.Add DURATION

返回给定时间加上给定时长后的时间。](https://gohugo.io/methods/time/add/)[### AddDate

TIME.AddDate YEARS MONTHS DAYS

返回在给定 `time.Time` 值上增加指定年、月、日后的时间。](https://gohugo.io/methods/time/adddate/)[### After

TIME1.After TIME2

报告 TIME1 是否晚于 TIME2。](https://gohugo.io/methods/time/after/)[### Before

TIME1.Before TIME2

报告 TIME1 是否早于 TIME2。](https://gohugo.io/methods/time/before/)[### Day

TIME.Day

返回给定 `time.Time` 值所在月份的日。](https://gohugo.io/methods/time/day/)[### Equal

TIME1.Equal TIME2

报告 TIME1 是否等于 TIME2。](https://gohugo.io/methods/time/equal/)[### Format

TIME.Format LAYOUT

按布局字符串格式化，返回 `time.Time` 值的文本表示。](https://gohugo.io/methods/time/format/)[### Hour

TIME.Hour

返回给定 `time.Time` 值在一天中的小时，范围 [0, 23]。](https://gohugo.io/methods/time/hour/)[### IsDST

TIME.IsDST

报告给定 `time.Time` 值是否处于夏令时。](https://gohugo.io/methods/time/isdst/)[### IsZero

TIME.IsZero

报告给定 `time.Time` 值是否为零值时刻，即 0001 年 1 月 1 日 00:00:00 UTC。](https://gohugo.io/methods/time/iszero/)[### Local

TIME.Local

返回时区设为本地时间的给定 `time.Time` 值。](https://gohugo.io/methods/time/local/)[### Minute

TIME.Minute

返回给定 `time.Time` 值在一小时中的分钟偏移，范围 [0, 59]。](https://gohugo.io/methods/time/minute/)[### Month

TIME.Month

返回给定 `time.Time` 值所在的月份。](https://gohugo.io/methods/time/month/)[### Nanosecond

TIME.Nanosecond

返回给定 `time.Time` 值在一秒中的纳秒偏移，范围 [0, 999999999]。](https://gohugo.io/methods/time/nanosecond/)[### Round

TIME.Round DURATION

返回把 TIME 舍入到自 0001 年 1 月 1 日 00:00:00 UTC 起 DURATION 最近整数倍的结果。](https://gohugo.io/methods/time/round/)[### Second

TIME.Second

返回给定 `time.Time` 值在一分钟中的秒偏移，范围 [0, 59]。](https://gohugo.io/methods/time/second/)[### Sub

TIME1.Sub TIME2

返回 TIME1 减去 TIME2 得到的时长。](https://gohugo.io/methods/time/sub/)[### Truncate

TIME.Truncate DURATION

返回把 TIME 向下截断到自 0001 年 1 月 1 日 00:00:00 UTC 起 DURATION 整数倍的结果。](https://gohugo.io/methods/time/truncate/)[### Unix

TIME.Unix

返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的秒数。](https://gohugo.io/methods/time/unix/)[### UnixMicro

TIME.UnixMicro

返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的微秒数。](https://gohugo.io/methods/time/unixmicro/)[### UnixMilli

TIME.UnixMilli

返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的毫秒数。](https://gohugo.io/methods/time/unixmilli/)[### UnixNano

TIME.UnixNano

返回给定 `time.Time` 值，表示为自 1970 年 1 月 1 日 UTC 起经过的纳秒数。](https://gohugo.io/methods/time/unixnano/)[### UTC

TIME.UTC

返回时区设为 UTC 的给定 `time.Time` 值。](https://gohugo.io/methods/time/utc/)[### Weekday

TIME.Weekday

返回给定 `time.Time` 值对应的星期几。](https://gohugo.io/methods/time/weekday/)[### Year

TIME.Year

返回给定 `time.Time` 值所在的年份。](https://gohugo.io/methods/time/year/)[### YearDay

TIME.YearDay

返回给定 time.Time 值在一年中的第几天，非闰年范围为 [1, 365]，闰年为 [1, 366]。](https://gohugo.io/methods/time/yearday/)
