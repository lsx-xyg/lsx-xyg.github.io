---
title: "MediaType"
---

# MediaType

返回给定资源的媒体类型对象。

语法
:   RESOURCE.MediaType

返回值
:   media.Type

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

## 示例

```
{{ with resources.Get "images/a.jpg" }}
  {{ .MediaType.Type }} → image/jpeg
  {{ .MediaType.MainType }} → image
  {{ .MediaType.SubType }} → jpeg
  {{ .MediaType.Suffixes }} → [jpg jpeg jpe jif jfif]
  {{ .MediaType.FirstSuffix.Suffix }} → jpg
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
