---
title: "resources.ByType"
weight: 1
---

# resources.ByType

返回给定资源类型的全局资源集合，找不到时返回 nil。

语法
:   resources.ByType TYPE

返回值
:   resource.Resources

## 用法

`resources.ByType` 函数返回给定[资源类型](https://gohugo.io/quick-reference/glossary/#resource-type)的[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)集合，找不到时返回 `nil`。资源类型是资源[媒体类型](https://gohugo.io/quick-reference/glossary/#media-type)的主类型，通常是 `image`、`text`、`audio`、`video` 或 `application` 之一。例如媒体类型为 `image/jpeg` 的文件，其资源类型是 `image`。

本函数只处理[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)。若要处理页面资源，请使用 `Page` 对象上对应的 [`Resources`](https://gohugo.io/methods/page/resources/) 方法。

## 示例

此示例为每张图片渲染一个 `img` 元素。Hugo 无法判断某些图片格式（如 SVG）的尺寸，因此示例用 [`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/) 函数，仅在尺寸可用时才输出 `width` 和 `height` 属性：

```
{{ range resources.ByType "image" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ else }}
    <img src="{{ .RelPermalink }}" alt="">
  {{ end }}
{{ end }}
```
