---
title: "not"
weight: 10
---

# not

返回其唯一参数的布尔取反值。

语法
:   not VALUE

返回值
:   bool

## 用法

`not` 函数返回其唯一参数的布尔取反值。与 [`and`](https://gohugo.io/functions/go-template/and/) 和 [`or`](https://gohugo.io/functions/go-template/or/) 函数不同，`not` 函数总是返回布尔值。

假值包括 `false`、`0`、任何 `nil` 指针或接口值、长度为 0 的数组、切片、映射和字符串，以及零值 `time.Time`。

其他一切值都为真。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ not true }} → false
{{ not false }} → true

{{ not 1 }} → false
{{ not 0 }} → true

{{ not "x" }} → false
{{ not "" }} → true
```

连续调用两次，即可把任意值转换为布尔值：

```
{{ 42 | not | not }} → true
{{ "" | not | not }} → false
```
