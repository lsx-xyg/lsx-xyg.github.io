---
title: "Data"
---

# Data

按页面类型返回各自独有的数据对象。

语法
:   PAGE.Data

返回值
:   page.Data

`Page` 对象上的 `Data` 方法为每种[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)返回独有的数据对象。

`Data` 方法仅在[分类法](https://gohugo.io/quick-reference/glossary/#taxonomy)和[术语](https://gohugo.io/quick-reference/glossary/#term)模板中有用。

未积极维护的主题可能仍在模板中使用 `.Data.Pages`。虽然这种语法仍然有效，但请改用以下方法之一：[`Pages`](https://gohugo.io/methods/page/pages/)、[`RegularPages`](https://gohugo.io/methods/page/regularpages/) 或 [`RegularPagesRecursive`](https://gohugo.io/methods/page/regularpagesrecursive/)。

以下示例基于这份项目配置：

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

## 在分类法模板中

在*分类法*模板中的 `Data` 对象上使用这些方法。

`Singular`
:   (`string`) 返回分类法的单数名称。

```
{{ .Data.Singular }} → genre
```

`Plural`
:   (`string`) 返回分类法的复数名称。

```
{{ .Data.Plural }} → genres
```

`Terms`
:   (`page.Taxonomy`) 返回 `Taxonomy` 对象，由术语 map 及与各术语关联的[加权页面](https://gohugo.io/quick-reference/glossary/#weighted-page)组成。

```
{{ $taxonomyObject := .Data.Terms }}
```

捕获 `Taxonomy` 对象后，可使用任何[分类法方法](https://gohugo.io/methods/taxonomy/)对其加权页面进行排序、计数或取子集。

进一步了解[分类法模板](https://gohugo.io/templates/types/#taxonomy)。

## 在术语模板中

在*术语*模板中的 `Data` 对象上使用这些方法。

`Singular`
:   (`string`) 返回分类法的单数名称。

```
{{ .Data.Singular }} → genre
```

`Plural`
:   (`string`) 返回分类法的复数名称。

```
{{ .Data.Plural }} → genres
```

`Term`
:   (`string`) 返回术语名称。

```
{{ .Data.Term }} → suspense
```

进一步了解[术语模板](https://gohugo.io/templates/types/#term)。
