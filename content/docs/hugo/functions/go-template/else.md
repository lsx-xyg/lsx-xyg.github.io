---
title: "else"
weight: 6
---

# else

为 if、with 和 range 语句开始一个备选分支。

语法
:   else VALUE

## 用法

`else` 语句为 [`if`](https://gohugo.io/functions/go-template/if/)、[`with`](https://gohugo.io/functions/go-template/with/) 和 [`range`](https://gohugo.io/functions/go-template/range/) 语句开始一个备选分支。当传给 `if` 或 `with` 的表达式为假，或传给 `range` 的集合为空时，Hugo 执行该备选分支。

用 `else if` 或 `else with` 可以在同一个块中检查多个条件。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

配合 `if` 语句：

```
{{ $var := "foo" }}
{{ if $var }}
  {{ $var }} → foo
{{ else }}
  {{ print "var is falsy" }}
{{ end }}
```

配合 `with` 语句：

```
{{ $var := "foo" }}
{{ with $var }}
  {{ . }} → foo
{{ else }}
  {{ print "var is falsy" }}
{{ end }}
```

配合 `range` 语句：

```
{{ $var := slice 1 2 3 }}
{{ range $var }}
  {{ . }} → 1 2 3
{{ else }}
  {{ print "var is empty" }}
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
