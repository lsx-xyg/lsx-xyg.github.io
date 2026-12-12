---
title: "原型（Archetypes）"
weight: 1
---

# 原型（Archetypes）

原型（archetype）是新内容的模板。

## 概述

一个内容文件由 [front matter](https://gohugo.io/quick-reference/glossary/#front-matter) 和标记组成。标记通常是 Markdown，但 Hugo 也支持其它[内容格式](https://gohugo.io/quick-reference/glossary/#content-format)。Front matter 可以是 TOML、YAML 或 JSON。

`hugo new content` 命令使用原型作为模板，在 `content` 目录中创建一个新文件。这是默认原型：

archetypes/default.md

yaml

toml

json

```
---
date: '{{ .Date }}'
draft: true
title: '{{ replace .File.ContentBaseName `-` ` ` | title }}'
---
```

```
+++
date = '{{ .Date }}'
draft = true
title = '{{ replace .File.ContentBaseName `-` ` ` | title }}'
+++
```

```
{
   "date": "{{ .Date }}",
   "draft": true,
   "title": "{{ replace .File.ContentBaseName `-` ` ` | title }}"
}
```

创建新内容时，Hugo 会求值原型中的[模板动作](https://gohugo.io/quick-reference/glossary/#template-action)。例如：

```
hugo new content posts/my-first-post.md
```

使用上面显示的默认原型，Hugo 会创建这个内容文件：

content/posts/my-first-post.md

yaml

toml

json

```
---
date: '2023-08-24T11:49:46-07:00'
draft: true
title: My First Post
---
```

```
+++
date = '2023-08-24T11:49:46-07:00'
draft = true
title = 'My First Post'
+++
```

```
{
   "date": "2023-08-24T11:49:46-07:00",
   "draft": true,
   "title": "My First Post"
}
```

你可以为一种或多种[内容类型](https://gohugo.io/quick-reference/glossary/#content-type)创建原型。例如，posts 使用一个原型，其它所有内容使用默认原型：

```
archetypes/
├── default.md
└── posts.md
```

## 查找顺序

Hugo 在项目根部的 `archetypes` 目录中查找原型，找不到时回退到主题或已安装模块中的 `archetypes` 目录。特定内容类型的原型优先于默认原型。

例如，假设你启用了名为 `my-theme` 的主题，并运行以下命令：

```
hugo new content posts/my-first-post.md
```

原型查找顺序为：

1. `archetypes/posts.md`
2. `themes/my-theme/archetypes/posts.md`
3. `archetypes/default.md`
4. `themes/my-theme/archetypes/default.md`

如果这些都不存在，Hugo 使用内置的默认原型。

## 函数与上下文

你可以在原型中使用任何模板[函数](https://gohugo.io/quick-reference/glossary/#function)。如上所示，默认原型使用 [`strings.Replace`](https://gohugo.io/functions/strings/replace/) 函数在填充 front matter 的标题时把连字符替换为空格。

原型接收以下[上下文](https://gohugo.io/quick-reference/glossary/#context)：

`Date`
:   （`string`）当前日期和时间，按 RFC3339 格式格式化。

`File`
:   （`hugolib.fileInfo`）返回当前页面的[文件信息](https://gohugo.io/methods/page/file/)。

`Type`
:   （`string`）从顶层目录名推断的[内容类型](https://gohugo.io/quick-reference/glossary/#content-type)，或由传给 `hugo new content` 命令的 `--kind` 标志指定。

`Site`
:   （`page.Site`）当前的 `Site` 对象。

## 日期格式

要以不同格式插入日期和时间，使用 [`time.Now`](https://gohugo.io/functions/time/now/) 函数：

archetypes/default.md

yaml

toml

json

```
---
date: '{{ time.Now.Format "2006-01-02" }}'
draft: true
title: '{{ replace .File.ContentBaseName `-` ` ` | title }}'
---
```

```
+++
date = '{{ time.Now.Format "2006-01-02" }}'
draft = true
title = '{{ replace .File.ContentBaseName `-` ` ` | title }}'
+++
```

```
{
   "date": "{{ time.Now.Format \"2006-01-02\" }}",
   "draft": true,
   "title": "{{ replace .File.ContentBaseName `-` ` ` | title }}"
}
```

## 包含内容

虽然原型通常用作 front matter 模板，但你也可以用原型来填充正文内容。

例如，在一个文档站点中，你可能有一个用于函数的章节（内容类型）。该章节内的每个页面都应遵循相同的格式：简短描述、函数签名、示例和注释。我们可以预填充页面，提醒内容作者遵循标准格式。

archetypes/functions.md

```
---
date: '{{ .Date }}'
draft: true
title: '{{ replace .File.ContentBaseName `-` ` ` | title }}'
---

A brief description of what the function does, using simple present tense in the third person singular form. For example:

`someFunction` returns the string `s` repeated `n` times.

## Signature

```text
func someFunction(s string, n int) string
```

## Examples

One or more practical examples, each within a fenced code block.

## Notes

Additional information to clarify as needed.
```

虽然你可以在内容正文中包含[模板动作](https://gohugo.io/quick-reference/glossary/#template-action)，但请记住 Hugo 只求值一次——即在内容创建时。在大多数情况下，应把模板动作放在[模板](https://gohugo.io/quick-reference/glossary/#template)中，让 Hugo 在每次[构建](https://gohugo.io/quick-reference/glossary/#build)站点时都求值这些动作。

## Leaf Bundle

你也可以为 [leaf bundle](https://gohugo.io/quick-reference/glossary/#leaf-bundle) 创建原型。

例如，在一个摄影站点中，你可能有一个用于画廊的章节（内容类型）。每个画廊都是一个 leaf bundle，包含内容和图片。

为画廊创建一个原型：

```
archetypes/
├── galleries/
│   ├── images/
│   │   └── .gitkeep
│   └── index.md      <-- 与 default.md 格式相同
└── default.md
```

原型中的子目录必须至少包含一个文件。如果没有文件，Hugo 在你创建新内容时不会创建该子目录。文件的名称和大小无关紧要。上面的例子包含一个 `.gitkeep` 文件，这是一个空文件，通常用于在 Git 仓库中保留原本为空的目录。

要创建一个新的画廊：

```
hugo new galleries/bryce-canyon
```

这会生成：

```
content/
├── galleries/
│   └── bryce-canyon/
│       ├── images/
│       │   └── .gitkeep
│       └── index.md
└── _index.md
```

## 指定原型

使用 `--kind` 命令行标志在创建内容时指定原型。

例如，假设你的站点有两个章节：articles 和 tutorials。为每种内容类型创建一个原型：

```
archetypes/
├── articles.md
├── default.md
└── tutorials.md
```

要用 articles 原型创建一篇文章：

```
hugo new content articles/something.md
```

要用 tutorials 原型创建一篇文章：

```
hugo new content --kind tutorials articles/something.md
```
