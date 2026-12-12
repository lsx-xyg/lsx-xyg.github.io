---
title: "images.AutoOrient"
weight: 1
---

# images.AutoOrient

返回一个图像滤镜，根据 Exif 方向标签按需旋转和翻转图像。

语法
:   images.AutoOrient

返回值
:   images.filter

## 用法

`images.AutoOrient` 函数返回一个图像滤镜，根据 Exif 方向标签按需旋转和翻转图像。与其他滤镜组合时，请把本滤镜放在最前面。

## 示例

```
{{ $filter := images.AutoOrient }}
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

![锡安国家公园](https://gohugo.io/images/examples/landscape-exif-orientation-5_hu_4f53535d10693812.jpg)

这是处理后的图像：

![锡安国家公园](https://gohugo.io/images/examples/landscape-exif-orientation-5_hu_fe547ee17ba48182.jpg)

与其他滤镜组合：

```
{{ $filters := slice
  images.AutoOrient
  (images.Process "resize 200x")
}}
{{ with resources.Get "images/original.jpg" }}
  {{ with images.Filter $filters . }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```
