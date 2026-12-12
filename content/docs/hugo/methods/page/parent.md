---
title: "Parent"
---

# Parent

返回给定页面所属上级 section 的 `Page` 对象。

语法
:   PAGE.Parent

返回值
:   page.Page

*section* 是顶层内容目录，或任何包含 `_index.md` 文件的内容目录。

常规页面的父 section 即[当前 section](https://gohugo.io/methods/page/currentsection/)。

考虑这个内容结构：

```
content/
├── auctions/
│   ├── 2023-11/
│   │   ├── _index.md     <-- parent: auctions
│   │   ├── auction-1.md
│   │   └── auction-2.md  <-- parent: 2023-11
│   ├── 2023-12/
│   │   ├── _index.md
│   │   ├── auction-3.md
│   │   └── auction-4.md
│   ├── _index.md         <-- parent: home
│   ├── bidding.md
│   └── payment.md        <-- parent: auctions
├── books/
│   ├── _index.md         <-- parent: home
│   ├── book-1.md
│   └── book-2.md         <-- parent: books
├── films/
│   ├── _index.md         <-- parent: home
│   ├── film-1.md
│   └── film-2.md         <-- parent: films
└── _index.md             <-- parent: nil
```

在上面的示例中，注意首页的父 section 是 `nil`。请编写防御性代码，在对其 `Page` 对象调用方法前先验证父 section 是否存在。要创建指向当前页面父 section 页面的链接：

```
{{ with .Parent }}
  <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
{{ end }}
```
