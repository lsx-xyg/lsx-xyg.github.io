---
title: "段"
weight: 28
---

# 配置段

把站点配置为分段渲染（segmented rendering）。

`segments` 配置仅适用于分段渲染。虽然它控制内容的渲染时机，但它不限制对 Hugo 完整对象图（站点和页面）的访问——这些仍然完全可用。

分段渲染有几个优点：

- 更快的构建：更高效地处理大型站点。
- 快速开发：只渲染站点的一个子集以加快迭代。
- 定时重建：以不同频率重建特定 section。例如，每小时重建主页和新闻 section，每周重建整个站点。
- 定向输出：生成特定的输出格式（如用于搜索索引的 JSON）。

## 段定义

每个段由一个 `includes` 键和一个 `excludes` 键定义，两者都接受一个过滤器数组。

*过滤器*（filter）是一个或多个条件的集合，在配置数组中表示为一个条目。*条件*（condition）把一个页面[字段](https://gohugo.io/configuration/segments/#fields)与给定的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)进行比较。

### 求值规则

求值逻辑遵循三条规则：

- 单个过滤器条目中的所有条件都必须匹配，该过滤器的求值才为 true，形成 AND 关系。
- 如果 `includes` 或 `excludes` 数组包含多个过滤器，只要有一个过滤器求值为 true，整个数组就匹配，形成 OR 关系。
- `excludes` 数组具有绝对优先权。如果某个页面匹配 `excludes` 数组中的任何过滤器，无论它是否匹配 `includes` 数组，Hugo 都会把它从该段中省略。

### 性能优化

使用 `excludes` 数组针对站点或输出格式，可以让 Hugo 在求值期间跳过整组页面，而不是检查每个页面。这种优化有助于在较大配置中提升性能。

例如，排除不需要的输出格式更快：

hugo.

yaml

toml

json

```
segments:
  segment1:
    excludes:
    - output: '! json'
```

```
[segments]
  [segments.segment1]
    [[segments.segment1.excludes]]
      output = '! json'
```

```
{
   "segments": {
      "segment1": {
         "excludes": [
            {
               "output": "! json"
            }
         ]
      }
   }
}
```

只包含所需的输出格式较慢：

hugo.

yaml

toml

json

```
segments:
  segment1:
    includes:
    - output: json
```

```
[segments]
  [segments.segment1]
    [[segments.segment1.includes]]
      output = 'json'
```

```
{
   "segments": {
      "segment1": {
         "includes": [
            {
               "output": "json"
            }
         ]
      }
   }
}
```

## 字段

`kind`
:   （`string`）匹配[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{taxonomy,term}`。

`lang`
:   [v0.153.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   改用 [`sites`](https://gohugo.io/configuration/segments/#sites)。

`output`
:   （`string`）匹配页面[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{html,json}`。

`path`
:   （`string`）匹配页面[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)的[glob 模式](https://gohugo.io/quick-reference/glossary/#glob-pattern)。例如 `{/books,/books/**}`。

`sites`
:   [v0.153.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.0)
:   （`map`）定义[站点矩阵](https://gohugo.io/quick-reference/glossary/#sites-matrix)的映射。

## 定向段

要指定 Hugo 构建哪些段，请在项目配置中添加 [`renderSegments`](https://gohugo.io/configuration/all/#rendersegments) 设置：

hugo.

yaml

toml

json

```
renderSegments:
- segment1
- segment2
```

```
renderSegments = ['segment1', 'segment2']
```

```
{
   "renderSegments": [
      "segment1",
      "segment2"
   ]
}
```

或者，在构建时把段名直接传给 `--renderSegments` 命令行标志：

```
hugo build --renderSegments segment1
```

你可以提供以逗号分隔的列表来指定多个段：

```
hugo build --renderSegments segment1,segment2
```

## 示例

考虑一个具有如下内容结构的项目：

```
content/
├── books/
│   ├── _index.en.md
│   ├── _index.nb.md
│   ├── _index.nn.md
│   ├── book-1.en.md
│   ├── book-1.nb.md
│   └── book-1.nn.md
├── films/
│   ├── _index.en.md
│   ├── _index.nb.md
│   ├── _index.nn.md
│   ├── film-1.en.md
│   ├── film-1.nb.md
│   └── film-1.nn.md
├── _index.en.md
├── _index.nb.md
└── _index.nn.md
```

以及如下项目配置：

hugo.

yaml

toml

json

```
baseURL: https://example.org/
defaultContentLanguage: en
defaultContentLanguageInSubdir: true
languages:
  en:
    direction: ltr
    label: English
    locale: en-US
    weight: 1
  nb:
    direction: ltr
    label: Bokmål
    locale: nb-NO
    weight: 2
  nn:
    direction: ltr
    label: Norsk
    locale: nn-NO
    weight: 3
segments:
  segment1:
    excludes:
    - sites:
        matrix:
          languages:
          - n*
    - output: rss
      sites:
        matrix:
          languages:
          - en
    includes:
    - kind: '{home,term,taxonomy}'
    - path: '{/books,/books/**}'
taxonomies:
  tag: tags
title: Segmentation
```

```
baseURL = 'https://example.org/'
defaultContentLanguage = 'en'
defaultContentLanguageInSubdir = true
title = 'Segmentation'
[languages]
  [languages.en]
    direction = 'ltr'
    label = 'English'
    locale = 'en-US'
    weight = 1
  [languages.nb]
    direction = 'ltr'
    label = 'Bokmål'
    locale = 'nb-NO'
    weight = 2
  [languages.nn]
    direction = 'ltr'
    label = 'Norsk'
    locale = 'nn-NO'
    weight = 3
[segments]
  [segments.segment1]
    [[segments.segment1.excludes]]
      [segments.segment1.excludes.sites]
        [segments.segment1.excludes.sites.matrix]
          languages = ['n*']
    [[segments.segment1.excludes]]
      output = 'rss'
      [segments.segment1.excludes.sites]
        [segments.segment1.excludes.sites.matrix]
          languages = ['en']
    [[segments.segment1.includes]]
      kind = '{home,term,taxonomy}'
    [[segments.segment1.includes]]
      path = '{/books,/books/**}'
[taxonomies]
  tag = 'tags'
```

```
{
   "baseURL": "https://example.org/",
   "defaultContentLanguage": "en",
   "defaultContentLanguageInSubdir": true,
   "languages": {
      "en": {
         "direction": "ltr",
         "label": "English",
         "locale": "en-US",
         "weight": 1
      },
      "nb": {
         "direction": "ltr",
         "label": "Bokmål",
         "locale": "nb-NO",
         "weight": 2
      },
      "nn": {
         "direction": "ltr",
         "label": "Norsk",
         "locale": "nn-NO",
         "weight": 3
      }
   },
   "segments": {
      "segment1": {
         "excludes": [
            {
               "sites": {
                  "matrix": {
                     "languages": [
                        "n*"
                     ]
                  }
               }
            },
            {
               "output": "rss",
               "sites": {
                  "matrix": {
                     "languages": [
                        "en"
                     ]
                  }
               }
            }
         ],
         "includes": [
            {
               "kind": "{home,term,taxonomy}"
            },
            {
               "path": "{/books,/books/**}"
            }
         ]
      }
   },
   "taxonomies": {
      "tag": "tags"
   },
   "title": "Segmentation"
}
```

当你运行这个命令时：

```
hugo build --renderSegments segment1
```

发布后的项目具有如下结构：

```
public/
├── en/
│   ├── books/
│   │   ├── book-1/
│   │   │   └── index.html
│   │   └── index.html
│   ├── tags/
│   │   ├── tag-a/
│   │   │   └── index.html
│   │   ├── tag-b/
│   │   │   └── index.html
│   │   └── index.html
│   └── index.html
└── index.html
```
