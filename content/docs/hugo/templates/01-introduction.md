---
title: "模板简介"
weight: 1
---

# 模板简介

Hugo 模板语法简介。

*模板*是位于[*统一文件系统*](https://gohugo.io/quick-reference/glossary/#unified-file-system)的 `layouts` 目录中、包含[*模板动作*](https://gohugo.io/quick-reference/glossary/#template-action)的文件。

模板使用[变量](https://gohugo.io/templates/introduction/#variables)、[函数](https://gohugo.io/functions/)和[方法](https://gohugo.io/methods/)将你的内容、资源和数据转换为已发布的页面。

Hugo 使用 Go 的 [`text/template`](https://pkg.go.dev/text/template) 和 [`html/template`](https://pkg.go.dev/html/template) 包。

`text/template` 包实现了数据驱动的模板，用于生成文本输出；`html/template` 包实现了数据驱动的模板，用于生成可防止代码注入的 HTML 输出。

默认情况下，Hugo 在渲染 HTML 文件时使用 `html/template` 包。

例如，下面的 HTML 模板初始化 `$v1` 和 `$v2` 变量，然后在一个 HTML 段落中显示它们及其乘积。

```
{{ $v1 := 6 }}
{{ $v2 := 7 }}
<p>The product of {{ $v1 }} and {{ $v2 }} is {{ mul $v1 $v2 }}.</p>
```

虽然 HTML 模板最常见，但你可以为任何[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)创建模板，包括 CSV、JSON、RSS 和纯文本。

## 上下文

在创建模板之前，需要理解的最重要概念是*上下文*，即传递给每个模板的数据。这些数据可能是一个简单的值，但更常见的是[对象](https://gohugo.io/quick-reference/glossary/#object)及其关联的[方法](https://gohugo.io/quick-reference/glossary/#method)。

例如，一个*页面*模板接收一个 `Page` 对象，而 `Page` 对象提供了返回数值或执行操作的方法。

### 当前上下文

在模板中，点号（`.`）表示当前上下文。

layouts/page.html

```
<h2>{{ .Title }}</h2>
```

在上面的例子中，点号表示 `Page` 对象，我们调用它的 [`Title`](https://gohugo.io/methods/page/title/) 方法来返回[front matter](https://gohugo.io/content-management/front-matter/)中定义的标题。

当前上下文可能在模板内部发生变化。例如，在模板顶部上下文可能是一个 `Page` 对象，但我们在 [`range`](https://gohugo.io/functions/go-template/range/) 或 [`with`](https://gohugo.io/functions/go-template/with/) 块内将上下文重新绑定到另一个值或对象。

layouts/page.html

```
<h2>{{ .Title }}</h2>

{{ range slice "foo" "bar" }}
  <p>{{ . }}</p>
{{ end }}

{{ with "baz" }}
  <p>{{ . }}</p>
{{ end }}
```

在上面的例子中，当我们遍历[切片](https://gohugo.io/quick-reference/glossary/#slice)时，上下文随之变化。第一次迭代时上下文是 "foo"，第二次迭代时上下文是 "bar"。在 `with` 块内部，上下文是 "baz"。Hugo 将上述模板渲染为：

```
<h2>My Page Title</h2>
<p>foo</p>
<p>bar</p>
<p>baz</p>
```

### 模板上下文

在 `range` 或 `with` 块内，你可以通过在点号前加美元符号（`$`）来访问传递给模板的上下文：

layouts/page.html

```
{{ with "foo" }}
  <p>{{ $.Title }} - {{ . }}</p>
{{ end }}
```

Hugo 将其渲染为：

```
<p>My Page Title - foo</p>
```

在继续阅读之前，请务必透彻理解*上下文*的概念。新手最常犯的模板错误都与上下文有关。

## 动作

在上面的例子中，成对出现的左、右花括号表示模板动作的开始和结束——模板动作是模板中的数据求值或控制结构。

模板动作可以包含字面量（[布尔值](https://gohugo.io/quick-reference/glossary/#boolean)、[字符串](https://gohugo.io/quick-reference/glossary/#string)、[整数](https://gohugo.io/quick-reference/glossary/#integer)和[浮点数](https://gohugo.io/quick-reference/glossary/#float)）、[当前上下文](https://gohugo.io/templates/introduction/#current-context)、[变量](https://gohugo.io/templates/introduction/#variables)、[函数](https://gohugo.io/templates/introduction/#functions)、[方法](https://gohugo.io/templates/introduction/#methods)以及 [`nil`](https://gohugo.io/templates/introduction/#nil) 关键字。

layouts/page.html

```
{{ $convertToLower := true }}
{{ if $convertToLower }}
  <h2>{{ strings.ToLower .Title }}</h2>
{{ end }}
```

上面的例子包含以下元素：

- `$convertToLower` 是一个变量
- `true` 是一个布尔字面量
- `if` 是控制结构的开始
- `strings.ToLower` 是一个将所有字符转换为小写的函数
- `Title` 是 `Page` 对象上的一个方法
- `end` 是控制结构的结束

当 Hugo 执行一个动作时，它要么向输出打印一个值，要么什么都不打印：

- 求值得到一个值的动作会打印该值。例如，`{{ "hello" }}` 打印 `hello`，上例中的 `{{ strings.ToLower .Title }}` 以小写形式打印页面标题。
- 给变量赋值的动作（如 `{{ $convertToLower := true }}`）什么都不打印。
- 开始或结束控制结构的动作（如 `{{ if $convertToLower }}` 或 `{{ end }}`）什么都不打印。

Hugo 将上述例子渲染为：

```
    <h2>my page title</h2>
```

### 空白

上一个例子的渲染输出中包含空行和缩进，它们来自模板动作周围的空白。要移除这些空白，可使用带连字符的模板动作定界符：

layouts/page.html

```
{{- $convertToLower := true -}}
{{- if $convertToLower -}}
  <h2>{{ strings.ToLower .Title }}</h2>
{{- end -}}
```

Hugo 将其渲染为：

```
<h2>my page title</h2>
```

空白包括空格、水平制表符、回车符和换行符。

HTML 输出中的空白通常是无害的，但在以下情况下可能会改变结果：

- 在 `a` 和 `span` 等行内元素之间，空白会被渲染为可见的空格。
- 在 `pre` 元素内，浏览器会保留空白。
- 在以[Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)调用的*短代码*模板中，Hugo 会把输出当作 Markdown 渲染。缩进四个或更多空格的行可能变成代码块，而空行会结束一个 HTML 块。

### 引号字符

Hugo 模板使用不同的引号字符来定义文本和字符的处理方式。

双引号用于[解释型字符串字面量](https://gohugo.io/quick-reference/glossary/#interpreted-string-literal)。这些字面量把反斜杠解释为特殊指令：

```
{{ "Hello world\u0021" }} → Hello world!
```

反引号用于[原始字符串字面量](https://gohugo.io/quick-reference/glossary/#raw-string-literal)。这些字面量忽略反斜杠，逐字对待每个字符：

```
{{ `Hello world\u0021` }} → Hello world\u0021
```

单引号用于 [rune 字面量](https://gohugo.io/quick-reference/glossary/#rune-literal)。与字符串不同，这些字面量用数值形式的 Unicode 值表示单个字符：

```
{{ '!' }} → 33
```

实际上，你在模板代码中几乎（如果说有的话）不会用到 rune 字面量。它们最常用于底层编程；在 Hugo 模板中，你几乎总是需要字符串。

### 管道

在模板动作内部，你可以把一个值[管道](https://gohugo.io/quick-reference/glossary/#pipe)传递给函数或方法。被管道传递的值会成为函数或方法的最后一个参数。例如，下面是等价的：

```
{{ strings.ToLower "Hugo" }} → hugo
{{ "Hugo" | strings.ToLower }} → hugo
```

你可以把一个函数或方法的结果通过管道传给另一个函数或方法。例如，下面是等价的：

```
{{ strings.TrimSuffix "o" (strings.ToLower "Hugo") }} → hug
{{ "Hugo" | strings.ToLower | strings.TrimSuffix "o" }} → hug
```

下面这些也是等价的：

```
{{ mul 6 (add 2 5) }} → 42
{{ 5 | add 2 | mul 6 }} → 42
```

还有这些：

```
{{ mul 6 (sub 9 2) }} → 42
{{ 2 | sub 9 | mul 6 }} → 42
```

请记住：被管道传递的值会成为你所传入的函数或方法的最后一个参数。

### 拆分行

你可以把一个模板动作拆分为两行或更多行。例如，下面是等价的：

```
{{ $v := or $arg1 $arg2 }}

{{ $v := or
  $arg1
  $arg2
}}
```

你也可以把[原始字符串字面量](https://gohugo.io/quick-reference/glossary/#raw-string-literal)拆分为两行或更多行。例如，下面是等价的：

```
{{ $msg := "This is line one.\nThis is line two." }}

{{ $msg := `This is line one.
This is line two.`
}}
```

### Nil

除了在比较中使用 `nil` 关键字外，你不能将它用作任何函数或方法的参数，也不能把它赋值给变量。下面是 `nil` 关键字的有效用法：

```
{{ if gt 42 nil }}
  <p>42 is greater than nil</p>
{{ end }}

{{ $pages := where site.RegularPages "Params.color" "ne" nil }}
```

而下面这些是无效的：

```
{{ $a := nil }}
{{ add 3 nil }}
{{ nil | print}}
```

上面的动作会抛出错误。

## 变量

变量是用户定义的、以美元符号（`$`）开头的[标识符](https://gohugo.io/quick-reference/glossary/#identifier)，表示任意[数据类型](https://gohugo.io/quick-reference/data-types/)的值，在模板动作中初始化或赋值。例如，`$foo` 和 `$bar` 都是变量。

变量可以包含[标量](https://gohugo.io/quick-reference/glossary/#scalar)、[切片](https://gohugo.io/quick-reference/glossary/#slice)、[映射](https://gohugo.io/quick-reference/glossary/#map)或[对象](https://gohugo.io/quick-reference/glossary/#object)。

使用 `:=` 初始化变量，使用 `=` 给已初始化的变量赋值。例如：

```
{{ $total := 3 }}
{{ range slice 7 11 21 }}
  {{ $total = add $total . }}
{{ end }}
{{ $total }} → 42
```

在 `if`、`range` 或 `with` 块内部初始化的变量，其作用域限于该块；在这些块之外初始化的变量，其作用域为整个模板。

对于表示切片或映射的变量，使用 [`index`](https://gohugo.io/functions/collections/indexfunction/) 函数返回所需的值。

```
{{ $slice := slice "foo" "bar" "baz" }}
{{ index $slice 2 }} → baz

{{ $map := dict "a" "foo" "b" "bar" "c" "baz" }}
{{ index $map "c" }} → baz
```

切片和数组从零开始计数；元素 0 是第一个元素。

对于表示映射或对象的变量，[链接](https://gohugo.io/quick-reference/glossary/#chain)标识符以返回所需的值或访问所需的方法。

```
{{ $map := dict "a" "foo" "b" "bar" "c" "baz" }}
{{ $map.c }} → baz

{{ $homePage := site.Home }}
{{ $homePage.Title }} → My Homepage
```

如上所示，对象名和方法名首字母大写。虽然并非强制，但为避免混淆，我们建议变量名和映射键名以小写字母或下划线开头。

## 函数

在模板动作中使用时，函数接受一个或多个参数并返回一个值。与方法不同，函数不与对象关联。

Go 的 `text/template` 和 `html/template` 包提供了一小组通用函数、运算符和语句。详情参见函数文档中的 [go-templates](https://gohugo.io/functions/go-template/) 部分。

Hugo 提供了数百个按命名空间分类的自定义[函数](https://gohugo.io/functions/)。例如，`strings` 命名空间包含下面这些及其它函数：

| 函数 | 别名 |
| --- | --- |
| [`strings.ToLower`](https://gohugo.io/functions/strings/tolower/) | `lower` |
| [`strings.ToUpper`](https://gohugo.io/functions/strings/toupper/) | `upper` |
| [`strings.Replace`](https://gohugo.io/functions/strings/replace/) | `replace` |

如上所示，常用函数都有别名。在模板中使用别名可以缩短代码。例如，下面是等价的：

```
{{ strings.ToLower "Hugo" }} → hugo
{{ lower "Hugo" }} → hugo
```

调用函数时，用空格把参数与函数名、以及参数彼此之间分隔开。例如：

```
{{ $total := add 1 2 3 4 }}
```

## 方法

在模板动作中使用并与对象关联时，方法接受零个或多个参数，要么返回一个值，要么执行一个操作。

最常被访问的对象是 [`Page`](https://gohugo.io/methods/page/) 和 [`Site`](https://gohugo.io/methods/site/) 对象。下面是每个对象可用[方法](https://gohugo.io/methods/)的一小部分示例。

| 对象 | 方法 | 描述 |
| --- | --- | --- |
| `Page` | [`Date`](https://gohugo.io/methods/page/date/) | 返回给定页面的日期。 |
| `Page` | [`Params`](https://gohugo.io/methods/page/params/) | 返回给定页面 front matter 中定义的自定义参数映射。 |
| `Page` | [`Title`](https://gohugo.io/methods/page/title/) | 返回给定页面的标题。 |
| `Site` | [`Params`](https://gohugo.io/methods/site/params/) | 返回项目配置中定义的自定义参数映射。 |
| `Site` | [`Title`](https://gohugo.io/methods/site/title/) | 返回项目配置中定义的标题。 |

用点号（`.`）把方法链接到其对象，如下所示，并记住开头的点号表示[当前上下文](https://gohugo.io/templates/introduction/#current-context)。

layouts/page.html

```
{{ .Page.Title }} → My Page Title
```

传递给大多数模板的上下文是一个 `Page` 对象，所以下面这个与上面的例子等价：

layouts/page.html

```
{{ .Title }} → My Page Title
```

要从任意上下文访问 `Site` 对象，可使用全局 [`site`](https://gohugo.io/functions/global/site/) 函数，然后把方法链接到返回的对象上：

layouts/page.html

```
{{ site.Title }} → My Site Title
```

有些方法接受参数。用空格把参数与方法分隔开。例如：

layouts/page.html

```
{{ $page := .Page.GetPage "/books/les-miserables" }}
{{ $page.Title }} → Les Misérables
```

## 注释

不要试图用 HTML 注释定界符来注释掉模板代码。

Hugo 在渲染页面时会剥离 HTML 注释，但会*先*求值 HTML 注释定界符内的任何模板代码。根据注释定界符内模板代码的不同，这可能造成意外结果或导致构建失败。

模板注释与模板动作类似。成对出现的左、右花括号表示注释的开始和结束。例如：

```
{{/* This is an inline comment. */}}
{{- /* This is an inline comment with adjacent whitespace removed. */ -}}
```

注释内的代码不会被解析、执行或显示。注释可以是行内的（如上所示），也可以是块状的：

```
{{/*
This is a block comment.
*/}}

{{- /*
This is a block comment with
adjacent whitespace removed.
*/ -}}
```

你不能把一条注释嵌套在另一条注释中。

要打印 HTML 注释，可把一个字符串传入 [`safe.HTML`](https://gohugo.io/functions/safe/html/) 函数。例如：

```
{{ "<!-- I am an HTML comment. -->" | safeHTML }}
{{ printf "<!-- This is the %s site. -->" site.Title | safeHTML }}
```

## 引入

使用 [`partial`](https://gohugo.io/functions/partials/include/) 函数引入一个或多个 Hugo [内置模板](https://gohugo.io/templates/embedded/)：

```
{{ partial "google_analytics.html" . }}
{{ partial "opengraph" . }}
{{ partial "pagination.html" . }}
{{ partial "schema.html" . }}
{{ partial "twitter_cards.html" . }}
```

使用 [`partial`](https://gohugo.io/functions/partials/include/) 或 [`partialCached`](https://gohugo.io/functions/partials/includecached/) 函数引入一个或多个 [partial 模板](https://gohugo.io/templates/types/#partial)：

```
{{ partial "breadcrumbs.html" . }}
{{ partialCached "css.html" . }}
```

在 `layouts/_partials` 目录中创建你的 *partial* 模板。

在上面的例子中，注意我们把当前上下文（点号）传递给了每个模板。

## 示例

下面这组有限的、人为构造的示例演示了上述部分概念。

### 条件块

参见 [`if`](https://gohugo.io/functions/go-template/if/)、[`else`](https://gohugo.io/functions/go-template/else/) 和 [`end`](https://gohugo.io/functions/go-template/end/) 的文档。

```
{{ $var := 42 }}
{{ if eq $var 6 }}
  {{ print "var is 6" }}
{{ else if eq $var 7 }}
  {{ print "var is 7" }}
{{ else if eq $var 42 }}
  {{ print "var is 42" }}
{{ else }}
  {{ print "var is something else" }}
{{ end }}
```

### 逻辑运算符

参见 [`and`](https://gohugo.io/functions/go-template/and/) 和 [`or`](https://gohugo.io/functions/go-template/or/) 的文档。

```
{{ $v1 := true }}
{{ $v2 := false }}
{{ $v3 := false }}
{{ $result := false }}

{{ if and $v1 $v2 $v3 }}
  {{ $result = true }}
{{ end }}
{{ $result }} → false

{{ if or $v1 $v2 $v3 }}
  {{ $result = true }}
{{ end }}
{{ $result }} → true
```

### 循环

参见 [`range`](https://gohugo.io/functions/go-template/range/)、[`else`](https://gohugo.io/functions/go-template/else/) 和 [`end`](https://gohugo.io/functions/go-template/end/) 的文档。

```
{{ $s := slice "foo" "bar" "baz" }}
{{ range $s }}
  <p>{{ . }}</p>
{{ else }}
  <p>The collection is empty</p>
{{ end }}
```

要循环指定次数：

```
{{ $s := slice }}
{{ range 3 }}
  {{ $s = $s | append . }}
{{ end }}
{{ $s }} → [0 1 2]
```

### 重新绑定上下文

参见 [`with`](https://gohugo.io/functions/go-template/with/)、[`else`](https://gohugo.io/functions/go-template/else/) 和 [`end`](https://gohugo.io/functions/go-template/end/) 的文档。

```
{{ $var := "foo" }}
{{ with $var }}
  {{ . }} → foo
{{ else }}
  {{ print "var is falsy" }}
{{ end }}
```

要测试多个条件：

```
{{ $v1 := 0 }}
{{ $v2 := 42 }}
{{ with $v1 }}
  {{ . }}
{{ else with $v2 }}
  {{ . }} → 42
{{ else }}
  {{ print "v1 and v2 are falsy" }}
{{ end }}
```

### 访问站点参数

参见 `Site` 对象上 [`Params`](https://gohugo.io/methods/site/params/) 方法的文档。

给定如下项目配置：

hugo.yaml

```
baseURL: https://example.org/
params:
  author:
    email: jsmith@example.org
    name: John Smith
  copyright-year: '2023'
  layouts:
    rfc_1123: Mon, 02 Jan 2006 15:04:05 MST
    rfc_3339: '2006-01-02T15:04:05-07:00'
  subtitle: The Best Widgets on Earth
title: ABC Widgets
```

hugo.toml

```
baseURL = 'https://example.org/'
title = 'ABC Widgets'
[params]
  copyright-year = '2023'
  subtitle = 'The Best Widgets on Earth'
  [params.author]
    email = 'jsmith@example.org'
    name = 'John Smith'
  [params.layouts]
    rfc_1123 = 'Mon, 02 Jan 2006 15:04:05 MST'
    rfc_3339 = '2006-01-02T15:04:05-07:00'
```

hugo.json

```
{
   "baseURL": "https://example.org/",
   "params": {
      "author": {
         "email": "jsmith@example.org",
         "name": "John Smith"
      },
      "copyright-year": "2023",
      "layouts": {
         "rfc_1123": "Mon, 02 Jan 2006 15:04:05 MST",
         "rfc_3339": "2006-01-02T15:04:05-07:00"
      },
      "subtitle": "The Best Widgets on Earth"
   },
   "title": "ABC Widgets"
}
```

通过链接标识符来访问自定义站点参数：

```
{{ site.Params.subtitle }} → The Best Widgets on Earth
{{ site.Params.author.name }} → John Smith

{{ $layout := site.Params.layouts.rfc_1123 }}
{{ site.Lastmod.Format $layout }} → Tue, 17 Oct 2023 13:21:02 PDT
```

### 访问页面参数

参见 `Page` 对象上 [`Params`](https://gohugo.io/methods/page/params/) 方法的文档。

作为示例，考虑如下 front matter：

content/annual-conference.md

```
---
date: 2023-10-17T15:11:37-07:00
params:
  author:
    email: jsmith@example.org
    name: John Smith
  display_related: true
  key-with-hyphens: must use index function
title: Annual conference
---
```

```
+++
date = 2023-10-17T15:11:37-07:00
title = 'Annual conference'
[params]
  display_related = true
  key-with-hyphens = 'must use index function'
  [params.author]
    email = 'jsmith@example.org'
    name = 'John Smith'
+++
```

```
{
   "date": "2023-10-17T15:11:37-07:00",
   "params": {
      "author": {
         "email": "jsmith@example.org",
         "name": "John Smith"
      },
      "display_related": true,
      "key-with-hyphens": "must use index function"
   },
   "title": "Annual conference"
}
```

`title` 和 `date` 字段是保留的 [front matter 字段](https://gohugo.io/content-management/front-matter/#fields)，而 `params` 键下的字段是自定义字段。

在需要时，通过[链接](https://gohugo.io/quick-reference/glossary/#chain)[标识符](https://gohugo.io/quick-reference/glossary/#identifier)来访问自定义字段：

```
{{ .Params.display_related }} → true
{{ .Params.author.email }} → jsmith@example.org
{{ .Params.author.name }} → John Smith
```

在上面的模板示例中，每个键都是有效的标识符。例如，没有任何键包含连字符。要访问一个不是有效标识符的键，可使用 [`index`](https://gohugo.io/functions/collections/indexfunction/) 函数：

```
{{ index .Params "key-with-hyphens" }} → must use index function
```
