---
title: "相关内容"
weight: 24
---

# 配置相关内容

配置相关内容（related content）。

Hugo 提供了一个合理的默认配置用于识别相关内容，但你可以在项目配置中自定义它，可以全局设置，也可以按语言设置。用 [`Pages.Related`](https://gohugo.io/methods/pages/related/) 方法在模板中渲染相关内容。

## 默认配置

这是默认配置：

hugo.

yaml

toml

json

```
related:
  includeNewer: false
  indices:
  - applyFilter: false
    cardinalityThreshold: 0
    minTokenLength: 0
    name: keywords
    pattern: ''
    toLower: false
    tokenize: false
    type: basic
    weight: 100
  - applyFilter: false
    cardinalityThreshold: 0
    minTokenLength: 0
    name: date
    pattern: ''
    toLower: false
    tokenize: false
    type: basic
    weight: 10
  - applyFilter: false
    cardinalityThreshold: 0
    minTokenLength: 0
    name: tags
    pattern: ''
    toLower: false
    tokenize: false
    type: basic
    weight: 80
  threshold: 80
  toLower: false
```

```
[related]
  includeNewer = false
  threshold = 80
  toLower = false
  [[related.indices]]
    applyFilter = false
    cardinalityThreshold = 0
    minTokenLength = 0
    name = 'keywords'
    pattern = ''
    toLower = false
    tokenize = false
    type = 'basic'
    weight = 100
  [[related.indices]]
    applyFilter = false
    cardinalityThreshold = 0
    minTokenLength = 0
    name = 'date'
    pattern = ''
    toLower = false
    tokenize = false
    type = 'basic'
    weight = 10
  [[related.indices]]
    applyFilter = false
    cardinalityThreshold = 0
    minTokenLength = 0
    name = 'tags'
    pattern = ''
    toLower = false
    tokenize = false
    type = 'basic'
    weight = 80
```

```
{
   "related": {
      "includeNewer": false,
      "indices": [
         {
            "applyFilter": false,
            "cardinalityThreshold": 0,
            "minTokenLength": 0,
            "name": "keywords",
            "pattern": "",
            "toLower": false,
            "tokenize": false,
            "type": "basic",
            "weight": 100
         },
         {
            "applyFilter": false,
            "cardinalityThreshold": 0,
            "minTokenLength": 0,
            "name": "date",
            "pattern": "",
            "toLower": false,
            "tokenize": false,
            "type": "basic",
            "weight": 10
         },
         {
            "applyFilter": false,
            "cardinalityThreshold": 0,
            "minTokenLength": 0,
            "name": "tags",
            "pattern": "",
            "toLower": false,
            "tokenize": false,
            "type": "basic",
            "weight": 80
         }
      ],
      "threshold": 80,
      "toLower": false
   }
}
```

在项目配置中添加 `related` 节要求你提供完整的配置。你不能在不指定所有相关设置的情况下覆盖单个默认值。

## 顶层设置

`threshold`
:   （`int`）范围 `[0, 100]` 内的值。较低的值会返回更多但可能相关度较低的匹配。

`includeNewer`
:   （`bool`）是否在相关内容列表中包含比当前页面更新的页面。随着新的相关内容加入，较旧文章的输出可能会变化。默认为 `false`。

`toLower`
:   （`bool`）是否把索引和查询中的关键字都转换为小写。这可能以轻微的性能代价换取更准确的结果。默认为 `false`。

## 每个索引的设置

`applyFilter`
:   （`bool`）对搜索结果应用特定于 `type` 的过滤器。仅用于 `fragments` 类型。默认为 `false`。

`cardinalityThreshold`
:   （`int`）百分比阈值，范围 `[1, 100]`，超过该阈值的索引值会从索引中移除。例如，值为 `60` 会移除出现在超过 60% 文档中的所有索引值。值为 `0` 禁用过滤。默认为 `0`。

`minTokenLength`
:   [v0.166.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.166.0)
:   （`int`）当 [`tokenize`](https://gohugo.io/configuration/related-content/#tokenize) 为 `true` 时，以 Unicode [码点](https://gohugo.io/quick-reference/glossary/#code-point)计的最小标记长度。用它排除像 `a`、`in` 和 `the` 这样的短词，无论其频率如何。此设置在 [`cardinalityThreshold`](https://gohugo.io/configuration/related-content/#cardinalitythreshold) 之前应用，因此被排除的标记永远不会进入索引。默认为 `0`，表示没有最小值。

`name`
:   （`string`）索引名称。此值直接映射到一个页面参数。Hugo 支持字符串值（如 `author`）、列表（如 `tags` 和 `keywords`）以及时间和日期对象。

`pattern`
:   （`string`）仅与日期相关。列出相关内容时，你可能希望列出时间上也很接近的内容。把 `2006`（日期索引的默认值）设为日期索引的模式，会为同年发布的页面增加权重。对于较繁忙的博客，`200601`（表示年和月）可能更合适。

`tokenize`
:   [v0.166.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.166.0)
:   （`bool`）是否在索引前通过按空白分割来把值拆分为标记（token）。

    对于 `fragments` 类型的索引，非标题片段（如[描述列表术语](https://gohugo.io/configuration/markup/#parserautodefinitiontermid)）始终按其精确标识符索引。

    分词会按每个值的词数成比例地增加索引大小。考虑设置 [`minTokenLength`](https://gohugo.io/configuration/related-content/#mintokenlength) 来排除短词，以及 [`cardinalityThreshold`](https://gohugo.io/configuration/related-content/#cardinalitythreshold) 来从索引中移除高频词。

    单复数形式（如 `apple` 和 `apples`）被视为不同的词，且不支持 [CJK](https://gohugo.io/quick-reference/glossary/#cjk) 语言和其他没有空白词边界的书写系统。

    默认为 `false`。

`toLower`
:   （`bool`）是否把索引和查询中的关键字都转换为小写。这可能以轻微的性能代价换取更准确的结果。默认为 `false`。

`type`
:   （`string`）`basic` 或 `fragments` 之一。默认为 `basic`。

`weight`
:   （`int`）一个整数权重，表示该参数相对于其他参数的重要性。它可以是 `0`（作用是关闭此索引），甚至可以是负数。用不同的值测试，看看什么最适合你的内容。默认为 `0`。

## 示例

以下示例演示常见的配置模式。

### 按分类法术语关联

假设我们正在构建一个书评网站。我们的主要内容是书评，用体裁和作者作为分类法。当有人查看一篇书评时，我们希望根据共享的作者和体裁显示一个简短的相关书评列表。

创建内容：

```
content/
└── book-reviews/
    ├── book-review-1.md
    ├── book-review-2.md
    ├── book-review-3.md
    ├── book-review-4.md
    └── book-review-5.md
```

配置分类法：

hugo.

yaml

toml

json

```
taxonomies:
  author: authors
  genre: genres
```

```
[taxonomies]
  author = 'authors'
  genre = 'genres'
```

```
{
   "taxonomies": {
      "author": "authors",
      "genre": "genres"
   }
}
```

配置相关内容识别：

hugo.

yaml

toml

json

```
related:
  includeNewer: true
  indices:
  - name: authors
    weight: 2
  - name: genres
    weight: 1
  threshold: 80
  toLower: true
```

```
[related]
  includeNewer = true
  threshold = 80
  toLower = true
  [[related.indices]]
    name = 'authors'
    weight = 2
  [[related.indices]]
    name = 'genres'
    weight = 1
```

```
{
   "related": {
      "includeNewer": true,
      "indices": [
         {
            "name": "authors",
            "weight": 2
         },
         {
            "name": "genres",
            "weight": 1
         }
      ],
      "threshold": 80,
      "toLower": true
   }
}
```

我们把 `authors` 索引的权重设为 `2`，把 `genres` 索引的权重设为 `1`。这意味着 Hugo 把共享作者的重要性视为共享体裁的两倍。

然后用一个*局部*模板渲染 5 篇相关书评的列表：

layouts/_partials/related.html

```
{{ with site.RegularPages.Related . | first 5 }}
  <p>Related content:</p>
  <ul>
    {{ range . }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

### 按标题词关联

假设我们正在构建一个博客。我们希望根据标题中的共享词显示相关文章。例如，一篇题为 "Hugo image processing" 的文章应该与标题包含 `Hugo`、`image` 或 `processing` 的任何文章匹配。

配置相关内容识别：

hugo.

yaml

toml

json

```
related:
  indices:
  - minTokenLength: 4
    name: title
    tokenize: true
    weight: 1
  threshold: 50
  toLower: true
```

```
[related]
  threshold = 50
  toLower = true
  [[related.indices]]
    minTokenLength = 4
    name = 'title'
    tokenize = true
    weight = 1
```

```
{
   "related": {
      "indices": [
         {
            "minTokenLength": 4,
            "name": "title",
            "tokenize": true,
            "weight": 1
         }
      ],
      "threshold": 50,
      "toLower": true
   }
}
```

把 `tokenize` 设为 `true` 后，Hugo 会在空白处拆分每个页面标题并索引各个单词。把 `minTokenLength` 设为 `4` 会排除像 `and`、`the` 和 `for` 这样的短词。然后用上一个示例中所示的相同局部模板渲染结果。
