---
title: "链接渲染钩子"
weight: 6
---

# 链接渲染钩子

创建链接渲染钩子模板，覆盖 Markdown 链接到 HTML 的渲染。

## 用途

链接渲染钩子是一种 [Markdown 渲染钩子](https://gohugo.io/render-hooks/introduction/)，用于覆盖 Markdown 链接到 HTML 的转换。可用它改变链接标记，例如给外部链接添加 `rel` 属性，或把链接目标地址解析为页面和[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)。

一个 Markdown 链接有三个组成部分：链接文本、链接目标地址，以及可选的链接标题。

```
[Post 1](https://gohugo.io/posts/post-1 "My first post")
 ------  -------------  -------------
  text    destination       title
```

Hugo 把这些组成部分传入模板[上下文](https://gohugo.io/render-hooks/links/#context)。

## 上下文

链接渲染钩子模板接收以下[上下文](https://gohugo.io/quick-reference/glossary/#context)：

`Destination`
:   （`string`）链接目标地址。

`Ordinal`
:   [v0.160.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.160.0)
:   （`int`）链接在页面上的从零开始的序号。

`Page`
:   （`page`）对当前页面的引用。

`PageInner`
:   （`page`）当渲染由 [`RenderShortcodes`](https://gohugo.io/methods/page/rendershortcodes/) 方法插入的内容时，对[嵌套页面](https://gohugo.io/render-hooks/introduction/#nested-pages)的引用。否则，对当前页面的引用。

`PlainText`
:   （`string`）纯文本形式的链接文本。

`Position`
:   [v0.160.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.160.0)
:   （[`text.Position`](https://gohugo.io/quick-reference/data-types/#source-position)）链接在页面内容中的位置。计算位置可能开销较大，因此只在记录错误或警告时调用此方法。

`Text`
:   （`template.HTML`）链接文本。

`Title`
:   （`string`）链接标题。

## 模板选择

Hugo 使用[模板查找顺序](https://gohugo.io/templates/lookup-order/)从 `_markup` 目录中选择链接渲染钩子模板。把模板命名为 `render-link.html`，可选择在文件名中包含页面种类、自定义布局、输出格式和语言标识符，如 `render-link.rss.xml`。把 `_markup` 目录放在 `layouts` 目录的任意层级，可以把模板限制在给定章节的页面上。

## 内置渲染钩子

Hugo 包含一个内置的链接渲染钩子，用于解析 Markdown 链接目标地址。项目配置中的 [`renderHooks.link.useEmbedded`](https://gohugo.io/configuration/markup/#renderhookslinkuseembedded) 设置决定了 Hugo 何时使用它。这是默认设置：

hugo.yaml

```
markup:
  goldmark:
    renderHooks:
      link:
        useEmbedded: fallback
```

hugo.toml

```
[markup]
  [markup.goldmark]
    [markup.goldmark.renderHooks]
      [markup.goldmark.renderHooks.link]
        useEmbedded = 'fallback'
```

hugo.json

```
{
   "markup": {
      "goldmark": {
         "renderHooks": {
            "link": {
               "useEmbedded": "fallback"
            }
         }
      }
   }
}
```

默认情况下，除非你的项目或其模块定义了自定义链接渲染钩子，否则 Hugo 会使用内置链接渲染钩子。你还可以配置 Hugo 为 `always`（总是）使用内置链接渲染钩子，或 `never`（从不）使用。

内置链接渲染钩子通过查找匹配的页面来解析内部 Markdown 目标地址，找不到时回退到匹配的页面资源，再回退到匹配的[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)。它原样传递远程目标地址，如果无法解析某个目标地址，不会记录错误或警告。

把全局资源放在 `assets` 目录中。如果你的资源在 `static` 目录中且无法移动，可把 `static` 目录挂载到 `assets` 目录，方法是在项目配置中添加以下两个条目：

hugo.yaml

```
module:
  mounts:
  - source: assets
    target: assets
  - source: static
    target: assets
```

hugo.toml

```
[module]
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    source = 'static'
    target = 'assets'
```

hugo.json

```
{
   "module": {
      "mounts": [
         {
            "source": "assets",
            "target": "assets"
         },
         {
            "source": "static",
            "target": "assets"
         }
      ]
   }
}
```

要覆盖 Hugo 的内置链接渲染钩子，把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_markup/render-link.html)复制到 `layouts/_markup` 目录中同名文件里。除非你把 `useEmbedded` 设为 `always`，否则 Hugo 会使用你的模板代替内置链接渲染钩子。

## 示例

Hugo 会把链接内联渲染在周围文本中，因此模板输出的任何空白都会出现在渲染文本中。例如，结束 `a` 标签后的换行会渲染为链接与其后逗号之间的空格。下面的模板用 `{{-` 和 `-}}` 定界符去除这些空白，并以一条注释结尾以移除尾部换行。

在默认配置下，Hugo 按照 [CommonMark](https://spec.commonmark.org/current/) 规范渲染 Markdown 链接。要创建一个做同样事情的渲染钩子：

layouts/\_markup/render-link.html

```
<a href="{{ .Destination | safeURL }}"
  {{- with .Title }} title="{{ . }}"{{ end -}}
>
  {{- with .Text }}{{ . }}{{ end -}}
</a>
{{- /* chomp trailing newline */ -}}
```

要给具有绝对 URL 的链接添加值为 `external` 的 `rel` 属性：

layouts/\_markup/render-link.html

```
{{- $u := urls.Parse .Destination -}}
<a href="{{ .Destination | safeURL }}"
  {{- with .Title }} title="{{ . }}"{{ end -}}
  {{- if $u.IsAbs }} rel="external"{{ end -}}
>
  {{- with .Text }}{{ . }}{{ end -}}
</a>
{{- /* chomp trailing newline */ -}}
```
