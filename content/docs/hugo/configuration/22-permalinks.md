---
title: "永久链接"
weight: 22
---

# 配置永久链接

配置永久链接（permalinks）。

用 `permalinks` 配置为页面定义自定义 URL 模式。Hugo 支持两种形式：用于简单的基于 section 的模式的映射（map）形式，以及支持[页面匹配器](https://gohugo.io/quick-reference/glossary/#page-matcher)以进行更精确定位的数组（array）形式。

[`url`](https://gohugo.io/content-management/front-matter/#url) front matter 字段会覆盖任何匹配的永久链接模式。

## 映射形式

为每个顶层[section](https://gohugo.io/quick-reference/glossary/#section)定义 URL 模式，以[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)为键。例如，此配置为 `articles` section 页面及其后代定义 URL 模式：

hugo.

yaml

toml

json

```
permalinks:
  page:
    articles: /blog/:year/:month/:slug/
  section:
    articles: /blog/
```

```
[permalinks]
  [permalinks.page]
    articles = '/blog/:year/:month/:slug/'
  [permalinks.section]
    articles = '/blog/'
```

```
{
   "permalinks": {
      "page": {
         "articles": "/blog/:year/:month/:slug/"
      },
      "section": {
         "articles": "/blog/"
      }
   }
}
```

支持的页面类型有 `home`、`page`、`section`、`taxonomy` 和 `term`。

要按语言配置永久链接，把 `permalinks` 键嵌套在语言键下：

hugo.

yaml

toml

json

```
languages:
  de:
    label: Deutsch
    locale: de-DE
    permalinks:
      page:
        articles: /artikel/:year/:month/:slug/
      section:
        articles: /artikel/
    weight: 1
  en:
    label: English
    locale: en-US
    permalinks:
      page:
        articles: /blog/:year/:month/:slug/
      section:
        articles: /blog/
    weight: 2
```

```
[languages]
  [languages.de]
    label = 'Deutsch'
    locale = 'de-DE'
    weight = 1
    [languages.de.permalinks]
      [languages.de.permalinks.page]
        articles = '/artikel/:year/:month/:slug/'
      [languages.de.permalinks.section]
        articles = '/artikel/'
  [languages.en]
    label = 'English'
    locale = 'en-US'
    weight = 2
    [languages.en.permalinks]
      [languages.en.permalinks.page]
        articles = '/blog/:year/:month/:slug/'
      [languages.en.permalinks.section]
        articles = '/blog/'
```

```
{
   "languages": {
      "de": {
         "label": "Deutsch",
         "locale": "de-DE",
         "permalinks": {
            "page": {
               "articles": "/artikel/:year/:month/:slug/"
            },
            "section": {
               "articles": "/artikel/"
            }
         },
         "weight": 1
      },
      "en": {
         "label": "English",
         "locale": "en-US",
         "permalinks": {
            "page": {
               "articles": "/blog/:year/:month/:slug/"
            },
            "section": {
               "articles": "/blog/"
            }
         },
         "weight": 2
      }
   }
}
```

映射形式不支持 `target` 键。要用[页面匹配器](https://gohugo.io/quick-reference/glossary/#page-matcher)应用 URL 模式，请使用[数组形式](https://gohugo.io/configuration/permalinks/#array-form)。

## 数组形式

[v0.161.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.161.0)

定义一个永久链接条目数组，对不同页面子集应用不同的 URL 模式。Hugo 应用第一个匹配的条目。每个条目支持以下键：

`pattern`
:   （`string`）URL 模式，用[标记](https://gohugo.io/configuration/permalinks/#tokens)构造。必需。

`target`
:   （`map`）一个[页面匹配器](https://gohugo.io/configuration/permalinks/#target)，把 URL 模式限制到页面子集。可选。

例如，此配置为 `articles` section 页面及其后代定义 URL 模式：

hugo.

yaml

toml

json

```
permalinks:
- pattern: /blog/
  target:
    path: /articles
- pattern: /blog/:year/:month/:slug/
  target:
    path: /articles/**
```

```
[[permalinks]]
  pattern = '/blog/'
  [permalinks.target]
    path = '/articles'
[[permalinks]]
  pattern = '/blog/:year/:month/:slug/'
  [permalinks.target]
    path = '/articles/**'
```

```
{
   "permalinks": [
      {
         "pattern": "/blog/",
         "target": {
            "path": "/articles"
         }
      },
      {
         "pattern": "/blog/:year/:month/:slug/",
         "target": {
            "path": "/articles/**"
         }
      }
   ]
}
```

## 目标

在数组形式中，可选的 `target` 键接受一个[页面匹配器](https://gohugo.io/quick-reference/glossary/#page-matcher)，把 URL 模式限制到页面子集。如果省略 `target`，URL 模式适用于所有页面。

*页面匹配器*按逻辑路径、页面类型、环境或站点筛选页面。可以用下列任意关键字的组合来指定筛选条件。

`environment`
:   （`string`）匹配构建[环境](https://gohugo.io/quick-reference/glossary/#environment)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{staging,production}`。

`kind`
:   （`string`）匹配[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{taxonomy,term}`。

`lang`
:   [v0.153.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   改用 [`sites`](https://gohugo.io/configuration/permalinks/#sites) 设置。

`path`
:   （`string`）匹配页面[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{/books,/books/**}`。

`sites`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   （`map`）匹配任意[内容维度](https://gohugo.io/quick-reference/glossary/#content-dimension)（包括语言、版本和角色）组合的[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)。

例如，此配置为 `articles` section 页面及其后代定义特定于语言的 URL 模式：

hugo.

yaml

toml

json

```
permalinks:
- pattern: /artikel/
  target:
    path: /articles
    sites:
      matrix:
        languages: de
- pattern: /artikel/:year/:month/:slug/
  target:
    path: /articles/**
    sites:
      matrix:
        languages: de
- pattern: /blog/
  target:
    path: /articles
    sites:
      matrix:
        languages: en
- pattern: /blog/:year/:month/:slug/
  target:
    path: /articles/**
    sites:
      matrix:
        languages: en
```

```
[[permalinks]]
  pattern = '/artikel/'
  [permalinks.target]
    path = '/articles'
    [permalinks.target.sites]
      [permalinks.target.sites.matrix]
        languages = 'de'
[[permalinks]]
  pattern = '/artikel/:year/:month/:slug/'
  [permalinks.target]
    path = '/articles/**'
    [permalinks.target.sites]
      [permalinks.target.sites.matrix]
        languages = 'de'
[[permalinks]]
  pattern = '/blog/'
  [permalinks.target]
    path = '/articles'
    [permalinks.target.sites]
      [permalinks.target.sites.matrix]
        languages = 'en'
[[permalinks]]
  pattern = '/blog/:year/:month/:slug/'
  [permalinks.target]
    path = '/articles/**'
    [permalinks.target.sites]
      [permalinks.target.sites.matrix]
        languages = 'en'
```

```
{
   "permalinks": [
      {
         "pattern": "/artikel/",
         "target": {
            "path": "/articles",
            "sites": {
               "matrix": {
                  "languages": "de"
               }
            }
         }
      },
      {
         "pattern": "/artikel/:year/:month/:slug/",
         "target": {
            "path": "/articles/**",
            "sites": {
               "matrix": {
                  "languages": "de"
               }
            }
         }
      },
      {
         "pattern": "/blog/",
         "target": {
            "path": "/articles",
            "sites": {
               "matrix": {
                  "languages": "en"
               }
            }
         }
      },
      {
         "pattern": "/blog/:year/:month/:slug/",
         "target": {
            "path": "/articles/**",
            "sites": {
               "matrix": {
                  "languages": "en"
               }
            }
         }
      }
   ]
}
```

要定义一个匹配任何尚未被前面条目匹配的页面的后备规则，请把一个没有 `target` 键的条目放在最后：

hugo.

yaml

toml

json

```
permalinks:
- pattern: /:section/:slug/
```

```
[[permalinks]]
  pattern = '/:section/:slug/'
```

```
{
   "permalinks": [
      {
         "pattern": "/:section/:slug/"
      }
   ]
}
```

## 标记

定义 URL 模式时使用这些标记。

`:year`
:   front matter `date` 字段中定义的 4 位年份。

`:month`
:   front matter `date` 字段中定义的 2 位月份。

`:monthname`
:   front matter `date` 字段中定义的月份名称。

`:day`
:   front matter `date` 字段中定义的 2 位日期。

`:weekday`
:   front matter `date` 字段中定义的 1 位星期几（星期日 = `0`）。

`:weekdayname`
:   front matter `date` 字段中定义的星期几名称。

`:yearday`
:   front matter `date` 字段中定义的 1 到 3 位的一年中的第几天。

`:section`
:   内容的 section。

`:sectionslug`
:   [v0.149.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.149.0)
:   使用 slug 化 section 名称的内容 section。slug 化 section 名称是 front matter 中定义的 `slug`，否则是 front matter 中定义的 `title`，否则是自动标题。

`:sections`
:   内容的 section 层级。你可以用*切片语法*选择部分 section：`:sections[1:]` 包含除第一个外的所有 section，`:sections[:last]` 包含除最后一个外的所有 section，`:sections[last]` 只包含最后一个，`:sections[1:2]` 包含第 2 和第 3 个 section。注意，这种切片访问不会抛出越界错误，因此你不必精确指定。

`:sectionslugs`
:   [v0.149.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.149.0)
:   使用 slug 化 section 名称的内容 section 层级。slug 化 section 名称是 front matter 中定义的 `slug`，否则是 front matter 中定义的 `title`，否则是自动标题。你可以用*切片语法*选择部分 section：`:sectionslugs[1:]` 包含除第一个外的所有 section，`:sectionslugs[:last]` 包含除最后一个外的所有 section，`:sectionslugs[last]` 只包含最后一个，`:sectionslugs[1:2]` 包含第 2 和第 3 个 section。注意，这种切片访问不会抛出越界错误，因此你不必精确指定。

`:title`
:   front matter 中定义的 `title`，否则是自动标题。Hugo 会为没有文件支撑的 section、taxonomy 和 term 页面自动生成标题。

`:slug`
:   front matter 中定义的 `slug`，否则是 front matter 中定义的 `title`，否则是自动标题。Hugo 会为没有文件支撑的 section、taxonomy 和 term 页面自动生成标题。

`:filename`
:   [v0.144.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   改用 [`:contentbasename`](https://gohugo.io/configuration/permalinks/#contentbasename) 标记。

`:slugorfilename`
:   [v0.144.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   改用 [`:slugorcontentbasename`](https://gohugo.io/configuration/permalinks/#slugorcontentbasename) 标记。

`:contentbasename`
:   [v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   [内容基本名称](https://gohugo.io/methods/page/file/#contentbasename)。

`:slugorcontentbasename`
:   [v0.144.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.144.0)
:   front matter 中定义的 `slug`，否则是[内容基本名称](https://gohugo.io/methods/page/file/#contentbasename)。

对于时间相关的值，你还可以使用 Go [`time`](https://pkg.go.dev/time#pkg-constants) 包中定义的布局字符串组件。例如：

hugo.

yaml

toml

json

```
permalinks:
  posts: /:06/:1/:2/:title/
```

```
[permalinks]
  posts = '/:06/:1/:2/:title/'
```

```
{
   "permalinks": {
      "posts": "/:06/:1/:2/:title/"
   }
}
```
