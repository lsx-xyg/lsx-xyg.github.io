---
title: "time.Now"
weight: 5
---

# time.Now

返回当前本地时间。

语法
:   time.Now

返回值
:   time.Time

别名
:   now

## 用法

`time.Now` 函数把当前本地时间返回为 `time.Time` 值。返回值使用运行 Hugo 的系统时区，而不是项目配置中的 [`timeZone`](https://gohugo.io/configuration/all/#timezone) 设置。

返回值可以使用任意[时间方法](https://gohugo.io/methods/time/)。要格式化和[本地化](https://gohugo.io/quick-reference/glossary/#localization)返回值，把它传给 [`time.Format`](https://gohugo.io/functions/time/format/) 函数；要把它表示为其他时区的时间，传给 [`time.In`](https://gohugo.io/functions/time/in/) 函数。

要设定 Hugo 使用的当前时间（例如测试时），在 [`hugo build`](https://gohugo.io/commands/hugo_build/) 命令上使用 `--clock` 标志。

## 示例

下面各例假设构建时间为 2023 年 10 月 15 日，时区为 `America/Los_Angeles`。

```
{{ time.Now }} → 2023-10-15 12:59:28.337140706 -0700 PDT m=+0.041752605
```

格式化返回值：

```
{{ time.Now | dateFormat "Jan 2006" }} → Oct 2023
```

在返回值上调用方法：

```
{{ time.Now.Year }} → 2023 (int)
{{ time.Now.Weekday.String }} → Sunday
{{ time.Now.Month.String }} → October
{{ time.Now.Unix }} → 1697399968 (int64)
```
