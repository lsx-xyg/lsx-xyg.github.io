---
title: "images.Dither"
weight: 7
---

# images.Dither

返回一个对图像进行抖动的图像滤镜。

语法
:   images.Dither [OPTIONS]

返回值
:   images.filter

## 用法

`images.Dither` 函数返回一个对图像进行抖动的图像滤镜。

无论使用何种抖动方法，以下建议都有助于获得最佳效果：

- 如果要调整图像大小，请在抖动之前调整。调整已抖动图像的大小会破坏抖动图案。
- 如果[抖动调色板](https://gohugo.io/functions/images/dither/#colors)是灰度的，请在抖动之前把图像转换为灰度。
- 把抖动后的图像转换为 GIF 或 PNG 等无损格式。

## 参数

`OPTIONS`
:   （`map`）参见[选项](https://gohugo.io/functions/images/dither/#options)。

## 选项

`images.Dither` 函数接受选项映射。

`colors`
:   （`slice`）由两个或更多颜色组成的切片，构成抖动调色板。每个颜色都表示为 RGB 或 RGBA [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)，可带或不带前导井号。默认值为不透明白色 `ffffffff` 和不透明黑色 `000000`。

`method`
:   （`string`）抖动方法。默认值为 `FloydSteinberg`。[`makeworld-the-better-one/dither`](https://pkg.go.dev/github.com/makeworld-the-better-one/dither/v2#pkg-variables) 包的文档说明了每种抖动方法。

    可使用以下[误差扩散抖动](https://gohugo.io/quick-reference/glossary/#error-diffusion-dithering)方法：

    - `Atkinson`
    - `Burkes`
    - `FalseFloydSteinberg`
    - `FloydSteinberg`
    - `JarvisJudiceNinke`
    - `Sierra`
    - `Sierra2`
    - `Sierra2_4A`
    - `Sierra3`
    - `SierraLite`
    - `Simple2D`
    - `StevenPigeon`
    - `Stucki`
    - `TwoRowSierra`

    或使用以下[有序抖动](https://gohugo.io/quick-reference/glossary/#ordered-dithering)方法：

    - `ClusteredDot4x4`
    - `ClusteredDot6x6`
    - `ClusteredDot6x6_2`
    - `ClusteredDot6x6_3`
    - `ClusteredDot8x8`
    - `ClusteredDotDiagonal16x16`
    - `ClusteredDotDiagonal6x6`
    - `ClusteredDotDiagonal8x8`
    - `ClusteredDotDiagonal8x8_2`
    - `ClusteredDotDiagonal8x8_3`
    - `ClusteredDotHorizontalLine`
    - `ClusteredDotSpiral5x5`
    - `ClusteredDotVerticalLine`
    - `Horizontal3x5`
    - `Vertical5x3`

`serpentine`
:   （`bool`）适用于误差扩散抖动方法，表示是否每隔一行从右向左处理，而不是从左向右处理。这可以减少抖动图案中的条纹。默认值为 `true`。

`strength`
:   （`float`）抖动图案的应用强度，通常取值范围为 `[0, 1]`。值越低，散点越少、对比度越高，因此 `0.8` 这类值可以减少抖动图像中的噪声。默认值为 `1.0`。

## 示例

不使用选项：

```
{{ $filter := images.Dither }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_472a27713489cefa.jpg)

使用选项：

```
{{ $opts := dict
  "colors" (slice "222222" "808080" "dddddd")
  "method" "ClusteredDot4x4"
  "strength" 0.85
}}
{{ $filter := images.Dither $opts }}
```

调整图像大小，用图像中三种最主要的颜色进行抖动，并转换为 PNG：

```
{{ with resources.Get "images/original.jpg" }}
  {{ $opts := dict
    "method" "ClusteredDotSpiral5x5"
    "colors" (first 3 .Colors)
  }}
  {{ $filters := slice
    (images.Process "resize 800x")
    (images.Dither $opts)
    (images.Process "png")
  }}
  {{ with . | images.Filter $filters }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

调整图像大小，转换为灰度，用灰度调色板进行抖动，并转换为 PNG：

```
{{ with resources.Get "images/original.jpg" }}
  {{ $opts := dict "colors" (slice "222" "808080" "ddd") }}
  {{ $filters := slice
    (images.Process "resize 800x")
    images.Grayscale
    (images.Dither $opts)
    (images.Process "png")
  }}
  {{ with . | images.Filter $filters }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```
