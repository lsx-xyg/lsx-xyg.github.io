---
title: "partials.Include"
weight: 1
---

# partials.Include

执行给定的局部模板并返回结果，可选择传入上下文。

语法
:   partials.Include NAME [CONTEXT]

返回值
:   any

别名
:   partial

## 用法

`partials.Include` 函数执行给定的局部模板并返回结果，可选择传入上下文。如果局部模板中含有 [`return`](https://gohugo.io/functions/go-template/return/) 语句，结果就是该语句给出的值；否则结果是渲染输出，其类型依局部模板的输出格式为 `template.HTML` 或 `string`。

该函数不会写入页面，只返回结果，由调用它的模板负责输出。如果把结果赋给变量，在你输出该变量之前 Hugo 不会打印任何内容。

有 `return` 语句时，函数可以返回任意数据类型；没有时，局部模板输出格式的 [`isPlainText`](https://gohugo.io/configuration/output-formats/#isplaintext) 设置决定渲染输出的类型：

- 若 `isPlainText` 为 `false`，Hugo 用 Go 的 [`html/template`](https://pkg.go.dev/html/template) 包解析模板，函数返回 `template.HTML` 值。该类型把输出标记为安全 HTML，调用模板输出时不再转义。细节见[安全类型](https://gohugo.io/quick-reference/data-types/#safe-types)。
- 若 `isPlainText` 为 `true`，Hugo 用 Go 的 [`text/template`](https://pkg.go.dev/text/template) 包解析模板，函数返回 `string` 值。若你在 HTML 模板中调用该局部模板，Hugo 会转义其输出。

默认情况下，`json`、`csv`、`css` 等输出格式的 `isPlainText` 为 `true`，`html`、`rss`、`sitemap` 为 `false`。任何输出格式都可以修改这一设置，包括你[自行创建](https://gohugo.io/configuration/output-formats/#create-an-output-format)的格式。

局部模板不感知上下文：Hugo 会忽略当前页面的输出格式，改用局部模板的文件扩展名判断其输出格式。如果扩展名不对应任何输出格式，Hugo 把该局部模板按 HTML 处理。例如在默认输出格式配置下，即使从 JSON 模板中调用，`partials.Include "foo.json"` 返回 `string`，而 `partials.Include "foo.html"` 返回 `template.HTML` 值。

## 参数

`NAME`
:   （`string`）局部模板的路径，相对于 `layouts/_partials` 目录。
:   自 v0.167.0 起可用
:   在局部模板内部，Hugo 会把以 `./` 或 `../` 开头的路径解析为相对于调用方局部模板所在目录的路径。只有局部模板内部支持相对路径；从其他模板使用相对路径，或路径解析结果落在 `layouts/_partials` 目录之外，都会导致构建失败。

`CONTEXT`
:   （`any`）传给局部模板的上下文，例如页面、页面集合、标量值、切片或映射。省略该参数时，局部模板内的上下文为 `nil`。

## 示例

把当前页面作为上下文传入：

```
{{ partials.Include "breadcrumbs.html" . }}
```

局部模板不需要访问当前页面时，省略上下文：

```
{{ partials.Include "footer.html" }}
```

把结果赋给变量，稍后再输出：

```
{{ $footer := partials.Include "footer.html" . }}
{{ $footer }}
```

从局部模板返回值，判断一个数字是奇数还是偶数：

layouts/\_partials/parity.html

```
{{ if math.ModBool . 2 }}
  {{ return "even" }}
{{ end }}
{{ return "odd" }}
```

```
{{ partials.Include "parity.html" 42 }} → even
```

把当前页面和三个标量值放在映射中传入：

```
{{ $ctx := dict
  "page" .
  "name" "John Doe"
  "major" "Finance"
  "gpa" 4.0
}}
{{ partials.Include "render-student-info.html" $ctx }}
```

layouts/\_partials/render-student-info.html

```
<p>{{ .name }} is majoring in {{ .major }}.</p>
<p>Their grade point average is {{ .gpa }}.</p>
<p>See <a href="{{ .page.RelPermalink }}">details.</a></p>
```

在 `layouts/_partials/cards/card.html` 内部，用相对路径调用同级和上级局部模板：

layouts/\_partials/cards/card.html

```
{{ partials.Include "./image.html" . }}
{{ partials.Include "../footer.html" . }}
```
