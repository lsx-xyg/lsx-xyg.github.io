---
title: "FirstSection"
---

# FirstSection

返回给定页面所属最顶层 section 的 `Page` 对象。

语法
:   PAGE.FirstSection

返回值
:   page.Page

*section* 是顶层内容目录，或任何包含 `_index.md` 文件的内容目录。

在首页上调用时，`FirstSection` 方法返回首页自身的 `Page` 对象。

考虑这个内容结构：

```
content/
├── auctions/
│   ├── 2023-11/
│   │   ├── _index.md     <-- first section: auctions
│   │   ├── auction-1.md
│   │   └── auction-2.md  <-- first section: auctions
│   ├── 2023-12/
│   │   ├── _index.md
│   │   ├── auction-3.md
│   │   └── auction-4.md
│   ├── _index.md         <-- first section: auctions
│   ├── bidding.md
│   └── payment.md        <-- first section: auctions
├── books/
│   ├── _index.md         <-- first section: books
│   ├── book-1.md
│   └── book-2.md         <-- first section: books
├── films/
│   ├── _index.md         <-- first section: films
│   ├── film-1.md
│   └── film-2.md         <-- first section: films
└── _index.md             <-- first section: home
```

链接到当前页面所属的顶层 section：

```
<a href="{{ .FirstSection.RelPermalink }}">{{ .FirstSection.LinkTitle }}</a>
```
