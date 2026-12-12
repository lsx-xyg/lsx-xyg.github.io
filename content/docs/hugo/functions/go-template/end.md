---
title: "end"
weight: 7
---

# end

结束 if、with、range、block 和 define 语句。

语法
:   end

## 用法

`end` 语句结束由 [`if`](https://gohugo.io/functions/go-template/if/)、[`with`](https://gohugo.io/functions/go-template/with/)、[`range`](https://gohugo.io/functions/go-template/range/)、[`block`](https://gohugo.io/functions/go-template/block/) 或 [`define`](https://gohugo.io/functions/go-template/define/) 语句开始的块。这些语句每一个都需要对应的 `end` 语句。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

配合 `if` 语句：

```
{{ $var := "foo" }}
{{ if $var }}
  {{ $var }} → foo
{{ end }}
```

配合 `with` 语句：

```
{{ $var := "foo" }}
{{ with $var }}
  {{ . }} → foo
{{ end }}
```

配合 `range` 语句：

```
{{ $var := slice 1 2 3 }}
{{ range $var }}
  {{ . }} → 1 2 3
{{ end }}
```

配合 `block` 语句：

```
{{ block "main" . }}{{ end }}
```

配合 `define` 语句：

```
{{ define "main" }}
  {{ print "this is the main section" }}
{{ end }}
```
