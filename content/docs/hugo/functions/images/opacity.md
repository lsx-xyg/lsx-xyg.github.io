---
title: "images.Opacity"
weight: 16
---

# images.Opacity

返回一个改变图像不透明度的图像滤镜。

语法
:   images.Opacity OPACITY

返回值
:   images.filter

## 用法

`images.Opacity` 函数返回一个改变图像不透明度的图像滤镜。

当目标格式支持透明度（例如 AVIF、PNG 或 WebP）时，本滤镜最有用。如果图像是其他格式，请把本滤镜与 [`images.Process`](https://gohugo.io/functions/images/process/) 滤镜组合使用，以转换为上述格式之一。

## 参数

`OPACITY`
:   （`float`）不透明度，必须位于 `[0, 1]` 范围内。`0` 生成透明图像，`0.5` 生成半透明图像，`1` 生成不透明图像。

## 示例

```
{{ $filter := images.Opacity 0.65 }}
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

这是原图：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_4668ccb5c983a9ac.jpg)

这是处理后的图像：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_3ec5d05f60ed6702.jpg)

把图像转换为 PNG 以支持透明度：

```
{{ with resources.Get "images/original.jpg" }}
  {{ $filters := slice
    (images.Opacity 0.65)
    (images.Process "png")
  }}
  {{ with . | images.Filter $filters }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```
