---
title: "Count"
---

# Count

返回被赋予给定术语的加权页面数。

语法
:   TAXONOMY.Count TERM

返回值
:   int

`Taxonomy` 对象上的 `Count` 方法返回被分配给定[术语](https://gohugo.io/quick-reference/glossary/#term)的[加权页面](https://gohugo.io/quick-reference/glossary/#weighted-page)数量。

在使用 `Taxonomy` 方法之前，我们需要先捕获一个 `Taxonomy` 对象。

## 获取 Taxonomy 对象

考虑这份项目配置：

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

以及这个内容结构：

```
content/
├── books/
│   ├── and-then-there-were-none.md --> genres: suspense
│   ├── death-on-the-nile.md        --> genres: suspense
│   └── jamaica-inn.md              --> genres: suspense, romance
│   └── pride-and-prejudice.md      --> genres: romance
└── _index.md
```

要在任意模板中捕获“genres” `Taxonomy` 对象，请使用 `Site` 对象上的 [`Taxonomies`](https://gohugo.io/methods/site/taxonomies/) 方法。

```
{{ $taxonomyObject := site.Taxonomies.genres }}
```

要用*分类法*模板渲染“genres” `Taxonomy` 对象的页面时捕获它，请在页面的 [`Data`](https://gohugo.io/methods/page/data/) 对象上使用 [`Terms`](https://gohugo.io/methods/page/data/#in-a-taxonomy-template) 方法：

layouts/taxonomy.html

```
{{ $taxonomyObject := .Data.Terms }}
```

检查数据结构：

```
<pre>{{ debug.Dump $taxonomyObject }}</pre>
```

虽然 [`Alphabetical`](https://gohugo.io/methods/taxonomy/alphabetical/) 和 [`ByCount`](https://gohugo.io/methods/taxonomy/bycount/) 方法为遍历分类法提供了更好的数据结构，但你也可以直接从 `Taxonomy` 对象按术语渲染加权页面：

```
{{ range $term, $weightedPages := $taxonomyObject }}
  <h2><a href="{{ .Page.RelPermalink }}">{{ .Page.LinkTitle }}</a></h2>
  <ul>
    {{ range $weightedPages }}
      <li><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

在上面的示例中，第一个锚元素是到术语页面的链接。

## 统计加权页面

现在我们已经捕获了 `genres` `Taxonomy` 对象，下面统计 “suspense” 术语所分配到的加权页面数量：

```
{{ $taxonomyObject.Count "suspense" }} → 3
```
