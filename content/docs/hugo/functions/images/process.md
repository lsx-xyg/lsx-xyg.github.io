---
title: "images.Process"
weight: 20
---

# images.Process

返回一个按给定处理规范处理图像的图像滤镜。

语法
:   images.Process SPECIFICATION

返回值
:   images.filter

## 用法

`images.Process` 函数返回一个按给定[处理规范](https://gohugo.io/functions/images/process/#processing-specification)处理图像的图像滤镜。本滤镜在单个规范字符串中支持全部图像变换，包括调整大小、裁切、旋转和格式转换。

需要把处理操作与其他图像滤镜组合时，请使用本滤镜，而不是 [`Process`](https://gohugo.io/methods/resource/process/) 方法。

## 处理规范

处理规范是由空格分隔、不区分大小写的列表，可按任意顺序包含以下一个或多个选项：

action
:   指定 `crop`、`fill`、`fit` 或 `resize` 之一。适用于 [`Process`](https://gohugo.io/methods/resource/process/) 方法和 [`images.Process`](https://gohugo.io/functions/images/process/) 滤镜。指定 action 时，必须同时提供 [`dimensions`](https://gohugo.io/functions/images/process/#dimensions)。

anchor
:   裁切或填充图像时使用的焦点。有效值包括 `TopLeft`、`Top`、`TopRight`、`Left`、`Center`、`Right`、`BottomLeft`、`Bottom`、`BottomRight` 或 `Smart`。`Smart` 选项使用 [`muesli/smartcrop`](https://github.com/muesli/smartcrop) 包识别图像中最有趣的区域。默认值为[图像处理配置](https://gohugo.io/configuration/imaging/)中的 `anchor` 设置。

background color
:   把透明图像转换为不支持透明度的格式（例如 PNG 转 JPEG）时使用的背景色。按非直角角度旋转图像时，如果产生的空间不透明且处理规范未指定背景色，也用此颜色填充。值必须是 RGB [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)。默认值为[图像处理配置](https://gohugo.io/configuration/imaging/)中的 `bgColor` 设置。

compression
:   [v0.153.5 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.5)
:   编码策略，适用于 AVIF 和 WebP 图像。可选值为 `lossy` 或 `lossless`。默认值为[图像处理配置](https://gohugo.io/configuration/imaging/)中对应格式的 `compression` 设置。

dimensions
:   结果图像的尺寸，单位为像素。格式为 `WIDTHxHEIGHT`，其中 `WIDTH` 和 `HEIGHT` 都是整数。调整图像大小时，可以只指定宽度（例如 `600x`）或只指定高度（例如 `x400`）进行等比缩放；同时指定宽高可能导致非等比缩放。裁切、适配或填充时，必须同时提供宽高，例如 `600x400`。

`firstFrameOnly`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   是否只解码和处理动画图像的第一帧，生成静态图像。不需要保留动画时，加入此关键字可减少内存占用和处理时间。如果目标格式不支持动画（例如 JPEG），无论是否设置此选项，Hugo 都只处理第一帧。默认值为[图像处理配置](https://gohugo.io/configuration/imaging/)中的 `firstFrameOnly` 设置。如果该设置为 `true`，则无法在处理规范中覆盖。

format
:   结果图像的格式。有效值包括 `avif`、`bmp`、`gif`、`jpeg`、`png`、`tiff` 或 `webp`。默认值为源图像的格式。

hint
:   内容提示，适用于 AVIF 和 WebP 图像。有效值包括 `drawing`、`icon`、`photo`、`picture` 或 `text`。默认值为[图像处理配置](https://gohugo.io/configuration/imaging/)中对应格式的 `hint` 设置。

    | 值 | 示例 |
    | --- | --- |
    | `drawing` | 高对比度细节的手绘或线条画 |
    | `icon` | 小型彩色图像 |
    | `photo` | 自然光照下的户外照片 |
    | `picture` | 肖像等室内照片 |
    | `text` | 以文本为主的图像 |

quality
:   视觉保真度，适用于 JPEG 图像，以及使用 `lossy` 压缩的 AVIF 和 WebP 图像。格式为 `qQUALITY`，其中 `QUALITY` 是 1 到 100（含端点）之间的整数。数值越低越优先减小文件大小，数值越高越优先保证视觉清晰度。默认值为[图像处理配置](https://gohugo.io/configuration/imaging/)中对应格式的 `quality` 设置。

resampling filter
:   调整、适配或填充图像大小时用于计算新像素的算法。常用选项包括 `box`、`lanczos`、`catmullRom`、`mitchellNetravali`、`linear` 或 `nearestNeighbor`。默认值为[图像处理配置](https://gohugo.io/configuration/imaging/)中的 `resampleFilter` 设置。

    | 滤镜 | 说明 |
    | --- | --- |
    | `box` | 简单快速的平均滤镜，适合缩小图像 |
    | `lanczos` | 高质量重采样滤镜，适合照片，结果锐利 |
    | `catmullRom` | 锐利的三次滤镜，比 Lanczos 更快，效果相近 |
    | `mitchellNetravali` | 三次滤镜，结果比 CatmullRom 更平滑，振铃效应更少 |
    | `linear` | 双线性重采样滤镜，输出平滑，比三次滤镜快 |
    | `nearestNeighbor` | 最快的重采样滤镜，不进行抗锯齿 |

    完整的重采样滤镜列表参见[源文档](https://github.com/disintegration/imaging#image-resizing)。如果希望以性能为代价提高图像质量，可以尝试其他滤镜。

rotation
:   图像逆时针旋转的整度数。格式为 `rDEGREES`，其中 `DEGREES` 是整数。Hugo 会在其他变换之前执行旋转，因此[目标尺寸](https://gohugo.io/functions/images/process/#dimensions)和任何 [anchor](https://gohugo.io/functions/images/process/#anchor)都应指向旋转后的图像方向。正交旋转使用 `r90`、`r180` 或 `r270`，也可使用 `r45` 等任意角度。顺时针旋转请使用 `r-45` 等负数。要根据 Exif 方向标签自动旋转图像，请改用 [`images.AutoOrient`](https://gohugo.io/functions/images/autoorient/) 滤镜，而不是手动旋转。

    按非正交角度旋转会扩大图像范围以容纳旋转后的角点。对于支持 Alpha 通道的格式（例如 AVIF、PNG 或 WebP），产生的空白区域默认透明。如果目标格式不支持透明度（例如 JPEG），或处理规范明确指定了[背景色](https://gohugo.io/functions/images/process/#background-color)，则用背景色填充。如果需要颜色但处理字符串未指定，则默认使用[图像处理配置](https://gohugo.io/configuration/imaging/)中的 `bgColor` 设置。

## 示例

```
{{ $filter := images.Process "crop 200x200 TopRight webp q50" }}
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

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_93f49a4a4da3d1f5.webp)
