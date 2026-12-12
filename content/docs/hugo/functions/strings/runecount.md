---
title: "strings.RuneCount"
weight: 19
---

# strings.RuneCount

返回给定字符串中的符文数，含空白与 HTML 标签。

语法
:   strings.RuneCount STRING

返回值
:   int

## 用法

`strings.RuneCount` 函数返回给定字符串中的符文数，含空白与 HTML 标签。相比之下，[`strings.CountRunes`](https://gohugo.io/functions/strings/countrunes/) 函数会排除空白与 HTML 标签。

## 示例

```
{{ "Hugo is a static site generator." | strings.RuneCount }} → 32
```

统计含 HTML 标签的字符串中的符文数：

```
{{ "<p>Hugo is a <em>static</em> site generator.</p>" | strings.RuneCount }} → 48
```

统计含中文字符的字符串中的符文数：

```
{{ "Hugo 是一个静态网站生成器" | strings.RuneCount }} → 15
```
