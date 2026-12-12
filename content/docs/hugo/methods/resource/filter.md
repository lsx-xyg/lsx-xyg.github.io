---
title: "Filter"
---

# Filter

返回应用了一个或多个图片滤镜的新图片资源。

语法
:   RESOURCE.Filter FILTER...

返回值
:   images.ImageResource

这适用于[全局资源](/docs/hugo/quick-reference/05-glossary/#global-resource)、[页面资源](/docs/hugo/quick-reference/05-glossary/#page-resource)和[远程资源](/docs/hugo/quick-reference/05-glossary/#remote-resource)。

`Filter` 方法对一个[可处理图像](/docs/hugo/quick-reference/05-glossary/#processable-image)应用一个或多个[图像滤镜](/docs/hugo/methods/resource/filter/#image-filters)后返回一个新资源。

使用 [`reflect.IsImageResourceProcessable`](/docs/hugo/functions/reflect/isimageresourceprocessable/) 函数验证图像是否可处理。

## 用法

使用 `Filter` 方法应用模糊、锐化或灰度转换等效果。你可以传单个滤镜或滤镜切片。提供切片时，Hugo 从左到右应用这些滤镜。

应用单个滤镜：

```
{{ with resources.Get "images/original.jpg" }}
  {{ with .Filter images.Grayscale }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

应用多个滤镜：

```
{{ $filters := slice
  images.Grayscale
  (images.GaussianBlur 8)
}}
{{ with resources.Get "images/original.jpg" }}
  {{ with .Filter $filters }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

你也可以使用 [`images.Filter`](/docs/hugo/functions/images/filter/) 函数应用图像滤镜。

## 示例

```
{{ with resources.Get "images/original.jpg" }}
  {{ with .Filter images.Grayscale }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

这是原始图像：

![Zion National Park](https://gohugo.io/images/examples/zion-national-park_hu_4668ccb5c983a9ac.jpg)

这是处理后的图像：

![Zion National Park](https://gohugo.io/images/examples/zion-national-park_hu_c64499ac21f4a3f9.jpg)

## 图像滤镜

你可以将其中任何滤镜与 `Filter` 方法搭配使用。

[`images.AutoOrient`](/docs/hugo/functions/images/autoorient/)
:   返回一个根据 Exif 方向标签按需旋转和翻转图像的图像滤镜。

[`images.Brightness`](/docs/hugo/functions/images/brightness/)
:   返回一个改变图像亮度的图像滤镜。

[`images.ColorBalance`](/docs/hugo/functions/images/colorbalance/)
:   返回一个改变图像色彩平衡的图像滤镜。

[`images.Colorize`](/docs/hugo/functions/images/colorize/)
:   返回一个产生着色版本图像的图像滤镜。

[`images.Contrast`](/docs/hugo/functions/images/contrast/)
:   返回一个改变图像对比度的图像滤镜。

[`images.Dither`](/docs/hugo/functions/images/dither/)
:   返回一个对图像进行抖动处理的图像滤镜。

[`images.Gamma`](/docs/hugo/functions/images/gamma/)
:   返回一个对图像进行伽马校正的图像滤镜。

[`images.GaussianBlur`](/docs/hugo/functions/images/gaussianblur/)
:   返回一个对图像应用高斯模糊的图像滤镜。

[`images.Grayscale`](/docs/hugo/functions/images/grayscale/)
:   返回一个产生灰度版本图像的图像滤镜。

[`images.Hue`](/docs/hugo/functions/images/hue/)
:   返回一个旋转图像色相的图像滤镜。

[`images.Invert`](/docs/hugo/functions/images/invert/)
:   返回一个反转图像颜色的图像滤镜。

[`images.Mask`](/docs/hugo/functions/images/mask/)
:   返回一个对图像应用蒙版的图像滤镜。

[`images.Meta`](/docs/hugo/functions/images/meta/)
:   返回一个把给定元数据写入图像的图像滤镜。

[`images.Opacity`](/docs/hugo/functions/images/opacity/)
:   返回一个改变图像不透明度的图像滤镜。

[`images.Overlay`](/docs/hugo/functions/images/overlay/)
:   返回一个图像滤镜，把给定图像叠加到相对于左上角的给定坐标处。

[`images.Padding`](/docs/hugo/functions/images/padding/)
:   返回一个在不缩放图像本身的情况下调整图像画布大小的图像滤镜。

[`images.Pixelate`](/docs/hugo/functions/images/pixelate/)
:   返回一个对图像应用像素化效果的图像滤镜。

[`images.Process`](/docs/hugo/functions/images/process/)
:   返回一个按给定处理规格处理图像的图像滤镜。

[`images.QR`](/docs/hugo/functions/images/qr/)
:   返回一个图像资源，其中包含用指定选项把给定文本编码而成的二维码。

[`images.Saturation`](/docs/hugo/functions/images/saturation/)
:   返回一个改变图像饱和度的图像滤镜。

[`images.Sepia`](/docs/hugo/functions/images/sepia/)
:   返回一个产生棕褐色调图像的图像滤镜。

[`images.Sigmoid`](/docs/hugo/functions/images/sigmoid/)
:   返回一个使用 S 形函数改变图像对比度的图像滤镜。

[`images.Text`](/docs/hugo/functions/images/text/)
:   返回一个向图像添加文本的图像滤镜。

[`images.UnsharpMask`](/docs/hugo/functions/images/unsharpmask/)
:   返回一个锐化图像的图像滤镜。
