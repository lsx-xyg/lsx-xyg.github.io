---
title: "images.Padding"
weight: 18
---

# images.Padding

返回一个调整图像画布大小而不调整图像大小的图像滤镜。

语法
:   images.Padding V1 [V2] [V3] [V4] [COLOR]

返回值
:   images.filter

## 用法

`images.Padding` 函数返回一个调整图像画布大小而不调整图像大小的图像滤镜。使用正值可在图像周围添加空间，使用负值可裁切图像。

使用 CSS [简写属性](https://developer.mozilla.org/en-US/docs/Web/CSS/Shorthand_properties#edges_of_a_box)语法指定一到四个内边距值。每个值单位为像素，且不得超过 `5000`。值的数量决定每个值作用于哪些边缘：

| 值 | 作用于 |
| --- | --- |
| `V1` | 四条边 |
| `V1` `V2` | 先上下，后左右 |
| `V1` `V2` `V3` | 先上，再左右，最后下 |
| `V1` `V2` `V3` `V4` | 依次为上、右、下、左 |

要使用透明或半透明画布颜色，请把图像转换为支持透明度的格式，例如 AVIF、PNG 或 WebP。

## 参数

内边距值的数量决定每个值作用于哪些边缘，详见[用法](https://gohugo.io/functions/images/padding/#usage)。

`V1`
:   （`int`）第一个内边距值，单位为像素。

`V2`
:   （`int`）第二个内边距值，单位为像素。

`V3`
:   （`int`）第三个内边距值，单位为像素。

`V4`
:   （`int`）第四个内边距值，单位为像素。

`COLOR`
:   （`string`）画布颜色，表示为 RGB 或 RGBA [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)，可带或不带前导井号。默认值为 `ffffffff`（不透明白色）。

## 示例

```
{{ $filter := images.Padding 20 40 "#976941" }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_caf966b40f0fa976.jpg)

把 [`Colors`](https://gohugo.io/methods/resource/colors/) 方法返回的图像最主要的颜色之一用作画布颜色：

```
{{ with resources.Get "images/original.jpg" }}
  {{ $filter := images.Padding 20 40 (index .Colors 2) }}
  {{ with . | images.Filter $filter }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

把图像宽度调整为 300 像素，转换为 WebP 以支持透明度，并添加 20 像素垂直内边距和 50 像素水平内边距，画布颜色为 33% 不透明度的深绿色：

```
{{ $img := resources.Get "images/a.jpg" }}
{{ $filters := slice
  (images.Process "resize 300x webp")
  (images.Padding 20 50 "#0705")
}}
{{ $img = $img.Filter $filters }}
```

添加 2 像素灰色边框：

```
{{ $img = $img.Filter (images.Padding 2 "#777") }}
```

分别从上、右、下、左裁切 50、100、150、200 像素。对于 600×400 的图像，结果为 300×200：

```
{{ $img = $img.Filter (images.Padding -50 -100 -150 -200) }}
```

只从左边缘裁切 200 像素：

```
{{ $img = $img.Filter (images.Padding 0 0 0 -200) }}
```
