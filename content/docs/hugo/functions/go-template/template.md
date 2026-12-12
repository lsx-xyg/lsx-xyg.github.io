---
title: "template"
weight: 14
---

# template

执行给定模板，可选择传入上下文。

语法
:   template NAME [CONTEXT]

## 用法

`template` 语句执行给定模板，可选择传入上下文。用它执行你用 [`define`](https://gohugo.io/functions/go-template/define/) 语句创建的模板。

请在定义模板的同一个文件中调用它。若 Hugo 找不到给定名称的模板，构建会失败。如果某个文件使用了[基础](https://gohugo.io/templates/types/#base)模板，或者两个文件的输出格式具有不同的 [`isPlainText`](https://gohugo.io/configuration/output-formats/#isplaintext) 设置，Hugo 就无法找到在另一个文件中定义的模板。

定义模板时，请给它一个其他模板都没用过的名称，否则 Hugo 可能会在无警告的情况下使用另一份定义。

用 `template` 执行的模板与用 [`partials.Include`](https://gohugo.io/functions/partials/include/) 函数执行的模板有以下区别：

- 它不返回值。它直接写入调用方模板的输出，因此无法把结果赋给变量或传给管道。
- 它不能用 [`return`](https://gohugo.io/functions/go-template/return/) 语句返回值，否则构建会失败。
- 它无法用 [`partials.IncludeCached`](https://gohugo.io/functions/partials/includecached/) 函数缓存。
- 它无法用相对路径调用。

当模板需要调用自身时（例如渲染嵌套结构）请使用 `template`。*局部*模板也可以调用自身，但每次调用都会在内存中构建结果再返回给调用方。由于 `template` 直接写入输出，对大型或深度嵌套的结构会略快一些。其他情况请使用 `partials.Include` 函数。

更多信息参见 Go 的 [`text/template`](https://pkg.go.dev/text/template) 文档。

## 示例

```
{{ template "foo" (dict "answer" 42) }}

{{ define "foo" }}
  {{ printf "The answer is %v." .answer }}
{{ end }}
```

渲染嵌套的节列表：

layouts/home.html

```
<ul>
  {{ template "walk" .Sections }}
</ul>

{{ define "walk" }}
  {{ range . }}
    <li>
      <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
      {{ with .Sections }}
        <ul>
          {{ template "walk" . }}
        </ul>
      {{ end }}
    </li>
  {{ end }}
{{ end }}
```
