---
title: "transform.HTMLToMarkdown"
weight: 6
---

# transform.HTMLToMarkdown

返回转换为 Markdown 的给定 HTML。

[v0.151.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.151.0)

语法
:   transform.HTMLToMarkdown INPUT

返回值
:   string

## 用法

`transform.HTMLToMarkdown` 函数使用 [`JohannesKaufmann/html-to-markdown`](https://github.com/JohannesKaufmann/html-to-markdown) 包，返回转换为 Markdown 的给定 HTML。

本函数仍属实验性质，其 API 未来可能变化。

转换过程使用以下 `html-to-markdown` 插件：

| 插件 | 说明 |
| --- | --- |
| Base | 提供基础的公共功能 |
| CommonMark | 按 [CommonMark](https://spec.commonmark.org/current/) 规范实现 Markdown |
| Table | 按 [GitHub 风格 Markdown](https://github.github.com/gfm/) 规范实现表格 |

## 示例

```
{{ transform.HTMLToMarkdown "<p>An <em>emphasized</em> word</p>" }} → An *emphasized* word
```

转换当前页面的内容：

```
{{ .Content | transform.HTMLToMarkdown | safeHTML }}
```
