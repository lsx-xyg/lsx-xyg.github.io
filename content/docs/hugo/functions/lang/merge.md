---
title: "lang.Merge"
weight: 6
---

# lang.Merge

返回给定页面集合的副本，并用另一个页面集合补上缺失的译文。

语法
:   lang.Merge FROM TO

返回值
:   any

## 用法

`lang.Merge` 函数返回 `TO` 集合的副本，把 `FROM` 集合中在 `TO` 里没有对应译文的页面逐个加入，并按[默认排序](https://gohugo.io/quick-reference/glossary/#default-sort-order)对结果排序。

判断译文是否存在时，函数会比较每个页面的[翻译键](https://gohugo.io/methods/page/translationkey/)。翻译键优先取 front matter 中 [`translationKey`](https://gohugo.io/content-management/front-matter/#translationkey) 字段的值，否则取页面的[逻辑路径](https://gohugo.io/quick-reference/glossary/#logical-path)。例如，一种语言中逻辑路径为 `/books/book-1` 的页面，与另一种语言中逻辑路径相同的页面互为译文。

若任一集合为空，函数返回另一个集合。

由于 `TO` 集合是最后一个参数，你可以链式调用，按优先顺序从多种语言补上缺失的译文。

## 示例

用[默认语言](https://gohugo.io/quick-reference/glossary/#default-language)站点的页面补上当前站点缺失的译文：

```
{{ $pages := site.RegularPages | lang.Merge hugo.Sites.Default.RegularPages }}
```

从其他每种语言的站点补上缺失的译文：

```
{{ $pages := site.RegularPages }}
{{ range site.Home.Translations }}
  {{ $pages = $pages | lang.Merge .Site.RegularPages }}
{{ end }}
```
