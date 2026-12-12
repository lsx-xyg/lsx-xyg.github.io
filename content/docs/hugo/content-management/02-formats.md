---
title: "内容格式"
weight: 2
---

# 内容格式

使用 Markdown、HTML、Emacs Org Mode、AsciiDoc、Pandoc 或 reStructuredText 创建内容。

## 简介

你可以在整个站点中混合使用内容格式。例如：

```
content/
└── posts/
    ├── post-1.md
    ├── post-2.adoc
    ├── post-3.org
    ├── post-4.pandoc
    ├── post-5.rst
    └── post-6.html
```

无论使用哪种内容格式，所有内容都必须有 [front matter](https://gohugo.io/content-management/front-matter/)，最好同时包含 `title` 和 `date`。

Hugo 根据 front matter 中的 `markup` 标识符选择内容渲染器，找不到时回退到文件扩展名。参见下面的[分类](https://gohugo.io/content-management/formats/#classification)表，了解标记标识符和已识别文件扩展名的列表。

## 格式

Hugo 支持以下内容格式。

### Markdown

用 [Markdown](https://daringfireball.net/projects/markdown/) 创建内容，前面加上 front matter。

Markdown 是 Hugo 的默认内容格式。Hugo 使用 [Goldmark](https://github.com/yuin/goldmark) 原生地把 Markdown 渲染为 HTML。Goldmark 速度快，符合 [CommonMark](https://spec.commonmark.org/current/) 和 [GitHub Flavored Markdown](https://github.github.com/gfm/) 规范。你可以在[项目配置](https://gohugo.io/configuration/markup/#goldmark)中配置 Goldmark。

Hugo 提供自定义 Markdown 功能，包括：

[属性](https://gohugo.io/content-management/markdown-attributes/)
:   把 `class` 和 `id` 等 HTML 属性应用到 Markdown 图片和块级元素，包括块引用、围栏代码块、标题、水平线、列表、段落和表格。

[扩展](https://gohugo.io/configuration/markup/#extensions)
:   利用内置的 Markdown 扩展来创建表格、定义列表、脚注、任务列表、插入文本、标记文本、下标、上标等。

[数学](https://gohugo.io/content-management/mathematics/)
:   使用 LaTeX 标记在 Markdown 中包含数学方程和表达式。

[渲染钩子](https://gohugo.io/render-hooks/introduction/)
:   在渲染围栏代码块、标题、图片和链接时覆盖 Markdown 到 HTML 的转换。例如，把每个独立图片渲染为 HTML `figure` 元素。

### HTML

用 [HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content) 创建内容，前面加上 front matter。内容通常是你会放在 HTML 文档 `body` 或 `main` 元素内的东西。

HTML 内容格式默认被禁止。参见 [`security.allowContent`](https://gohugo.io/configuration/security/#allowcontent)。

### Emacs Org Mode

用 [Emacs Org Mode](https://orgmode.org/) 格式创建内容，前面加上 front matter。你可以用 Org Mode 关键字作为 front matter。参见[细节](https://gohugo.io/content-management/front-matter/#emacs-org-mode)。

Emacs Org Mode 内容格式默认被禁止。参见 [`security.allowContent`](https://gohugo.io/configuration/security/#allowcontent)。

### AsciiDoc

用 [AsciiDoc](https://asciidoc.org/) 格式创建内容，前面加上 front matter。Hugo 使用 `asciidoctor` 可执行文件把 AsciiDoc 内容渲染为 HTML。你必须安装 `asciidoctor` 及其依赖（Ruby）才能渲染 AsciiDoc 内容格式。

Hugo 的默认安全策略不允许执行 `asciidoctor` 二进制文件。你必须把它加入项目配置中的 [`security.exec.allow`](https://gohugo.io/configuration/security/#execallow) 列表。

你可以在[项目配置](https://gohugo.io/configuration/markup/#asciidoc)中配置 AsciiDoc 渲染器。

在默认配置下，Hugo 调用 `asciidoctor` 可执行文件时传入这些 CLI 标志：

```
--no-header-footer
```

传给 `asciidoctor` 可执行文件的 CLI 标志取决于配置。你可以在构建项目时查看这些标志：

```
hugo build --logLevel info
```

### Pandoc

用 [Pandoc](https://pandoc.org/MANUAL.html#pandocs-markdown) 格式创建内容，前面加上 front matter。Hugo 使用 `pandoc` 可执行文件把 Pandoc 内容渲染为 HTML。你必须安装 `pandoc` 才能渲染 Pandoc 内容格式。

Hugo 的默认安全策略不允许执行 `pandoc` 二进制文件。你必须把它加入项目配置中的 [`security.exec.allow`](https://gohugo.io/configuration/security/#execallow) 列表。

Hugo 调用 `pandoc` 可执行文件时传入的 CLI 标志取决于安装的 Pandoc 版本。

如果安装的版本支持 Pandoc 3.11 引入的 `--math-method` 标志：

```
--citeproc --math-method=mathjax
```

否则：

```
--citeproc --mathjax
```

[v0.164.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.164.0)

`--citeproc` 标志启用 Pandoc 的引用处理。使用 Pandoc 的参考文献和引用功能时，可通过内容文件内的元数据块控制参考文献文件路径、引用样式、行内引用定义及其它设置。例如：

content/example.pdc

```
---
title: home
---

This is a paragraph followed by a metadata block.

---
bibliography: foo.bib
citation-style: ieee.csl
link-citations: true
---

This is a citation: @einstein1905physics

This is another citation: [@WatsonCrick1953, p. 33]
```

参考文献文件和引用样式文件必须存在于本地文件系统上；不能从 Hugo 模块导入。文件路径可以是相对于项目根目录的，也可以是绝对路径。

### reStructuredText

用 [reStructuredText](https://docutils.sourceforge.io/rst.html) 格式创建内容，前面加上 front matter。Hugo 使用 [Docutils](https://docutils.sourceforge.io/)（特别是 `rst2html`）把 reStructuredText 内容渲染为 HTML。你必须安装 Docutils 及其依赖（Python）才能渲染 reStructuredText 内容格式。

Hugo 的默认安全策略不允许执行 `rst2html` 二进制文件。你必须把它加入项目配置中的 [`security.exec.allow`](https://gohugo.io/configuration/security/#execallow) 列表。

Hugo 调用 `rst2html` 可执行文件时传入这些 CLI 标志：

```
--leave-comments --initial-header-level=2
```

## 分类

| 内容格式 | 媒体类型 | 标识符 | 文件扩展名 |
| --- | --- | --- | --- |
| Markdown | `text/markdown` | `markdown` | `markdown`、`md`、`mdown` |
| HTML | `text/html` | `html` | `htm`、`html` |
| Emacs Org Mode | `text/org` | `org` | `org` |
| AsciiDoc | `text/asciidoc` | `asciidoc` | `ad`、`adoc`、`asciidoc` |
| Pandoc | `text/pandoc` | `pandoc` | `pandoc`、`pdc` |
| reStructuredText | `text/rst` | `rst` | `rst` |

把内容转换为 HTML 时，Hugo 使用：

- 原生渲染器处理 Markdown、HTML 和 Emacs Org Mode
- 外部渲染器处理 AsciiDoc、Pandoc 和 reStructuredText

原生渲染器比外部渲染器更快。
