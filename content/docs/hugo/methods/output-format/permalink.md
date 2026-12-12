---
title: "Permalink"
---

# Permalink

返回由当前输出格式所生成页面的永久链接。

语法
:   OUTPUTFORMAT.Permalink

返回值
:   string

要使用此方法，你必须先用 [`Get`](/docs/hugo/methods/page/outputformats/#get) 或 [`Canonical`](/docs/hugo/methods/page/outputformats/#canonical) 方法从页面的 [`OutputFormats`](/docs/hugo/methods/page/outputformats/) 集合中选择一个特定的[输出格式](/docs/hugo/quick-reference/05-glossary/#output-format)。

```
{{ with site.Home.OutputFormats.Get "rss" }}
  {{ .Permalink }} → https://example.org/index.xml
{{ end }}
```
