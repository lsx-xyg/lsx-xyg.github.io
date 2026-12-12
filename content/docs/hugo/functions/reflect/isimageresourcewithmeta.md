---
title: "reflect.IsImageResourceWithMeta"
weight: 3
---

# reflect.IsImageResourceWithMeta

报告给定值是否为图像资源，且 Hugo 能提取其尺寸，以及 Exif、IPTC、XMP 数据（如果存在）。

[v0.157.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.157.0)

语法
:   reflect.IsImageResourceWithMeta INPUT

返回值
:   bool

## 用法

`reflect.IsImageResourceWithMeta` 函数报告给定值是否为图像资源，且 Hugo 能提取其尺寸，以及 Exif、IPTC、XMP 数据（如果存在）。在图像资源上调用 [`Width`](https://gohugo.io/methods/resource/width/)、[`Height`](https://gohugo.io/methods/resource/height/) 或 [`Meta`](https://gohugo.io/methods/resource/meta/) 方法之前，先用本函数判断。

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

此示例为每张图片渲染其尺寸和创建日期：

```
{{ range resources.Match "**" }}
  {{ if reflect.IsImageResourceWithMeta . }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
    {{ with .Meta }}
      <p>Taken on: {{ .Date.Format "2006-01-02" }}</p>
    {{ end }}
  {{ end }}
{{ end }}
```
