---
title: "Front matter"
weight: 3
---

# Front matter

使用 front matter 为内容添加元数据。

## 概述

每个内容文件顶部的 front matter 是这样的元数据，它：

- 描述内容
- 增强内容
- 与其他内容建立关系
- 控制站点的发布结构
- 决定模板选择

用某种序列化格式提供 front matter，可选 [JSON](https://www.json.org/)、[TOML](https://toml.io/) 或 [YAML](https://yaml.org/) 之一。Hugo 通过检查分隔 front matter 与页面内容的定界符来确定 front matter 的格式。

在本例中切换序列化格式，查看每种格式的 front matter 定界符：

content/example.md

yaml

toml

json

```
---
date: 2024-02-02T04:14:54-08:00
draft: false
params:
  author: John Smith
title: Example
weight: 10
---
```

```
+++
date = 2024-02-02T04:14:54-08:00
draft = false
title = 'Example'
weight = 10
[params]
  author = 'John Smith'
+++
```

```
{
   "date": "2024-02-02T04:14:54-08:00",
   "draft": false,
   "params": {
      "author": "John Smith"
   },
   "title": "Example",
   "weight": 10
}
```

front matter 字段可以是[布尔值](https://gohugo.io/quick-reference/glossary/#boolean)、[整数](https://gohugo.io/quick-reference/glossary/#integer)、[浮点数](https://gohugo.io/quick-reference/glossary/#float)、[字符串](https://gohugo.io/quick-reference/glossary/#string)、[数组](https://gohugo.io/quick-reference/glossary/#array)或[映射](https://gohugo.io/quick-reference/glossary/#map)。注意，TOML 格式还支持不带引号的日期/时间值。

## 字段

最常用的 front matter 字段是 `date`、`draft`、`title` 和 `weight`，但你可以用下面任意字段来指定元数据。

这些字段名是保留的。例如，你不能创建一个名为 `type` 的自定义字段。要创建自定义字段，请放在 `params` 键下，参见[参数](https://gohugo.io/content-management/front-matter/#parameters)。

要从模板中访问保留字段，请调用 `Page` 对象上相应的方法，各字段下文均有说明。

`aliases`
:   （`[]string`）由一个或多个[页面相对](https://gohugo.io/quick-reference/glossary/#page-relative)或[站点相对](https://gohugo.io/quick-reference/glossary/#site-relative)路径组成的数组，这些路径应重定向到当前页面。Hugo 在构建过程中把它们解析为[服务器相对](https://gohugo.io/quick-reference/glossary/#server-relative) URL。Hugo 会为每条路径创建一个重定向，参见 [aliases](https://gohugo.io/content-management/urls/#aliases)。在模板中通过 `Page` 对象的 [`Aliases`](https://gohugo.io/methods/page/aliases/) 方法访问这些值。

`build`
:   （`map`）[构建选项](https://gohugo.io/content-management/build-options/)组成的映射。

`cascade`
:   （`map`）由 front matter 键构成的映射（或映射数组），其值会向下传递给页面的后代，除非被自身或更近的祖先的 cascade 覆盖，参见 [cascade](https://gohugo.io/content-management/front-matter/#cascade-1)。

`date`
:   （`string`）与页面关联的日期，通常是创建日期。使用[日期格式](https://gohugo.io/content-management/front-matter/#dates)之一。在模板中通过 `Page` 对象的 [`Date`](https://gohugo.io/methods/page/date/) 方法访问该值。

`description`
:   （`string`）概念上不同于页面的 `summary`，描述通常渲染在发布后的 HTML 文件 `head` 元素内的 `meta` 元素中。在模板中通过 `Page` 对象的 [`Description`](https://gohugo.io/methods/page/description/) 方法访问该值。

`draft`
:   （`bool`）是否禁用渲染，除非你向 `hugo` 命令传入 `--buildDrafts` 标志。在模板中通过 `Page` 对象的 [`Draft`](https://gohugo.io/methods/page/draft/) 方法访问该值。

`expiryDate`
:   （`string`）页面过期日期。在过期当日或之后，Hugo 不渲染该页面，除非你向 `hugo` 命令传入 `--buildExpired` 标志。使用某种日期格式。在模板中通过 `Page` 对象的 [`ExpiryDate`](https://gohugo.io/methods/page/expirydate/) 方法访问该值。

`headless`
:   （`bool`）适用于[叶级页面包](https://gohugo.io/content-management/organization/#leaf-bundles)，是否把 `render` 和 `list` 构建选项设为 `never`，从而创建仅包含页面资源的无头页面包（headless bundle）。

`isCJKLanguage`
:   （`bool`）内容是否为 [CJK](https://gohugo.io/quick-reference/glossary/#cjk) 语言。该值决定 Hugo 如何计算字数，并影响 `Page` 对象上 [`FuzzyWordCount`](https://gohugo.io/methods/page/fuzzywordcount/)、[`ReadingTime`](https://gohugo.io/methods/page/readingtime/)、[`Summary`](https://gohugo.io/methods/page/summary/) 和 [`WordCount`](https://gohugo.io/methods/page/wordcount/) 方法的返回值。设置后，该值优先于项目配置中 [`hasCJKLanguage`](https://gohugo.io/configuration/all/#hascjklanguage) 设置所启用的自动检测。

`keywords`
:   （`[]string`）关键词数组，通常渲染在发布后的 HTML 文件 `head` 元素内的 `meta` 元素中，或用作[分类法](https://gohugo.io/quick-reference/glossary/#taxonomy)来对内容分类。在模板中通过 `Page` 对象的 [`Keywords`](https://gohugo.io/methods/page/keywords/) 方法访问这些值。

`lastmod`
:   （`string`）页面最后修改的日期。使用某种日期格式。在模板中通过 `Page` 对象的 [`Lastmod`](https://gohugo.io/methods/page/lastmod/) 方法访问该值。

`layout`
:   （`string`）用于[指定特定模板](https://gohugo.io/templates/lookup-order/#target-a-template)的自定义布局名称。在模板中通过 `Page` 对象的 [`Layout`](https://gohugo.io/methods/page/layout/) 方法访问该值。

`linkTitle`
:   （`string`）通常是 `title` 的较短版本。在模板中通过 `Page` 对象的 [`LinkTitle`](https://gohugo.io/methods/page/linktitle/) 方法访问该值。

`markup`
:   （`string`）与某个受支持的[内容格式](https://gohugo.io/content-management/formats/#classification)对应的标识符。如果未提供，Hugo 根据文件扩展名确定内容渲染器。

`menu`
:   [`menus`](https://gohugo.io/content-management/front-matter/#menus) 的别名。

`menus`
:   （`string`、`[]string` 或 `map`）如设置，Hugo 把页面加入给定的[菜单](https://gohugo.io/content-management/menus/#define-in-front-matter)。

`modified`
:   [`lastmod`](https://gohugo.io/content-management/front-matter/#lastmod) 的别名。

`outputs`
:   （`[]string`）要渲染的[输出格式](https://gohugo.io/configuration/output-formats/)，覆盖[页面类型的输出格式](https://gohugo.io/configuration/outputs/#outputs-per-page)。

`params`
:   （`map`）自定义页面参数组成的映射。

`pubdate`
:   [`publishDate`](https://gohugo.io/content-management/front-matter/#publishdate) 的别名。

`publishDate`
:   （`string`）页面发布日期。在发布日期之前，Hugo 不渲染该页面，除非你向 `hugo` 命令传入 `--buildFuture` 标志。使用某种日期格式。在模板中通过 `Page` 对象的 [`PublishDate`](https://gohugo.io/methods/page/publishdate/) 方法访问该值。

`published`
:   `publishDate` 的别名。

`resources`
:   （`map array`）由映射组成的数组，为[页面资源](https://gohugo.io/content-management/page-resources/#metadata)提供元数据。每个元素支持 `src`、`name`、`title` 和 `params` 键。

`sitemap`
:   （`map`）[站点地图模板](https://gohugo.io/templates/sitemap/)的选项映射。在模板中通过 `Page` 对象的 [`Sitemap`](https://gohugo.io/methods/page/sitemap/) 方法访问这些值。

`sites`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   （`map`）一个映射，用于为页面定义[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)和[站点补集](https://gohugo.io/quick-reference/glossary/#sites-complements)。

    content/_index.md

    yaml

    toml

    json

```
---
sites:
  complements:
    versions:
    - v3.*.*
  matrix:
    languages:
    - en
    - fr
    roles:
    - '**'
    versions:
    - v1.2.*
    - v2.*.*
title: Home
---
```

```
+++
title = 'Home'
[sites]
  [sites.complements]
    versions = ['v3.*.*']
  [sites.matrix]
    languages = ['en', 'fr']
    roles = ['**']
    versions = ['v1.2.*', 'v2.*.*']
+++
```

```
{
   "sites": {
      "complements": {
         "versions": [
            "v3.*.*"
         ]
      },
      "matrix": {
         "languages": [
            "en",
            "fr"
         ],
         "roles": [
            "**"
         ],
         "versions": [
            "v1.2.*",
            "v2.*.*"
         ]
      }
   },
   "title": "Home"
}
```

`slug`
:   （`string`）覆盖 URL 路径的最后一段，参见 [slug](https://gohugo.io/content-management/urls/#slug)。不适用于 `home` 页面。在模板中通过 `Page` 对象的 [`Slug`](https://gohugo.io/methods/page/slug/) 方法访问该值。

`summary`
:   （`string`）概念上不同于页面的 `description`，摘要要么概括内容，要么作为引导读者访问页面的 teaser。在模板中通过 `Page` 对象的 [`RawSummary`](https://gohugo.io/methods/page/rawsummary/) 方法访问该值，或用 `Summary` 方法渲染它。

`title`
:   （`string`）页面标题。在模板中通过 `Page` 对象的 [`Title`](https://gohugo.io/methods/page/title/) 方法访问该值。

`translationKey`
:   （`string`）一个任意值，用于把同一页面的两个或更多译文关联起来。如果未设置，Hugo 使用页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)作为其翻译键，因此不同语言中逻辑路径相同的页面互为译文。设置该字段可以关联逻辑路径不同的译文，例如文件名被翻译的页面。在模板中通过 `Page` 对象的 [`TranslationKey`](https://gohugo.io/methods/page/translationkey/) 方法访问翻译键。

`type`
:   （`string`）[内容类型](https://gohugo.io/quick-reference/glossary/#content-type)，覆盖从页面所在顶层 section 派生出的值。在模板中通过 `Page` 对象的 [`Type`](https://gohugo.io/methods/page/type/) 方法访问该值。你也可以设置该字段来指定特定模板。

`unpublishdate`
:   [`expirydate`](https://gohugo.io/content-management/front-matter/#expirydate) 的别名。

`url`
:   （`string`）覆盖整个 URL 路径，参见 [url](https://gohugo.io/content-management/urls/#url)。不适用于 `home` 页面。

`weight`
:   （`int`）页面[权重](https://gohugo.io/quick-reference/glossary/#weight)，用于在[页面集合](https://gohugo.io/quick-reference/glossary/#page-collection)中排列页面。在模板中通过 `Page` 对象的 [`Weight`](https://gohugo.io/methods/page/weight/) 方法访问该值。

## 参数

在 front matter 的 `params` 键下指定自定义页面参数：

content/example.md

yaml

toml

json

```
---
date: 2024-02-02T04:14:54-08:00
draft: false
params:
  author: John Smith
title: Example
weight: 10
---
```

```
+++
date = 2024-02-02T04:14:54-08:00
draft = false
title = 'Example'
weight = 10
[params]
  author = 'John Smith'
+++
```

```
{
   "date": "2024-02-02T04:14:54-08:00",
   "draft": false,
   "params": {
      "author": "John Smith"
   },
   "title": "Example",
   "weight": 10
}
```

在模板中通过 `Page` 对象的 [`Params`](https://gohugo.io/methods/page/params/) 或 [`Param`](https://gohugo.io/methods/page/param/) 方法访问这些值。

## 分类法

通过在 front matter 添加分类术语来对内容分类。例如，给定如下项目配置：

hugo.

yaml

toml

json

```
taxonomies:
  genre: genres
  tag: tags
```

```
[taxonomies]
  genre = 'genres'
  tag = 'tags'
```

```
{
   "taxonomies": {
      "genre": "genres",
      "tag": "tags"
   }
}
```

在 front matter 中添加分类术语：

content/example.md

yaml

toml

json

```
---
date: 2024-02-02T04:14:54-08:00
draft: false
genres:
- mystery
- romance
params:
  author: John Smith
tags:
- red
- blue
title: Example
weight: 10
---
```

```
+++
date = 2024-02-02T04:14:54-08:00
draft = false
genres = ['mystery', 'romance']
tags = ['red', 'blue']
title = 'Example'
weight = 10
[params]
  author = 'John Smith'
+++
```

```
{
   "date": "2024-02-02T04:14:54-08:00",
   "draft": false,
   "genres": [
      "mystery",
      "romance"
   ],
   "params": {
      "author": "John Smith"
   },
   "tags": [
      "red",
      "blue"
   ],
   "title": "Example",
   "weight": 10
}
```

你可以在以下任意[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)的 front matter 中添加分类术语：

- `home`
- `page`
- `section`
- `taxonomy`
- `term`

在模板中通过 `Page` 对象的 [`Params`](https://gohugo.io/methods/page/params/) 或 [`GetTerms`](https://gohugo.io/methods/page/getterms/) 方法访问分类术语。例如：

layouts/page.html

```
{{ with .GetTerms "tags" }}
  <p>Tags</p>
  <ul>
    {{ range . }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

Hugo 根据术语创建每个 term 页面的 URL，并移除大部分标点。为避免两个术语发布到同一个 URL，请遵循[术语名称](https://gohugo.io/content-management/taxonomies/#term-names)的准则。

## 级联

对于多语言项目，在[项目配置中定义 cascade 值](https://gohugo.io/configuration/cascade/)通常更高效。这样可以避免为每种语言重复相同的 cascade 值。

*级联*（cascade）是指把来自某个*[分支](https://gohugo.io/quick-reference/glossary/#branch)页面*或项目配置的[*front matter*](https://gohugo.io/quick-reference/glossary/#front-matter)值应用到后代页面。如果后代已经定义了该字段，或者更近的祖先分支、或 cascade 数组中更早的元素已经为同一字段设置了值，Hugo 就不会级联该值。使用[*页面匹配器*](https://gohugo.io/quick-reference/glossary/#page-matcher)可以把级联限制到页面子集。

例如，把 `color` 页面参数从主页级联到它的所有后代：

content/_index.md

yaml

toml

json

```
---
cascade:
  params:
    color: red
title: Home
---
```

```
+++
title = 'Home'
[cascade]
  [cascade.params]
    color = 'red'
+++
```

```
{
   "cascade": {
      "params": {
         "color": "red"
      }
   },
   "title": "Home"
}
```

### 目标

`target` 键接受一个[页面匹配器](https://gohugo.io/quick-reference/glossary/#page-matcher)，把级联值限制到页面子集。如果未指定目标，值会级联到所有后代页面。

*页面匹配器*按逻辑路径、页面类型、环境或站点筛选页面。可以用下列任意关键字的组合来指定筛选条件。

`environment`
:   （`string`）匹配构建[环境](https://gohugo.io/quick-reference/glossary/#environment)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{staging,production}`。

`kind`
:   （`string`）匹配[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{taxonomy,term}`。

`lang`
:   [v0.153.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   改用 [`sites`](https://gohugo.io/content-management/front-matter/#sites) 设置。

`path`
:   （`string`）匹配页面[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{/books,/books/**}`。

`sites`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   （`map`）匹配任意[内容维度](https://gohugo.io/quick-reference/glossary/#content-dimension)（包括语言、版本和角色）组合的[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)。

例如，把 `color` 页面参数从主页级联到 `articles` section 及其后代：

hugo.

yaml

toml

json

```
cascade:
  params:
    color: red
  target:
    path: '{/articles,/articles/**}'
```

```
[cascade]
  [cascade.params]
    color = 'red'
  [cascade.target]
    path = '{/articles,/articles/**}'
```

```
{
   "cascade": {
      "params": {
         "color": "red"
      },
      "target": {
         "path": "{/articles,/articles/**}"
      }
   }
}
```

### 数组

定义一个 cascade 映射数组，对不同目标应用不同的值。例如：

content/_index.md

yaml

toml

json

```
---
cascade:
- params:
    color: red
  target:
    path: '{/articles,/articles/**}'
- params:
    color: blue
  target:
    path: '{/tutorials,/tutorials/**}'
title: Home
---
```

```
+++
title = 'Home'
[[cascade]]
  [cascade.params]
    color = 'red'
  [cascade.target]
    path = '{/articles,/articles/**}'
[[cascade]]
  [cascade.params]
    color = 'blue'
  [cascade.target]
    path = '{/tutorials,/tutorials/**}'
+++
```

```
{
   "cascade": [
      {
         "params": {
            "color": "red"
         },
         "target": {
            "path": "{/articles,/articles/**}"
         }
      },
      {
         "params": {
            "color": "blue"
         },
         "target": {
            "path": "{/tutorials,/tutorials/**}"
         }
      }
   ],
   "title": "Home"
}
```

## Emacs Org Mode

如果你的[内容格式](https://gohugo.io/content-management/formats/)是 [Emacs Org Mode](https://orgmode.org/)，可以用 Org Mode 关键字提供 front matter。例如：

content/example.org

```
#+TITLE: Example
#+DATE: 2024-02-02T04:14:54-08:00
#+DRAFT: false
#+AUTHOR: John Smith
#+GENRES: mystery
#+GENRES: romance
#+TAGS: red
#+TAGS: blue
#+WEIGHT: 10
```

注意，你也可以把数组元素写在一行上：

content/example.org

```
#+TAGS[]: red blue
```

## 日期

填充日期字段时，无论是[自定义页面参数](https://gohugo.io/content-management/front-matter/#parameters)还是四个预定义字段之一（[`date`](https://gohugo.io/content-management/front-matter/#date)、[`expiryDate`](https://gohugo.io/content-management/front-matter/#expirydate)、[`lastmod`](https://gohugo.io/content-management/front-matter/#lastmod)、[`publishDate`](https://gohugo.io/content-management/front-matter/#publishdate)），都使用以下可解析格式之一：

| 格式 | 时区偏移 |
| --- | --- |
| `2023-10-15T13:18:50-07:00` | `-07:00` |
| `2023-10-15T13:18:50-0700` | `-07:00` |
| `2023-10-15T13:18:50Z` | `+00:00` |
| `2023-10-15T13:18:50` | 无 |
| `2023-10-15` | 无 |
| `15 Oct 2023` | 无 |

最后三个例子不包含时区偏移。

TOML 格式还支持不带引号的日期/时间值。

如果日期/时间字符串包含时区偏移，Hugo 使用该偏移。否则，Hugo 使用项目配置中 [`timeZone`](https://gohugo.io/configuration/all/#timezone) 设置所指定的时区，回退到 `Etc/UTC`。
