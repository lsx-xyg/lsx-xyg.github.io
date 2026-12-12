---
title: "images.GaussianBlur"
weight: 10
---

# images.GaussianBlur

返回一个对图像应用高斯模糊的图像滤镜。

语法
:   images.GaussianBlur SIGMA

返回值
:   images.filter

## 用法

`images.GaussianBlur` 函数返回一个对图像应用高斯模糊的图像滤镜。

## 参数

`SIGMA`
:   （`float`）模糊程度，单位为像素。滤镜把每个像素与最远三倍该距离的邻近像素混合。小于或等于 `0` 时无效果。

## 示例

```
{{ $filter := images.GaussianBlur 5 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_e6dbe43be23b880f.jpg)
