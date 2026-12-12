---
title: "time.Duration"
weight: 2
---

# time.Duration

用给定的时间单位与数量返回 `time.Duration` 值。

语法
:   time.Duration TIME\_UNIT NUMBER

返回值
:   time.Duration

别名
:   duration

## 用法

`time.Duration` 函数用给定的时间单位与数量返回 [`time.Duration`](https://pkg.go.dev/time#Duration) 值。返回值可以使用任意 `Duration` [方法](https://gohugo.io/methods/duration/)。

## 参数

`TIME_UNIT`
:   （`string`）时间单位，取 `hour`、`minute`、`second`、`millisecond`、`microsecond` 或 `nanosecond` 之一。也可以使用缩写 `h`、`m`、`s`、`ms`、`us`、`ns`，微秒还可用 `µs`。

`NUMBER`
:   （`int`）时间单位的数量。如果传入浮点数，函数会丢弃小数部分。

## 示例

```
{{ time.Duration "hour" 24 }} → 24h0m0s
{{ time.Duration "ms" 1500 }} → 1.5s
```

在返回值上调用方法：

```
{{ (time.Duration "hour" 24).Seconds }} → 86400
```
