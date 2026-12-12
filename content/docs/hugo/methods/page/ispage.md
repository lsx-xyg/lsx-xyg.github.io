---
title: "IsPage"
---

# IsPage

报告给定页面是否为常规页面。

语法
:   PAGE.IsPage

返回值
:   bool

如果[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)是 `page`，`Page` 对象上的 `IsPage` 方法返回 `true`。

```
content/
├── books/
│   ├── book-1/
│   │   └── index.md  <-- kind = page
│   ├── book-2.md     <-- kind = page
│   └── _index.md     <-- kind = section
└── _index.md         <-- kind = home
```

```
{{ .IsPage }}
```
