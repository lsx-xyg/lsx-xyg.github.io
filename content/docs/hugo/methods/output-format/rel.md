---
title: "Rel"
---

# Rel

返回给定输出格式的 `rel` 值，可能是默认值，也可能取自你的项目配置。

语法
:   OUTPUTFORMAT.Rel

返回值
:   string

要使用此方法，你必须先用 [`Get`](/docs/hugo/methods/page/outputformats/#get) 或 [`Canonical`](/docs/hugo/methods/page/outputformats/#canonical) 方法从页面的 [`OutputFormats`](/docs/hugo/methods/page/outputformats/) 集合中选择一个特定的[输出格式](/docs/hugo/quick-reference/05-glossary/#output-format)。

```
{{ with site.Home.OutputFormats.Get "rss" }}
  {{ .Rel }} → alternate
{{ end }}
```
