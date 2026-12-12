---
title: "图像处理"
weight: 10
---

# 配置图像处理

配置图像处理。

以下是处理图像的默认设置：

hugo.

yaml

toml

json

```
imaging:
  anchor: smart
  avif:
    compression: lossy
    encoderSpeed: 10
    hint: photo
    quality: 60
  bgColor: ffffff
  exif:
    disableDate: false
    disableLatLong: false
    excludeFields: GPS|Exif|Exposure[M|P|B]|Contrast|Resolution|Sharp|JPEG|Metering|Sensing|Saturation|ColorSpace|Flash|WhiteBalance
    includeFields: ''
  firstFrameOnly: false
  jpeg:
    quality: 75
  meta:
    fields:
    - '! *{GPS,Exif,Exposure[MPB],Contrast,Resolution,Sharp,JPEG,Metering,Sensing,Saturation,ColorSpace,Flash,WhiteBalance}*'
    sources:
    - exif
    - iptc
  resampleFilter: box
  webp:
    compression: lossy
    hint: photo
    method: 2
    quality: 75
    useSharpYuv: false
```

```
[imaging]
  anchor = 'smart'
  bgColor = 'ffffff'
  firstFrameOnly = false
  resampleFilter = 'box'
  [imaging.avif]
    compression = 'lossy'
    encoderSpeed = 10
    hint = 'photo'
    quality = 60
  [imaging.exif]
    disableDate = false
    disableLatLong = false
    excludeFields = 'GPS|Exif|Exposure[M|P|B]|Contrast|Resolution|Sharp|JPEG|Metering|Sensing|Saturation|ColorSpace|Flash|WhiteBalance'
    includeFields = ''
  [imaging.jpeg]
    quality = 75
  [imaging.meta]
    fields = ['! *{GPS,Exif,Exposure[MPB],Contrast,Resolution,Sharp,JPEG,Metering,Sensing,Saturation,ColorSpace,Flash,WhiteBalance}*']
    sources = ['exif', 'iptc']
  [imaging.webp]
    compression = 'lossy'
    hint = 'photo'
    method = 2
    quality = 75
    useSharpYuv = false
```

```
{
   "imaging": {
      "anchor": "smart",
      "avif": {
         "compression": "lossy",
         "encoderSpeed": 10,
         "hint": "photo",
         "quality": 60
      },
      "bgColor": "ffffff",
      "exif": {
         "disableDate": false,
         "disableLatLong": false,
         "excludeFields": "GPS|Exif|Exposure[M|P|B]|Contrast|Resolution|Sharp|JPEG|Metering|Sensing|Saturation|ColorSpace|Flash|WhiteBalance",
         "includeFields": ""
      },
      "firstFrameOnly": false,
      "jpeg": {
         "quality": 75
      },
      "meta": {
         "fields": [
            "! *{GPS,Exif,Exposure[MPB],Contrast,Resolution,Sharp,JPEG,Metering,Sensing,Saturation,ColorSpace,Flash,WhiteBalance}*"
         ],
         "sources": [
            "exif",
            "iptc"
         ]
      },
      "resampleFilter": "box",
      "webp": {
         "compression": "lossy",
         "hint": "photo",
         "method": 2,
         "quality": 75,
         "useSharpYuv": false
      }
   }
}
```

## 顶层设置

这些设置适用于所有图像格式。

`anchor`
:   （`string`）裁剪或填充图像时使用的焦点。有效的不区分大小写的选项包括 `TopLeft`、`Top`、`TopRight`、`Left`、`Center`、`Right`、`BottomLeft`、`Bottom`、`BottomRight` 或 `Smart`。`Smart` 选项利用 [`muesli/smartcrop`](https://github.com/muesli/smartcrop) 包识别图像中最有趣的区域。默认为 `smart`。

`bgColor`
:   （`string`）把透明图像转换为不支持透明的格式（如 PNG 转 JPEG）时使用的背景色。当图像以非正交角度旋转产生空白区域，且该空间不是透明的、处理规范中也未指定背景色时，此颜色也会填充该空白。值必须是 RGB [十六进制颜色](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color)。默认为 `#ffffff`。

`compression`
:   [v0.163.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   改用特定于格式的 `compression` 设置，适用于 [AVIF](https://gohugo.io/configuration/imaging/#avif) 和 [WebP](https://gohugo.io/configuration/imaging/#webp) 图像。

`firstFrameOnly`
:   [v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)
:   （`bool`）是否只解码和处理动态图像的第一帧，生成静态图像。当你不需要保留动画时，启用此设置可减少内存使用和处理时间。如果目标格式不支持动画（如 JPEG），无论此设置如何，Hugo 都只处理第一帧。如果处理动态图像的每一帧会超出可用内存，Hugo 会抛出错误并推荐此设置。默认为 `false`。

`hint`
:   [v0.163.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   改用特定于格式的 `hint` 设置，适用于 [AVIF](https://gohugo.io/configuration/imaging/#avif) 和 [WebP](https://gohugo.io/configuration/imaging/#webp) 图像。

`quality`
:   [v0.163.0 弃用](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   改用特定于格式的 `quality` 设置，适用于 [AVIF](https://gohugo.io/configuration/imaging/#avif)、[JPEG](https://gohugo.io/configuration/imaging/#jpeg) 和 [WebP](https://gohugo.io/configuration/imaging/#webp) 图像。

`resampleFilter`
:   （`string`）在调整大小、适配或填充图像时用于计算新像素的算法。常见的不区分大小写的选项包括 `box`、`lanczos`、`catmullRom`、`mitchellNetravali`、`linear` 或 `nearestNeighbor`。默认为 `box`。

    | 过滤器 | 说明 |
    | --- | --- |
    | `box` | 简单快速的平均过滤器，适合缩小 |
    | `lanczos` | 用于摄影图像的高质量重采样过滤器，产生锐利结果 |
    | `catmullRom` | 锐利的三次过滤器，比 Lanczos 过滤器快，结果相似 |
    | `mitchellNetravali` | 三次过滤器，产生更平滑的结果，振铃伪影比 CatmullRom 少 |
    | `linear` | 双线性重采样过滤器，产生平滑输出，比三次过滤器快 |
    | `nearestNeighbor` | 最快的重采样过滤器，无抗锯齿 |

    关于可用重采样过滤器的完整列表，请参考[源文档](https://github.com/disintegration/imaging#image-resizing)。如果你希望以提高图像质量为代价换取性能，可以尝试其他过滤器。

## AVIF

[v0.162.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.162.0)

这些设置在编码 AVIF 图像时适用。

把动态图像编码为 AVIF 会产生单帧（静态）图像。把动态 AVIF 转换为其他格式（如 GIF）按预期工作。

hugo.

yaml

toml

json

```
imaging:
  avif:
    compression: lossy
    encoderSpeed: 10
    hint: photo
    quality: 60
```

```
[imaging]
  [imaging.avif]
    compression = 'lossy'
    encoderSpeed = 10
    hint = 'photo'
    quality = 60
```

```
{
   "imaging": {
      "avif": {
         "compression": "lossy",
         "encoderSpeed": 10,
         "hint": "photo",
         "quality": 60
      }
   }
}
```

`compression`
:   [v0.163.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   （`string`）编码策略。选项为 `lossy`（有损）或 `lossless`（无损）。默认为 `lossy`。

`encoderSpeed`
:   （`int`）编码器速度。以 `1` 到 `10`（含）之间的整数表示，相当于 [`avifenc`](https://github.com/aomediacodec/libavif) CLI 的 `-s` 标志。较低的数字以构建时间为代价减小文件大小。在典型的 Web 图像尺寸下，各设置之间的质量难以区分。低于 `5` 的值可能导致构建时间显著变长。默认为 `10`。

`hint`
:   [v0.163.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   （`string`）内容提示。有效选项包括 `drawing`、`icon`、`photo`、`picture` 或 `text`。Hugo 对 `photo` 和 `picture` 使用 `4:2:0` 色度子采样格式，对其他选项使用 `4:4:4`。默认为 `photo`。

    | 值 | 示例 |
    | --- | --- |
    | `drawing` | 具有高对比度细节的手绘或线条画 |
    | `icon` | 小型彩色图像 |
    | `photo` | 自然光下的户外照片 |
    | `picture` | 室内照片，如肖像 |
    | `text` | 主要是文本的图像 |

`quality`
:   [v0.163.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   （`int`）使用 `lossy` 压缩时的视觉保真度。以 `1` 到 `100`（含）之间的整数表示。较低的数字优先减小文件大小，较高的数字优先视觉清晰度。默认为 `60`。质量值特定于编码器，不能在不同格式之间直接比较；AVIF 的 `60` 在感知上类似于 JPEG 的 `75`。

从 Lightroom 导出 HDR AVIF 图像时，在导出对话框的"文件设置"下，取消勾选"最大化兼容性"以提高 Hugo 的 AVIF 解码速度。

## JPEG

[v0.163.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)

这些设置在编码 JPEG 图像时适用。

hugo.

yaml

toml

json

```
imaging:
  jpeg:
    quality: 75
```

```
[imaging]
  [imaging.jpeg]
    quality = 75
```

```
{
   "imaging": {
      "jpeg": {
         "quality": 75
      }
   }
}
```

`quality`
:   （`int`）视觉保真度。以 `1` 到 `100`（含）之间的整数表示。较低的数字优先减小文件大小，较高的数字优先视觉清晰度。默认为 `75`。

## WebP

[v0.155.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.155.0)

这些设置在编码 WebP 图像时适用。

hugo.

yaml

toml

json

```
imaging:
  webp:
    compression: lossy
    hint: photo
    method: 2
    quality: 75
    useSharpYuv: false
```

```
[imaging]
  [imaging.webp]
    compression = 'lossy'
    hint = 'photo'
    method = 2
    quality = 75
    useSharpYuv = false
```

```
{
   "imaging": {
      "webp": {
         "compression": "lossy",
         "hint": "photo",
         "method": 2,
         "quality": 75,
         "useSharpYuv": false
      }
   }
}
```

`compression`
:   [v0.163.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   （`string`）编码策略。选项为 `lossy`（有损）或 `lossless`（无损）。默认为 `lossy`。

`hint`
:   （`string`）内容提示，相当于 [`cwebp`](https://developers.google.com/speed/webp/docs/cwebp) CLI 的 `-preset` 标志。有效选项包括 `drawing`、`icon`、`photo`、`picture` 或 `text`。默认为 `photo`。

    | 值 | 示例 |
    | --- | --- |
    | `drawing` | 具有高对比度细节的手绘或线条画 |
    | `icon` | 小型彩色图像 |
    | `photo` | 自然光下的户外照片 |
    | `picture` | 室内照片，如肖像 |
    | `text` | 主要是文本的图像 |

`method`
:   （`int`）压缩算法的工作量级别。以 `0` 到 `6`（含）之间的整数表示，相当于 [`cwebp`](https://developers.google.com/speed/webp/docs/cwebp) CLI 的 `-m` 标志。较低的数字优先处理速度，较高的数字优先压缩效率和图像质量。默认为 `2`。

`quality`
:   [v0.163.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.163.0)
:   （`int`）使用 `lossy` 压缩时的视觉保真度。以 `1` 到 `100`（含）之间的整数表示。较低的数字优先减小文件大小，较高的数字优先视觉清晰度。默认为 `75`。

`useSharpYuv`
:   （`bool`）用于 RGB 到 YUV 编码的转换方法，相当于 [`cwebp`](https://developers.google.com/speed/webp/docs/cwebp) CLI 的 `-sharp_yuv` 标志。启用它以牺牲处理速度换取图像锐度。默认为 `false`。

## Exif 方法

在 [v0.155.0](https://github.com/gohugoio/hugo/releases/tag/v0.155.0) 中弃用。

改用 [`Meta`](https://gohugo.io/configuration/imaging/#meta-method) 方法。

## Meta 方法

[v0.155.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.155.0)

以下参数允许你控制 Hugo 在使用 [`Meta`](https://gohugo.io/methods/resource/meta/) 方法时如何提取和过滤元数据，帮助你在数据粒度与构建性能之间取得平衡。

`fields`
:   （`[]string`）一个[glob 切片](https://gohugo.io/quick-reference/glossary/#glob-slice)，匹配提取元数据时要包含的字段。如果为空，则使用一组排除技术元数据的默认字段。设为 `['**']` 可包含所有字段。

    默认情况下，为提高性能并减小缓存大小，Hugo 排除以下字段：`ColorSpace`、`Contrast`、`Exif`、`ExposureBias`、`ExposureMode`、`ExposureProgram`、`Flash`、`GPS`、`JPEG`、`Metering`、`Resolution`、`Saturation`、`Sensing`、`Sharp` 和 `WhiteBalance`。

`sources`
:   （`[]string`）要包含的元数据源，`exif`、`iptc` 或 `xmp` 中的一个或多个。默认为 `['exif', 'iptc']`。默认排除 XMP 元数据以提高性能。
