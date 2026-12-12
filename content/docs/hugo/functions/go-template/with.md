---
title: "with"
weight: 17
---

# with

把上下文（点）绑定到表达式，并在表达式为真时执行该块。

语法
:   with EXPR

## 用法

`with` 语句把[上下文](https://gohugo.io/quick-reference/glossary/#context)（点）绑定到表达式，并在表达式为真时执行该块。表达式为假时，可用 [`else`](https://gohugo.io/functions/go-template/else/) 语句执行备选分支，用 `else with` 检查多个条件。

假值包括 `false`、`0`、任何 `nil` 指针或接口值、长度为 0 的数组、切片、映射和字符串，以及零值 `time.Time`。

其他一切值都为真。

在块内，上下文是表达式的值，而不是传入模板的上下文。例如，在*页面*模板顶部，上下文是一个 `Page` 对象；但在接收整数的 `with` 块内，上下文是一个整数。要在块内访问[模板上下文](https://gohugo.io/templates/introduction/#template-context)，请使用 `$`。

要把表达式的值赋给变量，请使用 `with $var := EXPR` 形式。该变量的作用域限于这个块。

要写出有效的模板，必须理解[上下文](https://gohugo.io/templates/introduction/#context)的工作方式。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ $var := "foo" }}
{{ with $var }}
  {{ . }} → foo
{{ end }}
```

配合 `else` 语句：

```
{{ $var := "foo" }}
{{ with $var }}
  {{ . }} → foo
{{ else }}
  {{ print "var is falsy" }}
{{ end }}
```

用 `else with` 检查多个条件：

```
{{ $v1 := 0 }}
{{ $v2 := 42 }}
{{ with $v1 }}
  {{ . }}
{{ else with $v2 }}
  {{ . }} → 42
{{ else }}
  {{ print "v1 and v2 are falsy" }}
{{ end }}
```

把值赋给作用域限于该块的变量：

```
{{ with $var := 42 }}
  {{ . }} → 42
  {{ $var }} → 42
{{ end }}
{{ $var }} → undefined
```

在块内访问模板上下文：

```
{{ with 42 }}
  {{ $.Title }}
{{ end }}
```
