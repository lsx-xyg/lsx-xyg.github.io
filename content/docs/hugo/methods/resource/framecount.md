---
title: "FrameCount"
---

# FrameCount

返回给定图片资源的帧数。

语法
:   RESOURCE.FrameCount

返回值
:   int

[v0.168.0 新增](https://github.com/gohugoio/hugo/releases/tag/v0.168.0)

这适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

## 用法

图像 `Resource` 对象上的 `FrameCount` 方法返回给定图像中的帧数。对于动态图像返回大于 `1` 的值，静态图像返回 `1`。

在调用 `FrameCount` 方法之前，先用 [`reflect.IsImageResourceWithMeta`](https://gohugo.io/functions/reflect/isimageresourcewithmeta/) 函数验证 Hugo 能否读取帧数。如果对不受支持的资源（如 SVG 图像）调用此方法，Hugo 会抛出错误。

处理动态 AVIF、GIF 或 WebP 图像时，结果的帧数取决于目标格式。当目标格式为 GIF 或 WebP 时，Hugo 保留动画。使用其他任何目标格式时，Hugo 只编码第一帧，方法返回 `1`。

对于多页 TIFF 图像，该方法返回 `1`，并且 Hugo 只处理第一页。

## 示例

```
{{ with resources.Get "images/animated.gif" }}
  {{ .FrameCount }} → 14
{{ end }}

{{ with resources.Get "images/still.jpg" }}
  {{ .FrameCount }} → 1
{{ end }}
```

把动态图像转换为其他格式：

```
{{ with resources.Get "images/animated.gif" }}
  {{ (.Resize "300x webp").FrameCount }} → 14
  {{ (.Resize "300x jpg").FrameCount }} → 1
{{ end }}
```

选择目标格式以保留动画：

```
{{ with resources.GetMatch "images/featured.*" }}
  {{ if reflect.IsImageResourceProcessable . }}
    {{ $format := "jpg" }}
    {{ if compare.Gt .FrameCount 1 }}
      {{ $format = "webp" }}
    {{ end }}
    {{ with .Resize (fmt.Printf "300x %s" $format) }}
      <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
    {{ end }}
  {{ end }}
{{ end }}
```
