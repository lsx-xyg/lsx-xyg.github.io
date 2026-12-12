---
title: "标题渲染钩子"
weight: 4
---

# 标题渲染钩子

创建标题渲染钩子模板，覆盖 Markdown 标题到 HTML 的渲染。

## 用途

标题渲染钩子是一种 [Markdown 渲染钩子](https://gohugo.io/render-hooks/introduction/)，用于覆盖 Markdown 标题到 HTML 的转换。可用它改变标题标记，例如为每个标题添加锚点链接。

## 上下文

标题渲染钩子模板接收以下[上下文](https://gohugo.io/quick-reference/glossary/#context)：

`Anchor`
:   （`string`）标题元素的 `id` 属性。

`Attributes`
:   （`map`）[Markdown 属性](https://gohugo.io/content-management/markdown-attributes/)。Hugo 默认为标题启用 Markdown 属性。要禁用它们，在项目配置中设置：

    hugo.yaml

```
markup:
  goldmark:
    parser:
      attribute:
        title: false
```

    hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.parser]
      [markup.goldmark.parser.attribute]
        title = false
```

    hugo.json

```
{
   "markup": {
      "goldmark": {
         "parser": {
            "attribute": {
               "title": false
            }
         }
      }
   }
}
```

`Level`
:   （`int`）标题级别，`1` 到 `6`。

`Ordinal`
:   [v0.160.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.160.0)
:   （`int`）标题在页面上的从零开始的序号。

`Page`
:   （`page`）对当前页面的引用。

`PageInner`
:   （`page`）当渲染由 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法插入的内容时，对[嵌套页面](https://gohugo.io/render-hooks/introduction/#nested-pages)的引用。否则，对当前页面的引用。

`PlainText`
:   （`string`）纯文本形式的标题文本。

`Position`
:   [v0.160.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.160.0)
:   （[`text.Position`](https://gohugo.io/quick-reference/data-types/#source-position)）标题在页面内容中的位置。计算位置可能开销较大，因此只在记录错误或警告时调用此方法。

`Text`
:   （`template.HTML`）标题文本。

## 模板选择

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)从 `_markup` 目录中选择标题渲染钩子模板。把模板命名为 `render-heading.html`，可选择在文件名中包含页面种类、自定义布局、输出格式和语言标识符，如 `render-heading.rss.xml`。把 `_markup` 目录放在 `layouts` 目录的任意层级，可以把模板限制在给定章节的页面上。

## 示例

在默认配置下，Hugo 按照 [CommonMark](https://spec.commonmark.org/current/) 规范并附加自动 `id` 属性来渲染 Markdown 标题。要创建一个做同样事情的渲染钩子：

layouts/\_markup/render-heading.html

```
<h{{ .Level }} id="{{ .Anchor }}" {{- with .Attributes.class }} class="{{ . }}" {{- end }}>
  {{- .Text -}}
</h{{ .Level }}>
```

要在每个标题右侧添加锚点链接：

layouts/\_markup/render-heading.html

```
<h{{ .Level }} id="{{ .Anchor }}" {{- with .Attributes.class }} class="{{ . }}" {{- end }}>
  {{ .Text }}
  <a href="#{{ .Anchor }}">#</a>
</h{{ .Level }}>
```
