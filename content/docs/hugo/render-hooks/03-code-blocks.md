---
title: "代码块渲染钩子"
weight: 3
---

# 代码块渲染钩子

创建代码块渲染钩子模板，覆盖 Markdown 代码块到 HTML 的渲染。

## 用途

代码块渲染钩子是一种 [Markdown 渲染钩子](https://gohugo.io/render-hooks/introduction/)，用于覆盖围栏代码块到 HTML 的转换。可用它改变代码块标记，或把代码渲染为其它内容，如图表。

这个 Markdown 示例包含一个围栏代码块：

content/example.md

```
```sh {class="my-class" id="my-codeblock" lineNos=inline tabWidth=2}
declare a=1
echo "$a"
exit
```
```

围栏代码块由以下部分组成：

- 开头的[代码围栏](https://gohugo.io/quick-reference/glossary/#code-fence)
- 可选的[信息字符串](https://gohugo.io/quick-reference/glossary/#info-string)
- 代码示例
- 结尾的代码围栏

在上面的例子中，信息字符串包含：

- 代码示例的语言，即第一个词
- 大括号内可选的以空格或逗号分隔的属性列表

信息字符串中的属性可以是通用属性，也可以是高亮选项。

在上面的例子中，*通用属性*是 `class` 和 `id`。如果代码块渲染钩子中没有特殊处理，Hugo 会把每个通用属性添加到包围渲染后代码块的 HTML 元素上。与其内容安全模型一致，Hugo 会移除 HTML 事件属性，如 `onclick` 和 `onmouseover`。通用属性通常是全局 HTML 属性，但你也可以包含自定义属性。

在上面的例子中，*高亮选项*是 `lineNos` 和 `tabWidth`。Hugo 使用其内置语法高亮器渲染代码示例。你可以通过指定一个或多个[高亮选项](https://gohugo.io/functions/transform/highlight/#options-1)来控制渲染代码的外观。

虽然 `style` 是一个全局 HTML 属性，但当它在信息字符串中使用时，它是一个高亮选项。

## 上下文

代码块渲染钩子模板接收以下[上下文](https://gohugo.io/quick-reference/glossary/#context)：

`Attributes`
:   （`map`）信息字符串中的通用属性。

`Inner`
:   （`string`）开头和结尾代码围栏之间的内容，不包括信息字符串。

`Options`
:   （`map`）信息字符串中的高亮选项。

`Ordinal`
:   （`int`）代码块在页面上的从零开始的序号。

`Page`
:   （`page`）对当前页面的引用。

`PageInner`
:   （`page`）当渲染由 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法插入的内容时，对[嵌套页面](https://gohugo.io/render-hooks/introduction/#nested-pages)的引用。否则，对当前页面的引用。

`Position`
:   （[`text.Position`](https://gohugo.io/quick-reference/data-types/#source-position)）代码块在页面内容中的位置。计算位置可能开销较大，因此只在记录错误或警告时调用此方法。

`Type`
:   （`string`）信息字符串的第一个词，通常是代码语言。

## 模板选择

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)从 `_markup` 目录中选择代码块渲染钩子模板。把模板命名为 `render-codeblock.html`，可选择在文件名中包含页面种类、自定义布局、输出格式和语言标识符，如 `render-codeblock.rss.xml`。把 `_markup` 目录放在 `layouts` 目录的任意层级，可以把模板限制在给定章节的页面上。

要为给定的代码块 [`Type`](https://gohugo.io/render-hooks/code-blocks/#type) 使用不同的模板，可把类型附加到基本名称后。Hugo 对其它所有类型使用 `render-codeblock.html`：

```
layouts/
└── _markup/
    ├── render-codeblock-mermaid.html
    ├── render-codeblock-python.html
    └── render-codeblock.html
```

## 内置渲染钩子

Hugo 包含一个内置的代码块渲染钩子，用于渲染 [GoAT 图表](https://gohugo.io/content-management/diagrams/#goat-diagrams-ascii)。对于 [`Type`](https://gohugo.io/render-hooks/code-blocks/#type) 为 `goat` 的代码块，Hugo 会使用它。

要覆盖 Hugo 的内置代码块渲染钩子，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_markup/render-codeblock-goat.html)复制到 `layouts/_markup` 目录中同名文件里。

## 示例

默认情况下，Hugo 使用其内置语法高亮器渲染围栏代码块并包装结果。要创建一个做同样事情的渲染钩子：

layouts/\_markup/render-codeblock.html

```
{{ $result := transform.HighlightCodeBlock . }}
{{ $result.Wrapped }}
```

要在语言未指定或高亮器不支持时回退到纯文本：

layouts/\_markup/render-codeblock.html

```
{{- $opts := dict }}
{{- if not (transform.CanHighlight .Type) }}
  {{- $opts = dict "type" "text" }}
{{- end }}
{{- $result := transform.HighlightCodeBlock . $opts }}
{{- $result.Wrapped }}
```

要渲染 [Mermaid](https://mermaid.js.org/) 图表：

layouts/\_markup/render-codeblock-mermaid.html

```
<pre class="mermaid">
  {{ .Inner | htmlEscape | safeHTML }}
</pre>
{{ .Page.Store.Set "hasMermaid" true }}
```

然后在 *基础*模板的底部、结束 `body` 标签之前加入这段代码，如 [Mermaid 图表](https://gohugo.io/content-management/diagrams/#mermaid-diagrams)中所述：

layouts/baseof.html

```
{{ if .Store.Get "hasMermaid" }}
  <script type="module">
    import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.esm.min.mjs';
    mermaid.initialize({ startOnLoad: true });
  </script>
{{ end }}
```
