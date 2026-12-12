---
title: "images.Mask"
weight: 14
---

# images.Mask

返回一个把遮罩应用到图像的图像滤镜。

语法
:   images.Mask RESOURCE

返回值
:   images.filter

## 用法

`images.Mask` 函数返回一个把遮罩应用到图像的图像滤镜。`RESOURCE` 参数是遮罩图像，可以是[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)或[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

遮罩中的黑色像素使图像对应区域透明，白色像素使其保持不透明。Hugo 会把彩色遮罩转换为灰度，并调整遮罩大小以匹配图像尺寸。

在 Hugo 可处理的格式中，只有 AVIF、PNG 和 WebP 支持透明度。要让遮罩区域透明，请把图像转换为其中一种格式。否则，Hugo 会用[图像处理配置](https://gohugo.io/configuration/imaging/)中的 `bgColor` 设置填充遮罩区域。要使用其他颜色，请把本滤镜与指定背景色的 [`images.Process`](https://gohugo.io/functions/images/process/) 滤镜组合使用。

## 示例

```
{{ $filter := images.Mask (resources.Get "images/mask.png") }}
```

通过 [`images.Filter`](https://gohugo.io/functions/images/filter/) 函数应用滤镜：

```
{{ with resources.Get "images/original.jpg" }}
  {{ with . | images.Filter $filter }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

通过 `Resource` 对象的 [`Filter`](https://gohugo.io/methods/resource/filter/) 方法应用滤镜：

```
{{ with resources.Get "images/original.jpg" }}
  {{ with .Filter $filter }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

这是遮罩图像：

![](https://gohugo.io/images/examples/mask.png)

这是原图：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_4668ccb5c983a9ac.jpg)

这是处理后的图像：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_6f372ac908e1cd95.jpg)

把图像转换为 WebP，使遮罩区域透明：

```
{{ $filters := slice
  (images.Process "webp")
  (images.Mask (resources.Get "images/mask.png"))
}}
```

用背景色填充遮罩区域：

```
{{ $filters := slice
  (images.Process "#00ff00")
  (images.Mask (resources.Get "images/mask.png"))
}}
```
