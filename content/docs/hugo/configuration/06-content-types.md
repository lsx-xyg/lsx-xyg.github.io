---
title: "内容类型"
weight: 6
---

# 配置内容类型

配置内容类型。

[v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)

Hugo 支持六种[内容格式](https://gohugo.io/quick-reference/glossary/#content-format)：

| 内容格式 | 媒体类型 | 标识符 | 文件扩展名 |
| --- | --- | --- | --- |
| Markdown | `text/markdown` | `markdown` | `markdown`、`md`、`mdown` |
| HTML | `text/html` | `html` | `htm`、`html` |
| Emacs Org Mode | `text/org` | `org` | `org` |
| AsciiDoc | `text/asciidoc` | `asciidoc` | `ad`、`adoc`、`asciidoc` |
| Pandoc | `text/pandoc` | `pandoc` | `pandoc`、`pdc` |
| reStructuredText | `text/rst` | `rst` | `rst` |

这些既可用作页面内容，也可用作[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)。用作页面资源时，其[资源类型](https://gohugo.io/quick-reference/glossary/#resource-type)为 `page`。

考虑下面这个[页面包](https://gohugo.io/quick-reference/glossary/#page-bundle)的例子：

```
content/
└── example/
    ├── index.md  <-- 内容
    ├── a.adoc    <-- 资源（资源类型：page）
    ├── b.html    <-- 资源（资源类型：page）
    ├── c.md      <-- 资源（资源类型：page）
    ├── d.org     <-- 资源（资源类型：page）
    ├── e.pdc     <-- 资源（资源类型：page）
    ├── f.rst     <-- 资源（资源类型：page）
    ├── g.jpg     <-- 资源（资源类型：image）
    └── h.png     <-- 资源（资源类型：image）
```

`index.md` 文件是页面的内容，其他文件是页面资源。文件 `a` 到 `f` 的资源类型是 `page`，而 `g` 和 `h` 的资源类型是 `image`。

当你构建站点时，Hugo 不会发布资源类型为 `page` 的页面资源。例如，构建上面站点的结果是：

（构建后 `public/example/` 中只有 `g.jpg`、`h.png` 和 `index.html`，资源类型为 `page` 的文件不会被发布。）

默认行为在大多数情况下是合适的。鉴于包含标记语言的页面资源通常是打算被纳入主内容的，单独发布它们通常是不希望发生的。

默认行为由 `contentTypes` 配置决定：

hugo.

yaml

toml

json

```
contentTypes:
  text/asciidoc: {}
  text/html: {}
  text/markdown: {}
  text/org: {}
  text/pandoc: {}
  text/rst: {}
```

```
[contentTypes]
  [contentTypes.'text/asciidoc']
  [contentTypes.'text/html']
  [contentTypes.'text/markdown']
  [contentTypes.'text/org']
  [contentTypes.'text/pandoc']
  [contentTypes.'text/rst']
```

```
{
   "contentTypes": {
      "text/asciidoc": {},
      "text/html": {},
      "text/markdown": {},
      "text/org": {},
      "text/pandoc": {},
      "text/rst": {}
   }
}
```

在这个默认配置中，具有这些媒体类型的页面资源的资源类型为 `page`，不会被自动发布。要把给定媒体类型的资源类型分配从 `page` 改为 `text`，请从列表中移除相应条目。

例如，要把 `text/html` 文件的资源类型设为 `text`，从而启用自动发布，请移除 `text/html` 条目：

hugo.

yaml

toml

json

```
contentTypes:
  text/asciidoc: {}
  text/markdown: {}
  text/org: {}
  text/pandoc: {}
  text/rst: {}
```

```
[contentTypes]
  [contentTypes.'text/asciidoc']
  [contentTypes.'text/markdown']
  [contentTypes.'text/org']
  [contentTypes.'text/pandoc']
  [contentTypes.'text/rst']
```

```
{
   "contentTypes": {
      "text/asciidoc": {},
      "text/markdown": {},
      "text/org": {},
      "text/pandoc": {},
      "text/rst": {}
   }
}
```
