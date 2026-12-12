---
title: "Process"
---

# Process

按给定处理规格处理图片，返回新的图片资源。

语法
:   RESOURCE.Process SPECIFICATION

返回值
:   images.ImageResource

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

`Process` 方法根据给定[处理规格](https://gohugo.io/methods/resource/process/#processing-specification)从[可处理图像](https://gohugo.io/quick-reference/glossary/#processable-image)返回一个新资源。

使用 [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/) 函数验证图像是否可处理。

## 用法

此通用方法支持完整的图像变换范围，包括在一个规格字符串内完成缩放、裁剪、旋转和格式转换。与 [`Resize`](https://gohugo.io/methods/resource/resize/) 或 [`Crop`](https://gohugo.io/methods/resource/crop/) 等专门方法不同，如果要改变图像尺寸，必须在规格中显式包含 [action](https://gohugo.io/methods/resource/process/#action)。

```
{{ with resources.Get "images/original.jpg" }}
  {{ with .Process "crop 200x200 TopRight webp q50" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

在上面的示例中，`"crop 200x200 TopRight webp q50"` 是处理规格。

你也可以用此方法应用旋转和转换等简单变换：

```
{{/* Rotate 90 degrees counter-clockwise. */}}
{{ $image := $image.Process "r90" }}

{{/* Convert to WebP. */}}
{{ $image := $image.Process "webp" }}
```

`Process` 方法也可作为滤镜使用。如果你需要对图像应用多个滤镜，这样更有效。参见 [`images.Process`](https://gohugo.io/functions/images/process/)。

## 处理规格

处理规格是一个以空格分隔、不区分大小写的列表，可按任意顺序包含以下一个或多个选项：

action
:   指定 `crop`、`fill`、`fit` 或 `resize` 之一。这适用于 [`Process`](https://gohugo.io/methods/resource/process/) 方法和 [`images.Process`](https://gohugo.io/functions/images/process/) 滤镜。如果指定了 action，还必须提供[`dimensions`](https://gohugo.io/methods/resource/process/#dimensions)。

anchor
:   裁剪或填充图像时使用的焦点。有效选项包括 `TopLeft`、`Top`、`TopRight`、`Left`、`Center`、`Right`、`BottomLeft`、`Bottom`、`BottomRight` 或 `Smart`。`Smart` 选项使用 [`muesli/smartcrop`](https://github.com/muesli/smartcrop) 包识别图像中最有趣的区域。默认为[图像配置](https://gohugo.io/configuration/imaging/)中的 `anchor` 设置。

background color
:   把透明图像转换为不支持透明的格式（如 PNG 转 JPEG）时使用的背景色。当图像以非正交角度旋转产生的空白区域不透明且处理规格中未指定背景色时，此颜色也会填充该空白区域。值必须是 RGB [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)。默认为[图像配置](https://gohugo.io/configuration/imaging/)中的 `bgColor` 设置。

compression
:   [v0.153.5 新增](https://github.com/gohugoio/hugo/releases/tag/v0.153.5)
:   编码策略，适用于 AVIF 和 WebP 图像。选项为 `lossy` 或 `lossless`。默认为[图像配置](https://gohugo.io/configuration/imaging/)中特定于格式的 `compression` 设置。

dimensions
:   结果图像的尺寸，单位为像素。格式为 `WIDTHxHEIGHT`，其中 `WIDTH` 和 `HEIGHT` 是整数。缩放图像时，你可以只指定宽度（如 `600x`）或只指定高度（如 `x400`）进行等比缩放。缩放时同时指定宽度和高度可能导致非等比缩放。裁剪、适配或填充时，必须同时提供宽度和高度，如 `600x400`。

`firstFrameOnly`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   是否只解码和处理动态图像的第一帧，生成静态图像。当你不需要保留动画时，加入此关键词可减少内存占用和处理时间。如果目标格式不支持动画（如 JPEG），无论此选项如何，Hugo 都只处理第一帧。默认为[图像配置](https://gohugo.io/configuration/imaging/)中的 `firstFrameOnly` 设置。如果该设置为 `true`，则无法在处理规格中覆盖它。

format
:   结果图像的格式。有效选项包括 `avif`、`bmp`、`gif`、`jpeg`、`png`、`tiff` 或 `webp`。默认为源图像的格式。

hint
:   内容提示，适用于 AVIF 和 WebP 图像。有效选项包括 `drawing`、`icon`、`photo`、`picture` 或 `text`。默认为[图像配置](https://gohugo.io/configuration/imaging/)中特定于格式的 `hint` 设置。

    | 值 | 示例 |
    | --- | --- |
    | `drawing` | 具有高对比度细节的手绘或线稿 |
    | `icon` | 小型彩色图像 |
    | `photo` | 具有自然光的户外照片 |
    | `picture` | 室内照片，如肖像 |
    | `text` | 主要是文字的图像 |

quality
:   视觉保真度，适用于 JPEG 图像以及使用 `lossy` 压缩时的 AVIF 和 WebP 图像。格式为 `qQUALITY`，其中 `QUALITY` 是 1 到 100（含）之间的整数。较小的数字优先考虑更小的文件大小，较大的数字优先考虑视觉清晰度。默认为[图像配置](https://gohugo.io/configuration/imaging/)中特定于格式的 `quality` 设置。

resampling filter
:   缩放、适配或填充图像时用于计算新像素的算法。常见选项包括 `box`、`lanczos`、`catmullRom`、`mitchellNetravali`、`linear` 或 `nearestNeighbor`。默认为[图像配置](https://gohugo.io/configuration/imaging/)中的 `resampleFilter` 设置。

    | 滤镜 | 说明 |
    | --- | --- |
    | `box` | 简单快速的平均滤镜，适合缩小图像 |
    | `lanczos` | 高质量重采样滤镜，适用于照片图像，产生清晰结果 |
    | `catmullRom` | 清晰的三次滤镜，比 Lanczos 滤镜更快，结果相近 |
    | `mitchellNetravali` | 三次滤镜，比 CatmullRom 产生更平滑的结果、更少的振铃伪影 |
    | `linear` | 双线性重采样滤镜，产生平滑输出，比三次滤镜更快 |
    | `nearestNeighbor` | 最快的重采样滤镜，无抗锯齿 |

    有关可用重采样滤镜的完整列表，请参阅[源文档](https://github.com/disintegration/imaging#image-resizing)。如果你希望以性能换取图像质量，可以尝试其他滤镜。

rotation
:   图像逆时针旋转的整数度数。格式为 `rDEGREES`，其中 `DEGREES` 是整数。Hugo 在任何其他变换之前执行旋转，因此你的[目标尺寸](https://gohugo.io/methods/resource/process/#dimensions)和任何[锚点](https://gohugo.io/methods/resource/process/#anchor)都应针对旋转后的图像方向。使用 `r90`、`r180` 或 `r270` 进行正交旋转，或使用任意角度如 `r45`。要顺时针旋转，请使用负数如 `r-45`。要根据 Exif 方向标签自动旋转图像，请改用 [`images.AutoOrient`](https://gohugo.io/functions/images/autoorient/) 滤镜而非手动旋转。

    以非正交角度旋转会扩大图像范围以容纳旋转后的角。对于支持 alpha 通道的格式（如 AVIF、PNG 或 WebP），此空白区域默认是透明的。如果目标格式不支持透明度（如 JPEG），或者你在处理规格中显式指定了[背景色](https://gohugo.io/methods/resource/process/#background-color)，则会填充该区域。如果需要颜色但处理字符串中未指定，则默认为[图像配置](https://gohugo.io/configuration/imaging/)中的 `bgColor` 设置。

## 示例

```
{{ with resources.Get "images/original.jpg" }}
  {{ with .Process "crop 200x200 TopRight webp q50" }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

这是原始图像：

![Zion National Park](https://gohugo.io/images/examples/zion-national-park_hu_4668ccb5c983a9ac.jpg)

这是处理后的图像：

![Zion National Park](https://gohugo.io/images/examples/zion-national-park_hu_93f49a4a4da3d1f5.webp)
