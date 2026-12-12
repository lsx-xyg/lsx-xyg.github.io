---
title: "highlight 短代码"
weight: 3
---

# highlight 短代码

使用 `highlight` 短代码把带语法高亮的代码插入到内容中。

## 用法

`highlight` 短代码调用 [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数，用给定的[语言](https://gohugo.io/content-management/syntax-highlighting/#languages)和[选项](#选项)，对其起止标签之间的代码做语法高亮渲染。

对于 Markdown [内容格式](https://gohugo.io/content-management/formats/)，你很少需要 `highlight` 短代码，因为 Hugo 默认就会对围栏代码块应用语法高亮。在 Markdown 中，`highlight` 短代码主要用于高亮**行内代码**。

如果你经常高亮行内代码，可以创建自己的短代码，用更短的名字和预设选项：

`layouts/_shortcodes/hl.html`：

```go
{{ $code := .Inner | strings.TrimSpace }}
{{ $lang := or (.Get 0) "go" }}
{{ $opts := dict "hl_inline" true "noClasses" true }}
{{ transform.Highlight $code $lang $opts }}
```

然后在内容中调用它：

`content/example.md`：

```text
This is some {{</* hl */>}}fmt.Println("inline"){{</* /hl */>}} code.
```

要覆盖 Hugo 内嵌的 `highlight` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/highlight.html)复制到 `layouts/_shortcodes` 目录下的同名文件。

## 参数

`highlight` 短代码接受位置参数。

`LANG`
:   （`string`）要高亮的代码语言。该值不区分大小写。

`OPTIONS`
:   （`string`）零个或多个以逗号分隔的键值对，需用引号包裹。参见[选项](#选项)。键名不区分大小写。你可以在[项目配置](https://gohugo.io/configuration/markup/#highlight)中为每个选项设置默认值。

## 选项

`anchorLineNos`
:   （`bool`）是否把每个行号渲染为 HTML 锚点元素，把外层 `span` 元素的 `id` 属性设为行号。若 `lineNos` 为 `false` 则不相关。默认为 `false`。

`codeFences`
:   （`bool`）是否高亮围栏代码块。默认为 `true`。

`guessSyntax`
:   （`bool`）当 `LANG` 参数为空，或设为一个没有对应[词法分析器](https://gohugo.io/quick-reference/glossary/#lexer)的语言时，是否自动检测语言。如果无法自动检测语言，则回退到纯文本词法分析器。默认为 `false`。

    语法高亮器包含约 300 种语言的词法分析器，但其中只有 5 种实现了自动语言检测。

`hl_Lines`
:   （`string`）要在高亮代码中强调的行的空格分隔列表。要强调第 2、3、4 和 7 行，把该值设为 `2-4 7`。该选项与 `lineNoStart` 选项无关。

`hl_inline`
:   （`bool`）是否在不带包裹容器的情况下渲染高亮代码。默认为 `false`。

`lineAnchors`
:   （`string`）把行号渲染为 HTML 锚点元素时，把该值加在外层 `span` 元素 `id` 属性的前面。当页面包含两个或更多代码块时，这可保证 `id` 属性唯一。若 `lineNos` 或 `anchorLineNos` 为 `false` 则不相关。

`lineNoStart`
:   （`int`）第一行开头显示的数字。若 `lineNos` 为 `false` 则不相关。默认为 `1`。

`lineNos`
:   （`any`）控制行号的显示。默认为 `false`。

    - `true`：启用行号，由 `lineNumbersInTable` 控制。
    - `false`：禁用行号。
    - `inline`：启用内联行号（把 `lineNumbersInTable` 设为 `false`）。
    - `table`：启用基于表格的行号（把 `lineNumbersInTable` 设为 `true`）。

`lineNumbersInTable`
:   （`bool`）是否把高亮代码渲染到含两个单元格的 HTML 表格中。左侧单元格包含行号，右侧单元格包含代码。若 `lineNos` 为 `false` 则不相关。默认为 `true`。

`noClasses`
:   （`bool`）是否使用内联 CSS 样式而不是外部 CSS 文件。默认为 `true`。要使用外部 CSS 文件，请把该值设为 `false`，并用 [`hugo gen chromastyles`](https://gohugo.io/commands/hugo_gen_chromastyles/) 命令生成 CSS 文件：

```text
hugo gen chromastyles --style=github > assets/css/highlight.css
```

    **v0.164.0 新增**

    某些样式提供了独立的浅色与深色配色。用 `--mode` 标志为特定模式生成样式表，用 `--modeSelector` 标志把每个选择器限定在顶层模式类之下（例如 `.dark .chroma`）：

```text
hugo gen chromastyles --style=monokai --mode=light > assets/css/highlight.css
hugo gen chromastyles --style=monokai --mode=dark --modeSelector > assets/css/highlight-dark.css
```

    通过在根元素上添加或移除 `dark` 类来切换深色模式。如果省略 `--mode`，Hugo 会使用该样式的默认模式生成样式表。

    或者，在模板中使用 [`css.ChromaStyles`](https://gohugo.io/functions/css/chromastyles/) 函数生成样式表。

`style`
:   （`string`）应用于高亮代码的 CSS 样式。该值不区分大小写。默认为 `monokai`。参见[语法高亮样式](https://gohugo.io/quick-reference/syntax-highlighting-styles/)。

`tabWidth`
:   （`int`）在高亮代码中，用这个数量的空格替换每个制表符。若 `noClasses` 为 `false` 则不相关。默认为 `4`。

`wrapperClass`
:   （`string`）用于高亮代码最外层元素的类（可多个）。默认为 `highlight`。

## 示例

`content/example.md`：

```text
{{</* highlight go "linenos=inline, hl_Lines=3 6-8" */>}}
package main

import "fmt"

func main() {
    for i := 0; i < 3; i++ {
        fmt.Println("Value of i:", i)
    }
}
{{</* /highlight */>}}
```

你的浏览器会显示为：

```text
1package main
2
3import "fmt"
4
5func main() {
6    for i := 0; i < 3; i++ {
7        fmt.Println("Value of i:", i)
8    }
9}
```

高亮行内代码：

`content/example.md`：

```text
This is some {{</* highlight go "hl_inline=true" */>}}fmt.Println("inline"){{</* /highlight */>}} code.
```

你的浏览器会显示为：

This is some `fmt.Println("inline")` code.
