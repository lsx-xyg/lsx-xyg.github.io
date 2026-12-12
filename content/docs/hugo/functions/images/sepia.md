---
title: "images.Sepia"
weight: 23
---

# images.Sepia

返回一个生成图像棕褐色版本的图像滤镜。

语法
:   images.Sepia STRENGTH

返回值
:   images.filter

## 用法

`images.Sepia` 函数返回一个生成图像棕褐色版本的图像滤镜。

## 参数

`STRENGTH`
:   （`float`）效果强度，以百分比表示，取值范围为 `[0, 100]`。`0` 表示无效果。

## 示例

```
{{ $filter := images.Sepia 75 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_a0c29fb22ff5e41c.jpg)
