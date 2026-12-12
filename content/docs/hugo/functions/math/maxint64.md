---
title: "math.MaxInt64"
weight: 14
---

# math.MaxInt64

返回有符号 64 位整数的最大值。

语法
:   math.MaxInt64

返回值
:   int64

## 用法

`math.MaxInt64` 函数返回有符号 64 位整数的最大值。可以把它与 [`range`](https://gohugo.io/functions/go-template/range/) 语句搭配使用，创建一直循环到满足 [`break`](https://gohugo.io/functions/go-template/break/) 条件为止的循环。

## 示例

```
{{ math.MaxInt64 }} → 9223372036854775807
```

循环直到满足中断条件：

```
{{ range math.MaxInt64 }}
  {{ if eq . 42 }}
    {{ break }}
  {{ end }}
{{ end }}
```
