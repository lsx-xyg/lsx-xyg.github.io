---
title: "transform.HighlightCodeBlock"
weight: 4
---

# transform.HighlightCodeBlock

在代码块渲染钩子中，返回从上下文收到的高亮代码。

语法
:   transform.HighlightCodeBlock CONTEXT [OPTIONS]

返回值
:   highlight.HighlightResult

## 用法

`transform.HighlightCodeBlock` 函数在[代码块渲染钩子](https://gohugo.io/render-hooks/code-blocks/)中，返回从上下文收到的高亮代码。它使用 [`alecthomas/chroma`](https://github.com/alecthomas/chroma) 包生成带语法高亮的 HTML。本函数只能在代码块渲染钩子内使用。

Hugo 会在内存中缓存结果，因此构建期间用相同选项高亮同一段代码的开销很小。

要判断语法高亮器是否支持某种语言，请使用 [`transform.CanHighlight`](https://gohugo.io/functions/transform/canhighlight/) 函数。

本函数返回一个 `HighlightResult` 对象，它有两个方法：

`Wrapped`
:   （`template.HTML`）返回包裹在 `div`、`pre` 和 `code` 元素中的高亮代码。这与 [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 函数的返回值完全相同。

`Inner`
:   （`template.HTML`）返回不带任何外层元素的高亮代码，便于自行添加外层容器。

## 参数

`CONTEXT`
:   （`hooks.CodeblockContext`）传入代码块渲染钩子的[上下文](https://gohugo.io/render-hooks/code-blocks/#context)。

`OPTIONS`
:   （`map`）键值对映射。参见[选项](#选项)。键名不区分大小写。

## 选项

该函数接受一个选项映射。

`anchorLineNos`
:   （`bool`）是否把每个行号渲染为 HTML 锚点元素，把外层 `span` 元素的 `id` 属性设为该行号。若 `lineNos` 为 `false` 则此项无效。默认 `false`。

`codeFences`
:   （`bool`）是否高亮围栏代码块。默认 `true`。

`guessSyntax`
:   （`bool`）当代码块未指定语言，或所指定的语言没有对应的[词法分析器](https://gohugo.io/quick-reference/glossary/#lexer)时，是否自动检测语言。无法自动检测时回退到纯文本词法分析器。默认 `false`。

    语法高亮器内置约 300 种语言的词法分析器，但其中只有 5 种实现了自动语言检测。

`hl_Lines`
:   （`string`）在高亮代码中要强调的行号，以空格分隔。要强调第 2、3、4、7 行，把该值设为 `2-4 7`。本选项与 `lineNoStart` 选项互不影响。

`hl_inline`
:   （`bool`）是否渲染不带外层容器的高亮代码。默认 `false`。

`lineAnchors`
:   （`string`）把行号渲染为 HTML 锚点元素时，在该前缀后接行号作为外层 `span` 元素的 `id` 属性。当一个页面包含两个或更多代码块时，这能保证 `id` 属性唯一。若 `lineNos` 或 `anchorLineNos` 为 `false` 则此项无效。

`lineNoStart`
:   （`int`）第一行显示的行号。若 `lineNos` 为 `false` 则此项无效。默认 `1`。

`lineNos`
:   （`any`）控制行号的显示方式。默认 `false`。

    - `true`：显示行号，具体形式由 `lineNumbersInTable` 决定。
    - `false`：不显示行号。
    - `inline`：显示行内行号（把 `lineNumbersInTable` 设为 `false`）。
    - `table`：显示表格形式的行号（把 `lineNumbersInTable` 设为 `true`）。

`lineNumbersInTable`
:   （`bool`）是否把高亮代码渲染为含两个单元格的 HTML 表格，左侧单元格放行号，右侧单元格放代码。若 `lineNos` 为 `false` 则此项无效。默认 `true`。

`noClasses`
:   （`bool`）是否使用内联 CSS 样式而非外部 CSS 文件。默认 `true`。若要用外部 CSS 文件，把该值设为 `false`，并用 [`hugo gen chromastyles`](https://gohugo.io/commands/hugo_gen_chromastyles/) 命令生成 CSS 文件：

```
hugo gen chromastyles --style=github > assets/css/highlight.css
```

    [v0.164.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.164.0)

    部分样式提供独立的浅色与深色配色。使用 `--mode` 标志生成特定模式的样式表，使用 `--modeSelector` 标志把每个选择器限定在顶层模式类之下（例如 `.dark .chroma`）：

```
hugo gen chromastyles --style=monokai --mode=light > assets/css/highlight.css
hugo gen chromastyles --style=monokai --mode=dark --modeSelector > assets/css/highlight-dark.css
```

    在根元素上添加或移除 `dark` 类即可切换深色模式。若省略 `--mode`，Hugo 按该样式的默认模式生成样式表。

    也可以在模板中用 [`css.ChromaStyles`](https://gohugo.io/functions/css/chromastyles/) 函数生成样式表。

`style`
:   （`string`）应用于高亮代码的 CSS 样式。该值不区分大小写。默认 `monokai`。参见[语法高亮样式](https://gohugo.io/quick-reference/syntax-highlighting-styles/)。

`tabWidth`
:   （`int`）用多少个空格替换高亮代码中的制表符。若 `noClasses` 为 `false` 则此项无效。默认 `4`。

`wrapperClass`
:   （`string`）高亮代码最外层元素使用的类名。默认 `highlight`。

`code`
:   [v0.162.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.162.0)
:   （`string`）覆盖 `CONTEXT` 参数中 [`Inner`](https://gohugo.io/render-hooks/code-blocks/#inner) 的值。

`type`
:   [v0.162.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.162.0)
:   （`string`）覆盖 `CONTEXT` 参数中 [`Type`](https://gohugo.io/render-hooks/code-blocks/#type) 的值。

## 示例

默认用法：

```
{{ $result := transform.HighlightCodeBlock . }}
{{ $result.Wrapped }}
```

覆盖默认选项：

```
{{ $opts := merge .Options (dict "lineNos" true) }}
{{ $result := transform.HighlightCodeBlock . $opts }}
{{ $result.Wrapped }}
```

当语法高亮器不支持某种语言时，替换为另一种语言：

```
{{ $opts := dict }}
{{ if not (transform.CanHighlight .Type) }}
  {{ $opts = dict "type" "text" }}
{{ end }}
{{ $result := transform.HighlightCodeBlock . $opts }}
{{ $result.Wrapped }}
```
