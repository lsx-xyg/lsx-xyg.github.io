---
title: "Get"
---

# Get

返回被赋予给定术语的加权页面切片。

语法
:   TAXONOMY.Get TERM

返回值
:   page.WeightedPages

`Taxonomy` 对象上的 `Get` 方法返回一个[加权页面](https://gohugo.io/quick-reference/glossary/#weighted-page)切片，这些页面被分配了给定的[术语](https://gohugo.io/quick-reference/glossary/#term)。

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

## 获取加权页面

现在我们已经捕获了 `genres` `Taxonomy` 对象，下面获取 “suspense” 术语所分配到的加权页面：

```
{{ $weightedPages := $taxonomyObject.Get "suspense" }}
```

上面的写法等价于：

```
{{ $weightedPages := $taxonomyObject.suspense }}
```

如果术语不是有效的[标识符](https://gohugo.io/quick-reference/glossary/#identifier)，你就不能使用[链式](https://gohugo.io/quick-reference/glossary/#chain)语法。例如，下面会抛出错误，因为标识符包含连字符：

```
{{ $weightedPages := $taxonomyObject.my-genre }}
```

你也可以使用 [`index`](https://gohugo.io/functions/collections/indexfunction/) 函数，但语法更冗长：

```
{{ $weightedPages := index $taxonomyObject "my-genre" }}
```

检查数据结构：

```
<pre>{{ debug.Dump $weightedPages }}</pre>
```

## 示例

```
{{ $weightedPages := $taxonomyObject.Get "suspense" }}
{{ range $weightedPages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

Hugo 渲染结果：

```
<h2><a href="/books/jamaica-inn/">Jamaica inn</a></h2>
<h2><a href="/books/death-on-the-nile/">Death on the nile</a></h2>
<h2><a href="/books/and-then-there-were-none/">And then there were none</a></h2>
```
