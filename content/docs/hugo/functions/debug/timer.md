---
title: "debug.Timer"
weight: 2
---

# debug.Timer

返回一个具名计时器，用于测量并向控制台报告执行耗时。

语法
:   debug.Timer NAME

返回值
:   debug.Timer

## 用法

`debug.Timer` 函数返回一个具名计时器，用来测量一段模板代码的执行耗时并把结果报告到控制台，便于定位性能瓶颈。

计时器在创建时开始计时，在调用其 `Stop` 方法时停止。`Stop` 方法返回空字符串，重复调用没有额外效果。构建结束时，Hugo 会停止所有仍在运行的计时器。

Hugo 按 `NAME` 对计时器分组。构建结束时，Hugo 为每个名称向控制台输出一行，给出该名称的计时器数量、总耗时以及平均耗时和中位耗时。各行按总耗时升序排列。

每个计时器测量的是从创建到调用 `Stop` 方法之间流逝的时间，其中包含等待时间。Hugo 会并行构建多个页面，因此同名计时器常常同时运行。由于并行执行，总耗时通常大于被计时代码给构建增加的时间，甚至可能超过构建整个项目所需的时间。要比较模板代码的开销，请对比平均耗时和中位耗时。

只有当用 `--logLevel` 命令行标志把[日志级别](https://gohugo.io/troubleshooting/logging/)设为 `info` 或 `debug` 时，计时器才会生效；否则函数返回一个什么都不做的计时器。

## 示例

```
{{ range 2000 }}
  {{ $t := debug.Timer "sqrt" }}
  {{ $f := math.Sqrt . }}
  {{ $t.Stop }}
{{ end }}
```

以 info 级别日志构建项目：

```
hugo build --logLevel info
```

控制台输出结果：

```
INFO  timer:  name sqrt count 2000 duration 2.717208ms average 1.358µs median 1.159µs
```
