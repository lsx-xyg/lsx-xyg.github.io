---
title: "AlternativeOutputFormats"
---

# AlternativeOutputFormats

返回 `OutputFormat` 对象切片，不含当前输出格式，每个元素代表该页面启用的一种输出格式。

语法
:   PAGE.AlternativeOutputFormats

返回值
:   page.OutputFormats

*输出格式*是一组设置，定义 Hugo 在构建期间如何渲染文件。例如，`html`、`json` 和 `rss` 是内置输出格式。你可以创建多个输出格式，并根据[*页面类型*](/docs/hugo/quick-reference/05-glossary/#page-kind)控制它们的生成，或为特定页面启用一种或多种输出格式。

`Page` 对象上的 `AlternativeOutputFormats` 方法返回 `OutputFormat` 对象切片，不含当前输出格式，每个对象代表为该页面启用的一种输出格式。参见[详情](/docs/hugo/configuration/17-output-formats/)。

例如，为每种备选输出格式生成一个 `link` 元素：

```
{{ range .AlternativeOutputFormats }}
  {{ printf "<link rel=%q type=%q href=%q>" .Rel .MediaType.Type .Permalink | safeHTML }}
{{ end }}
```

Hugo 渲染结果大致如下：

```
<link rel="alternate" type="application/rss+xml" href="https://example.org/index.xml">
<link rel="alternate" type="application/json" href="https://example.org/index.json">
```
