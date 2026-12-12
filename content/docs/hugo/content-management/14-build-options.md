---
title: "构建选项"
weight: 14
---

# 构建选项

构建选项有助于定义 Hugo 在构建项目时应如何处理给定页面。

构建选项存储在一个名为 `build` 的保留 front matter 对象中，具有以下默认值：

content/example/index.md

yaml

toml

json

```
---
build:
  list: always
  publishResources: true
  render: always
---
```

```
+++
[build]
  list = 'always'
  publishResources = true
  render = 'always'
+++
```

```
{
   "build": {
      "list": "always",
      "publishResources": true,
      "render": "always"
   }
}
```

`list`
:   何时把页面包含在页面集合中。指定以下之一：

    - `always`：把页面包含在*所有*页面集合中。例如 `site.RegularPages`、`.Pages` 等。这是默认值。
    - `local`：把页面包含在*局部*页面集合中。例如 `.RegularPages`、`.Pages` 等。使用此选项可创建完全可导航但无头（headless）的内容章节。
    - `never`：不把页面包含在*任何*页面集合中。

`publishResources`
:   适用于[页面包](https://gohugo.io/content-management/organization/#page-bundles)，决定是否发布关联的[页面资源](https://gohugo.io/content-management/page-resources/)。指定以下之一：

    - `true`：总是发布资源。这是默认值。
    - `false`：只有当模板调用资源的 [`Permalink`](https://gohugo.io/methods/resource/permalink/)、[`RelPermalink`](https://gohugo.io/methods/resource/relpermalink/) 或 [`Publish`](https://gohugo.io/methods/resource/publish/) 方法，或把它传给 [`resources.Publish`](https://gohugo.io/functions/resources/publish/) 函数时，才发布该资源。

`render`
:   何时渲染页面。指定以下之一：

    - `always`：总是把页面渲染到磁盘。这是默认值。
    - `link`：不把页面渲染到磁盘，但分配 `Permalink` 和 `RelPermalink` 值。
    - `never`：从不把页面渲染到磁盘，并把它排除在所有页面集合之外。

[`Page.GetPage`](https://gohugo.io/methods/page/getpage/) 和 [`Site.GetPage`](https://gohugo.io/methods/site/getpage/) 方法返回任意页面，无论其构建选项如何。

## 无头页面

创建一个未发布的页面，你可以把它的内容和资源包含在其它页面中。考虑如下内容结构：

```
content/
├── headless/
│   ├── a.jpg
│   ├── b.jpg
│   └── index.md  <-- leaf bundle
└── _index.md     <-- 首页
```

在 leaf bundle 的 front matter 中设置构建选项：

content/headless/index.md

yaml

toml

json

```
---
build:
  list: never
  publishResources: false
  render: never
title: Headless page
---
```

```
+++
title = 'Headless page'
[build]
  list = 'never'
  publishResources = false
  render = 'never'
+++
```

```
{
   "build": {
      "list": "never",
      "publishResources": false,
      "render": "never"
   },
   "title": "Headless page"
}
```

在 *home* 模板中使用 `Site.GetPage` 方法把内容和图片包含在首页上：

layouts/home.html

```
{{ with site.GetPage "/headless" }}
  {{ .Content }}
  {{ range .Resources.ByType "image" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

构建项目时，`public` 目录的结构如下：

```
public/
├── headless/
│   ├── a.jpg
│   └── b.jpg
└── index.html
```

Hugo 不会为无头页面发布 HTML 文件。尽管 `publishResources` 为 `false`，Hugo 仍会发布页面资源，因为模板对每个资源调用了 `RelPermalink` 方法。

## 无头章节

创建一个未发布的章节，你可以把它的内容和资源包含在其它页面中。考虑如下内容结构：

```
content/
├── headless/
│   ├── note-1/
│   │   ├── a.jpg
│   │   ├── b.jpg
│   │   └── index.md  <-- leaf bundle
│   ├── note-2/
│   │   ├── c.jpg
│   │   ├── d.jpg
│   │   └── index.md  <-- leaf bundle
│   └── _index.md     <-- branch bundle
└── _index.md         <-- 首页
```

在 branch bundle 的 front matter 中设置构建选项，使用 `cascade` 关键字把值应用到后代页面：

content/headless/\_index.md

yaml

toml

json

```
---
cascade:
- build:
    list: local
    publishResources: false
    render: never
title: Headless section
---
```

```
+++
title = 'Headless section'
[[cascade]]
  [cascade.build]
    list = 'local'
    publishResources = false
    render = 'never'
+++
```

```
{
   "cascade": [
      {
         "build": {
            "list": "local",
            "publishResources": false,
            "render": "never"
         }
      }
   ],
   "title": "Headless section"
}
```

把 `list` 设为 `local` 会把后代页面包含在局部页面集合中，例如章节页面上 `Pages` 方法返回的集合。

在 *home* 模板中使用 `Site.GetPage` 方法把内容和图片包含在首页上：

layouts/home.html

```
{{ with site.GetPage "/headless" }}
  {{ range .Pages }}
    {{ .Content }}
    {{ range .Resources.ByType "image" }}
      <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
    {{ end }}
  {{ end }}
{{ end }}
```

构建项目时，`public` 目录的结构如下：

```
public/
├── headless/
│   ├── note-1/
│   │   ├── a.jpg
│   │   └── b.jpg
│   └── note-2/
│       ├── c.jpg
│       └── d.jpg
└── index.html
```

Hugo 不会为章节页面或其后代页面发布 HTML 文件。尽管 `publishResources` 为 `false`，Hugo 仍会发布页面资源，因为模板对每个资源调用了 `RelPermalink` 方法。

## 列出但不发布

发布章节页面但不发布后代页面。例如，考虑如下词汇表的内容结构：

```
content/
├── glossary/
│   ├── _index.md
│   ├── bar.md
│   ├── baz.md
│   └── foo.md
└── _index.md
```

在 branch bundle 的 front matter 中设置构建选项，使用 `cascade` 关键字把值应用到后代页面：

content/glossary/\_index.md

yaml

toml

json

```
---
build:
  render: always
cascade:
- build:
    list: local
    publishResources: false
    render: never
title: Glossary
---
```

```
+++
title = 'Glossary'
[build]
  render = 'always'
[[cascade]]
  [cascade.build]
    list = 'local'
    publishResources = false
    render = 'never'
+++
```

```
{
   "build": {
      "render": "always"
   },
   "cascade": [
      {
         "build": {
            "list": "local",
            "publishResources": false,
            "render": "never"
         }
      }
   ],
   "title": "Glossary"
}
```

在 *section* 模板中使用 `Pages` 方法渲染词汇表：

layouts/glossary/section.html

```
<dl>
  {{ range .Pages }}
    <dt>{{ .Title }}</dt>
    <dd>{{ .Content }}</dd>
  {{ end }}
</dl>
```

构建项目时，`public` 目录的结构如下：

```
public/
├── glossary/
│   └── index.html
└── index.html
```

## 发布但不列出

发布章节的后代页面但不发布章节页面本身。考虑如下内容结构：

```
content/
├── books/
│   ├── _index.md
│   ├── book-1.md
│   └── book-2.md
└── _index.md
```

在 branch bundle 的 front matter 中设置构建选项：

content/books/\_index.md

yaml

toml

json

```
---
build:
  list: never
  render: never
title: Books
---
```

```
+++
title = 'Books'
[build]
  list = 'never'
  render = 'never'
+++
```

```
{
   "build": {
      "list": "never",
      "render": "never"
   },
   "title": "Books"
}
```

构建项目时，`public` 目录的结构如下：

```
public/
├── books/
│   ├── book-1/
│   │   └── index.html
│   └── book-2/
│       └── index.html
└── index.html
```

## 有条件地隐藏章节

例如，一个文档站点有一个贡献者团队，可以使用 20 个自定义短代码。每个短代码接受几个参数，需要文档供贡献者在使用时参考。

与其为短代码编写外部文档，不如包含一个 `internal` 章节，当你为生产环境构建时 Hugo 会隐藏它。考虑如下内容结构：

```
content/
├── internal/
│   ├── shortcodes/
│   │   ├── _index.md
│   │   ├── shortcode-1.md
│   │   └── shortcode-2.md
│   └── _index.md
├── reference/
│   ├── _index.md
│   ├── reference-1.md
│   └── reference-2.md
├── tutorials/
│   ├── _index.md
│   ├── tutorial-1.md
│   └── tutorial-2.md
└── _index.md
```

在 branch bundle 的 front matter 中设置构建选项，使用 `cascade` 关键字把值应用到后代页面，并使用 `target` 关键字把它们只在生产环境中应用：

content/internal/\_index.md

yaml

toml

json

```
cascade:
- build:
    list: never
    render: never
  target:
    environment: production
title: Internal
```

```
title = 'Internal'
[[cascade]]
  [cascade.build]
    list = 'never'
    render = 'never'
  [cascade.target]
    environment = 'production'
```

```
{
   "cascade": [
      {
         "build": {
            "list": "never",
            "render": "never"
         },
         "target": {
            "environment": "production"
         }
      }
   ],
   "title": "Internal"
}
```

当你为生产环境构建项目时，`public` 目录的结构如下：

```
public/
├── reference/
│   ├── reference-1/
│   │   └── index.html
│   ├── reference-2/
│   │   └── index.html
│   └── index.html
├── tutorials/
│   ├── tutorial-1/
│   │   └── index.html
│   ├── tutorial-2/
│   │   └── index.html
│   └── index.html
└── index.html
```
