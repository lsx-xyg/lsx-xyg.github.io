---
title: "Markdown 中的数学公式"
weight: 18
---

# Markdown 中的数学公式

使用 LaTeX 标记在 Markdown 中包含数学方程和表达式。

## 概述

用 [LaTeX](https://www.latex-project.org/) 编写的数学方程和表达式在学术和科学出版物中很常见。你的浏览器通常使用开源 JavaScript 显示引擎（如 [MathJax](https://www.mathjax.org/) 或 [KaTeX](https://katex.org/)）来渲染这种数学标记。

例如，这段 LaTeX 标记：

```
\[
\begin{aligned}
KL(\hat{y} || y) &= \sum_{c=1}^{M}\hat{y}_c \log{\frac{\hat{y}_c}{y_c}} \\
JS(\hat{y} || y) &= \frac{1}{2}(KL(y||\frac{y+\hat{y}}{2}) + KL(\hat{y}||\frac{y+\hat{y}}{2}))
\end{aligned}
\]
```

会被渲染为：

KL(y^∣∣y)=∑c=1My^clog⁡y^cycJS(y^∣∣y)=12(KL(y∣∣y+y^2)+KL(y^∣∣y+y^2))

方程和表达式可以与其他文本行内显示，也可以作为独立块显示。块级呈现也称为"显示"（display）模式。

一个方程或表达式是行内显示还是块级显示，取决于包围数学标记的定界符。定界符成对定义，每对由一个开始定界符和一个结束定界符组成。开始和结束定界符可以相同，也可以不同。

你可以配置 Hugo 使用 MathJax 或 KaTeX 显示引擎在客户端渲染数学标记，也可以在构建项目时用 [`transform.ToMath`](https://gohugo.io/functions/transform/tomath/) 函数渲染标记。本页描述第一种方法。

## 设置

按照以下说明，用 LaTeX 标记在 Markdown 中包含数学方程和表达式。

**第 1 步**
:   在项目配置中启用并配置 Goldmark 的 [passthrough 扩展](https://gohugo.io/configuration/markup/#passthrough)。passthrough 扩展会在带定界符的文本片段中保留原始 Markdown，包括定界符本身。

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
params:
  math: true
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
[params]
  math = true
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
   },
   "params": {
      "math": true
   }
}
```

    上面的配置会在每个页面上启用数学渲染，除非你在 front matter 中把 `math` 参数设为 `false`。要按需启用数学渲染，可在项目配置中把 `math` 参数设为 `false`，并在 front matter 中把 `math` 参数设为 `true`。在 *基础*模板中使用此参数，如[第 3 步](https://gohugo.io/content-management/mathematics/#step-3)所示。

    上面的配置排除了使用 `$...$` 定界符对来表示行内方程。虽然你可以把这个定界符对添加到配置和 JavaScript 中，但在数学上下文之外使用 `$` 符号时必须双重转义，以避免意外的格式化。

    详见[行内定界符](https://gohugo.io/content-management/mathematics/#inline-delimiters)一节。

    要禁用行内片段的 passthrough，可从配置中省略 `inline` 键：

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
```

    hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.extensions]
      [markup.goldmark.extensions.passthrough]
        [markup.goldmark.extensions.passthrough.delimiters]
          block = [['\[', '\]'], ['$$', '$$']]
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
                  ]
               }
            }
         }
      }
   }
}
```

    你可以定义自己的开始和结束定界符，只要它们与[第 2 步](https://gohugo.io/content-management/mathematics/#step-2)中设置的定界符匹配即可。

    hugo.yaml

```
markup:
  goldmark:
    extensions:
      passthrough:
        delimiters:
          block:
          - - '@@'
            - '@@'
          inline:
          - - '@'
            - '@'
```

    hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.extensions]
      [markup.goldmark.extensions.passthrough]
        [markup.goldmark.extensions.passthrough.delimiters]
          block = [['@@', '@@']]
          inline = [['@', '@']]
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
                        "@@",
                        "@@"
                     ]
                  ],
                  "inline": [
                     [
                        "@",
                        "@"
                     ]
                  ]
               }
            }
         }
      }
   }
}
```

**第 2 步**
:   创建一个 *partial* 模板来加载 MathJax 或 KaTeX。下面的例子加载 MathJax，或者你可以按[引擎](https://gohugo.io/content-management/mathematics/#engines)一节所述使用 KaTeX。

    layouts/\_partials/math.html

```
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@4/tex-mml-chtml.js"></script>

<script>
  MathJax = {
    tex: {
      displayMath: [['\\[', '\\]'], ['$$', '$$']],  // block
      inlineMath: [['\\(', '\\)']]                  // inline
    },
    loader:{
      load: ['ui/safe']
    },
  };
</script>
```

    上面的定界符必须与项目配置中的定界符匹配。

**第 3 步**
:   在 *基础*模板中有条件地调用 *partial* 模板。

    layouts/baseof.html

```
<head>
  {{ if .Param "math" }}
    {{ partialCached "math.html" . }}
  {{ end }}
</head>
```

    上面的例子会在你把 front matter 中的 `math` 参数设为 `true` 时加载 *partial* 模板。如果你没有在 front matter 中设置 `math` 参数，条件语句会回退到项目配置中的 `math` 参数。

**第 4 步**
:   如果你在项目配置中把 `math` 参数设为 `false`，就必须在 front matter 中把 `math` 参数设为 `true`。例如：

    content/math-examples.md

    yaml

    toml

    json

```
---
date: 2024-01-24T18:09:49-08:00
params:
  math: true
title: Math examples
---
```

```
+++
date = 2024-01-24T18:09:49-08:00
title = 'Math examples'
[params]
  math = true
+++
```

```
{
   "date": "2024-01-24T18:09:49-08:00",
   "params": {
      "math": true
   },
   "title": "Math examples"
}
```

**第 5 步**
:   用 LaTeX 标记在 Markdown 中包含数学方程和表达式。

    content/math-examples.md

```
This is an inline \(a^*=x-b^*\) equation.

These are block equations:

\[a^*=x-b^*\]

\[ a^*=x-b^* \]

\[
a^*=x-b^*
\]

These are also block equations:

$$a^*=x-b^*$$

$$ a^*=x-b^* $$

$$
a^*=x-b^*
$$
```

## 行内定界符

上面的配置、JavaScript 和例子对行内方程使用 `\(...\)` 定界符对。`$...$` 定界符对是常见的替代方案，但如果你在数学上下文之外使用 `$` 符号，使用它可能导致意外的格式化。

如果你把 `$...$` 定界符对添加到配置和 JavaScript 中，在数学上下文之外使用 `$` 符号时必须双重转义，以避免意外的格式化。例如：

```
I will give you \\$2 if you can solve $y = x^2$.
```

如果你对行内方程使用 `$...$` 定界符对，并且偶尔在数学上下文之外使用 `$` 符号，则必须使用 MathJax 而不是 KaTeX，以避免[这个 KaTeX 限制](https://github.com/KaTeX/KaTeX/issues/437)导致的意外格式化。

## 引擎

MathJax 和 KaTeX 都是开源 JavaScript 显示引擎。

要使用 KaTeX 代替 MathJax，把[第 2 步](https://gohugo.io/content-management/mathematics/#step-2)中的 *partial* 模板替换为：

layouts/\_partials/math.html

```
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.18.4/dist/katex.min.css" integrity="sha384-u1zONI5gPXUx0UKI62c75/zww972y0v2rSK5ZYlVdS6xEuWDeZWUI66v6t1gvlXJ" crossorigin="anonymous">

<script defer src="https://cdn.jsdelivr.net/npm/katex@0.18.4/dist/katex.min.js" integrity="sha384-ykMNcWQhhTUb0YV9SPpPUFURHZ+tWmubkakGBP+OgNK/UXdO2gtzglWx0Rj9hnO3" crossorigin="anonymous"></script>

<script defer src="https://cdn.jsdelivr.net/npm/katex@0.18.4/dist/contrib/auto-render.min.js" integrity="sha384-bjyGPfbij8/NDKJhSGZNP/khQVgtHUE5exjm4Ydllo42FwIgYsdLO2lXGmRBf5Mz" crossorigin="anonymous"
        onload="renderMathInElement(document.body);"></script>

<script>
  document.addEventListener("DOMContentLoaded", function() {
    renderMathInElement(document.body, {
      delimiters: [
        {left: '\\[', right: '\\]', display: true},   // block
        {left: '$$', right: '$$', display: true},     // block
        {left: '\\(', right: '\\)', display: false},  // inline
      ],
      throwOnError : false
    });
  });
</script>
```

上面的定界符必须与项目配置中的定界符匹配。

## 化学

MathJax 和 KaTeX 都提供对化学方程式的支持。例如：

```
$$C_p[\ce{H2O(l)}] = \pu{75.3 J // mol K}$$
```

如上面[第 2 步](https://gohugo.io/content-management/mathematics/#step-2)所示，MathJax 无需额外配置即可支持化学方程式。要为 KaTeX 添加化学支持，请按 KaTeX [文档](https://katex.org/docs/libs)启用 mhchem 扩展。
