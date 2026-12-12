---
title: "ref 短代码"
weight: 7
---

# ref 短代码

使用 `ref` 短代码插入具有给定逻辑路径的页面的绝对 URL。

## 用法

`ref` 短代码插入具有给定[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的页面的绝对 URL。默认情况下，该 URL 指向当前语言的目标页面。要插入其他语言或输出格式的 URL，请使用命名参数。

在 Markdown 中，该短代码已被淘汰。要解析 Markdown 链接目标，请使用[内嵌链接渲染钩子](https://gohugo.io/render-hooks/links/#embedded-render-hook)，或创建自己的渲染钩子。

默认情况下，除非你的项目或其模块定义了自定义链接渲染钩子，Hugo 会使用内嵌链接渲染钩子。要改变此行为，请把 [`renderHooks.link.useEmbedded`](https://gohugo.io/configuration/markup/#renderhookslinkuseembedded) 设为 `always` 或 `never`。

要插入**相对** URL，请改用 [`relref`](https://gohugo.io/shortcodes/relref/) 短代码。

用 `ref` 短代码来提供 Markdown 链接或图片的目标地址。请始终用 [Markdown 记法](https://gohugo.io/content-management/shortcodes/#notation)调用该短代码，如下面的示例所示。使用 Markdown 记法时，Hugo 会在渲染 Markdown 之前插入 URL，因此链接和图片[渲染钩子](https://gohugo.io/render-hooks/)会把该 URL 作为目标地址接收。使用标准记法时，渲染钩子收到的是占位符而不是 URL。

默认情况下，如果无法解析[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)，Hugo 会让构建失败。要改为记录警告，请在项目配置中把 [`refLinksErrorLevel`](https://gohugo.io/configuration/all/#reflinkserrorlevel) 设为 `warning`。要在 Hugo 无法解析逻辑路径时返回特定 URL，请设置 [`refLinksNotFoundURL`](https://gohugo.io/configuration/all/#reflinksnotfoundurl)。否则，Hugo 返回空字符串。

```yaml
refLinksErrorLevel: warning
refLinksNotFoundURL: /not-found/
```

```toml
refLinksErrorLevel = 'warning'
refLinksNotFoundURL = '/not-found/'
```

```json
{
   "refLinksErrorLevel": "warning",
   "refLinksNotFoundURL": "/not-found/"
}
```

要覆盖 Hugo 内嵌的 `ref` 短代码，请把[源代码](https://github.com/gohugoio/hugo/blob/master/tpl/tplimpl/embedded/templates/_shortcodes/ref.html)复制到 `layouts/_shortcodes` 目录下的同名文件。

## 参数

`ref` 短代码接受单个位置参数（即目标页面的逻辑路径），或者命名参数。**不要混用**位置参数和命名参数。

`lang`
:   （`string`）目标页面的语言。默认为当前语言。可选。

`outputFormat`
:   （`string`）目标页面的输出格式。如果当前输出格式的 [`permalinkable`](https://gohugo.io/configuration/output-formats/#permalinkable) 设置为 `true` 且目标页面具有该输出格式，则默认为当前输出格式；否则默认为目标页面的[主输出格式](https://gohugo.io/quick-reference/glossary/#primary-output-format)。可选。

`path`
:   （`string`）目标页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。适用[路径解析](https://gohugo.io/content-management/organization/#path-resolution)规则。必填。

## 示例

这些示例使用多语言项目英文站点中的一个页面：

`content/example.md`：

```text
[Link A]({{%/* ref "/books/book-1" */%}})
```

Hugo 把它渲染为：

```html
<p><a href="https://example.org/en/books/book-1/">Link A</a></p>
```

使用命名参数：

`content/example.md`：

```text
[Link B]({{%/* ref path="/books/book-1" */%}})

[Link C]({{%/* ref path="/books/book-1" lang="de" */%}})

[Link D]({{%/* ref path="/books/book-1" lang="de" outputFormat="json" */%}})
```

Hugo 把它渲染为：

```html
<p><a href="https://example.org/en/books/book-1/">Link B</a></p>
<p><a href="https://example.org/de/books/book-1/">Link C</a></p>
<p><a href="https://example.org/de/books/book-1/index.json">Link D</a></p>
```
