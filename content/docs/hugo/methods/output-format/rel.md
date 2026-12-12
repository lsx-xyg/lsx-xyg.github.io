---
title: "Rel"
---

# Rel

返回给定输出格式的 `rel` 值，可能是默认值，也可能取自你的项目配置。

语法
:   OUTPUTFORMAT.Rel

返回值
:   string

要使用此方法，你必须先用 [`Get`](https://gohugo.io/methods/page/outputformats/#get) 或 [`Canonical`](https://gohugo.io/methods/page/outputformats/#canonical) 方法从页面的 [`OutputFormats`](https://gohugo.io/methods/page/outputformats/) 集合中选择一个特定的[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)。

```
{{ with site.Home.OutputFormats.Get "rss" }}
  {{ .Rel }} → alternate
{{ end }}
```
