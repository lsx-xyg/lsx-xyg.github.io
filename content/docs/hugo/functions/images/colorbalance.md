---
title: "images.ColorBalance"
weight: 3
---

# images.ColorBalance

返回一个改变图像色彩平衡的图像滤镜。

语法
:   images.ColorBalance RED GREEN BLUE

返回值
:   images.filter

## 用法

`images.ColorBalance` 函数返回一个通过调整红、绿、蓝通道来改变图像色彩平衡的图像滤镜。每个像素的颜色由这三个通道组合而成。提高某个通道会增加图像中该颜色的比重，降低某个通道则会减少该颜色。例如，`images.ColorBalance 0 0 20` 会让图像略微偏蓝，`images.ColorBalance -100 0 0` 会移除图像中的全部红色。

每个参数都是百分比变化，取值范围为 `[-100, 500]`。其中 `-100` 表示移除该通道，`0` 表示无效果，`100` 表示使该通道翻倍。超出范围的值按 `-100` 或 `500` 处理。

## 参数

`RED`
:   （`float`）红色通道的百分比变化。

`GREEN`
:   （`float`）绿色通道的百分比变化。

`BLUE`
:   （`float`）蓝色通道的百分比变化。

## 示例

```
{{ $filter := images.ColorBalance -10 10 50 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_7b2891c696cfc45c.jpg)
