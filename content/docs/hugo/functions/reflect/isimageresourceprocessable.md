---
title: "reflect.IsImageResourceProcessable"
weight: 2
---

# reflect.IsImageResourceProcessable

报告给定值是否为可处理的图像资源：Hugo 能提取其尺寸，并能执行转换、缩放、裁剪、滤镜等处理。

[v0.157.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.157.0)

语法
:   reflect.IsImageResourceProcessable INPUT

返回值
:   bool

## 用法

`reflect.IsImageResourceProcessable` 函数报告给定值是否为表示可处理图像的 `Resource` 对象。在调用 `Process`、`Resize` 等处理图像的方法之前，先用本函数判断。

*可处理的图像*是指媒体类型属于下列之一的图像文件：

- `image/avif`
- `image/bmp`
- `image/gif`
- `image/jpeg`
- `image/png`
- `image/tiff`
- `image/webp`

Hugo 能解码并编码这些图像格式，因此可以使用 `Width`、`Height`、`Crop`、`Fill`、`Fit`、`Filter`、`Process`、`Resize` 等适用于图像的[资源方法](https://gohugo.io/methods/resource/)。

用 [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/) 函数判断 Hugo 能否处理某张图片。

用下面这些函数判断 Hugo 对某个资源支持哪些操作。虽然 Hugo 把多种文件类型都归类为图像资源，但能否处理它们、能否提取元数据，取决于具体格式。

- [`reflect.IsImageResource`](https://gohugo.io/functions/reflect/isimageresource/)：报告给定值是否为按媒体类型判定为图像的 Resource 对象。
- [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/)：报告给定值是否为图像资源，且 Hugo 能提取其尺寸并执行转换、缩放、裁剪、滤镜等处理。
- [`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/)：报告给定值是否为图像资源，且 Hugo 能提取其尺寸，以及 Exif、IPTC、XMP 数据（如果存在）。

下表列出这些函数对各种文件格式的返回值，可用来判断在模板中调用特定方法前需要做哪些检查。

| 格式 | IsImageResource | IsImageResourceProcessable | IsImageResourceWithMeta |
| --- | --- | --- | --- |
| AVIF | true | true | true |
| BMP | true | true | true |
| GIF | true | true | true |
| HEIC | true | false | true |
| HEIF | true | false | true |
| ICO | true | false | false |
| JPEG | true | true | true |
| PNG | true | true | true |
| SVG | true | false | false |
| TIFF | true | true | true |
| WebP | true | true | true |

下面这个刻意构造的示例演示如何遍历资源，并用这些函数为每种图像格式采取相应的处理方式。

## 示例

此示例把每张可处理的图像缩放到指定尺寸并转换为 WebP：

```
{{ range resources.Match "**" }}
  {{ if reflect.IsImageResourceProcessable . }}
    {{ with .Process "resize 300x webp" }}
      <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
    {{ end }}
  {{ end }}
{{ end }}
```
