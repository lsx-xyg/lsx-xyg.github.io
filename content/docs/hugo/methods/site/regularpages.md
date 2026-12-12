---
title: "RegularPages"
---

# RegularPages

返回全部常规页面的集合。

语法
:   SITE.RegularPages

返回值
:   page.Pages

`Site` 对象上的 `RegularPages` 方法按[默认排序顺序](https://gohugo.io/quick-reference/glossary/#default-sort-order)返回所有[常规页面](https://gohugo.io/quick-reference/glossary/#regular-page)的集合。

```
{{ range site.RegularPages }}
  <h2><a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a></h2>
{{ end }}
```

[*页面集合*](https://gohugo.io/quick-reference/glossary/#page-collection)的*默认排序顺序*在未设置其他条件时遵循以下优先级：

1. [`weight`](https://gohugo.io/content-management/front-matter/#weight)（升序）
2. [`date`](https://gohugo.io/content-management/front-matter/#date)（降序）
3. [`linkTitle`](https://gohugo.io/content-management/front-matter/#linktitle) 回退到 [`title`](https://gohugo.io/content-management/front-matter/#title)（升序）
4. 相对于 `content` 目录的路径，包括文件扩展名和任何语言标识符，转换为小写并用连字符替换空格（升序）

[默认排序顺序](https://gohugo.io/quick-reference/glossary/#default-sort-order)

要改变排序顺序，可使用任何 `Pages` [排序方法](https://gohugo.io/methods/pages/)。例如：

```
{{ range site.RegularPages.ByTitle }}
  <h2><a href="{{ .RelPermalink }}">{{ .Title }}</a></h2>
{{ end }}
```
