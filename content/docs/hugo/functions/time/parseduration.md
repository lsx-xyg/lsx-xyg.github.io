---
title: "time.ParseDuration"
weight: 6
---

# time.ParseDuration

解析给定的时长字符串，返回 `time.Duration` 值。

语法
:   time.ParseDuration DURATION

返回值
:   time.Duration

## 用法

`time.ParseDuration` 函数解析给定的时长字符串，返回 [`time.Duration`](https://pkg.go.dev/time#Duration) 值。返回值可以使用任意 `Duration` [方法](https://gohugo.io/methods/duration/)。

`DURATION` 是一串十进制数字，每个数字可带小数部分和单位后缀，例如 `300ms`、`-1.5h`、`2h45m`。整串前面加减号即得负时长。合法单位有 `ns`、`us` 或 `µs`、`ms`、`s`、`m`、`h`。

## 示例

```
{{ time.ParseDuration "2h45m" }} → 2h45m0s
{{ time.ParseDuration "-1.5h" }} → -1h30m0s
{{ time.ParseDuration "300ms" }} → 300ms
```

在返回值上调用方法：

```
{{ (time.ParseDuration "24h").Seconds }} → 86400
```
