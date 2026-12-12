---
title: "strings.CountRunes"
weight: 6
---

# strings.CountRunes

返回给定字符串中的符文数，不含空白与 HTML 标签。

语法
:   strings.CountRunes STRING

返回值
:   int

别名
:   countrunes

## 用法

`strings.CountRunes` 函数返回给定字符串中的符文数，不含空白与 HTML 标签。相比之下，[`strings.RuneCount`](https://gohugo.io/functions/strings/runecount/) 函数会统计字符串中的每一个符文。

## 示例

```
{{ "Hugo is a static site generator." | strings.CountRunes }} → 27
```

统计含 HTML 标签的字符串中的符文数：

```
{{ "<p>Hugo is a <em>static</em> site generator.</p>" | strings.CountRunes }} → 27
```

统计含中文字符的字符串中的符文数：

```
{{ "Hugo 是一个静态网站生成器" | strings.CountRunes }} → 14
```
