---
title: "Sections"
---

# Sections

返回 section 页面集合，给定页面的每个紧邻下级 section 对应一个页面。

语法
:   PAGE.Sections

返回值
:   page.Pages

`Page` 对象上的 `Sections` 方法可用于这些[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)：`home`、`section` 和 `taxonomy`。这些页面类型的模板在[上下文](https://gohugo.io/quick-reference/glossary/#context)中收到一个页面[集合](https://gohugo.io/quick-reference/glossary/#collection)，按[默认排序顺序](https://gohugo.io/quick-reference/glossary/#default-sort-order)排列。

使用这个内容结构：

```
content/
├── auctions/
│   ├── 2023-11/
│   │   ├── _index.md     <-- front matter: weight = 202311
│   │   ├── auction-1.md
│   │   └── auction-2.md
│   ├── 2023-12/
│   │   ├── _index.md     <-- front matter: weight = 202312
│   │   ├── auction-3.md
│   │   └── auction-4.md
│   ├── _index.md         <-- front matter: weight = 30
│   ├── bidding.md
│   └── payment.md
├── books/
│   ├── _index.md         <-- front matter: weight = 20
│   ├── book-1.md
│   └── book-2.md
├── films/
│   ├── _index.md         <-- front matter: weight = 10
│   ├── film-1.md
│   └── film-2.md
└── _index.md
```

以及这个模板：

```
{{ range .Sections.ByWeight }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

在首页上，Hugo 渲染为：

```
<h2><a href="/films/">Films</a></h2>
<h2><a href="/books/">Books</a></h2>
<h2><a href="/auctions/">Auctions</a></h2>
```

在拍卖页面上，Hugo 渲染为：

```
<h2><a href="/auctions/2023-11/">Auctions in November 2023</a></h2>
<h2><a href="/auctions/2023-12/">Auctions in December 2023</a></h2>
```
