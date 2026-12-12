---
title: "FuzzyWordCount"
---

# FuzzyWordCount

返回给定页面内容的单词数，向上取整到最接近的 100 的倍数。

语法
:   PAGE.FuzzyWordCount

返回值
:   int

## 用法

`Page` 对象上的 `FuzzyWordCount` 方法返回给定页面内容中的词数，向上取整到最接近的 100 的倍数。Hugo 使用与 [`WordCount`](https://gohugo.io/methods/page/wordcount/) 方法相同的规则计算词数。

要获得精确词数，请使用 `WordCount` 方法。要统计字符串中的词数，请使用 [`strings.CountWords`](https://gohugo.io/functions/strings/countwords/) 函数。

对于 [CJK](https://gohugo.io/quick-reference/glossary/#cjk) 语言的内容，请在项目配置中把 [`hasCJKLanguage`](https://gohugo.io/configuration/all/#hascjklanguage) 设为 `true`。启用后，Hugo 会对包含 CJK 字符的页面应用 CJK 词数规则。要在特定页面上覆盖此行为，请在其 front matter 中设置 [`isCJKLanguage`](https://gohugo.io/content-management/front-matter/#iscjklanguage) 字段。

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.FuzzyWordCount`](https://gohugo.io/methods/page/markup/#fuzzywordcount)。

## 示例

```
{{ .FuzzyWordCount }} → 200
```
