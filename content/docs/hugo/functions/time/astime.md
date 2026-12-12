---
title: "time.AsTime"
weight: 1
---

# time.AsTime

把给定的日期时间返回为 `time.Time` 值。

语法
:   time.AsTime INPUT [TIMEZONE]

返回值
:   time.Time

别名
:   time

## 用法

`time.AsTime` 函数把给定的日期时间返回为 [`time.Time`](https://gohugo.io/quick-reference/data-types/#dates-and-times) 值。Hugo 提供[函数](https://gohugo.io/functions/time/)与[方法](https://gohugo.io/methods/time/)来格式化、本地化、比较和运算 `time.Time` 值。在把日期时间值传给这些函数或方法之前，先用 `time.AsTime` 完成转换。

Hugo 会把 front matter 中四个预定义日期转换为 `time.Time` 值，但不会转换自定义日期——也就是你在 front matter 的 `params` 键下用[自定义页面参数](https://gohugo.io/content-management/front-matter/#parameters)指定的日期。只有当自定义日期是带时区偏移、且不加引号的 TOML 日期时，它才是 `time.Time` 值。其他写法都要用 `time.AsTime` 转换。

字符串形式的 `INPUT` 必须是日期时间值的可解析表示，例如下列任意一种：

| 格式 | 时区偏移 |
| --- | --- |
| `2023-10-15T13:18:50-07:00` | `-07:00` |
| `2023-10-15T13:18:50-0700` | `-07:00` |
| `2023-10-15T13:18:50Z` | `+00:00` |
| `2023-10-15T13:18:50` | 无 |
| `2023-10-15` | 无 |
| `15 Oct 2023` | 无 |

最后三行不含时区偏移。

如果 `INPUT` 自带时区偏移，函数直接使用该偏移；否则函数按以下优先级为它指定时区，由该时区决定这一天的偏移：

1. `TIMEZONE` 参数
2. 项目配置中的 [`timeZone`](https://gohugo.io/configuration/all/#timezone) 设置
3. `UTC`

## 参数

`INPUT`
:   （`string` 或 `time.Time`）日期时间值，例如 JSON、TOML 或 YAML front matter 中的自定义日期，加引号或不加引号均可。字符串必须是日期时间值的[可解析表示](https://gohugo.io/functions/time/astime/#usage)。如果 `INPUT` 本身就是 `time.Time` 值，函数原样返回该值。

`TIMEZONE`
:   （`string`）可选。当 `INPUT` 不含[时区偏移](https://gohugo.io/quick-reference/glossary/#time-zone-offset)时使用的[时区](https://gohugo.io/quick-reference/glossary/#time-zone)。要表示 [UTC](https://gohugo.io/quick-reference/glossary/#utc)，传空字符串或 `UTC`；要表示系统本地时区，传 `Local`；也可以传 [IANA 时区数据库](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)中的任意位置。可用时区列表可能因系统而异。如果 `INPUT` 是 `time.Time` 值，函数忽略该参数；要把 `time.Time` 值表示为其他时区的时间，请用 [`time.In`](https://gohugo.io/functions/time/in/) 函数。

## 示例

```
{{ time.AsTime "2023-10-15T13:18:50-07:00" }} → 2023-10-15 13:18:50 -0700 -0700 (time.Time)
```

为不含时区偏移的字符串指定时区：

```
{{ time.AsTime "15 Oct 2023" "America/Los_Angeles" }} → 2023-10-15 00:00:00 -0700 PDT (time.Time)
```

转换 YAML front matter 中的自定义日期——例如 `params` 键下设为 `2023-10-15` 的 `eventDate` 参数——并在返回值上调用方法：

```
{{ with .Params.eventDate }}
  {{ (time.AsTime .).Year }} → 2023 (int)
{{ end }}
```
