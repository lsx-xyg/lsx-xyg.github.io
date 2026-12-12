---
title: "images.Config"
weight: 5
---

# images.Config

返回工作目录下给定路径图像的 image.Config 对象。

语法
:   images.Config PATH

返回值
:   image.Config

## 用法

`images.Config` 函数返回工作目录下给定路径图像的 `image.Config` 对象。支持的图像格式包括 AVIF、BMP、GIF、HEIC、HEIF、JPEG、PNG、TIFF 和 WebP。

这是一个旧式函数。要获取[全局资源](https://gohugo.io/quick-reference/glossary/#global-resource)、[页面资源](https://gohugo.io/quick-reference/glossary/#page-resource)或[远程资源](https://gohugo.io/quick-reference/glossary/#remote-resource)的尺寸，请改用 [`Width`](https://gohugo.io/methods/resource/width/) 和 [`Height`](https://gohugo.io/methods/resource/height/) 方法。

可以在 `image.Config` 对象上使用这些方法：

`Height`
:   （`int`）返回图像高度，单位为像素。

`Width`
:   （`int`）返回图像宽度，单位为像素。

Hugo 会把结果缓存在内存中，降低构建期间以相同路径多次调用函数的开销。

## 示例

```
{{ $ic := images.Config "/static/images/a.jpg" }}

{{ $ic.Width }} → 600
{{ $ic.Height }} → 400
```
