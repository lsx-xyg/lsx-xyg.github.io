---
title: "Sections"
---

# Sections

返回顶层 section 页面的集合。

语法
:   SITE.Sections

返回值
:   page.Pages

`Site` 对象上的 `Sections` 方法按[默认排序顺序](https://gohugo.io/quick-reference/glossary/#default-sort-order)返回顶层[section 页面](https://gohugo.io/quick-reference/glossary/#section-page)的集合。

给定这个内容结构：

```
content/
├── books/
│   ├── book-1.md
│   └── book-2.md
├── films/
│   ├── film-1.md
│   └── film-2.md
└── _index.md
```

这个模板：

```
{{ range site.Sections }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

渲染为：

```
<h2><a href="/books/">Books</a></h2>
<h2><a href="/films/">Films</a></h2>
```
