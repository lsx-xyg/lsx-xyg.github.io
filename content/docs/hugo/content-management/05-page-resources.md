---
title: "页面资源"
weight: 5
---

# 页面资源

使用页面资源把图片、数据文件和其它文件与使用它们的页面放在一起。

## 概述

*页面资源*是[*页面包*](https://gohugo.io/quick-reference/glossary/#page-bundle)内除索引文件之外的文件，Hugo 不会把它渲染为页面。通过拥有该包的 `Page` 对象上的 `Resources` 方法访问页面资源。

[页面包](https://gohugo.io/content-management/organization/#page-bundles)决定哪个页面拥有每个页面资源。leaf bundle 拥有其目录和子目录中的所有文件。branch bundle 拥有其目录中以及本身不是 bundle 的子目录中的文件，但内容文件除外（它们是页面）。考虑如下内容结构：

```
content/
├── posts/
│   ├── post-1/
│   │   ├── images/
│   │   │   ├── a.jpg
│   │   │   └── b.jpg
│   │   ├── data/
│   │   │   └── books.json
│   │   ├── index.md
│   │   └── notes.md
│   ├── _index.md
│   └── banner.jpg
└── _index.md
```

`post-1` 页面拥有 `images/a.jpg`、`images/b.jpg`、`data/books.json` 和 `notes.md`。`posts` 章节页面拥有 `banner.jpg`。一个页面不能直接访问另一个页面的页面资源，但你可以用 [`GetPage`](https://gohugo.io/methods/page/getpage/) 方法获取另一个页面，然后调用它的 `Resources` 方法。

## 页面、全局和远程资源

Hugo 有三种[资源](https://gohugo.io/quick-reference/glossary/#resource)。页面资源是页面包中的文件，[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)是 `assets` 目录中的文件，[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)是远程服务器上的文件。用 `Page` 对象上的 `Resources` 方法获取页面资源，用 [`resources`](https://gohugo.io/functions/resources/) 函数获取全局和远程资源。

例如，在渲染 `post-1` 页面时，这些调用返回不同的文件：

```
{{ .Resources.Get "images/a.jpg" }} → content/posts/post-1/images/a.jpg
{{ resources.Get "images/a.jpg" }} → assets/images/a.jpg
```

两者都返回一个具有相同方法的 [`Resource`](https://gohugo.io/methods/resource/) 对象。

## 资源类型

每个页面资源都有一个[资源类型](https://gohugo.io/quick-reference/glossary/#resource-type)，即其[媒体类型](https://gohugo.io/quick-reference/glossary/#media-type)的主要类型。用 `Resource` 对象上的 [`ResourceType`](https://gohugo.io/methods/resource/resourcetype/) 方法获取资源类型。例如，这个页面包中的文件具有以下资源类型：

```
content/
└── example/
    ├── index.md
    ├── manual.pdf     <-- 资源类型 = application
    ├── notes.txt      <-- 资源类型 = text
    ├── photo.jpg      <-- 资源类型 = image
    ├── snippet.md     <-- 资源类型 = page
    └── trailer.mp4    <-- 资源类型 = video
```

leaf bundle 中的内容文件（如 `snippet.md`）的资源类型为 `page`。Hugo 不会把它渲染为页面，但你可以用资源上的 [`Content`](https://gohugo.io/methods/resource/content/) 方法渲染其内容。内容文件包括 Markdown、HTML、AsciiDoc、Pandoc、reStructuredText 和 Emacs Org Mode 文件，由 [`contentTypes`](https://gohugo.io/configuration/content-types/) 配置定义。默认情况下，安全策略禁止 HTML 和 Emacs Org Mode [内容格式](https://gohugo.io/content-management/formats/)。

对于资源类型为 `page` 的页面资源，front matter 是可选的。如果你省略 front matter，Hugo 会检查文件的第一个非空白字符，以确定文件是否以 front matter 开头。如果文件以以下任一字符开头，Hugo 就认为它有 front matter：

- `+`（TOML）
- `-`（YAML）
- `{`（JSON）
- `#+`（Emacs Org Mode）

如果一个没有 front matter 的页面资源以这些字符之一开头，Hugo 要么使构建失败，要么把部分或全部内容当作 front matter。

要用这些字符之一开头内容，例如 Markdown 列表项或主题分隔符，可包含不带任何字段的 front matter 定界符：

content/example/snippet.md

```
---
---
- Item 1
- Item 2
```

## 发布

Hugo 把每个页面资源发布到相对于拥有它的页面的[发布路径](https://gohugo.io/quick-reference/glossary/#publication-path)。例如，Hugo 把 `content/posts/post-1/images/a.jpg` 发布到 `public` 目录中的 `posts/post-1/images/a.jpg`。

默认情况下，Hugo 会发布每个页面资源（内容文件除外），即使没有模板使用它。要只发布模板使用的页面资源，可在 front matter 中把 `publishResources` [构建选项](https://gohugo.io/content-management/build-options/)设为 `false`。这样，Hugo 只在你调用页面资源的 [`Permalink`](https://gohugo.io/methods/resource/permalink/)、[`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 或 [`Publish`](https://gohugo.io/methods/resource/publish/) 方法，或把它传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数时才发布它。

## 示例

对页面的 `Resources` 对象使用以下方法获取一个或多个页面资源：

- [`ByType`](https://gohugo.io/methods/page/resources/#bytype)
- [`Get`](https://gohugo.io/methods/page/resources/#get)
- [`GetMatch`](https://gohugo.io/methods/page/resources/#getmatch)
- [`Match`](https://gohugo.io/methods/page/resources/#match)

然后使用任何适用的 `Resource` 方法来返回值或执行操作。这些例子使用[概述](https://gohugo.io/content-management/page-resources/#overview)中描述的 `post-1` 页面包。

这个例子渲染单张图片，如果文件不存在则抛出错误：

```
{{ $path := "images/a.jpg" }}
{{ with .Resources.Get $path }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ else }}
  {{ errorf "Unable to get page resource %q" $path }}
{{ end }}
```

这个例子渲染所有图片，缩放到 300 像素宽：

```
{{ range .Resources.ByType "image" }}
  {{ with .Resize "300x" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

这个例子渲染一个 Markdown 文件的内容：

```
{{ with .Resources.Get "notes.md" }}
  {{ .Content }}
{{ end }}
```

这个例子列出数据文件中的标题，如果文件不存在则抛出错误：

```
{{ $path := "data/books.json" }}
{{ with .Resources.Get $path }}
  {{ with . | transform.Unmarshal }}
    <p>Books:</p>
    <ul>
      {{ range . }}
        <li>{{ .title }}</li>
      {{ end }}
    </ul>
  {{ end }}
{{ else }}
  {{ errorf "Unable to get page resource %q" $path }}
{{ end }}
```

## 元数据

用拥有页面资源的页面的 front matter 中的 `resources` 数组，设置每个页面资源的名称、标题和参数。数组的每个元素都是一个映射，具有以下键：

`src`
:   （`string`）必需。一个[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)，通过相对于页面包的文件路径匹配一个或多个页面资源。匹配不区分大小写。

`name`
:   （`string`）设置 [`Name`](https://gohugo.io/methods/resource/name/) 方法返回的值。支持 `:counter` 占位符。你可以用新名称与 `Get`、`GetMatch` 和 `Match` 方法一起使用。

`title`
:   （`string`）设置 [`Title`](https://gohugo.io/methods/resource/title/) 方法返回的值。支持 `:counter` 占位符。如果未设置，标题是相对于页面包的文件路径，或内容文件 front matter 中的 `title`。

`params`
:   （`map`）由 [`Params`](https://gohugo.io/methods/resource/params/) 方法返回的自定义参数映射。

Hugo 按顺序应用这些元素。对于 `name` 和 `title`，Hugo 使用第一个匹配页面资源的元素，并忽略后面的匹配。对于 `params`，Hugo 合并每个匹配元素的映射，对于重复的键，后面的元素优先。把最具体的 `src` 模式放在前面。

例如，考虑 leaf bundle 中的这些文件：

```
content/
└── inspections/
    └── engine/
        ├── checklist.pdf
        ├── guide.pdf
        ├── index.md
        ├── other_specs.pdf
        ├── photo_specs.pdf
        └── sunset.jpg
```

该页面包具有以下 front matter：

content/inspections/engine/index.md

yaml

toml

json

```
---
resources:
- name: header
  src: sunset.jpg
- src: '*specs.pdf'
  title: 'Specification #:counter'
- name: pdf-file-:counter.pdf
  params:
    icon: pdf
  src: '*.pdf'
title: Engine inspections
---
```

```
+++
title = 'Engine inspections'
[[resources]]
  name = 'header'
  src = 'sunset.jpg'
[[resources]]
  src = '*specs.pdf'
  title = 'Specification #:counter'
[[resources]]
  name = 'pdf-file-:counter.pdf'
  src = '*.pdf'
  [resources.params]
    icon = 'pdf'
+++
```

```
{
   "resources": [
      {
         "name": "header",
         "src": "sunset.jpg"
      },
      {
         "src": "*specs.pdf",
         "title": "Specification #:counter"
      },
      {
         "name": "pdf-file-:counter.pdf",
         "params": {
            "icon": "pdf"
         },
         "src": "*.pdf"
      }
   ],
   "title": "Engine inspections"
}
```

Hugo 分配这些值：

| 文件 | `Name` | `Title` | `Params.icon` |
| --- | --- | --- | --- |
| `checklist.pdf` | `pdf-file-1.pdf` | `checklist.pdf` | `pdf` |
| `guide.pdf` | `pdf-file-2.pdf` | `guide.pdf` | `pdf` |
| `other_specs.pdf` | `pdf-file-3.pdf` | `Specification #1` | `pdf` |
| `photo_specs.pdf` | `pdf-file-4.pdf` | `Specification #2` | `pdf` |
| `sunset.jpg` | `header` | `sunset.jpg` |  |

每个 `src` 模式对 `name` 有自己的 `:counter`，对 `title` 也有自己的 `:counter`，都从 1 开始。Hugo 按文件路径排序的页面资源顺序，为模式匹配的每个页面资源递增计数器。

## 多语言

文件名中没有语言标识符的页面资源会被页面的每种译文共享。默认情况下，在多语言单主机项目中，Hugo 只发布每个共享页面资源一次，而不是每种语言发布一次。

此行为仅限于 Markdown 内容。对于其它内容格式的页面，Hugo 会把它们的共享页面资源复制到每种语言。

考虑如下项目配置：

hugo.yaml

```
defaultContentLanguage: de
defaultContentLanguageInSubdir: true
languages:
  de:
    label: Deutsch
    locale: de-DE
    weight: 1
  en:
    label: English
    locale: en-US
    weight: 2
```

hugo.toml

```
defaultContentLanguage = 'de'
defaultContentLanguageInSubdir = true
[languages]
  [languages.de]
    label = 'Deutsch'
    locale = 'de-DE'
    weight = 1
  [languages.en]
    label = 'English'
    locale = 'en-US'
    weight = 2
```

hugo.json

```
{
   "defaultContentLanguage": "de",
   "defaultContentLanguageInSubdir": true,
   "languages": {
      "de": {
         "label": "Deutsch",
         "locale": "de-DE",
         "weight": 1
      },
      "en": {
         "label": "English",
         "locale": "en-US",
         "weight": 2
      }
   }
}
```

给定此配置，考虑如下内容结构：

```
content/
└── my-bundle/
    ├── a.jpg     <-- 共享页面资源
    ├── b.jpg     <-- 共享页面资源
    ├── c.de.jpg
    ├── c.en.jpg
    ├── index.de.md
    └── index.en.md
```

Hugo 把共享页面资源与默认内容语言的页面一起发布：

```
public/
├── de/
│   ├── my-bundle/
│   │   ├── a.jpg     <-- 共享页面资源
│   │   ├── b.jpg     <-- 共享页面资源
│   │   ├── c.de.jpg
│   │   └── index.html
│   └── index.html
├── en/
│   ├── my-bundle/
│   │   ├── c.en.jpg
│   │   └── index.html
│   └── index.html
└── index.html
```

这种方式减少了构建时间、存储需求、带宽消耗和部署时间。

要把 Markdown 链接和图片目标地址解析到正确位置，可使用链接和图片渲染钩子，通过 `Get` 方法获取页面资源，然后调用它的 `RelPermalink` 方法。

默认情况下，Hugo 使用[内置链接渲染钩子](https://gohugo.io/render-hooks/links/#embedded-render-hook)和[内置图片渲染钩子](https://gohugo.io/render-hooks/images/#embedded-render-hook)来解析这些目标地址。如果你的项目或其模块定义了自定义链接或图片渲染钩子，Hugo 会改用它们。

要改变此行为，可把 [`renderHooks.link.useEmbedded`](https://gohugo.io/configuration/markup/#renderhookslinkuseembedded) 或 [`renderHooks.image.useEmbedded`](https://gohugo.io/configuration/markup/#renderhooksimageuseembedded) 设为 `always` 或 `never`。

要每种语言都发布一次共享页面资源，可在项目配置中启用复制：

hugo.yaml

```
markup:
  goldmark:
    duplicateResourceFiles: true
```

hugo.toml

```
[markup]
  [markup.goldmark]
    duplicateResourceFiles = true
```

hugo.json

```
{
   "markup": {
      "goldmark": {
         "duplicateResourceFiles": true
      }
   }
}
```
