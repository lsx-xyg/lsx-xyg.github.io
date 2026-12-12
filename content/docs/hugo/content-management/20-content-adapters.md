---
title: "内容适配器"
weight: 20
---

# 内容适配器

创建内容适配器，在构建项目时动态添加内容。

## 概述

内容适配器是在构建站点时动态创建页面的模板。例如，使用内容适配器从远程数据源（如 JSON、TOML、YAML 或 XML）创建页面。

与位于 `layouts` 目录的模板不同，内容适配器位于 `content` 目录中，每种语言每个目录最多一个。当内容适配器创建页面时，页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)将相对于该内容适配器。

```
content/
├── articles/
│   ├── _index.md
│   ├── article-1.md
│   └── article-2.md
├── books/
│   ├── _content.gotmpl  <-- 内容适配器
│   └── _index.md
└── films/
    ├── _content.gotmpl  <-- 内容适配器
    └── _index.md
```

每个内容适配器命名为 `_content.gotmpl`，使用与 `layouts` 目录中模板相同的[语法](https://gohugo.io/templates/introduction/)。你可以在内容适配器中使用任何[模板函数](https://gohugo.io/functions/)，以及下面描述的方法。

## 方法

在内容适配器中使用这些方法。

`AddPage`
:   向站点添加一个页面。

    content/books/\_content.gotmpl

```
{{ $content := dict
  "mediaType" "text/markdown"
  "value" "The _Hunchback of Notre Dame_ was written by Victor Hugo."
}}
{{ $page := dict
  "content" $content
  "kind" "page"
  "path" "the-hunchback-of-notre-dame"
  "title" "The Hunchback of Notre Dame"
}}
{{ .AddPage $page }}
```

`AddResource`
:   向站点添加一个页面资源。

    content/books/\_content.gotmpl

```
{{ with resources.Get "images/a.jpg" }}
  {{ $content := dict
    "mediaType" .MediaType.Type
    "value" .
  }}
  {{ $resource := dict
    "content" $content
    "path" "the-hunchback-of-notre-dame/cover.jpg"
  }}
  {{ $.AddResource $resource }}
{{ end }}
```

    然后用类似下面的方式检索新的页面资源：

    layouts/page.html

```
{{ with .Resources.Get "cover.jpg" }}
  <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
{{ end }}
```

`Site`
:   （`Site`）返回页面将被添加到的站点。

    content/books/\_content.gotmpl

```
{{ .Site.Title }}
```

    当 Hugo 执行内容适配器时，`Site` 对象尚未完全初始化。依赖已构建页面的方法（如 `Site.Pages`）在此阶段不可用，会返回错误。

`Store`
:   （`maps.Scratch`）返回一个持久化的数据结构，用于存储和操作带键的值。其主要用途是在设置了 [EnableAllLanguages](https://gohugo.io/content-management/content-adapters/#enablealllanguages) 时，在各次执行之间传递值。参见[示例](https://gohugo.io/methods/page/store/)。

    content/books/\_content.gotmpl

```
{{ .Store.Set "key" "value" }}
{{ .Store.Get "key" }}
```

`EnableAllLanguages`
:   默认情况下，Hugo 只对[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)中第一个匹配的站点执行一次内容适配器。使用此方法把执行扩展到所有语言，同时保持当前角色和版本。

    要更精细地控制，可在 front matter 或内容挂载中定义 `sites.matrix`。

    content/books/\_content.gotmpl

```
{{ .EnableAllLanguages }}
{{ $content := dict
  "mediaType" "text/markdown"
  "value" "The _Hunchback of Notre Dame_ was written by Victor Hugo."
}}
{{ $page := dict
  "content" $content
  "kind" "page"
  "path" "the-hunchback-of-notre-dame"
  "title" "The Hunchback of Notre Dame"
}}
{{ .AddPage $page }}
```

`EnableAllDimensions`
:   默认情况下，Hugo 只对[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)中第一个匹配的站点执行一次内容适配器。使用此方法把执行扩展到语言、版本和角色的每一种可能组合。

    要更精细地控制，可在 front matter 或内容挂载中定义 `sites.matrix`。

## Page 映射

你可以在传给 [`AddPage`](https://gohugo.io/content-management/content-adapters/#addpage) 方法的映射中设置任意 [front matter 字段](https://gohugo.io/content-management/front-matter/#fields)，但有以下例外：

- 不设置 `markup` 字段，而是按下述指定 `content.mediaType`。
- 不在顶层设置分类法键（如 `tags` 和 `categories`），而是把它们放在 `params` 映射内。

下表描述最常传给 `AddPage` 方法的字段。

| 键 | 描述 | 必需 |
| --- | --- | --- |
| `content.mediaType` | 内容的[媒体类型](https://en.wikipedia.org/wiki/Media_type)。默认为 `text/markdown`。参见[内容格式](https://gohugo.io/content-management/formats/#classification)的示例。 |  |
| `content.value` | 字符串形式的内容值。 |  |
| `dates.date` | 以 `time.Time` 值表示的页面创建日期。 |  |
| `dates.expiryDate` | 以 `time.Time` 值表示的页面过期日期。 |  |
| `dates.lastmod` | 以 `time.Time` 值表示的页面最后修改日期。 |  |
| `dates.publishDate` | 以 `time.Time` 值表示的页面发布日期。 |  |
| `params` | 页面参数的映射。 |  |
| `path` | 页面相对于内容适配器的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。不要包含开头斜杠或文件扩展名。 | ✔️ |
| `title` | 页面标题。 |  |

虽然 `path` 是唯一必需的字段，但我们建议同时设置 `title`。

设置 `path` 时，Hugo 会把给定字符串转换为逻辑路径。例如，把 `path` 设为 `A B C` 会产生逻辑路径 `/section/a-b-c`。

## Resource 映射

用下面的字段构造传给 [`AddResource`](https://gohugo.io/content-management/content-adapters/#addresource) 方法的映射。

| 键 | 描述 | 必需 |
| --- | --- | --- |
| `content.mediaType` | 内容的[媒体类型](https://en.wikipedia.org/wiki/Media_type)。 | ✔️ |
| `content.value` | 字符串或资源形式的内容值。 | ✔️ |
| `name` | 资源名称。 |  |
| `params` | 资源参数的映射。 |  |
| `path` | 资源相对于内容适配器的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。不要包含开头斜杠。 | ✔️ |
| `title` | 资源标题。 |  |

当 `content.value` 是字符串时，Hugo 会生成一个相对于页面的[发布路径](https://gohugo.io/quick-reference/glossary/#publication-path)的新资源。但是，如果 `content.value` 已经是资源，Hugo 会直接使用它的值，并相对于站点根目录发布它。后一种方法更高效。

设置 `path` 时，Hugo 会把给定字符串转换为逻辑路径。例如，把 `path` 设为 `A B C/cover.jpg` 会产生逻辑路径 `/section/a-b-c/cover.jpg`。

## 示例

从远程数据创建页面，每个页面代表一篇书评。

**第 1 步**
:   创建内容结构。

```
content/
└── books/
    ├── _content.gotmpl  <-- 内容适配器
    └── _index.md
```

**第 2 步**
:   检查远程数据，确定如何把键值对映射到 front matter 字段。  
    <https://gohugo.io/shared/examples/data/books.json>

**第 3 步**
:   创建内容适配器。

    content/books/\_content.gotmpl

```
{{/* Get remote data. */}}
{{ $data := dict }}
{{ $url := "https://gohugo.io/shared/examples/data/books.json" }}
{{ with try (resources.GetRemote $url) }}
  {{ with .Err }}
    {{ errorf "Unable to get remote resource %s: %s" $url . }}
  {{ else with .Value }}
    {{ $data = . | transform.Unmarshal }}
  {{ else }}
    {{ errorf "Unable to get remote resource %s" $url }}
  {{ end }}
{{ end }}

{{/* Add pages and page resources. */}}
{{ range $data }}

  {{/* Add page. */}}
  {{ $content := dict "mediaType" "text/markdown" "value" .summary }}
  {{ $dates := dict "date" (time.AsTime .date) }}
  {{ $params := dict "author" .author "isbn" .isbn "rating" .rating "tags" .tags }}
  {{ $page := dict
    "content" $content
    "dates" $dates
    "kind" "page"
    "params" $params
    "path" .title
    "title" .title
  }}
  {{ $.AddPage $page }}

  {{/* Add page resource. */}}
  {{ $item := . }}
  {{ with $url := $item.cover }}
    {{ with try (resources.GetRemote $url) }}
      {{ with .Err }}
        {{ errorf "Unable to get remote resource %s: %s" $url . }}
      {{ else with .Value }}
        {{ $content := dict "mediaType" .MediaType.Type "value" .Content }}
        {{ $params := dict "alt" $item.title }}
        {{ $resource := dict
          "content" $content
          "params" $params
          "path" (printf "%s/cover.%s" $item.title .MediaType.SubType)
        }}
        {{ $.AddResource $resource }}
      {{ else }}
        {{ errorf "Unable to get remote resource %s" $url }}
      {{ end }}
    {{ end }}
  {{ end }}

{{ end }}
```

**第 4 步**
:   创建 *page* 模板来渲染每篇书评。

    layouts/books/page.html

```
{{ define "main" }}
  <h1>{{ .Title }}</h1>

  {{ with .Resources.GetMatch "cover.*" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="{{ .Params.alt }}">
  {{ end }}

  <p>Author: {{ .Params.author }}</p>

  <p>
    ISBN: {{ .Params.isbn }}<br>
    Rating: {{ .Params.rating }}<br>
    Review date: {{ .Date | time.Format ":date_long" }}
  </p>

  {{ with .GetTerms "tags" }}
    <p>Tags:</p>
    <ul>
      {{ range . }}
        <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
      {{ end }}
    </ul>
  {{ end }}

  {{ .Content }}
{{ end }}
```

## 多语言项目

对于多语言项目，你可以：

1. 使用上面所述的 [`EnableAllLanguages`](https://gohugo.io/content-management/content-adapters/#enablealllanguages) 方法，为所有语言创建一个内容适配器。
2. 为每种语言创建独立的内容适配器。参见下面的示例。

### 按文件名翻译

给定如下项目配置：

hugo.yaml

```
languages:
  de:
    weight: 2
  en:
    weight: 1
```

hugo.toml

```
[languages]
  [languages.de]
    weight = 2
  [languages.en]
    weight = 1
```

hugo.json

```
{
   "languages": {
      "de": {
         "weight": 2
      },
      "en": {
         "weight": 1
      }
   }
}
```

在内容适配器的文件名中包含语言标识符。

```
content/
└── books/
    ├── _content.de.gotmpl
    ├── _content.en.gotmpl
    ├── _index.de.md
    └── _index.en.md
```

### 按目录翻译

给定如下项目配置：

hugo.yaml

```
languages:
  de:
    contentDir: content/de
    weight: 2
  en:
    contentDir: content/en
    weight: 1
```

hugo.toml

```
[languages]
  [languages.de]
    contentDir = 'content/de'
    weight = 2
  [languages.en]
    contentDir = 'content/en'
    weight = 1
```

hugo.json

```
{
   "languages": {
      "de": {
         "contentDir": "content/de",
         "weight": 2
      },
      "en": {
         "contentDir": "content/en",
         "weight": 1
      }
   }
}
```

在每个目录中创建一个内容适配器：

```
content/
├── de/
│   └── books/
│       ├── _content.gotmpl
│       └── _index.md
└── en/
    └── books/
        ├── _content.gotmpl
        └── _index.md
```

## 页面冲突

当两个或更多页面具有相同的发布路径时会发生冲突。由于并发性，已发布页面的内容是不确定的。考虑这个例子：

```
content/
└── books/
    ├── _content.gotmpl  <-- 内容适配器
    ├── _index.md
    └── the-hunchback-of-notre-dame.md
```

如果内容适配器也创建 `books/the-hunchback-of-notre-dame`，则已发布页面的内容是不确定的。你无法定义处理顺序。

要检测页面冲突，可在构建项目时使用 `--printPathWarnings` 标志。
