---
title: "images.Colorize"
weight: 4
---

# images.Colorize

返回一个生成图像上色版本的图像滤镜。

语法
:   images.Colorize HUE SATURATION STRENGTH

返回值
:   images.filter

## 用法

`images.Colorize` 函数返回一个生成图像上色版本的图像滤镜。滤镜把每个像素的色相和饱和度替换为给定值，并保留每个像素的明度。若要偏移图像现有颜色而不是替换颜色，请使用 [`images.Hue`](https://gohugo.io/functions/images/hue/) 函数。

## 参数

`HUE`
:   （`float`）要应用的颜色，用以度为单位的色轮角度表示。例如，`0` 为红色，`60` 为黄色，`120` 为绿色，`180` 为青色，`240` 为蓝色，`300` 为品红色。超出 `[0, 360]` 范围的值会绕色轮回绕，因此 `-120` 和 `600` 都等同于 `240`。

`SATURATION`
:   （`float`）要应用的颜色强度，以百分比表示，取值范围为 `[0, 100]`。`0` 生成灰度图像，`100` 应用该颜色最强烈的版本。

`STRENGTH`
:   （`float`）效果强度，以百分比表示，取值范围为 `[0, 100]`。

## 示例

```
{{ $filter := images.Colorize 180 50 20 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_f9b60250dcd72d66.jpg)
