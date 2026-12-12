---
title: "WordCount"
---

# WordCount

返回给定页面内容的单词数。

语法
:   PAGE.WordCount

返回值
:   int

## 用法

`Page` 对象上的 `WordCount` 方法返回给定页面内容中的词数，不含 HTML 标签。如果页面适用 CJK 词数规则，则该方法把每个 [CJK](https://gohugo.io/quick-reference/glossary/#cjk) 字符计为一个词。

要向上取整到最接近的 100 的倍数，请使用 [`FuzzyWordCount`](https://gohugo.io/methods/page/fuzzywordcount/) 方法。要统计字符串中的词数，请使用 [`strings.CountWords`](https://gohugo.io/functions/strings/countwords/) 函数。

对于 CJK 语言的内容，请在项目配置中把 [`hasCJKLanguage`](https://gohugo.io/configuration/all/#hascjklanguage) 设为 `true`。启用后，Hugo 会对包含 CJK 字符的页面应用 CJK 词数规则。要在特定页面上覆盖此行为，请在其 front matter 中设置 [`isCJKLanguage`](https://gohugo.io/content-management/front-matter/#iscjklanguage) 字段。

要在命名作用域中渲染内容，请在 `Page` 对象上调用 [`Markup.Render.WordCount`](https://gohugo.io/methods/page/markup/#wordcount)。

## 示例

```
{{ .WordCount }} → 103
```

一个包含中文字符、并在 front matter 中启用了 CJK 词数规则的页面：

content/example.md

```
---
title: Example
isCJKLanguage: true
---

Hugo 是一个静态网站生成器
```

统计上面页面中的字数：

```
{{ .WordCount }} → 11
```
