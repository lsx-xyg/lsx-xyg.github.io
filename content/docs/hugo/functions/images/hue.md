---
title: "images.Hue"
weight: 12
---

# images.Hue

返回一个旋转图像色相的图像滤镜。

语法
:   images.Hue SHIFT

返回值
:   images.filter

## 用法

`images.Hue` 函数返回一个旋转图像色相的图像滤镜。颜色的色相是其在色轮上的位置，以角度衡量，其中 `0` 为红色，`60` 为黄色，`120` 为绿色，`180` 为青色，`240` 为蓝色，`300` 为品红色。滤镜把图像中的每种颜色沿色轮旋转相同角度，不改变其明度或饱和度。若要用单一色相替换图像颜色，请改用 [`images.Colorize`](https://gohugo.io/functions/images/colorize/) 函数。

## 参数

`SHIFT`
:   （`float`）色相旋转角度，单位为度，通常取值范围为 `[-180, 180]`。正值把每种颜色移向色轮上的下一个色相，例如从红色移向黄色；负值则反向移动，例如从红色移向品红色。`180` 或 `-180` 会把每种颜色替换为其互补色，例如红色替换为青色，或蓝色替换为黄色。`0` 表示无效果。超出 `[-180, 180]` 范围的值会绕色轮回绕，因此 `420` 等同于 `60`。

## 示例

```
{{ $filter := images.Hue -15 }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_250f8c0d94c0a2ca.jpg)
