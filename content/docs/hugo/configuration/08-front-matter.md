---
title: "Front matter"
weight: 8
---

# 配置 Front matter

配置 front matter。

## 日期

`Page` 对象上有四个返回日期的方法。

| 方法 | 说明 |
| --- | --- |
| [`Date`](https://gohugo.io/methods/page/date/) | 返回给定页面的日期。 |
| [`ExpiryDate`](https://gohugo.io/methods/page/expirydate/) | 返回给定页面的过期日期。 |
| [`Lastmod`](https://gohugo.io/methods/page/lastmod/) | 返回给定页面的最后修改日期。 |
| [`PublishDate`](https://gohugo.io/methods/page/publishdate/) | 返回给定页面的发布日期。 |

Hugo 根据以下配置确定要返回的值：

hugo.

yaml

toml

json

```
frontmatter:
  date:
  - date
  - publishdate
  - pubdate
  - published
  - lastmod
  - modified
  expiryDate:
  - expirydate
  - unpublishdate
  lastmod:
  - :git
  - lastmod
  - modified
  - date
  - publishdate
  - pubdate
  - published
  publishDate:
  - publishdate
  - pubdate
  - published
  - date
```

```
[frontmatter]
  date = ['date', 'publishdate', 'pubdate', 'published', 'lastmod', 'modified']
  expiryDate = ['expirydate', 'unpublishdate']
  lastmod = [':git', 'lastmod', 'modified', 'date', 'publishdate', 'pubdate', 'published']
  publishDate = ['publishdate', 'pubdate', 'published', 'date']
```

```
{
   "frontmatter": {
      "date": [
         "date",
         "publishdate",
         "pubdate",
         "published",
         "lastmod",
         "modified"
      ],
      "expiryDate": [
         "expirydate",
         "unpublishdate"
      ],
      "lastmod": [
         ":git",
         "lastmod",
         "modified",
         "date",
         "publishdate",
         "pubdate",
         "published"
      ],
      "publishDate": [
         "publishdate",
         "pubdate",
         "published",
         "date"
      ]
   }
}
```

例如，`ExpiryDate` 方法在有 `expirydate` 值时返回它，否则返回 `unpublishdate`。

你也可以使用自定义的日期参数：

hugo.

yaml

toml

json

```
frontmatter:
  date:
  - myDate
  - date
```

```
[frontmatter]
  date = ['myDate', 'date']
```

```
{
   "frontmatter": {
      "date": [
         "myDate",
         "date"
      ]
   }
}
```

在上面的例子中，`Date` 方法在有 `myDate` 值时返回它，否则返回 `date`。

要回退到默认的日期序列，用 `:default` 标记：

hugo.

yaml

toml

json

```
frontmatter:
  date:
  - myDate
  - :default
```

```
[frontmatter]
  date = ['myDate', ':default']
```

```
{
   "frontmatter": {
      "date": [
         "myDate",
         ":default"
      ]
   }
}
```

在上面的例子中，`Date` 方法在有 `myDate` 值时返回它，否则返回 `date`、`publishdate`、`pubdate`、`published`、`lastmod` 和 `modified` 中第一个有效的日期。

## 别名

某些 front matter 字段有别名。

| Front matter 字段 | 别名 |
| --- | --- |
| `expiryDate` | `unpublishdate` |
| `lastmod` | `modified` |
| `publishDate` | `pubdate`、`published` |

默认的 front matter 配置包含这些别名。

## 标记

Hugo 提供以下[标记](https://gohugo.io/quick-reference/glossary/#token)来帮助你配置 front matter：

`:default`
:   日期字段默认的顺序序列。

`:fileModTime`
:   文件的最后修改时间戳。

`:filename`
:   从文件名中提取日期，前提是文件名以以下格式之一的日期开头：

    - `YYYY-MM-DD`
    - `YYYY-MM-DD-HH-MM-SS` [v0.148.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.148.0)

    在 `YYYY-MM-DD-HH-MM-SS` 格式中，日期和时间值可以用任意字符分隔，包括空格（例如 `2025-02-01T14-30-00`）。

    Hugo 把提取出的日期解析为项目配置中定义的 [`timeZone`](https://gohugo.io/configuration/all/#timezone)，回退到系统时区。除非页面已在 front matter 中定义了 `slug`，Hugo 还会从文件名的剩余部分派生页面的 [`slug`](https://gohugo.io/content-management/front-matter/#slug)。

    slug 推断仅在 `:filename` 是胜出的日期来源时发生。如果列表中较早的条目提供了有效日期，Hugo 会完全跳过 `:filename`。例如，对于 `date = ["date", ":filename"]`，在 front matter 中定义了 `date` 的页面会使用该值，且不会从文件名推断 slug。

    例如，如果你把文件命名为 `2025-02-01-article.md`，Hugo 会把日期设为 `2025-02-01`，把 slug 设为 `article`。

`:git`
:   文件最后一次修订的 Git 作者日期。要启用对 Git 作者日期的访问，把 [`enableGitInfo`](https://gohugo.io/configuration/all/#enablegitinfo) 设为 `true`。

## 示例

考虑如下项目配置：

hugo.

yaml

toml

json

```
frontmatter:
  date:
  - :filename
  - :default
  lastmod:
  - lastmod
  - :fileModTime
  publishDate:
  - :filename
  - :default
```

```
[frontmatter]
  date = [':filename', ':default']
  lastmod = ['lastmod', ':fileModTime']
  publishDate = [':filename', ':default']
```

```
{
   "frontmatter": {
      "date": [
         ":filename",
         ":default"
      ],
      "lastmod": [
         "lastmod",
         ":fileModTime"
      ],
      "publishDate": [
         ":filename",
         ":default"
      ]
   }
}
```

要确定 `date` 和 `publishDate`，Hugo 会尝试从文件名中提取值，回退到默认的日期字段顺序序列。

要确定 `lastmod`，Hugo 会在 front matter 中查找 `lastmod` 字段，回退到文件的最后修改时间戳。
