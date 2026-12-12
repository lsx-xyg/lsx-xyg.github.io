---
title: "渲染钩子简介"
weight: 1
---

# 简介

Hugo 渲染钩子简介。

在把 Markdown 渲染为 HTML 时，渲染钩子会覆盖这一转换过程。每个渲染钩子都是一个模板，负责渲染一种类型的 Markdown 元素：

- [块引用](https://gohugo.io/render-hooks/blockquotes/)
- [代码块](https://gohugo.io/render-hooks/code-blocks/)
- [标题](https://gohugo.io/render-hooks/headings/)
- [图片](https://gohugo.io/render-hooks/images/)
- [链接](https://gohugo.io/render-hooks/links/)
- [Passthrough 元素](https://gohugo.io/render-hooks/passthrough/)
- [表格](https://gohugo.io/render-hooks/tables/)

Hugo 支持多种[内容格式](https://gohugo.io/content-management/formats/)，包括 Markdown、HTML、AsciiDoc、Emacs Org Mode、Pandoc 和 reStructuredText。渲染钩子只适用于 Markdown。

## 渲染钩子的工作原理

当 Hugo 把 Markdown 渲染为 HTML 时，它会按照 [CommonMark](https://spec.commonmark.org/current/) 规范和启用的扩展来转换每个元素。当它找到某个元素类型的渲染钩子模板时，Hugo 会改为执行该模板，并把该元素的各个组成部分传入模板[上下文](https://gohugo.io/quick-reference/glossary/#context)。

例如，考虑如下 Markdown：

content/example.md

```
[Hugo](https://gohugo.io)

![kitten](kitten.jpg)
```

没有链接或图片渲染钩子时，Hugo 将其渲染为：

```
<p><a href="https://gohugo.io">Hugo</a></p>
<p><img alt="kitten" src="kitten.jpg"></p>
```

有了链接和图片渲染钩子，你就能控制 HTML。例如，链接渲染钩子可以给外部链接添加 `rel` 属性，图片渲染钩子可以添加图片尺寸：

```
<p><a href="https://gohugo.io" rel="external">Hugo</a></p>
<p><img alt="kitten" src="kitten.jpg" width="600" height="400"></p>
```

Hugo 包含内置的渲染钩子，用于解析链接和图片的目标地址，以及在代码块中渲染 GoAT 图表。根据你的项目配置，Hugo 会使用你自己的渲染钩子代替内置渲染钩子。

## 模板选择

把渲染钩子模板放在 `_markup` 目录中，每个模板以它所渲染的元素类型命名：

```
layouts/
└── _markup/
    ├── render-blockquote.html
    ├── render-codeblock.html
    ├── render-heading.html
    ├── render-image.html
    ├── render-link.html
    ├── render-passthrough.html
    └── render-table.html
```

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)选择渲染钩子模板，方式与选择其它模板相同。这使你能为不同的章节、语言和[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)创建不同的渲染钩子。例如，当你把内容同时渲染为 HTML 和 RSS 时，`render-link.html` 模板渲染 HTML 输出中的链接，而 `render-link.rss.xml` 模板渲染 RSS 订阅源中的链接。

某些渲染钩子还接受文件名中的类型，例如用于 Mermaid 代码块的 `render-codeblock-mermaid.html`，或用于警告的 `render-blockquote-alert.html`。每个渲染钩子的页面都会描述适用于它的类型。

## 嵌套页面

每个渲染钩子在其上下文中都会收到两个对页面的引用：`Page` 和 `PageInner`。在大多数情况下，两者都指向被渲染的页面。当某个短代码使用 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法插入另一个页面的内容时，两者会有区别。

例如，这个短代码由多个内容文件组合成一个页面，同时为脚注和目录保留单一上下文：

layouts/\_shortcodes/include.html

```
{{ with .Get 0 }}
  {{ with $.Page.GetPage . }}
    {{- .RenderShortcodes }}
  {{ else }}
    {{ errorf "The %q shortcode was unable to find %q. See %s" $.Name . $.Position }}
  {{ end }}
{{ else }}
  {{ errorf "The %q shortcode requires a positional parameter indicating the logical path of the page to include. See %s" .Name .Position }}
{{ end }}
```

用[Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)在 Markdown 中调用该短代码：

content/posts/post-1.md

```
{{%/* include "/posts/post-2" */%}}
```

在渲染 `/posts/post-2` 内容时触发的任何渲染钩子都会收到：

- 调用 `Page` 时得到 `/posts/post-1`
- 调用 `PageInner` 时得到 `/posts/post-2`

使用 `PageInner` 相对于嵌套页面来解析链接和[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)。当没有嵌套页面时，`PageInner` 返回与 `Page` 相同的值。例如，Hugo 的[内置链接渲染钩子](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_markup/render-link.html)和[内置图片渲染钩子](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_markup/render-image.html)都使用 `PageInner` 来解析 Markdown 链接和图片的目标地址。

只有当某个短代码调用 `RenderShortcodes` 方法，并且你用 Markdown 记法调用该短代码时，`PageInner` 才与 `Page` 不同。
