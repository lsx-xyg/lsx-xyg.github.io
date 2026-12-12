---
title: "transform.Highlight"
weight: 3
---

# transform.Highlight

返回用语法高亮器渲染后的给定代码。

语法
:   transform.Highlight CODE [LANG] [OPTIONS]

返回值
:   template.HTML

别名
:   highlight

## 用法

`transform.Highlight` 函数返回用语法高亮器渲染后的给定代码。它使用 [`alecthomas/chroma`](https://github.com/alecthomas/chroma) 包，根据给定的代码、[语言](https://gohugo.io/content-management/syntax-highlighting/#languages)和[选项](https://gohugo.io/functions/transform/highlight/#options-1)生成带语法高亮的 HTML。

Hugo 会在内存中缓存结果，因此构建期间用相同参数多次调用该函数的开销很小。

要判断语法高亮器是否支持某种语言，请使用 [`transform.CanHighlight`](https://gohugo.io/functions/transform/canhighlight/) 函数。

## 参数

`CODE`
:   （`string`）要高亮的代码。

`LANG`
:   （`string`）要高亮的代码的[语言](https://gohugo.io/content-management/syntax-highlighting/#languages)。如果在 `OPTIONS` 映射中设置了语言，则本参数可省略。

`OPTIONS`
:   （`map` 或 `string`）一个映射，或逗号分隔的键值对字符串。参见[选项](#选项)。键名不区分大小写。可以在[项目配置](https://gohugo.io/configuration/markup/#highlight)中为每个选项设置默认值。

## 选项

该函数接受一个选项映射。

`anchorLineNos`
:   （`bool`）是否把每个行号渲染为 HTML 锚点元素，把外层 `span` 元素的 `id` 属性设为该行号。若 `lineNos` 为 `false` 则此项无效。默认 `false`。

`codeFences`
:   （`bool`）是否高亮围栏代码块。默认 `true`。

`guessSyntax`
:   （`bool`）当 `LANG` 参数为空，或所指定的语言没有对应的[词法分析器](https://gohugo.io/quick-reference/glossary/#lexer)时，是否自动检测语言。无法自动检测时回退到纯文本词法分析器。默认 `false`。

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
:   （`string`）覆盖 `CODE` 参数。

`type`
:   [v0.162.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.162.0)
:   （`string`）设置或覆盖 `LANG` 参数。

## 示例

不带选项：

```
{{ $input := `fmt.Println("Hello World!")` }}
{{ transform.Highlight $input "go" }}
```

选项以字符串形式给出：

```
{{ $input := `console.log('Hello World!');` }}
{{ $lang := "js" }}
{{ transform.Highlight $input $lang "lineNos=table, style=api" }}
```

选项以映射形式给出：

```
{{ $input := `echo "Hello World!"` }}
{{ $lang := "bash" }}
{{ $opts := dict "lineNos" "table" "style" "dracula" }}
{{ transform.Highlight $input $lang $opts }}
```

在选项映射中设置语言：

```
{{ $input := `print("Hello World!")` }}
{{ $opts := dict "type" "python" "style" "dracula" }}
{{ transform.Highlight $input $opts }}
```
