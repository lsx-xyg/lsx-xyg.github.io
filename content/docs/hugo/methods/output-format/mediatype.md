---
title: "MediaType"
---

# MediaType

返回给定输出格式的媒体类型。

语法
:   OUTPUTFORMAT.MediaType

返回值
:   media.Type

要使用此方法，你必须先用 [`Get`](https://gohugo.io/methods/page/outputformats/#get) 或 [`Canonical`](https://gohugo.io/methods/page/outputformats/#canonical) 方法从页面的 [`OutputFormats`](https://gohugo.io/methods/page/outputformats/) 集合中选择一个特定的[输出格式](https://gohugo.io/quick-reference/glossary/#output-format)。

## 示例

```
{{ with site.Home.OutputFormats.Get "rss" }}
  {{ with .MediaType }}
    {{ .Type }} → application/rss+xml
    {{ .MainType }} → application
    {{ .SubType }} → rss
    {{ .Suffixes }} → [rss]
    {{ .FirstSuffix.Suffix }} → rss
  {{ end }}
{{ end }}
```

## 方法

在 `MediaType` 对象上使用这些方法。

`Type`
:   (`string`) 返回媒体类型。

`MainType`
:   (`string`) 返回媒体类型的主要类型。

`SubType`
:   (`string`) 返回媒体类型的子类型。

`Suffixes`
:   (`slice`) 返回该媒体类型可能的文件后缀组成的切片。

`FirstSuffix.Suffix`
:   (`string`) 返回该媒体类型可能的第一个文件后缀。
