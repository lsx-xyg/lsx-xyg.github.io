---
title: "IsBranch"
---

# IsBranch

报告给定页面是否为分支（branch）页面。

语法
:   PAGE.IsBranch

返回值
:   bool

[v0.163.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)

*branch* 是[页面类型](https://gohugo.io/quick-reference/glossary/#page-kind)为 `home`、`section`、`taxonomy` 或 `term` 的[*节点*](https://gohugo.io/quick-reference/glossary/#node)。branch 可以有后代。

```
content/
├── books/
│   ├── book-1/
│   │   └── index.md    <-- kind = page      IsBranch = false
│   ├── book-2.md       <-- kind = page      IsBranch = false
│   └── _index.md       <-- kind = section   IsBranch = true
├── tags
│   ├── fiction
│   │   └── _index.md   <-- kind = term      IsBranch = true
│   └── _index.md       <-- kind = taxonomy  IsBranch = true
└── _index.md           <-- kind = home      IsBranch = true
```

```
{{ .IsBranch }}
```
