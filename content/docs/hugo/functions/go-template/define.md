---
title: "define"
weight: 5
---

# define

定义一个模板。

语法
:   define NAME

## 用法

`define` 语句用给定名称定义模板。可用它填充[基础](https://gohugo.io/templates/types/#base)模板中的 [`block`](https://gohugo.io/functions/go-template/block/)，创建由 [`partials.Include`](https://gohugo.io/functions/partials/include/) 函数调用的内联*局部*模板，或创建由 [`template`](https://gohugo.io/functions/go-template/template/) 语句调用的模板。

要创建内联*局部*模板，名称需以 `_partials/` 开头。

创建供 `template` 语句调用的模板时，请给它一个其他模板都没用过的名称。如果两个未使用基础模板的文件定义了相同名称，且它们的输出格式具有相同的 [`isPlainText`](https://gohugo.io/configuration/output-formats/#isplaintext) 设置，Hugo 会在两个文件中都使用其中一份定义，且不会给出警告。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ block "main" . }}
  {{ print "default value if 'main' template is empty" }}
{{ end }}

{{ define "main" }}
  <h1>{{ .Title }}</h1>
  {{ .Content }}
{{ end }}
```

创建内联*局部*模板，并用 `partials.Include` 函数调用：

```
{{ partial "inline/foo.html" (dict "answer" 42) }}

{{ define "_partials/inline/foo.html" }}
  {{ printf "The answer is %v." .answer }}
{{ end }}
```

创建供 `template` 语句调用的模板：

```
{{ template "foo" (dict "answer" 42) }}

{{ define "foo" }}
  {{ printf "The answer is %v." .answer }}
{{ end }}
```
