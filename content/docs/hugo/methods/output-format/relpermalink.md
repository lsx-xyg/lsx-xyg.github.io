---
title: "RelPermalink"
---

# RelPermalink

返回由当前输出格式所生成页面的相对永久链接。

语法
:   OUTPUTFORMAT.RelPermalink

返回值
:   string

要使用此方法，你必须先用 [`Get`](https://gohugo.io/methods/page/outputformats/#get) 或 [`Canonical`](https://gohugo.io/methods/page/outputformats/#canonical) 方法从页面的 [`OutputFormats`](https://gohugo.io/methods/page/outputformats/) 集合中选择一个特定的[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)。

```
{{ with site.Home.OutputFormats.Get "rss" }}
  {{ .RelPermalink }} → /index.xml
{{ end }}
```
