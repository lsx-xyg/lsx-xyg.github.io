---
title: "transform.CanHighlight"
weight: 1
---

# transform.CanHighlight

报告给定语言是否支持语法高亮。

语法
:   transform.CanHighlight LANGUAGE

返回值
:   bool

## 用法

`transform.CanHighlight` 函数报告给定语言是否支持语法高亮。`LANGUAGE` 参数不区分大小写。可用的语言见[支持的语言](https://gohugo.io/content-management/syntax-highlighting/#languages)列表。

如果语法高亮器不支持某种语言，它会渲染代码而不加高亮。在调用 [`transform.Highlight`](https://gohugo.io/functions/transform/highlight/) 或 [`transform.HighlightCodeBlock`](https://gohugo.io/functions/transform/highlightcodeblock/) 之前，先用本函数判断如何处理不支持的语言，例如替换为另一种语言。

## 示例

```
{{ transform.CanHighlight "go" }} → true
{{ transform.CanHighlight "klingon" }} → false
```
