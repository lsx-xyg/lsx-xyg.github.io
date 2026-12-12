---
title: "Passthrough 渲染钩子"
weight: 7
---

# Passthrough 渲染钩子

创建 passthrough 渲染钩子模板，覆盖 Goldmark Passthrough 扩展捕获的文本片段的渲染。

## 用途

passthrough 渲染钩子是一种 [Markdown 渲染钩子](https://gohugo.io/render-hooks/introduction/)，用于覆盖 passthrough 元素的渲染。可用它把每个元素的原始内容转换为 HTML，例如渲染用 LaTeX 标记语言编写的数学表达式。

Hugo 使用 [Goldmark](https://github.com/yuin/goldmark) 把 Markdown 渲染为 HTML。Goldmark 的 [Passthrough](https://gohugo.io/configuration/markup/#passthrough) 扩展会在带定界符的文本片段中捕获并保留原始 Markdown，包括定界符本身。这些被称为 *passthrough 元素*。没有 passthrough 渲染钩子时，Hugo 会原样渲染 passthrough 元素。

根据你选择的定界符，Hugo 会把 passthrough 元素分类为 *块级（block）* 或 *行内（inline）*。例如：

content/example.md

```
This is a

\[block\]

passthrough element with opening and closing block delimiters.

This is an \(inline\) passthrough element with opening and closing inline delimiters.
```

要启用 Passthrough 扩展，更新项目配置，并为每种 passthrough 元素类型（`block` 或 `inline`）定义开始和结束定界符。例如：

hugo.yaml

```
markup:
  goldmark:
    extensions:
      passthrough:
        delimiters:
          block:
          - - '\['
            - '\]'
          - - $$
            - $$
          inline:
          - - '\('
            - '\)'
        enable: true
```

hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.extensions]
      [markup.goldmark.extensions.passthrough]
        enable = true
        [markup.goldmark.extensions.passthrough.delimiters]
          block = [['\[', '\]'], ['$$', '$$']]
          inline = [['\(', '\)']]
```

hugo.json

```
{
   "markup": {
      "goldmark": {
         "extensions": {
            "passthrough": {
               "delimiters": {
                  "block": [
                     [
                        "\\[",
                        "\\]"
                     ],
                     [
                        "$$",
                        "$$"
                     ]
                  ],
                  "inline": [
                     [
                        "\\(",
                        "\\)"
                     ]
                  ]
               },
               "enable": true
            }
         }
      }
   }
}
```

在上面的例子中有两组 `block` 定界符。你可以在 Markdown 中使用其中任意一组。

Passthrough 扩展常与 MathJax 或 KaTeX 显示引擎配合使用，用于渲染用 LaTeX 标记语言编写的[数学表达式](https://gohugo.io/content-management/mathematics/)。

## 上下文

passthrough 渲染钩子模板接收以下[上下文](https://gohugo.io/quick-reference/glossary/#context)：

`Attributes`
:   （`map`）[Markdown 属性](https://gohugo.io/content-management/markdown-attributes/)，在按如下方式配置项目时可用：

    hugo.yaml

```
markup:
  goldmark:
    parser:
      attribute:
        block: true
```

    hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.parser]
      [markup.goldmark.parser.attribute]
        block = true
```

    hugo.json

```
{
   "markup": {
      "goldmark": {
         "parser": {
            "attribute": {
               "block": true
            }
         }
      }
   }
}
```

    Hugo 为*块级* passthrough 元素填充 `Attributes` 映射。Markdown 属性不适用于*行内*元素。

`Inner`
:   （`string`）passthrough 元素的内部内容，不包括定界符。

`Ordinal`
:   （`int`）passthrough 元素在页面上的从零开始的序号。

`Page`
:   （`page`）对当前页面的引用。

`PageInner`
:   （`page`）当渲染由 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法插入的内容时，对[嵌套页面](https://gohugo.io/render-hooks/introduction/#nested-pages)的引用。否则，对当前页面的引用。

`Position`
:   （[`text.Position`](https://gohugo.io/quick-reference/data-types/#source-position)）passthrough 元素在页面内容中的位置。计算位置可能开销较大，因此只在记录错误或警告时调用此方法。

`Type`
:   （`string`）passthrough 元素类型，为 `block` 或 `inline`。

## 模板选择

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)从 `_markup` 目录中选择 passthrough 渲染钩子模板。把模板命名为 `render-passthrough.html`，可选择在文件名中包含页面种类、自定义布局、输出格式和语言标识符，如 `render-passthrough.rss.xml`。把 `_markup` 目录放在 `layouts` 目录的任意层级，可以把模板限制在给定章节的页面上。

要为给定的 passthrough 元素 [`Type`](https://gohugo.io/render-hooks/passthrough/#type) 使用不同的模板，可把类型附加到基本名称后。Hugo 对其它所有类型使用 `render-passthrough.html`：

```
layouts/
└── _markup/
    ├── render-passthrough-block.html
    └── render-passthrough.html
```

## 示例

要在构建项目时把数学标记渲染为 HTML，而不是在浏览器中用 MathJax 或 KaTeX 渲染，可调用 [`transform.ToMath`](https://gohugo.io/functions/transform/tomath/) 函数：

layouts/\_markup/render-passthrough.html

```
{{- $opts := dict "output" "htmlAndMathml" "displayMode" (eq .Type "block") }}
{{- with try (transform.ToMath .Inner $opts) }}
  {{- with .Err }}
    {{- errorf "Unable to render mathematical markup to HTML using the transform.ToMath function. The KaTeX display engine threw the following error: %s: see %s." . $.Position }}
  {{- else }}
    {{- .Value }}
    {{- $.Page.Store.Set "hasMath" true }}
  {{- end }}
{{- end -}}
```

然后，在 *基础*模板中，有条件地在 `head` 元素内引入 KaTeX CSS。[noop](https://gohugo.io/quick-reference/glossary/#noop) 语句强制 Hugo 在模板用 `Store.Get` 方法检查 `hasMath` 的值之前先渲染内容：

layouts/baseof.html

```
<head>
  {{ $noop := .WordCount }}
  {{ if .Page.Store.Get "hasMath" }}
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.18.4/dist/katex.min.css" integrity="sha384-u1zONI5gPXUx0UKI62c75/zww972y0v2rSK5ZYlVdS6xEuWDeZWUI66v6t1gvlXJ" crossorigin="anonymous">
  {{ end }}
</head>
```
