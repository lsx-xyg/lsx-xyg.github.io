---
title: "块引用渲染钩子"
weight: 2
---

# 块引用渲染钩子

创建块引用渲染钩子模板，覆盖 Markdown 块引用到 HTML 的渲染。

## 用途

块引用渲染钩子是一种 [Markdown 渲染钩子](https://gohugo.io/render-hooks/introduction/)，用于覆盖 Markdown 块引用到 HTML 的转换。可用它改变块引用的标记，或渲染警告（alerts）。

警告（也称为 *callouts* 或 *admonitions*）是用于强调关键信息的块引用。当块引用的第一行是警告指示符时，Hugo 会把块引用的 [`Type`](https://gohugo.io/render-hooks/blockquotes/#type) 设为 `alert`，否则设为 `regular`。

### 基本警告语法

使用基本 Markdown 语法时，每个警告的第一行是一个警告指示符，由感叹号后跟警告类型组成，并用方括号包裹。例如：

content/example.md

```
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

基本语法兼容 [GitHub](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)、[Obsidian](https://help.obsidian.md/Editing+and+formatting/Callouts) 和 [Typora](https://support.typora.io/Markdown-Reference/#callouts--github-style-alerts)。

### 扩展警告语法

使用扩展 Markdown 语法时，你可以包含警告符号、警告标题，或两者兼有。警告符号是 `+` 或 `-`，通常用于表示警告在图形上是否可折叠。例如：

content/example.md

```
> [!WARNING]+ Radiation hazard
> Do not approach or handle without protective gear.
```

扩展语法兼容 [Obsidian](https://help.obsidian.md/Editing+and+formatting/Callouts)。

扩展语法不兼容 GitHub 或 Typora。如果你包含警告符号或警告标题，这些应用会把 Markdown 渲染为普通块引用。

## 上下文

块引用渲染钩子模板接收以下[上下文](https://gohugo.io/quick-reference/glossary/#context)：

`AlertSign`
:   （`string`）当 [`Type`](https://gohugo.io/render-hooks/blockquotes/#type) 为 `alert` 时适用，表示警告符号。通常用于指示警告在图形上是否可折叠，为 `+`、`-` 或空字符串之一。

`AlertTitle`
:   （`template.HTML`）当 [`Type`](https://gohugo.io/render-hooks/blockquotes/#type) 为 `alert` 时适用，表示警告标题。

`AlertType`
:   （`string`）当 [`Type`](https://gohugo.io/render-hooks/blockquotes/#type) 为 `alert` 时适用，表示转换为小写的警告类型。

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

`Ordinal`
:   （`int`）块引用在页面上的从零开始的序号。

`Page`
:   （`page`）对当前页面的引用。

`PageInner`
:   （`page`）当渲染由 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法插入的内容时，对[嵌套页面](https://gohugo.io/render-hooks/introduction/#nested-pages)的引用。否则，对当前页面的引用。

`Position`
:   （[`text.Position`](https://gohugo.io/quick-reference/data-types/#source-position)）块引用在页面内容中的位置。计算位置可能开销较大，因此只在记录错误或警告时调用此方法。

`Text`
:   （`template.HTML`）块引用文本，如果 [`Type`](https://gohugo.io/render-hooks/blockquotes/#type) 为 `alert`，则不包括第一行。

`Type`
:   （`string`）块引用类型，如果块引用有警告指示符则为 `alert`，否则为 `regular`。

## 模板选择

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)从 `_markup` 目录中选择块引用渲染钩子模板。把模板命名为 `render-blockquote.html`，可选择在文件名中包含页面种类、自定义布局、输出格式和语言标识符，如 `render-blockquote.rss.xml`。把 `_markup` 目录放在 `layouts` 目录的任意层级，可以把模板限制在给定章节的页面上。

要为给定的块引用 [`Type`](https://gohugo.io/render-hooks/blockquotes/#type) 使用不同的模板，可把类型附加到基本名称后。Hugo 对其它所有类型使用 `render-blockquote.html`：

```
layouts/
└── _markup/
    ├── render-blockquote-alert.html
    └── render-blockquote.html
```

## 示例

在默认配置下，Hugo 按照 [CommonMark](https://spec.commonmark.org/current/) 规范渲染 Markdown 块引用。要创建一个做同样事情的渲染钩子：

layouts/\_markup/render-blockquote.html

```
<blockquote>
  {{ .Text }}
</blockquote>
```

要把块引用渲染为带有可选引用来源和标题的 HTML `figure` 元素：

layouts/\_markup/render-blockquote.html

```
<figure>
  <blockquote {{ with .Attributes.cite }}cite="{{ . }}"{{ end }}>
    {{ .Text }}
  </blockquote>
  {{ with .Attributes.caption }}
    <figcaption class="blockquote-caption">
      {{ . | safeHTML }}
    </figcaption>
  {{ end }}
</figure>
```

要设置引用来源和标题，使用 Markdown 属性：

content/example.md

```
> Some text
{cite="https://gohugo.io" caption="Some caption"}
```

要在存在警告指示符时渲染多语言警告，否则按 CommonMark 规范渲染块引用：

layouts/\_markup/render-blockquote.html

```
{{ $emojis := dict
  "caution" ":exclamation:"
  "important" ":information_source:"
  "note" ":information_source:"
  "tip" ":bulb:"
  "warning" ":information_source:"
}}

{{ if eq .Type "alert" }}
  <blockquote class="alert alert-{{ .AlertType }}">
    <p class="alert-heading">
      {{ transform.Emojify (index $emojis .AlertType) }}
      {{ with .AlertTitle }}
        {{ . }}
      {{ else }}
        {{ or (i18n .AlertType) (title .AlertType) }}
      {{ end }}
    </p>
    {{ .Text }}
  </blockquote>
{{ else }}
  <blockquote>
    {{ .Text }}
  </blockquote>
{{ end }}
```

要覆盖警告标签，把这些条目添加到你的翻译表中：

i18n/en.yaml

```
caution: Caution
important: Important
note: Note
tip: Tip
warning: Warning
```

i18n/en.toml

```
caution = 'Caution'
important = 'Important'
note = 'Note'
tip = 'Tip'
warning = 'Warning'
```

i18n/en.json

```
{
   "caution": "Caution",
   "important": "Important",
   "note": "Note",
   "tip": "Tip",
   "warning": "Warning"
}
```
