---
title: "Height"
---

# Height

返回给定图片资源的高度。

语法
:   RESOURCE.Height

返回值
:   int

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

在调用 `Height` 方法之前，使用 [`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/) 函数验证 Hugo 能否确定尺寸。

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ else }}
    <img src="{{ .RelPermalink }}" alt="">
  {{ end }}
{{ end }}
```
