---
title: "Type"
---

# Type

返回给定页面的内容类型。

语法
:   PAGE.Type

返回值
:   string

## 用法

`Page` 对象上的 `Type` 方法返回给定页面的[内容类型](https://gohugo.io/quick-reference/glossary/#content-type)。内容类型由 front matter 中的 [`type`](https://gohugo.io/content-management/front-matter/#type) 字段定义，如果未定义 `type` 字段，则从顶层目录名推断。对于 `content` 目录根目录中的页面，内容类型为 `page`，除非在 front matter 中定义。

在 front matter 中设置 `type` 字段，可把不同 section 的页面分组，或[指定特定模板](https://gohugo.io/templates/lookup-order/#target-a-template)。

## 示例

此示例不受[section](https://gohugo.io/quick-reference/glossary/#section)限制地列出所有图书，使用如下内容结构：

```
content/
├── auction/
│   ├── _index.md
│   ├── item-1.md
│   └── item-2.md  <-- front matter: type = books
├── books/
│   ├── _index.md
│   ├── book-1.md
│   └── book-2.md
├── films/
│   ├── _index.md
│   ├── film-1.md
│   └── film-2.md
└── _index.md
```

```
{{ range where site.RegularPages.ByTitle "Type" "books" }}
  <h2><a href="{{ .RelPermalink }}">{{ .Title }}</a></h2>
{{ end }}
```

渲染出的 HTML：

```
<h2><a href="/books/book-1/">Book 1</a></h2>
<h2><a href="/books/book-2/">Book 2</a></h2>
<h2><a href="/auction/item-2/">Item 2</a></h2>
```
