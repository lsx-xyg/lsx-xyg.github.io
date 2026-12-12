---
title: "strings.CountWords"
weight: 7
---

# strings.CountWords

返回给定字符串中的单词数，不含 HTML 标签。

语法
:   strings.CountWords STRING

返回值
:   int

别名
:   countwords

## 用法

`strings.CountWords` 函数返回给定字符串中的单词数，不含 HTML 标签。若字符串包含 [CJK](https://gohugo.io/quick-reference/glossary/#cjk) 字符，函数把每个这类字符计为一个单词。

要统计页面内容中的单词数，请用 [`WordCount`](https://gohugo.io/methods/page/wordcount/) 方法。

`strings.CountWords` 函数对任何含 CJK 字符的字符串都套用 CJK 分词规则，不受项目配置中 [`hasCJKLanguage`](https://gohugo.io/configuration/all/#hascjklanguage) 设置或 front matter 中 [`isCJKLanguage`](https://gohugo.io/content-management/front-matter/#iscjklanguage) 字段的影响。因此该函数的返回值可能与 `WordCount` 方法不同。

## 示例

```
{{ "Hugo is a static site generator." | strings.CountWords }} → 6
```

统计含 HTML 标签的字符串中的单词数：

```
{{ "<p>Hugo is a <em>static</em> site generator.</p>" | strings.CountWords }} → 6
```

统计含中文字符的字符串中的单词数：

```
{{ "Hugo 是一个静态网站生成器" | strings.CountWords }} → 11
```
