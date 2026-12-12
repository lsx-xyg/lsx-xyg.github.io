---
title: "transform.ToMath"
weight: 12
---

# transform.ToMath

返回把 LaTeX 语法书写的数学标记渲染为 HTML 的结果。

语法
:   transform.ToMath INPUT [OPTIONS]

返回值
:   template.HTML

## 用法

`transform.ToMath` 函数返回把以 LaTeX 语法书写的数学标记渲染为 HTML 的结果。Hugo 内置了 [KaTeX](https://katex.org/) 渲染引擎的实例，无需另外安装。

可以在[直通（passthrough）渲染钩子](https://gohugo.io/render-hooks/passthrough/)中调用本函数，在构建站点时渲染数学标记，而不必在客户端用 MathJax 或 KaTeX 渲染。

Hugo 会把结果缓存到内存和 [`misc`](https://gohugo.io/configuration/caches/#misc) 文件缓存中，因此即使跨多次构建，用相同参数多次调用该函数的开销也很小。

默认情况下，Hugo 把数学标记渲染为 [MathML](https://developer.mozilla.org/en-US/docs/Web/MathML)，显示结果不需要任何 CSS。

若要同时兼顾渲染质量与可访问性，请把 [`output`](#output) 选项设为 `htmlAndMathml`。这种方式需要引入 KaTeX 样式表，详见 `output` 选项的说明。

### 错误处理

有三种处理错误的方式：

1. 让 KaTeX 抛出错误并中止构建。这是默认行为。
2. 把 [`throwOnError`](#throwonerror) 选项设为 `false`，让 KaTeX 把表达式渲染为错误标记而不是抛出错误。
3. 在模板中处理错误，参见[示例](#示例)中的渲染钩子写法。

### 化学式

[v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)

也可以用 `transform.ToMath` 函数渲染化学方程式，此时使用 [`mhchem`](https://mhchem.github.io/MathJax-mhchem/) 包提供的 `\ce` 和 `\pu` 函数。

```
$$C_p[\ce{H2O(l)}] = \pu{75.3 J // mol K}$$
```

## 选项

`transform.ToMath` 函数接受一个选项映射，这些选项是 KaTeX [渲染选项](https://katex.org/docs/options.html)的子集。

`displayMode`
:   （`bool`）是否以块级（display）模式而非行内模式渲染。默认 `false`。

`errorColor`
:   （`string`）错误信息的颜色，以 RGB [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)表示。默认 `#cc0000`。

`fleqn`
:   （`bool`）是否左对齐渲染并保留 2em 左边距。默认 `false`。

`macros`
:   （`map`）数学表达式中可用的宏映射。默认 `{}`。

```
{{ $macros := dict
  "\\addBar" "\\bar{#1}"
  "\\bold" "\\mathbf{#1}"
}}
{{ $opts := dict "macros" $macros }}
{{ transform.ToMath "\\addBar{y} + \\bold{H}" $opts }}
```

`minRuleThickness`
:   （`float`）分数线的最小粗细，单位为 `em`。默认 `0.04`。

`output`
:   （`string`）输出的标记语言，取值为 `html`、`mathml` 或 `htmlAndMathml`。默认 `mathml`。

    使用 `html` 或 `htmlAndMathml` 时，必须在*基础*模板的 `head` 元素中引入 KaTeX 样式表。

```
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.18.4/dist/katex.min.css" integrity="sha384-u1zONI5gPXUx0UKI62c75/zww972y0v2rSK5ZYlVdS6xEuWDeZWUI66v6t1gvlXJ" crossorigin="anonymous">
```

`strict`
:   [v0.147.6 新增](https://github.com/gohugoio/hugo/releases/tag/v0.147.6)
:   （`string`）控制 KaTeX 如何处理那些提供便利但未获官方支持的 LaTeX 特性，取值为 `error`、`ignore` 或 `warn`。默认 `error`。

    - `error`：遇到便利但不受支持的 LaTeX 特性时抛出错误。
    - `ignore`：允许使用便利但不受支持的特性，不给出任何提示。
    - `warn`：[v0.147.7 新增](https://github.com/gohugoio/hugo/releases/tag/v0.147.7)。遇到便利但不受支持的 LaTeX 特性时输出警告。

    错误码 `newLineInDisplayMode` 用于标记在数组或表格环境之外、块级模式中使用 `\\` 或 `\newline` 的情况；尽管这种做法本身值得商榷，该错误码被有意设计为不抛出错误。

`throwOnError`
:   （`bool`）当 KaTeX 遇到不支持的命令或非法 LaTeX 时，是否抛出 `ParseError`。默认 `true`。

## 示例

```
{{ transform.ToMath "c = \\pm\\sqrt{a^2 + b^2}" }}
```

渲染为 HTML 和 MathML：

```
{{ $opts := dict "output" "htmlAndMathml" }}
{{ transform.ToMath "c = \\pm\\sqrt{a^2 + b^2}" $opts }}
```

在直通渲染钩子中，于模板内处理错误：

第 1 步
:   在项目配置中启用并配置 Goldmark 的[直通扩展](https://gohugo.io/configuration/markup/#passthrough)。直通扩展会原样保留分隔片段内的 Markdown 源码，包括分隔符本身。

    `hugo.yaml`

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

    `hugo.toml`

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

    `hugo.json`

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

    上面的配置排除了 `$...$` 这一对行内公式分隔符。虽然可以把这对分隔符加入配置，但在数学语境之外使用 `$` 时必须双重转义，以免产生非预期的格式。

第 2 步
:   创建一个直通渲染钩子，用于捕获并渲染 LaTeX 标记。

    `layouts/_markup/render-passthrough.html`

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

第 3 步
:   在*基础*模板中，按条件把 KaTeX CSS 引入 `head` 元素。

    `layouts/baseof.html`

```
{{ with .Store.Get "hasMath" }}
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.18.4/dist/katex.min.css" integrity="sha384-u1zONI5gPXUx0UKI62c75/zww972y0v2rSK5ZYlVdS6xEuWDeZWUI66v6t1gvlXJ" crossorigin="anonymous">
{{ end }}
```
