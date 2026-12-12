---
title: "if"
weight: 8
---

# if

当表达式为真时执行该块。

语法
:   if EXPR

## 用法

`if` 语句在表达式为真时执行该块。表达式为假时，可用 [`else`](https://gohugo.io/functions/go-template/else/) 语句执行备选分支，并用 [`end`](https://gohugo.io/functions/go-template/end/) 语句结束该块。

假值包括 `false`、`0`、任何 `nil` 指针或接口值、长度为 0 的数组、切片、映射和字符串，以及零值 `time.Time`。

其他一切值都为真。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ $var := "foo" }}
{{ if $var }}
  {{ $var }} → foo
{{ end }}
```

配合 `else` 语句：

```
{{ $var := "foo" }}
{{ if $var }}
  {{ $var }} → foo
{{ else }}
  {{ print "var is falsy" }}
{{ end }}
```

用 `else if` 检查多个条件：

```
{{ $var := 12 }}
{{ if eq $var 6 }}
  {{ print "var is 6" }}
{{ else if eq $var 7 }}
  {{ print "var is 7" }}
{{ else if eq $var 42 }}
  {{ print "var is 42" }}
{{ else }}
  {{ print "var is something else" }}
{{ end }}
```
