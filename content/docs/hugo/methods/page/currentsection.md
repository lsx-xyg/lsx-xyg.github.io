---
title: "CurrentSection"
---

# CurrentSection

返回给定页面所属 section 的 `Page` 对象。

语法
:   PAGE.CurrentSection

返回值
:   page.Page

*section* 是顶层内容目录，或任何包含 `_index.md` 文件的内容目录。

[section 页面](https://gohugo.io/quick-reference/glossary/#section-page)、[分类法页面](https://gohugo.io/quick-reference/glossary/#taxonomy-page)、[术语页面](https://gohugo.io/quick-reference/glossary/#term-page)或首页的当前 section 就是其自身。

考虑这个内容结构：

```
content/
├── auctions/
│   ├── 2023-11/
│   │   ├── _index.md     <-- current section: 2023-11
│   │   ├── auction-1.md
│   │   └── auction-2.md  <-- current section: 2023-11
│   ├── 2023-12/
│   │   ├── _index.md
│   │   ├── auction-3.md
│   │   └── auction-4.md
│   ├── _index.md         <-- current section: auctions
│   ├── bidding.md
│   └── payment.md        <-- current section: auctions
├── books/
│   ├── _index.md         <-- current section: books
│   ├── book-1.md
│   └── book-2.md         <-- current section: books
├── films/
│   ├── _index.md         <-- current section: films
│   ├── film-1.md
│   └── film-2.md         <-- current section: films
└── _index.md             <-- current section: home
```

创建指向当前 section 页面的链接：

```
<a href="{{ .CurrentSection.RelPermalink }}">{{ .CurrentSection.LinkTitle }}</a>
```
