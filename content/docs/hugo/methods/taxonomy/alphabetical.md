---
title: "Alphabetical"
---

# Alphabetical

返回按术语字母序排列的有序分类法对象。

语法
:   TAXONOMY.Alphabetical

返回值
:   page.OrderedTaxonomy

`Taxonomy` 对象上的 `Alphabetical` 方法返回一个[有序分类法](https://gohugo.io/quick-reference/glossary/#ordered-taxonomy)，按[术语](https://gohugo.io/quick-reference/glossary/#term)字母序排序。

`Taxonomy` 对象是一个[map](https://gohugo.io/quick-reference/glossary/#map)，而有序分类法是一个[切片](https://gohugo.io/quick-reference/glossary/#slice)，其中每个元素都是包含术语及其[加权页面](https://gohugo.io/quick-reference/glossary/#weighted-page)切片的对象。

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

## 获取有序分类法

现在我们已经捕获了“genres” Taxonomy 对象，下面获取按术语字母序排列的有序分类法：

```
{{ $taxonomyObject.Alphabetical }}
```

反转排序顺序：

```
{{ $taxonomyObject.Alphabetical.Reverse }}
```

检查数据结构：

```
<pre>{{ debug.Dump $taxonomyObject.Alphabetical }}</pre>
```

有序分类法是一个切片，其中每个元素都是包含该术语及其加权页面切片的对象。

切片中的每个元素都提供以下方法：

`Count`
:   (`int`) 返回该术语被分配到的页面数量。

`Page`
:   (`page.Page`) 返回该术语的 `Page` 对象，可用于链接到术语页面。

`Pages`
:   (`page.Pages`) 返回一个 `Pages` 对象，其中包含术语被分配到的 `Page` 对象，按[分类权重](https://gohugo.io/quick-reference/glossary/#taxonomic-weight)排序。要排序或分组，可使用 `Pages` 对象的任何[方法](https://gohugo.io/methods/pages/)。例如，按最后修改日期排序。

`Term`
:   (`string`) 返回术语名称。

`WeightedPages`
:   (`page.WeightedPages`) 返回术语被分配到的加权页面切片，按分类权重排序。上面的 `Pages` 方法更灵活，允许你排序和分组。

## 示例

```
{{ range $taxonomyObject.Alphabetical }}
  <h2><a href="{{ .Page.RelPermalink }}">{{ .Page.LinkTitle }}</a> ({{ .Count }})</h2>
  <ul>
    {{ range .Pages.ByTitle }}
      <li><a href="{{ .RelPermalink }}">{{ .Title }}</a></li>
    {{ end }}
  </ul>
{{ end }}
```

Hugo 渲染结果：

```
<h2><a href="/genres/romance/">romance</a> (2)</h2>
<ul>
  <li><a href="/books/jamaica-inn/">Jamaica inn</a></li>
  <li><a href="/books/pride-and-prejudice/">Pride and prejudice</a></li>
</ul>
<h2><a href="/genres/suspense/">suspense</a> (3)</h2>
<ul>
  <li><a href="/books/and-then-there-were-none/">And then there were none</a></li>
  <li><a href="/books/death-on-the-nile/">Death on the nile</a></li>
  <li><a href="/books/jamaica-inn/">Jamaica inn</a></li>
</ul>
```
