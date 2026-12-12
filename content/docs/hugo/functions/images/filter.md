---
title: "images.Filter"
weight: 8
---

# images.Filter

返回把一个或多个图像滤镜应用到给定图像资源后创建的新图像资源。

语法
:   images.Filter FILTER... RESOURCE

返回值
:   images.ImageResource

## 用法

`images.Filter` 函数把一个或多个图像滤镜应用到给定[可处理图像](https://gohugo.io/quick-reference/glossary/#processable-image)，返回新的图像资源。可用它应用模糊、锐化或灰度转换等效果。

本函数适用于[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)和[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)。

也可以在 `Resource` 对象上使用 [`Filter`](https://gohugo.io/methods/resource/filter/) 方法应用图像滤镜。

使用 [`reflect.IsImageResourceProcessable`](https://gohugo.io/functions/reflect/isimageresourceprocessable/) 函数可以验证图像是否可处理。

可以把以下任一滤镜与 `images.Filter` 函数或 `Filter` 方法搭配使用：

[`images.AutoOrient`](https://gohugo.io/functions/images/autoorient/)
:   返回一个根据 Exif 方向标签按需旋转和翻转图像的图像滤镜。

[`images.Brightness`](https://gohugo.io/functions/images/brightness/)
:   返回一个改变图像亮度的图像滤镜。

[`images.ColorBalance`](https://gohugo.io/functions/images/colorbalance/)
:   返回一个改变图像色彩平衡的图像滤镜。

[`images.Colorize`](https://gohugo.io/functions/images/colorize/)
:   返回一个生成图像上色版本的图像滤镜。

[`images.Contrast`](https://gohugo.io/functions/images/contrast/)
:   返回一个改变图像对比度的图像滤镜。

[`images.Dither`](https://gohugo.io/functions/images/dither/)
:   返回一个对图像进行抖动的图像滤镜。

[`images.Gamma`](https://gohugo.io/functions/images/gamma/)
:   返回一个对图像执行 Gamma 校正的图像滤镜。

[`images.GaussianBlur`](https://gohugo.io/functions/images/gaussianblur/)
:   返回一个对图像应用高斯模糊的图像滤镜。

[`images.Grayscale`](https://gohugo.io/functions/images/grayscale/)
:   返回一个生成图像灰度版本的图像滤镜。

[`images.Hue`](https://gohugo.io/functions/images/hue/)
:   返回一个旋转图像色相的图像滤镜。

[`images.Invert`](https://gohugo.io/functions/images/invert/)
:   返回一个反转图像颜色的图像滤镜。

[`images.Mask`](https://gohugo.io/functions/images/mask/)
:   返回一个把遮罩应用到图像的图像滤镜。

[`images.Meta`](https://gohugo.io/functions/images/meta/)
:   返回一个把给定元数据写入图像的图像滤镜。

[`images.Opacity`](https://gohugo.io/functions/images/opacity/)
:   返回一个改变图像不透明度的图像滤镜。

[`images.Overlay`](https://gohugo.io/functions/images/overlay/)
:   返回一个在给定坐标叠加图像的图像滤镜，坐标相对于左上角。

[`images.Padding`](https://gohugo.io/functions/images/padding/)
:   返回一个调整图像画布大小而不调整图像大小的图像滤镜。

[`images.Pixelate`](https://gohugo.io/functions/images/pixelate/)
:   返回一个对图像应用像素化效果的图像滤镜。

[`images.Process`](https://gohugo.io/functions/images/process/)
:   返回一个按给定处理规范处理图像的图像滤镜。

[`images.QR`](https://gohugo.io/functions/images/qr/)
:   返回一个图像资源，其中包含使用指定选项从给定文本编码的二维码。

[`images.Saturation`](https://gohugo.io/functions/images/saturation/)
:   返回一个改变图像饱和度的图像滤镜。

[`images.Sepia`](https://gohugo.io/functions/images/sepia/)
:   返回一个生成图像棕褐色版本的图像滤镜。

[`images.Sigmoid`](https://gohugo.io/functions/images/sigmoid/)
:   返回一个使用 S 形函数改变图像对比度的图像滤镜。

[`images.Text`](https://gohugo.io/functions/images/text/)
:   返回一个向图像添加文本的图像滤镜。

[`images.UnsharpMask`](https://gohugo.io/functions/images/unsharpmask/)
:   返回一个锐化图像的图像滤镜。

## 参数

`FILTER`
:   （`images.filter` 或 `slice`）一个或多个图像滤镜，或图像滤镜切片。Hugo 从左到右应用滤镜。

`RESOURCE`
:   （`images.ImageResource`）要过滤的图像。

## 示例

```
{{ with resources.Get "images/original.jpg" }}
  {{ with images.Filter images.Grayscale . }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```

这是原图：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_4668ccb5c983a9ac.jpg)

这是处理后的图像：

![锡安国家公园](https://gohugo.io/images/examples/zion-national-park_hu_c64499ac21f4a3f9.jpg)

从左到右应用滤镜切片：

```
{{ $filters := slice
  images.Grayscale
  (images.GaussianBlur 8)
}}
{{ with resources.Get "images/original.jpg" }}
  {{ with images.Filter $filters . }}
    <img src="{{ .RelPermalink }}" width="{{ .Width }}" height="{{ .Height }}" alt="">
  {{ end }}
{{ end }}
```
