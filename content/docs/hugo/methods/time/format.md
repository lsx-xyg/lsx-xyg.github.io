---
title: "Format"
---

# Format

按布局字符串格式化，返回 `time.Time` 值的文本表示。

语法
:   TIME.Format LAYOUT

返回值
:   string

```
{{ $t := "2023-01-27T23:44:58-08:00" }}
{{ $t = time.AsTime $t }}
{{ $format := "2 Jan 2006" }}

{{ $t.Format $format }} → 27 Jan 2023
```

要[本地化](https://gohugo.io/quick-reference/glossary/#localization)返回值，请改用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数。

把 `Format` 方法与任意 `time.Time` 值一起使用，包括四个预定义的 front matter 日期：

```
{{ $format := "2 Jan 2006" }}

{{ .Date.Format $format }}
{{ .PublishDate.Format $format }}
{{ .ExpiryDate.Format $format }}
{{ .Lastmod.Format $format }}
```

使用 [`time.Format`](https://gohugo.io/functions/time/format/) 函数格式化日期的字符串表示，以及格式化不含时间和时区偏移的原始 TOML 日期。

## 布局字符串

基于 [Go 的参考时间](https://pkg.go.dev/time#pkg-constants)格式化 `time.Time` 值：

```
Mon Jan 2 15:04:05 MST 2006
```

用这些组件构造一个布局字符串：

| 说明 | 有效组件 |
| --- | --- |
| 年 | `"2006" "06"` |
| 月 | `"Jan" "January" "01" "1"` |
| 星期 | `"Mon" "Monday"` |
| 月中的日 | `"2" "_2" "02"` |
| 年中的日 | `"__2" "002"` |
| 小时 | `"15" "3" "03"` |
| 分钟 | `"4" "04"` |
| 秒 | `"5" "05"` |
| 上午/下午标记 | `"PM"` |
| 时区缩写 | `"MST"` |
| 时区偏移 | `"-0700" "-07:00" "-07" "-070000" "-07:00:00"` |

把布局字符串中的符号替换为 `Z`，可在偏移量为零时打印 `Z` 而非偏移量。

| 说明 | 有效组件 |
| --- | --- |
| 时区偏移 | `"Z0700" "Z07:00" "Z07" "Z070000" "Z07:00:00"` |

```
{{ $t := "2023-01-27T23:44:58-08:00" }}
{{ $t = time.AsTime $t }}
{{ $t = $t.Format "Jan 02, 2006 3:04 PM Z07:00" }}

{{ $t }} → Jan 27, 2023 11:44 PM -08:00
```

`MST` 组件打印日期/时间的[时区](https://gohugo.io/quick-reference/glossary/#time-zone)缩写，如 `PST` 或 `CET`。如果日期/时间有[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset)但没有时区，则该组件打印偏移量，如 `-0800`。由带偏移量的字符串创建的日期/时间是否有时区，可能取决于运行 Hugo 的系统时区。

## 示例

这些示例使用这份 front matter：

yaml

toml

json

```
---
date: 2023-01-27T23:44:58-08:00
title: About time
---
```

```
+++
date = 2023-01-27T23:44:58-08:00
title = 'About time'
+++
```

```
{
   "date": "2023-01-27T23:44:58-08:00",
   "title": "About time"
}
```

以下示例在 `America/Los_Angeles` 时区渲染：

| 格式字符串 | 结果 |
| --- | --- |
| `Monday, January 2, 2006` | `Friday, January 27, 2023` |
| `Mon Jan 2 2006` | `Fri Jan 27 2023` |
| `January 2006` | `January 2023` |
| `2006-01-02` | `2023-01-27` |
| `Monday` | `Friday` |
| `02 Jan 06 15:04 MST` | `27 Jan 23 23:44 PST` |
| `Mon, 02 Jan 2006 15:04:05 MST` | `Fri, 27 Jan 2023 23:44:58 PST` |
| `Mon, 02 Jan 2006 15:04:05 -0700` | `Fri, 27 Jan 2023 23:44:58 -0800` |

## UTC 与本地时间

把任意 `time.Time` 值转换并格式化为协调世界时（UTC）或本地时间。

```
{{ $t := "2023-01-27T23:44:58-08:00" }}
{{ $t = time.AsTime $t }}
{{ $format := "2 Jan 2006 3:04:05 PM MST" }}

{{ $t.UTC.Format $format }} → 28 Jan 2023 7:44:58 AM UTC
{{ $t.Local.Format $format }} → 27 Jan 2023 11:44:58 PM PST
```

## 序数表示

使用 [`humanize`](https://gohugo.io/functions/inflect/humanize/) 函数把月份中的日期格式化为序数：

```
{{ $t := "2023-01-27T23:44:58-08:00" }}
{{ $t = time.AsTime $t }}

{{ humanize $t.Day }} of {{ $t.Format "January 2006" }} → 27th of January 2023
```
