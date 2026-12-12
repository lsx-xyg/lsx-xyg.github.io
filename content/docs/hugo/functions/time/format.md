---
title: "time.Format"
weight: 3
---

# time.Format

把给定的日期时间返回为格式化并本地化后的字符串。

语法
:   time.Format LAYOUT INPUT

返回值
:   string

别名
:   dateFormat

## 用法

`time.Format` 函数把给定的日期时间返回为格式化并[本地化](https://gohugo.io/quick-reference/glossary/#localization)后的字符串。`LAYOUT` 可以设为[布局字符串](https://gohugo.io/functions/time/format/#layout-string)，也可以设为[本地化标记](https://gohugo.io/functions/time/format/#localization)。

`INPUT` 可以是 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值——例如四个预定义[front matter 日期](https://gohugo.io/content-management/front-matter/#dates)之一，或 [`time.AsTime`](https://gohugo.io/functions/time/astime/) 的返回值——也可以是字符串。字符串必须是日期时间值的可解析表示，例如下列任意一种：

| 格式 | 时区偏移 |
| --- | --- |
| `2023-10-15T13:18:50-07:00` | `-07:00` |
| `2023-10-15T13:18:50-0700` | `-07:00` |
| `2023-10-15T13:18:50Z` | `+00:00` |
| `2023-10-15T13:18:50` | 无 |
| `2023-10-15` | 无 |
| `15 Oct 2023` | 无 |

最后三行不含时区偏移。

如果 `INPUT` 是带时区偏移的字符串，函数使用该偏移；如果是不带偏移的字符串，函数使用项目配置中 [`timeZone`](https://gohugo.io/configuration/all/#timezone) 设置的时区（未设置则为 `UTC`），并由该时区决定这一天的偏移。想换用其他时区，先用 `time.AsTime` 函数转换字符串，并把时区作为第二个参数传入。

### 布局字符串

基于 [Go 的参考时间](https://pkg.go.dev/time#pkg-constants)格式化 `time.Time` 值：

```
Mon Jan 2 15:04:05 MST 2006
```

用下列组件拼出布局字符串：

| 含义 | 可用组件 |
| --- | --- |
| 年 | `"2006" "06"` |
| 月 | `"Jan" "January" "01" "1"` |
| 星期几 | `"Mon" "Monday"` |
| 日 | `"2" "_2" "02"` |
| 一年中的第几天 | `"__2" "002"` |
| 小时 | `"15" "3" "03"` |
| 分钟 | `"4" "04"` |
| 秒 | `"5" "05"` |
| 上午/下午标记 | `"PM"` |
| 时区缩写 | `"MST"` |
| 时区偏移 | `"-0700" "-07:00" "-07" "-070000" "-07:00:00"` |

把布局字符串中的符号换成 `Z`，偏移为零时就输出 `Z` 而不是偏移量。

| 含义 | 可用组件 |
| --- | --- |
| 时区偏移 | `"Z0700" "Z07:00" "Z07" "Z070000" "Z07:00:00"` |

```
{{ $t := "2023-01-27T23:44:58-08:00" }}
{{ $t = time.AsTime $t }}
{{ $t = $t.Format "Jan 02, 2006 3:04 PM Z07:00" }}

{{ $t }} → Jan 27, 2023 11:44 PM -08:00
```

`MST` 组件输出日期时间所属[时区](https://gohugo.io/quick-reference/glossary/#time-zone)的缩写，例如 `PST` 或 `CET`。如果日期时间只有[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset)而没有时区，该组件改为输出偏移量，例如 `-0800`。由带偏移的字符串创建的日期时间是否带时区，可能取决于运行 Hugo 的系统时区。

`time.Format` 函数对零偏移的处理与上述规则不同，详见[本地化](https://gohugo.io/functions/time/format/#localization)一节的提示。

当布局字符串包含月份名或星期名时，函数会按当前语言与地区本地化这些名称。函数不会本地化结果的其他部分，比如组件顺序或 `PM` 标记。要本地化整个日期时间，请使用[本地化标记](https://gohugo.io/functions/time/format/#localization)。

### 本地化

把 `LAYOUT` 设为下列标记之一，即可按当前语言与地区格式化并本地化整个日期时间，包括各组件的顺序。

Hugo 使用当前语言的 [`locale`](https://gohugo.io/configuration/all/#locale) 来本地化结果。如果 locale 未设置或无法识别，Hugo 依次退到语言键、[`defaultContentLanguage`](https://gohugo.io/configuration/all/#defaultcontentlanguage)、`en`。Hugo 在回退时不会给出警告。

Hugo 不认识某些常见语言标签，例如 `zh-CN` 和 `zh-TW`。请改用带文字子标签的等价标签，例如 `zh-Hans-CN` 或 `zh-Hant-TW`。

下列各表给出日期时间 `2023-01-27T23:44:58-08:00` 在每个标记下的结果，前提是在设置为 `America/Los_Angeles` 时区的系统上构建项目。

当 locale 设为 `en-US`：

| 标记 | 结果 |
| --- | --- |
| `:date_full` | `Friday, January 27, 2023` |
| `:date_long` | `January 27, 2023` |
| `:date_medium` | `Jan 27, 2023` |
| `:date_short` | `1/27/23` |
| `:time_full` | `11:44:58 pm Pacific Standard Time` |
| `:time_long` | `11:44:58 pm PST` |
| `:time_medium` | `11:44:58 pm` |
| `:time_short` | `11:44 pm` |

当 locale 设为 `de-DE`：

| 标记 | 结果 |
| --- | --- |
| `:date_full` | `Freitag, 27. Januar 2023` |
| `:date_long` | `27. Januar 2023` |
| `:date_medium` | `27.01.2023` |
| `:date_short` | `27.01.23` |
| `:time_full` | `23:44:58 Nordamerikanische Westküsten-Normalzeit` |
| `:time_long` | `23:44:58 PST` |
| `:time_medium` | `23:44:58` |
| `:time_short` | `23:44` |

`:time_full`、`:time_long` 标记的结果中是否带时区名，以及布局字符串 `MST` 组件输出什么，取决于日期时间自身的时区：

- 如果日期时间带[时区](https://gohugo.io/quick-reference/glossary/#time-zone)，结果包含该时区的名称。这适用于不带时区偏移的字符串、不带时区偏移的 front matter 日期，以及 [`time.In`](https://gohugo.io/functions/time/in/) 函数的返回值。
- 如果日期时间只有[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset)而没有时区，结果取决于运行 Hugo 的系统时区。这适用于带时区偏移的字符串和带时区偏移的 front matter 日期。若偏移与该日期系统时区的偏移一致，结果包含系统时区名；否则若偏移为零，结果包含 `UTC`（`INPUT` 是带 `+00:00` 偏移的字符串时除外）；其余情况下，`:time_full` 与 `:time_long` 标记省略时区名，`MST` 组件返回偏移量，例如 `-0800`。举例来说，若在设置为 `UTC` 时区的系统上构建，上表中的 `:time_long` 会返回 `11:44:58 pm` 而不是 `11:44:58 pm PST`。

要在任何系统上都得到相同结果，请在格式化之前把 `INPUT` 传给 `time.In` 函数，例如 `time.In "America/Los_Angeles" $t`；字符串则先用 `time.AsTime` 转换。

## 参数

`LAYOUT`
:   （`string`）[布局字符串](https://gohugo.io/functions/time/format/#layout-string)或[本地化标记](https://gohugo.io/functions/time/format/#localization)。

`INPUT`
:   （`time.Time` 或 `string`）日期时间值。可以是 `time.Time` 值，例如页面的 [`Date`](https://gohugo.io/methods/page/date/)、[`time.AsTime`](https://gohugo.io/functions/time/astime/) 的返回值，也可以是日期时间值的[可解析字符串表示](https://gohugo.io/functions/time/format/#usage)，例如 `2023-10-15T13:18:50-07:00`。你也可以直接传入 JSON、TOML 或 YAML front matter 中的[自定义日期参数](https://gohugo.io/content-management/front-matter/#parameters)，加引号或不加引号都行，无需事先转换。

## 示例

```
{{ $t := time "2023-10-15T13:18:50-07:00" }}
{{ time.Format "2 Jan 2006" $t }} → 15 Oct 2023
```

格式化日期时间值的字符串表示：

```
{{ time.Format "January 2, 2006" "15 Oct 2023" }} → October 15, 2023
```

使用本地化标记格式化，locale 设为 `en-US`：

```
{{ time.Format ":date_medium" "2023-01-27T23:44:58-08:00" }} → Jan 27, 2023
```
