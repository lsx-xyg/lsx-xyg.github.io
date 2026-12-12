---
title: "return"
weight: 13
---

# return

终止当前模板的执行；在局部模板中使用时，还会返回给定的值（如果有）。

语法
:   return [VALUE]

返回值
:   any

## 用法

`return` 语句终止当前模板的执行；在*局部*模板中使用时，还会返回给定的值（如果有）。它是对 Go [`text/template`](https://pkg.go.dev/text/template) 包的非标准扩展。该语句只终止当前模板的执行，调用它的模板会继续执行。

新增于 [v0.166.0](https://github.com/gohugoio/hugo/releases/tag/v0.166.0)

在此前的版本中，`return` 语句只支持在局部模板内使用，每个模板限一条，且无论位于哪个逻辑块中都会被执行。现在 `return` 遵循正常的流程控制：可以在任何模板、任何位置使用任意多次，Hugo 只在执行到它时才执行。

在*局部*模板中，`return` 语句可以返回任意数据类型的值，例如 [`bool`](https://gohugo.io/quick-reference/glossary/#bool)、[`float`](https://gohugo.io/quick-reference/glossary/#float)、[`int`](https://gohugo.io/quick-reference/glossary/#int)、[`map`](https://gohugo.io/quick-reference/glossary/#map)、[`resource`](https://gohugo.io/quick-reference/glossary/#resource)、[`slice`](https://gohugo.io/quick-reference/glossary/#slice) 或 [`string`](https://gohugo.io/quick-reference/glossary/#string)。返回值时，Hugo 会丢弃 `return` 语句之前渲染的所有输出。在其他类型的模板中使用带值的 `return` 语句会导致构建失败。

使用不带值的 `return` 语句，可在任意类型的模板中停止当前模板的执行，例如页面是草稿或某项校验未通过时。

`return` 语句必须是管道中的最后一条命令。例如下面的代码会导致构建失败：

```
{{ return "even" | strings.ToUpper }}
```

## 示例

本示例定义一个返回字符串值的*局部*模板，然后从*页面*模板中调用它：

layouts/_partials/parity.html

```
{{ if math.ModBool . 2 }}
  {{ return "even" }}
{{ end }}
{{ return "odd" }}
```

layouts/single.html

```
{{ partial "parity.html" 42 }} → even
```

一个*局部*模板，返回某节中第一个带有封面图的页面的封面图：

layouts/_partials/section-cover.html

```
{{ range .Pages }}
  {{ with .Resources.GetMatch "cover.*" }}
    {{ return . }}
  {{ end }}
{{ end }}
```

layouts/section.html

```
{{ with partial "section-cover.html" . }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

页面是草稿时停止执行*页面*模板：

layouts/single.html

```
<h2>{{ .Title }}</h2>
{{ if .Draft }}
  <p>This article is a draft.</p>
  {{ return }}
{{ end }}
{{ .Content }}
```

在每次校验失败后停止执行*短代码*模板，避免层层嵌套的条件块：

layouts/_shortcodes/img.html

```
{{ if not (.Get "src") }}
  {{ errorf "The %q shortcode requires a src argument. See %s" .Name .Position }}
  {{ return }}
{{ end }}

{{ if not (.Get "alt") }}
  {{ errorf "The %q shortcode requires an alt argument. See %s" .Name .Position }}
  {{ return }}
{{ end }}

<img src="{{ .Get "src" }}" alt="{{ .Get "alt" }}">
```
